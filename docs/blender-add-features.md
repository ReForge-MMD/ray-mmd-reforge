# Blender reference: новые возможности (D3D9 / MME)

Область документа: только новые системы и режимы, которых нет в Ray-MMD Reforge.

Источник Blender: `E:\Projects\Github\MMD\Hikari\ref-code\blender`, ветка main, коммит `e4c3f014c9f` от 06.11.2026. Пути Blender указаны относительно этого каталога, пути Reforge относительно корня репозитория.

Ограничения D3D9: полноэкранные проходы `ps_3_0`, без compute, atomics, shared memory и текстурных массивов, без обязательной истории кадров, 3D-данные через 2D-атласы.

## Сводка

| Приоритет | Возможность | Что добавляем | Новые файлы и точки входа |
| --- | --- | --- | --- |
| P1 | Стилизация Kuwahara | Classic и Anisotropic Kuwahara как пост-эффект для toon/стилизованных сцен | `Shader/PostProcess/PostProcessKuwahara.fxsub`, pass в `ray.fx` |
| P1 | Тонмаппинг | AgX contrast looks, Greyscale, Reinhard photoreceptor | `Shader/PostProcess/ColorGrading.fxsub`, `ray.conf` |
| P2 | Процедурные материалы | Библиотека Noise/Voronoi/Wave/Checker/Brick и пресеты | `Shader/Core/Procedural.fxsub`, `Materials/Procedural/` |

## 1. Стилизация Kuwahara

### Зачем

MMD-сцены часто стилизованные. Сейчас в Reforge есть toon-шейдинг (`TOON_ENABLE`), билатеральное размытие `PostProcessDiffusion` и edge-line AA, но нет painterly-фильтра, который убирает мелкую текстуру и оставляет форму объектов. Classic Kuwahara даёт мягкие «мазковые» области, anisotropic Kuwahara сохраняет направление краёв и работает как более аккуратный аниме-фильтр.

### Из Blender

`source/blender/compositor/shaders/compositor_kuwahara_classic.glsl:12` реализует четыре квадранта, средние и дисперсии по ним. `compositor_kuwahara_anisotropic_compute_structure_tensor.glsl:20` строит структурный тензор по Собелю, `compositor_kuwahara_anisotropic.glsl:45` считает собственные векторы, эллипс и веса восьми секторов по Kyprianidis 2009-2011.

### Конфигурация

В `ray.conf` добавить:

- `POST_STYLIZE_MODE`: 0 off, 1 classic Kuwahara, 2 anisotropic Kuwahara.
- `POST_STYLIZE_STRENGTH`: 0..1 смешивание результата с исходным LDR, значение по умолчанию 0.85.

В `ray_advanced.conf` добавить:

- `mKuwaharaRadius`: 2 для classic, 4 для anisotropic по умолчанию.
- `mKuwaharaEccentricity`: 2.0 для anisotropic.
- `mKuwaharaSectorFalloff`: коэффициент перекрытия секторов, начать с формулы Blender.

### Реализация classic

1. Новый файл `Shader/PostProcess/PostProcessKuwahara.fxsub`.
2. Вход: LDR после HDR-тонмаппинга и AA, выход: новый `StylizeMap` формата `A16B16G16R16F` или `A8R8G8B8`.
3. Один проход `KuwaharaClassicPS`. Для четырёх квадрантов радиусом `mKuwaharaRadius` считать `sumColor` и `sumColorSq` с `[loop]`, затем дисперсию `sumColorSq / count - mean * mean`, выбрать квадрант с минимальной дисперсией.
4. Смешать результат с исходным цветом: `lerp(source, chosenMean, POST_STYLIZE_STRENGTH)`. Альфу сохранить равной 1.
5. Для радиуса 2 это 36 выборок на пиксель, для радиуса 3 около 81. Если `fxc` показывает превышение лимита `ps_3_0`, уменьшить радиус по умолчанию до 2 или разбить проход на два с записью промежуточных статистик в отдельную цель.

### Реализация anisotropic

