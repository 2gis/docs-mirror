# UI–элементы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/controls

## Карта

Все варианты поставки SDK содержат стандартный набор UI-элементов для управления картой, которые вы можете добавить в макет и использовать для управления параметрами карты.

Стандартный набор включает в себя:

1.  [IndoorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorWidget-class.html) для переключения этажей.
    
2.  [TrafficWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficWidget-class.html) для показа текущего уровня пробок и для управления видимостью пробок на карте.
    
3.  [ZoomWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ZoomWidget-class.html) для масштабирования (приближения и удаления) карты.
    
4.  [CompassWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CompassWidget-class.html) для отображения текущего угла поворота карты относительно севера.
    
5.  [MyLocationWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MyLocationWidget-class.html) для перелёта к текущему местоположению пользователя.
    
6.  В разработке.
    
7.  В разработке.
    
8.  В разработке.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_map_controls_1.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_map_controls_3.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_map_controls_2.jpg)
    

## Навигатор

Полный вариант поставки SDK содержит набор UI-элементов для отображения и управления навигацией. Все элементы могут быть использованы как наследники [MapWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidget-class.html) на любом уровне вложенности.

Набор UI-элементов навигации состоит из:

1.  [TrafficLineWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficLineWidget-class.html) для отображения уровня пробок на маршруте.
    
2.  [ManeuverWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ManeuverWidget-class.html) для отображения информации о следующем манёвре.
    
3.  [SpeedLimitWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SpeedLimitWidget-class.html) для отображения текущей скорости и скоростного ограничения.
    
4.  [NavigationTrafficWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationTrafficWidget-class.html) и [NavigationParkingWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationParkingWidget-class.html) для управления видимостью пробок и парковок на карте соответственно.
    
5.  [NavigationZoomWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationZoomWidget-class.html) для масштабирования (приближения и удаления) карты.
    
6.  [NavigationCompassWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationCompassWidget-class.html) для отображения текущего угла поворота карты относительно севера.
    
7.  [NavigationMyLocationWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationMyLocationWidget-class.html) для управления слежением за маркером местоположения.
    
8.  [DashboardWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DashboardWidget-class.html) для отображения информации в режиме [ведения по маршруту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#turn-by-turn-mode).
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_4.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_1.jpg)
    
9.  [DashboardWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DashboardWidget-class.html) для отображения информации в режиме [свободной навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#free-drive-mode).
    
10.  [DashboardWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DashboardWidget-class.html) для отображения информации в режиме [навигации внутри зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#indoor-navigation).
     
     ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_2.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_3.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_5.jpg)
     

## Справочник

[DgisSearchWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSearchWidget-class.html) — компонент, предоставляющий интерактивную строку поиска и список результатов. Является частью поставки как Full, так и Map-версии SDK.

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/search_control_overview_android.gif)

Чтобы добавить компонент `DgisSearchWidget` в ваш макет, выполните шаги ниже. Вы можете дополнительно настроить отображение результатов поиска (параметр `resultBuilder`) и изменить цветовую схему (параметр `colorScheme`):

```dart
DgisSearchWidget(
  colorScheme: const sdk.SearchWidgetColorScheme(
    searchBarBackgroundColor: Colors.transparent,
    searchBarTextFieldColor: Colors.white,
    objectCardTileColor: Colors.white,
    objectCardHighlightedTextStyle: TextStyle(),
    objectCardNormalTextStyle: TextStyle(),
    objectListSeparatorColor: Colors.lightBlue,
    objectListBackgroundColor: Colors.white,
  ),
  searchManager: searchManager,
  resultBuilder: (context, objects) {
    return SliverList(
      delegate: SliverChildBuilderDelegate(
        (context, index) {
          final item = objects[index];

          return item.fold(
            // Обработка результатов поиска (DirectoryObject)
            (directoryObject) {
              return ListTile(
                title: Text(directoryObject.title),
                subtitle: Text(directoryObject.subtitle),
                onTap: () {
                  // Обработка выбора объекта справочника
                  print('Selected: ${directoryObject.title}');
                },
              );
            },
            // Обработка поисковых подсказок
            (suggest) {
              return ListTile(
                title: Text(suggest.title.text),
                subtitle: Text(suggest.subtitle.text),
                onTap: () {
                  if (suggest.handler.isObjectHandler) {
                    final item =
                        suggest.handler.asObjectHandler!.item;
                    print('Selected object: ${item.title}');
                  } else if (suggest
                      .handler.isIncompleteTextHandler) {
                    final queryText = suggest
                        .handler.asIncompleteTextHandler!.queryText;
                    print('Complete search with: $queryText');
                  } else if (suggest.handler.isPerformSearchHandler) {
                    final searchQuery = suggest
                        .handler.asPerformSearchHandler!.searchQuery;
                    print('Perform search query');
                  }
                },
              );
            },
          );
        },
        childCount: objects.length,
      ),
    );
  },
)
```
