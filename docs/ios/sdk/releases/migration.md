# Миграция с предыдущих мажорных версий SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/releases/migration

## С версий 13.x на 14.x

### Для версий Full и Map

-   Повторно выгрузите стили: добавлены и обновлены стили для слоя `Работа`, лёгкого метро, адаптивных светофоров, GPX-треков и новых кастомных курсоров.
-   Удалён `MapOptions`. Начальные параметры карты разделены между [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options) и [MapViewOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view-options). В [Container.makeMapFactory()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container/make-map-factory) используйте параметры `options` и `mapViewOptions`.
-   Удалены `IMapFactory.makeModernMapViewsFactory()` и `IMapFactory.makeModernMapUIControlsFactory()`, а также отдельные `IModernMapViewsFactory` и `IModernMapUIControlsFactory`. Обновлённый дизайн стал основным: используйте [IMapFactory.makeMapViewsFactory()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory) и [IMapFactory.makeMapUIControlsFactory()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
-   Удалены методы одиночного поиска `SearchManager.searchById()`, `SearchManager.searchByDirectoryObjectId()`, `SearchManager.searchByIdWithLocale()` и `SearchManager.searchByDirectoryObjectIdWithLocale()`. Используйте [SearchManager.searchByIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-by-ids) и [SearchManager.searchByDirectoryObjectIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-by-directory-object-ids).
-   Удалены статические методы `SearchQueryBuilder.fromQueryText()`, `SearchQueryBuilder.fromRubricIds()`, `SearchQueryBuilder.fromQueryTextAndRubricIds()`, `SearchQueryBuilder.fromOrgId()` и `SearchQueryBuilder.fromBuildingId()`. Используйте [SearchQueryBuilder.fromQuery()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/from-query) и методы [SearchQueryBuilder.setQueryText()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-query-text), [SearchQueryBuilder.setRubricIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-rubric-ids), [SearchQueryBuilder.setOrgId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-org-id) и [SearchQueryBuilder.setBuildingIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-building-ids).
-   [SearchQueryBuilder.setOrgId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-org-id) теперь принимает обязательный параметр `OrgId`, а `SearchQueryBuilder.setBuildingId()` заменён на [SearchQueryBuilder.setBuildingIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-building-ids).
-   Удалены `SearchQueryBuilder.setSpatialRestriction()` и `SearchQueryBuilder.setGeoPoint()`. Используйте [SearchQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-restriction-geometry) и [SearchQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-territory-of-interest).
-   В [PackedSearchQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query) свойства `orgId`, `buildingId` и `spatialRestriction` заменены на [PackedSearchQuery.orgIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-org-ids), [PackedSearchQuery.buildingIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-building-ids), [PackedSearchQuery.geometryRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-geometry-restriction), [PackedSearchQuery.areaOfInterest](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-area-of-interest) и [PackedSearchQuery.territoryOfInterest](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-territory-of-interest).
-   В [SuggestQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#suggest-query-builder) удалены статические методы `fromQueryText()` и `fromQuery()`. Используйте [SuggestQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#suggest-query-builder/set-restriction-geometry) и [SuggestQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#suggest-query-builder/set-territory-of-interest) для задания пространственных ограничений.
-   Из [WorkStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status) удалены свойства `isOpen` и `description`. Используйте [WorkStatus.openStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-open-status), [WorkStatus.openStatusHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-open-status-hint), [WorkStatus.scheduleHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-schedule-hint) и [WorkStatus.breakHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-break-hint).
-   В [MultiTouchRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#multi-touch-recognize-settings) свойство `multitouchShiftThresholdMm` переименовано в [MultiTouchRecognizeSettings.multiTouchShiftThresholdMm](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#multi-touch-recognize-settings/var-multi-touch-shift-threshold-mm).

### Дополнительно для версии Full

-   Из [SoundCategory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#sound-category) удалено значение `humps`.

## С версий 12.x на 13.x

### Для версий Full и Map

-   Повторно выгрузите стили: исправлены ошибки отображения пользовательских и иммерсивных объектов.
    
-   Обновлены все слои групп `Roads` для отображения иммерсивных дорог в основном режиме карты.
    
-   Добавлена группа `Traffic v13.0.0` для отображения новых цветов тайлов с пробками.
    
-   Добавлена группа `Car route line v13.0.0` для отображения автомобильных маршрутов на иммерсивных дорогах.
    
-   Для изоляции потоков и совместимости с Swift 6 в проект добавлен атрибут `@MainActor` и отмечены протоколы, структуры и функции как `Sendable`.
    
-   Минимальная поддерживаемая версия iOS обновлена до 16.0.
    
-   Основные изменения в SwiftUI-элементах:
    
    -   Переименован основной слой карты `MapViewOverlay` в [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view) и переименованы все методы для настройки слоя.
    -   Переименовано свойство `IMapFactory.mapViewOverlay` в [IMapFactory.mapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    -   Переименована фабрика SwiftUI-элементов управления картой `IMapControlViewFactory` в [IMapViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-views-factory).
    -   Переименованы методы SwiftUI-элементов для создания дорожных событий [RoadEventCreatorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-creator-view).
    -   Переименованы методы SwiftUI-элементов для настройки отображения информации о дорожном событии [RoadEventInfoView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-info-view).
    -   Переименованы пользовательские SwiftUI-маркеры и контейнеры на карте `MapMarkerView`, `MapMarkerViewModel` и `MapMarkerViewOverlay` в [MarkerView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#marker-view), [MarkerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#marker-view-model) и [MarkerOverlayView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#marker-overlay-view) соответственно.
    -   Переименовано свойство `IMapFactory.mapMarkerViewOverlay` в [IMapFactory.markerOverlayView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    -   Переименован основной слой навигатора `NavigatorView` в [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view).
    -   Переименован метод `NavigatorView.navigatorViewFinishButtonCallback()` в [NavigationView.finishButtonCallback()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view).
    -   Переименована фабрика SwiftUI-элементов управления навигатором `INavigatorViewFactory` в [INavigationViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-view-factory).
-   Основные изменения в UIKit-элементах:
    
    -   Переименован основной слой карты `IMapView` в [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uiview).
    -   Переименовано свойство `IMapFactory.mapView` в [IMapFactory.mapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    -   Переименованы интерфейсы слоя обработки жестов `IMapGestureView` и `IMapGestureViewFactory` в [IMapGestureUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-gesture-uiview) и [IMapGestureUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-gesture-uiview-factory) соответственно.
    -   Переименовано свойство `IMapFactory.gestureView` в [IMapFactory.gestureUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    -   Переименованы пользовательские UIKit-маркеры и контейнеры на карте `IMarkerView`, `IMarkerViewFactory` и `IMarkerViewOverlay` в [IMarkerUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-uiview), [IMarkerUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-uiview-factory) и [IMarkerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imarker-overlay-uiview) соответственно.
    -   Переименован объект `IMapFactory.markerViewOverlay` в [IMapFactory.markerOverlayUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
    -   Переименована фабрика UIKit-элементов управления картой `IMapControlFactory` в [IMapUIControlsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uicontrols-factory).
    -   Переименованы все публичные классы UIKit-элементов управления, моделей и их фабрик. Например, `ZoomControl` переименован в [ZoomUIControl](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#zoom-uicontrol), `TrafficControl` переименован в [TrafficUIControl](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-uicontrol), `IndoorControl` переименован в [IndoorUIControl](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-uicontrol) и т. д.
    -   Переименована фабрика UIKit-элементов управления карточками дорожных событий `RoadEventCardViewOptions` в [IRoadEventUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#iroad-event-uiview-factory).
    -   Переименован объект `IRoadEventCardView` в [IRoadEventInfoUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#iroad-event-info-uiview).
    -   Переименован объект `ICreateRoadEventView` в [IRoadEventCreatorUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#iroad-event-creator-uiview).
    -   Переименован объект `RoadEventCardViewOptions` в [RoadEventInfoViewOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-info-view-options).
    -   Переименован основной слой навигатора `INavigationView` в [INavigationUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-uiview).
    -   Переименована фабрика UIKit-элементов управления навигатором `INavigationViewControlsFactory` в [INavigationUIControlsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-uicontrols-factory).
    -   Переименована фабрика UIKit-элементов управления картой `INavigationMapControlsFactory` в [INavigationMapUIControlsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#inavigation-map-uicontrols-factory).
-   Теперь для отслеживания изменений состояний камеры используется единый канал [BaseCamera.changed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera) вместо отдельных каналов для каждого свойства. Заменены подписки и добавлена дополнительная фильтрация причин изменений.
    
-   Изменён способ создания некоторых классов:
    
    -   Удалена функция `getSystemMemoryManager`. Чтобы получить объект для управления системной памятью, используйте метод [SystemMemoryManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#system-memory-manager).
    -   Удалён конструктор [SearchHistory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-history). Чтобы получить объект истории поиска, используйте метод [SearchHistory.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-history).
    -   Удалён конструктор [RoadEventManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager). Чтобы получить объект для работы с дорожными событиями, используйте метод [RoadEventManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager).
    -   Удалена функция `getHttpCacheManager`. Чтобы получить объект для управления HTTP-кешем, используйте метод [HttpCacheManager.get()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#http-cache-manager).
    -   Удалена функция `getLocaleManager`. Чтобы получить объект для управления локалями приложения, используйте метод [LocaleManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#locale-manager).
    -   Удалён конструктор [TrafficCollector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-collector). Чтобы получить объект для управления сервисом сбора информации о дорожном движении, используйте метод [TrafficCollector.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-collector).
    -   Удалена функция `getAudioSettings`. Чтобы получить объект для управления звуком приложения, используйте метод [AudioSettings.get()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#audio-settings).
    -   Удалена функция `getPackageManager`. Чтобы получить объект для работы с пакетами, используйте метод [PackageManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#package-manager).
    -   Удалена функция `getTerritoryManager`. Чтобы получить объект для работы с территориями, используйте метод [TerritoryManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#territory-manager).
    -   Удалена функция `getTerritoriesAlongRouteProvider`. Чтобы получить объект для извлечения списка территорий вдоль маршрута, используйте конструктор [TerritoriesAlongRouteProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#territories-along-route-provider).
    -   Удалена функция `getVoiceManager`. Чтобы получить объект для управления голосовыми пакетами, используйте метод [VoiceManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#voice-manager).
-   Свойство `buildingLevels` для получения этажных планов удалено из [DirectoryObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#directory-object).
    
-   Свойство [DirectoryObject.buildingInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#directory-object) теперь опциональное.
    
-   Свойство [BuildingInfo.buildingId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#building-info) теперь обязательное и не может быть пустым.
    
-   Свойство [LevelInfo.id](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#level-info) теперь опциональное.
    
-   Изменён тип свойства [PublicTransportDirectoryRouteInfo.color](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-directory-route-info) с `Int?` на `Color?`.
    
-   Метод [SearchQueryBuilder.setGeoPoint()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-geo-point) теперь принимает опциональный тип значения.
    
-   Метод [SearchQueryBuilder.setRadius()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-radius) теперь принимает опциональный тип значения.
    

### Дополнительно для версии Full

-   Удалены функция `getRoadMacroGraph` и класс `RoadMacroGraph`. Теперь для построения офлайн-маршрутов между соседними регионами достаточно скачать пакеты нужных регионов.
-   Удалены класс для настройки позиции бабла с полосами на маршруте (`LanesCalloutMapPosition` и `RouteMapObject.lanesCalloutPositions`) и свойство в [RouteMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#route-map-object).
-   Переименован класс `UIntRouteLongAttribute` в [DoubleRouteLongAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#double-route-long-attribute).
-   Изменён тип свойства [Route.trafficLights](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#route) с [VoidRouteAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#void-route-attribute) на [StringRouteAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#string-route-attribute).
-   Добавлен новый вид транспорта `motorcycle` (мотоцикл) в [TransportType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#transport-type).
-   Добавлены параметры для настройки уровня масштабирования для стиля в конструктор [SpeedRangeToStyleZoom](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#speed-range-to-style-zoom).
-   Добавлены значения для пандусов `rampDown`, `rampUp`, `smoothRampDown` и `smoothRampUp` в [RoadSubtype](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#road-subtype).
-   Добавлены новые значения позиций и ориентиров в [CarInstructionCrossroadLandmark](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#car-instruction-crossroad-landmark).
-   Добавлены значения цветов `deepGreen` и `orange` в [TrafficSpeedColor](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#traffic-speed-color).
-   Добавлен флаг `crossing` для отображения начала и конца переправы на маршруте в [RouteMapObjectDisplayFlag](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#route-map-object-display-flag).
-   Добавлен новый тип точки маршрута `crossing` (начало и конец переправы) в [RoutePointKind](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#route-point-kind).
-   Добавлены значения для оповещений о событиях `betterRoute` («маршрут лучше») и `humps` (искусственные дорожные неровности) в [SoundCategory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#sound-category).

## С версий 10.x на 12.x

### Для версий Full и Map

-   Повторно выгрузите стили.
-   Для корректного отображения маркера геопозиции скопируйте соответствующие слои.
-   Удалён параметр `Container.apiKeyOptions`. Теперь вы можете передавать явно источник файл ключа с помощью `KeySource`, `KeyFromAsset`, `KeyFromFile` и `KeyFromString`.
-   Удалён параметр `Container.vendorConfigFile`. Теперь вы можете передавать явно источник файл конфигурационных настроек с помощью `VendorConfig`, `VendorConfigFromAsset`, `VendorConfigFromFile` и `VendorConfigFromString`.
-   Удалены методы `Container.makeStyleFactory()`, `Container.makeSearchManagerFactory()`, `Container.makeSourceFactory()`, `Container.makeImageFactory()` и `Container.makeLocaleManager()`. Вместо них используйте поля `Container.styleFactory`, `Container.searchManagerFactory`, `Container.sourceFactory`, `Container.imageFactory` и `Container.localeManager`.
-   Удалены `IPositioningServicesFactory` и параметр `Container.positioningServices`. Теперь при создании `Container` нужно передавать отдельно `Container.locationProvider` и `Container.magneticHeadingProvider`.
-   Удалён `ILocationService`. Вместо него используйте `LocationService` с аналогичным функционалом.
-   Удалены `MyLocationController` и `MapLocationController.myLocationIndicatorController`. Для настройки источника маркера геопозиции используйте [MyLocationControllerSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/struct#my-location-controller-settings). В [INavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/INavigationView) теперь не происходит подмена источника геопозиции.
-   Структура [HttpOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/struct#http-options) изменена с сохранением функциональности.
-   В [LogOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/struct#log-options) переименованы поля: вместо `osLogLevel` и `customLogLevel` теперь `systemLevel` и `customLevel`.
-   В [LogLevel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/enumeration#log-level) переименованы значения: вместо `disabled` и `fault` теперь `off` и `fatal`.
-   Удалено значение `CameraState.followPosition`. Вместо него ориентируйтесь на значение [Camera.behaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/class#camera/var-behaviour).
-   Добавлены значения для [SuggestedType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/enumeration#suggested-type), [SuggestorType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/enumeration#suggestor-type) и [ObjectType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/enumeration#object-type) и теперь соответствуют результатам Places API.
-   Приведены к стандарту именования значения [MyLocationMapObjectMarkerType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/enumeration#my-location-map-object-marker-type).
-   Удалён метод `createRasterTileDataSource()` и добавлен новый источник [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/class#raster-tile-source) с возможностью задания прозрачности растровых тайлов.

### Дополнительно для версии Full

-   Для отображения иммерсивных дорог реальной ширины и для корректного взаимодействия остальных объектов с иммерсивными дорогами в режиме навигации выгрузите последние стили Mobile SDK и примените свои настройки.
-   Удалён `AudioVolume`. Теперь вы можете задавать громкость инструкций от 0 до 100 через [AudioSettings.volume](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0/class#audio-settings/var-volume).
-   Удалены `AudioOptions` и `IAudioSettings`. Используйте `AudioSettings` для настройки звука.
-   Добавлен флаг [RouteMapObjectDisplayFlag.immersiveRouteParts](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/12.0.0-alpha.8/RouteMapObjectDisplayFlag#nav-lvl1--immersiveRouteParts) для использования иммерсивной геометрии для отрезков маршрута.

## С версий 7.x на 10.x

### Для версий Full и Map

-   Повторно выгрузите стили.
    
-   Изменена работа с [FollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#follow-controller):
    
    -   Удалены методы `createRawMyLocationController()` и `createSmoothMyLocationController()`. Добавлен конструктор [MyLocationController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#my-location-controller) для создания контроллера перемещения маркера геопозиции.
    -   Удалены значения `FollowBearing.satellite` и `FollowBearing.magnetic`, т. к. теперь не нужно указывать источник направления. Добавлено значение [FollowBearing.on](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/enumeration#follow-bearing) для включения слежения — источник выбирается автоматически.
    -   Удалено поле [FollowPosition.tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/struct#follow-position). Добавлен новый конструктор [CameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/struct#camera-behaviour) с параметром `tilt` для слежения только за наклоном.
    -   Удалены значения `FollowValue.satelliteBearing`, `FollowValue.magneticBearing` и `FollowValue.accuracy`. Вместо них добавлено значение [FollowValue.bearing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/enumeration#follow-value) с автоматическим выбором источника.
    -   Удалены методы `satelliteBearing()`, `magneticBearing()` и `accuracy()` из интерфейса [CustomFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/interface#custom-follow-controller). Вместо них добавлен метод [CustomFollowController.bearing()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/interface#custom-follow-controller).
    -   Удалены методы `setClock()`, `satelliteBearing()`, `magneticBearing()` и `accuracy()` из [FollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#follow-controller). Вместо них добавлены методы `onAddedToMap()`, `onRemovedFromMap()` и `bearing()`.
    -   Удалён канал `FollowController.nextTimestampChannel`. Вместо него добавлен [FollowController.changedChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#follow-controller).
    -   Изменена сигнатура метода [FollowController.updateValues()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#follow-controller).
    -   Удалён контроллер `PlatformLocationFollowController`. Вместо него добавлены контроллеры [BearingFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#bearing-follow-controller) и [CoordinatesFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#coordinates-follow-controller) для слежения за направлением карты и за координатами позиции карты, соответственно.
    -   Изменён конструктор контроллера [StyleZoomFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#style-zoom-follow-controller). Удалён метод `StyleZoomFollowController.setAnimationDuration()`.
    -   Изменён конструктор контроллера [TiltFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#tilt-follow-controller). Удалены методы `TiltFollowController.setTilt()` и `TiltFollowController.setAnimationDuration()`.
    -   Изменены параметры метода [FollowController.setThresholds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#follow-controller) на типизированные.
    -   Удалён класс `FollowControllerClock`. Тип параметра в методе [FollowController.setClock](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#follow-controller) заменён на timestamp.
    -   Удалён `TransitionType`. Конструктор [MyLocationControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#my-location-control-model) теперь не принимает `transitionType`. Удалён параметр `transitionType` из конструктора [CameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/struct#camera-behaviour).
    -   Удалён `MyLocationDirectionBehaviour`. Конструктор источника геопозиции [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#my-location-map-object-source) теперь не принимает `directionBehaviour`. Удалён метод `MyLocationMapObjectSource.setDirectionBehaviour()`.
-   Удалено поле `BaseCamera.styleZoomToTiltRelation`.
    
-   Переименован класс `MagneticHeadingProvider` в `HeadingProvider`.
    
-   Конструкторы динамических объектов [Circle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#circle), [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#marker), [Polygon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#polygon) и [Polyline](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#polyline) помечены как `throws`.
    
-   Удалена опция [MapOptions.mapRendererType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/struct#map-options) и enum `MapRendererType`. Теперь всегда включён `Metal` для рендеринга карты.
    
-   Удалены `Circle.position` и `Circle.radius`. Вместо них добавлены методы [Circle.setPosition()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#circle) и [Circle.setRadius()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#circle), которые могут генерировать исключение.
    
-   Структура [Locale](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/struct#locale) теперь создаётся на основе отдельных значений языка `language` и региона `region`.
    
-   Из сборки версии **Map** удалены [PackageManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#package-manager) и [Package](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#package), что уменьшило размер продукта.
    

### Дополнительно для версии Full

-   Метод [Voice.playWelcome()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#voice) теперь возвращает [Future](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#future), который становится готовым, когда проигрывание сэмпла завершается.
-   Удалено поле `RoadSubtype.stairway`. Вместо него добавлены поля [RoadSubtype.stairwayUp](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/enumeration#road-subtype) и [RoadSubtype.stairwayDown](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/enumeration#road-subtype) для использования лестниц с явным направлением.
-   Удалено поле `NavigationFollowController.mapTiltController`.
-   При запуске навигатора в режиме ведения или симуляции с маршрутом на общественном транспорте теперь генерируется исключение.
-   Отключено кеширование тайлов `FreeRoam` при навигации.
-   [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/class#my-location-map-object-source) для навигатора теперь устанавливается внутри [INavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/10.0/INavigationView).

## С версий 5.x на 7.x

### Для версий Full и Map

-   Повторно выгрузите стили.
-   Удалены методы `DgisSource.createOnlineDgisSource()` и `DgisSource.createOfflineDgisSource()`. Вместо них используйте метод `DgisSource.createDgisSource()` с дополнительным параметром `DgisSourceWorkingMode` для установки режима работы карты. Доступно четыре режима работы: `online`, `offline`, `hybridOnlineFirst` и `hybridOfflineFirst`.
-   `FollowController` теперь возвращает `StyleZoom`, а не `Zoom`.
-   `FollowValue.zoom` переименован в `FollowValue.styleZoom`.
-   `ZoomFollowController` переименован в `StyleZoomFollowController`.
-   `ZoomToTiltRelation` переименован в `StyleZoomToTiltRelation`.
-   `SpeedRangeToZoom` переименован в `SpeedRangeToStyleZoom`.
-   Метод `Projection.screenToMap()` теперь вместо исключения возвращает пустое значение, если точка находится за пределами карты.
-   Удалены методы `BaseCamera.setPadding()` и `BaseCamera.setPositionPoint()`. Удалён enum `CameraPositionPointChangeBehaviour`. Поле `BaseCamera.padding` теперь является свойством.
-   Удалены методы `Camera.animatedMoveStarted()` и `Camera.animatedMoveFinished()`. Вместо них используйте канал `Camera.stateChannel`.
-   Методы `SearchManager.createOnlineManager()`, `SearchManager.createOfflineManager()` и `SearchManager.createSmartManager()` помечены как `throws`.
-   Удалены свойства `BaseCamera.position` и `BaseCamera.zoomRestrictions`. Методы `BaseCamera.setPosition()`, `BaseCamera.setZoomRestrictions()` и `BaseCamera.setPositionPoint()` помечены как `throws`.
-   Удалено свойство `Map.fontIconSizeMultiplier`. Метод `Map.setFontIconSizeMultiplier()` помечен как `throws`.
-   Конструктор `NavigationManager` и методы `NavigationManager.start()` и `NavigationManager.startSimulation()` помечены как `throws`.
-   `Container.context` и остальные методы-фабрики `Container` помечены как `throws`.

### Дополнительно для версии Full

-   Изменены названия в `ZoomFollowSettings`, чтобы лучше соответствовать назначению.
-   Удалён метод `Model.applyBetterRoute()`. Вместо него добавлен метод `Model.betterRouteResponse()` и enum `BetterRouteResponse` для работы с альтернативными маршрутами.
-   Удалено значение `State.freeRoam`. Чтобы определить, что навигатор находится в режиме свободной навигации, используйте значение `RouteInfo.routeBuildOptions` (оно должно быть пустым).

## С версий 4.x на 5.x

### Для версий Full и Map

-   Изменена сигнатура методов:
    
    -   `zoomOutToFit()` теперь принимает только камеру и геометрию.
    -   `calcPosition()` теперь принимает активную область, угол наклона и поворота карты, поэтому теперь необязательно предварительно настраивать камеру для расчёта позиции.
-   Конструктор `ZoomFollowController` теперь принимает параметр `Map`.
    
-   Удалены методы `osmCopyrightAnimationDuration()` и `showOSMCopyright()` из класса `MapView`.
    

### Дополнительно для версии Full

-   Удалён избыточный класс `RoutePosition`. Вместо него используйте `RoutePoint`.
-   Удалено свойство `Model.cameraProgressChannel`. Вместо него используйте класс `CameraNotifier`.
-   Изменён тип `Traffic.durations` с `MillisecondsRouteAttribute` на `SecondsRouteLongAttribute` и повышена точность значений.
-   Изменён тип `Route.obstacles` на `ObstacleInfoRouteAttribute` и добавлена дополнительная информация.

## С версий v2.x на 4.x

### Для версий Full и Map

-   Обратитесь в [службу поддержки 2ГИС](mailto:api@2gis.ru) для получения нового ключа для использования Mobile SDK. Обязательно укажите `appId` приложения, для которого будет создан ключ. Полученный файл ключа `dgissdk.key` нужно либо добавить в корень приложения, либо при инициализации Mobile SDK передать объект структуры `ApiKeyOptions` с указанием пути до файла.
-   Удалена структура `APIKeys`. Вместо неё в `Container.init` первым параметром передайте объект структуры `ApiKeyOptions`, который содержит путь до файла `dgissdk.key`. Объект по умолчанию `ApiKeyOptions.default` пытается получить файл из корня приложения.
-   Обновите стили.
-   Переименован класс `DirectoryObjectId` в `DgisObjectId`.
-   Удалены функции `serialize` и `deserialize` для `CameraPosition`. Вместо них используйте новый механизм сериализации `PackedMapState`.
-   Удалены методы `SearchQueryBuilder.setLocation()` и `SuggestQueryBuilder.setLocation()`. Теперь значение автоматически берётся из источника геопозиции.
-   Удалён метод `PackedSearchQuery.location()`.
-   Удалены `SearchResultMarkerObject` и `SearchResultMarkerSource` для генерализации маркеров поисковой выдачи, т. к. невозможно динамически добавлять или удалять объекты. В качестве альтернативы вы можете реализовать генерализацию маркеров или воспользоваться кластеризацией.
-   При создании `MyLocationMapObjectSource` по умолчанию используется `SmoothMyLocationController` вместо `RawMyLocationController`.

### Дополнительно для версии Full

-   Удалены списки с информацией о маршруте в `RouteInfo`: `cameras`, `instructions`, `laneSigns` и т. д. Удалены индексы текущих элементов `Model.cameraIndexChannel` и `Model.instructionIndexChannel`. Вместо этого получайте информацию непосредственно из маршрута и текущей позиции. Например, для получения ближайшей камеры используйте `Model.route.route.cameras.findNearForward(position)`.
    
-   Переименованы параметры поиска маршрута:
    
    -   `BicycleRouteSearchOptions.avoidUnderpasses`в `avoidUnderpassesAndOverpasses`;
    -   `CarRouteSearchOptions.avoidFerry` в `avoidFerries`;
    -   `TruckRouteSearchOptions actualWeight`, `maxPermissibleWeight` в `actualMass`, `maxPermittedMass`.
-   Значение enum `RoadType.road` разделено на подтипы `RoadType.highway`, `RoadType.federalRoad` и другие.
    
-   Заменён метод `VoiceSelector.setVoice()` на свойство `voice`.
    
-   Удалены `Model.durationChannel`, `Model.routeDurationChannel`. Вместо них используйте `Model.dynamicRouteInfo.traffic.durations.calculateDuration(routePoint)`.
    
-   Изменён набор значений в enum `RoadSurface`.
    
-   Удалены `Model.navigationActiveChannel`, `NavigationManager.uiSettings`. Вместо них для получения активности навигатора используйте новый класс `ActivityTracker`.
    

## С версий 1.x на 2.x

-   Вместо `Arcdegree` используйте отдельные типы `Bearing`, `Latitude` и `Longitude` для задания поворота камеры, широты и долготы.
    
-   Изменён API для работы с пробками:
    
    -   Переименован `TrafficScore` в `TrafficScoreProvider`.
    -   Переименован `TrafficScoreValue` в `TrafficScore`.
    -   Удалён `TrafficManager`.
    -   `TrafficScoreProvider` теперь создаётся через конструктор.
-   Исправлено падение приложения, когда при создании карты не создавался `GLContext`. Теперь в случае ошибки возникает исключение `GLContextError`.
    
-   Переименован метод `LocaleManager.setOverridedLocales()` в `overrideLocales()`.
    
-   Удалено получение очереди позиционирования через `IPositioningServicesFactory.positioningQueue`. Теперь внутри реализации протокола `ILocationProvider` не нужно вызывать callback через очередь.
    
-   Исправлены и изменены API пользовательских контроллеров камеры. Теперь контроллер может быть только один. Для добавления и удаления используйте методы `Camera.setCustomFollowController()` и `Camera.removeCustomFollowController()`.
