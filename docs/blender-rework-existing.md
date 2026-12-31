# Blender reference: переработка существующих систем (D3D9 / MME)

Область документа: только изменения уже работающих систем Ray-MMD Reforge по мотивам исходников Blender.

Источник Blender: `E:\Projects\Github\MMD\Hikari\ref-code\blender`, ветка main, коммит `e4c3f014c9f` от 06.11.2026. Пути Blender в тексте указаны относительно этого каталога, пути Reforge относительно корня репозитория.

Ограничения D3D9: только полноэкранные проходы `ps_3_0`, без compute, atomics, shared memory и текстурных массивов, 3D-данные упаковываются в 2D-атласы, статичная пространственная выборка без обязательной истории кадров.

## Сводка

| Приоритет | Система | Что меняем | Основные файлы |
| --- | --- | --- | --- |
| P1 | Motion blur | Заменить 12-таповый gather на tile max + dilation + depth-aware gather | `Shader/PostProcess/PostProcessMotionBlur.fxsub`, `ray.fx` |
| P1 | Depth of Field | Добавить LUT формы боке и tile-редукцию CoC в режим cinematic/hexagonal | `Shader/PostProcess/PostProcessBokeh.fxsub`, `Shader/PostProcess/PostProcessHexagonalBokeh.fxsub` |
| P2 | LTC площадные источники | Перейти на LTC Blender с clipped-sphere интегралом и защитой от утечек | `Shader/Lighting/LTC.fxsub`, `Lighting/RectangleLight/rectangle_lighting.fxsub`, `Lighting/DiskLight/disk_lighting.fxsub` |
| P2 | Bloom | Заменить раздельные Gaussian-размытия уровней на dual-filter downsample/upsample | `Shader/PostProcess/PostProcessBloom.fxsub`, `ray.fx` |
| P3 | Тени | Перенести texel-aware normal offset и terminator offset | `Shader/Shadows/ShadowCommon.fxsub`, `Shader/Shadows/CascadedShadowMap.fxsub` |
| P3 | Стекло | Добавить угловую Beer-Lambert окраску и roughness для тонкого стекла | `Shader/Lighting/ShadingMaterials.fxsub`, `Shader/Lighting/BRDF.fxsub` |

## 1. Motion blur

### Сейчас

`Shader/PostProcess/PostProcessMotionBlur.fxsub:43` делает 12 тапов вдоль одной скорости текущего пикселя. Шаг фиксирован (`:48`), небо выходит из обработки досрочно (`:7`), нет tile-дилатации, нет весов переднего и заднего плана. Скорость объекта берётся из единственного `VelocityMap` (`:24`, `:26`), камера считается в том же шейдере через предыдущую view-projection. Проходы заданы в `ray.fx:944` и `ray.fx:948`.

### Из Blender

`source/blender/draw/engines/eevee/shaders/eevee_motion_blur.bsl.hh` реализует фильтр Guertin, McGuire, Nowrouzezahrai: свёртка velocity в tile max (`:127`), консервативную дилатацию вдоль линии движения (`:291`), двухсторонний gather с весами глубины и направления (`:440`, `:510`). Упрощённый композиторный вариант лежит в `source/blender/compositor/shaders/compositor_motion_blur.glsl` и `compositor_motion_blur_max_velocity_dilate.glsl`.

### Конкретные изменения

