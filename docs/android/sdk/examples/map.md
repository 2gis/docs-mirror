# Карта

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map

## Создание карты

Чтобы создать карту, добавьте в макет activity контейнер для [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view), а затем создайте и настройте карту программно.

#### Для версии SDK 14.0.0 и выше

Создайте карту через [DefaultMapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.default-map-controller-view-model) и передайте начальные настройки в [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options).

```xml
<FrameLayout
    android:id="@+id/mapContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
/>
```

```kotlin
private lateinit var mapViewModel: DefaultMapControllerViewModel

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    val sdkContext = DGis.initialize(applicationContext, apiKeys)
    setContentView(R.layout.activity_main)

    mapViewModel = DefaultMapControllerViewModel(
        sdkContext,
        MapControllerOptions(
            position = CameraPosition(
                point = GeoPoint(55.740444, 37.619524),
                zoom = Zoom(16.0f)
            )
        )
    )

    val mapView = MapView(this).also { view ->
        view.setMapControllerViewModel(mapViewModel)
    }
    findViewById<FrameLayout>(R.id.mapContainer).addView(mapView)

    lifecycleScope.launch {
        val map = mapViewModel.awaitMap()
        // Действия с картой
        val camera = map.camera
    }
}

override fun onDestroy() {
    mapViewModel.close()
    super.onDestroy()
}
```

#### Для версии SDK 13.x

```xml
<ru.dgis.sdk.map.MapView
    android:id="@+id/mapView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:dgis_cameraTargetLat="55.740444"
    app:dgis_cameraTargetLng="37.619524"
    app:dgis_cameraZoom="16.0"
/>
```

Вы можете указать для карты начальные координаты (`cameraTargetLat` — широта, `cameraTargetLng` — долгота) и уровень масштабирования (`cameraZoom`).

[MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/class#ru.dgis.sdk.map.map-view) также можно создать программно. В таком случае настройки можно указать в виде объекта [MapOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/class#ru.dgis.sdk.map.map-options).

Чтобы получить объект карты ([Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/class#ru.dgis.sdk.map.map)), вызовите метод `getMapAsync()`:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    val sdkContext = DGis.initialize(applicationContext, apiKeys)
    setContentView(R.layout.activity_main)

    val mapView = findViewById<MapView>(R.id.mapView)
    lifecycle.addObserver(mapView)

    mapView.getMapAsync { map ->
        // Действия с картой
        val camera = map.camera
    }
}
```

### Источники данных для карты

В некоторых случаях для добавления объектов на карту нужно создать источник данных. Источники данных добавляются на карту вместо объектов, выступают в роли менеджеров объектов и используются для последующей работы с ними.

Типы источников данных: движущиеся маркеры, маршруты с отображением текущей загруженности дорог, произвольные геометрические фигуры и т. д. Для каждого типа данных существует свой класс.

В общем случае работа с источниками данных выглядит следующим образом:

```kotlin
// Создать источник данных
val source = MyMapObjectSource(
    sdkContext,
    ...
)

// Добавить источник данных на карту
map.addSource(source)

// Добавить и удалить объекты в источнике данных
source.addObject(...)
source.removeObject(...)
```

Чтобы удалить созданный источник данных и все связанные с ним объекты, нужно вызвать метод карты `removeSource()`:

```kotlin
map.removeSource(source)
```

Список активных источников данных можно получить, используя свойство `map.sources`.

#### Источник данных о 3D-рельефе

Источник данных о 3D-рельефе создаётся с помощью метода [DgisSource.createReliefDgisSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.dgis-source/create-relief-dgis-source). Данные 2ГИС о рельефе доступны в следующих регионах:

-   г. Горно-Алтайск,
-   г. Сочи,
-   регион Кавказские Минеральные Воды,
-   Мурманская область,
-   г. Черкесск,
-   г. Нальчик,
-   пгт. Шерегеш,
-   республика Абхазия.

### Подключение растровой карты

По умолчанию в SDK используется векторная карта, тайлы для которой предоставляет [Map Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/maptiles/overview). Если вы хотите использовать растровую карту, вы можете подключить её двумя способами:

-   Наложить растровые тайлы из внешнего источника поверх стандартной векторной карты: например, чтобы обогатить карту дополнительной информацией.
-   Подключить [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview), чтобы использовать растровую карту 2ГИС вместо векторной: например, чтобы показать карту на устройстве с низкой производительностью.

Чтобы подключить растровую карту:

1.  Если вы планируете использовать растровую карту 2ГИС, убедитесь, что для вашего ключа доступен [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview).
    
2.  Создайте стилевой слой:
    
    1.  Откройте [Редактор стилей](https://styles.2gis.com/).
        
    2.  Откройте стиль или [создайте новый](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/create).
        
    3.  В разделе **Слои** нажмите значок ![Добавить слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/styles/add-layer-icon.svg).
        
    4.  Прокрутите список вниз, включите **Динамические слои** и выберите тип **Растровый слой**.
        
    5.  На вкладке **Данные** выберите **JSON — добавить вручную**.
        
    6.  Добавьте атрибут `db_sublayer` с уникальным идентификатором слоя (например, `my_raster_layer`): вставьте следующий код в текстовое поле:
        
        ```json
        ["match", ["get", "db_sublayer"], ["my_raster_layer"], true, false]
        ```
        
        Этот идентификатор будет использован для ссылки на стилевой слой из кода.
        
        ![Пример редактирования JSON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/raster_layer_example.png)
    7.  Настройте другие параметры стиля в соответствующих вкладках.
        
    8.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#android-sdk).
        
3.  Создайте объект [RasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.raster-url-template) и передайте в него URL-адрес источника растровых тайлов в виде объекта [DefaultRasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.default-raster-url-template) или [WmsRasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.wms-raster-url-template) (для стандарта WMS). Пример подключения Raster Tiles API:
    
    ```kotlin
    val sourceTemplate = RasterUrlTemplate(
        DefaultRasterUrlTemplate("https://tile{n}.maps.2gis.com/v2/tiles/{tileset}/{z}/{x}/{y}.png?key={key}")
    )
    ```
    
4.  Создайте источник данных с помощью [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.raster-tile-source), укажите идентификатор созданного слоя в параметре `sublayerName` и созданный объект `RasterUrlTemplate` в параметре `sourceTemplate`:
    
    ```kotlin
    val rasterSource = RasterTileSource(
        sdkContext,
        "my_raster_layer",
        sourceTemplate
    )
    ```
    
5.  Добавьте источник на карту:
    
    ```kotlin
    map.addSource(rasterSource)
    ```
    

### Офлайн-режим

Чтобы настроить карту для работы в офлайн-режиме:

1.  Выполните [подготовительные шаги](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#offline-mode), чтобы карта могла работать с предзагруженными данными.
    
2.  Добавьте источник данных для карты. Для этого в функции [createDgisSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.dgis-source/create-dgis-source) установите параметру `workingMode` одно из следующих значений:
    
    -   `OFFLINE` — чтобы всегда использовать только предварительно загруженные данные.
    -   `HYBRID_ONLINE_FIRST` — чтобы преимущественно использовать онлайн-данные с серверов 2ГИС. Предзагруженные данные используются, только когда они совпадают с онлайн-данными или когда данные с серверов получить невозможно.
    -   `HYBRID_OFFLINE_FIRST` — чтобы преимущественно использовать предзагруженные данные. Онлайн-данные с серверов 2ГИС используются, только когда отсутствуют предзагруженные данные.
    
    ```kotlin
    sourcesList = listOf(
        DgisSource.createDgisSource(sdkContext, workingMode = DgisSourceWorkingMode.OFFLINE)
    )
    ```
    
3.  При создании карты укажите созданный источник в настройках карты:
    
    #### Для версии SDK 14.0.0 и выше
    
    ```kotlin
    val mapViewModel = DefaultMapControllerViewModel(
        sdkContext,
        MapControllerOptions(
            sources = sourceList
        )
    )
    
    // Создать карту с указанными настройками
    mapView = MapView(this).also { view ->
        view.setMapControllerViewModel(mapViewModel)
    }
    mapContainer.addView(mapView)
    ```
    
    #### Для версии SDK 13.x
    
    ```kotlin
    val mapOptions = MapOptions().apply {
        sources = sourceList
    }
    
    // Создать карту с указанными настройками
    mapView = MapView(this, mapOptions)
    mapContainer.addView(mapView)
    ```
    

## Добавление объектов

Для добавления динамических объектов на карту (маркеров, линий, кругов, многоугольников) нужно создать менеджер объектов ([MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager)), указав объект карты. При удалении менеджера объектов удаляются все связанные с ним объекты на карте, поэтому его нужно сохранить в activity.

```kotlin
mapObjectManager = MapObjectManager(map)
```

Для добавления объектов используются методы [addObject()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/add-object) и [addObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/add-objects). Для каждого динамического объекта можно указать поле `userData`, которое будет хранить произвольные данные, связанные с объектом. Настройки объектов можно менять после их создания.

Для удаления объектов используются методы [removeObject()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/remove-object) и [removeObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/remove-objects). Чтобы удалить все объекты, можно использовать метод [removeAll()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/remove-all).

> [!NOTE]
>
> **Сохранение объектов на карте**
>
> [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager) — это контейнер объектов. Пока объекты нужны на карте, `MapObjectManager` необходимо сохранять на уровне класса.

### Маркер

Чтобы добавить маркер на карту, нужно создать объект [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker), указав нужные настройки в [MarkerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker-options), и передать его в вызов `addObject()` менеджера объектов.

Единственный обязательный параметр — координаты маркера (`position`).

```kotlin
val marker = Marker(
    MarkerOptions(
        position = GeoPointWithElevation(
            latitude = 55.752425,
            longitude = 37.613983
        )
    )
)

mapObjectManager.addObject(marker)
```

Чтобы настроить иконку маркера, нужно указать объект [Image](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.image) в качестве параметра `icon`. Создать [Image](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.image) можно с помощью следующих функций:

-   [imageFromAsset()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.image-from-asset-context-asset-name-size-)
-   [imageFromBitmap()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.image-from-bitmap-context-bitmap-)
-   [imageFromCanvas()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.image-from-canvas-context-size-block-)
-   [imageFromResource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.image-from-resource-context-resource-id-size-)
-   [imageFromSvg()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.image-from-svg-context-data-)
-   [imageFromLottieJSON()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.image-from-lottie-json-context-data-)

```kotlin
val icon = imageFromResource(sdkContext, R.drawable.ic_marker)

val marker = Marker(
    MarkerOptions(
        position = GeoPointWithElevation(
            latitude = 55.752425,
            longitude = 37.613983
        ),
        icon = icon
    )
)
```

Чтобы изменить настройки уже созданного маркера, установите новые значения для параметров объекта `Marker`: cм. полный список доступных параметров в описании [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker).

```kotlin
// Изменить координаты маркера
marker.position = GeoPointWithElevation(GeoPoint(55.74460317215391, 37.63435363769531))

// Изменить иконку
marker.icon = imageFromAsset(context, "icon.json")

// Изменить точку привязки иконки
marker.anchor = Anchor(x=0.5f, 0.5f)

// Изменить прозрачность иконки
marker.iconOpacity = Opacity(value = 1.0f)

// Изменить подпись маркера
marker.text = "text"

// Изменить стиль подписи
marker.textStyle = TextStyle(textHorizontalAlignment = textHorizontalAlignment)

// Изменить флаг перемещаемости маркера
marker.draggable = false

// Изменить целевую ширину маркера
marker.iconWidth = LogicalPixel(value = 1.0f)

// Изменить угол поворота маркера на карте относительно направления на север
marker.iconMapDirection = MapDirection(0.5)

// Изменить флаг анимации для появления маркера
marker.iconAnimationMode = AnimationMode.LOOP
```

### Линия

Чтобы нарисовать на карте линию (полилинию), создайте объект [Polyline](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polyline), укажите настройки линии в [PolylineOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polyline-options) и передайте объект в метод `addObject()` менеджера объектов.

Вы можете указать координаты вершин линии и настроить её ширину, цвет и другие параметры.

```kotlin
// Координаты вершин линии
val points = listOf(
    GeoPoint(latitude = 55.7513, longitude = 37.6236),
    GeoPoint(latitude = 55.7405, longitude = 37.6235),
    GeoPoint(latitude = 55.7439, longitude = 37.6506)
)

// Создать линию
val polyline = Polyline(
    PolylineOptions(
        points = points,
        width = 2.lpx, // Свойство .lpx преобразует целое число в объект LogicalPixel
        color = Color(255, 0, 0)
    )
)

// Добавить линию на карту
mapObjectManager.addObject(polyline)
```

Чтобы изменить настройки созданной линии, установите новые значения для параметров объекта `Polyline`: см. полный список доступных параметров в описании [Polyline](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polyline).

```kotlin
// Изменить координаты вершин линии
val newPoints = listOf(
    GeoPoint(latitude = 54.7513, longitude = 36.6236),
    GeoPoint(latitude = 54.7405, longitude = 36.6235),
    GeoPoint(latitude = 54.7439, longitude = 36.6506)
)
polyline.points = newPoints

// Изменить толщину линии
polyline.width = 2.lpx

// Изменить цвет линии
polyline.color = Color(255, 0, 0)

// Стереть часть линии
polyline.erasedPart = 0.4

// Изменить параметры пунктирной линии
polyline.dashedPolylineOptions = DashedPolylineOptions(
    dashLength = 5.lpx,
    dashSpaceLength = 5.lpx
)
```

Чтобы сделать линию градиентной, укажите параметры градиента в свойстве [GradientPolylineOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gradient-polyline-options) объекта `Polyline`.

Например, линия из трёх точек образует два сегмента. Чтобы окрасить первый сегмент в красный цвет, а второй — в зелёный, создайте палитру из трёх цветов (красный, жёлтый и зелёный) и укажите индексы этих цветов для каждого сегмента линии (0 — для красного цвета, 2 — для зелёного). Количество индексов должно быть равно количеству сегментов (количество точек минус 1). Переход между сегментами будет плавным градиентом через жёлтый цвет, так как он находится между красным и зелёным в палитре.

Длина перехода между цветами задаётся через параметр `gradientLength`: чем больше значение, тем плавнее переход между цветами.

```kotlin
// Палитра цветов для градиента
val colors = listOf(
    Color(255, 0, 0),   // Красный (индекс 0)
    Color(255, 255, 0), // Жёлтый (индекс 1)
    Color(0, 255, 0)    // Зелёный (индекс 2)
)

// Индексы цветов для каждого сегмента линии
val colorIndices = listOf<Byte>(0, 2)

// Изменить параметры градиентной линии
polyline.gradientPolylineOptions = GradientPolylineOptions(
    borderWidth = 10.lpx,                     // Ширина границы линии
    secondBorderWidth = 5.lpx,                // Ширина второй границы линии
    gradientLength = 10.lpx,                  // Длина градиентного перехода между цветами
    borderColor = Color(255, 0, 0),           // Цвет границы линии
    secondBorderColor = Color(0, 255, 0),     // Цвет второй границы линии
    colors = colors,                          // Палитра цветов линии
    colorIndices = colorIndices.toByteArray() // Индексы цветов линии
)
```

### Многоугольник

Чтобы нарисовать на карте многоугольник, нужно создать объект [Polygon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon), указав нужные настройки в [PolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon-options), и передать его в вызов `addObject()` менеджера объектов.

Координаты для многоугольника указываются в виде двумерного списка. Первый вложенный список должен содержать координаты основных вершин многоугольника. Остальные вложенные списки не обязательны и могут быть заданы для того, чтобы создать вырез внутри многоугольника (один дополнительный список — один вырез в виде многоугольника).

```kotlin
val polygon = Polygon(
    PolygonOptions(
        contours = listOf(
            // Вершины многоугольника
            listOf(
                GeoPoint(latitude = 55.72014932919687, longitude = 37.562599182128906),
                GeoPoint(latitude = 55.72014932919687, longitude = 37.67555236816406),
                GeoPoint(latitude = 55.78004852149085, longitude = 37.67555236816406),
                GeoPoint(latitude = 55.78004852149085, longitude = 37.562599182128906),
                GeoPoint(latitude = 55.72014932919687, longitude = 37.562599182128906)
            ),
            // Координаты для выреза внутри многоугольника
            listOf(
                GeoPoint(latitude = 55.754167897761, longitude = 37.62422561645508),
                GeoPoint(latitude = 55.74450654680055, longitude = 37.61238098144531),
                GeoPoint(latitude = 55.74460317215391, longitude = 37.63435363769531),
                GeoPoint(latitude = 55.754167897761, longitude = 37.62422561645508)
            )
        ),
        borderWidth = 1.lpx
    )
)

mapObjectManager.addObject(polygon)
```

Чтобы изменить настройки уже созданного многоугольника, установите новые значения для параметров объекта `Polygon`: cм. полный список доступных параметров в описании [Polygon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon).

```kotlin
// Изменить координаты вершин многоугольника
val points = mutableListOf<GeoPoint>()
polygon.contours = listOf(points)

// Изменить цвет заливки многоугольника
polygon.color = Color(255,0,0)

// Изменить толщину границы многоугольника
polygon.strokeWidth = 10.lpx

// Изменить цвет границы многоугольника
polygon.strokeColor = Color(255,0,0)
```

### Окружность

Чтобы нарисовать на карте окружность, создайте объект [Circle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.circle), указав нужные настройки в [CircleOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.circle-options), и передайте его в метод `addObject()` менеджера объектов.

```kotlin
// Настройки окружности
val circle = Circle(
    CircleOptions(
        position = GeoPoint(55.754167897761, 37.62422561645508),
        radius = 100.meter
    )
)

// Создать и добавить окружность
mapObjectManager.addObject(circle)
```

Чтобы изменить настройки уже созданной окружности, установите новые значения для параметров объекта `Circle`: cм. полный список доступных параметров в описании [Circle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.circle).

```kotlin
// Изменить координаты центра окружности
circle.position = GeoPoint(53.64564532, 43.5654345)

// Изменить радиус окружности
circle.radius = 10.meter

// Изменить цвет заливки окружности
circle.color = Color(255,0,0)

// Изменить толщину границы окружности
circle.width = 10.lpx

// Изменить цвет границы окружности
circle.strokeColor = Color(255,0,0)
```

### 3D-модели

#### Требования и рекомендации

Для оптимальной производительности карты и корректного отображения трёхмерных моделей на ней следуйте требованиям и рекомендациям.

Обязательные требования:

-   Формат: glTF/GLB (файлы `.gltf`, `.glb`).
    
-   Меш: желательно, чтобы модель содержала один [меш](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#meshes) (геометрический объект на сцене). Использование моделей с несколькими мешами снижает производительность карты.
    
-   Текстура:
    
    -   Меш может иметь [текстуру](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#textures) или одноцветную заливку.
    -   Разрешение текстуры должно быть кратно степени двойки (2, 4, 8, 16, 32, 64, 128 и 256). Текстуры высокого разрешения снижают производительность карты.
    -   Поддерживаются форматы изображений `.png`, `.jpg` и `.bmp`.
    -   Не поддерживается сжатие текстур.
-   Инстанцирование: расширения для [инстанцирования](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#instantiation) не поддерживаются.
    

  

Рекомендации по использованию и производительности:

-   Размер: оптимальный размер уникальных моделей — не более 10 000 вершин; типовых моделей (например, деревьев) — от 200 до 2000 вершин.
-   Текстура: оптимальный размер текстур для уникальных моделей — 256×256; для типовых моделей — 64×64.
-   Цвета: если вы не настраиваете собственные стили карты, а загружаете модели, рекомендуется, чтобы цвета текстуры моделей сочетались с цветами карты 2ГИС.
-   Сжатие: рекомендуется использовать алгоритм [Draco](https://google.github.io/draco/) для сжатия моделей.
-   Матричные анимации: поддерживаются, но использование снижает производительность карты.
-   Модель освещения PBR: поддерживается, но использование снижает производительность карты.
-   Локальные трансформации: локальные [трансформации](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#transformations) (перемещения, вращения и масштабирования) поддерживаются, но снижают производительность карты.

#### Добавление моделей

Чтобы добавить на карту 3D-модель:

1.  Преобразуйте модель в объект [ModelData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-data), который будет использоваться в SDK, с помощью метода [modelDataFromAsset()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.model-data-from-asset-context-asset-name-):
    
    ```kotlin
    val modelData = modelDataFromAsset(sdkContext, "model.glb")
    ```
    
2.  Создайте объект [ModelSize](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-size) и укажите размер модели одним из способов:
    
    -   Чтобы задать постоянный размер модели, который не будет изменяться при изменении масштаба карты, используйте метод `logicalPixel()` и укажите размер в логических пикселях:
        
        ```kotlin
        val size = ModelSize.logicalPixel(LogicalPixel(256, 256))
        ```
        
    -   Чтобы задать размер, который будет зависеть от масштаба карты (при отдалении модель будет становиться меньше и наоборот), используйте метод `scale()` и укажите коэффициент масштабирования модели [ModelScale](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-scale):
        
        ```kotlin
        val modelSize = ModelSize.scale(ModelScale(0.5f))
        ```
        
3.  Создайте объект [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-map-object), указав нужные настройки в [ModelMapObjectOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-map-object-options), и передайте его в метод `addObject()` менеджера объектов:
    
    ```kotlin
    // Настроить параметры 3D-модели
    val model = ModelMapObject(
       ModelMapObjectOptions(
             position = GeoPointWithElevation(GeoPoint(55.74, 37.63)),
             data = modelData,
             size = modelSize,
             mapDirection = MapDirection(0.5),
             opacity = Opacity(1.0f),
             visible = true,
       )
    )
    
    // Создать и добавить 3D-модель на карту
    mapObjectManager.addObject(model)
    ```
    

Чтобы изменить настройки уже добавленной модели, установите новые значения для параметров объекта `ModelMapObject`: cм. полный список доступных параметров в описании [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-map-object).

```kotlin
// Изменить координаты центра 3D-модели
model.position = GeoPointWithElevation(GeoPoint(55.74460317215391, 37.63435363769531))

// Изменить прозрачность 3D-модели
model.opacity = Opacity(0.5f)

// Изменить постоянный размер 3D-модели
model.size = ModelSize.logicalPixel(LogicalPixel(128, 128))

// Изменить коэффициент масштабирования 3D-модели
model.size = ModelSize.scale(1.0f)

// Изменить угол поворота 3D-модели
model.mapDirection = MapDirection(0.5)

// Изменить настройки анимации 3D-модели
model.animationSettings = AnimationSettings()
```

### Добавление нескольких объектов

Если на карту необходимо добавить коллекцию объектов, то добавление через метод [addObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/add-object) в цикле по всей коллекции приведет к потере производительности. Для добавления коллекции объектов нужно сначала подготовить всю коллекцию и добавить её через метод [addObjects](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/add-objects):

```kotlin
// Подготовить коллекцию объектов
val markers = mutableListOf<Marker>()
val markerOptions = listOf(
    MarkerOptions(<params>),
    MarkerOptions(<params>),
    MarkerOptions(<params>),
    MarkerOptions(<params>),
    ...)
markerOptions.forEach({
    markers.add(Marker(it))
})

// Добавить коллекцию объектов на карту
MapObjectManager.addObjects(markers)
```

### Кластеризация

Кластеризация — это визуальная группировка близко расположенных друг к другу объектов (маркеров) в один кластер при уменьшении масштаба карты. Группировка происходит постепенно: чем меньше масштаб карты, тем меньше кластеров. Кластер отображается как маркер с цифрой, соответствующей количеству объектов в кластере.

Чтобы добавить на карту маркеры в режиме кластеризации, создайте менеджер объектов ([MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager)) с помощью метода [MapObjectManager.withClustering()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/with-clustering) и укажите следующие свойства:

-   Экземпляр карты (`map`).
-   Минимальное расстояние между маркерами в логических пикселях на уровнях масштабирования, при которых работает кластеризация (`logicalPixel`).
-   Уровень масштабирования, при котором и выше видны только отдельные маркеры, без кластеров (`maxZoom`).
-   Уровень масштабирования, при котором и ниже перестают формироваться новые кластеры (`minZoom`).
-   Пользовательскую реализацию протокола [SimpleClusterRenderer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.simple-cluster-renderer), который используется для кастомизации кластеров в [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager).

```kotlin
val clusterRenderer = object : SimpleClusterRenderer {
    override fun renderCluster(cluster: SimpleClusterObject): SimpleClusterOptions {
        val textStyle = TextStyle(
            fontSize = LogicalPixel(15.0f),
            textPlacement = TextPlacement.RIGHT_TOP
        )
        val objectCount = cluster.objectCount
        val iconMapDirection = if (objectCount < 5) MapDirection(45.0) else null
        return SimpleClusterOptions(
            icon,
            iconWidth = LogicalPixel(30.0f),
            text = objectCount.toString(),
            textStyle = textStyle,
            iconMapDirection = iconMapDirection,
            userData = objectCount.toString()
        )
    }
}

mapObjectManager = MapObjectManager.withClustering(
    map = map,
    logicalPixel = LogicalPixel(80.0f),
    maxZoom = Zoom(18.0f),
    minZoom = Zoom(8.0f),
    clusterRenderer = clusterRenderer
)
```

После создания менеджера объектов с кластеризацией вы можете [добавлять маркеры](#add-objects) обычными способами через `addObject()` или `addObjects()`.

### Генерализация

Генерализация — это визуальная группировка близко расположенных друг к другу объектов (маркеров) так, что при уменьшении масштаба карты вместо нескольких маркеров отображается один «ключевой». Группировка происходит постепенно: чем меньше масштаб карты, тем меньше групп.

Чтобы добавить на карту маркеры в режиме генерализации, создайте менеджер объектов ([MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager)) с помощью метода [MapObjectManager.withGeneralization()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/with-generalization) и укажите следующие свойства:

-   Экземпляр карты (`map`).
-   Минимальное расстояние между маркерами в логических пикселях на уровнях масштабирования, при которых работает генерализация (`logicalPixel`).
-   Уровень масштабирования, при котором и выше видны только отдельные маркеры, без групп (`maxZoom`).
-   Уровень масштабирования, при котором и ниже перестают формироваться новые группы (`minZoom`).

```kotlin
mapObjectManager = MapObjectManager.withGeneralization(
    map = map,
    logicalPixel = LogicalPixel(80.0f),
    maxZoom = Zoom(18.0f),
    minZoom = Zoom(8.0f)
)
```

После создания менеджера объектов с генерализацией вы можете [добавлять маркеры](#add-objects) обычными способами через `addObject()` или `addObjects()`.

## Изменение маркера геопозиции

Вы можете заменить стандартный маркер геопозиции на карте на пользовательскую 3D-модель. См. требования к загружаемым моделям в разделе [3D-модели](#3d-models).

Установите пользовательский маркер геопозиции:

#### Через API

1.  Преобразуйте подготовленную 3D-модель в объект [ModelData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-data) с помощью метода [modelDataFromAsset()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.model-data-from-asset-context-asset-name-):
    
    ```kotlin
    val modelData = modelDataFromAsset(sdkContext, "model.glb")
    ```
    
2.  Добавьте на карту источник данных о геопозиции с помощью объекта [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object-source) и установите тип маркера `MODEL` в параметре `markerType`:
    
    ```kotlin
    val locationSource = MyLocationMapObjectSource(
        sdkContext,
        MyLocationControllerSettings(),
        MyLocationMapObjectMarkerType.MODEL)
    map.addSource(locationSource)
    ```
    
3.  Установите 3D-модель с помощью метода [setModelData()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object/set-model-data):
    
    ```kotlin
    locationSource.item.setModelData(modelData)
    ```
    

#### В Редакторе стилей

1.  Откройте [Редактор стилей](https://styles.2gis.com/).
    
2.  Откройте стиль или [создайте новый](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/create).
    
3.  Загрузите подготовленную 3D-модель:
    
    1.  В верхнем меню откройте вкладку **Модели** и выберите **Загрузить модели**.
        
        ![Загрузка моделей на вкладке Модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_load_model.png)
    2.  Нажмите **Выбрать файлы** и загрузите один или несколько файлов с моделями.
        
    3.  Дождитесь загрузки файлов и нажмите **ОК**.
        
        ![Модели загружены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_model_loaded.png)
        
        Теперь ваши модели будут доступны для работы в Редакторе стилей.
        
4.  В списке готовых слоёв выберите слой в папке **Dynamic objects**:
    
    -   **Foot GPS model** — стиль маркера геопозиции. По умолчанию — маркер в виде цветной точки.
    -   **Foot GPS model degraded** — стиль маркера геопозиции при низкой точности геопозиции. По умолчанию — маркер в виде серой точки.
    -   **Foot GPS direction model** — стиль луча, который указывает направление движения, применяется вместе с маркером геопозиции. По умолчанию — цветной конус.
    
      
    ![Слои динамических объектов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_dynamic_object_layers.png)
5.  Перейдите на вкладку **Стиль** и в выпадающем списке **Источник модели** выберите загруженную модель.
    
    ![Выбор источника модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_custom_model_source.png)
6.  Если необходимо, повторите шаги 4–5, чтобы установить модели для других слоёв.
    
7.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#android-sdk).
    

## Стилизация объектов

Вы можете настроить сложный стиль для динамического объекта с помощью [Редактора стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/overview). Например, настроить максимальный и минимальный масштаб, при котором должен отображаться этот объект.

1.  Создайте стилевой слой для объекта:
    
    1.  Откройте [Редактор стилей](https://styles.2gis.com/).
        
    2.  Откройте стиль или [создайте новый](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/create).
        
    3.  В разделе **Слои** нажмите значок ![Добавить слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/styles/add-layer-icon.svg).
        
    4.  Выберите тип слоя в зависимости от типа объекта. Для текущей задачи поддерживаются только типы **Полигон**, **Линия** и **Точка**. Подробнее о слоях см. в статье [Типы слоёв для мобильного SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/layers/types/msdk).
        
    5.  На вкладке **Данные** прокрутите список вниз и выберите **JSON — добавить вручную**.
        
    6.  Добавьте атрибут `db_sublayer` с уникальным идентификатором слоя (например, `my_object_layer`): вставьте следующий код в текстовое поле:
        
        ```json
        ["match", ["get", "db_sublayer"], ["my_object_layer"], true, false]
        ```
        
        Этот идентификатор будет использован для ссылки на стилевой слой из кода.
        
        ![Пример редактирования JSON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/styling_object_example.png)
    7.  Настройте другие параметры стиля в соответствующих вкладках.
        
    8.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#android-sdk).
        
2.  Создайте динамический объект с помощью [GeometryMapObjectBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.geometry-map-object-builder) и укажите идентификатор созданного слоя в методе `setObjectAttribute()`. Например, чтобы добавить объект в виде точки:
    
    ```kotlin
    geometryObject = GeometryMapObjectBuilder()
        .setGeometry(PointGeometry(point)) // Геометрия в виде точки
        .setObjectAttribute("db_sublayer", "my_object_layer")
        .createObject()   // Создать объект
    ```
    
3.  Чтобы объект отобразился на карте, добавьте его в источник данных:
    
    1.  Создайте источник:
        
        ```kotlin
        val geometrySource = GeometryMapObjectSourceBuilder(sdkContext).createSource()
        ```
        
    2.  Добавьте источник на карту:
        
        #### Для версии SDK 14.0.0 и выше
        
        ```kotlin
        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            setContentView(binding.root)
        
            lifecycleScope.launch {
                val map = mapViewModel.awaitMap()
                map.addSource(geometrySource)
            }
        }
        ```
        
        #### Для версии SDK 13.x
        
        ```kotlin
        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            setContentView(binding.root)
        
            binding.mapView.getMapAsync {
                it.addSource(geometrySource)
            }
        }
        ```
        
    3.  Добавьте созданный объект в источник:
        
        ```kotlin
        geometrySource.addObject(geometryObject)
        ```
        

## Выделение объектов

### Настройка стилей

Для того, чтобы объекты на карте визуально реагировали на их выделение, в стилях необходимо настроить разный внешний вид слоя с помощью функции "Добавить зависимость от состояния" для всех необходимых свойств (иконка, шрифт, цвет и т. д.):

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_state_dependency.png)

Настройки свойства выделенного объекта находятся в табе "Выделенное состояние":

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_state_selected.png)

### Выделение объектов по нажатию на карту

Получите информацию об объектах, попадающих в область нажатия, с помощью метода [getRenderedObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/get-rendered-objects), как в примере [Получение объектов по экранным координатам](#getting-objects-using-screen-coordinates).

Чтобы выделить объекты, вызовите метод [setHighlighted()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.dgis-source/set-highlighted), который получает на вход список идентификаторов справочника изменяемых объектов [DgisObjectId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis-object-id). Внутри метода `getRenderedObjects()` можно получить данные, необходимые для использования этого метода, например источник данных объектов и их идентификаторы:

#### Для версии SDK 14.0.0 и выше

```kotlin
lifecycleScope.launch {
    val mapController = mapViewModel.awaitController()
    val map = mapController.map

    tapConnection = mapController.gestureRecognizer.tap.connect { point ->
        map.getRenderedObjects(point).onResult { renderedObjects ->
            // Получить ближайший к месту нажатия объект внутри установленного радиуса
            val dgisObject = renderedObjects
                .firstOrNull { it.item.source is DgisSource && it.item.item is DgisMapObject }
                ?: return@onResult

            // Сохранить источник данных объекта и его идентификатор
            val source = dgisObject.item.source as DgisSource
            val id = (dgisObject.item.item as DgisMapObject).id

            searchManager.searchByDirectoryObjectIds(listOf(id))
                .onResult onDirectoryObjectReady@{ objects ->
                    val obj = objects.firstOrNull() ?: return@onDirectoryObjectReady

                    val entrancesIds = obj.entrances.map { entranceInfo ->
                        entranceInfo.id
                    }.toMutableList()
                    entrancesIds.add(id)

                    // Снять выделение с выбранных ранее объектов
                    source.setHighlighted(source.highlightedObjects, false)
                    // Выделить полученный объект и входы
                    source.setHighlighted(entrancesIds, true)
                }
        }
    }
}
```

#### Для версии SDK 13.x

```kotlin
override fun onTap(point: ScreenPoint) {
    map.getRenderedObjects(point).onResult { renderedObjects ->
        // Получить ближайший к месту нажатия объект внутри установленного радиуса
        val dgisObject = renderedObjects
            .firstOrNull { it.item.source is DgisSource && it.item.item is DgisMapObject }
            ?: return@onResult

        // Сохранить источник данных объекта и его идентификатор
        val source = dgisObject.item.source as DgisSource
        val id = (dgisObject.item.item as DgisMapObject).id

        searchManager.searchByDirectoryObjectId(id)
            .onResult onDirectoryObjectReady@{ obj ->
                obj ?: return@onDirectoryObjectReady

                val entrancesIds = obj.entrances.map { entranceInfo ->
                    entranceInfo.id
                }.toMutableList()
                entrancesIds.add(id)

                // Снять выделение с выбранных ранее объектов
                source.setHighlighted(source.highlightedObjects, false)
                // Выделить полученные объекты и входы
                source.setHighlighted(entrancesIds, true)
            }
    }
}
```

## Управление камерой

Для работы с камерой используется объект [Camera](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera), доступный через свойство `map.camera`.

### Перелёт

Чтобы запустить анимацию перелёта камеры, нужно вызвать метод [move()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera/move) и указать параметры перелёта:

-   `position` - конечная позиция камеры (координаты и уровень приближения). Дополнительно можно указать наклон и поворот камеры (см. [CameraPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position)).
-   `time` - продолжительность перелёта в секундах ([Duration](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.duration)).
-   `animationType` - тип анимации ([CameraAnimationType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.camera-animation-type)).

Функция `move()` возвращает объект [Future](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.future), который можно использовать, чтобы обработать событие завершения перелёта.

#### Для версии SDK 14.0.0 и выше

```kotlin
lifecycleScope.launch {
    val map = mapViewModel.awaitMap()
    val cameraPosition = CameraPosition(
        point = GeoPoint(latitude = 55.752425, longitude = 37.613983),
        zoom = Zoom(16.0),
        tilt = Tilt(25.0),
        bearing = Arcdegree(85.0)
    )

    map.camera.move(cameraPosition, Duration.ofSeconds(2), CameraAnimationType.LINEAR).onResult {
        Log.d("APP", "Перелёт камеры завершён.")
    }
}
```

#### Для версии SDK 13.x

```kotlin
val mapView = findViewById<MapView>(R.id.mapView)

