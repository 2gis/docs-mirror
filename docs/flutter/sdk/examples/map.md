# Карта

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map

## Создание карты

Чтобы создать карту, добавьте [MapWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidget-class.html) в ваше дерево:

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

class SimpleMapScreen extends StatelessWidget {
  const SimpleMapScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final sdkContext = sdk.DGis.initialize();

    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: sdk.MapWidget(
        sdkContext: sdkContext,
        mapOptions: sdk.MapOptions(),
      ),
    );
  }
}
```

Основным объектом для управления картой является [MapWidgetController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidgetController-class.html). Внутри `MapWidget` он будет приватным, поэтому для получения доступа к нему рекомендуется создать его вручную и передать в `MapWidget` параметром:

```dart
class SimpleMapScreen extends StatelessWidget {
  const SimpleMapScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final sdk.Context sdkContext = sdk.DGis.initialize();
    final sdk.MapWidgetController mapWidgetController = sdk.MapWidgetController();

    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: sdk.MapWidget(
        sdkContext: sdkContext,
        mapOptions: sdk.MapOptions(),
        controller: mapWidgetController,
      ),
    );
  }
}
```

Объект карты ([Map](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map-class.html)) можно получить, вызвав метод [getMapAsync()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidgetController/getMapAsync.html). Этот метод работает асинхронно, поэтому его безопасно вызывать в любой момент жизненного цикла, начиная с `initState()`.

Другие действия с картой можно выполнить внутри метода `getMapAsync()`, т. к. это первый момент, когда карта становится доступна. Все операции с картой, которые описаны в этом разделе далее, подразумевают, что карта уже проинициализирована, а все вызовы происходят внутри метода.

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

sdk.Map? sdkMap = null;

@override
initState() {
  super.initState();
  mapWidgetController.getMapAsync((map) {
    sdkMap = map;
  });
}
```

### Источники данных для карты

В некоторых случаях для добавления объектов на карту нужно создать источник данных. Источники данных добавляются на карту вместо объектов, выступают в роли менеджеров объектов и используются для последующей работы с ними.

Типы источников данных: движущиеся маркеры, маршруты с отображением текущей загруженности дорог, произвольные геометрические фигуры и т. д. Для каждого типа данных существует свой класс.

В общем случае работа с источниками данных выглядит следующим образом:

```dart
// Создать источник данных
final sdk.MyLocationMapObjectSource locationSource = sdk.MyLocationMapObjectSource(sdkContext);

// Добавить источник данных на карту
map?.addSource(locationSource);
```

Чтобы удалить созданный источник данных и все связанные с ним объекты, нужно вызвать метод карты [removeSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/removeSource.html):

```dart
map?.removeSource(locationSource);
```

Список активных источников данных можно получить, используя свойство [map.sources](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/sources.html).

#### Источник данных о 3D-рельефе

Источник данных о 3D-рельефе создаётся с помощью метода [DgisSource.createReliefDgisSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSource/createReliefDgisSource.html). Данные 2ГИС о рельефе доступны в следующих регионах:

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
        
    8.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#flutter-sdk).
        
3.  Создайте объект [RasterUrlTemplate](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RasterUrlTemplate-class.html) и передайте в него URL-адрес источника растровых тайлов в виде объекта [DefaultRasterUrlTemplate](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DefaultRasterUrlTemplate-class.html) или [WmsRasterUrlTemplate](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WmsRasterUrlTemplate-class.html) (для стандарта WMS). Пример подключения Raster Tiles API:
    
    ```dart
    final sourceTemplate = RasterUrlTemplate.defaultSource(
        DefaultRasterUrlTemplate('https://tile{n}.maps.2gis.com/v2/tiles/{tileset}/{z}/{x}/{y}.png?key={key}'),
    );
    ```
    
4.  Создайте источник данных с помощью [RasterTileSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RasterTileSource-class.html), укажите идентификатор созданного слоя в параметре `sublayerName` и созданный объект `RasterUrlTemplate` в параметре `sourceTemplate`:
    
    ```dart
    final rasterSource = RasterTileSource(
        context: sdkContext,
        sublayerName: 'my_raster_layer',
        sourceTemplate: sourceTemplate,
    );
    ```
    
5.  Добавьте источник на карту:
    
    ```dart
    map.addSource(rasterSource);
    ```
    

### Офлайн-режим

Чтобы настроить карту для работы в офлайн-режиме:

