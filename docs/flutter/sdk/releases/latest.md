# Релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/releases/latest

## 14.3.0 (2026-11-25)

### 🌟 Новые возможности

-   [MapObjectManager.setPreRenderProcessor()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectManager/setPreRenderProcessor.html) — метод для подключения обработчика покадрового перемещения объектов. Обработчик [MapObjectPreRenderProcessor](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectPreRenderProcessor-class.html) возвращает список [MapObjectTransform](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapObjectTransform-class.html) и не изменяет исходную геометрию объектов. Чтобы отключить обработку, передайте в метод `null`.
    
-   Добавлена поддержка Swift Package Manager для подключения Flutter SDK на iOS. Добавлена поддержка подключения через CocoaPods: бинарный артефакт SDK загружается напрямую, без зависимости от отдельных pod-пакетов `DGisFlutterFullSDK` или `DGisFlutterMapSDK`.
    
-   [RouteEditorWidget.navigationSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorWidget/navigationSettings.html) — параметр для отображения кнопки параметров маршрута и встроенного экрана настроек в UI-элементе для редактирования маршрутов.
    
-   [SettingsTransportModeProvider](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SettingsTransportModeProvider-class.html) — класс для применения параметров выбранного типа транспорта из [NavigationSettingsRepository](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationSettingsRepository-class.html). При изменении настроек маршрут обновляется автоматически.
    
-   Панель [RouteEditorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorWidget-class.html) теперь поддерживает три состояния раскрытия. Для обработки изменений используйте функции обратного вызова `onInitLayout` (начальный размер панели) и `onMidCollapsed` (переход в промежуточное состояние).
    
-   Добавлены параметры оформления UI-элементов:
    
    -   [RouteEditorViewTheme.iconColor](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorViewTheme-class.html) и [RouteEditorViewTheme.buttonPrimaryColor](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorViewTheme-class.html) — цвета иконок и основных кнопок в редакторе маршрутов.
    -   [NavigationMapControlTheme.dividerColor](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationMapControlTheme-class.html) — цвет разделителя между кнопками управления картой в навигаторе.
    -   [TrafficWidgetTheme.scoreTextStyleEnabled](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficWidgetTheme-class.html) — стиль текста балла пробок при включённом слое пробок.

### ❗ Изменения, влияющие на обратную совместимость

-   Минимальные поддерживаемые версии обновлены до Flutter 3.32.0 и Dart 3.8.0. Перед обновлением SDK до 14.3.0 обновите окружения.

### 🛠 Исправления

-   Исправлено обновление кластеризации объектов при их одновременном добавлении и удалении, изменении атрибутов и видимости. Теперь пересчёт кластеров и завершение загрузки объектов учитывают все незавершённые операции, в том числе при подключении источника к другой карте.
-   Исправлен сбой приложения при доставке нативных обратных вызовов после завершения Dart isolate. Теперь подписки и незавершённые операции корректно финализируются, а недоставленные данные освобождаются без обращения к завершённому isolate.
-   Исправлено переключение слоя пробок через [NavigationTrafficWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationTrafficWidget-class.html) во время навигации и отображение оценки пробок при включённом и выключенном слое.
-   Добавлен визуальный отклик на нажатие элементов управления картой и навигатором. Обновлены цвета и тени в светлой и тёмной темах.
-   Исправлены отступы элементов [NavigationLayoutWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationLayoutWidget-class.html) от безопасной области экрана. Обновлены размеры индикатора скорости и элементов манёвров.
-   Исправлены анимации раскрытия нижней панели в [RouteEditorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorWidget-class.html), синхронизация горизонтального и вертикального списков маршрутов и расчёт отступов видимой области карты при смене ориентации экрана.

## 14.2.0 (2026-10-13)

### 🌟 Новые возможности

-   В [NavigationLayoutWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationLayoutWidget-class.html) добавлен набор готовых макетов для настроек навигации:
    
    -   [RouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteSettingsLayout-class.html) для общих настроек навигации,
    -   [CarRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CarRouteSettingsLayout-class.html) для настроек навигации для автомобиля,
    -   [TruckRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TruckRouteSettingsLayout-class.html) для настроек навигации для грузовика,
    -   [MotorcycleRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MotorcycleRouteSettingsLayout-class.html) для настроек навигации для мотоцикла,
    -   [BicycleRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BicycleRouteSettingsLayout-class.html) для настроек навигации для велосипеда,
    -   [ScooterRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScooterRouteSettingsLayout-class.html) для настроек навигации для самоката,
    -   [PedestrianRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PedestrianRouteSettingsLayout-class.html) для настроек пешеходной навигации,
    -   [PublicTransportRouteSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportRouteSettingsLayout-class.html) для настроек навигации для общественного транспорта.
-   [SoundSettingsLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SoundSettingsLayout-class.html), [VoicesLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/VoicesLayout-class.html) и [VoicesLanguageLayout](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/VoicesLanguageLayout-class.html) — макеты для настройки звуковых оповещений и выбора голосовых пакетов навигатора.
    
-   [NavigationSettingsRepository](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationSettingsRepository-class.html), [NavigationSettingsApplier](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationSettingsApplier-class.html), [NavigationSettingsOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationSettingsOptions-class.html), [NavigationSettingsTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationSettingsTheme-class.html), [NavigationSettingKeys](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationSettingKeys-class.html) и [SectionVisibilityConfig](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SectionVisibilityConfig-class.html) — классы для хранения, применения, темизации и настройки состава экранов с настройками навигатора.
    

## 13.7.0 (2026-09-29)

Улучшена стабильность работы SDK и исправлены внутренние ошибки.

## 14.1.0 (2026-09-25)

### 🌟 Новые возможности