mapView.getMapAsync { map ->
    val cameraPosition = CameraPosition(
        point = GeoPoint(latitude = 55.752425, longitude = 37.613983),
        zoom = Zoom(16.0),
        tilt = Tilt(25.0),
        bearing = Arcdegree(85.0)
    )

    map.camera.move(cameraPosition, Duration.ofSeconds(2), CameraAnimationType.LINEAR).onResult {
        Log.d("APP", "Перелёт камеры завершён.")
    }
}
```

Чтобы указать продолжительность перелёта, используйте расширение `.seconds`:

```kotlin
map.camera.move(cameraPosition, 2.seconds, CameraAnimationType.LINEAR)
```

Для более точного контроля над анимацией перелёта можно использовать контроллер перелёта, который будет определять позицию камеры в каждый конкретный момент времени. Для этого нужно реализовать интерфейс [CameraMoveController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.camera-move-controller) и передать созданный объект в метод `move()` вместо параметров перелёта.

### Получение состояния камеры

Текущее состояние камеры (находится ли камера в полёте) можно получить, используя свойство `state`. См. [CameraState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.camera-state) для списка возможных состояний камеры.

```kotlin
val currentState = map.camera.state
```

Подписаться на изменения состояния камеры можно с помощью свойства `statefulChanges`:

#### Для версии SDK 13.0.0 и выше

```kotlin
// Подписаться
val connection = map.camera.statefulChanges(CameraChangeReason.STATE) {
    map.camera.state
}.connect { state ->
    Log.d("APP", "Состояние камеры изменилось на ${state}")
}