1.  Выполните [подготовительные шаги](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/start#offline-mode), чтобы карта могла работать с предзагруженными данными.
    
2.  Добавьте источник данных для карты. Для этого в функции [createDgisSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSource/createDgisSource.html) установите параметру `workingMode` одно из следующих значений:
    
    -   `OFFLINE` — чтобы всегда использовать только предварительно загруженные данные.
    -   `HYBRID_ONLINE_FIRST` — чтобы преимущественно использовать онлайн-данные с серверов 2ГИС. Предзагруженные данные используются, только когда они совпадают с онлайн-данными или когда данные с серверов получить невозможно.
    -   `HYBRID_OFFLINE_FIRST` — чтобы преимущественно использовать предзагруженные данные. Онлайн-данные с серверов 2ГИС используются, только когда отсутствуют предзагруженные данные.
    
    ```dart
    final dgisSource = sdk.DgisSource.createDgisSource(
      sdkContext,
      sdk.DgisSourceWorkingMode.hybridOfflineFirst,
    );
    ```
    
3.  При создании карты укажите созданный источник в [MapOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapOptions-class.html):
    
    ```dart
    final  mapOptions = sdk.MapOptions(sources: [dgisSource]);
    
    // Теперь MapOptions можно передать в MapWidget
    sdk.MapWidget(
      sdkContext: sdkContext,
      mapOptions: mapOptions,
      controller: mapWidgetController,
    );
    ```
    

## Добавление объектов

Для добавления динамических объектов на карту (маркеров, линий, кругов, многоугольников) нужно создать менеджер объектов ([MapObjectManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager-class.html)), указав объект карты. При удалении менеджера объектов удаляются все связанные с ним объекты на карте, поэтому его нужно сохранить в activity.

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.MapObjectManager mapObjectManager = sdk.MapObjectManager(map)
```

Для добавления объектов используются методы [addObject()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/addObject.html) и [addObjects()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/addObjects.html). Для каждого динамического объекта можно указать поле `userData`, которое будет хранить произвольные данные, связанные с объектом. Настройки объектов можно менять после их создания.

Для удаления объектов используются методы [removeObject()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/removeObject.html) и [removeObjects()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/removeObjects.html). Чтобы удалить все объекты, можно использовать метод `removeAll()`.

> [!NOTE]
>
> **Сохранение объектов на карте**
>
> [MapObjectManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager-class.html) — это контейнер объектов. Пока объекты нужны на карте, `MapObjectManager` необходимо сохранять на уровне класса.

### Маркер

Чтобы добавить маркер на карту, нужно создать объект [Marker](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Marker-class.html), указав нужные настройки в [MarkerOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MarkerOptions-class.html), и передать его в вызов `addObject()` менеджера объектов.

Единственный обязательный параметр — координаты маркера (`position`).

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.Marker marker = sdk.Marker(
    sdk.MarkerOptions(
        position: sdk.GeoPointWithElevation(
          latitude: sdk.Latitude(55.752425),
          longitude: sdk.Longitude(37.613983),
        )
      ),
    );
    mapObjectManager.addObject(marker);
```

Чтобы создать иконку маркера, нужно указать объект [Image](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Image-class.html) в качестве параметра `icon`. Создать `Image` можно с помощью следующих функций:

-   [loadLottieFromAsset()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ImageLoader/loadLottieFromAsset.html)
-   [loadLottieFromFile()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ImageLoader/loadLottieFromFile.html)
-   [loadPngFromAsset()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ImageLoader/loadPngFromAsset.html)
-   [loadPngFromFile()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ImageLoader/loadPngFromFile.html)
-   [loadSVGFromAsset()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ImageLoader/loadSVGFromAsset.html)
-   [loadSVGFromFile()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ImageLoader/loadSVGFromFile.html)

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.ImageLoader loader = sdk.ImageLoader(_sdkContext);
final sdk.Image icon = loader.loadSVGFromAsset("assets/icons/bridge.svg");

final marker = sdk.Marker(
  sdk.MarkerOptions(
    position: sdk.GeoPointWithElevation(
      latitude: sdk.Latitude(55.752425),
      longitude: sdk.Longitude(37.613983),
      icon = icon
    )
  ),
);
```

Чтобы изменить настройки уже созданного маркера, установите новые значения для параметров объекта `Marker`: cм. полный список доступных параметров в описании [Marker](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Marker-class.html).

```dart
// Изменить позицию маркера
marker.position = const sdk.GeoPointWithElevation(
  latitude: sdk.Latitude(55.74460317215391),
  longitude: sdk.Longitude(37.63435363769531),
);

// Изменить иконку
late sdk.ImageLoader loader;
marker.icon = loader.loadSVGFromAsset("Path to SVG");

// Изменить точку привязки иконки
marker.anchor = const sdk.Anchor(x:0.5, y:0.5);

// Изменить прозрачность иконки
marker.iconOpacity = const sdk.Opacity(0.5);

// Изменить подпись маркера
marker.text = 'Text';

// Изменить стиль подписи
marker.textStyle = sdk.TextStyle();

// Изменить флаг перемещаемости маркера
marker.isDraggable = false;

// Изменить целевую ширину маркера
marker.iconWidth = const sdk.LogicalPixel(10);

// Изменить угол поворота маркера на карте относительно направления на север
marker.iconMapDirection = sdk.MapDirection(0.5);

// Изменить флаг анимации для появления маркера
marker.animatedAppearance = true;
```

### Линия

Чтобы нарисовать на карте линию (полилинию), создайте объект [Polyline](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polyline-class.html), укажите настройки линии в [PolylineOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolylineOptions-class.html) и передайте объект в метод `addObject()` менеджера объектов.

Вы можете указать координаты вершин линии и настроить её ширину, цвет и другие параметры.

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

// Координаты вершин линии
final sdk.GeoPoint point1 = sdk.GeoPoint(latitude: sdk.Latitude(55.7513), longitude: sdk.Longitude(37.6236));
final sdk.GeoPoint point2 = sdk.GeoPoint(latitude: sdk.Latitude(55.7405), longitude: sdk.Longitude(37.6235));
final sdk.GeoPoint point3 = sdk.GeoPoint(latitude: sdk.Latitude(55.7439), longitude: sdk.Longitude(37.6506));
final List<sdk.GeoPoint> geopoints = <sdk.GeoPoint>[point1, point2, point3];

// Создать линию
final sdk.Polyline polyline = sdk.Polyline(
  sdk.PolylineOptions(
    points: geopoints,
    width: const sdk.LogicalPixel(2),
    color: sdk.Color(0xFFFF0000),
  ),
);

// Добавить линию на карту
mapObjectManager.addObject(polyline);
```

Чтобы изменить настройки созданной линии, установите новые значения для параметров объекта `Polyline`: см. полный список доступных параметров в описании [Polyline](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polyline-class.html).

```dart
// Изменить координаты вершин линии
final sdk.GeoPoint point1 = sdk.GeoPoint(latitude: sdk.Latitude(54.7513), longitude: sdk.Longitude(36.6236));
final sdk.GeoPoint point2 = sdk.GeoPoint(latitude: sdk.Latitude(54.7405), longitude: sdk.Longitude(36.6235));
final sdk.GeoPoint point3 = sdk.GeoPoint(latitude: sdk.Latitude(54.7439), longitude: sdk.Longitude(36.6506));
final List<sdk.GeoPoint> newPoints = <sdk.GeoPoint>[point1, point2, point3];
polyline.points = newPoints;

// Изменить толщину линии
polyline.width = const sdk.LogicalPixel(10);

// Изменить цвет линии
polyline.color = sdk.Color(Colors.black.value);

// Стереть часть линии
polyline.erasedPart = 0.1;

// Изменить параметры пунктирной линии
polyline.dashedPolylineOptions = const sdk.DashedPolylineOptions(
    dashLength: sdk.LogicalPixel(5),
    dashSpaceLength: sdk.LogicalPixel(5),
);
```

Чтобы сделать линию градиентной, укажите параметры градиента в свойстве [GradientPolylineOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polyline/gradientPolylineOptions.html) объекта `Polyline`.

Например, линия из трёх точек образует два сегмента. Чтобы окрасить первый сегмент в красный цвет, а второй — в зелёный, создайте палитру из трёх цветов (красный, жёлтый и зелёный) и укажите индексы этих цветов для каждого сегмента линии (0 — для красного цвета, 2 — для зелёного). Количество индексов должно быть равно количеству сегментов (количество точек минус 1). Переход между сегментами будет плавным градиентом через жёлтый цвет, так как он находится между красным и зелёным в палитре.

Длина перехода между цветами задаётся через параметр `gradientLength`: чем больше значение, тем плавнее переход между цветами.

```dart
// Палитра цветов для градиента
final colors = <sdk.Color>[
    sdk.Color(0xFFFF0000),   // Красный (индекс 0)
    sdk.Color(0xFFFFFF00),   // Жёлтый (индекс 1)
    sdk.Color(0xFF00FF00),   // Зелёный (индекс 2)
];

// Индексы цветов для каждого сегмента линии
final colorIndices = Uint8List.fromList([0, 2]);

// Изменить параметры градиентной линии
polyline.gradientPolylineOptions = sdk.GradientPolylineOptions(
    borderWidth: const sdk.LogicalPixel(10),       // Ширина границы линии
    secondBorderWidth: const sdk.LogicalPixel(5),  // Ширина второй границы линии
    gradientLength: const sdk.LogicalPixel(10),    // Длина градиентного перехода между цветами
    borderColor: sdk.Color(0xFFFF0000),            // Цвет границы линии
    secondBorderColor: sdk.Color(0xFF00FF00),      // Цвет второй границы линии
    colors: colors,                                // Палитра цветов линии
    colorIndices: colorIndices,                    // Индексы цветов линии
);
```

### Многоугольник

Чтобы нарисовать на карте многоугольник, нужно создать объект [Polygon](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polygon-class.html), указав нужные настройки в [PolygonOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolygonOptions-class.html), и передать его в вызов `addObject()` менеджера объектов.

Координаты для многоугольника указываются в виде двумерного списка. Первый вложенный список должен содержать координаты основных вершин многоугольника. Остальные вложенные списки не обязательны и могут быть заданы для того, чтобы создать вырез внутри многоугольника (один дополнительный список — один вырез в виде многоугольника).

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.GeoPoint point1 = sdk.GeoPoint(latitude: sdk.Latitude(55.7), longitude: sdk.Longitude(37.6));
final sdk.GeoPoint point2 = sdk.GeoPoint(latitude: sdk.Latitude(55.8), longitude: sdk.Longitude(37.7));
final sdk.GeoPoint point3 = sdk.GeoPoint(latitude: sdk.Latitude(55.9), longitude: sdk.Longitude(37.8));
final sdk.GeoPoint countor = <sdk.GeoPoint>[point1,point2,point3];
final sdk.GeoPoint point4 = sdk.GeoPoint(latitude: sdk.Latitude(55.7), longitude: sdk.Longitude(37.6));
final sdk.GeoPoint point5 = sdk.GeoPoint(latitude: sdk.Latitude(55.8), longitude: sdk.Longitude(37.7));
final sdk.GeoPoint point6 = sdk.GeoPoint(latitude: sdk.Latitude(55.9), longitude: sdk.Longitude(37.8));
final sdk.GeoPoint points = <sdk.GeoPoint>[point4,point5,point6];

final sdk.Polygon polygon = sdk.Polygon(
  sdk.PolygonOptions(
    contours: [countor,points],
    strokeWidth: sdk.LogicalPixel(5),
  ),
);
mapObjectManager.addObject(polygon);
```

Чтобы изменить настройки уже созданного многоугольника, установите новые значения для параметров объекта `Polygon`: cм. полный список доступных параметров в описании [Polygon](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polygon-class.html).

```dart
// Изменить вершины многоугольника
polygon.contours = [contour, points];

// Изменить цвет заливки многоугольника
polygon.color = sdk.Color(Colors.black.value);

// Изменить толщину границы многоугольника
polygon.strokeWidth = sdk.LogicalPixel(10);

// Изменить цвет границы многоугольника
polygon.strokeColor = sdk.Color(Colors.black.value);
```

### Окружность

Чтобы нарисовать на карте окружность, создайте объект [Circle](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Circle-class.html), указав нужные настройки в [CircleOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CircleOptions-class.html), и передайте его в метод `addObject()` менеджера объектов:

```dart
// Настройки окружности
final circle = sdk.Circle(
  const sdk.CircleOptions(
    position: sdk.GeoPoint(latitude: sdk.Latitude(10),longitude: sdk.Longitude(10)),
    radius: sdk.Meter(10)
  )
);

// Создать и добавить окружность
mapObjectManager.addObject(circle);
```

Чтобы изменить настройки уже созданной окружности, установите новые значения для параметров объекта `Circle`: cм. полный список доступных параметров в описании [Circle](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Circle-class.html).

```dart
// Изменить центр окружности
circle.position = sdk.GeoPoint(latitude: sdk.Latitude(55.752425),longitude: sdk.Longitude(37.613983));

// Изменить радиус окружности
circle.radius = sdk.Meter(10);

// Изменить цвет заливки окружности
circle.color = sdk.Color(Colors.black.value);

// Изменить толщину границы окружности
circle.strokeWidth = sdk.LogicalPixel(12);

// Изменить цвет границы окружности
circle.strokeColor = sdk.Color(Colors.black.value);
```

### 3D-модели

#### Требования и рекомендации

Для оптимальной производительности карты и корректного отображения трёхмерных моделей на карте следуйте требованиям и рекомендациям.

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
-   Цвета: если вы не настраиваете собственные стили карты, а просто загружаете модели, рекомендуется, чтобы цвета текстуры моделей сочетались с цветами карты 2ГИС.
-   Сжатие: рекомендуется использовать алгоритм [Draco](https://google.github.io/draco/) для сжатия моделей.
-   Матричные анимации: поддерживаются, но использование снижает производительность карты.
-   Модель освещения PBR: поддерживается, но использование снижает производительность карты.
-   Локальные трансформации: локальные [трансформации](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#transformations) (перемещения, вращения и масштабирования) поддерживаются, но снижают производительность карты.

#### Добавление моделей

Чтобы добавить на карту 3D-модель:

1.  Преобразуйте модель в объект [ModelData](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelData-class.html), который будет использоваться в SDK, с помощью метода [ModelLoader.loadFromAsset()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelLoader/loadFromAsset.html):
    
    ```dart
    final modelData = await sdk.ModelLoader(sdkContext).loadFromAsset('assets/models/model.glb'); // инициализация ModelData из файла модели
    ```
    
2.  Создайте объект [ModelSize](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelSize-class.html) и укажите размер модели одним из способов:
    
    -   Чтобы задать постоянный размер модели, который не будет изменяться при изменении масштаба карты, используйте метод `logicalPixel()` и укажите размер в логических пикселях:
        
        ```dart
        final size = sdk.ModelSize.logicalPixel(const sdk.LogicalPixel(256));
        ```
        
    -   Чтобы задать размер, который будет зависеть от масштаба карты (при отдалении модель будет становиться меньше и наоборот), используйте метод `scale()` и укажите коэффициент масштабирования модели [ModelScale](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelScale-class.html):
        
        ```dart
        final size = sdk.ModelSize.scale(const sdk.ModelScale(0.5));
        ```
        
3.  Создайте объект [ModelMapObject](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelMapObject-class.html), указав нужные настройки в [ModelMapObjectOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelMapObjectOptions-class.html), и передайте его в метод `addObject()` менеджера объектов:
    
    ```dart
    // Настроить параметры 3D-модели
    final model = sdk.ModelMapObject(
      sdk.ModelMapObjectOptions(
        position: const sdk.GeoPointWithElevation(
          latitude: sdk.Latitude(55.752425),
          longitude: sdk.Longitude(37.613983),
        ),
        data: modelData,
        size: size,
        mapDirection: const sdk.MapDirection(0.5),
        opacity: const sdk.Opacity(1.0),
        visible: true,
      ),
    );
    
    // Создать и добавить 3D-модель на карту
    mapObjectManager.addObject(model);
    ```
    

Чтобы изменить настройки уже добавленной модели, установите новые значения для параметров объекта `ModelMapObject`: cм. полный список доступных параметров в описании [ModelMapObject](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelMapObject-class.html).

```dart
// Изменить координаты центра 3D-модели
model.position = const sdk.GeoPointWithElevation(
  latitude: sdk.Latitude(55.74460317215391),
  longitude: sdk.Longitude(37.63435363769531),
);

// Изменить прозрачность 3D-модели
model.opacity = const sdk.Opacity(0.5);

// Изменить постоянный размер 3D-модели
model.size = sdk.ModelSize.logicalPixel(const sdk.LogicalPixel(128));

// Изменить коэффициент масштабирования 3D-модели
model.size = sdk.ModelSize.scale(const sdk.ModelScale(1.0));

// Изменить угол поворота 3D-модели
model.mapDirection = const sdk.MapDirection(0.5);

// Изменить настройки анимации 3D-модели
model.animationSettings = sdk.AnimationSettings();
```

### Добавление нескольких объектов

Если на карту необходимо добавить коллекцию объектов, то добавление через метод `addObject` в цикле по всей коллекции приведет к потере производительности. Для добавления коллекции объектов нужно сначала подготовить всю коллекцию и добавить её через метод [addObjects](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/addObjects.html):

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

// Подготовить коллекцию объектов
final List<sdk.Marker> markers = [];
final sdk.MarkerOptions markerOptions = sdk.MarkerOptions(
    <params>
  );

markers.add(sdk.Marker(markerOptions));

// Добавить коллекцию объектов на карту
mapObjectManager.addObjects(markers)
```

### Кластеризация

Кластеризация — это визуальная группировка близко расположенных друг к другу объектов (маркеров) в один кластер при уменьшении масштаба карты. Группировка происходит постепенно: чем меньше масштаб карты, тем меньше кластеров. Кластер отображается как маркер с цифрой, соответствующей количеству объектов в кластере.

Чтобы добавить на карту маркеры в режиме кластеризации, создайте менеджер объектов ([MapObjectManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager-class.html)) с помощью метода [MapObjectManager.withClustering()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/withClustering.html) и укажите следующие свойства:

-   Экземпляр карты (`map`).
-   Минимальное расстояние между маркерами в логических пикселях на уровнях масштабирования, при которых работает кластеризация (`logicalPixel`).
-   Уровень масштабирования, при котором и выше видны только отдельные маркеры, без кластеров (`maxZoom`).
-   Уровень масштабирования, при котором и ниже перестают формироваться новые кластеры (`minZoom`).
-   Пользовательскую реализацию протокола [SimpleClusterRenderer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SimpleClusterRenderer-class.html), который используется для кастомизации кластеров в [MapObjectManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager-class.html).

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

class SimpleClusterRendererImpl implements sdk.SimpleClusterRenderer {
  final sdk.Image image;
  int idx = 0;

  SimpleClusterRendererImpl({
    required this.image,
  });

  @override
  sdk.SimpleClusterOptions renderCluster(sdk.SimpleClusterObject cluster) {
    final int objectCount = cluster.objectCount;
    final sdk.MapDirection? iconMapDirection =
        objectCount < 5 ? const sdk.MapDirection(45) : null;
    idx += 1;

    const double baseSize = 30.0;
    final double sizeMultiplier = 1.0 + (objectCount / 50.0);
    final double iconSize = min(baseSize * sizeMultiplier, 100);

    return sdk.SimpleClusterOptions(
      icon: image,
      iconMapDirection: iconMapDirection,
      text: objectCount.toString(),
      iconWidth: sdk.LogicalPixel(iconSize),
      userData: idx,
      zIndex: const sdk.ZIndex(1),
    );
  }
}

clusterRenderer ??= SimpleClusterRendererImpl(
  image: loader.loadSVGFromAsset("assets/icons/bridge.svg"),
);

mapObjectManager = sdk.MapObjectManager.withClustering(
  map,
  const sdk.LogicalPixel(80.0),
  const sdk.Zoom(19.0),
  const sdk.Zoom(8.0),
  clusterRenderer
);
```

После создания менеджера объектов с кластеризацией вы можете [добавлять маркеры](#add-objects) обычными способами через `addObject()` или `addObjects()`.

### Генерализация

Генерализация — это визуальная группировка близко расположенных друг к другу объектов (маркеров) так, что при уменьшении масштаба карты вместо нескольких маркеров отображается один «ключевой». Группировка происходит постепенно: чем меньше масштаб карты, тем меньше групп.

Чтобы добавить на карту маркеры в режиме генерализации, создайте менеджер объектов ([MapObjectManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager-class.html)) с помощью метода [MapObjectManager.withGeneralization()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/withGeneralization.html) и укажите следующие свойства:

-   Экземпляр карты (`map`).
-   Минимальное расстояние между маркерами в логических пикселях на уровнях масштабирования, при которых работает генерализация (`logicalPixel`).
-   Уровень масштабирования, при котором и выше видны только отдельные маркеры, без групп (`maxZoom`).
-   Уровень масштабирования, при котором и ниже перестают формироваться новые группы (`minZoom`).

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

mapObjectManager = sdk.MapObjectManager.withGeneralization(
  map,
  const sdk.LogicalPixel(80.0),
  const sdk.Zoom(19.0),
  const sdk.Zoom(8.0)
);
```

После создания менеджера объектов с генерализацией вы можете [добавлять маркеры](#add-objects) обычными способами через `addObject()` или `addObjects()`.

## Изменение маркера геопозиции

Вы можете заменить стандартный маркер геопозиции на карте на пользовательскую 3D-модель. См. требования к загружаемым моделям в разделе [3D-модели](#3d-models).

Установите пользовательский маркер геопозиции одним из способов:

#### Через API

1.  Преобразуйте подготовленную 3D-модель в объект [ModelData](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelData-class.html) с помощью метода [ModelLoader.loadFromAsset()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelLoader/loadFromAsset.html):
    
    ```dart
    final modelData = await sdk.ModelLoader(sdkContext).loadFromAsset('assets/models/model.glb');
    ```
    
2.  Добавьте на карту источник данных о геопозиции с помощью объекта [MyLocationMapObjectSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MyLocationMapObjectSource-class.html) и установите тип маркера `model` в параметре `markerType`:
    
    ```dart
    final locationSource = sdk.MyLocationMapObjectSource(
      sdkContext,
      sdk.MyLocationControllerSettings(),
      sdk.MyLocationMapObjectMarkerType.model,
    );
    map?.addSource(locationSource);
    ```
    
3.  Установите 3D-модель с помощью метода [setModelData()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MyLocationMapObject/setModelData.html):
    
    ```dart
    locationSource.setModelData(modelData);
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
    
7.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#flutter-sdk).
    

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
        
    8.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#flutter-sdk).
        
2.  Создайте динамический объект с помощью [GeometryMapObjectBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeometryMapObjectBuilder-class.html) и укажите идентификатор созданного слоя в методе `setObjectAttribute()`. Например, чтобы добавить объект в виде точки:
    
    ```dart
    final geometryObject = sdk.GeometryMapObjectBuilder()
      ..setGeometry(sdk.PointGeometry(point)) // Геометрия в виде точки
      ..setObjectAttribute('db_sublayer', sdk.AttributeValue.string('my_object_layer'))
      ..createObject();   // Создать объект
    ```
    
3.  Чтобы объект отобразился на карте, добавьте его в источник данных:
    
    1.  Создайте источник:
        
        ```dart
        final geometrySource = sdk.GeometryMapObjectSourceBuilder(sdkContext).createSource();
        ```
        
    2.  Добавьте источник на карту:
        
        ```dart
        map.addSource(geometrySource);
        ```
        
    3.  Добавьте созданный объект в источник:
        
        ```dart
        geometrySource.addObject(geometryObject);
        ```
        

## Выделение объектов

### Настройка стилей

Для того, чтобы объекты на карте визуально реагировали на их выделение, в стилях необходимо настроить разный внешний вид слоя с помощью функции **Добавить зависимость от состояния** для всех необходимых свойств (иконка, шрифт, цвет и т. д.):

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_state_dependency.png)

Настройки свойства выделенного объекта находятся во вкладке **Выделенное состояние**:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_state_selected.png)

### Выделение объектов по нажатию на карту

Получите информацию об объектах, попадающих в область нажатия, с помощью метода [getRenderedObjects()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/getRenderedObjects.html), как в примере [Получение объектов по экранным координатам](#getting-objects-using-screen-coordinates).

Чтобы выделить объекты, вызовите метод [setHighlighted()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSource/setHighlighted.html), который получает на вход список идентификаторов справочника изменяемых объектов [DgisObjectId](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSource-class.html). Внутри метода `getRenderedObjects()` можно получить данные, необходимые для использования этого метода, например источник данных объектов и их идентификаторы:

#### Для версии SDK 14.0.0 и выше

```dart
mapWidgetController
    .addObjectTappedCallback((sdk.RenderedObjectInfo info) async {
  // Получить ближайший к месту нажатия объект внутри установленного радиуса
  final sdk.RenderedObject obj = info.item;

  // В этом примере нужно найти информацию о выбранном объекте в справочнике
  // Для этого убедитесь, что тип этого объекта может быть найден
  if (obj.source is sdk.DgisSource && obj.item is sdk.DgisMapObject) {
    final source = obj.source as sdk.DgisSource;

    // Поиск
    final foundObjects =
        await sdk.SearchManager.createOnlineManager(sdkContext)
            .searchByDirectoryObjectIds([(obj.item as sdk.DgisMapObject).id])
            .value;
    final foundObject = foundObjects.isEmpty ? null : foundObjects.first;

    final entranceIds =
        foundObject?.entrances.map((entrance) => entrance.id).toList() ??
            List.empty();

    // Снять выделение с выбранных ранее объектов
    source
      ..setHighlighted(source.highlightedObjects, false)
      // Выделить полученные объекты и входы
      ..setHighlighted(entranceIds, true);
  }
});
```

#### Для версии SDK 13.x

```dart
mapWidgetController
    .addObjectTappedCallback((sdk.RenderedObjectInfo info) async {
  // Получить ближайший к месту нажатия объект внутри установленного радиуса
  final sdk.RenderedObject obj = info.item;

  // В этом примере нужно найти информацию о выбранном объекте в справочнике
  // Для этого убедитесь, что тип этого объекта может быть найден
  if (obj.source is sdk.DgisSource && obj.item is sdk.DgisMapObject) {
    final source = obj.source as sdk.DgisSource;

    // Поиск
    final foundObject =
        await sdk.SearchManager.createOnlineManager(sdkContext)
            .searchByDirectoryObjectId((obj.item as sdk.DgisMapObject).id)
            .value;

    final entranceIds =
        foundObject?.entrances.map((entrance) => entrance.id).toList() ??
            List.empty();

    // Снять выделение с выбранных ранее объектов
    source
      ..setHighlighted(source.highlightedObjects, false)
      // Выделить полученные объекты и входы
      ..setHighlighted(entranceIds, true);
  }
});
```

## Управление камерой

Для работы с камерой используется объект [Camera](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Camera-class.html), доступный через свойство `map.camera`.

### Перелёт

Чтобы запустить анимацию перелёта камеры, нужно вызвать метод `move()` и указать параметры перелёта:

-   `position` — конечная позиция камеры (координаты и уровень приближения). Дополнительно можно указать наклон и поворот камеры ([CameraPosition](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition-class.html)).
-   `time` — продолжительность перелёта в секундах (`Duration`).
-   `animationType` — тип анимации ([CameraAnimationType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraAnimationType.html)).

Функция `move()` возвращает объект `Future`, который можно использовать, чтобы обработать событие завершения перелёта.

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

mapWidgetController.getMapAsync((map) {
  final sdk.CameraPosition cameraPosition = const sdk.CameraPosition(
    point: sdk.GeoPoint(
      latitude: sdk.Latitude(55.759909),
      longitude: sdk.Longitude(37.618806),
    ),
    zoom: sdk.Zoom(15),
    tilt: sdk.Tilt(15),
    bearing: sdk.Bearing(115),
  );

  map.camera.moveToCameraPosition(
    cameraPosition,
    const Duration(seconds: 3),
    sdk.CameraAnimationType.linear,
  );
});
```

Для более точного контроля над анимацией перелёта можно использовать контроллер перелёта, который будет определять позицию камеры в каждый конкретный момент времени. Для этого нужно реализовать интерфейс [CameraMoveController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraMoveController-class.html) и передать созданный объект в метод `move()` вместо параметров перелёта.

### Получение состояния камеры

Текущее состояние камеры (находится ли камера в полёте) можно получить, используя свойство `state`. См. [CameraState](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraState.html) для списка возможных состояний камеры.

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.CameraState currentState = map.camera.state;
```

Подписаться на изменения состояния камеры можно с помощью свойства `stateChannel`:

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

map.camera.stateChannel.listen((sdk.CameraState cameraState) {
  // Обработать изменения состояния камеры
});
```

### Получение позиции камеры

Чтобы получить текущую позицию камеры, используйте свойство `position` (см. объект [CameraPosition](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition-class.html)):

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.CameraPosition currentPosition = sdkMap.camera.position;
```

Чтобы подписаться на изменения позиции камеры (и угла наклона или поворота), используйте свойство `positionChannel`:

```dart
sdkMap.camera.positionChannel.listen((position) {
  // Обработать изменения позиции камеры
});
```

### Расчёт позиции камеры

Чтобы отобразить на экране объект или группу объектов, используйте метод расчёта позиции камеры [calcPositionForObjects](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/calcPositionForObjects.html) или [calcPositionForGeometry](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/calcPositionForGeometry.html):

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

// Чтобы «увидеть» два маркера на карте:

// Создать геометрию, которая охватывает оба объекта
final List<sdk.SimpleMapObject> objects = [marker1, marker2, marker3];
// Рассчитать нужную позицию
final position = sdk.calcPositionForObjects(camera, objects, styleZoomToTiltRelation, screenArea, tilt, bearing, size)

// Использовать рассчитанную позицию
map.camera.moveToCameraPosition(position)
```

Пример выше выдаст похожий результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_1_android.png)

Маркеры обрезаются наполовину, так как у метода есть информация только о геометриях, а не объектах. В данном примере позиция маркера — это его центр. Метод рассчитал позицию так, чтобы вписать центры маркеров в активную область. Активная область отображается в виде красного прямоугольника по краям экрана. Чтобы отобразить маркеры целиком, вы можете задать активную область.

Например, задайте отступы сверху и снизу экрана:

```dart
// Задать отступы сверху и снизу, чтобы маркеры отображались полностью
sdkCamera.padding = sdk.Padding(top: 100, bottom: 100);

// Рассчитать нужную позицию с учётом отступов
final position = sdk.calcPositionForObjects(camera, objects, styleZoomToTiltRelation, screenArea, tilt, bearing, size);
map.camera.moveToCameraPosition(position);
```

Результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_2_android.png)

Помимо задания настроек в камере, вы можете задавать определённые параметры только для расчёта позиции. Например, указанные отступы можно задать только в методе расчёта позиции и получить такой же результат.

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

final sdk.Geometry geometry = sdk.ComplexGeometry([sdk.PointGeometry(point1), sdk.PointGeometry(point2),])
// Задать активную область только для расчёта позиции
final position = sdk.calcPositionForGeometry(map.camera, geometry, styleZoomToTiltRelation, sdk.Padding({top:100, bottom:100}), tilt, bearing, size,)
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

Вы можете управлять отображением карты на экране, например, менять размер области видимости карты, при этом сохраняя позицию обзора. Для этого используйте экранные точки: точку позиции камеры [BaseCamera.positionPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/positionPoint.html) и точку обзора камеры [BaseCamera.viewPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/viewPoint.html).

  

Точка позиции камеры ([BaseCamera.positionPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/positionPoint.html)) — точка экрана, к которой привязана камера, с учётом отступов [BaseCamera.padding](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/padding.html). Точка задаётся относительно области видимости карты:

```dart
const cameraPositionPoint = sdk.CameraPositionPoint(x: 0.5, y: 0.5);
map.camera.positionPoint = cameraPositionPoint;
```

При изменении точки позиции камеры меняется область видимости карты и смещается точка наблюдения [CameraPosition.Point](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/point.html) — точка на местности в географических координатах, которая находится в точке позиции камеры. Угол наклона [CameraPosition.Tilt](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/tilt.html) и угол поворота камеры [CameraPosition.Bearing](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/bearing.html) не меняются:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/camera-position-point-before.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/camera-position-point-after.png)  