1. Проход `KuwaharaTensorPS`: Sobel 3x3 по RGB, записать `dxdx`, `dxdy`, `dydy` в `StylizeTensorMap` формата `A16B16G16R16F`.
2. Проход `KuwaharaTensorBlurPS`: разделимое гауссово размытие тензора, начать с 9 тапов на ось через уже существующий паттерн квадратичных целей, чтобы не читать и не писать один буфер.
3. Проход `KuwaharaAnisotropicPS`: вычислить собственные значения и собственный вектор, анизотропию, полуоси эллипса, параметры перекрытия секторов и восемь весовых полиномов. Обойти пиксели внутри эллипса через `[loop]` с ограничением радиуса константой, накопить средние цветов и квадратов по секторам, выбрать сектор с минимальной дисперсией и смешать с исходным цветом.
4. Проверить число временных регистров в `KuwaharaAnisotropicPS`. Если 8 секторов не помещаются в `ps_3_0`, использовать 4 сектора или считать веса секторов попарно за два прохода. Геометрия эллипса и собственные векторы при этом сохраняются.

### Встраивание в пайплайн

1. Сейчас при `AA_QUALITY 0` и выключенных sharpen/motion blur тонмаппинг рисует сразу в backbuffer. С `POST_STYLIZE_MODE > 0` нужно принудительно направлять тонмаппинг/AA в `ShadingMapTemp2`, как это сделано для sharpen через условия в `ray.fx:895-960`.
2. Добавить `StylizeMap` и `StylizeMapSamp` в `Shader/Core/textures.fxsub` рядом с `ShadingMapTemp`. На вход стилизации подавать результат tonemap/AA, на выход писать `StylizeMap`.
3. Обновить финальную цепочку `ray.fx`: при включённой стилизации `PostProcessSharpen` и `PostProcessMotionBlur` должны читать `StylizeMapSamp`, а при выключенных sharpen/motion blur нужен финальный проход копирования `StylizeMap` в backbuffer. Это исключает чтение и запись одного render target в D3D9.
4. `PostProcessSharpen` уже содержит film grain и `ColorDithering`; стилизация должна идти до них, чтобы не подавлять зерно и не усиливать артефакты Kuwahara повторно.

### Приёмка

- На toon-персонаже и фоне с текстурой фильтр убирает мелкий шум, контур лица и волос остаётся читаемым.
- При `POST_STYLIZE_STRENGTH 0` картинка совпадает с выключенным режимом.
- Classic работает при радиусе 2 и 3, anisotropic не выходит за лимиты `ps_3_0` на `fxc`.
- Добавить `KuwaharaClassicPS`, `KuwaharaTensorPS`, `KuwaharaTensorBlurPS`, `KuwaharaAnisotropicPS` в `tests/compile/matrix.json`.
- Добавить golden-сцену с `POST_STYLIZE_MODE 1` и `2` и проверить отсутствие дрожания на статичной камере.

## 2. Тонмаппинг: AgX looks и Reinhard photoreceptor

### Зачем

Сейчас в Reforge есть AgX Base, AgX Punchy, AgX Golden и Khronos PBR Neutral (`Shader/PostProcess/ColorGrading.fxsub:415-453`). В Blender есть полный набор контрастных AgX-лков и отдельный тонмаппер Reinhard 2005 с локальной и глобальной адаптацией. Это дешёвые режимы, которые дают готовые кинематографичные пресеты без пересборки шейдеров.

### AgX looks из Blender

`release/datafiles/colormanagement/config.ocio:1373-1454` задаёт looks в пространстве AgX Log. Параметры из конфига:

| Look | Contrast RGB | Saturation | Pivot contrast |
| --- | --- | --- | --- |
| AgX Greyscale | matrix luma | 0 | 0 |
| AgX Very High Contrast | 1.57 | 0.90 | -0.2 |
| AgX High Contrast | 1.40 | 0.95 | -0.2 |
| AgX Medium High Contrast | 1.20 | 1.00 | -0.2 |
| AgX Medium Low Contrast | 0.90 | 1.05 | -0.2 |
| AgX Low Contrast | 0.80 | 1.10 | -0.2 |
| AgX Very Low Contrast | 0.70 | 1.15 | -0.2 |
| AgX Base Contrast | 1.00 | 1.00 | -0.2 |

Greyscale использует матрицу из `config.ocio:1373`: коэффициенты `0.2589235355689848`, `0.6104985346066525`, `0.13057792982436284` для всех трёх каналов.

### Конкретные изменения для AgX

