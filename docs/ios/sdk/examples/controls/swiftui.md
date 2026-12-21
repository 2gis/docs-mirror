# SwiftUI

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/controls/swiftui

## Карта

Все варианты поставки SDK содержат стандартный набор SwiftUI-элементов для управления картой, которые вы можете добавить в иерархию и использовать для управления параметрами карты.

Процесс создания и добавления `Map` описан в разделе [Создание карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#creating-map). Перечисленные ниже элементы объединены в [IMapViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-views-factory).

Стандартный набор включает в себя:

1.  [IndoorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#indoor-view) для переключения этажей.
    
2.  [TrafficView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#traffic-view) для управления видимостью пробок на карте.
    
3.  [ZoomView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#zoom-view) для масштабирования.
    
4.  В разработке.
    
5.  [CompassView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#compass-view) для отображения текущего угла поворота карты относительно севера.
    
6.  [CurrentLocationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#current-location-view) для перелёта к текущему местоположению пользователя.
    
7.  В разработке.
    
8.  В разработке.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_map_controls_1.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_map_controls_2.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_map_controls_3.png)
    

## Навигатор

Полный вариант поставки SDK содержит набор SwiftUI-элементов для отображения и управления навигацией. Все элементы объединены в [INavigationMapViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-views-factory) и [INavigationViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory).

Набор SwiftUI-элементов навигации состоит из:

1.  [ThermometerView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory/make-remaining-route-info-view) для отображения уровня пробок на маршруте.
    
2.  [NextManeuverView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory/make-remaining-route-info-view) для отображения информации о следующем манёвре.
    
3.  [SpeedView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory/make-remaining-route-info-view) для отображения текущей скорости и скоростного ограничения.
    
4.  [NavigationTrafficAndParkingView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-views-factory/make-navigation-traffic-and-parking-view) для управления видимостью пробок и парковок на карте.
    
5.  [NavigationZoomView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-views-factory/make-navigation-traffic-and-parking-view) для масштабирования (приближения и отдаления) карты.
    
6.  [NavigationCompassView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-views-factory/make-navigation-traffic-and-parking-view) для отображения текущего угла поворота карты относительно севера.
    
7.  [NavigationFollowingView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-views-factory/make-navigation-traffic-and-parking-view) для управления слежением за маркером местоположения.
    
8.  [RemainingRouteInfoView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory/make-remaining-route-info-view) для отображения информации в режиме [ведения по маршруту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#turn-by-turn-mode).
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_navi_controls_1.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_navi_controls_2.png)
    
9.  [RemainingRouteInfoView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory/make-remaining-route-info-view) для отображения информации в режиме [свободной навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#free-drive-mode).
    
10.  [RemainingRouteInfoView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-views-factory/make-remaining-route-info-view) для отображения информации в режиме [навигации внутри зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#indoor-navigation).
     
11.  [NavigationIndoorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-views-factory/make-navigation-traffic-and-parking-view) для выделения этажей, через которые проходит маршрут.
     
     ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_navi_controls_3.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_navi_controls_4.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/ios_navi_controls_5.png)
     

## Справочник

Все варианты поставки SDK содержат набор SwiftUI-элементов для поиска и отображения объектов справочника. Элементы объединены в [IDirectoryViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#idirectory-views-factory).

Набор элементов состоит из:

1.  [DirectorySearchView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-search-view) для отображения поисковой выдачи целиком: строки поиска, подсказок (при использовании [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview)), категорий и списка результатов.
2.  [SearchResultItemView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#search-result-item-view) для отображения мини-карточки объекта в списке результатов поиска.
3.  [DirectoryObjectView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-object-view) для отображения полноэкранной карточки объекта с подробной информацией о нём.

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/search.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/object_card_small.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/object_card.png)
