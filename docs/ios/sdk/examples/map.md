# Карта

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map

## Создание карты

Чтобы создать карту, нужно вызвать метод [makeMapFactory()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container/make-map-factory) и передать настройки карты.

В настройках важно указать корректное для устройства значение PPI. Его можно найти в [спецификации устройства](https://support.apple.com/specs). По умолчанию выставлено значение [DevicePpi.autodetected](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#device-ppi/static-let-autodetected).

Кроме этого в настройках можно указать начальную позицию камеры, границы масштабирования и другие параметры.

#### Для версии SDK 14.0.0 и выше

В SDK 14.0.0 и выше параметры контроллера карты передаются через [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options), а параметры отображения — через [MapViewOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view-options).

```swift
// Настройки контроллера карты.
let mapControllerOptions = MapControllerOptions()

// Настройки отображения карты.
var mapViewOptions = MapViewOptions.default

// Значение PPI для устройства.
// По умолчанию mapViewOptions.devicePPI == DevicePpi.autodetected.
mapViewOptions.devicePPI = devicePPI

// Создание фабрики объектов карты.
let mapFactory: DGis.IMapFactory = try sdk.makeMapFactory(
    options: mapControllerOptions,
    mapViewOptions: mapViewOptions
)
```

#### Для версии SDK 13.x

В SDK 13.x настройки карты передаются через структуру [MapOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#map-options).

```swift
// Настройки карты.
var mapOptions = MapOptions.default

// Значение PPI для устройства.
// По умолчанию mapOptions.devicePPI == DevicePpi.autodetected.
mapOptions.devicePPI = devicePPI

// Создание фабрики объектов карты.
let mapFactory: DGis.IMapFactory = try sdk.makeMapFactory(options: mapOptions)
```

#### Для версии SDK 12.x

В SDK 12.x настройки карты передаются через структуру [MapOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-options).

```swift
// Настройки карты.
var mapOptions = MapOptions.default

// Значение PPI для устройства.
// По умолчанию mapOptions.devicePPI == DevicePpi.autodetected.
mapOptions.devicePPI = devicePPI

// Создание фабрики объектов карты.
let mapFactory: DGis.IMapFactory = try sdk.makeMapFactory(options: mapOptions)
```

#### Для версии SDK 14.0.0 и выше

Чтобы отобразить карту, вы можете использовать элементы UIKit или SwiftUI:

-   **UIKit**: получите слой карты через свойство `mapUIView`. Контроллер карты доступен через свойство `map` (см. класс [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map)).
    
    ```swift
    // Слой карты.
    let mapView: UIView & IMapUIView = mapFactory.mapUIView
    
    // Контроллер карты.
    let map = mapFactory.map
    ```
    
    Пример `UIViewController` для отображения карты:
    
    ```swift
    import Foundation
    import DGis
    import UIKit
    
    class MapViewController: UIViewController {
        private lazy var sdk = DGis.Container()
        private var dataLoadingStateCancellable: ICancellable = NoopCancellable()
    
        override func viewDidLoad() {
            do {
                var mapViewOptions = MapViewOptions.default
                mapViewOptions.devicePPI = .autodetected
                let mapFactory = try sdk.makeMapFactory(mapViewOptions: mapViewOptions)
                let mapView: UIView & IMapUIView = mapFactory.mapUIView
                mapView.frame = self.view.bounds
                self.view.addSubview(mapView)
    
                /// Стартовую позицию камеры можно рассчитывать только после загрузки карты.
                self.dataLoadingStateCancellable = mapFactory.map.dataLoadingStateChannel.sinkOnMainThread { loadingState in
                    if loadingState == .loaded {
                        print("Now map is loaded")
                    }
                }
            } catch let error as SDKError {
                print(error.description)
            } catch {
                print("System error: \(error)")
            }
        }
    }
    ```
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Объект `DGis.Container` должен создаваться в одном экземпляре и храниться на уровне `UIViewController`.
    
-   **SwiftUI**: получите слой карты через свойство `mapView`. Контроллер карты доступен через свойство `map` (см. класс [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map)).
    
    ```swift
    // Слой карты.
    let mapView: MapView = mapFactory.mapView
    
    // Контроллер карты.
    let map = mapFactory.map
    ```
    
    Пример View для отображения карты:
    
    ```swift
    import SwiftUI
    import DGis
    
    struct MapViewDemoView: View {
        private let mapFactory: IMapFactory
    
        init(
            mapFactory: IMapFactory
        ) {
            self.mapFactory = mapFactory
        }
    
        var body: some View {
            ZStack(alignment: .bottomTrailing) {
                self.mapFactory.mapView
                    .showsAPIVersion(true)
                    .edgesIgnoringSafeArea(.all)
            }
        }
    }
    ```
    

#### Для версии SDK 13.x

Чтобы отобразить карту, вы можете использовать элементы UIKit или SwiftUI:

-   **UIKit**: получите слой карты через свойство `mapUIView`. Контроллер карты доступен через свойство `map` (см. класс [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/class#map)).
    
    ```swift
    // Слой карты.
    let mapView: UIView & IMapUIView = mapFactory.mapUIView
    
    // Контроллер карты.
    let map = mapFactory.map
    ```
    
    Пример `UIViewController` для отображения карты:
    
    ```swift
    import Foundation
    import DGis
    import UIKit
    
    class MapViewController: UIViewController {
        private lazy var sdk = DGis.Container()
        private var dataLoadingStateCancellable: ICancellable = NoopCancellable()
    
        override func viewDidLoad() {
            do {
                var mapOptions = MapOptions.default
                mapOptions.devicePPI = .autodetected
                let mapFactory = try sdk.makeMapFactory(options: mapOptions)
                let mapView: UIView & IMapUIView = mapFactory.mapUIView
                mapView.frame = self.view.bounds
                self.view.addSubview(mapView)
    
                /// Стартовую позицию камеры можно рассчитывать только после загрузки карты.
                self.dataLoadingStateCancellable = mapFactory.map.dataLoadingStateChannel.sinkOnMainThread { loadingState in
                    if loadingState == .loaded {
                        print("Now map is loaded")
                    }
                }
            } catch let error as SDKError {
                print(error.description)
            } catch {
                print("System error: \(error)")
            }
        }
    }
    ```
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Объект `DGis.Container` должен создаваться в одном экземпляре и храниться на уровне `UIViewController`.
    
-   **SwiftUI**: получите слой карты через свойство `mapView`. Контроллер карты доступен через свойство `map` (см. класс [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map)).
    
    ```swift
    // Слой карты.
    let mapView: MapView = mapFactory.mapView
    
    // Контроллер карты.
    let map = mapFactory.map
    ```
    
    Пример View для отображения карты:
    
    ```swift
    import SwiftUI
    import DGis
    
    struct MapViewDemoView: View {
        private let mapFactory: IMapFactory
    
        init(
            mapFactory: IMapFactory
        ) {
            self.mapFactory = mapFactory
        }
    
        var body: some View {
            ZStack(alignment: .bottomTrailing) {
                self.mapFactory.mapView
                    .showsAPIVersion(true)
                    .edgesIgnoringSafeArea(.all)
            }
        }
    }
    ```
    

#### Для версии SDK 12.x

Чтобы отобразить карту, получите слой карты через свойство `mapView`. Контроллер карты доступен через свойство `map` (см. класс [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map)).

```swift
// Слой карты.
let mapView: UIView & IMapView = mapFactory.mapView

// Контроллер карты.
let map = mapFactory.map
```

Пример `UIViewController` для отображения карты:

```swift
import Foundation
import DGis
import UIKit

class MapViewController: UIViewController {
    private lazy var sdk = DGis.Container()
    private var dataLoadingStateCancellable: ICancellable = NoopCancellable()

    override func viewDidLoad() {
        do {
            var mapOptions = MapOptions.default
            mapOptions.devicePPI = .autodetected
            let mapFactory = try sdk.makeMapFactory(options: mapOptions)
            let mapView: UIView & IMapView = mapFactory.mapView
            mapView.frame = self.view.bounds
            self.view.addSubview(mapView)

            /// Стартовую позицию камеры можно рассчитывать только после загрузки карты.
            self.dataLoadingStateCancellable = mapFactory.map.dataLoadingStateChannel.sink { loadingState in
                if loadingState == .loaded {
                    print("Now map is loaded")
                }
            }
        } catch let error as SDKError {
            print(error.description)
        } catch {
            print("System error: \(error)")
        }
    }
}
```

> [!WARNING]
>
> **предупреждение**
>
> Объект `DGis.Container` должен создаваться в одном экземпляре и храниться на уровне `UIViewController`.

### Источники данных для карты

В некоторых случаях для добавления объектов на карту нужно создать источник данных. Источники данных добавляются на карту вместо объектов, выступают в роли менеджеров объектов и используются для последующей работы с ними.

Типы источников данных: движущиеся маркеры, маршруты с отображением текущей загруженности дорог, произвольные геометрические фигуры и т. д. Для каждого типа данных существует свой класс.

В общем случае работа с источниками данных выглядит следующим образом:

```swift
let source = RouteMapObjectSource(
    context: sdk.context,
    ...
)

// Добавить источник данных на карту
map.addSource(source: source)

// Добавить и удалить объекты в источнике данных
source.addObject(...)
source.removeObject(...)
```

Чтобы удалить созданный источник данных и все связанные с ним объекты, нужно вызвать метод карты `removeSource()`:

```swift
map.removeSource(source: source)
```

Список активных источников данных можно получить, используя свойство `map.sources`.

#### Источник данных о 3D-рельефе

Источник данных о 3D-рельефе создаётся с помощью методов [ISourceFactory.createReliefSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/interface#isource-factory/create-relief-source) и `DgisSource.createReliefDgisSource()`. Данные 2ГИС о рельефе доступны в следующих регионах:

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
        
    8.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#ios-sdk).
        
3.  Создайте объект [RasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#raster-url-template) и передайте в него URL-адрес источника растровых тайлов в виде объекта [DefaultRasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#default-raster-url-template) или [WmsRasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#wms-raster-url-template) (для стандарта WMS). Пример подключения Raster Tiles API:
    
    ```swift
     let sourceTemplate = RasterUrlTemplate(
        DefaultRasterUrlTemplate(
          url: "https://tile{n}.maps.2gis.com/v2/tiles/{tileset}/{z}/{x}/{y}.png?key={key}")
     )
    ```
    
4.  Создайте источник данных с помощью [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#raster-tile-source), укажите идентификатор созданного слоя параметре `sublayerName` и созданный объект `RasterUrlTemplate` в параметре `sourceTemplate`:
    
    ```swift
     let rasterSource = RasterTileSource(
         context: context,
         sublayerName: "my_raster_layer",
         sourceTemplate: sourceTemplate
     )
    ```
    
5.  Добавьте источник на карту:
    
    ```swift
    map.addSource(source: rasterSource)
    ```
    

### Офлайн-режим

Чтобы настроить карту для работы в офлайн-режиме:

1.  Выполните [подготовительные шаги](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/start#offline-mode), чтобы карта могла работать с предзагруженными данными.
    
2.  Добавьте источник данных для карты. Для этого в функции [createDgisSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#dgis-source/create-dgis-source) установите параметру `workingMode` одно из следующих значений:
    
    -   `OFFLINE` — чтобы всегда использовать только предварительно загруженные данные.
    -   `HYBRID_ONLINE_FIRST` — чтобы преимущественно использовать онлайн-данные с серверов 2ГИС. Предзагруженные данные используются, только когда они совпадают с онлайн-данными или когда данные с серверов получить невозможно.
    -   `HYBRID_OFFLINE_FIRST` — чтобы преимущественно использовать предзагруженные данные. Онлайн-данные с серверов 2ГИС используются, только когда отсутствуют предзагруженные данные.
    
    ```swift
    let sources = [DgisSource.createDgisSource(context: sdkContext, workingMode: .offline)]
    ```
    
3.  При создании карты укажите созданный источник в параметрах карты:
    
    #### Для версии SDK 14.0.0 и выше
    
    ```swift
    let mapControllerOptions = MapControllerOptions(sources: sources)
    let mapFactory = try sdk.makeMapFactory(options: mapControllerOptions)
    let mapView = mapFactory.mapView
    ```
    
    #### Для версии SDK 13.x
    
    ```swift
    var mapOptions = MapOptions.default
    mapOptions.sources = sources
    let mapFactory = try sdk.makeMapFactory(options: mapOptions)
    let mapView = mapFactory.mapView
    ```
    
    #### Для версии SDK 12.x
    
    ```swift
    var mapOptions = MapOptions.default
    mapOptions.sources = sources
    let mapFactory = try sdk.makeMapFactory(options: mapOptions)
    let mapView = mapFactory.mapView
    ```
    

### Кадровая частота

Чтобы получить FPS выше 60 при отображении карты на поддерживаемых устройствах, добавьте ключ `CADisableMinimumFrameDurationOnPhone` со значением `true` в файл `info.plist` вашего приложения.

## Добавление объектов

Для добавления динамических объектов на карту (маркеров, линий, кругов, многоугольников) нужно создать менеджер объектов ([MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager)), указав инстанс карты.

```swift
// Сохранить объект в свойство, так как при удалении менеджера исчезают все связанные с ним объекты на карте.
self.objectManager = MapObjectManager(map: map)
```

Для добавления объектов используются методы [addObject()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/add-object) и [addObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/add-objects). Для каждого динамического объекта можно указать поле `userData`, которое будет хранить произвольные данные, связанные с объектом. Настройки объектов можно менять после их создания.

Для удаления объектов используются методы [removeObject()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/remove-object) и [removeObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/remove-objects). Чтобы удалить все объекты, можно использовать метод [removeAll()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/remove-all).

> [!NOTE]
>
> **Сохранение объектов на карте**
>
> [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager) — это контейнер объектов. Пока объекты нужны на карте, `MapObjectManager` необходимо сохранять на уровне класса.

### Маркер

Чтобы добавить маркер на карту, нужно создать объект [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#marker), указав нужные настройки в [MarkerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#marker-options), и передать его в вызов `addObject()` менеджера объектов.

Иконку для маркера можно создать с помощью метода `make()` фабрики изображений ([IImageFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#iimage-factory)), используя [UIImage](https://developer.apple.com/documentation/uikit/uiimage), PNG-данные или SVG-разметку.

```swift
// Иконка на основе UIImage.
let uiImage = UIImage(systemName: "umbrella.fill")!.withTintColor(.systemRed)
let icon = sdk.imageFactory.make(image: uiImage)

// Иконка на основе SVG-данных.
let icon = sdk.imageFactory.make(svgData: imageData, size: imageSize)

// Иконка на основе PNG-данных (быстрее, чем из UIImage).
let icon = sdk.imageFactory.make(pngData: imageData, size: imageSize)

// Настройки маркера.
let options = MarkerOptions(
    position: GeoPointWithElevation(
        latitude: 55.752425,
        longitude: 37.613983
    ),
    icon: icon
)

// Создание и добавление маркера.
let marker = try Marker(options: options)
objectManager.addObject(object: marker)
```

Чтобы изменить настройки уже созданного маркера, установите новые значения для параметров объекта `Marker`: cм. полный список доступных параметров в описании [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#marker).

```swift
// Изменить координаты маркера
marker.position = GeoPointWithElevation(latitude: 59.93428, longitude: 30.33510)

// Изменить иконку
let uiImage = UIImage(systemName: "bubble.right.fill")!.withTintColor(.systemGreen)
let newIcon = sdk.imageFactory.make(image: uiImage)
marker.icon = newIcon

// Изменить точку привязки иконки
marker.anchor = Anchor(x: 0.5, y: 0.5)

// Изменить прозрачность иконки
marker.iconOpacity = Opacity(value: 1.0)

// Изменить подпись маркера
marker.text = "Новый текст"

// Изменить стиль подписи
marker.textStyle = TextStyle(
    fontSize: LogicalPixel(value: 8),
    color: Color(argb: 4294967295),
    strokeWidth: LogicalPixel(value: 0.3499999940395355),
    strokeColor: Color(argb: 4294967295),
    textPlacement: TextPlacement.bottomCenter,
    textOffset: LogicalPixel(value: 0),
    fontName: nil
)

// Изменить флаг перемещаемости маркера
marker.isDraggable = true

// Изменить целевую ширину маркера
marker.iconWidth = LogicalPixel(value: 2.0)

// Изменить угол поворота маркера на карте относительно направления на север
marker.iconMapDirection = MapDirection(value: 10)

// Изменить флаг анимации для появления маркера
marker.animatedAppearance = true
```

### Линия

Чтобы нарисовать на карте линию (полилинию), создайте объект [Polyline](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polyline), укажите настройки линии в [PolylineOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#polyline-options) и передайте объект в метод `addObject()` менеджера объектов.

Вы можете указать координаты вершин линии и настроить её ширину, цвет, пунктир и другие параметры.

```swift
// Координаты вершин линии
let points = [
    GeoPoint(latitude: 55.7513, longitude: 37.6236),
    GeoPoint(latitude: 55.7405, longitude: 37.6235),
    GeoPoint(latitude: 55.7439, longitude: 37.6506)
]

// Настройки линии
let options = PolylineOptions(
    points: points,
    width: LogicalPixel(value: 2),
    color: DGis.Color.black
)

// Создать линию и добавление линии на карту
let polyline = try Polyline(options: options)
objectManager.addObject(object: polyline)
```

Чтобы изменить настройки созданной линии, установите новые значения для параметров объекта `Polyline`: см. полный список доступных параметров в описании [Polyline](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polyline).

```swift
// Изменить координаты вершин линии
polyline.points = [
    GeoPoint(latitude: 54.7513, longitude: 36.6236),
    GeoPoint(latitude: 54.7405, longitude: 36.6235),
    GeoPoint(latitude: 54.7439, longitude: 36.6506)
]

// Изменить толщину линии
polyline.width = LogicalPixel(value: 3)

// Изменить цвет линии
polyline.color = Color(argb: 4294967295)

// Стереть часть линии
polyline.erasedPart = 0.8

// Изменить параметры пунктирной линии
polyline.dashedPolylineOptions = DashedPolylineOptions(
    dashLength: LogicalPixel(value: 5),
    dashSpaceLength: LogicalPixel(value: 2)
)
```

Чтобы сделать линию градиентной, укажите параметры градиента в свойстве [GradientPolylineOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#gradient-polyline-options) объекта `Polyline`.

Например, линия из трёх точек образует два сегмента. Чтобы окрасить первый сегмент в красный цвет, а второй — в зелёный, создайте палитру из трёх цветов (красный, жёлтый и зелёный) и укажите индексы этих цветов для каждого сегмента линии (0 — для красного цвета, 2 — для зелёного). Количество индексов должно быть равно количеству сегментов (количество точек минус 1). Переход между сегментами будет плавным градиентом через жёлтый цвет, так как он находится между красным и зелёным в палитре.

Длина перехода между цветами задаётся через параметр `gradientLength`: чем больше значение, тем плавнее переход между цветами.

```swift
// Палитра цветов для градиента
let colors: [DGis.Color] = [
    Color(argb: 0xFFFF0000),   // Красный (индекс 0)
    Color(argb: 0xFFFFFF00),   // Жёлтый (индекс 1)
    Color(argb: 0xFF00FF00)    // Зелёный (индекс 2)
]

// Индексы цветов для каждого сегмента линии
let colorIndices = Data([0, 2])

// Изменить параметры градиентной линии
polyline.gradientPolylineOptions = GradientPolylineOptions(
    borderWidth: LogicalPixel(value: 10),       // Ширина границы линии
    secondBorderWidth: LogicalPixel(value: 5),  // Ширина второй границы линии
    gradientLength: LogicalPixel(value: 10),    // Длина градиентного перехода между цветами
    borderColor: Color(argb: 0xFFFF0000),       // Цвет границы линии
    secondBorderColor: Color(argb: 0xFF00FF00), // Цвет второй границы линии
    colors: colors,                             // Палитра цветов линии
    colorIndices: colorIndices                  // Индексы цветов линии
)
```

### Многоугольник

Чтобы нарисовать на карте многоугольник, нужно создать объект [Polygon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polygon), указав нужные настройки в [PolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#polygon-options), и передать его в вызов `addObject()` менеджера объектов.

Координаты для многоугольника указываются в виде двумерного массива. Первый вложенный массив должен содержать координаты основных вершин многоугольника. Остальные вложенные массивы не обязательны и могут быть заданы для того, чтобы создать вырез внутри многоугольника (один дополнительный массив — один вырез в виде многоугольника).

```swift
// Настройки многоугольника
let options = PolygonOptions(
    contours: [
        // Вершины многоугольника
        [
            GeoPoint(latitude: 55.72014932919687, longitude: 37.562599182128906),
            GeoPoint(latitude: 55.72014932919687, longitude: 37.67555236816406),
            GeoPoint(latitude: 55.78004852149085, longitude: 37.67555236816406),
            GeoPoint(latitude: 55.78004852149085, longitude: 37.562599182128906),
            GeoPoint(latitude: 55.72014932919687, longitude: 37.562599182128906)
        ],
        // Координаты выреза внутри многоугольника
        [
            GeoPoint(latitude: 55.754167897761, longitude: 37.62422561645508),
            GeoPoint(latitude: 55.74450654680055, longitude: 37.61238098144531),
            GeoPoint(latitude: 55.74460317215391, longitude: 37.63435363769531),
            GeoPoint(latitude: 55.754167897761, longitude: 37.62422561645508)
        ]
    ],
    color: DGis.Color.black,
    strokeWidth: LogicalPixel(value: 2)
)

// Создать и добавить многоугольник
let polygon = try Polygon(options: options)
objectManager.addObject(object: polygon)
```

Чтобы изменить настройки уже созданного многоугольника, установите новые значения для параметров объекта `Polygon`: cм. полный список доступных параметров в описании [Polygon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polygon).

```swift
// Изменить вершины многоугольника
polygon.contours = [
    GeoPoint(latitude: 55.72014932919687, longitude: 37.562599182128906),
    GeoPoint(latitude: 55.72014932919687, longitude: 37.67555236816406),
    GeoPoint(latitude: 55.72014932919687, longitude: 37.562599182128906)
]

// Изменить цвет заливки многоугольника
polygon.color = Color(argb: 4294967295)

// Изменить толщину границы многоугольника
polygon.strokeWidth = LogicalPixel(value: 2)

// Изменить цвет границы многоугольника
polygon.strokeColor = Color(argb: 4294967295)
```

### Окружность

Чтобы нарисовать на карте окружность, создайте объект [Circle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#circle), указав нужные настройки в [CircleOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#circle-options), и передайте его в метод `addObject()` менеджера объектов.

```swift
// Настройки окружности
let options = CircleOptions(
    position: GeoPoint(latitude: 55.72014932919687, longitude: 37.562599182128906),
    radius: Meter(value: 10)
)

// Создать и добавить окружность
let circle = try Circle(options: options)
objectManager.addObject(object: circle)
```

Чтобы изменить настройки уже созданной окружности, установите новые значения для параметров объекта `Circle`: cм. полный список доступных параметров в описании [Circle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#circle).

```swift
// Изменение центра окружности
circle.position = GeoPoint(latitude: 55.74460317215391, longitude: 37.63435363769531)

// Изменить радиус окружности
circle.radius = Meter(value: 1)

// Изменить цвет заливки окружности
circle.color = Color(argb: 4294967295)

// Изменить толщину границы окружности
circle.strokeWidth = LogicalPixel(value: 2)

// Изменить цвет границы окружности
circle.strokeColor = Color(argb: 4294967295)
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

1.  Преобразуйте модель в объект [ModelData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#model-data), который будет использоваться в SDK, с помощью [IModelFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imodel-factory):
    
    ```swift
    let modelFactory = try DGis.Container.modelFactory
    let modelData = try modelFactory.make(modelData: userModelData)
    ```
    
2.  Создайте объект [ModelSize](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#model-size) и укажите размер модели одним из способов:
    
    -   Чтобы задать постоянный размер модели, который не будет изменяться при изменении масштаба карты, используйте метод `logicalPixel()` и укажите размер в логических пикселях:
        
        ```swift
        let size = ModelSize.logicalPixel(LogicalPixel(0.5))
        ```
        
    -   Чтобы задать размер, который будет зависеть от масштаба карты (при отдалении модель будет становиться меньше и наоборот), используйте метод `scale()` и укажите коэффициент масштабирования модели [ModelScale](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#model-scale):
        
        ```swift
        let size = ModelSize.scale(ModelScale(value: 0.5))
        ```
        
3.  Создайте объект [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#model-map-object), указав нужные настройки в [ModelMapObjectOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#model-map-object-options), и передайте его в метод `addObject()` менеджера объектов:
    
    ```swift
    // Настроить параметры 3D-модели
    let model = try ModelMapObject(
        options: ModelMapObjectOptions(
            position: GeoPointWithElevation(
                latitude: 55.752425,
                longitude: 37.613983
            ),
            data: modelData,
            size: size,
            mapDirection: MapDirection(value: 0.5),
            opacity: Opacity(value: 1.0),
            visible: true
        )
    )
    
    // Создать и добавить 3D-модель на карту
    mapObjectManager.addObject(item: model)
    ```
    

Чтобы изменить настройки уже добавленной модели, установите новые значения для параметров объекта `ModelMapObject`: cм. полный список доступных параметров в описании [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#model-map-object).

```swift
// Изменить координаты центра 3D-модели
model.position = GeoPointWithElevation(latitude: 55.74460317215391, longitude: 37.63435363769531)

// Изменить прозрачность 3D-модели
model.opacity = Opacity(value: 0.5)

// Изменить постоянный размер 3D-модели
model.size = ModelSize.logicalPixel(LogicalPixel(5))

// Изменить коэффициент масштабирования 3D-модели
model.size = ModelSize.scale(ModelScale(value: 3))

// Изменить угол поворота 3D-модели
model.mapDirection = MapDirection(value: 35)
```

### Добавление нескольких объектов

Если на карту необходимо добавить коллекцию объектов, то добавление через метод [addObject()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/add-object) в цикле по всей коллекции приведет к потере производительности. Для добавления коллекции объектов нужно сначала подготовить всю коллекцию и добавить её через метод [addObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/add-objects):

```swift
// Подготовить коллекцию объектов
let options = [MarkerOptions(<params>), MarkerOptions(<params>)]
var markers: [SimpleMapObject] = []
options.forEach{ option in
    markers.append(try Marker(options: option))
}

// Добавить коллекцию объектов на карту
mapObjectManager.addObjects(objects: markers)
```

### Кластеризация

Кластеризация — это визуальная группировка близко расположенных друг к другу объектов (маркеров) в один кластер при уменьшении масштаба карты. Группировка происходит постепенно: чем меньше масштаб карты, тем меньше кластеров. Кластер отображается как маркер с цифрой, соответствующей количеству объектов в кластере.

Чтобы добавить на карту маркеры в режиме кластеризации, создайте менеджер объектов ([MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager)) с помощью метода [MapObjectManager.withClustering()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/with-clustering) и укажите следующие свойства:

-   Экземпляр карты (`map`).
-   Минимальное расстояние между маркерами в логических пикселях на уровнях масштабирования, при которых работает кластеризация (`logicalPixel`).
-   Уровень масштабирования, при котором и выше видны только отдельные маркеры, без кластеров (`maxZoom`).
-   Уровень масштабирования, при котором и ниже перестают формироваться новые кластеры (`minZoom`).
-   Пользовательскую реализацию протокола [SimpleClusterRenderer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#simple-cluster-renderer), который используется для кастомизации кластеров в [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager).

```swift
final class SimpleClusterRendererImpl: SimpleClusterRenderer {
    private let image: DGis.Image
    private var idx = 0

    init(
        image: DGis.Image
    ) {
        self.image = image
    }

    func renderCluster(cluster: SimpleClusterObject) -> SimpleClusterOptions {
        let textStyle = TextStyle(
            fontSize: LogicalPixel(15.0),
            textPlacement: TextPlacement.rightTop
        )
        let objectCount = cluster.objectCount
        let iconMapDirection = objectCount < 5 ? MapDirection(value: 45.0) : nil
        idx += 1
        return SimpleClusterOptions(
            icon: self.image,
            iconMapDirection: iconMapDirection,
            text: String(objectCount),
            textStyle: textStyle,
            iconWidth: LogicalPixel(30.0),
            userData: idx,
            zIndex: ZIndex(value: 6),
            animatedAppearance: false
        )
    }
}

self.objectManager = MapObjectManager.withClustering(
    map: map,
    logicalPixel: LogicalPixel(80.0),
    maxZoom: Zoom(19.0),
    minZoom: Zoom(8.0),
    clusterRenderer: SimpleClusterRendererImpl(image: self.icon)
)
```

После создания менеджера объектов с кластеризацией вы можете [добавлять маркеры](#add-objects) обычными способами через `addObject()` или `addObjects()`.

### Генерализация

Генерализация — это визуальная группировка близко расположенных друг к другу объектов (маркеров) так, что при уменьшении масштаба карты вместо нескольких маркеров отображается один «ключевой». Группировка происходит постепенно: чем меньше масштаб карты, тем меньше групп.

Чтобы добавить на карту маркеры в режиме генерализации, создайте менеджер объектов ([MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager)) с помощью метода [MapObjectManager.withGeneralization()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/with-generalization) и укажите следующие свойства:

-   Экземпляр карты (`map`).
-   Минимальное расстояние между маркерами в логических пикселях на уровнях масштабирования, при которых работает генерализация (`logicalPixel`).
-   Уровень масштабирования, при котором и выше видны только отдельные маркеры, без групп (`maxZoom`).
-   Уровень масштабирования, при котором и ниже перестают формироваться новые группы (`minZoom`).

```swift
self.objectManager = MapObjectManager.withGeneralization(
    map: map,
    logicalPixel: LogicalPixel(80.0),
    maxZoom: Zoom(19.0),
    minZoom: Zoom(8.0)
)
```

После создания менеджера объектов с генерализацией вы можете [добавлять маркеры](#add-objects) обычными способами через `addObject()` или `addObjects()`.

## Изменение маркера геопозиции

Вы можете заменить стандартный маркер геопозиции на карте на пользовательскую 3D-модель. См. требования к загружаемым моделям в разделе [3D-модели](#3d-models).

Установите пользовательский маркер геопозиции одним из способов:

#### Через API

1.  Преобразуйте подготовленную 3D-модель в объект [ModelData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#model-data) с помощью [IModelFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imodel-factory/make):
    
    ```swift
    let modelFactory = try DGis.Container.modelFactory
    let modelData = try modelFactory.make(modelData: userModelData)
    ```
    
2.  Добавьте на карту источник данных о геопозиции с помощью объекта [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#my-location-map-object-source) и установите тип маркера `model` в параметре `markerType`:
    
    ```swift
    let locationSource = MyLocationMapObjectSource(
        context: sdk.context,
        controllerSettings: MyLocationControllerSettings(),
        markerType: .model
    )
    map.addSource(source: locationSource)
    ```
    
3.  Установите 3D-модель с помощью метода [setModelData()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#my-location-map-object/set-model-data):
    
    ```swift
    locationSource.setModelData(data: modelData)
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
    
7.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#ios-sdk).
    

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
        
    8.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#ios-sdk).
        
2.  Создайте динамический объект с помощью [GeometryMapObjectBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#geometry-map-object-builder) и укажите идентификатор созданного слоя в методе `setObjectAttribute()`. Например, чтобы добавить объект в виде точки:
    
    ```swift
    let geometryObject = GeometryMapObjectBuilder()
        .setGeometry(geometry: PointGeometry(point: point))   // Геометрия в виде точки
        .setObjectAttribute(name: "db_sublayer", value: .string("my_object_layer"))
        .createObject()   // Создать объект
    ```
    
3.  Чтобы объект отобразился на карте, добавьте его в источник данных:
    
    1.  Создайте источник:
        
        ```swift
        let geometrySource = GeometryMapObjectSourceBuilder(context: sdkContext).createSource()
        ```
        
    2.  Добавьте источник на карту:
        
        ```swift
        map.addSource(source: geometrySource)
        ```
        
    3.  Добавьте созданный объект в источник:
        
        ```swift
        geometrySource.addObject(item: geometryObject)
        ```
        

## Выделение объектов

### Настройка стилей

Для того, чтобы объекты на карте визуально реагировали на их выделение, в стилях необходимо настроить разный внешний вид слоя с помощью функции "Добавить зависимость от состояния" для всех необходимых свойств (иконка, шрифт, цвет и т. д.):

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_state_dependency.png)

Настройки свойства выделенного объекта находятся в табе "Выделенное состояние":

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_state_selected.png)

### Выделение объектов по нажатию на карту

Получите информацию об объектах, попадающих в область нажатия, с помощью метода [getRenderedObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/get-rendered-objects), как в примере [Получение объектов по экранным координатам](#getting-objects-using-screen-coordinates).

Чтобы выделить объекты, вызовите метод [setHighlighted()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#dgis-source/set-highlighted), который получает на вход список идентификаторов справочника изменяемых объектов [DgisObjectId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#dgis-object-id). Внутри метода `getRenderedObjects()` можно получить данные, необходимые для использования этого метода, например источник данных объектов и их идентификаторы:

#### Для версии SDK 14.0.0 и выше

```swift
private func tap(point: ScreenPoint, tapRadius: ScreenDistance) {
    let scale = UIScreen.main.nativeScale
    let point = ScreenPoint(x: Float(location.x * scale), y: Float(location.y * scale))
    self.getRenderedObjectsCancellable?.cancel()
    let cancel = self.map.getRenderedObjects(centerPoint: point, radius: tapRadius).sink(
        receiveValue: {
            infos in
            // Получить ближайший к месту нажатия объект внутри установленного радиуса
            guard let info = infos.first(
                where: {
                    $0.item.source is DgisSource
                    && $0.item.item is DgisMapObject
                }
            ) else { return }

            // Сохранить источник данных объекта и его идентификатор
            let source = info.item.source as! DgisSource
            let id = (info.item.item as! DgisMapObject).id

            // Выделить объект и входы в него
            let future = searchManager.searchByDirectoryObjectIds(objectIds: [id])

            self.getDirectoryObjectCancellable = future.sinkOnMainThread(
                receiveValue: {
                    [weak self] directoryObjects in
                    guard let self = self else { return }
                    guard let directoryObject = directoryObjects.first else { return }
                    guard let objectId = directoryObject.id else { return }

                    var selectedObjectIds = [objectId]
                    directoryObject.entrances.forEach { entrance in
                        selectedObjectIds.append(entrance.id)
                    }

                    source.setHighlighted(directoryObjectIds: selectedObjectIds, highlighted: true)
                },
                failure: { ... }
            )
        },
        failure: { ... }
    )
    ...
}
```

#### Для версии SDK 13.x

```swift
private func tap(point: ScreenPoint, tapRadius: ScreenDistance) {
    let scale = UIScreen.main.nativeScale
    let point = ScreenPoint(x: Float(location.x * scale), y: Float(location.y * scale))
    self.getRenderedObjectsCancellable?.cancel()
    let cancel = self.map.getRenderedObjects(centerPoint: point, radius: tapRadius).sink(
        receiveValue: {
            infos in
            // Получить ближайший к месту нажатия объект внутри установленного радиуса
            guard let info = infos.first(
                where: {
                    $0.item.source is DgisSource
                    && $0.item.item is DgisMapObject
                }
            ) else { return }

            // Сохранить источник данных объекта и его идентификатор
            let source = info.item.source as! DgisSource
            let id = (info.item.item as! DgisMapObject).id

            // Выделить объект и входы в него
            let future = searchManager.searchByDirectoryObjectId(objectId: id)

            self.getDirectoryObjectCancellable = future.sinkOnMainThread(
                receiveValue: {
                    [weak self] directoryObject in
                    guard let self = self else { return }
                    guard let directoryObject = directoryObject else { return }
                    guard let objectId = directoryObject.id else { return }

                    var selectedObjectIds = [objectId]
                    directoryObject.entrances.forEach { entrance in
                        selectedObjectIds.append(entrance.id)
                    }

                    source.setHighlighted(directoryObjectIds: selectedObjectIds, highlighted: true)
                },
                failure: { ... }
            )
        },
        failure: { ... }
    )
    ...
}
```

#### Для версии SDK 12.x

```swift
private func tap(point: ScreenPoint, tapRadius: ScreenDistance) {
    let scale = UIScreen.main.nativeScale
    let point = ScreenPoint(x: Float(location.x * scale), y: Float(location.y * scale))
    self.getRenderedObjectsCancellable?.cancel()
    let cancel = self.map.getRenderedObjects(centerPoint: point, radius: tapRadius).sink(
        receiveValue: {
            infos in
            // Получить ближайший к месту нажатия объект внутри установленного радиуса
            guard let info = infos.first(
                where: {
                    $0.item.source is DgisSource
                    && $0.item.item is DgisMapObject
                }
            ) else { return }

            // Сохранить источник данных объекта и его идентификатор
            let source = info.item.source as! DgisSource
            let id = (info.item.item as! DgisMapObject).id

            // Выделить объект и входы в него
            let future = searchManager.searchByDirectoryObjectId(objectId: id)

            self.getDirectoryObjectCancellable = future.sinkOnMainThread(
                receiveValue: {
                    [weak self] directoryObject in
                    guard let self = self else { return }
                    guard let directoryObject = directoryObject else { return }
                    guard let objectId = directoryObject.id else { return }

                    var selectedObjectIds = [objectId]
                    directoryObject.entrances.forEach { entrance in
                        selectedObjectIds.append(entrance.id)
                    }

                    source.setHighlighted(directoryObjectIds: selectedObjectIds, highlighted: true)
                },
                failure: { ... }
            )
        },
        failure: { ... }
    )
    ...
}
```

## Управление камерой

Для работы с камерой используется объект [Camera](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#camera), доступный через свойство `map.camera`.

### Перелёт

Чтобы запустить анимацию перелёта камеры, нужно вызвать метод [move()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#camera/move) и указать параметры перелёта:

-   `position` — конечная позиция камеры (координаты и уровень приближения). Дополнительно можно указать наклон и поворот камеры (см. [CameraPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position)).
-   `time` — продолжительность перелёта в секундах ([TimeInterval](https://developer.apple.com/documentation/foundation/timeinterval)).
-   `animationType` — тип анимации ([CameraAnimationType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#camera-animation-type)).

Функция `move()` возвращает объект [Future](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#Future), который можно использовать, чтобы обработать событие завершения перелета.

```swift
// Новая позиция камеры
let newCameraPosition = CameraPosition(
    point: GeoPoint(latitude: 55.752425, longitude: 37.613983),
    zoom: Zoom(value: 16)
)

// Запустить перелёт
let future = map.camera.move(
    position: newCameraPosition,
    time: 0.4,
    animationType: .linear
)

// Получить событие завершения перелета
let cancellable = future.sink { _ in
    print("Перелет камеры завершён.")
} failure: { error in
    print("Возникла ошибка: \(error.localizedDescription)")
}
```

### Получение состояния камеры

Текущее состояние камеры (находится ли камера в полёте) можно получить, используя свойство `state`. См. [CameraState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#camera-state) для списка возможных состояний камеры.

```swift
let currentState = map.camera.state
```

#### Для версии SDK 14.0.0 и выше

Чтобы подписаться на изменение состояния камеры, используйте `sinkOnStatefulChanges` для подписки на конкретную очередь. Для подписки на очереди `main` можно использовать `sinkOnStatefulChangesOnMainThread`.

```swift
// Подписаться
let connection = map.camera.sinkOnStatefulChangesOnMainThread(reason: .state) {
    [weak self] (state: CameraState) in
    print("Состояние камеры изменилось на \(state)")
}

// Отписаться
connection.cancel()
```

#### Для версии SDK 13.x

Чтобы подписаться на изменение состояния камеры, используйте `sinkOnStatefulChanges` для подписки на конкретную очередь. Для подписки на очереди `main` можно использовать `sinkOnStatefulChangesOnMainThread`.

```swift
// Подписаться
let connection = map.camera.sinkOnStatefulChangesOnMainThread(reason: .state) {
    [weak self] (state: CameraState) in
    print("Состояние камеры изменилось на \(state)")
}

// Отписаться
connection.cancel()
```

#### Для версии SDK 12.x

Чтобы подписаться на изменение состояния камеры, используйте `stateChannel.sink`.

```swift
// Подписаться
let connection = map.camera.stateChannel.sink { state in
    print("Состояние камеры изменилось на \(state)")
}

// Отписаться
connection.cancel()
```

### Получение позиции камеры

Чтобы получить текущую позицию камеры, используйте свойство `position` (см. структуру [CameraPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position)).

```swift
let currentPosition = map.camera.position
print("Координаты: \(currentPosition.point)")
print("Приближение: \(currentPosition.zoom)")
print("Наклон: \(currentPosition.tilt)")
print("Поворот: \(currentPosition.bearing)")
```

#### Для версии SDK 14.0.0 и выше

Чтобы подписаться на изменения позиции камеры (и угла наклона/поворота), используйте `sinkOnStatefulChanges` для подписки на конкретную очередь. Для подписки на очереди `main` можно использовать `sinkOnStatefulChangesOnMainThread`.

```swift
// Подписаться
let connection = map.camera.sinkOnStatefulChangesOnMainThread(reason: .position) {
    [weak self] (position: CameraPosition) in
    print("Изменилась позиция камеры или угол наклона или поворота.")
}

// Отписаться
connection.cancel()
```

#### Для версии SDK 13.x

Чтобы подписаться на изменения позиции камеры (и угла наклона/поворота), используйте `sinkOnStatefulChanges` для подписки на конкретную очередь. Для подписки на очереди `main` можно использовать `sinkOnStatefulChangesOnMainThread`.

```swift
// Подписаться
let connection = map.camera.sinkOnStatefulChangesOnMainThread(reason: .position) {
    [weak self] (position: CameraPosition) in
    print("Изменилась позиция камеры или угол наклона или поворота.")
}

// Отписаться
connection.cancel()
```

#### Для версии SDK 12.x

Чтобы подписаться на изменения позиции камеры (и угла наклона/поворота), используйте `positionChannel.sink`.

```swift
// Подписаться
let connection = map.camera.positionChannel.sink { position in
    print("Изменилась позиция камеры или угол наклона или поворота.")
}

// Отписаться
connection.cancel()
```

### Расчёт позиции камеры

Чтобы отобразить на экране объект или группу объектов, используйте метод расчёта позиции камеры [calcPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/method#calc-position-camera-geometry-style-zoom-to-tilt-relation-screen-area-tilt-bearing-size--):

```swift
// Чтобы «увидеть» два маркера на карте:

// Создать геометрию, которая охватывает оба объекта
let geometry = ComplexGeometry(geometries: [PointGeometry(point: point1), PointGeometry(point: point2)])
// Рассчитать нужную позицию
let position = calcPosition(camera: map.camera, geometry: geometry)
// Использовать рассчитанную позицию
map.camera.move(position: position)
```

Пример выше выдаст похожий результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_1_ios.png)

Маркеры обрезаются наполовину, так как у метода есть информация только о геометриях, а не объектах. В данном примере позиция маркера — это его центр. Метод рассчитал позицию так, чтобы вписать центры маркеров в активную область. Активная область отображается в виде красного прямоугольника по краям экрана. Чтобы отобразить маркеры целиком, вы можете задать активную область.

Например, задайте отступы слева и справа экрана:

```swift
let geometry = ComplexGeometry(geometries: [PointGeometry(point: point1), PointGeometry(point: point2)])

// Задать отступы слева и справа, чтобы маркеры отображались полностью
map.camera.padding.left = 100
map.camera.padding.right = 100
let position = calcPosition(camera: map.camera, geometry: geometry)
map.camera.move(position: position)
```

Результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_2_ios.png)

Помимо задания настроек в камере, вы можете задавать определённые параметры только для расчёта позиции. Например, указанные отступы можно задать только в методе расчёта позиции и получить такой же результат.

```swift
let geometry = ComplexGeometry(geometries: [PointGeometry(point: point1), PointGeometry(point: point2)])
// Задать активную область только для расчёта позиции
let position = calcPosition(camera: map.camera, geometry: geometry, screenArea: Padding(left: 100, right: 100))
map.camera.move(position: position)
```

Результат:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_3_ios.png)

На изображении видно, что активная область не изменилась, но маркеры вписаны полностью. Такой подход может приводить к неожиданному поведению, так как позиция камеры задаёт геокоординату, которая должна быть в точке позиции камеры (красный кружок в центре экрана). Настройки `padding`, `positionPoint` и `size` влияют на положение данной точки.

Если при вычислении позиции в метод будут переданы параметры, которые сместят точку позиции камеры, то использование результата приведёт к неожиданному поведению. Например, если вы задаёте асимметричную активную область, то изображение может сильно смещаться.

Пример установки одной и той же позиции для разных отступов:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/calc_position_example_compare_ios.png)

В качестве простого решения вы можете задавать все необходимые настройки в камере и использовать для расчёта позиции только камеру и геометрию. В случае, если используются дополнительные параметры, которые не устанавливаются для камеры, может потребоваться коррекция результата, чтобы сдвинуть изображение в нужную сторону.

### Настройка точки позиции и обзора камеры

Вы можете управлять отображением карты на экране, например, менять размер области видимости карты, при этом сохраняя позицию обзора. Для этого используйте экранные точки: точку позиции камеры [BaseCamera.positionPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-position-point) и точку обзора камеры [BaseCamera.viewPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-view-point).

  

Точка позиции камеры ([BaseCamera.positionPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-position-point)) — точка экрана, к которой привязана камера, с учётом отступов [BaseCamera.padding](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-padding). Точка задаётся относительно области видимости карты:

```swift
let cameraPositionPoint = CameraPositionPoint(x: 0.5, y: 0.5)
map.camera.setPositionPoint(positionPoint: Constants.cameraPositionPoint)
```

При изменении точки позиции камеры меняется область видимости карты и смещается точка наблюдения [CameraPosition.point](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position/var-point) — точка на местности в географических координатах, которая находится в точке позиции камеры. Угол наклона [CameraPosition.tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position/var-tilt) и угол поворота камеры [CameraPosition.bearing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position/var-bearing) не меняются:

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/camera-position-point-before.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/camera-position-point-after.png)  

Точка обзора камеры ([BaseCamera.viewPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-view-point)) — точка экрана, в которую направлен «взгляд» камеры. Точка задаётся относительно области видимости карты:

```swift
let cameraViewPoint = CameraViewPoint(x: 0.5, y: 0.5)
map.camera.setViewPoint(viewPoint: Constants.cameraViewPoint)
```

При изменении точки обзора камеры меняется направление обзора относительно точки наблюдения. Точка наблюдения [CameraPosition.point](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position/var-point) не смещается, также не меняется угол наклона [CameraPosition.tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position/var-tilt) и угол поворота камеры [CameraPosition.bearing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-position/var-bearing):

### visibleArea и visibleRect

У камеры есть два свойства, которые описывают геометрию видимой области, но делают это по-разному. [visibleRect](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-visible-rect) имеет тип [GeoRect](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-rect) и всегда является прямоугольником. [visibleArea](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-visible-area) представляет собой произвольную геометрию. Проще всего увидеть на примере с разными углами наклона камеры относительно карты:

-   При наклоне 45° `visibleRect` и `visibleArea` не будут равны: `visibleRect`, в данном случае, будет больше, т.к. он должен быть прямоугольником и должен содержать в себе `visibleArea`.
    
    Синим цветом изображена `visibleArea`, красным — `visibleRect`
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/tilt_45_ios.gif)
-   При наклоне 0° `visibleArea` и `visibleRect` будут совпадать, как видно из изменения цвета.
    

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/tilt_0_ios.gif)

### Определение попадания объекта в видимую область камеры

С помощью свойства [visibleArea](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera/var-visible-area) мы можем получить область карты, которая попадает в камеру, в виде [Geometry](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#geometry). С помощью метода [intersects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#geometry/intersects) мы можем получить пересечение видимой области камеры с нужной нам геометрией:

```swift
// Проверить, попадает ли маркер в видимую область карты
// let marker: Marker
let markerGeometry: Geometry = PointGeometry(point: marker.position)

let intersects: Bool = map.camera.visibleArea.intersects(geometry: markerGeometry)
```

## Поэтажные планы зданий

С помощью SDK вы можете отображать поэтажные планы зданий на карте и переключаться между этажами. Детальные поэтажные планы доступны только для определённых групп зданий (например, торговых центров). Чтобы начать работу, получите доступ к Places API и дополнительно к информации о поэтажных планах зданий. Подробнее см. в разделе [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/start).

Основной объект для работы с поэтажными планами — класс [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-manager), который доступен через свойство карты [indoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map).

Чтобы получить информацию о поэтажных планах здания, которое в данный момент отображается на карте, используйте свойство `focusedBuilding` класса [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-manager) или подпишитесь на канал `focusedBuildingChannel`.

```swift
// Получить информацию о текущем здании с поэтажными планами
let currentBuilding = map.indoorManager.focusedBuilding

// Подписаться на изменения текущего здания
let connection = map.indoorManager.focusedBuildingChannel.sink { building in
    if let building = building {
        print("Отображается здание с ID: \(building.id)")
        print("Количество этажей: \(building.levels.count)")
        print("Этаж по умолчанию: \(building.defaultLevelIndex)")
    } else {
        print("Поэтажные планы не отображаются")
    }
}

// Отписаться от уведомлений
connection.cancel()
```

### Показ и скрытие поэтажных планов

Чтобы управлять отображением поэтажных планов, используйте метод `setIndoorState()` класса [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-manager):

```swift
// Показать поэтажные планы
map.indoorManager.setIndoorState(newState: .enabled)

// Скрыть поэтажные планы
map.indoorManager.setIndoorState(newState: .disabled)
```

### Переключение между этажами

Чтобы переключаться между этажами, укажите индекс нужного этажа в свойстве `activeLevelIndex` объекта [IndoorBuilding](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-building):

```swift
// Получить информацию о текущем здании
let currentBuilding = map.indoorManager.focusedBuilding

if let currentBuilding = currentBuilding {
    // Получить информацию о всех этажах
    let levels = currentBuilding.levels
    print("Доступные этажи:")
    for (index, levelInfo) in levels.enumerated() {
        print("Этаж \(index): \(levelInfo.name)")
    }

    // Переключиться на первый этаж (индекс 0)
    currentBuilding.activeLevelIndex = 0

    // Переключиться на последний этаж
    currentBuilding.activeLevelIndex = UInt64(levels.count - 1)

    // Подписаться на изменения активного этажа
    let connection = currentBuilding.activeLevelIndexChannel.sink { levelIndex in
        let levelName = levels[Int(levelIndex)].name
        print("Активный этаж изменился на: \(levelName)")
    }
}
```

### Создание UI для управления этажами

Чтобы создать UI-элемент управления этажами, используйте модель [IndoorControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-control-model):

```swift
import UIKit
import DGis

class IndoorControlViewController: UIViewController {
    private let map: Map
    private var indoorControlModel: IndoorControlModel?
    private var levelNamesConnection: DGis.Cancellable?
    private var activeLevelConnection: DGis.Cancellable?
    private var levelButtonsStackView: UIStackView!
    
    init(map: Map) {
        self.map = map
        super.init(nibName: nil, bundle: nil)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()

        // Создать модель управления этажами
        indoorControlModel = IndoorControlModel(map: map)

        // Подписаться на изменения списка этажей
        levelNamesConnection = indoorControlModel?.levelNamesChannel.sinkOnMainThread { [weak self] levelNames in
            guard let self = self else { return }
            if !levelNames.isEmpty {
                Task { @MainActor in
                    self.updateLevelsUI(levelNames: levelNames)
                }
            } else {
                Task { @MainActor in
                    self.hideLevelsUI()
                }
            }
        }

        // Подписаться на изменения активного этажа
        activeLevelConnection = indoorControlModel?.activeLevelIndexChannel.sinkOnMainThread { [weak self] levelIndex in
            if let levelIndex = levelIndex {
                Task { @MainActor in
                    self?.updateActiveLevelUI(activeLevelIndex: Int(levelIndex))
                }
            }
        }
    }

    private func setupUI() {
        levelButtonsStackView = UIStackView()
        levelButtonsStackView.axis = .vertical
        levelButtonsStackView.spacing = 8
        levelButtonsStackView.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(levelButtonsStackView)

        NSLayoutConstraint.activate([
            levelButtonsStackView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 20),
            levelButtonsStackView.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20),
            levelButtonsStackView.widthAnchor.constraint(equalToConstant: 60)
        ])
    }

    private func updateLevelsUI(levelNames: [String]) {
        // Удалить существующие кнопки
        levelButtonsStackView.arrangedSubviews.forEach { $0.removeFromSuperview() }

        // Создать кнопки для каждого этажа
        for (index, levelName) in levelNames.enumerated() {
            let button = UIButton(type: .system)
            button.setTitle(levelName, for: .normal)
            button.backgroundColor = UIColor.systemGray6
            button.layer.cornerRadius = 8
            button.tag = index
            button.addTarget(self, action: #selector(levelButtonTapped(_:)), for: .touchUpInside)

            button.translatesAutoresizingMaskIntoConstraints = false
            button.heightAnchor.constraint(equalToConstant: 44).isActive = true

            levelButtonsStackView.addArrangedSubview(button)
        }

        levelButtonsStackView.isHidden = false
    }

    @objc private func levelButtonTapped(_ sender: UIButton) {
        // Переключиться на выбранный этаж
        indoorControlModel?.activeLevelIndex = UInt64(sender.tag)
    }

    private func updateActiveLevelUI(activeLevelIndex: Int) {
        // Обновить визуальное состояние кнопок
        for (index, button) in levelButtonsStackView.arrangedSubviews.enumerated() {
            if let button = button as? UIButton {
                if index == activeLevelIndex {
                    button.backgroundColor = UIColor.systemBlue
                    button.setTitleColor(.white, for: .normal)
                } else {
                    button.backgroundColor = UIColor.systemGray6
                    button.setTitleColor(.systemBlue, for: .normal)
                }
            }
        }
    }

    private func hideLevelsUI() {
        // Скрыть UI управления этажами
        levelButtonsStackView.isHidden = true
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)

        // Отписаться от уведомлений
        levelNamesConnection?.cancel()
        activeLevelConnection?.cancel()
    }
}
```

### Выделение этажей

Чтобы выделить определённый этаж (например, с важными объектами), используйте свойство `markedLevels` модели [IndoorControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-control-model):

```swift
// Установить отмеченные этажи
let markedLevels: Set<LevelId> = [
    LevelId(value: 70030076428115998),
    LevelId(value: 70030076428235234)
]
indoorControlModel?.markedLevels = markedLevels

// Проверить, отмечен ли этаж
let isMarked = indoorControlModel?.isLevelMarked(index: 1) ?? false // true для этажа с индексом 1
```

## Пробки на карте

Чтобы отобразить слой пробок на карте, создайте источник данных [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-source) и передайте его в метод карты [addSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/add-source).

```swift
let trafficSource = TrafficSource(context: sdk.context)
map.addSource(source: trafficSource)
```

## Дорожные события на карте

Вы можете настроить отображение на карте дорожных событий из данных 2ГИС, а также добавить собственные события.

### Отображение событий на карте

Чтобы показать слой дорожных событий на карте, создайте источник данных [RoadEventSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-source) и добавьте его на карту с помощью метода карты [addSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/add-source):

```swift
let roadEventSource = RoadEventSource(context: sdk.context)
map.addSource(source: roadEventSource)
```

Чтобы удалить созданный источник данных и все связанные с ним объекты, вызовите метод карты [removeSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/remove-source):

```swift
map.removeSource(source: roadEventSource)
```

### Добавление события

Вы можете добавить собственное дорожное событие на карту, которое смогут увидеть все пользователи карт 2ГИС. Вы можете разместить событие на карте только в радиусе 2 км от своего текущего местоположения.

1.  Создайте экземпляр менеджера объектов [RoadEventManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager):
    
    #### Для версии SDK 14.0.0 и выше
    
    ```swift
    self.roadEventManager = RoadEventManager.instance(context: sdk.context)
    ```
    
    #### Для версии SDK 13.x
    
    ```swift
    self.roadEventManager = RoadEventManager.instance(context: sdk.context)
    ```
    
    #### Для версии SDK 12.x
    
    ```swift
    self.roadEventManager = RoadEventManager(context: sdk.context)
    ```
    
2.  Добавьте событие одного из типов ниже (каждому типу соответствует своя иконка на карте):
    
    -   ДТП. Вызовите метод [createAccident()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager/create-accident) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-point)), затронутые полосы движения ([Lane](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#lane)) и текстовое описание события:
        
        ```swift
        let accidentLocation = GeoPoint(latitude: 55.751244, longitude: 37.618423)
        let accidentLanes: LaneOptionSet = [.left, .center] // затронуты левая и средняя полосы движения
        
        let accidentFuture = roadEventManager.createAccident(
            location: accidentLocation,
            lanes: accidentLanes,
            description: "ДТП на левой полосе"
        )
        
        // Обработать результат
        let accidentCancellable = accidentFuture.sink(
            receiveValue: { result in
                switch result {
                case .event(let event):
                    print("Событие ДТП успешно создано: \(event.id)")
                case .error(let error):
                    print("Ошибка при создании события: \(error)")
                }
            },
            failure: { error in
                print("Произошла ошибка: \(error)")
            }
        )
        ```
        
    -   Камера ГИБДД. Вызовите метод [createCamera()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager/create-camera) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-point)) и текстовое описание:
        
        ```swift
        let cameraLocation = GeoPoint(latitude: 55.752220, longitude: 37.615560)
        
        let cameraFuture = roadEventManager.createCamera(
            location: cameraLocation,
            description: "Камера контроля скорости"
        )
        
        // Обработать результат
        let cameraCancellable = cameraFuture.sink(
            receiveValue: { result in
                switch result {
                case .event(let event):
                    print("Событие камеры успешно создано: \(event.id)")
                case .error(let error):
                    print("Ошибка при создании события: \(error)")
                }
            },
            failure: { error in
                print("Произошла ошибка: \(error)")
            }
        )
        ```
        
    -   Перекрытие дорожного движения. Вызовите метод [createRoadRestriction()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager/create-road-restriction) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-point)) и текстовое описание:
        
        ```swift
        let restrictionLocation = GeoPoint(latitude: 55.753930, longitude: 37.620795)
        
        let restrictionFuture = roadEventManager.createRoadRestriction(
            location: restrictionLocation,
            description: "Дорога перекрыта для фестиваля"
        )
        
        // Обработать результат
        let restrictionCancellable = restrictionFuture.sink(
            receiveValue: { result in
                switch result {
                case .event(let event):
                    print("Событие перекрытия успешно создано: \(event.id)")
                case .error(let error):
                    print("Ошибка при создании события: \(error)")
                }
            },
            failure: { error in
                print("Произошла ошибка: \(error)")
            }
        )
        ```
        
    -   Дорожные работы. Вызовите метод [createRoadWorks()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager/create-road-works) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-point)), затронутые полосы движения ([Lane](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#lane)) и текстовое описание события:
        
        ```swift
        let roadWorksLocation = GeoPoint(latitude: 55.754800, longitude: 37.621000)
        let roadWorksLanes: LaneOptionSet = [.right] // затронута правая полоса движения
        
        let roadWorksFuture = roadEventManager.createRoadWorks(
            location: roadWorksLocation,
            lanes: roadWorksLanes,
            description: "Ремонт дорожного покрытия"
        )
        
        // Обработать результат
        let roadWorksCancellable = roadWorksFuture.sink(
            receiveValue: { result in
                switch result {
                case .event(let event):
                    print("Событие дорожных работ успешно создано: \(event.id)")
                case .error(let error):
                    print("Ошибка при создании события: \(error)")
                }
            },
            failure: { error in
                print("Произошла ошибка: \(error)")
            }
        )
        ```
        
    -   Комментарий. Вызовите метод [createComment()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager/create-comment) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-point)) и текстовое описание:
        
        ```swift
        let commentLocation = GeoPoint(latitude: 55.755000, longitude: 37.622000)
        
        let commentFuture = roadEventManager.createComment(
            location: commentLocation,
            description: "Осторожно, гололёд!"
        )
        
        // Обработать результат
        let commentCancellable = commentFuture.sink(
            receiveValue: { result in
                switch result {
                case .event(let event):
                    print("Комментарий успешно создан: \(event.id)")
                case .error(let error):
                    print("Ошибка при создании комментария: \(error)")
                }
            },
            failure: { error in
                print("Произошла ошибка: \(error)")
            }
        )
        ```
        
    -   Другое событие. Вызовите метод [createOther()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager/create-other) и укажите координаты события ([GeoPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#geo-point)), затронутые полосы движения ([Lane](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#lane)) и текстовое описание события:
        
        ```swift
        let otherLocation = GeoPoint(latitude: 55.756000, longitude: 37.623000)
        let otherLanes: LaneOptionSet = [.center, .right] // затронуты средняя и правая полосы движения
        
        let otherFuture = roadEventManager.createOther(
            location: otherLocation,
            lanes: otherLanes,
            description: "Препятствие на дороге"
        )
        
        // Обработать результат
        let otherCancellable = otherFuture.sink(
            receiveValue: { result in
                switch result {
                case .event(let event):
                    print("Другое событие успешно создано: \(event.id)")
                case .error(let error):
                    print("Ошибка при создании события: \(error)")
                }
            },
            failure: { error in
                print("Произошла ошибка: \(error)")
            }
        )
        ```
        

## Получение объектов по экранным координатам

Информацию об объектах на карте можно получить, используя пиксельные координаты. Для этого нужно вызвать метод карты [getRenderedObjects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/get-rendered-objects), указав координаты в пикселях и радиус в экранных миллиметрах (не более 30). Метод вернет отложенный результат, содержащий информацию обо всех найденных объектах в указанном радиусе на видимой области карты (массив [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#rendered-object-info)).

Пример функции, которая принимает координаты нажатия на экран и передает их в метод `getRenderedObjects()`:

```swift
private func tap(location: CGPoint) {
    let scale = UIScreen.main.nativeScale
    let point = ScreenPoint(x: Float(location.x * scale), y: Float(location.y * scale))
    let radius = ScreenDistance(30.0)
    self.getRenderedObjectsCancellable?.cancel()
    let cancel = map.getRenderedObjects(centerPoint: point, radius: radius).sink(
        receiveValue: {
            infos in
            // Первый объект в массиве — самый близкий к координатам
            guard let info = infos.first else { return }
            // Обработать результат в главной очереди
            DispatchQueue.main.async {
                [weak self] in
                self?.handle(selectedObject: info)
            }
        },
        failure: { error in
            print("Ошибка получения информации об объектах: \(error)")
        }
    )
    // Сохранить результат вызова, так как его удаление отменяет обработку
    self.getRenderedObjectsCancellable = cancel
}
```

#### Для версии SDK 14.0.0 и выше

Чтобы установить функцию обратного вызова для тапа по экрану:

-   **UIKit**: установите функцию обратного вызова [MapObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-tapped-callback) для тапа или лонгтапа в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uiview) с помощью методов [addObjectTappedCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uiview/add-object-tapped-callback) и [addObjectLongPressCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uiview/add-object-long-press-callback). В эту функцию обратного вызова придет [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#rendered-object-info) для объекта, который находится ближе всего к точке касания.
    
    ```swift
    ...
    let mapObjectTappedOrLongPress = MapObjectTappedCallback(callback: { [weak self] objectInfo in
        print("Произвольные данные объекта: \(objectInfo.item.item.userData)")
    })
    ...
    
    self.mapView.addObjectTappedCallback(callback: mapObjectTappedOrLongPress)
    self.mapView.addObjectLongPressCallback(callback: mapObjectTappedOrLongPress)
    ```
    
-   **SwiftUI**: установите функцию обратного вызова [MapObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-tapped-callback) для тапа или лонгтапа в [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view) с помощью методов [objectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view/object-tapped-callback) и [objectLongPressCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view/object-long-press-callback). В эту функцию обратного вызова придет [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#rendered-object-info) для объекта, который находится ближе всего к точке касания.
    
    ```swift
    ...
    let mapObjectTappedOrLongPress = MapObjectTappedCallback(callback: { [weak self] objectInfo in
        print("Произвольные данные объекта: \(objectInfo.item.item.userData)")
    })
    ...
    
    self.mapFactory.mapView
        .objectTappedCallback(callback: mapObjectTappedOrLongPress)
        .objectLongPressCallback(callback: mapObjectTappedOrLongPress)
    ```
    

#### Для версии SDK 13.x

Чтобы установить функцию обратного вызова для тапа по экрану:

-   **UIKit**: установите функцию обратного вызова [MapObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/class#map-object-tapped-callback) для тапа или лонгтапа в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-uiview) с помощью методов [addObjectTappedCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-uiview/add-object-tapped-callback) и [addObjectLongPressCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-uiview/add-object-long-press-callback). В эту функцию обратного вызова придет [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#rendered-object-info) для объекта, который находится ближе всего к точке касания.
    
    ```swift
    ...
    let mapObjectTappedOrLongPress = MapObjectTappedCallback(callback: { [weak self] objectInfo in
        print("Произвольные данные объекта: \(objectInfo.item.item.userData)")
    })
    ...
    
    self.mapView.addObjectTappedCallback(callback: mapObjectTappedOrLongPress)
    self.mapView.addObjectLongPressCallback(callback: mapObjectTappedOrLongPress)
    ```
    
-   **SwiftUI**: установите функцию обратного вызова [MapObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/class#map-object-tapped-callback) для тапа или лонгтапа в [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#map-view) с помощью методов [objectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#map-view) и [objectLongPressCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#map-view). В эту функцию обратного вызова придет [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#rendered-object-info) для объекта, который находится ближе всего к точке касания.
    
    ```swift
    ...
    let mapObjectTappedOrLongPress = MapObjectTappedCallback(callback: { [weak self] objectInfo in
        print("Произвольные данные объекта: \(objectInfo.item.item.userData)")
    })
    ...
    
    self.mapFactory.mapView
        .objectTappedCallback(callback: mapObjectTappedOrLongPress)
        .objectLongPressCallback(callback: mapObjectTappedOrLongPress)
    ```
    

#### Для версии SDK 12.x

Установите функцию обратного вызова [MapObjectTappedCallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/class#map-object-tapped-callback) для тапа или лонгтапа в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-uiview) с помощью методов [addObjectTappedCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-uiview/add-object-tapped-callback) и [addObjectLongPressCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-uiview/add-object-long-press-callback). В эту функцию обратного вызова придет [RenderedObjectInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/struct#rendered-object-info) для объекта, который находится ближе всего к точке касания.

```swift
...
let mapObjectTappedOrLongPress = MapObjectTappedCallback(callback: { [weak self] objectInfo in
    print("Произвольные данные объекта: \(objectInfo.item.item.userData)")
})
...

self.mapView.addObjectTappedCallback(callback: mapObjectTappedOrLongPress)
self.mapView.addObjectLongPressCallback(callback: mapObjectTappedOrLongPress)
```

## Распознаватель жестов карты

#### Для версии SDK 14.0.0 и выше

Для кастомизации распознавателя жестов карты задайте реализацию протокола [IMapGestureUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-gesture-uiview) в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uiview) и [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view) или реализацию [IMapGestureUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-gesture-uiview-factory) в [MapViewOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view-options).

Если ни одна из этих имплементаций не задана, используется реализация по умолчанию. Пример такой кастомизации распознавателя можно посмотреть [здесь](https://github.com/2gis/mobile-sdk-ios-demo/blob/master/app/Views/CustomGestures/CustomMapGestureView.swift).

#### Для версии SDK 13.x

Для кастомизации распознавателя жестов карты задайте реализацию протокола [IMapGestureUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-gesture-uiview) в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-uiview) и [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#map-view) или реализацию [IMapGestureUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-gesture-uiview-factory) в [MapOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#map-options).

Если ни одна из этих имплементаций не задана, используется реализация по умолчанию. Пример такой кастомизации распознавателя можно посмотреть [здесь](https://github.com/2gis/mobile-sdk-ios-demo/blob/master/app/Views/CustomGestures/CustomMapGestureView.swift).

#### Для версии SDK 12.x

Для кастомизации распознавателя жестов карты задайте реализацию протокола [IMapGestureUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-gesture-uiview) в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-uiview) или реализацию [IMapGestureUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-gesture-uiview-factory) в [MapOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/struct#map-options).

Если ни одна из этих имплементаций не задана, используется реализация по умолчанию. Пример такой кастомизации распознавателя можно посмотреть [здесь](https://github.com/2gis/mobile-sdk-ios-demo/blob/master/app/Views/CustomGestures/CustomMapGestureView.swift).

## Размещение View на карте

#### Для версии SDK 14.0.0 и выше

-   **UIKit**:
    
    [IMarkerUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-uiview-factory) — фабрика для создания UIView, привязанных к геокоординатам, находится в объекте [Container.markerViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container). Создайте [IMarkerUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-uiview) с помощью этой фабрики:
    
    ```swift
    let sdk: Container
    // Любой UIView, для примера возьмем UILabel
    let view: UILabel
    // Позиция на карте, к которой прикрепится view
    let position: GeoPointWithElevation
    // Точка внутри view, к которой будет привязана координата position
    let anchor: Anchor = Anchor()
    // Смещение в пикселях по осям
    let offsetX: CGFloat = 0.0
    let offsetY: CGFloat = 0.0
    
    sdk.markerViewFactory.make(
        view: view,
        position: position,
        anchor: anchor,
        offsetX: offsetX,
        offsetY: offsetY
    )
    ```
    
    Для отображения полученного UIView добавьте его методом `add()` объекта [IMarkerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-overlay-uiview), полученного из фабрики [IMapFactory.markerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    
-   **SwiftUI**:
    
    Создайте [MarkerView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#marker-view):
    
    ```swift
    let sdk: Container
    // Любой View
    let view: some View
    // Позиция на карте, к которой прикрепится view
    let position: GeoPointWithElevation
    // Точка внутри view, к которой будет привязана координата position
    let anchor: Anchor = Anchor()
    // Смещение в пикселях по осям
    let offsetX: CGFloat = 0.0
    let offsetY: CGFloat = 0.0
    
    let mapMarkerViewModel = DGis.MarkerViewModel(
        id: .init(),
        position: position,
        anchor: anchor,
        offsetX: offsetX,
        offsetY: offsetY
    )
    let mapMarkerView = DGis.MarkerView(
        viewModel: mapMarkerViewModel,
        content: view
    )
    markerOverlayView.add(mapMarkerView)
    ```
    
    Для отображения полученного View необходимо добавить его методом `add()` объекта [MarkerOverlayView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-overlay-uiview), полученного из фабрики [IMapFactory.markerOverlayView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    

#### Для версии SDK 13.x

-   **UIKit**:
    
    [IMarkerUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imarker-uiview-factory) — фабрика для создания UIView, привязанных к геокоординатам, находится в объекте [Container.markerViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/class#container). Создайте [IMarkerUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imarker-uiview) с помощью этой фабрики:
    
    ```swift
    let sdk: Container
    // Любой UIView, для примера возьмем UILabel
    let view: UILabel
    // Позиция на карте, к которой прикрепится view
    let position: GeoPointWithElevation
    // Точка внутри view, к которой будет привязана координата position
    let anchor: Anchor = Anchor()
    // Смещение в пикселях по осям
    let offsetX: CGFloat = 0.0
    let offsetY: CGFloat = 0.0
    
    sdk.markerViewFactory.make(
        view: view,
        position : position,
        anchor: anchor,
        offsetX: offsetX,
        offsetY: offsetY
    )
    ```
    
    Для отображения полученного UIView добавьте его методом `add()` объекта [IMarkerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imarker-overlay-uiview), полученного из фабрики [IMapFactory.markerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-factory).
    
-   **SwiftUI**:
    
    Создайте [MarkerView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/struct#marker-view):
    
    ```swift
    let sdk: Container
    // Любой View
    let view: some View
    // Позиция на карте, к которой прикрепится view
    let position: GeoPointWithElevation
    // Точка внутри view, к которой будет привязана координата position
    let anchor: Anchor = Anchor()
    // Смещение в пикселях по осям
    let offsetX: CGFloat = 0.0
    let offsetY: CGFloat = 0.0
    
    let mapMarkerViewModel = DGis.MarkerViewModel(
        id: .init(),
        position: position,
        anchor: anchor,
        offsetX: offsetX,
        offsetY: offsetY
    )
    let mapMarkerView = DGis.MarkerView(
        viewModel: mapMarkerViewModel,
        content: view
    )
    markerOverlayView.add(mapMarkerView)
    ```
    
    Для отображения полученного View, необходимо добавить его методом `add()` объекта [MarkerOverlayView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imarker-overlay-uiview), полученного из фабрики [IMapFactory.markerOverlayView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/13.6/interface#imap-factory).
    

#### Для версии SDK 12.x

[IMarkerUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imarker-uiview-factory) — фабрика для создания View, привязанных к геокоординатам, находится в объекте [Container](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/class#container/var-marker-view-factory). Создайте [IMarkerUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imarker-uiview) с помощью этой фабрики:

```swift
let sdk: Container
// Любой View, для примера возьмем UILabel
let view: UILabel
// Позиция на карте, к которой прикрепится view
let position: GeoPointWithElevation
// Точка внутри view, к которой будет привязана координата position
let anchor: Anchor = Anchor()
// Смещение в пикселях по осям
let offsetX: CGFloat = 0.0
let offsetY: CGFloat = 0.0

sdk.markerViewFactory.make(
    view: view,
    position : position,
    anchor: anchor,
    offsetX: offsetX,
    offsetY: offsetY
)
```

Для отображения полученного View, необходимо добавить его методом `add()` объекта [IMarkerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imarker-overlay-uiview), полученного из фабрики [IMapFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.10/interface#imap-factory).