// Отписаться
connection.close()
```

#### Для версии SDK 12.x

```kotlin
// Подписаться
val connection = map.camera.stateChannel.connect { state ->
    Log.d("APP", "Состояние камеры изменилось на ${state}")
}

// Отписаться
connection.close()
```

### Получение позиции камеры

Чтобы получить текущую позицию камеры, используйте свойство `position` (см. объект [CameraPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position)):

```kotlin
val currentPosition = map.camera.position

Log.d("APP", "Координаты: ${currentPosition.point}")
Log.d("APP", "Приближение: ${currentPosition.zoom}")
Log.d("APP", "Наклон: ${currentPosition.tilt}")
Log.d("APP", "Поворот: ${currentPosition.bearing}")
```

Чтобы подписаться на изменения позиции камеры (и угла наклона или поворота), используйте свойство `positionChannel`:

```kotlin
// Подписаться
val connection = map.camera.positionChannel.connect { position ->
    Log.d("APP", "Изменилась позиция камеры или угол наклона или поворота.")
}

// Отписаться
connection.close()
```

### Расчёт позиции камеры

Чтобы отобразить на экране объект или группу объектов, используйте метод расчёта позиции камеры [calcPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.calc-position-camera-geometry-style-zoom-to-tilt-relation-screen-area-tilt-bearing-size-):

```kotlin
// Чтобы «увидеть» два маркера на карте:

// Создать геометрию, которая охватывает оба объекта
val geometry = ComplexGeometry(listOf(PointGeometry(point1), PointGeometry(point2)))
// Рассчитать нужную позицию
val position = calcPosition(map.camera, geometry)
// Использовать рассчитанную позицию
map.camera.move(position)
```

Пример выше выдаст похожий результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_1_android.png)

Маркеры обрезаются наполовину, так как у метода есть информация только о геометриях, а не объектах. В данном примере позиция маркера — это его центр. Метод рассчитал позицию так, чтобы вписать центры маркеров в активную область. Активная область отображается в виде красного прямоугольника по краям экрана. Чтобы отобразить маркеры целиком, вы можете задать активную область.

Например, задайте отступы сверху и снизу экрана:

```kotlin
val geometry = ComplexGeometry(listOf(PointGeometry(point1), PointGeometry(point2)))

// Задать отступы сверху и снизу, чтобы маркеры отображались полностью
map.camera.padding = Padding(top = 100, bottom = 100)
val position = calcPosition(map.camera, geometry)
map.camera.move(position)
```

Результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_2_android.png)

Помимо задания настроек в камере, вы можете задавать определённые параметры только для расчёта позиции. Например, указанные отступы можно задать только в методе расчёта позиции и получить такой же результат.

```kotlin
val geometry = ComplexGeometry(listOf(PointGeometry(point1), PointGeometry(point2)))
// Задать активную область только для расчёта позиции
val position = calcPosition(map.camera, geometry, screenArea = Padding(top = 100, bottom = 100))
map.camera.move(position)
```

Результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_3_android.png)

На изображении видно, что активная область не изменилась, но маркеры вписаны полностью. Такой подход может приводить к неожиданному поведению, так как позиция камеры задаёт геокоординату, которая должна быть в точке позиции камеры (красный кружок в центре экрана). Настройки `padding`, `positionPoint` и `size` влияют на положение данной точки.

Если при вычислении позиции в метод будут переданы параметры, которые сместят точку позиции камеры, то использование результата приведёт к неожиданному поведению. Например, если вы задаёте асимметричную активную область, то изображение может сильно смещаться.

Пример установки одной и той же позиции для разных отступов:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_compare_android.png)

В качестве простого решения вы можете задавать все необходимые настройки в камере и использовать для расчёта позиции только камеру и геометрию. В случае, если используются дополнительные параметры, которые не устанавливаются для камеры, может потребоваться коррекция результата, чтобы сдвинуть изображение в нужную сторону.

### Настройка точки позиции и обзора камеры

Вы можете управлять отображением карты на экране, например, менять размер области видимости карты, при этом сохраняя позицию обзора. Для этого используйте экранные точки: точку позиции камеры [BaseCamera.positionPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/var-position-point) и точку обзора камеры [BaseCamera.viewPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/var-view-point).

  

Точка позиции камеры ([BaseCamera.positionPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/var-position-point)) — точка экрана, к которой привязана камера, с учётом отступов [BaseCamera.padding](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/var-padding). Точка задаётся относительно области видимости карты:

```kotlin
val cameraPositionPoint = CameraPositionPoint(0.5f, 0.5f)
map.camera.positionPoint = cameraPositionPoint
```

При изменении точки позиции камеры меняется область видимости карты и смещается точка наблюдения [CameraPosition.Point](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-point) — точка на местности в географических координатах, которая находится в точке позиции камеры. Угол наклона [CameraPosition.Tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-tilt) и угол поворота камеры [CameraPosition.Bearing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-bearing) не меняются:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/camera-position-point-before.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/camera-position-point-after.png)  

Точка обзора камеры ([BaseCamera.viewPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/var-view-point)) — точка экрана, в которую направлен «взгляд» камеры. Точка задаётся относительно области видимости карты:

```kotlin
val cameraViewPoint = CameraViewPoint(0.5f, 0.5f)
map.camera.viewPoint = cameraViewPoint
```

При изменении точки обзора камеры меняется направление обзора относительно точки наблюдения. Точка наблюдения [CameraPosition.Point](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-point) не смещается, также не меняется угол наклона [CameraPosition.Tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-tilt) и угол поворота камеры [CameraPosition.Bearing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-bearing):

### visibleArea и visibleRect

У камеры есть два свойства, которые описывают геометрию видимой области, но делают это по-разному. [visibleRect](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/val-visible-rect) имеет тип [GeoRect](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.geo-rect) и всегда является прямоугольником. [visibleArea](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/val-visible-area) представляет собой произвольную геометрию. Проще всего увидеть на примере с разными углами наклона камеры относительно карты:

-   При наклоне 45° `visibleRect` и `visibleArea` не будут равны: `visibleRect` в данном случае будет больше, т.к. он должен быть прямоугольником и содержать в себе `visibleArea`.
    
    Синим цветом изображена `visibleArea`, красным – `visibleRect`.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/tilt_45.gif)
-   При наклоне 0° `visibleArea` и `visibleRect` будут совпадать, как видно из изменения цвета.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/tilt_0.gif)

### Определение попадания объекта в видимую область камеры

С помощью свойства [visibleArea](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/val-visible-area) мы можем получить область карты, которая попадает в камеру, в виде [Geometry](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.geometry). С помощью метода [intersects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.geometry/intersects) мы можем получить пересечение видимой области камеры с нужной нам геометрией:

```kotlin
// Узнать, попадает ли маркер в видимую область карты
// val marker: Marker
val markerGeometry: Geometry = PointGeometry(marker.position)