1. В `Shader/PostProcess/PostProcessMotionBlur.fxsub` добавить полноэкранный prepass `MotionBlurVelocityPS`, который считает итоговую скорость камеры и объекта в `MotionVectorMap` формата `A16B16G16R16F`: `xy` скорость в UV, `z` линейная глубина, `w` маска валидности объекта.
2. Добавить `MotionTileMap` и `MotionTileDilatedMap` размером `1/16` от вьюпорта, формат `A16B16G16R16F`.
3. Добавить `MotionBlurTileMaxPS`: один пиксель на тайл, цикл `[loop]` по 16x16 пикселям `MotionVectorMap`, сохраняется вектор с максимальной длиной.
4. Добавить `MotionBlurTileDilatePS`: выбор максимума по соседним тайлам 3x3 или 5x5, чтобы длинные векторы не обрезались на границах тайлов. Строгую растровую линию из Blender можно заменить расширением радиуса тайла, это дешевле в `ps_3_0`.
5. Заменить `PostProcessMotionBlurPS` на `MotionBlurGatherPS`: восстановить глубину из `Gbuffer8`, взять центр скорости из `MotionVectorMap`, взять максимальный вектор из `MotionTileDilatedMap`, выполнить 8 сэмплов в одну и 8 в другую сторону с шагом по максимальному вектору. Для каждого сэмпла считать `depth_compare`, `spread_compare` и `dir_compare`, накапливать `fg` и `bg` раздельно, как в `eevee_motion_blur.bsl.hh:409-502`.
6. Убрать ранний возврат для неба по `linearDepth > 999`: при движении камеры небо тоже должно размываться. Для отказа от захвата неба объектом использовать веса глубины.
7. Сохранить текущий контракт `VelocityMap`: `Shader/Core/VelocityMap.fxsub:147-156` кодирует одну скорость. Для первой версии достаточно симметричного размытия вокруг текущего вектора. Вторая фаза: перевести `VelocityMap` на `previous.xy` и `next.xy` в RG/BA, а глубину и маску читать из `Gbuffer8` и маски prepass.
8. Вынести константы в `ray_advanced.conf`: `mMotionBlurTileSize 16`, `mMotionBlurShutter 0.7`, `mMotionBlurMaxScreenVelocity 0.05`, `mMotionBlurSampleCount 8`, `mMotionBlurDepthScale 100.0`. Пользовательский переключатель `POST_MOTION_BLUR_ENABLE` в `ray.conf:602` оставить 0/1/2.

### Ограничения D3D9

Tile max и gather считаются обычными пиксельными проходами, atomics не нужны. Главный риск: регистровое давление gather при двух аккумуляторах `fg/bg` и восьми выборках на сторону. При переполнении `ps_3_0` уменьшить `mMotionBlurSampleCount` до 4 на сторону или разнести gather на два прохода по направлениям.

### Приёмка

- Панорама камеры по статичной сцене: фон и небо размываются, края моделей не рвутся.
- Быстрый объект перед детальным фоном: фон не тянется за объектом, у объекта нет двойного контура.
- Анимация с включённым `POST_MOTION_BLUR_ENABLE 2`: скорость объекта и камеры комбинируется без скачка на появлении модели.
- Добавить `PostProcessMotionBlur` и новые pass-функции в `tests/compile/matrix.json`, проверить `ps_3_0` лимиты через `Tools/ci/Invoke-ShaderCompile.ps1`.

## 2. Depth of Field

### Сейчас

`Shader/PostProcess/PostProcessBokeh.fxsub` строит аналитическое ядро через `ComputeBokehKernelPS` (`:258`) и `GetBokehKernel` (`:241`), затем gather far/near (`:396`, `:427`) и финальный композит (`:473`). `BOKEH_MODE 2` использует отдельный `PostProcessHexagonalBokeh.fxsub` с фиксированным hex-ядром. Параметры диафрагмы уже есть в `CameraController.pmx`: `mFstop`, `mBladeCount`, `mFocalLength`, `mFocalRegion`.

### Из Blender

`source/blender/draw/engines/eevee/shaders/eevee_depth_of_field_bokeh_lut.bsl.hh:28` строит LUT радиуса для полигональной диафрагмы с `bokeh_blades`, `bokeh_rotation` и анизоморфным масштабом. `source/blender/compositor/shaders/compositor_bokeh_image.glsl:48` даёт аналитическую форму боке с `roundness`, `catadioptric` и `rotation`. `eevee_depth_of_field_lib.bsl.hh:107` и `eevee_depth_of_field_*` реализуют tile-редукцию CoC, пороги near/far слоёв и заполнение дыр. Полный пайплайн EEVEE завязан на compute и историю TAA (`eevee_depth_of_field_setup.bsl.hh:83`), поэтому полностью не переносится.

### Конкретные изменения

1. В `PostProcessBokeh.fxsub` добавить `FocalBokehLutMap` 64x64 формата `R16F` и проход `ComputeBokehLutPS`. LUT хранит радиальный множитель формы диафрагмы для направления из центра: 0 внутри фигуры и 1 на границе, с мягкой антиалиасацией. Параметры формы: существующий `mBladeCount`, новые константы `mBokehRoundness`, `mBokehCatadioptric`, `mBokehAnamorphic`, `mBokehRotation` в `ray_advanced.conf`.
2. Добавить `FocalCoCTileMap` размером `1/8` вьюпорта, формат `A16B16G16R16F`. Проход `ComputeCoCTilePS` по `FocalCoCMap` сохраняет `fg_min`, `fg_max`, `bg_min`, `bg_max` для тайла. Это замена тяжёлым compute-тайлам Blender.
3. В `ComputeBokehFarPS` и `ComputeBokehNearPS` брать максимальный радиус из `FocalCoCTileMap` вместо глобального `GetMaxBokehRadius`. Смещения сэмплов формировать через `FocalBokehLutMap`: направление на единичной окружности умножается на радиус из LUT и на CoC пикселя.
4. Начать с добавления нового режима `BOKEH_MODE 3` в `ray.conf:499`: он использует LUT и tile CoC, но не трогает `BOKEH_MODE 1` и `BOKEH_MODE 2`. После стабилизации и сравнения golden-кадров перевести режим 1 на новый путь или объявить его legacy.
5. Вторая фаза: добавить `ComputeBokehHoleFillPS` перед `ComputeBokehFinalPS` для заполнения пикселей, где near/far слои не дали достаточного веса. Брать соседние тайлы с максимальным CoC, как в Blender, но без temporal-буфера.
6. Не переносить temporal-стабилизацию DoF из EEVEE: она нарушает принцип статичной выборки проекта.