Точка обзора камеры ([BaseCamera.viewPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/viewPoint.html)) — точка экрана, в которую направлен «взгляд» камеры. Точка задаётся относительно области видимости карты:

```dart
const cameraViewPoint = sdk.CameraViewPoint(x: 0.5, y: 0.5);
map.camera.viewPoint = cameraViewPoint;
```

При изменении точки обзора камеры меняется направление обзора относительно точки наблюдения. Точка наблюдения [CameraPosition.Point](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/point.html) не смещается, также не меняется угол наклона [CameraPosition.Tilt](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/tilt.html) и угол поворота камеры [CameraPosition.Bearing](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/bearing.html):

### visibleArea и visibleRect

У камеры есть два свойства, которые описывают геометрию видимой области, но делают это по-разному. [visibleRect](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/visibleRect.html) имеет тип [GeoRect](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoRect-class.html) и всегда является прямоугольником. [visibleArea](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/visibleArea.html) представляет собой произвольную геометрию. Проще всего увидеть на примере с разными углами наклона камеры относительно карты:

-   При наклоне 45° `visibleRect` и `visibleArea` не будут равны: `visibleRect` в данном случае будет больше, т.к. он должен быть прямоугольником и содержать в себе `visibleArea`.
    
    Синим цветом изображена `visibleArea`, красным — `visibleRect`.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/tilt_45.gif)