val intersects: Boolean = map.camera.visibleArea.intersects(markerGeometry)
```

## Поэтажные планы зданий

С помощью SDK вы можете отображать поэтажные планы зданий на карте и переключаться между этажами. Детальные поэтажные планы доступны только для определённых групп зданий (например, торговых центров). Чтобы начать работу, получите доступ к Places API и дополнительно к информации о поэтажных планах зданий. Подробнее см. в разделе [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start).

Основной объект для работы с поэтажными планами — класс [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru-dgis-sdk-map-indoormanager), который доступен через свойство карты [indoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru-dgis-sdk-map-map).

Чтобы получить информацию о поэтажных планах здания, которое в данный момент отображается на карте, используйте свойство `focusedBuilding` класса [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru-dgis-sdk-map-indoormanager) или подпишитесь на канал `focusedBuildingChannel`.

```kotlin
// Получить информацию о текущем здании с поэтажными планами
val currentBuilding = map.indoorManager.focusedBuilding

// Подписаться на изменения текущего здания
val connection = map.indoorManager.focusedBuildingChannel.connect { building ->
    if (building != null) {
        Log.d("APP", "Отображается здание с ID: ${building.id}")
        Log.d("APP", "Количество этажей: ${building.levels.size}")
        Log.d("APP", "Этаж по умолчанию: ${building.defaultLevelIndex}")
    } else {
        Log.d("APP", "Поэтажные планы не отображаются")
    }
}

// Отписаться от уведомлений
connection.close()
```

### Показ и скрытие поэтажных планов

Чтобы управлять отображением поэтажных планов, используйте метод `setIndoorState()` класса [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru-dgis-sdk-map-indoormanager):

```kotlin
// Показать поэтажные планы
map.indoorManager.setIndoorState(IndoorManagerState.ENABLED)

// Скрыть поэтажные планы
map.indoorManager.setIndoorState(IndoorManagerState.DISABLED)
```

### Переключение между этажами

Чтобы переключаться между этажами, укажите индекс нужного этажа в свойстве `activeLevelIndex` объекта [IndoorBuilding](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru-dgis-sdk-map-indoorbuilding):

```kotlin
// Получить информацию о текущем здании
val building = map.indoorManager.focusedBuilding

if (building != null) {
    // Получить информацию о всех этажах
    val levels = building.levels
    Log.d("APP", "Доступные этажи:")
    levels.forEachIndexed { index, levelInfo ->
        Log.d("APP", "Этаж $index: ${levelInfo.name}")
    }

    // Переключиться на первый этаж (индекс 0)
    building.activeLevelIndex = 0

    // Переключиться на последний этаж
    building.activeLevelIndex = (levels.size - 1).toLong()

    // Подписаться на изменения активного этажа
    val connection = building.activeLevelIndexChannel.connect { levelIndex ->
        val levelName = levels[levelIndex.toInt()].name
        Log.d("APP", "Активный этаж изменился на: $levelName")
    }
}
```

### Создание UI для управления этажами

Чтобы создать UI-элемент управления этажами, используйте модель [IndoorControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-control-model):

#### Для версии SDK 14.0.0 и выше

```kotlin
class IndoorControlActivity : AppCompatActivity() {

    private lateinit var mapViewModel: DefaultMapControllerViewModel
    private var indoorModel: IndoorControlModel? = null

    private var levelNamesConn: AutoCloseable? = null
    private var activeLevelConn: AutoCloseable? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_indoor_control_model_example)

        val sdkContext = initializeDGis(applicationContext)
        mapViewModel = DefaultMapControllerViewModel(sdkContext, MapControllerOptions())

        val mapView = MapView(this).also { view ->
            view.setMapControllerViewModel(mapViewModel)
        }
        findViewById<FrameLayout>(R.id.mapContainer).addView(mapView)

        lifecycleScope.launch {
            val map = mapViewModel.awaitMap()
            map.indoorManager.setIndoorState(IndoorManagerState.ENABLED)
            setupIndoorModel(map)
        }
    }

    private fun setupIndoorModel(map: Map) {
        indoorModel = IndoorControlModel(map).also { model ->
            levelNamesConn = model.levelNamesChannel.connect { names ->
                if (names.isNotEmpty()) showLevels(names) else hideLevels()
            }
            activeLevelConn = model.activeLevelIndexChannel.connect { idx ->
                idx?.toInt()?.let { highlightActive(it) }
            }

        }
    }

    private fun showLevels(levelNames: List<String>) {
        val container = findViewById<LinearLayout>(R.id.levelsContainer)
        container.visibility = View.VISIBLE
        container.removeAllViews()

        levelNames.forEachIndexed { index, name ->
            val btn = Button(this).apply {
                text = name
                isAllCaps = false
                setOnClickListener {
                    indoorModel?.activeLevelIndex = index.toLong()
                }
            }
            container.addView(btn)
        }
        indoorModel?.activeLevelIndex?.toInt()?.let { highlightActive(it) }
    }

    private fun highlightActive(activeIndex: Int) {
        val container = findViewById<LinearLayout>(R.id.levelsContainer)
        for (i in 0 until container.childCount) {
            val levelButton = container.getChildAt(i) as? Button ?: continue
            val isSelectedLevel = (i == activeIndex)
            levelButton.isSelected = isSelectedLevel
            levelButton.alpha = if (isSelectedLevel) 1f else 0.55f
        }
    }

    private fun hideLevels() {
        findViewById<LinearLayout>(R.id.levelsContainer).apply {
            removeAllViews()
            visibility = View.GONE
        }
    }

    override fun onDestroy() {
        levelNamesConn?.close()
        activeLevelConn?.close()
        indoorModel = null
        mapViewModel.close()
        super.onDestroy()
    }
}
```

#### Для версии SDK 13.x

```kotlin
class IndoorControlActivity : AppCompatActivity() {

    private var map: Map? = null
    private var indoorModel: IndoorControlModel? = null

    private var levelNamesConn: AutoCloseable? = null
    private var activeLevelConn: AutoCloseable? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_indoor_control_model_example)

        initializeDGis(applicationContext)

        val mapView = findViewById<MapView>(R.id.mapView)
        lifecycle.addObserver(mapView)

        mapView.getMapAsync {
            map = it
            it.indoorManager.setIndoorState(IndoorManagerState.ENABLED)
            setupIndoorModel(it)
        }
    }

    private fun setupIndoorModel(map: Map) {
        indoorModel = IndoorControlModel(map).also { model ->
            levelNamesConn = model.levelNamesChannel.connect { names ->
                if (names.isNotEmpty()) showLevels(names) else hideLevels()
            }
            activeLevelConn = model.activeLevelIndexChannel.connect { idx ->
                idx?.toInt()?.let { highlightActive(it) }
            }

        }
    }

    private fun showLevels(levelNames: List<String>) {
        val container = findViewById<LinearLayout>(R.id.levelsContainer)
        container.visibility = View.VISIBLE
        container.removeAllViews()

        levelNames.forEachIndexed { index, name ->
            val btn = Button(this).apply {
                text = name
                isAllCaps = false
                setOnClickListener {
                    indoorModel?.activeLevelIndex = index.toLong()
                }
            }
            container.addView(btn)
        }
        indoorModel?.activeLevelIndex?.toInt()?.let { highlightActive(it) }
    }

    private fun highlightActive(activeIndex: Int) {
        val container = findViewById<LinearLayout>(R.id.levelsContainer)
        for (i in 0 until container.childCount) {
            val levelButton = container.getChildAt(i) as? Button ?: continue
            val isSelectedLevel = (i == activeIndex)
            levelButton.isSelected = isSelectedLevel
            levelButton.alpha = if (isSelectedLevel) 1f else 0.55f
        }
    }

    private fun hideLevels() {
        findViewById<LinearLayout>(R.id.levelsContainer).apply {
            removeAllViews()
            visibility = View.GONE
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        levelNamesConn?.close()
        activeLevelConn?.close()
        indoorModel = null
        map?.close()
    }
}
```

### Выделение этажей

Чтобы выделить определённый этаж (например, с важными объектами), используйте свойство `markedLevels` модели [IndoorControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-control-model):

```kotlin
// Установить отмеченные этажи
val markedLevels = setOf(
    LevelId("level_1"),
    LevelId("level_3")
)
indoorControlModel.markedLevels = markedLevels