### Ограничения D3D9

LUT генерируется один раз на кадр или при изменении параметров, это маленькая `R16F` цель. Tile-редукция CoC это один проход `[loop]` 8x8. Главный риск: дополнительные выборки в gather. При бюджете проходов объединить `ComputeCoCTilePS` с `ComputeCoCTile` в один проход или считать тайлы 16x16.

### Приёмка

- Яркий источник в расфокусе сохраняет форму диафрагмы при `BladeCount` 5..10 и не превращается в круг.
- Ближний объект на фоне с сильным боке не даёт жёсткого ореола и не «протекает» на фон.
- Переход фокуса не требует истории кадров, картинка не мерцает.
- `BOKEH_MODE 1` и `2` остаются рабочими до переключения default.
- Добавить проходы DoF в `tests/compile/matrix.json` и проверить размеры `FocalCoCTileMap` для нечётных разрешений вьюпорта.

## 3. LTC для площадных источников

### Сейчас

`Shader/Lighting/LTC.fxsub` содержит старую реализацию Heitz 2016: `LTC_EvaluateRectangle` (`:153`, `:369`, `:386`) и `LTC_EvaluateDisk` (`:198`, `:457`), LUT из `Shader/textures/ltc_1.dds` и `ltc_2.dds`. `Shader/Lighting/LTCHelper.fxsub` хранит матрицы в массивах и делает выборку интерполяцией вручную. Источники используют это из `Lighting/RectangleLight/rectangle_lighting.fxsub:190-205` и `Lighting/DiskLight/disk_lighting.fxsub:142-150`. В текущей LTC нет clipped-sphere интеграла, two-sided варианта и компенсации утечки на низкой шероховатости.

### Из Blender

`source/blender/draw/engines/eevee/shaders/eevee_ltc_lib.bsl.hh` содержит `form_factor_attenuation` (`:184`), `evaluate_quad` (`:215`) и `evaluate_disk` (`:257`), а также обработку двух форм фактора. `source/blender/draw/engines/eevee/shaders/eevee_bxdf_lut_gen.bsl.hh` и `eevee_bxdf_lut_lib.bsl.hh` содержат генерацию и упаковку LUT. В Blender LUT лежат в слоях utility-текстуры, для D3D9 их нужно спечь в 2D-атлас.

### Конкретные изменения

1. Заменить математику `LTC_EvaluateRectangle` и `LTC_EvaluateDisk` в `Shader/Lighting/LTC.fxsub` на алгоритмы Blender: преобразование углов/эллипса в LTC-пространство, вычисление форм-фактора через clipped sphere, применение `form_factor_attenuation` для низкой шероховатости.
2. Добавить `LTC_EvaluateRectangleDiffuse` и `LTC_EvaluateDiskDiffuse` с интегрированием по сфере и `twoSided` флагом. Для specular сохранить текущие сигнатуры `LTC_EvaluateRectangle(..., smoothness, specular)` и `LTC_EvaluateDisk(..., smoothness, specular)`, чтобы не ломать вызовы из `rectangle_lighting.fxsub` и `disk_lighting.fxsub`.
3. Сгенерировать новые 2D-атласы LUT: матрица LTC, disk integral, BRDF LUT. Формат `A16B16G16R16F` или `A32B32G32R32F` для матриц, адресация CLAMP, без sRGB преобразования. Исходные `ltc_1.dds` и `ltc_2.dds` оставить как fallback на время миграции.
4. `LTCHelper.fxsub` заменить на texture lookup из атласа, чтобы убрать константные массивы и лишние инструкции. Если атлас не помещается в один sampler, разделить на два: матрицы и интегралы.
5. В `rectangle_lighting.fxsub` и `disk_lighting.fxsub` передавать `twoSided` для материалов с двусторонним светом и сохранить текущую ветку `VideoMapSamp`/gobo: для текстурных прямоугольников использовать существующий `LTC_FetchTexture` после нового форм-фактора.
6. Опцию включения нового LTC добавить как `LTC_IMPROVED 0/1` в `ray_advanced.conf` на время A/B-сравнения, затем сделать значением по умолчанию 1.