-   При наклоне 0° `visibleArea` и `visibleRect` будут совпадать, как видно из изменения цвета.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/tilt_0.gif)

### Определение попадания объекта в видимую область камеры

С помощью свойства `visibleArea` мы можем получить область карты, которая попадает в камеру, в виде [Geometry](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Geometry-class.html). С помощью метода `intersects()` мы можем получить пересечение видимой области камеры с нужной нам геометрией:

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

camera.visibleArea.intersects(geometry)
```

## Поэтажные планы зданий

С помощью SDK вы можете отображать поэтажные планы зданий на карте и переключаться между этажами. Детальные поэтажные планы доступны только для определённых групп зданий (например, торговых центров). Чтобы начать работу, получите доступ к Places API и дополнительно к информации о поэтажных планах зданий. Подробнее см. в разделе [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/start).

Основной объект для работы с поэтажными планами — класс [IndoorManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorManager-class.html), который доступен через свойство карты [indoorManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/indoorManager.html).

Чтобы получить информацию о поэтажных планах здания, которое в данный момент отображается на карте, используйте свойство `focusedBuilding` класса [IndoorManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorManager-class.html) или подпишитесь на канал `focusedBuildingChannel`:

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

// Получить информацию о текущем здании с поэтажными планами
final sdk.IndoorBuilding? currentBuilding = map.indoorManager.focusedBuilding;

// Подписаться на изменения текущего здания
final subscription = map?.indoorManager.focusedBuildingChannel.listen(
  (building) {
    if (building == null) {
      print('Поэтажные планы не отображаются');
      return;
    }
    print('Отображается здание с ID: ${building.id}');
    print('Количество этажей: ${building.levels.length}');
    print('Этаж по умолчанию: ${building.defaultLevelIndex}');
  },
);

// Отписаться от изменений текущего здания
subscription?.cancel();
```