// Проверить, отмечен ли этаж
val isMarked = indoorControlModel.isLevelMarked(1) // true для этажа с индексом 1
```

## Пробки на карте

Чтобы отобразить слой пробок на карте, создайте источник данных [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.traffic-source) и передайте его в метод карты [addSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/add-source).

```kotlin
val trafficSource = TrafficSource(sdkContext)
map.addSource(trafficSource)
```

## Дорожные события на карте

Вы можете настроить отображение на карте дорожных событий из данных 2ГИС, а также добавить собственные события.

### Отображение событий на карте

Чтобы показать слой дорожных событий на карте, создайте источник данных [RoadEventSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.road-event-source) и добавьте его на карту с помощью метода карты [addSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/add-source):

```kotlin
val roadEventSource = RoadEventSource(sdkContext)
map.addSource(roadEventSource)
```

Чтобы удалить созданный источник данных и все связанные с ним объекты, вызовите метод карты [removeSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/remove-source):

```kotlin
map.removeSource(roadEventSource)
```

### Добавление события

Вы можете добавить собственное дорожное событие на карту, которое смогут увидеть все пользователи карт 2ГИС. Вы можете разместить событие на карте только в радиусе 2 км от своего текущего местоположения.

1.  Создайте экземпляр менеджера объектов [RoadEventManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager):
    
    #### Для версии SDK 13.0.0 и выше
    
    ```kotlin
    val roadEventManager = RoadEventManager.instance(context)
    ```
    
    #### Для версии SDK 12.x
    
    ```kotlin
    val roadEventManager = RoadEventManager(context)
    ```
    
2.  Добавьте событие одного из типов ниже (каждому типу соответствует своя иконка на карте):
    
    -   ДТП. Вызовите метод [createAccident()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager/create-accident) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.coordinates.geo-point)), затронутые полосы движения ([Lane](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.road-events.lane)) и текстовое описание события:
        
        ```kotlin
        val accidentLocation = GeoPoint(55.751244, 37.618423)
        val accidentLanes = EnumSet.of(Lane.LEFT, Lane.CENTER) // затронуты левая и средняя полосы движения
        val accidentFuture = roadEventManager.createAccident(
            location = accidentLocation,
            lanes = accidentLanes,
            description = "ДТП на левой полосе"
        )
        
        // Обработать результат
        accidentFuture.onResult { result ->
            if (result.isEvent) {
                println("Авария добавлена!")
            } else {
                println("Ошибка: ${result.match(event = { "" }, error = { it.toString() })}")
            }
        }
        ```
        
    -   Камера ГИБДД. Вызовите метод [createCamera()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager/create-camera) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.coordinates.geo-point)) и текстовое описание:
        
        ```kotlin
        val cameraLocation = GeoPoint(55.752220, 37.615560)
        val cameraFuture = roadEventManager.createCamera(
            location = cameraLocation,
            description = "Камера контроля скорости"
        )
        
        // Обработать результат
        cameraFuture.onResult { result ->
            if (result.isEvent) {
                println("Событие камеры успешно создано!")
            } else {
                println("Ошибка: ${result.match(event = { "" }, error = { it.toString() })}")
            }
        }
        ```
        
    -   Перекрытие дорожного движения. Вызовите метод [createRoadRestriction()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager/create-road-restriction) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.coordinates.geo-point)) и текстовое описание:
        
        ```kotlin
        val restrictionLocation = GeoPoint(55.753930, 37.620795)
        val restrictionFuture = roadEventManager.createRoadRestriction(
            location = restrictionLocation,
            description = "Дорога перекрыта для фестиваля"
        )
        
        // Обработать результат
        restrictionFuture.onResult { result ->
            if (result.isEvent) {
                println("Событие перекрытия успешно создано!")
            } else {
                println("Ошибка: ${result.match(event = { "" }, error = { it.toString() })}")
            }
        }
        ```
        
    -   Дорожные работы. Вызовите метод [createRoadWorks()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager/create-road-works) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.coordinates.geo-point)), затронутые полосы движения ([Lane](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.road-events.lane)) и текстовое описание события:
        
        ```kotlin
        val roadWorksLocation = GeoPoint(55.754800, 37.621000)
        val roadWorksLanes = EnumSet.of(Lane.RIGHT)  // затронута правая полоса движения
        val roadWorksFuture = roadEventManager.createRoadWorks(
            location = roadWorksLocation,
            lanes = roadWorksLanes,
            description = "Ремонт дорожного покрытия"
        )
        
        // Обработать результат
        roadWorksFuture.onResult { result ->
            if (result.isEvent) {
                println("Событие ремонта дороги успешно создано!")
            } else {
                println("Ошибка: ${result.match(event = { "" }, error = { it.toString() })}")
            }
        }
        ```
        
    -   Комментарий. Вызовите метод [createComment()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager/create-comment) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.coordinates.geo-point)) и текстовое описание:
        
        ```kotlin
        val commentLocation = GeoPoint(55.755000, 37.622000)
        val commentFuture = roadEventManager.createComment(
            location = commentLocation,
            description = "Осторожно, гололёд!"
        )
        
        // Обработать результат
        commentFuture.onResult { result ->
            if (result.isEvent) {
                println("Комментарий успешно создан!")
            } else {
                println("Ошибка: ${result.match(event = { "" }, error = { it.toString() })}")
            }
        }
        ```
        
    -   Другое событие. Вызовите метод [createOther()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager/create-other) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.coordinates.geo-point)), затронутые полосы движения ([Lane](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.road-events.lane)) и текстовое описание события:
        
        ```kotlin
        val otherLocation = GeoPoint(55.756000, 37.623000)
        val otherLanes = EnumSet.of(Lane.CENTER, Lane.RIGHT)   // затронуты средняя и правая полосы движения
        val otherFuture = roadEventManager.createOther(
            location = otherLocation,
            lanes = otherLanes,
            description = "Препятствие на дороге"
        )
        
        // Обработать результат
        otherFuture.onResult { result ->
            if (result.isEvent) {
                println("Другое событие успешно создано!")
            } else {
                println("Ошибка: ${result.match(event = { "" }, error = { it.toString() })}")
            }
        }
        ```
        

## Получение объектов по экранным координатам

Информацию об объектах на карте можно получить, используя пиксельные координаты. Для этого нужно вызвать метод карты [getRenderedObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/get-rendered-objects), указав координаты в пикселях и радиус в экранных миллиметрах (не более 30). Метод вернет отложенный результат ([Future](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.future)), содержащий информацию обо всех найденных объектах в указанном радиусе на видимой области карты (список [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rendered-object-info)).

Пример функции, которая принимает координаты нажатия на экран и передаёт их в метод `getRenderedObjects()`:

#### Для версии SDK 14.0.0 и выше

```kotlin
lifecycleScope.launch {
    val mapController = mapViewModel.awaitController()
    val map = mapController.map

    tapConnection = mapController.gestureRecognizer.tap.connect { point ->
        map.getRenderedObjects(point, ScreenDistance(5f)).onResult { renderedObjectInfos ->
            // Первый объект в списке — самый близкий к координатам
            for (renderedObjectInfo in renderedObjectInfos) {
                Log.d("APP", "Произвольные данные объекта: ${renderedObjectInfo.item.item.userData}")
            }
        }
    }
}
```

#### Для версии SDK 13.x

```kotlin
override fun onTap(point: ScreenPoint) {
    map.getRenderedObjects(point, ScreenDistance(5f)).onResult { renderedObjectInfos ->
        // Первый объект в списке — самый близкий к координатам
        for (renderedObjectInfo in renderedObjectInfos) {
            Log.d("APP", "Произвольные данные объекта: ${renderedObjectInfo.item.item.userData}")
        }
    }
}
```

Вы можете подписаться на события взаимодействия с объектами карты и получить [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rendered-object-info) для объекта, который находится ближе всего к точке касания.

#### Для версии SDK 14.0.0 и выше

Используйте [MapRenderedObjectObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-rendered-object-observer) в [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller):

```kotlin
...
fun onObjectTappedOrLongTouch(objInfo: RenderedObjectInfo) {
    Log.d("APP", "Произвольные данные объекта: ${objInfo.item.item.userData}")
}
...

lifecycleScope.launch {
    val mapController = mapViewModel.awaitController()

    objectTappedConnection = mapController.renderedObjectObserver.objectTapped.connect { objects ->
        objects.firstOrNull()?.let(::onObjectTappedOrLongTouch)
    }
    objectLongTouchConnection = mapController.renderedObjectObserver.objectLongTouched.connect { objects ->
        objects.firstOrNull()?.let(::onObjectTappedOrLongTouch)
    }
}
```

#### Для версии SDK 13.x

Кроме реализации интерфейса [TouchEventsObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/interface#ru.dgis.sdk.map.touch-events-observer), можно установить функцию обратного вызова [MapObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/typeAlias#ru.dgis.sdk.map.map-object-tapped-callback) для касания или долгого касания в [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/class#ru.dgis.sdk.map.map-view) с помощью методов [addObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/class#ru.dgis.sdk.map.map-view/use-custom-gesture-recognition-engine) и [addObjectLongTouchCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/13.6/class#ru.dgis.sdk.map.map-view/use-custom-gesture-recognition-engine).

```kotlin
...
fun onObjectTappedOrLongTouch(objInfo: RenderedObjectInfo) {
     Log.d("APP", "Произвольные данные объекта: ${objInfo.item.item.userData}")
}
...

mapView.addObjectTappedCallback(::onObjectTappedOrLongTouch)
mapView.addObjectLongTouchCallback(::onObjectTappedOrLongTouch)
```

## Размещение View на карте

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/view_on_map_android.gif)

Существует возможность разместить нативные view на карте с привязкой к конкретной позиции. Для этого используется [SnapToMapLayout](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.snap-to-map-layout), который содержит собственную реализацию класса [LayoutParams](https://developer.android.com/reference/android/view/ViewGroup.LayoutParams), позволяющую установить позицию view на карте.

Добавим `SnapToMapLayout` в макет:

```xml
<ru.dgis.sdk.map.MapView>
    ...
     <ru.dgis.sdk.map.SnapToMapLayout
            android:id="@+id/snapToMapLayout"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