### Ограничения D3D9

Нет texture arrays, поэтому Blender utility-текстура раскладывается в 2D-атлас. Оценка LTC вызывается и для diffuse, и для specular; следить за числом выборок: один LUT на вызов, не дублировать вычисление матрицы между diffuse и specular без необходимости. Матричная математика `mul(float3x3, ...)` в `ps_3_0` допустима.

### Приёмка

- Прямоугольный и дисковый свет с roughness 0.05..0.3 у стены не дают световой утечки и тёмного пятна в центре.
- Diffuse и specular энергетически согласованы на матовой и глянцевой плоскости.
- `RectangleLight` с `VideoMapSamp` и обычный `DiskLight` работают без изменения пользовательских материалов.
- Добавить compile-профили с `MULTI_LIGHT_ENABLE 1`, `RectangleLight`, `DiskLight` в `tests/compile/matrix.json`.

## 4. Bloom: dual-filter downsample/upsample

### Сейчас

`Shader/PostProcess/PostProcessBloom.fxsub` уже использует Karis 13-tap downsample и несколько уровней яркости, но на каждом уровне выполняются отдельные горизонтальные и вертикальные размытия. В `ray.fx:846-865` на цепочку из пяти уровней приходится большое число проходов `BloomBlurX/Y` и `BloomDownsampleX2..X5`.

### Из Blender

`source/blender/compositor/shaders/compositor_glare_bloom_downsample.glsl:31` делает 13-таповый downsample с Karis-взвешиванием, а `compositor_glare_bloom_upsample.glsl:9` поднимает уровни 3x3 tent-фильтром и накапливает результат. Это тот же принцип, что в Call of Duty Advanced Warfare, и он убирает отдельные разделимые размытия.

### Конкретные изменения

1. Добавить в `PostProcessBloom.fxsub` проходы `BloomDownsamplePS` и `BloomUpsampleAccumPS` по образцу Blender. Downsample: 13 выборок, Karis-веса только на первом уровне. Upsample: 3x3 tent, аддитивное накопление в буфер следующего уровня.
2. Перестроить цепочку в `ray.fx:846-865`: вместо пары `BloomBlurX/Y` на каждом уровне использовать одну downsample-цепочку и одну upsample-цепочку. Для аддитивного накопления нужен отдельный ping-pong или аккумулятор, чтобы не читать и не писать одну и ту же цель в D3D9.
3. Сохранить текущие режимы `HDR_BLOOM_MODE` 0..4 и `HDR_BLOOM_QUALITY`: они задают порог и разрешение, а не геометрию фильтра. Для обратной совместимости добавить `HDR_BLOOM_FILTER_MODE 0/1` в `ray_advanced.conf`: 0 старая цепочка, 1 dual-filter. После сравнения golden-кадров сделать 1 значением по умолчанию.
4. Порог и knee оставить в `GlareDetectionPS`, чтобы яркостная семантика `HDR_BLOOM_MODE` не изменилась.

### Ограничения D3D9

Нельзя одновременно читать и писать один render target. Upsample-накопление требует двух целей и копирования или записи в отдельный `BloomAccumMap`. Нужно проверить формат `A16B16G16R16F` и отсутствие переполнения на ярких эмиссиях.

### Приёмка

- Картинка визуально совпадает со старой цепочкой при одинаковом пороге и радиусе.
- Одиночный яркий пиксель не даёт «сетки» и не мерцает.
- Число проходов Bloom уменьшается, замер через `Tools/ci/Measure-FrameTime.ps1` не хуже старого варианта.

## 5. Смещения теней

### Сейчас

`Shader/Shadows/CascadedShadowMap.fxsub:54-87` использует эвристический terminator `saturate(cosTheta * 8.0f)` и фиксированное нормальное смещение `0.02 + 0.05 * normalBiasScale` (`:67`), затем slope-scaled bias (`:83-86`). Это работает, но зависит от масштаба каскада и может давать acne на крупных сценах или peter-panning на мелких.

### Из Blender