### Показ и скрытие поэтажных планов

Чтобы управлять отображением поэтажных планов, используйте метод `setIndoorState()` класса [IndoorManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorManager-class.html):

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

// Показать поэтажные планы
map.indoorManager.setIndoorState(sdk.IndoorManagerState.enabled);

// Скрыть поэтажные планы
map.indoorManager.setIndoorState(sdk.IndoorManagerState.disabled);
```

### Переключение между этажами

Чтобы переключаться между этажами, укажите индекс нужного этажа в свойстве `activeLevelIndex` объекта [IndoorBuilding](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorBuilding-class.html):

```dart
// Получить информацию о текущем здании
final building = sdkMap?.indoorManager.focusedBuilding;

if (building != null) {
  // Получить информацию о всех этажах
  final levels = building.levels;
  print('Доступные этажи:');
  for (var i = 0; i < levels.length; i++) {
    print('Этаж $i: ${levels[i].name}');
  }

  // Переключиться на первый этаж (индекс 0)
  building.activeLevelIndex = 0;

  // Переключиться на последний этаж
  building.activeLevelIndex = levels.length - 1;

  // Подписаться на изменения активного этажа
  building.activeLevelIndexChannel.listen((int levelIndex) {
    final levelName = levels[levelIndex].name;
    print('Активный этаж изменился на: $levelName');
  });
}
```

### Создание UI для управления этажами

Чтобы создать UI-элемент управления этажами, используйте модель [IndoorControlModel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorControlModel-class.html):

```dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:dgis_mobile_sdk/dgis.dart' as sdk;