-   [DgisSource.createReliefDgisSource()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSource/createReliefDgisSource.html) — метод для создания источника 3D-рельефа из данных 2ГИС. Рельеф включается автоматически при [добавлении источника на карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#data-sources).
    
    Источник работает только в регионах, где поддерживаются данные рельефа от 2ГИС: см. список в разделе [Источник данных о 3D-рельефе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#relief-data-source).
    
-   [PackageInfo.description](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackageInfo/description.html) — локализованное развёрнутое описание пакета данных, в том числе голосовых пакетов и пакетов территорий.
    

### 🛠 Исправления

-   Исправлена работа источника рельефа: слой включается только в регионах, где поддерживаются данные рельефа от 2ГИС.
-   Улучшена потокобезопасность карты: обновление кластеризации при добавлении и удалении объектов.

## 14.0.0 (2026-08-16)

### 🌟 Новые возможности

-   `MapWidgetController` теперь создаёт карту через [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html), поддерживает свойства `map`, `mapAsync`, `isReady` и создание из готового `MapController`.
-   [MapTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapTheme-class.html), [MapAppearance](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapAppearance-class.html), [BySystem](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BySystem-class.html) и [Fixed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Fixed-class.html) — API для выбора светлой, тёмной или стандартной темы карты.
-   [Map.appearance](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/appearance.html), [Map.theme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/theme.html) и [Map.themeChannel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/themeChannel.html) — свойства для управления текущим внешним видом карты и реакцией на системную тему.
-   [MapControllerOptions.positionPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions/positionPoint.html), [MapControllerOptions.zoomRestrictions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions/zoomRestrictions.html), [MapControllerOptions.style](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions/style.html), [MapControllerOptions.styleFile](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions/styleFile.html) и [MapControllerOptions.mapAppearance](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions/mapAppearance.html) — параметры создания карты через [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html).
-   [Category](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Category-class.html), [CategoriesPage](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategoriesPage-class.html) и [SearchCategoriesResult](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchCategoriesResult-class.html) — API для работы с категориями справочника. В [Category.alias](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Category/alias.html) доступно транслитерированное имя категории.
-   [CategorySearchQueryBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategorySearchQueryBuilder-class.html), [CategoryListQueryBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategoryListQueryBuilder-class.html), [CategoryGetByIdsQueryBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategoryGetByIdsQueryBuilder-class.html), [CategoryQuery](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategoryQuery-class.html), [CategorySortType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategorySortType.html), [CategoryType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategoryType.html) и [CategoryGeoContext](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CategoryGeoContext-class.html) — типы для формирования запросов категорий.
-   [SearchManager.searchCategories()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchCategories.html) — метод для получения категорий справочника.
-   [SearchManager.searchByIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchByIds.html) и [SearchManager.searchByDirectoryObjectIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchByDirectoryObjectIds.html) — методы для batch-поиска объектов справочника по идентификаторам. В онлайн-режиме можно передать до 100 идентификаторов.
-   [WorkTimeFilter.isOpenAllDay](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkTimeFilter-class.html) и [IsOpenAllDay](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IsOpenAllDay-class.html) — фильтр для поиска организаций, работающих круглосуточно.
-   [PackedSearchQuery.orgIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/orgIds.html), [PackedSearchQuery.buildingIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/buildingIds.html), [SearchQueryBuilder.setBuildingIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setBuildingIds.html) и [SuggestQueryBuilder(String queryText)](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/SuggestQueryBuilder.html) — обновлённый API формирования поисковых запросов.
-   [MapRenderedObjectObserver](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapRenderedObjectObserver-class.html) и [MapController.renderedObjectObserver](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController/renderedObjectObserver.html) — API для подписки на нажатия и долгие нажатия по отрисованным объектам карты.
-   [CompassWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CompassWidget-class.html), [IndoorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorWidget-class.html), [MyLocationWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MyLocationWidget-class.html), [TrafficWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficWidget-class.html) и [ZoomWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ZoomWidget-class.html) переведены на обновлённый дизайн.
-   [PublicTransportQuickFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportQuickFilter.html), [PublicTransportQuickFilterEnumSet](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportQuickFilterEnumSet-class.html), [PublicTransportRouteSearchOptions.quickFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportRouteSearchOptions/quickFilter.html) и [RouteEditorRoutesInfo.availablePublicTransportQuickFilters](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorRoutesInfo/availablePublicTransportQuickFilters.html) — быстрые фильтры для маршрутов на общественном транспорте.
-   [RouteSummaryProvider](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteSummaryProvider-class.html), [RouteSummary](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteSummary-class.html), [CarRouteSummary](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CarRouteSummary-class.html), [MotorcycleRouteSummary](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MotorcycleRouteSummary-class.html), [BicycleRouteSummary](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BicycleRouteSummary-class.html), [PedestrianRouteSummary](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PedestrianRouteSummary-class.html) и [ScooterRouteSummary](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScooterRouteSummary-class.html) — сводная информация по маршрутам разных типов.
-   [TripHighlightsCollector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TripHighlightsCollector-class.html), [TripHighlights](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TripHighlights-class.html) и [NavigationManager.tripHighlightsCollector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationManager/tripHighlightsCollector.html) — сбор статистики завершённой поездки.
-   [computeRouteAltitudes](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/computeRouteAltitudes.html), [RouteAltitudeItem](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteAltitudeItem-class.html) и [AltitudeChange](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/AltitudeChange.html) — данные высот маршрута для построения графика высот.
-   В [RouteEditorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorWidget-class.html) добавлена функция обратного вызова `onReservedInsetsChanged`, которая сообщает отступы, занимаемые панелью редактора маршрута. В альбомной ориентации панель стала узкой и располагается у края экрана.

### ❗ Изменения, влияющие на обратную совместимость

-   Удалён `MapOptions`. Параметры создания карты перенесены в [MapControllerOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions-class.html), параметры отображения Flutter-виджета — в `MapWidgetOptions`.
-   Изменено создание `MapWidgetController`: используйте конструктор от `sdk.Context` с `controllerOptions` или `MapWidgetController.fromMapController(...)`; вместо `getMapAsync()` используйте `mapAsync`, `isReady` и обнуляемое свойство `map`.
-   Flutter-классы темизации `MapTheme`, `MapAppearance`, `DefaultAppearance`, `UniversalAppearance`, `AutomaticAppearance` и `MapThemeColorMode` заменены типами [MapTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapTheme-class.html), [MapAppearance](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapAppearance-class.html), [BySystem](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BySystem-class.html) и [Fixed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Fixed-class.html).
-   Удалены одиночные методы поиска `SearchManager.searchById()`, `SearchManager.searchByDirectoryObjectId()`, `SearchManager.searchByIdWithLocale()` и `SearchManager.searchByDirectoryObjectIdWithLocale()`. Используйте [SearchManager.searchByIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchByIds.html) и [SearchManager.searchByDirectoryObjectIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchByDirectoryObjectIds.html).
-   Удалены статические методы `SearchQueryBuilder.fromQueryText()`, `SearchQueryBuilder.fromRubricIds()`, `SearchQueryBuilder.fromQueryTextAndRubricIds()`, `SearchQueryBuilder.fromOrgId()`, `SearchQueryBuilder.fromBuildingId()` и `SearchQueryBuilder.fromGeoPoint()`. Используйте конструктор [SearchQueryBuilder()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder-class.html), [SearchQueryBuilder.setQueryText()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setQueryText.html), [SearchQueryBuilder.setRubricIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRubricIds.html), [SearchQueryBuilder.setOrgId()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setOrgId.html) и [SearchQueryBuilder.setBuildingIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setBuildingIds.html).
-   [SearchQueryBuilder.setOrgId()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setOrgId.html) теперь принимает обязательный параметр `OrgId`, а `SearchQueryBuilder.setBuildingId()` заменён на [SearchQueryBuilder.setBuildingIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setBuildingIds.html).
-   Удалены `SearchQueryBuilder.setSpatialRestriction()` и `SearchQueryBuilder.setGeoPoint()`. Используйте [SearchQueryBuilder.setRestrictionGeometry()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRestrictionGeometry.html) и [SearchQueryBuilder.setTerritoryOfInterest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setTerritoryOfInterest.html).
-   В [SuggestQueryBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder-class.html) удалены статический метод `fromQueryText()` и метод `setSpatialRestriction()`. Используйте конструктор [SuggestQueryBuilder(String queryText)](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/SuggestQueryBuilder.html), [SuggestQueryBuilder.setRestrictionGeometry()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/setRestrictionGeometry.html) и [SuggestQueryBuilder.setTerritoryOfInterest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/setTerritoryOfInterest.html).
-   В [PackedSearchQuery](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery-class.html) поля `orgId`, `buildingId`, `spatialRestriction` и `geoPoint` заменены на [orgIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/orgIds.html), [buildingIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/buildingIds.html), [geometryRestriction](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/geometryRestriction.html), [areaOfInterest](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/areaOfInterest.html) и [territoryOfInterest](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/territoryOfInterest.html).
-   Из [WorkStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus-class.html) удалены `isOpen` и `description`. Используйте [openStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatus.html), [openStatusHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatusHint.html), [scheduleHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/scheduleHint.html) и [breakHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/breakHint.html).
-   В [GestureManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager-class.html) свойство `multitouchShiftSettings` переименовано в [multiTouchShiftSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/multiTouchShiftSettings.html), а в [MultiTouchRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MultiTouchRecognizeSettings-class.html) свойство `multitouchShiftThresholdMm` переименовано в [multiTouchShiftThresholdMm](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MultiTouchRecognizeSettings/multiTouchShiftThresholdMm.html).
-   Из [SoundCategory](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SoundCategory.html) удалено значение `humps`.
-   Из [RoadEventSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource-class.html) удалены getter и setter `visibleEvents`. Используйте [RoadEventSource.roadEventFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource/roadEventFilter.html).

### 🛠 Исправления

-   Исправлены утечки памяти во Flutter SDK на iOS: теперь корректно освобождаются ресурсы карты, подписки, копирайт-виджет и состояние темизации при пересоздании карты.
-   Исправлен сбой в [MapWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidget-class.html), возникавший при удалении виджета до завершения `waitForRendering()`: теперь ожидание отрисовки отменяется, а текстура освобождается корректно.
-   Исправлен `AssertionError` при изменении размера [MapWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidget-class.html).
-   Исправлена работа Flutter-виджетов после обновления Flutter API, включая переход на новые свойства `RadioGroup`, `activeThumbColor` и `toARGB32`.
-   Улучшена стабильность навигации и геопозиционирования: исправлены зависания карты при частой смене точек A/B, зависания маркеров, ошибки перестроения маршрута, нестабильная геопозиция, качество GNSS и обработка завершения маршрута.
-   Исправлены сценарии отображения маршрутов: баблы полосности, луч направления камеры, линия ориентации в навигаторе, дорожные события, конечный экран и скрытие линии маршрута после завершения.
-   Исправлены сценарии общественного транспорта: отображение схем метро, метротрамваев и электричек, быстрые фильтры и отмена неактуальных конкурентных запросов поиска.
-   Исправлены ошибки статусов работы организаций, включая расписания «почти круглосуточно», ночные перерывы и фильтр круглосуточной работы.
-   Исправлены ошибки рендеринга карты: исчезновение тайлов пробок при изменении масштаба, отображение маркеров с `visible = false` и повторное открытие карты.
-   Максимальный уровень масштабирования карты увеличен до 21.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: добавлены и обновлены стили для слоя `Работа`, лёгкого метро, адаптивных светофоров, GPX-треков и пользовательских курсоров.
-   Исправлено отображение `all-tiers`\-подложки после загрузки иммерсивных дорог.
-   Добавлен стиль `UnderpassEntranceOrExit` для отображения входов и выходов из подземных переходов.

## 13.7.0 (2026-08-11)

### 🛠 Исправления

-   Исправлен сбой при отмене `CancelableOperation` или `StreamSubscription` на `Channel` во время доставки результата.
-   Исправлена утечка ресурсов при отмене `CancelableOperation` или `StreamSubscription` на `Channel`, если результат или событие уже были готовы, но ещё не успели обработаться в `Dart`\-части.

## 13.6.0 (2026-06-22)

### 🌟 Новые возможности

Добавлен класс MapController:

-   [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html) — класс для управления картой, объединяющий [Map](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map-class.html), [MapRenderer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapRenderer-class.html) и [MapGestureRecognizer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapGestureRecognizer-class.html).
-   [MapControllerOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions-class.html) — класс с параметрами создания [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html).
-   [MapController.create()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController/create.html) — статический метод для асинхронного создания [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html) на основе `Context` и [MapControllerOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions-class.html).
-   [MapController.map](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController/map.html) — свойство для получения объекта [Map](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map-class.html) из [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html).
-   [MapController.renderer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController/renderer.html) — свойство для получения объекта [MapRenderer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapRenderer-class.html) из [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html).
-   [MapController.gestureRecognizer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController/gestureRecognizer.html) — свойство для получения объекта [MapGestureRecognizer](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapGestureRecognizer-class.html) из [MapController](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapController-class.html).

### 🛠 Исправления

-   Изменено значение по умолчанию для [CameraZoomRestrictions.minZoom](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraZoomRestrictions/minZoom.html) с `0` на `2`.
-   Теперь восстановление автонаклона камеры работает независимо от перелётов камеры.
-   Исправлена ошибка, вызывавшая сбой приложения из-за некорректного срабатывания `assert` в `libflutter.so` (`assert.cc:54`).
-   Улучшена потокобезопасность удаления iOS-текстуры Flutter SDK и добавлена приостановка слоя отрисовки Flutter iOS при переходе приложения в неактивное состояние.
-   Исправлена ошибка в [WorkStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus-class.html) для расписаний организаций, работающих почти круглосуточно.
-   Исправлена ошибка, вызывавшая сбой приложения при увеличении масштаба карты на Samsung Galaxy Tab A8 с Android 14.
-   Исправлена ошибка, из-за которой не работали повторные добавления и удаления дорожных событий через [RoadEventManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager-class.html).
-   Исправлена логика расчёта и заполнения полей `ageMs` и `lastSeenMs` для сотовых вышек в модуле `Radar` с учётом текущего времени и версии Flutter Android API. Исправлена очистка устаревших значений.

## 13.5.0 (2026-05-19)

### 🌟 Новые возможности

-   [SearchQueryBuilder()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/init) — конструктор по умолчанию, который позволяет устанавливать различные параметры поиска: текст, идентификаторы рубрик, зданий или организации.
-   [SearchQueryBuilder.setQueryText()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setQueryText.html) — метод для задания текста поискового запроса.
-   [SearchQueryBuilder.setRubricIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRubricIds.html) — метод для задания идентификаторов рубрик в поисковом запросе.
-   [SearchQueryBuilder.setOrgId()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setOrgId.html) — метод для задания фильтра по идентификатору организации.
-   [SearchQueryBuilder.setBuildingId()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setBuildingId.html) — метод для задания фильтра по идентификатору здания.
-   [SearchQueryBuilder.setRestrictionGeometry()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRestrictionGeometry.html) — метод для задания строгого ограничения области поиска в виде геометрии.
-   [SearchQueryBuilder.setTerritoryOfInterest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setTerritoryOfInterest.html) — метод для задания нестрогого ограничения области поиска: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
-   [SuggestQueryBuilder.setRestrictionGeometry()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/setRestrictionGeometry.html) — метод для задания строгого ограничения области для поисковых подсказок в виде геометрии.
-   [SuggestQueryBuilder.setTerritoryOfInterest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/setTerritoryOfInterest.html) — метод для задания нестрогого ограничения области для поисковых подсказок: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
-   [PackedSearchQuery.geometryRestriction](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/geometryRestriction.html) — свойство для получения геометрии, ограничивающей область поиска.
-   [PackedSearchQuery.territoryOfInterest](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/territoryOfInterest.html) — свойство для нестрогого ограничения области поиска объектов: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
-   [PolygonGeometry.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolygonGeometry/elevation.html) — свойство для задания высоты полигона над поверхностью.
-   [PolylineGeometry.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolylineGeometry/elevation.html) — свойство для задания высоты полилинии над поверхностью.
-   [Polyline.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polyline/elevation.html) — свойство для задания высоты полилинии над поверхностью.
-   [PolylineOptions.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolylineOptions/elevation.html) — свойство для задания высоты полилинии над поверхностью в параметрах полилинии.
-   [Polygon.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polygon/elevation.html) — свойство для задания высоты полигона над поверхностью.
-   [PolygonOptions.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolygonOptions/elevation.html) — свойство для задания высоты полигона над поверхностью в параметрах полигона.
-   [DashedPolygonOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DashedPolygonOptions-class.html) — класс для параметров пунктирного контура полигона.
-   [Polygon.dashedPolygonOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Polygon/dashedPolygonOptions.html) — свойство для параметров пунктирного контура полигона.
-   [PolygonOptions.dashedPolygonOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PolygonOptions/dashedPolygonOptions.html) — свойство для настройки пунктирного контура полигона в параметрах полигона.
-   [RouteEnclosingRectsOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEnclosingRectsOptions-class.html) — класс для параметров получения прямоугольников, описанных вокруг упрощённой геометрии маршрута.
-   [getRouteEnclosingRects()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/getRouteEnclosingRects.html) — метод для получения набора прямоугольников вокруг упрощённой геометрии маршрута.
-   [SharedRouteData](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SharedRouteData-class.html) — класс с информацией о заранее построенном маршруте и параметрах его поиска.
-   [TrafficRouter.fetchSharedRoute()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficRouter/fetchSharedRoute.html) — метод для получения заранее построенного маршрута и параметров его поиска по идентификатору. Подробнее см. в примере [Готовый маршрут](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/routing#using-ready-route).

### 🛠 Исправления

-   Исправлено отображение [ModernIndoorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModernIndoorWidget-class.html) в альбомной ориентации.

## 13.4.0 (2026-04-28)

### 🌟 Новые возможности

-   UI-элементы с обновлённым дизайном:
    
    -   [ModernCompassWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModernCompassWidget-class.html) — UI-элемент для отображения компаса.
    -   [ModernIndoorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModernIndoorWidget-class.html) — UI-элемент для переключения этажей в здании.
    -   [ModernMyLocationWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModernMyLocationWidget-class.html) — UI-элемент для перелёта к текущему местоположению пользователя и переключения режима слежения.
    -   [ModernTrafficWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModernTrafficWidget-class.html) — UI-элемент для отображения текущего уровня пробок и переключения видимости пробок на карте.
    -   [ModernZoomWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModernZoomWidget-class.html) — UI-элемент для масштабирования карты.
-   Свойство [IndoorControlModel.levelNames](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MyLocationControlModel/levelNames.html) теперь остаётся пустым, если на карте не отображается здание с этажными планами, даже если у здания один этаж.
    
-   [LocationQuality](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LocationQuality.html) — качество определения текущего местоположения.
    
-   [MyLocationControlModel.locationQualityChannel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MyLocationControlModel/locationQualityChannel.html) — свойство для получения качества определения текущего местоположения.
    
-   [LocationService.withDesiredAccuracy](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LocationService/LocationService.withDesiredAccuracy.html) — фабричный конструктор для создания [LocationService](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LocationService-class.html) с заданной точностью.
    
-   Увеличено максимальное значение угла наклона камеры [CameraPosition.tilt](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraPosition/tilt.html) до 70.0.
    

### 🛠 Исправления

-   Скорректированы значения свойств [WorkStatus.openStatusHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatusHint.html) и [WorkStatus.scheduleHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/scheduleHint.html) для заведений, работающих ночью.
-   Исправлено исчезновение тайлов пробок, полученных через источник [TrafficSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficSource-class.html) при изменении масштаба карты.
-   Исправлены сбои в работе [IndoorManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorManager-class.html).

## 13.3.0 (2026-03-21)

### 🌟 Новые возможности

-   Теперь вы можете создать и скачать файл ключа в Менеджере Платформы: см. [Получение ключей доступа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/start#get-api-key).
-   В манифесте ключа, передаваемого в метод [DGis.initialize()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DGis/initialize.html), теперь необязательно наличие заполненного `restrictions/app_id`, если не планируется работа с офлайн-данными (`offlineRouting`, `offlineMap`, `offlineDirectory`). В противном случае наличие `restrictions/app_id` обязательно.
-   Для каждого класса добавлена обёртка `Message`, чтобы передавать объекты этих классов в изоляты. В каждом классе также добавлены методы для получения обёрток и фабрики для формирования объектов на их основе.
-   [DirectoryObjectWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObjectWidget-class.html) — UI-элемент полной карточки объекта справочника. Чтобы настроить элемент, используйте [DirectoryObjectWidgetTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObjectWidgetTheme-class.htm). Чтобы кастомизировать внутренние UI-элементы, используйте [DirectoryObjectWidgetBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObjectWidgetBuilder-class.html).
-   При передаче пустого идентификатора этажа в параметр [IndoorControlModel.activeLevelIndex](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorControlModel/activeLevelIndex.html) этажный план здания будет скрываться.
-   [Closed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Closed-class.html) — класс, представляющий статус `Закрыто` у объекта справочника с информацией о причине закрытия и времени до открытия.
-   [ClosedReason](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ClosedReason.html) — причины установки статуса `Закрыто` у объекта справочника.
-   [ClosingHours](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ClosingHours-class.html) — класс с информацией о нерабочих интервалах и причине закрытия объекта справочника.
-   [ClosingSoon](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ClosingSoon-class.html) — класс, представляющий статус `Скоро закроется` у объекта справочника с информацией о причине и времени закрытия.
-   [OpenStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/OpenStatus-class.html) — класс, описывающий детализированный статус работы объекта справочника в данный момент (`Открыто`, `Скоро откроется`, `Скоро закроется`, `Закрыто`).
-   [Opened](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Opened-class.html) — класс, представляющий статус `Открыто` у объекта справочника с информацией о времени до закрытия.
-   [OpeningSoon](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/OpeningSoon-class.html) — класс, представляющий статус `Скоро откроется` у объекта справочника с информацией о времени до открытия.
-   [OpeningHours.weekClosingHours](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/OpeningHours/weekClosingHours.html) — свойство для хранения нерабочих интервалов объекта справочника по каждому дню недели.
-   [OpeningHours.isOpen24x7](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/OpeningHours/isOpen24x7.html) — свойство для признака круглосуточной работы объекта справочника.
-   [WorkStatus.openStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatus.html) — свойство с детальным статусом `Открыто` у объекта справочника.
-   [WorkStatus.openStatusHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatusHint.html) — свойство текстовой подсказки о статусе `Открыто` у объекта справочника.
-   [WorkStatus.scheduleHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/scheduleHint.html) — свойство текстовой подсказки о расписании работы объекта справочника.
-   [WorkStatus.breakHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/breakHint.html) — свойство текстовой подсказки о текущем или ближайшем перерыве в работе объекта справочника.
-   [Reviews.countWithStars](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Reviews/countWithStars.html) — свойство для общего количества оценок объекта справочника, включая отзывы без текста.

### ❗ Изменения, влияющие на обратную совместимость

-   Обновлен формат офлайн-пакетов для поддержки новых справочных данных.
-   Функция `isGeoPointValid()` удалена. Используйте расширение [isGeoPointValid](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoPointIsGeoPointValid/isGeoPointValid.html).
-   Функция `isGeoRectValid()` удалена. Используйте расширение [isGeoRectValid](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoRectIsGeoRectValid/isGeoRectValid.html).
-   Функция `containsPoint()` удалена. Используйте расширение [containsPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoRectContainsPoint/containsPoint.html).
-   Функция `containsRect()` удалена. Используйте расширение [containsRect](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoRectContainsRect/containsRect.html).
-   Функция `expandPoint()` удалена. Используйте расширение [expandPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoRectExpandPoint/expandPoint.html).
-   Функция `expandRect()` удалена. Используйте расширение [expandRect](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GeoRectExpandRect/expandRect.html).

### 🛠 Исправления

-   Оптимизирована отрисовка карты на Flutter SDK для iOS: уведомление о готовности текстуры теперь отправляется в main-потоке, только если приложение активно.
-   Запросы тайлов пробок через источник [TrafficSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficSource-class.html) теперь компонуются для оптимизации количества запросов.
-   Оптимизирована отрисовка тайлов карты, чтобы не нагружать все доступные ядра процессора.
-   Увеличен уровень масштабирования для растровых тайлов, добавляемых через источник [RasterTileSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RasterTileSource-class.html), до 16.
-   Исправлена ошибка при добавлении анимированной модели [ModelMapObject](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ModelMapObject-class.html), из-за которой не перезапускались анимации и не поворачивались модели к камере.
-   Исправлена работа канала готовности карты [Map.dataLoadingStateChannel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/dataLoadingStateChannel.html) в иммерсивном режиме (когда для [Map.graphicsPreset](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Map/graphicsPreset.html) установлено значение [GraphicsPreset.immersive](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GraphicsPreset.html)).
-   Исправлено поведение значения [TextStyle.textPlacement](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TextStyle/textPlacement.html) в свойстве [Marker.textStyle](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Marker/textStyle.html): теперь при изменении значения корректно меняется положение текста относительно маркера.
-   Исправлены рывки и рассинхронизация отображения маркера геопозиции и линии маршрута при навигации по длительным маршрутам между регионами.
-   Исправлено отображение километров в баблах маршрутов в арабской локали.
-   Обновлены значения по умолчанию настроек [ZoomFollowSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ZoomFollowSettings-class.html) в навигаторе для корректного отображения видимого пространства на карте.
-   Теперь для получения маршрутов на общественном транспорте через [PublicTransportRouteSearchOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportRouteSearchOptions-class.html) по умолчанию используется [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview).

## 13.2.0 (2026-01-26)

### 🌟 Новые возможности

-   [SearchResultItemWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchResultItemWidget-class.html) — UI-элемент для отображения мини-карточки объекта. Для настройки вы можете использовать [SearchResultItemTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchResultItemTheme-class.html).
-   [Marker.suppressOnOverlap](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Marker/suppressOnOverlap.html) и [MarkerOptions.suppressOnOverlap](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MarkerOptions/suppressOnOverlap.html) — свойство для управления видимостью иконки маркера при наложении объектов на карте.
-   [SimpleClusterObject.suppressOnOverlap](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SimpleClusterObject/suppressOnOverlap.html) и [SimpleClusterOptions.suppressOnOverlap](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SimpleClusterOptions/suppressOnOverlap.html) — свойство для управления видимостью иконки кластерного объекта при наложении объектов на карте.
-   [RoadEventFilterData](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventFilterData-class.html) — класс с данными о дорожном событии, которые используются для фильтрации.
-   [RoadEventFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventFilter-class.html) и [RoadEventSource.roadEventFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource/roadEventFilter.html) — интерфейс фильтра отображаемых дорожных событий.
-   [DefaultRoadEventFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DefaultRoadEventFilter-class.html) — класс для создания стандартных временных фильтров дорожных событий.

### 🛠 Исправления

-   Исправлена ошибка построения офлайн-маршрутов между регионами.
-   Исправлена ошибка, из-за которой на карте не отображался активный бабл полосности при показе активного маршрута.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение баблов полосности в арабской локали.
-   Исправлены значения максимального уровня масштабирования у всех зданий и деревьев.

## 13.1.0 (2025-12-29)

### 🌟 Новые возможности

-   [DirectoryObject.nearestParkingIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObject/nearestParkingIds.html) — свойство для получения списка ближайших парковок.
-   [DirectoryObject.nearestStations](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObject/nearestStations.html) — свойство для получения списка ближайших остановок или станций общественного транспорта.
-   [DirectoryObject.nearestPlatforms](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObject/nearestPlatforms.html) — свойство для получения списка ближайших остановочных платформ.
-   [NearestPlatform](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NearestPlatform-class.html) — класс с информацией о ближайшей остановочной платформе.
-   [NearestPlatformTransitionType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NearestPlatformTransitionType.html) — типы переходов между ближайшими остановочными платформами.
-   [NearestStation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NearestStation-class.html) — класс с информацией о ближайшей остановке или станции общественного транспорта.
-   [LabelingPriority](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LabelingPriority-class.html) — класс для управления приоритетом лейблинга (отображения подписи или иконки на карте).
-   [Marker.labelingPriority](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Marker/labelingPriority.html), [MarkerOptions.labelingPriority](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MarkerOptions/labelingPriority.html) и [IndoorMarkerOptions.labelingPriority](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorMarkerOptions/labelingPriority.html) — свойства для управления приоритетом лейблинга маркера (в том числе, в помещениях).
-   [TextStyle.labelingPriority](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TextStyle/labelingPriority.html) — свойство для управления приоритетом лейблинга подписи маркера.
-   [CommonGestureSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CommonGestureSettings-class.html) и [GestureManager.commonSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/commonSettings.html) — класс и свойство для доступа к общим настройкам жестов карты.
-   [CommonRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CommonRecognizeSettings-class.html) — класс с настройками распознавания жестов карты.
-   [ScalingKinematicSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScalingKinematicSettings-class.html) и [ScalingGestureSettings.kinematicSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScalingGestureSettings/kinematicSettings.html) — класс и свойство для настройки кинематики масштабирования карты.
-   [RotationKinematicSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RotationKinematicSettings-class.html) и [RotationGestureSettings.kinematicSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RotationGestureSettings/kinematicSettings.html) — класс и свойство для настройки кинематики вращения карты.
-   [TiltKinematicSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TiltKinematicSettings-class.html) и [TiltGestureSettings.kinematicSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TiltGestureSettings/kinematicSettings.html) — класс и свойство для настройки кинематики наклона карты.
-   [RouteEditorWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorWidget-class.html) — UI-элемент для отображения экрана выбора маршрута. Для настройки вы можете использовать [RouteEditorViewTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorViewTheme-class.html).
-   [MiniMapWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MiniMapWidget-class.html) — UI-элемент для отображения мини-карты. По умолчанию элемент встроен в [NavigationLayoutWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationLayoutWidget-class.html), но вы можете отображать его на карте отдельно.
-   [MiniMapControlModel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MiniMapControlModel-class.html) — класс модели для управления мини‑картой в навигационном UI-элементе.
-   [RouteEditorRoutesInfo.error](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorRoutesInfo/error.html) — свойство для получения детальной информации об ошибке при поиске маршрута.
-   [RouterErrorInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouterErrorInfo-class.html) — класс для описания ошибки при построении маршрута.
-   [RouterErrorCode](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouterErrorCode.html) — категории ошибок при построении маршрута.
-   [RouterErrorSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouterErrorSource.html) — источники ошибок при построении маршрута.
-   Добавлен голосовой пакет с таджикским языком для навигатора.

### 🛠 Исправления

-   Исправлена утечка памяти при отображении пробок на карте.
-   В iOS-части `FlutterSDK` добавлена блокировка для предотвращения гонки при удалении `FlutterTexture`.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение стрелок входов в здание.
-   Добавлен слой `Route camera direction` для отображения луча направления камеры на маршруте.

## 13.0.0 (2025-11-10)

> [!NOTE]
>
> **Обновление с версии 12.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/releases/migration#from-12-to-13).

### 🌟 Новые возможности

-   [DgisSource.createImmersiveDgisSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DgisSource/createImmersiveDgisSource.html) — источник иммерсивных данных.
-   [BaseCamera.changed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/changed.html) — канал для уведомлений об изменениях состояния камеры.
-   [CameraChange](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraChange-class.html) — класс с информацией об изменениях состояния камеры.
-   [CameraChangeReason](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CameraChangeReasonEnumSet-class.html) — причины изменения состояния камеры.
-   [LevelInfo.linkedLevelIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LevelInfo/linkedLevelIds.html) — идентификаторы связанных этажных планов.
-   [BriefRoadEvent.trustworthy](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BriefRoadEvent/trustworthy.html) — флаг достоверности дорожного события.
-   [IndoorBuilding.mode](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorBuilding/mode.html) и [IndoorBuilding.modeChannel](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorBuilding/modeChannel.html) — режим отображения зданий с этажными планами.
-   [IndoorBuilding.linkedWith()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorBuilding/linkedWith.html) — метод для проверки связи между зданиями с этажными планами.
-   [RoadEvent.elevation](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEvent/elevation.html) — высота дорожного события.
-   [BranchesInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BranchesInfo-class.html) и [DirectoryObject.branchesInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObject/branchesInfo.html) — информация о связанных организациях.
-   [FloorsInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/FloorsInfo-class.html) и [BuildingInfo.floorsInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BuildingInfo/floorsInfo.html) — информация о количестве этажей в здании.
-   [SearchManager.searchBySuggest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchBySuggest.html) — метод для поиска объектов справочника по поисковым подсказкам [SuggestQuery](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQuery-class.html) и настройкам.
-   [SearchSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchSettings-class.html) — настройки поиска объектов справочника.
-   [SearchHistoryKeyStrategy](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchHistoryKeyStrategy-class.html) и [SearchHistory.setKeyStrategy()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchHistory/setKeyStrategy.html) — метод для установки политики создания ключей для элементов истории поиска.
-   [IncompleteTextHandler.searchQuery](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IncompleteTextHandler/searchQuery.html) — свойство поискового запроса.
-   [StorageOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/StorageOptions-class.html) — класс параметров хранилища офлайн-данных. Передаётся в [DGis](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DGis-class.html) для указания пути к корневому каталогу основного хранилища загрузок.
-   [RouteCamera.mobility](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteCamera/mobility.html) — флаг, указывающий на мобильность дорожной камеры.
-   [ObstacleInfo.objectId](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ObstacleInfo/objectId.html) — идентификатор объекта препятствия на маршруте.
-   [BicycleRouteSearchOptions.avoidUnpavedRoads](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BicycleRouteSearchOptions/avoidUnpavedRoads.html) — флаг для избегания грунтовых дорог на велосипедных маршрутах.
-   [PedestrianRouteSearchOptions.avoidUnpavedRoads](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PedestrianRouteSearchOptions/avoidUnpavedRoads.html) — флаг для избегания грунтовых дорог на пешеходных маршрутах.
-   [ScooterRouteSearchOptions.avoidUnpavedRoads](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScooterRouteSearchOptions/avoidUnpavedRoads.html) — флаг для избегания грунтовых дорог на маршрутах на самокате.
-   [DataPrefetcher](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DataPrefetcher-class.html) и [NavigationManager.dataPrefetcher](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationManager/dataPrefetcher.html) — класс для предварительной загрузки тайлов карты на маршруте.
-   [FinishDetector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/FinishDetector-class.html) и [NavigationManager.finishDetector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationManager/finishDetector.html) — класс для управления контроллером завершения маршрута.
-   [TrafficJamDetector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficJamDetector-class.html) и [NavigationManager.trafficJamDetector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationManager/trafficJamDetector.html) — класс для обнаружения пробок на маршруте.
-   [MapLocationController.userControlOverMap](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapLocationController/userControlOverMap.html) — флаг для применения пользовательских значений уровня масштабирования и наклона карты.
-   [CrossingType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CrossingType.html) и [Route.crossingTypes](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Route/crossingTypes.html) — типы переправ на маршруте.
-   [MotorcycleBriefRouteInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MotorcycleBriefRouteInfo-class.html) — класс с основной информацией о маршруте на мотоцикле.
-   [MotorcycleBriefRouteInfoTrafficSpeed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MotorcycleBriefRouteInfoTrafficSpeed.html) — скорости движения для маршрутов на мотоцикле.
-   [MotorcycleRouteSearchOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MotorcycleRouteSearchOptions-class.html) — класс с параметрами поиска маршрута на мотоцикле.
-   [PublicTransportInfo.routeInfos](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportInfo/routeInfos.html) — описания маршрутов общественного транспорта.
-   [PublicTransportRouteInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportRouteInfo-class.html) — класс с информацией о маршруте общественного транспорта.
-   [PublicTransportCostInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportCostInfo-class.html) — класс с информацией о стоимости проезда на общественном транспорте.
-   [RouteTollPaymentPointInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteTollPaymentPointInfo-class.html) и [Route.tollPaymentPointInfos](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Route/tollPaymentPointInfos.html) — класс с информацией о пунктах оплаты проезда по платной дороге.
-   [RouteTollPaymentPointType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteTollPaymentPointType.html) — тип оплаты проезда по платной дороге.
-   [TraversalType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TraversalType.html) — направление кольцевой линии общественного транспорта.
-   [Package.pause()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Package/pause.html) — метод для постановки на паузу установки или обновления пакета.
-   [Package.installWithFallback()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Package/installWithFallback.html) — метод для установки или обновления пакета с обработчиком ошибок.
-   [InstallFallback](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/InstallFallback-class.html) — интерфейс для задания поведения при ошибках установки или обновления пакета.
-   [DefaultInstallFallback](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DefaultInstallFallback-class.html) — фабрика для создания стратегий обработки ошибок установки и обновления пакета.
-   [DefaultInstallFallback.noOperation()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DefaultInstallFallback/noOperation.html) — метод для создания `InstallFallback`, не выполняющего операций.
-   [DefaultInstallFallback.retryOnError()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DefaultInstallFallback/retryOnError.html) — метод для создания `InstallFallback`, который вызывает повторную установку при ошибке загрузки пакета.
-   [VoiceManager.defaultVoice](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/VoiceManager/defaultVoice.html) — свойство для получения голосового пакета на основании списка локалей.

### ❗ Изменения, влияющие на обратную совместимость

-   Для Android минимальная поддерживаемая версия (API Level) обновлена с 21 до 23.
    
-   Для iOS минимальная поддерживаемая версия iOS обновлена до 16.0.
    
-   Теперь для отслеживания изменений состояний камеры используется единый канал [BaseCamera.changed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BaseCamera/changed.html) вместо отдельных каналов для каждого свойства. Заменены подписки и добавлена дополнительная фильтрация причин изменений.
    
-   Изменён способ создания некоторых классов:
    
    -   Удалена функция `getSystemMemoryManager`. Чтобы получить объект для управления системой памяти, используйте метод [SystemMemoryManager.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SystemMemoryManager/instance.html).
    -   Удалён конструктор [SearchHistory](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchHistory-class.html). Чтобы получить объект истории поиска, используйте метод [SearchHistory.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchHistory/instance.html).
    -   Удалён конструктор [RoadEventManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager-class.html). Чтобы получить объект для работы с дорожными событиями, используйте метод [RoadEventManager.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventManager/instance.html).
    -   Удалена функция `getHttpCacheManager`. Чтобы получить объект для управления HTTP-кешем, используйте метод [HttpCacheManager.get()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/HttpCacheManager/get.html).
    -   Удалена функция `getLocaleManager`. Чтобы получить объект для управления локалями приложения, используйте метод [LocaleManager.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LocaleManager/instance.html).
    -   Удалён конструктор [TrafficCollector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficCollector-class.html). Чтобы получить объект для управления сервисом сбора информации о дорожном движении, используйте метод [TrafficCollector.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficCollector/instance.html).
    -   Удалена функция `getAudioSettings`. Чтобы получить объект для управления звуком приложения, используйте метод [AudioSettings.get()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/AudioSettings/get.html).
    -   Удалена функция `getPackageManager`. Чтобы получить объект для работы с пакетами, используйте метод [PackageManager.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackageManager/instance.html).
    -   Удалена функция `getTerritoryManager`. Чтобы получить объект для работы с территориями, используйте метод [TerritoryManager.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TerritoryManager/instance.html).
    -   Удалена функция `getTerritoriesAlongRouteProvider`. Чтобы получить объект для извлечения списка территорий вдоль маршрута, используйте конструктор [TerritoriesAlongRouteProvider](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TerritoriesAlongRouteProvider-class.html).
    -   Удалена функция `getVoiceManager`. Чтобы получить объект для управления голосовыми пакетами, используйте метод [VoiceManager.instance()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/VoiceManager/instance.html).
-   Удалён класс `EventsProcessingSettings`.
    
-   Объект `Gesture` переименован в [TransformGesture](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TransformGesture.html).
    
-   Объект `ScalingSettings` переименован в [ScalingRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScalingRecognizeSettings-class.html).
    
-   Объект `RotationSettings` переименован в [RotationRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RotationRecognizeSettings-class.html).
    
-   Объект `MultiTouchShiftSettings` переименован в [MultiTouchRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MultiTouchRecognizeSettings-class.html).
    
-   Объект `TiltSettings` переименован в [TiltRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TiltRecognizeSettings-class.html).
    
-   [GestureManager.scalingSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/scalingSettings.html), [GestureManager.rotationSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/rotationSettings.html), [GestureManager.multitouchShiftSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/multitouchShiftSettings.html) и [GestureManager.tiltSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/tiltSettings.html) теперь возвращают объекты с типами [ScalingGestureSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScalingGestureSettings-class.html), [RotationGestureSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RotationGestureSettings-class.html), [MultiTouchGestureSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MultiTouchGestureSettings-class.html) и [TiltGestureSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TiltGestureSettings-class.html) соответственно.
    
-   Класс [Color](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Color-class.html) для представления цвета перенесён из пакета `ru.dgis.sdk.map`.
    
-   Класс [ScreenDistance](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScreenDistance-class.html) перенесён из пакета `ru.dgis.sdk.map`.
    
-   Класс [ScreenPoint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScreenPoint-class.html) перенесён из пакета `ru.dgis.sdk.map`.
    
-   Класс [ScreenShift](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/ScreenShift-class.html) перенесён из пакета `ru.dgis.sdk.map`.
    
-   Свойство `buildingLevels` для получения этажных планов удалено из [DirectoryObject](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObject-class.html).
    
-   Свойство [DirectoryObject.buildingInfo](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DirectoryObject/buildingInfo.html) теперь опциональное.
    
-   Свойство [BuildingInfo.buildingId](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BuildingInfo/buildingId.html) теперь обязательное и не может быть пустым.
    
-   Свойство [LevelInfo.id](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/LevelInfo/id.html) теперь опциональное.
    
-   Изменён тип свойства [PublicTransportDirectoryRouteInfo.color](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PublicTransportDirectoryRouteInfo/color.html) с `int?` на [Color?](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Color-class.html).
    
-   Метод [SearchQueryBuilder.setGeoPoint()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setGeoPoint.html) теперь принимает опциональный тип значения.
    
-   Метод [SearchQueryBuilder.setRadius()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRadius.html) теперь принимает опциональный тип значения.
    
-   Удалены функция `getRoadMacroGraph` и класс `RoadMacroGraph`. Теперь для построения офлайн-маршрутов между соседними регионами достаточно скачать пакеты нужных регионов.
    
-   Удалены класс для настройки позиции бабла с полосами на маршруте (`LanesCalloutMapPosition` и `RouteMapObject.lanesCalloutPositions`) и свойство в [RouteMapObject](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteMapObject-class.html).
    
-   Переименован класс `UIntRouteLongAttribute` в [DoubleRouteLongAttribute](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/DoubleRouteLongAttribute-class.html).
    
-   Изменён тип свойства [Route.trafficLights](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Route/trafficLights.html) с [VoidRouteAttribute](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/VoidRouteAttribute-class.html) на [StringRouteAttribute](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/StringRouteAttribute-class.html).
    
-   Добавлен новый вид транспорта `motorcycle` (мотоцикл) в [TransportType](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TransportType.html).
    
-   Добавлены параметры для настройки уровня масштабирования для стиля в конструктор [SpeedRangeToStyleZoom](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SpeedRangeToStyleZoom-class.html).
    
-   Добавлены значения для пандусов `rampDown`, `rampUp`, `smoothRampDown` и `smoothRampUp` в [RoadSubtype](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadSubtype.html).
    
-   Добавлены новые значения позиций и ориентиров в [CarInstructionCrossroadLandmark](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/CarInstructionCrossroadLandmark.html).
    
-   Добавлены значения цветов `deepGreen` и `orange` в [TrafficSpeedColor](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficSpeedColor.html).
    
-   Добавлен флаг `crossing` для отображения начала и конца переправы на маршруте в [RouteMapObjectDisplayFlag](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteMapObjectDisplayFlag.html).
    
-   Добавлен новый тип точки маршрута `crossing` (начало и конец переправы) в [RoutePointKind](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoutePointKind.html).
    
-   Добавлены значения для оповещений о событиях `betterRoute` («маршрут лучше») и `humps` (искусственные дорожные неровности) в [SoundCategory](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SoundCategory.html).
    

### 🛠 Исправления

-   Исправлена ошибка, из-за которой падало приложение при работе [SearchManager.createSmartManager()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/createSmartManager.html), если не было скачанных территорий.
    
-   Добавлен фильтр для скрытия этажей зданий на карте, если их площадь на экране меньше определённого порога.
    
-   Исправлены звуковые оповещения в навигаторе:
    
    -   Исправлена ошибка, из-за которой не озвучивалось предупреждение о камере «в спину».
    -   Исправлена ошибка, из-за которой не озвучивались промофразы (при наличии корректного голосового пакета).
    -   Добавлены звуковые оповещения о лестницах на маршруте.
    -   Исправлена ошибка, при которой камеры контроля перекрёстка озвучивались как камеры контроля скорости.
    -   Добавлены звуковые оповещения о перестроении маршрутов для велосипедов и самокатов.
-   Исправлены ошибки в работе навигатора при проблемах с GPS-сигналом:
    
    -   Исправлена ошибка перелёта маркера текущей геопозиции при работе детектора слабого GPS-сигнала.
    -   Исправлены ошибки, возникавшие при приближении пользователя к точке конца маршрута при нестабильном GPS-сигнале.
    -   Добавлено отключение детектирования схода с маршрута при низкой точности GPS-сигнала.
    -   Теперь при резком снижении точности GPS-сигнала во время работы навигатора геопозиция пользователя не переносится в другое место на карте.
-   Исправлены проблемы в работе навигатора:
    
    -   Исправлена проблема, из-за которой на экране поиска маршрута не отображался бабл с информацией о времени и длине маршрута, если у одного из маршрутов отсутствовали уникальные отрезки.
    -   Исправлена проблема, из-за которой в бабле альтернативного маршрута не обновлялась разница во времени движения, если при использовании навигатора пользователь не двигался.
    -   Удалены названия съездов в баблах, если не указано направление движения или съезд ведёт к объекту с типом «аэропорт».
    -   Исправлена проблема, из-за которой иконки дорожных событий не реагировали на нажатия.
    -   Добавлена поддержка отображения и цветовой индикации пробок на грунтовых дорогах.
    -   Исправлено дублирование иконок МЦК, МЦД, Аэроэкспресса и электричек в бабле маршрута с пересадками.
    -   Исправлено некорректное отображение линии маршрута на перекрёстках.
    -   Удалено отображение дополнительной иконки с полосами движения для камер, которые фиксируют непредоставление преимущества в движении пешеходам.
    -   Исправлена ошибка притяжки геопозиции пользователя к маршруту при возврате на маршрут.
    -   Исправлена ошибка, при которой падало приложение при перестроении пешеходного маршрута в режиме ведения по маршруту.
    -   Исправлено поведение, при котором дополнительные иконки отображались на маршруте после истечения срока действия дорожного события.
    -   Изменена логика отображения дополнительных иконок с полосами движения для подтверждённых дорожных событий.
    -   Добавлено ограничение, при котором при перестроении маршрута в него не включаются платные дороги, если пользователь выбрал проезд только по бесплатным дорогам.
    -   Добавлено отображение уведомлений о лестницах на панели с предполагаемым временем маршрута.
    -   Теперь навигатор продолжает вести пользователя по маршруту и перестраивает его при необходимости, даже если была закрыта финишная панель (с кнопкой **Завершить маршрут**).
    -   Изменена логика фильтрации полос: полосы, разрешающие движение прямо, не исключаются из баблов с полосами на маршруте.
    -   Добавлена визуализация мигания пробок на маршруте при скорости 80–90 км/ч.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлены ошибки отображения пользовательских и иммерсивных объектов.
-   Обновлены все слои групп `Roads` для отображения иммерсивных дорог в основном режиме карты.
-   Добавлена группа `Traffic v13.0.0` для отображения новых цветов тайлов с пробками.
-   Добавлена группа `Car route line v13.0.0` для отображения автомобильных маршрутов на иммерсивных дорогах.