`source/blender/draw/engines/eevee/shaders/eevee_shadow_tracing.bsl.hh:418` вычисляет `shadow_normal_offset` через texel radius и угловую ошибку квантования, а `:435` задаёт `shadow_terminator_offset` с параметрами `terminator_normal_offset` и `terminator_geometry_offset`.

### Конкретные изменения

1. Перенести формулы `shadow_normal_offset` и `shadow_terminator_offset` в `Shader/Shadows/ShadowCommon.fxsub` как `ShadowNormalOffset(Ng, L, texelRadius)` и `ShadowTerminatorOffset(N, L, normalOffset, geometryOffset)`.
2. В `CascadedShadowMap.fxsub` вычислять `texelRadius` для текущего каскада из размера карты и проекции света. Заменить константы `0.02f` и `0.05f` на `texelRadius * mShadowNormalOffsetScale * ShadowNormalOffset(...)`.
3. Применять terminator offset к позиции сэмпла вдоль нормали до проекции в light space, а не только как множитель к `cosTheta`. Сохранить текущую плавную границу терминатора для материалов с SSS и toon-веток.
4. Вынести `mShadowNormalOffsetScale`, `mShadowTerminatorNormal`, `mShadowTerminatorGeometry` в `ray_advanced.conf`. На время сравнения добавить `SHADOW_OPTIMIZED_BIAS 0/1` в `ray_advanced.conf`.

### Ограничения D3D9

Формулы дешёвые, дополнительных выборок нет. Основной риск: не сломать `CascadedShadowMap` blend между каскадами и `PCSS` receiver-plane bias. Менять только входную позицию/нормаль до существующих выборок.

### Приёмка

- Низкополигональная голова и конечности без acne и без отрыва тени от контакта.
- Дальние каскады не теряют контактную тень, ближние не получают peter-panning.
- Переход между каскадами не показывает шов при движении камеры.

## 6. Тонкое стекло: угловая окраска и шероховатость

### Сейчас

`Shader/Lighting/ShadingMaterials.fxsub:703-706` считает Beer-Lambert по толщине `max(0.2f, refrMultiplier * 1.5f)`, а `:719-733` размывает пропущенный цвет при `glassRoughness > 0.01`. Угол падения в толщине не учитывается, roughness не зависит от модели тонкой стенки и IOR.

### Из Blender

`source/blender/gpu/shaders/material/gpu_shader_material_open_pbr_util.bsl.hh:23` содержит `slab_transmittance_at_angle`, `:29` содержит `thin_glass_transmission_roughness`. Они дают длину пути через слэб с учётом преломления и корректируют roughness для thin-walled стекла.

### Конкретные изменения

1. Перенести `SlabTransmittanceAtAngle` и `ThinGlassTransmissionRoughness` в `Shader/Lighting/BRDF.fxsub` рядом с существующими glass-функциями.
2. В `ShadingMaterials.fxsub:703-706` вычислять толщину пути через `max(abs(dot(N, V)), epsilon)` и IOR из `material.customDataA` (для ветки стекла). Сохранить `material.albedo` как коэффициент пропускания на нормальном падении, чтобы существующие пресеты стекла не поменяли цвет.
3. В ветке `glassRoughness` использовать `ThinGlassTransmissionRoughness(roughness, ior)` для плоских листов и оставить текущую формулу для толстой геометрии с `NewtonRefractionTrace`. Разделение уже есть в коде по `refrMultiplier` и форме нормали, нужно только подставить корректировку roughness.
4. Константы `mGlassThinRoughnessScale`, `mGlassThicknessMin` добавить в `ray_advanced.conf`. Поведение при `GLASS_REFRACTION 0` не менять.

### Ограничения D3D9

Дополнительных выборок нет, только ALU. Следить за инструкциями в `ShadingMaterials` и материалами стекла, которые уже близки к лимиту `ps_3_0`.

### Приёмка

- Плоское тонированное окно при взгляде под углом темнее, чем по нормали.
- Шероховатое тонкое стекло размывает фон сильнее, чем гладкое, без потери прозрачности.
- `NewtonRefractionTrace` для толстого изогнутого стекла не меняет геометрию преломления.
- Проверить `GLASS_REFRACTION 0/1` и профили стекла в compile matrix.

## Порядок внедрения

1. Motion blur: максимальный визуальный выигрыш при двух-трёх новых проходах.
2. LTC: улучшает уже существующие площадные источники без изменения API материалов.
3. DoF: новый режим 3, затем перевод режима 1 после сравнения.
4. Bloom dual-filter и смещения теней: оптимизация и стабильность.
5. Стекло: небольшой, но затрагивающий горячий шейдер пакет.