// Простой виджет переключения этажей
// Требует экземпляр sdk.Map (получите его из контроллера или контекста карты)
class SimpleIndoorControlWidget extends StatefulWidget {
  final sdk.Map map;

  const SimpleIndoorControlWidget({super.key, required this.map});

  @override
  State<SimpleIndoorControlWidget> createState() => _SimpleIndoorControlWidgetState();
}

class _SimpleIndoorControlWidgetState extends State<SimpleIndoorControlWidget> {
  late final sdk.IndoorControlModel _indoorModel;
  StreamSubscription<List<String>>? _levelsSub;
  StreamSubscription<int?>? _activeLevelSub;

  List<String> _levels = [];
  int? _activeIndex;

  @override
  void initState() {
    super.initState();
    _indoorModel = sdk.IndoorControlModel(widget.map);

    _levelsSub = _indoorModel.levelNamesChannel.listen((names) {
      if (!mounted) return;
      setState(() => _levels = names);
    });

    _activeLevelSub = _indoorModel.activeLevelIndexChannel.listen((idx) {
      if (!mounted) return;
      setState(() => _activeIndex = idx);
    });
  }

  @override
  void dispose() {
    _levelsSub?.cancel();
    _activeLevelSub?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    if (_levels.isEmpty) {
      return const SizedBox.shrink();
    }

    return Column(
      mainAxisSize: MainAxisSize.min,
      children: _levels.asMap().entries.map((entry) {
        final index = entry.key;
        final name = entry.value;
        final isActive = index == _activeIndex;

        return GestureDetector(
          onTap: () => _indoorModel.activeLevelIndex = index,
          child: Container(
            padding: const EdgeInsets.symmetric(vertical: 8, horizontal: 16),
            margin: const EdgeInsets.symmetric(vertical: 2),
            decoration: BoxDecoration(
              color: isActive ? Colors.blue : Colors.transparent,
              borderRadius: BorderRadius.circular(4),
            ),
            child: Text(
              name,
              style: TextStyle(
                color: isActive ? Colors.white : Colors.black,
                fontWeight: isActive ? FontWeight.bold : FontWeight.normal,
              ),
            ),
          ),
        );
      }).toList(),
    );
  }
}
```

### Выделение этажей

Чтобы выделить определённый этаж (например, с важными объектами), используйте свойство `markedLevels` модели [IndoorControlModel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorControlModel-class.html):

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

// Установить отмеченные этажи
final Set<sdk.LevelId> markedLevels = {
  const sdk.LevelId('level_1'),
  const sdk.LevelId('level_3'),
};
_indoorControlModel.markedLevels = markedLevels;

// Проверить, отмечен ли этаж
final bool isMarked = _indoorControlModel.isLevelMarked(1); // true для этажа с индексом 1
```