1. В `Shader/PostProcess/ColorGrading.fxsub` вынести стадию AgX Log до S-кривой. Сейчас `TonemapAgX` (`:306`) сразу применяет log2-кодирование (`:320-322`), затем S-кривую и уже после неё Punchy/Golden. Для новых looks применить contrast/saturation в AgX Log до S-кривой, как это делает OCIO.
2. Добавить функцию `ApplyAgXContrastLook(float3 agxLog, float contrast, float saturation, float pivot)`: контраст вокруг `pivot` с сохранением границ [0, 1], затем насыщенность вокруг luma `dot(color, float3(0.2126, 0.7152, 0.0722))`. Для Greyscale использовать матрицу выше и не применять saturation.
3. В `ColorToneMapping` добавить новые значения `HDR_TONEMAP_OPERATOR`: 13 Very High Contrast, 14 High Contrast, 15 Medium High Contrast, 16 Medium Low Contrast, 17 Low Contrast, 18 Very Low Contrast, 19 AgX Greyscale. Существующие 8 Base, 9 Punchy, 12 Golden не менять, чтобы не ломать существующие сцены.
4. Обновить комментарии в `ray.conf:584-588` и раздел тонмаппинга в `README.md` после реализации.

### Reinhard photoreceptor

1. Добавить в `Shader/PostProcess/ColorGrading.fxsub` функцию `TonemapReinhardPhotoreceptor(float3 color, float3 globalAdaptation)`. Формула из `source/blender/compositor/shaders/compositor_tone_map_photoreceptor.glsl:17-30`: `localAdaptation = lerp(float3(luma), color, chromaticAdaptation)`, `adaptation = lerp(globalAdaptation, localAdaptation, lightAdaptation)`, `semiSaturation = pow(intensity * adaptation, contrast)`, `out = color / (color + semiSaturation)` с защитой от деления на ноль.
2. Добавить `HDR_TONEMAP_OPERATOR 20` для этого режима.
3. Источник `globalAdaptation`: при `HDR_EYE_ADAPTATION > 0` брать значение из существующей `EyeLumAveMapSamp`, иначе использовать константу `mReinhardPhotoGlobal` из `ray_advanced.conf`. В `ray_advanced.conf` добавить `mReinhardPhotoIntensity 1.0`, `mReinhardPhotoContrast 1.0`, `mReinhardPhotoLightAdapt 0.0`, `mReinhardPhotoChromaAdapt 0.0`, `mReinhardPhotoGlobal 0.5`.
4. Не добавлять новые контроллеры на первом этапе: параметры читаются из `ray_advanced.conf`. Если позже понадобится управление из MMD, добавлять морфы в `ColorGradingController.pmx` отдельной задачей.

### Приёмка

- AgX looks на градиентном клине и на коже дают монотонный ряд контраста от Very Low до Very High без клиппинга теней.
- Greyscale не оставляет цветных пикселей, включая яркие эмиссии.
- Reinhard photoreceptor не даёт NaN на чёрном фоне и стабилен при смене экспозиции.
- Все новые значения `HDR_TONEMAP_OPERATOR` компилируются в `HDRTonemappingPS` в `tests/compile/matrix.json` с профилями включённого и выключенного eye adaptation.

## 3. Процедурная библиотека материалов

### Зачем

Сейчас библиотека материалов в основном завязана на текстуры. Процедурные Noise/Voronoi/Wave/Checker/Brick/Gradient позволяют делать ткань, ржавчину, мрамор, воду и износ без внешних карт и без перепаковки UV. В Blender это стандартные узлы, в Reforge их можно оформить как общий HLSL-модуль и несколько пресетов.

### Из Blender

`source/blender/gpu/shaders/material/gpu_shader_material_tex_noise.bsl.hh` содержит Noise и FBM с distortion, detail, roughness, lacunarity. `gpu_shader_material_fractal_noise.bsl.hh`, `gpu_shader_material_tex_voronoi.bsl.hh`, `gpu_shader_material_tex_wave.bsl.hh`, `gpu_shader_material_tex_brick.bsl.hh`, `gpu_shader_material_tex_checker.bsl.hh`, `gpu_shader_material_tex_gradient.bsl.hh` дают остальные паттерны. `gpu_shader_common_hash.bsl.hh` показывает используемые хеши.

### Состав библиотеки