</ru.dgis.sdk.map.MapView>
...
```

Для привязки view к позиции на карте, эту view необходимо добавлять внутрь `SnapToMapLayout`. При добавлении необходимо сконструировать `LayoutParams` с геокоординатой [GeoPointWithElevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.geo-point-with-elevation) и некоторыми другими параметрами:

```kotlin
val params = SnapToMapLayout.LayoutParams(
    // Ширина, используется WRAP_CONTENT
    width = ViewGroup.LayoutParams.WRAP_CONTENT,
    // Высота, используется WRAP_CONTENT
    height = ViewGroup.LayoutParams.WRAP_CONTENT,
    // Точка на карте, к которой осуществляется привязка
    position = GeoPointWithElevation(55.7, 37.6),
    // Точка на view, к которой осуществляется привязка
    // В данном случае — левый верхний угол View
    anchor = Anchor(0.0f, 0.0f),
    // Смещение по оси X или Y относительно верхней и левой границы соответственно
    offsetX = -15 * context.resources.displayMetrics.density,
    offsetY = -15 * context.resources.displayMetrics.density
)
```

Эти параметры необходимо передать, например, при вызове [addView()](https://developer.android.com/reference/kotlin/android/view/ViewGroup#addView\(android.view.View,%20android.view.ViewGroup.LayoutParams\)).

## Работа с жестами управления картой

Кастомизировать работу с жестами можно двумя способами:

-   Настроить существующие жесты.
-   Реализовать свой собственный механизм распознавания жестов.

### Настройка жестов

Из коробки управлять картой можно при помощи следующих жестов:

-   сдвиг карты в любом направлении одним пальцем;
-   сдвиг карты в любом направлении несколькими пальцами;
-   вращение карты двумя пальцами;
-   масштабирование карты двумя пальцами (щипок);
-   приближение карты двойным тапом;
-   отдаление карты тапом двумя пальцами;
-   масштабирование карты при помощи тап-тап-свайп жеста одним пальцем;
-   наклон камеры свайпом двумя пальцами вверх или вниз.

По умолчанию включены все жесты. При необходимости можно отключить какие-либо жесты при помощи [GestureManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager).

Получить `GestureManager` можно у распознавателя жестов карты.

#### Для версии SDK 14.0.0 и выше

```kotlin
lifecycleScope.launch {
    val mapController = mapViewModel.awaitController()
    gestureManager = mapController.gestureRecognizer.gestureManager!!
}
```

#### Для версии SDK 13.x

```kotlin
mapView.getMapAsync {
    gestureManager = mapView.gestureManager!!
}
```

Для активации жестов используйте метод [enableGesture()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/enable-gesture).

Для выключения жестов используйте метод [disableGesture()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/disable-gesture).

Для проверки выключен жест или нет используйте метод [gestureEnabled()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/gesture-enabled).

Для изменения настроек или получения информации о нескольких жестах за раз можно работать напрямую со свойством [enabledGestures](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/var-enabled-gestures).

Конкретный жест задаётся при помощи значений из [TransformGesture](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.transform-gesture). Значение [SCALING](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.transform-gesture/scaling) отвечает за всю группу жестов масштабирования карты. Отключить эти жесты по одному нельзя.

Пример отключения сдвига карты одним пальцем:

#### Для версии SDK 13.0.0 и выше

```kotlin
gestureManager.disableGesture(TransformGesture.SHIFT)
Log.d("GestureExample", "${gestureManager.enabledGestures}") // result 'D/GestureExample: [SCALING, ROTATION, MULTI_TOUCH_SHIFT, TILT]'
```

#### Для версии SDK 12.x

```kotlin
gestureManager.disableGesture(Gesture.SHIFT)
Log.d("GestureExample", "${gestureManager.enabledGestures}") // result 'D/GestureExample: [SCALING, ROTATION, MULTI_TOUCH_SHIFT, TILT]'
```

У некоторых жестов есть свой перечень настроек:

-   [MultiTouchRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.multi-touch-recognize-settings) для сдвига несколькими пальцами;
-   [RotationRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rotation-recognize-settings) для вращения;
-   [ScalingRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.scaling-recognize-settings) для масштабирования;
-   [TiltRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.tilt-recognize-settings) для наклона.

Подробнее о настройках можно прочитать на соответствующих страницах в документации. Объекты этих настроек доступны через свойства [GestureManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager).

Кроме настроек конкретного жеста, также существуют настройки поведения масштабирования и поворота карты. Можно настроить точку, относительно которой будут происходить операции поворота и масштабирования карты. По умолчанию эти операции работают относительно "центра масс" точек постановки пальцев. Это поведение можно сменить при помощи настройки [EventsProcessingSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/ru.dgis.sdk.map.EventsProcessingSettings). Настройку можно установить при помощи метода [setSettingsAboutMapPositionPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/set-settings-about-map-position-point).

Для управления одновременным срабатыванием нескольких жестов используется метод [setMutuallyExclusiveGestures()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/set-mutually-exclusive-gestures).

### Реализация собственного механизма распознавания жестов

Есть возможность заменить стандартный механизм распознавания жестов на пользовательский. Для этого нужно передать в `MapView` реализацию интерфейса [MapGestureRecognitionEngine](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-gesture-recognition-engine) в метод [useCustomGestureRecognitionEngine](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view/use-custom-gesture-recognition-engine).

У интерфейса есть 4 метода:

-   [resetRecognitionState()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-gesture-recognition-engine/reset-recognition-state), при вызове которого движок должен сбросить своё состояние на начальное. Вызывается в случаях, если какие-либо события (например, перелёты камеры) завершают работу с событиями управления карты.
-   [onDevicePpiChanged()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-gesture-recognition-engine/on-device-ppi-changed) оповещает об изменении ppi. Значение может использоваться для перевода дистанции из экранных точек в миллиметры.
-   [setMapEventSender()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-gesture-recognition-engine/set-map-event-sender) вызывается для передачи движку объекта, через который будут отправляться генерируемые события управления картой.
-   [processMotionEvent()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-gesture-recognition-engine/process-motion-event) вызывается для передачи в движок точек касания к экрану в [стандартом](https://developer.android.com/reference/android/view/MotionEvent.html) виде.

```kotlin
// Упрощённая реализация распознавателя жестов, умеющая определять только перемещение карты
class ExampleGestureRecognitionEngine : MapGestureRecognitionEngine {
    private var mapEventSender: MapEventSender? = null
    private var oldTouchPoint: ScreenPoint? = null
    private var origin: ScreenPoint? = null
    private fun findTouchPoint(event: MotionEvent): ScreenPoint? =
        if (event.actionMasked == MotionEvent.ACTION_CANCEL) {
            // Отменить жест
            null
        } else if (event.actionMasked == MotionEvent.ACTION_UP && event.pointerCount == 1) {
            // Поднят последний палец
            null
        } else if (event.pointerCount <= 0) {
            // Не зарегистрировано ни одного касания
            null
        } else {
            ScreenPoint(event.getX(0), event.getY(0))
        }
    override fun processMotionEvent(event: MotionEvent) : Boolean{
        val newTouchPoint = findTouchPoint(event)
        if (newTouchPoint != null) {
            if (oldTouchPoint != null) {
                mapEventSender!!.sendEvent(
                    DirectMapShiftEvent(
                        ScreenShift(
                            newTouchPoint.x - oldTouchPoint!!.x,
                            newTouchPoint.y - oldTouchPoint!!.y
                        ),
                        origin!!,
                        Duration.now()
                    )
                )
            } else {
                origin = newTouchPoint
                mapEventSender!!.sendEvent(DirectMapControlBeginEvent())
            }
        } else {
            origin = null
            mapEventSender!!.sendEvent(DirectMapControlEndEvent(Duration.now()))
        }
        oldTouchPoint = newTouchPoint
        return true
    }
    override fun resetRecognitionState() {
        origin = null
        oldTouchPoint = null
    }
    override fun onDevicePpiChanged(devicePpi: DevicePpi) {}
    override fun setMapEventSender(mapEventSender: MapEventSender) {
        this.mapEventSender = mapEventSender
    }
    override fun close() {}
}
```

Задача движка состоит в том, чтобы преобразовывать касания к экрану в события управления картой. Движок работает с событиями прямого управления картой. Все такие события представлены классами, имя которых начинается с `DirectMap`. Всего таких событий шесть:

-   [DirectMapControlBeginEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.direct-map-control-begin-event)
-   [DirectMapControlEndEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.direct-map-control-end-event)
-   [DirectMapShiftEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.direct-map-shift-event)
-   [DirectMapRotationEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.direct-map-rotation-event)
-   [DirectMapScalingEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.direct-map-scaling-event)
-   [DirectMapTiltEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.direct-map-tilt-event)

Подробности о событии можно узнать в его описании. Нужно помнить, что для работы событий прямого управления картой необходимо использовать события-сигналы о начале и окончании последовательности событий (даже если генерируется всего одно событие).