## Пробки на карте

Чтобы отобразить слой пробок на карте, создайте источник данных [TrafficSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficSource-class.html) и передайте его в метод карты [addSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/addSource.html).

```dart
final sdk.TrafficSource trafficSource = sdk.TrafficSource(sdkContext);
map.addSource(trafficSource);
```

## Дорожные события на карте

Вы можете настроить отображение на карте дорожных событий из данных 2ГИС, а также добавить собственные события.

### Отображение событий на карте

Чтобы показать слой дорожных событий на карте, создайте источник данных [RoadEventSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource-class.html) и добавьте его на карту с помощью метода карты [addSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/addSource.html):

```dart
final roadEventSource = sdk.RoadEventSource(sdkContext);
map?.addSource(roadEventSource);
```

Чтобы удалить созданный источник данных и все связанные с ним объекты, вызовите метод карты [removeSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/removeSource.html):

```dart
map?.removeSource(roadEventSource);
```

### Добавление события

Вы можете добавить собственное дорожное событие на карту, которое смогут увидеть все пользователи карт 2ГИС. Вы можете разместить событие на карте только в радиусе 2 км от своего текущего местоположения.

1.  Создайте экземпляр менеджера объектов [RoadEventManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager-class.html):
    
    ```dart
    final roadEventManager = sdk.RoadEventManager(sdkContext);
    ```
    