1. Новый файл `Shader/Core/Procedural.fxsub` с префиксом `Proc` в именах функций.
2. Базовые функции: `ProcHash21`, `ProcHash31`, `ProcValueNoise2D`, `ProcValueNoise3D`, `ProcGradientNoise2D`, `ProcGradientNoise3D`.
3. Фракталы: `ProcFbm2D/3D` с ограничением `detail <= 4`, `ProcTurbulence2D/3D` с `detail <= 3`, `ProcRidged2D/3D`.
4. Паттерны: `ProcVoronoi2D` с F1 и F2, `ProcVoronoiSmooth2D`, `ProcWave2D`, `ProcChecker2D`, `ProcBrick2D`, `ProcGradient2D`, `ProcGabor2D` как отдельная тяжёлая функция только для явно включённых материалов.
5. Все хеши на float-арифметике, без `uint`, битовых сдвигов и целочисленного деления. Где Blender использует integer hash, взять проверенный float-хеш из Reforge (`Hash23` в `Shader/PostProcess/PostProcessSharpen.fxsub`, `Hash31` в `Shader/Lighting/BRDF.fxsub`).
6. 3D-функции допускаются только для материалов с явным использованием 3D-координат объекта или мира. Для остальных по умолчанию 2D по UV, чтобы не раздувать ALU.

### Пресеты

1. Создать каталог `Materials/Procedural/` и первые четыре пресета: `material_proc_fabric_weave.fx`, `material_proc_rust.fx`, `material_proc_marble.fx`, `material_proc_water_ripples.fx`.
2. Каждый пресет строится как существующие материалы: include `material_common_2.0.fxsub`, параметры масштаба, октав, цветов и шероховатости задаются константами в самом `.fx`, без нового контроллера.
3. В каждом пресете процедурная функция влияет на albedo, roughness и нормаль через существующий bump/normal path. Не подключать процедурный шум в GI-каналы и не дублировать вычисление в нескольких материалах одновременно.
4. Для тяжёлых паттернов (Gabor, 3D Voronoi с F2) сделать отдельные пресеты с пометкой «heavy» и уменьшенным числом октав.

### Ограничения D3D9

Главный риск: ALU и texture-слоты в material-стадиях. `ps_3_0` не любит большие массивы и развёрнутые циклы, поэтому все циклы октав делать через `[loop]` с константным верхним пределом. Не использовать массивы для выборки шума. Следить за числом инструкций в материалах, которые уже включают clearcoat, SSS или anisotropy.

### Приёмка

- Все новые пресеты компилируются в профиле материала через `tests/compile/matrix.json`.
- Визуально Noise/FBM/Voronoi/Wave соответствуют аналогичным узлам Blender на одинаковых параметрах.
- Статичные UV не дают мерцания от кадра к кадру; анимация параметра времени, если она есть, использует существующий механизм времени Reforge.
- Замер стоимости материала на эталонной сцене через `Tools/ci/Measure-FrameTime.ps1` не выходит за бюджет после включения пресета.

## Явно не добавляем в этот этап

- Виртуальные shadow maps и page allocator EEVEE: требуют compute, atomics и uint-арифметики, в D3D9/MME не переносятся.
- EEVEE Fast GI на 32-битных битмасках: не ложится на `ps_3_0` без тяжёлой программной эмуляции, а GTAO/HBSSDO уже есть.
- EEVEE raytracing с Hi-Z и temporal denoise: противоречит архитектуре direct 1:1 и правилу статичной выборки проекта.
- Light probes, irradiance volumes и cubemap-захваты: MME не умеет свободно перерисовывать сцену из произвольной точки, а VXGI уже покрывает динамический GI.
- Principled Hair, anisotropy, thin film и dispersion из EEVEE: в исходниках Blender это заглушки или закомментированные ветки, а в Reforge соответствующие модели уже сильнее.
- Froxel-объёмы и Vulkan-подобные compute-сетки: у Reforge уже есть raymarch-туман, godrays и облака.
- WBOIT и прозрачность через MRT: сначала нужна отдельная проверка поддержки MRT в MME, без неё идея остаётся в `IDEAS.md`.

## Порядок внедрения

1. Kuwahara classic: один проход, быстрый визуальный результат, затем anisotropic вторым этапом.
2. AgX contrast looks и Reinhard photoreceptor: минимальный риск, только `ColorGrading` и конфиг.
3. Процедурная библиотека: начать с Noise/FBM/Wave/Checker и двух пресетов, затем добавить Voronoi и остальные.