2.  Добавьте событие одного из типов ниже (каждому типу соответствует своя иконка на карте):
    
    -   ДТП. Вызовите метод [createAccident()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/createAccident.html) и укажите координаты события ([GeoPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPoint-class.html)), затронутые полосы движения ([Lane](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Lane.html)) и текстовое описание события:
        
        ```dart
        final accidentLocation = sdk.GeoPoint(
          latitude: sdk.Latitude(55.751244),
          longitude: sdk.Longitude(37.618423)
        );
        final accidentLanes = sdk.LaneEnumSet.of([sdk.Lane.left, sdk.Lane.center]); // затронуты левая и средняя полосы движения
        
        final accidentOperation = roadEventManager.createAccident(
          accidentLocation,
          accidentLanes,
          "ДТП на левой полосе"
        );
        
        // Обработать результат
        accidentOperation.value.then((result) {
          if (result.isEvent) {
            print("Событие ДТП успешно создано! ID: ${result.asEvent?.id}");
          } else if (result.isError) {
            print("Ошибка создания: ${result.asError}");
          }
        });
        ```
        
    -   Камера ГИБДД. Вызовите метод [createCamera()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/createCamera.html) и укажите координаты события ([GeoPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPoint-class.html)) и текстовое описание:
        
        ```dart
        final cameraLocation = sdk.GeoPoint(
          latitude: sdk.Latitude(55.752220),
          longitude: sdk.Longitude(37.615560)
        );
        
        final cameraOperation = roadEventManager.createCamera(
          cameraLocation,
          "Камера контроля скорости"
        );
        
        // Обработать результат
        cameraOperation.value.then((result) {
          if (result.isEvent) {
            print("Событие камеры успешно создано! ID: ${result.asEvent?.id}");
          } else if (result.isError) {
            print("Ошибка создания: ${result.asError}");
          }
        });
        ```
        
    -   Перекрытие дорожного движения. Вызовите метод [createRoadRestriction()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/createRoadRestriction.html) и укажите координаты события ([GeoPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPoint-class.html)) и текстовое описание:
        
        ```dart
        final restrictionLocation = sdk.GeoPoint(
          latitude: sdk.Latitude(55.753930),
          longitude: sdk.Longitude(37.620795)
        );
        
        final restrictionOperation = roadEventManager.createRoadRestriction(
          restrictionLocation,
          "Дорога перекрыта для фестиваля"
        );
        
        // Обработать результат
        restrictionOperation.value.then((result) {
          if (result.isEvent) {
            print("Событие перекрытия успешно создано! ID: ${result.asEvent?.id}");
          } else if (result.isError) {
            print("Ошибка создания: ${result.asError}");
          }
        });
        ```
        
    -   Дорожные работы. Вызовите метод [createRoadWorks()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/createRoadWorks.html) и укажите координаты события ([GeoPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPoint-class.html)), затронутые полосы движения ([Lane](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Lane.html)) и текстовое описание события:
        
        ```dart
        final roadWorksLocation = sdk.GeoPoint(
          latitude: sdk.Latitude(55.754800),
          longitude: sdk.Longitude(37.621000)
        );
        final roadWorksLanes = sdk.LaneEnumSet.of([sdk.Lane.right]); // затронута правая полоса движения
        
        final roadWorksOperation = roadEventManager.createRoadWorks(
          roadWorksLocation,
          roadWorksLanes,
          "Ремонт дорожного покрытия"
        );
        
        // Обработать результат
        roadWorksOperation.value.then((result) {
          if (result.isEvent) {
            print("Событие дорожных работ успешно создано! ID: ${result.asEvent?.id}");
          } else if (result.isError) {
            print("Ошибка создания: ${result.asError}");
          }
        });
        ```
        
    -   Комментарий. Вызовите метод [createComment()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/createComment.html) и укажите координаты события ([GeoPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPoint-class.html)) и текстовое описание:
        
        ```dart
        final commentLocation = sdk.GeoPoint(
          latitude: sdk.Latitude(55.755000),
          longitude: sdk.Longitude(37.622000)
        );
        
        final commentOperation = roadEventManager.createComment(
          commentLocation,
          "Осторожно, гололёд!"
        );
        
        // Обработать результат
        commentOperation.value.then((result) {
          if (result.isEvent) {
            print("Комментарий успешно создан! ID: ${result.asEvent?.id}");
          } else if (result.isError) {
            print("Ошибка создания: ${result.asError}");
          }
        });
        ```
        
    -   Другое событие. Вызовите метод [createOther()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/createOther.html) и укажите координаты события ([GeoPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPoint-class.html)), затронутые полосы движения ([Lane](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Lane.html)) и текстовое описание события:
        
        ```dart
        final otherLocation = sdk.GeoPoint(
          latitude: sdk.Latitude(55.756000),
          longitude: sdk.Longitude(37.623000)
        );
        final otherLanes = sdk.LaneEnumSet.of([sdk.Lane.center, sdk.Lane.right]); // затронуты средняя и правая полосы движения
        
        final otherOperation = roadEventManager.createOther(
          otherLocation,
          otherLanes,
          "Препятствие на дороге"
        );
        
        // Обработать результат
        otherOperation.value.then((result) {
          if (result.isEvent) {
            print("Другое событие успешно создано! ID: ${result.asEvent?.id}");
          } else if (result.isError) {
            print("Ошибка создания: ${result.asError}");
          }
        });
        ```
        

## Получение объектов по экранным координатам

Информацию об объектах на карте можно получить, используя пиксельные координаты. Для этого нужно вызвать метод карты [getRenderedObjects()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/getRenderedObjects.html), указав координаты в пикселях и радиус в экранных миллиметрах (не более 30). Метод вернет отложенный результат, содержащий информацию обо всех найденных объектах в указанном радиусе на видимой области карты (список `List<RenderedObjectInfo>`).

Пример функции, которая принимает координаты нажатия на экран и передаёт их в метод `getRenderedObjects()`:

```dart
import 'package:dgis_mobile_sdk_map/dgis.dart' as sdk;

map.getRenderedObjects(sdk.ScreenPoint(), sdk.ScreenDistance(30.0)).then((List<sdk.RenderedObjectInfo> info) {
  // Обработка
});
```

Кроме использования напрямую, можно установить функцию обратного вызова для тапа ([addObjectTappedCallback](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidgetController/addObjectTappedCallback.html)) или лонгтапа ([addObjectLongTouchCallback](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidgetController/addObjectLongTouchCallback.html)) в [MapWidgetController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidgetController-class.html), как показано в примере с [выделением объектов по нажатию на карту](#highlight-on-tap).

## Работа с жестами управления картой

Кастомизировать работу с жестами можно двумя способами:

-   Настроить существующие жесты.
-   Реализовать собственный механизм распознавания жестов.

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

По умолчанию включены все жесты. При необходимости можно отключить какие-либо жесты при помощи [GestureManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager-class.html).

Получить `GestureManager` можно напрямую у `MapWidgetController`:

```dart
mapWidgetController.getMapAsync((map) {
  gestureManager = mapWidgetController.gestureManager;
})
```

Для жестов доступны методы:

-   `enableGesture` — включение жестов;
-   `disableGesture` — отключение жестов;
-   `gestureEnabled` — проверка, включён или отключён жест.

Для изменения настроек или получения информации о нескольких жестах за раз можно работать напрямую со свойством [enabledGestures](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/enabledGestures.html).

Конкретный жест задаётся при помощи значений из [Gesture](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Gesture.html). Значение `scaling` отвечает за всю группу жестов масштабирования карты. Отключить эти жесты по одному нельзя.

У некоторых жестов есть свой перечень настроек:

-   `MultiTouchRecognizeSettings` для сдвига несколькими пальцами;
-   `RotationRecognizeSettings` для вращения;
-   `ScalingRecognizeSettings` для масштабирования;
-   `TiltRecognizeSettings` для наклона.

Подробнее о настройках можно прочитать на соответствующих страницах в документации. Объекты этих настроек доступны через свойства [GestureManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager-class.html).

Кроме настроек конкретного жеста, также существуют настройки поведения масштабирования и поворота карты. Можно настроить точку, относительно которой будут происходить операции поворота и масштабирования карты. По умолчанию эти операции работают относительно «центра масс» точек постановки пальцев. Это поведение можно сменить при помощи настройки [EventsProcessingSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/EventsProcessingSettings-class.html). Настройку можно установить при помощи метода [setSettingsAboutMapPositionPoint()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/setSettingsAboutMapPositionPoint.html).

Для управления одновременным срабатыванием нескольких жестов используется метод `setMutuallyExclusiveGestures`.
