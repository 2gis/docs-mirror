# Релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/latest

## 14.3.0 (2026-11-10)

### 🌟 Новые возможности

-   [MapObjectManager.setPreRenderProcessor()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/set-pre-render-processor) — метод для подключения обработчика покадрового перемещения объектов. Чтобы отключить обработку и вернуть объекты в положения, заданные их геометрией, передайте в метод `null`.
    
-   Обновлены компоненты [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose):
    
    -   [RouteEditorActionButtonsPanelComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-action-buttons-panel-composable.html) и [RouteEditorActionButtonsPanelColors](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-action-buttons-panel-colors/) — UI-элементы для настройки панели действий в редакторе маршрута. Панель поддерживает плавающее и встроенное размещение, светлую и тёмную темы.
        
    -   Обновлены подробные карточки маршрутов общественного транспорта: добавлены направление движения, расписания и альтернативные варианты транспорта для сегмента.
        
    -   [TransportInfo.directionName](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-transport-info/index.html) — свойство для получения направления движения транспорта.
        
    -   Обновлён экран голосовых пакетов [VoicesLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-voices-layout.html):
        
        -   [VoiceUiModel.description](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-voice-ui-model/index.html) — свойство для отображения описания голосового пакета.
        -   [VoiceLanguagesLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-voice-languages-layout.html) — экран выбора языка голосового пакета. Для перехода к нему используйте параметр `onNavigateToLanguages` в [VoicesLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-voices-layout.html).
    -   `onStopClicked` в [SettingsProgressIndicator()](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-settings-progress-indicator.html) — параметр для обработки нажатия на индикатор загрузки.
        

### 🛠 Исправления

-   Исправлено обновление кластеризации объектов при их одновременном добавлении и удалении, изменении атрибутов и видимости. Теперь пересчёт кластеров и завершение загрузки объектов учитывают все незавершённые операции, в том числе при подключении источника к другой карте.
-   Исправлены размеры и анимации раскрытия нижней панели в редакторе маршрута в [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose): переходы между свёрнутым, промежуточным и раскрытым состояниями, переключение списков карточек и размещение кнопки параметров маршрута.
-   Исправлено отображение пеших и транспортных сегментов в карточках маршрутов общественного транспорта: отступы, соединительные линии, длинные подписи и оформление в тёмной теме.

## 14.2.0 (2026-10-08)

### 🛠 Исправления

-   Улучшена стабильность работы SDK и исправлены внутренние ошибки.
-   Исправлена ошибка в `RouteOverview` в [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose), из-за которой при показе оставшейся части маршрута в метод `calcPosition()` передавалась пустая геометрия. Теперь обзор маршрута не вызывает сбой приложения в пограничных состояниях навигации.
-   Улучшены логирование и передача ошибок из нативного слоя: сообщения логов теперь передаются как самостоятельные строки и не зависят от времени жизни исходных буферов.
-   Удалены устаревшие обвязки `LegacyMapView` в тестовом приложении SDK: теперь примеры используют общий слой `DemoMapActivity` или `MapController`.

## 13.7.0 (2026-09-29)

Улучшена стабильность работы SDK и исправлены внутренние ошибки.

## 14.1.0 (2026-09-25)

### 🌟 Новые возможности

-   [DgisSource.createReliefDgisSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.dgis-source/create-relief-dgis-source) — метод для создания источника 3D-рельефа из данных 2ГИС. Рельеф включается автоматически при [добавлении источника на карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#data-sources).
    
    Источник работает только в регионах, где поддерживаются данные рельефа от 2ГИС: см. список в разделе [Источник данных о 3D-рельефе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#relief-data-source).
    
-   [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.map-view) снова можно объявлять в XML-разметке: добавлен конструктор с указанием `AttributeSet`, поддержаны атрибуты `dgis_renderMode` и `dgis_copyrightInsetsSides`.
    
-   [MapControl](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.map-control) и [SnapToMapLayout](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.snap-to-map-layout), вложенные в [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.map-view), теперь автоматически привязываются к карте и обновляют привязку при смене [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.map.map-controller).
    
-   [TimePoint.toUiString()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.time-point/to-ui-string) — метод для форматирования конкретного момента времени в строку для показа в UI-элементах. В параметрах указывается локаль и часовой пояс.
    
-   [PackageInfo.description](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/14.1/class#ru.dgis.sdk.update.package-info/val-description) — локализованное развёрнутое описание пакета данных, в том числе голосовых пакетов и пакетов территорий.
    
-   Обновлены компоненты [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose):
    
    -   [PublicTransportRouteComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-public-transport-route-composable.html), [PublicTransportRouteViewModel](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-public-transport-route-view-model/index.html), [PublicTransportRouteContent](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-public-transport-route-content/index.html) и [DefaultPublicTransportRouteContent](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-default-public-transport-route-content/index.html) — элементы для отображения карточки маршрута общественного транспорта. Содержат кастомизируемые блоки заголовка, точек отправления и прибытия, сегментов и кнопки начала маршрута.
    -   Обновлены компоненты маршрутов общественного транспорта: добавлены данные о дистанции пеших сегментов, названия остановок посадки и высадки, промежуточные остановки и отдельные UI-компоненты для линии маршрута, бейджей, пеших и транспортных сегментов.

### 🛠 Исправления

-   Улучшена потокобезопасность карты: обновление кластеризации при добавлении и удалении объектов.
-   Исправлены сценарии в [RouteEditorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-composable.html): синхронизация горизонтального и вертикального списков маршрутов, индикатор выбранной карточки, пересчёт высоты строки транспорта и ограничения ширины карточек.

## 14.0.0 (2026-09-03)

### 🌟 Новые возможности

-   [MapTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-theme) и [MapAppearance](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-appearance) — API для выбора светлой, тёмной или стандартной темы карты. Для созданной карты доступны [Map.appearance](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/var-appearance), [Map.themeChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/val-theme-channel) и [Map.universeDrawingMode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/var-universe-drawing-mode).
-   [MapControllerOptions.positionPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options/val-position-point), [MapControllerOptions.zoomRestrictions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options/val-zoom-restrictions), [MapControllerOptions.style](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options/val-style), [MapControllerOptions.styleFile](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options/val-style-file) и [MapControllerOptions.mapAppearance](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options/val-map-appearance) — параметры создания карты.
-   [MapRenderOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-render-options), [MapRenderMode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.map-render-mode), [MapCopyrightOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-copyright-options) и [CopyrightMargins](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.copyright-margins) — настройки отображения [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view) и [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose): режим рендеринга, DPI, плотность экрана и копирайт.
-   [MapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-controller-view-model), [MapControllerState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-controller-state), [DefaultMapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.default-map-controller-view-model), [LazyMapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.lazy-map-controller-view-model) и [MapControllerFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-controller-factory) — API для владения [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller) и передачи карты в Android View или [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose).
-   [MapView.setMapControllerViewModel()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view/set-map-controller-view-model), [MapView.renderOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view/var-render-options) и [MapView.copyrightOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view/var-copyright-options) — способ подключать карту к `MapView` и менять параметры view-layer.
-   [MapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map/-map-composable.html), [MinimapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.minimap/-minimap-composable.html), [DefaultMinimapControllerViewModel](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.minimap/-default-minimap-controller-view-model/index.html), [NavigationMinimapControllerViewModel](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.minimap/-navigation-minimap-controller-view-model/index.html) и [MinimapRenderOptions](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.minimap/-minimap-render-options/index.html) — обновлённый API карты и мини-карты на базе [MapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-controller-view-model).
-   UI-элементы карты для [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose) переведены на обновлённый дизайн и стали основными: [CompassComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.compass/-compass-composable.html), [IndoorComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.indoor/-indoor-composable.html), [MyLocationComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.mylocation/-my-location-composable.html), [TrafficComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.traffic/-traffic-composable.html) и [ZoomComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.zoom/-zoom-composable.html).
-   [RouteEditorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-composable.html) — экран выбора маршрута в [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose) со встроенными настройками, кастомизацией через [RouteEditorContent](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-content/index.html) и карточками маршрутов общественного транспорта.
-   [PublicTransportBriefRouteComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-public-transport-brief-route-composable.html), [PublicTransportBriefRouteViewModel](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-public-transport-brief-route-view-model/index.html), [PublicTransportScheduleProvider](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-public-transport-schedule-provider/index.html) и [TransportSchedule](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor.publictransport/-transport-schedule/index.html) — UI и модель краткой карточки маршрута на общественном транспорте.
-   [Category](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.category), [CategoriesPage](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.categories-page) и [SearchCategoriesResult](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-categories-result) — API для работы с категориями справочника.
-   [CategorySearchQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.category-search-query-builder), [CategoryListQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.category-list-query-builder), [CategoryGetByIdsQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.category-get-by-ids-query-builder), [CategoryQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.category-query), [CategorySortType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.directory.category-sort-type), [CategoryType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.directory.category-type) и [CategoryGeoContext](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.category-geo-context) — типы для формирования запросов категорий.
-   [SearchManager.searchCategories()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-categories) — метод для получения категорий справочника.
-   [SearchManager.searchByIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-by-ids) и [SearchManager.searchByDirectoryObjectIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-by-directory-object-ids) — методы для batch-поиска объектов справочника по идентификаторам.
-   [IsOpenAllDay](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.is-open-all-day) и расширение `OpenStatus.isOpen` — фильтр и проверка организаций, работающих круглосуточно.
-   [MapRenderedObjectObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-rendered-object-observer) и [MapController.renderedObjectObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller/val-rendered-object-observer) — API для наблюдения за взаимодействиями с отрисованными объектами карты.
-   [GestureManager.multiTouchShiftSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/val-multi-touch-shift-settings) — отдельные настройки жеста сдвига карты несколькими пальцами.
-   [PublicTransportQuickFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.public-transport-quick-filter), [PublicTransportRouteSearchOptions.quickFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.public-transport-route-search-options/val-quick-filter) и [RouteEditorRoutesInfo.availablePublicTransportQuickFilters](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-editor-routes-info/val-available-public-transport-quick-filters) — быстрые фильтры для маршрутов на общественном транспорте.
-   [RouteSummaryProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-summary-provider), [RouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-summary), [CarRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.car-route-summary), [MotorcycleRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.motorcycle-route-summary), [BicycleRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.bicycle-route-summary), [PedestrianRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.pedestrian-route-summary) и [ScooterRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.scooter-route-summary) — сводная информация о маршрутах разных типов.
-   `computeRouteAltitudes()`, [RouteAltitudeItem](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-altitude-item), [AltitudeChange](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.altitude-change), [Route.immersiveHeights](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route/val-immersive-heights) и [Route.edgeObjectIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route/val-edge-object-ids) — данные высот и статических объектов маршрута.
-   [BicycleRouteSearchOptions.avoidLockedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.bicycle-route-search-options/val-avoid-locked-roads), [PedestrianRouteSearchOptions.avoidLockedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.pedestrian-route-search-options/val-avoid-locked-roads), [ScooterRouteSearchOptions.avoidLockedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.scooter-route-search-options/val-avoid-locked-roads) и новые данные [RouteTollPaymentPointInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-toll-payment-point-info) — дополнительные настройки построения маршрутов и информация о платных дорогах.
-   [TripHighlightsCollector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.trip-highlights-collector), [TripHighlights](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.trip-highlights) и [NavigationManager.tripHighlightsCollector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager/val-trip-highlights-collector) — сбор статистики завершённой поездки.
-   [SoundNotificationSettings.speedCameraNotification](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.sound-notification-settings/var-speed-camera-notification), [SpeedCameraNotification](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.navigation.speed-camera-notification), [AlternativeRoutesProviderSettings.onAlternativeRoutesSuggestedRouteSearchDelay](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.alternative-routes-provider-settings/var-on-alternative-routes-suggested-route-search-delay) и [DynamicRouteInfoSettings.updatePeriod](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.dynamic-route-info-settings/var-update-period) — настройки навигации.
-   [PublicTransportSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.public-transport-schedule), [PublicTransportPlatformSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.public-transport-platform-schedule), [PublicTransportIntervalSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.public-transport-interval-schedule) и [PublicTransportPreciseSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.public-transport-precise-schedule) — расписания общественного транспорта в объектах справочника.

### ❗ Изменения, влияющие на обратную совместимость

-   Удалён `MapOptions`. Начальные параметры карты разделены между [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options), [MapRenderOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-render-options) и [MapCopyrightOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-copyright-options).
-   Изменено создание [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view): используйте `MapView(context, renderOptions, copyrightOptions)` и [MapView.setMapControllerViewModel()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view/set-map-controller-view-model). Конструкторы с `MapOptions`, `Map`, `AttributeSet` и создание карты через XML-атрибуты удалены.
-   Из [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view) удалены `getMapAsync()`, `setTouchEventsObserver()`, `addObjectTappedCallback()`, `addObjectLongTouchCallback()`, `setCopyrightMargins()`, `setCopyrightGravity()`, `showApiVersionInCopyrightView`, `maxFps`, `powerSavingMaxFps`, `fpsChannel`, `renderView`, `gestureManager`, `mapTheme`, `setTheme()`, `takeSnapshot()` и `useDefaultGestureRecognitionEngine()`. Используйте [MapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-controller-view-model), [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller), [MapRenderer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-renderer), [MapGestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-gesture-recognizer), [MapRenderedObjectObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-rendered-object-observer), [MapRenderOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-render-options) и [MapCopyrightOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-copyright-options).
-   Удалён [MapComposableState](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map/-map-composable-state/index.html). [MapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map/-map-composable.html) и [MinimapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.minimap/-minimap-composable.html) теперь принимают [MapControllerViewModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.map-controller-view-model).
-   Старые элементы управления картой для [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose) удалены, а пакеты обновлённого дизайна переименованы: вместо `ru.dgis.sdk.compose.map.controls.modern.*` используйте `ru.dgis.sdk.compose.map.controls.*`.
-   В [RouteEditorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-composable.html) удалены отдельные параметры-лямбды для `routeCard`, `noRoutesCard`, `routePointsDisplay` и `transportationModesRow`. Для кастомизации используйте [RouteEditorContent](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-content/index.html).
-   В поиске для [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose) `SearchReviewsComposable` заменён на [SearchRatingsComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.search.controls/-search-ratings-composable.html). В `SearchResultItemState` и `DirectoryObjectViewModel` свойства `rating` и `reviewsCount` заменены на `averageRating` и `ratingCount`.
-   Удалены одиночные методы поиска `SearchManager.searchById()`, `SearchManager.searchByDirectoryObjectId()`, `SearchManager.searchByIdWithLocale()` и `SearchManager.searchByDirectoryObjectIdWithLocale()`. Используйте [SearchManager.searchByIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-by-ids) и [SearchManager.searchByDirectoryObjectIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-by-directory-object-ids).
-   Удалены статические методы `SearchQueryBuilder.fromQueryText()`, `SearchQueryBuilder.fromRubricIds()`, `SearchQueryBuilder.fromQueryTextAndRubricIds()`, `SearchQueryBuilder.fromOrgId()`, `SearchQueryBuilder.fromBuildingId()` и `SearchQueryBuilder.fromGeoPoint()`. Используйте [SearchQueryBuilder()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/-init-), [SearchQueryBuilder.fromQuery()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/from-query) и методы `set*`.
-   [SearchQueryBuilder.setOrgId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-org-id) теперь принимает обязательный параметр `OrgId`, а `SearchQueryBuilder.setBuildingId()` заменён на [SearchQueryBuilder.setBuildingIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-building-ids).
-   Удалены `SearchQueryBuilder.setSpatialRestriction()` и `SearchQueryBuilder.setGeoPoint()`. Используйте [SearchQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-restriction-geometry) и [SearchQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-territory-of-interest).
-   В [PackedSearchQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query) поля `orgId`, `buildingId`, `spatialRestriction` и `geoPoint` заменены на [orgIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-org-ids), [buildingIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-building-ids), [geometryRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-geometry-restriction), [areaOfInterest](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-area-of-interest) и [territoryOfInterest](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-territory-of-interest).
-   В [SuggestQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query-builder) удалены методы `fromQueryText()` и `setSpatialRestriction()`. Используйте конструктор `SuggestQueryBuilder(queryText)`, [SuggestQueryBuilder.fromQuery()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query-builder/from-query), [SuggestQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query-builder/set-restriction-geometry) и [SuggestQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query-builder/set-territory-of-interest).
-   Из [WorkStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status) удалены свойства `isOpen` и `description`. Используйте [WorkStatus.openStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-open-status), [WorkStatus.openStatusHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-open-status-hint), [WorkStatus.scheduleHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-schedule-hint), [WorkStatus.breakHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-break-hint) и расширение `OpenStatus.isOpen`.
-   [GeoRect](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.geo-rect) перенесён из пакета `ru.dgis.sdk.coordinates` в `ru.dgis.sdk.geometry`. В `SearchQueryBuilder.setAreaOfInterest()`, `SuggestQueryBuilder.setAreaOfInterest()` и `Geometry.bounds` используется новый тип.
-   В [GestureManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager) свойство `multitouchShiftSettings` переименовано в [multiTouchShiftSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/val-multi-touch-shift-settings), а в [MultiTouchRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.multi-touch-recognize-settings) свойство `multitouchShiftThresholdMm` переименовано в [multiTouchShiftThresholdMm](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.multi-touch-recognize-settings/val-multi-touch-shift-threshold-mm).
-   Из [RoadEventSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.road-event-source) удалены getter и setter `visibleEvents`. Используйте [RoadEventSource.roadEventFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.road-event-source/var-road-event-filter).
-   Из [SoundCategory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.navigation.sound-category) удалено значение `HUMPS`.

### 🛠 Исправления

-   Улучшена работа навигатора при нестабильной геопозиции: добавлены фильтрация входящих координат, учёт качества GNSS, защита от лишних перестроений маршрута и корректная обработка ручной точки старта.
-   Исправлены сценарии отображения маршрутов: баблы полосности, луч направления камеры, линия ориентации в навигаторе, дорожные события, конечный экран и скрытие линии маршрута после завершения.
-   Улучшены подсказки и озвучка в навигаторе: добавлены настройки повторного предупреждения о превышении скорости, поддержка новых типов камер и корректные приоритеты звуковых уведомлений.
-   Исправлены сценарии построения и выбора маршрутов: обработка ошибок в [RouteEditorRoutesInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-editor-routes-info), batch-запросы маршрутов, быстрые фильтры общественного транспорта, платные дороги по расписанию и форматирование стоимости платных участков.
-   Исправлены сценарии общественного транспорта: схемы метро в транспортной выдаче, отображение метро, метротрамваев и электричек, быстрые фильтры и автоматический перепоиск при их изменении.
-   Улучшены компоненты карты и навигации в [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose): элементы управления картой, мини-карта, редактор маршрута, карточки общественного транспорта, расписания, настройки маршрута и альбомная ориентация.
-   Исправлены ошибки статусов работы организаций в справочнике, включая расписания «почти круглосуточно», ночные смены, перерывы и расписания для почти закрытых заведений.
-   Исправлены карточки объектов и результатов поиска в [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose): теперь используется количество оценок [Reviews.countWithStars](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.reviews/val-count-with-stars), обновлены тексты рейтингов, адреса, контакты, часы работы и состояния закрытия.
-   Исправлены проблемы карты и рендеринга: повторное открытие карты, отображение маркеров с `visible = false`, исчезновение тайлов пробок при изменении масштаба, задержки при изменении размера маркера геопозиции, поток уничтожения динамических объектов и освобождение ресурсов `MapView`.
-   Максимальный уровень масштабирования карты увеличен до 21.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: добавлены и обновлены стили для слоя `Работа`, лёгкого метро, адаптивных светофоров, GPX-треков и пользовательских курсоров.
-   Исправлено отображение `all-tiers`\-подложки после загрузки иммерсивных дорог.
-   Добавлен стиль `UnderpassEntranceOrExit` для отображения входов и выходов из подземных переходов.

## 13.6.0 (2026-06-22)

### 🌟 Новые возможности

Добавлен класс MapController:

-   [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller) — класс для управления картой, объединяющий [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map), [MapRenderer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-renderer) и [MapGestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-gesture-recognizer).
-   [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options) — класс с параметрами создания [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller).
-   [MapController.create()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller/create) — статический метод для асинхронного создания [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller) на основе [Context](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.context) и [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller-options).
-   [MapController.map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller/val-map) — свойство для получения объекта [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map) из [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller).
-   [MapController.renderer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller/val-renderer) — свойство для получения объекта [MapRenderer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-renderer) из [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller).
-   [MapController.gestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller/val-gesture-recognizer) — свойство для получения объекта [MapGestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-gesture-recognizer) из [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-controller).

### 🛠 Исправления

-   Изменено значение по умолчанию для [CameraZoomRestrictions.minZoom](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-zoom-restrictions/val-min-zoom) с `0` на `2`.
-   Теперь восстановление автонаклона камеры работает независимо от перелётов камеры.
-   Исправлена ошибка в [WorkStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status) для расписаний организаций, работающих почти круглосуточно.
-   Исправлена ошибка, вызывавшая сбой приложения при увеличении масштаба карты на Samsung Galaxy Tab A8 с Android 14.
-   Исправлена ошибка, из-за которой не работали повторные добавления и удаления дорожных событий через [RoadEventManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager).
-   Исправлена логика расчёта и заполнения полей `ageMs` и `lastSeenMs` для сотовых вышек в модуле `Radar` с учётом текущего времени и версии Android API. Исправлена очистка устаревших значений.

## 13.5.0 (2026-05-19)

### 🌟 Новые возможности

-   UI-элементы для фреймворка [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose):
    
    -   [RouteEditorErrorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-error-composable.html) – UI-элемент для отображения ошибки построения маршрута.
    -   [ru.dgis.sdk.compose.navigation.settings](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-bicycle-route-settings-layout.html) – набор UI-элементов (макетов) для отображения настроек навигации. Чтобы включить отображение настроек в дашборде навигации, передайте [NavigationSettingsRepository](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-repository/index.html) в конструктор [DefaultNavigationControlsState](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-default-navigation-controls-state/index.html).
-   [SearchQueryBuilder()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/-init-) – конструктор по умолчанию, который позволяет устанавливать различные параметры поиска: текст, идентификаторы рубрик, зданий или организации.
    
-   [SearchQueryBuilder.setQueryText()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-query-text) – метод для задания текста поискового запроса.
    
-   [SearchQueryBuilder.setRubricIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-rubric-ids) – метод для задания идентификаторов рубрик в поисковом запросе.
    
-   [SearchQueryBuilder.setOrgId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-org-id) – метод для задания фильтра по идентификатору организации.
    
-   [SearchQueryBuilder.setBuildingId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-building-id) – метод для задания фильтра по идентификатору здания.
    
-   [SearchQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-restriction-geometry) – метод для задания строгого ограничения области поиска в виде геометрии.
    
-   [SearchQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-territory-of-interest) – метод для задания нестрогого ограничения области поиска: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
    
-   [SuggestQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query-builder/set-restriction-geometry) – метод для задания строгого ограничения области для поисковых подсказок в виде геометрии.
    
-   [SuggestQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query-builder/set-territory-of-interest) – метод для задания нестрогого ограничения области для поисковых подсказок: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
    
-   [PackedSearchQuery.geometryRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-geometry-restriction) – свойство для получения геометрии, ограничивающей область поиска.
    
-   [PackedSearchQuery.territoryOfInterest](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-territory-of-interest) – свойство для нестрогого ограничения области поиска объектов: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
    
-   [PolygonGeometry.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.polygon-geometry/val-elevation) – свойство для задания высоты полигона над поверхностью.
    
-   [PolylineGeometry.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.geometry.polyline-geometry/val-elevation) – свойство для задания высоты полилинии над поверхностью.
    
-   [Polyline.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polyline/var-elevation) – свойство для задания высоты полилинии над поверхностью.
    
-   [PolylineOptions.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polyline-options/val-elevation) – свойство для задания высоты полилинии над поверхностью в параметрах полилинии.
    
-   [Polygon.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon/var-elevation) – свойство для задания высоты полигона над поверхностью.
    
-   [PolygonOptions.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon-options/val-elevation) – свойство для задания высоты полигона над поверхностью в параметрах полигона.
    
-   [DashedPolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.dashed-polygon-options) – класс для параметров пунктирного контура полигона.
    
-   [Polygon.dashedPolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon/var-dashed-polygon-options) – свойство для параметров пунктирного контура полигона.
    
-   [PolygonOptions.dashedPolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.polygon-options/val-dashed-polygon-options) – свойство для настройки пунктирного контура полигона в параметрах полигона.
    
-   [RouteEnclosingRectsOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.route-enclosing-rects-options) – класс для параметров получения прямоугольников, описанных вокруг упрощённой геометрии маршрута.
    
-   [getRouteEnclosingRects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.get-route-enclosing-rects-route-geometry-options-) – метод для получения набора прямоугольников вокруг упрощённой геометрии маршрута.
    
-   [SharedRouteData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.shared-route-data) – класс с информацией о заранее построенном маршруте и параметрах его поиска.
    
-   [TrafficRouter.fetchSharedRoute()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-router/fetch-shared-route) – метод для получения ранее построенного маршрута и параметров его поиска по идентификатору. Подробнее см. в примере [Готовый маршрут](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing#using-ready-route).
    

### 🛠 Исправления

-   Исправлено отображение нижних этажей в этажном плане через UI-элемент [IndoorComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.modern.indoor/-indoor-composable.html).

## 13.4.0 (2026-04-22)

### 🌟 Новые возможности

-   UI-элементы для фреймворка [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose):
    
    -   [CompassComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.modern.compass/-compass-composable.html) – UI-элемент с обновлённым дизайном для отображения компаса.
    -   [IndoorComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.modern.indoor/-indoor-composable.html) – UI-элемент с обновлённым дизайном для переключения этажей в здании.
    -   [MyLocationComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.modern.mylocation/-my-location-composable.html) – UI-элемент с обновлённым дизайном для перелёта к текущему местоположению пользователя и переключения режима слежения.
    -   [TrafficComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.modern.traffic/-traffic-composable.html) – UI-элемент с обновлённым дизайном для отображения текущего уровня пробок и переключения видимости пробок на карте.
    -   [ZoomComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.modern.zoom/-zoom-composable.html) – UI-элемент с обновлённым дизайном для масштабирования карты.
    -   [DirectoryObjectComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.search.defaultcontrols/-directory-object-composable.html) — UI-элемент для отображения полной карточки объекта из справочника. Для настройки используйте [SearchComposableColors](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.search.defaultcontrols/-search-composable-colors/index.html).
-   Изменено значение [GlobalMapOptions.graphicsApi](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.global-map-options/val-graphics-api) по умолчанию: теперь используется `GraphicsApi.VULKAN` вместо `GraphicsApi.OPEN_GL`.
    
-   [GlobalMapOptions.vulkanEmulatorSupportEnabled](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.global-map-options/val-vulkan-emulator-support-enabled) — свойство для включения поддержки эмуляторов с Vulkan.
    
-   Свойство [IndoorControlModel.levelNames](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-control-model/val-level-names) теперь остаётся пустым, если на карте не отображается здание с этажными планами, даже если у здания один этаж.
    
-   [LocationQuality](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.location-quality) — качество определения текущего местоположения.
    
-   [MyLocationControlModel.locationQuality](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-control-model/val-location-quality) — свойство для получения качества определения текущего местоположения.
    
-   Увеличено максимальное значение угла наклона камеры [CameraPosition.tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-position/val-tilt) до 70.0.
    

### 🛠 Исправления

-   Скорректированы значения свойств [WorkStatus.openStatusHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-open-status-hint) и [WorkStatus.scheduleHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-schedule-hint) для заведений, работающих ночью.
-   Исправлено исчезновение тайлов пробок, полученных через источник [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.traffic-source), при изменении масштаба карты.
-   Исправлены сбои в работе [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-manager).

## 13.3.1 (2026-03-20)

### 🌟 Новые возможности

-   Теперь вы можете создать и скачать файл ключа в Менеджере Платформы: см. [Получение ключей доступа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#get-api-key).
-   В манифесте ключа, передаваемого в метод [DGis.initialize()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis/initialize), теперь необязательно наличие заполненного `restrictions/app_id`, если не планируется работа с офлайн-данными (`offlineRouting`, `offlineMap`, `offlineDirectory`). В противном случае наличие `restrictions/app_id` обязательно.
-   При передаче пустого идентификатора этажа в параметр [IndoorControlModel.activeLevelIndex](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-control-model/var-active-level-index) этажный план здания будет скрываться.
-   [Closed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.closed) — класс, представляющий статус `Закрыто` у объекта справочника с информацией о причине закрытия и времени до открытия.
-   [ClosedReason](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.directory.closed-reason) — причины установки статуса `Закрыто` у объекта справочника.
-   [ClosingHours](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.closing-hours) — класс с информацией о нерабочих интервалах и причине закрытия объекта справочника.
-   [ClosingSoon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.closing-soon) — класс, представляющий статус `Скоро закроется` у объекта справочника с информацией о причине и времени закрытия.
-   [OpenStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.open-status) — класс, описывающий детализированный статус работы объекта справочника в данный момент (`Открыто`, `Скоро откроется`, `Скоро закроется`, `Закрыто`).
-   [Opened](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.opened) — класс, представляющий статус `Открыто` у объекта справочника с информацией о времени до закрытия.
-   [OpeningSoon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.opening-soon) — класс, представляющий статус `Скоро откроется` у объекта справочника с информацией о времени до открытия.
-   [OpeningHours.weekClosingHours](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.opening-hours/val-week-closing-hours) — свойство для хранения нерабочих интервалов объекта справочника по каждому дню недели.
-   [OpeningHours.isOpen24x7](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.opening-hours/val-is-open24x7) — свойство для признака круглосуточной работы объекта справочника.
-   [WorkStatus.openStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-open-status) — свойство с детальным статусом `Открыто` у объекта справочника.
-   [WorkStatus.openStatusHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-open-status-hint) — свойство текстовой подсказки о статусе `Открыто` у объекта справочника.
-   [WorkStatus.scheduleHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-schedule-hint) — свойство текстовой подсказки о расписании работы объекта справочника.
-   [WorkStatus.breakHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.work-status/val-break-hint) — свойство текстовой подсказки о текущем или ближайшем перерыве в работе объекта справочника.
-   [Reviews.countWithStars](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.reviews/val-count-with-stars) — свойство для общего количества оценок объекта справочника, включая отзывы без текста.

### ❗ Изменения, влияющие на обратную совместимость

-   Обновлен формат офлайн-пакетов для поддержки новых справочных данных.

### 🛠 Исправления

-   Запросы тайлов пробок через источник [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.traffic-source) теперь компонуются для оптимизации количества запросов.
-   Оптимизирована отрисовка тайлов карты, чтобы не нагружать все доступные ядра процессора.
-   Увеличен уровень масштабирования для растровых тайлов, добавляемых через источник [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.raster-tile-source), до 16.
-   Исправлена ошибка при добавлении анимированной модели [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-map-object), из-за которой не перезапускались анимации и не поворачивались модели к камере.
-   Исправлена работа канала готовности карты [Map.dataLoadingStateChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/val-data-loading-state-channel) в иммерсивном режиме (когда для [Map.graphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/var-graphics-preset) установлено значение [GraphicsPreset.IMMERSIVE](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.graphics-preset/immersive)).
-   Исправлено поведение значения [TextStyle.textPlacement](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.text-style/val-text-placement) в свойстве [Marker.textStyle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker/var-text-style): теперь при изменении значения корректно меняется положение текста относительно маркера.
-   Исправлены рывки и рассинхронизация отображения маркера геопозиции и линии маршрута при навигации по длительным маршрутам между регионами.
-   Исправлено отображение километров в баблах маршрутов в арабской локали.
-   Обновлены значения по умолчанию настроек [ZoomFollowSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.zoom-follow-settings) в навигаторе для корректного отображения видимого пространства на карте.
-   Исправлены UX-ошибки в [RouteEditorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-composable.html): например мигание UI-элемента для выбора типа маршрута.
-   Теперь для получения маршрутов на общественном транспорте через [PublicTransportRouteSearchOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.public-transport-route-search-options) по умолчанию используется [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview).

## 13.2.0 (2026-01-22)

### 🌟 Новые возможности

-   [SearchResultItemComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.search.defaultcontrols/-search-result-item-composable.html) — UI-элемент для отображения мини-карточки объекта через фреймворк [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose). Для настройки вы можете использовать [SearchResultItemComposableColors](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.search.defaultcontrols/-search-result-item-composable-colors/index.html) и [SearchResultItemComposableFonts](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.search.defaultcontrols/-search-result-item-composable-fonts/index.html).
-   [Marker.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker/var-suppress-on-overlap) и [MarkerOptions.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker-options/val-suppress-on-overlap) — свойство для управления видимостью иконки маркера при наложении объектов на карте.
-   [SimpleClusterObject.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.simple-cluster-object/var-suppress-on-overlap) и [SimpleClusterOptions.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.simple-cluster-options/val-suppress-on-overlap) — свойство для управления видимостью иконки кластерного объекта при наложении объектов на карте.
-   [RoadEventFilterData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.road-event-filter-data) — класс с данными о дорожном событии, которые используются для фильтрации.
-   [RoadEventFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.map.road-event-filter) и [RoadEventSource.roadEventFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.road-event-source/var-road-event-filter) — интерфейс и свойство для фильтра отображаемых дорожных событий.
-   [DefaultRoadEventFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.default-road-event-filter) — класс для создания стандартных временных фильтров дорожных событий.

### 🛠 Исправления

-   Исправлена ошибка построения офлайн-маршрутов между регионами.
-   Исправлена ошибка, из-за которой на карте не отображался активный бабл полосности при показе активного маршрута.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение баблов полосности в арабской локали.
-   Исправлены значения максимального уровня масштабирования у всех зданий и деревьев.

## 13.1.0 (2025-12-17)

### 🌟 Новые возможности

-   [DirectoryObject.nearestParkingIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-nearest-parking-ids) — свойство для получения списка ближайших парковок.
-   [DirectoryObject.nearestStations](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-nearest-stations) — свойство для получения списка ближайших остановок или станций общественного транспорта.
-   [DirectoryObject.nearestPlatforms](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-nearest-platforms) — свойство для получения списка ближайших остановочных платформ.
-   [NearestPlatform](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.nearest-platform) — класс с информацией о ближайшей остановочной платформе.
-   [NearestPlatformTransitionType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.directory.nearest-platform-transition-type) — типы переходов между ближайшими остановочными платформами.
-   [NearestStation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.nearest-station) — класс с информацией о ближайшей остановке или станции общественного транспорта.
-   [LabelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.labeling-priority) — класс для управления приоритетом лейблинга (отображения подписи или иконки на карте).
-   [Marker.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker/var-labeling-priority), [MarkerOptions.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker-options/val-labeling-priority) и [SimpleClusterOptions.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.simple-cluster-options/val-labeling-priority) — свойства для управления приоритетом лейблинга маркера.
-   [TextStyle.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.text-style/val-labeling-priority) — свойство для управления приоритетом лейблинга подписи маркера.
-   [CommonGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.common-gesture-settings) и [GestureManager.commonSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager/val-common-settings) — класс и свойство для доступа к общим настройкам жестов карты.
-   [CommonRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.common-recognize-settings) — класс с настройками распознавания жестов карты.
-   [ScalingKinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.scaling-kinematic-settings) и [ScalingGestureSettings.kinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.scaling-gesture-settings/var-kinematic-settings) — класс и свойство для настройки кинематики масштабирования карты.
-   [RotationKinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rotation-kinematic-settings) и [RotationGestureSettings.kinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rotation-gesture-settings/var-kinematic-settings) — класс и свойство для настройки кинематики вращения карты.
-   [TiltKinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.tilt-kinematic-settings) и [TiltGestureSettings.kinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.tilt-gesture-settings/var-kinematic-settings) — класс и свойство для настройки кинематики наклона карты.
-   [RouteEditorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-composable.html) — UI-элемент для отображения экрана выбора маршрута через фреймворк [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose). Для настройки вы можете использовать [RouteEditorComposableColors](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-composable-colors/index.html) и [RouteEditorTextStyles](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.routeeditor/-route-editor-text-styles/index.html).
-   [MinimapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.minimap/-minimap-composable.html) — UI-элемент для отображения мини-карты через фреймворк [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose). По умолчанию элемент встроен в [NavigationControlsComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-navigation-controls-composable.html), но вы можете отображать его на карте отдельно.
-   [MiniMapControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.mini-map-control-model) — класс модели для управления мини‑картой в навигационном UI-элементе.
-   [RouteEditorRoutesInfo.error](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-editor-routes-info/val-error) — свойство для получения детальной информации об ошибке при поиске маршрута.
-   [RouterErrorInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.router-error-info) — класс для описания ошибки при построении маршрута.
-   [RouterErrorCode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.router-error-code) — категории ошибок при построении маршрута.
-   [RouterErrorSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.router-error-source) — источники ошибок при построении маршрута.
-   Добавлен голосовой пакет с таджикским языком для навигатора.

### 🛠 Исправления

-   Исправлена утечка памяти при отображении пробок на карте.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение стрелок входов в здание.
-   Добавлен слой `Route camera direction` для отображения луча направления камеры на маршруте.

## 13.0.0 (2025-10-13)

> [!NOTE]
>
> **Обновление с версии 12.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-12-to-13).

### 🌟 Новые возможности

-   [DgisSource.createImmersiveDgisSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.dgis-source) — источник иммерсивных данных.
-   [BaseCamera.changed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera) — канал для уведомлений об изменениях состояния камеры.
-   [CameraChange](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.camera-change) — класс с информацией об изменениях состояния камеры.
-   [CameraChangeReason](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.camera-change-reason) — причины изменения состояния камеры.
-   [LevelInfo.linkedLevelIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.level-info) — идентификаторы связанных этажных планов.
-   [BriefRoadEvent.trustworthy](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.brief-road-event) — флаг достоверности дорожного события.
-   [IndoorBuilding.mode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-building) и [IndoorBuilding.modeChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-building) — режим отображения зданий с этажными планами.
-   [IndoorBuilding.linkedWith()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.indoor-building) — метод для проверки связи между зданиями с этажными планами.
-   [RoadEvent.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event) — высота дорожного события.
-   [BranchesInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.branches-info) и [DirectoryObject.branchesInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object) — информация о связанных организациях.
-   [FloorsInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.floors-info) и [BuildingInfo.floorsInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.building-info) — информация о количестве этажей в здании.
-   [SearchManager.search()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager) — метод для поиска объектов справочника по поисковым подсказкам [SuggestQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.suggest-query) и настройкам.
-   [SearchSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-settings) — настройки поиска объектов справочника.
-   [SearchHistoryKeyStrategy](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.directory.search-history-key-strategy) и [SearchHistory.setKeyStrategy()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-history) — метод для установки политики создания ключей для элементов истории поиска.
-   [IncompleteTextHandler.searchQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.incomplete-text-handler) — свойство поискового запроса.
-   [StorageOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.storage-options) — класс параметров хранилища офлайн-данных. Передаётся в [DGis](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis) для указания пути к корневому каталогу основного хранилища загрузок.
-   [RouteCamera.mobility](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-camera) — флаг, указывающий на мобильность дорожной камеры.
-   [ObstacleInfo.objectId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.obstacle-info) — идентификатор объекта препятствия на маршруте.
-   [BicycleRouteSearchOptions.avoidUnpavedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.bicycle-route-search-options) — флаг для избегания грунтовых дорог на велосипедных маршрутах.
-   [PedestrianRouteSearchOptions.avoidUnpavedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.pedestrian-route-search-options) — флаг для избегания грунтовых дорог на пешеходных маршрутах.
-   [ScooterRouteSearchOptions.avoidUnpavedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.scooter-route-search-options) — флаг для избегания грунтовых дорог на маршрутах на самокате.
-   [DataPrefetcher](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.data-prefetcher) и [NavigationManager.dataPrefetcher](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager) — класс для предварительной загрузки тайлов карты на маршруте.
-   [FinishDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.finish-detector) и [NavigationManager.finishDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager) — класс для управления контроллером завершения маршрута.
-   [TrafficJamDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.traffic-jam-detector) и [NavigationManager.trafficJamDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager) — класс для обнаружения пробок на маршруте.
-   [MapLocationController.userControlOverMap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.map-location-controller) — флаг для применения пользовательских значений уровня масштабирования и наклона карты.
-   [CrossingType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.crossing-type) и [Route.crossingTypes](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route) — типы переправ на маршруте.
-   [MotorcycleBriefRouteInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.motorcycle-brief-route-info) — класс с основной информацией о маршруте на мотоцикле.
-   [MotorcycleBriefRouteInfoTrafficSpeed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.motorcycle-brief-route-info-traffic-speed) — скорости движения для маршрутов на мотоцикле.
-   [MotorcycleRouteSearchOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.motorcycle-route-search-options) — класс с параметрами поиска маршрута на мотоцикле.
-   [PublicTransportInfo.routeInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.public-transport-info) — описания маршрутов общественного транспорта.
-   [PublicTransportRouteInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.public-transport-route-info) — класс с информацией о маршруте общественного транспорта.
-   [PublicTransportCostInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.public-transport-cost-info) — класс с информацией о стоимости проезда на общественном транспорте.
-   [RouteTollPaymentPointInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-toll-payment-point-info) и [Route.tollPaymentPointInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route) — класс с информацией о пунктах оплаты проезда по платной дороге.
-   [RouteTollPaymentPointType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.route-toll-payment-point-type) — тип оплаты проезда по платной дороге.
-   [TraversalType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.traversal-type) — направление кольцевой линии общественного транспорта.
-   [Package.pause()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.package) — метод для постановки на паузу установки или обновления пакета.
-   [Package.install(InstallFallback)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.package) — метод для установки или обновления пакета с обработчиком ошибок.
-   [InstallFallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.update.install-fallback) — интерфейс для задания поведения при ошибках установки или обновления пакета.
-   [DefaultInstallFallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.default-install-fallback) — фабрика для создания стратегий обработки ошибок установки и обновления пакета.
-   [DefaultInstallFallback.noOperation()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.default-install-fallback) — метод для создания `InstallFallback`, не выполняющего операций.
-   [DefaultInstallFallback.retryOnError()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.default-install-fallback) — метод для создания `InstallFallback`, который вызывает повторную установку при ошибке загрузки пакета.
-   [VoiceManager.defaultVoice](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.voice-manager) — свойство для получения голосового пакета на основании списка локалей.

### ❗ Изменения, влияющие на обратную совместимость

-   Минимальная поддерживаемая версия (API Level) обновлена с 21 до 23.
    
-   Теперь для отслеживания изменений состояний камеры используется единый канал [BaseCamera.changed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera) вместо отдельных каналов для каждого свойства. Заменены подписки и добавлена дополнительная фильтрация причин изменений.
    
-   Изменён способ создания некоторых классов:
    
    -   Удалена функция `getSystemMemoryManager`. Чтобы получить объект для управления системной памятью, используйте метод [SystemMemoryManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.system-memory-manager).
    -   Удалён конструктор [SearchHistory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-history). Чтобы получить объект истории поиска, используйте метод [SearchHistory.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-history).
    -   Удалён конструктор [RoadEventManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager). Чтобы получить объект для работы с дорожными событиями, используйте метод [RoadEventManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.road-events.road-event-manager).
    -   Удалена функция `getHttpCacheManager`. Чтобы получить объект для управления HTTP-кешем, используйте метод [HttpCacheManager.get()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.http-cache-manager).
    -   Удалена функция `getLocaleManager`. Чтобы получить объект для управления локалями приложения, используйте метод [LocaleManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.locale-manager).
    -   Удалён конструктор [TrafficCollector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.traffic.traffic-collector). Чтобы получить объект для управления сервисом сбора информации о дорожном движении, используйте метод [TrafficCollector.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.traffic.traffic-collector).
    -   Удалена функция `getAudioSettings`. Чтобы получить объект для управления звуком приложения, используйте метод [AudioSettings.get()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.audio-settings).
    -   Удалена функция `getPackageManager`. Чтобы получить объект для работы с пакетами, используйте метод [PackageManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.package-manager).
    -   Удалена функция `getTerritoryManager`. Чтобы получить объект для работы с территориями, используйте метод [TerritoryManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.territory-manager).
    -   Удалена функция `getTerritoriesAlongRouteProvider`. Чтобы получить объект для извлечения списка территорий вдоль маршрута, используйте конструктор [TerritoriesAlongRouteProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.territories-along-route-provider).
    -   Удалена функция `getVoiceManager`. Чтобы получить объект для управления голосовыми пакетами, используйте метод [VoiceManager.instance()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.voice-manager).
-   Удалён класс `EventsProcessingSettings`.
    
-   Объект `Gesture` переименован в [TransformGesture](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.transform-gesture).
    
-   Объект `ScalingSettings` переименован в [ScalingRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.scaling-recognize-settings).
    
-   Объект `RotationSettings` переименован в [RotationRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rotation-recognize-settings).
    
-   Объект `MultiTouchShiftSettings` переименован в [MultiTouchRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.multi-touch-recognize-settings).
    
-   Объект `TiltSettings` переименован в [TiltRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.tilt-recognize-settings).
    
-   [GestureManager.scalingSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager), [GestureManager.rotationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager), [GestureManager.multitouchShiftSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager) и [GestureManager.tiltSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.gesture-manager) теперь возвращают объекты с типами [ScalingGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.scaling-gesture-settings), [RotationGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.rotation-gesture-settings), [MultiTouchGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.multi-touch-gesture-settings) и [TiltGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.tilt-gesture-settings) соответственно.
    
-   Класс [Color](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.color) для представления цвета перенесён из пакета `ru.dgis.sdk.map`.
    
-   Класс [ScreenDistance](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.screen-distance) перенесён из пакета `ru.dgis.sdk.map`.
    
-   Класс [ScreenPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.screen-point) перенесён из пакета `ru.dgis.sdk.map`.
    
-   Класс [ScreenShift](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.screen-shift) перенесён из пакета `ru.dgis.sdk.map`.
    
-   Свойство `buildingLevels` для получения этажных планов удалено из [DirectoryObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object).
    
-   Свойство [DirectoryObject.buildingInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object) теперь опциональное.
    
-   Свойство [BuildingInfo.buildingId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.building-info) теперь обязательное и не может быть пустым.
    
-   Свойство [LevelInfo.id](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.level-info) теперь опциональное.
    
-   Изменён тип свойства [PublicTransportDirectoryRouteInfo.color](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.public-transport-directory-route-info) с `Int?` на `Color?`.
    
-   Метод [SearchQueryBuilder.setGeoPoint()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-geo-point) теперь принимает опциональный тип значения.
    
-   Метод [SearchQueryBuilder.setRadius()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-radius) теперь принимает опциональный тип значения.
    
-   Удалены функция `getRoadMacroGraph` и класс `RoadMacroGraph`. Теперь для построения офлайн-маршрутов между соседними регионами достаточно скачать пакеты нужных регионов.
    
-   Удалены класс для настройки позиции бабла с полосами на маршруте (`LanesCalloutMapPosition` и `RouteMapObject.lanesCalloutPositions`) и свойство в [RouteMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.route-map-object).
    
-   Переименован класс `UIntRouteLongAttribute` в [DoubleRouteLongAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.double-route-long-attribute).
    
-   Изменён тип свойства [Route.trafficLights](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route) с [VoidRouteAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.void-route-attribute) на [StringRouteAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.string-route-attribute).
    
-   Добавлен новый вид транспорта `MOTORCYCLE` (мотоцикл) в [TransportType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.transport-type).
    
-   Добавлены параметры для настройки уровня масштабирования для стиля в конструктор [SpeedRangeToStyleZoom](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.speed-range-to-style-zoom).
    
-   Добавлены значения для пандусов `RAMP_DOWN`, `RAMP_UP`, `SMOOTH_RAMP_DOWN` и `SMOOTH_RAMP_UP` в [RoadSubtype](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.road-subtype).
    
-   Добавлены новые значения позиций и ориентиров в [CarInstructionCrossroadLandmark](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.car-instruction-crossroad-landmark).
    
-   Добавлены значения цветов `DEEP_GREEN` и `ORANGE` в [TrafficSpeedColor](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.traffic-speed-color).
    
-   Добавлен флаг `CROSSING` для отображения начала и конца переправы на маршруте в [RouteMapObjectDisplayFlag](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.route-map-object-display-flag).
    
-   Добавлен новый тип точки маршрута `CROSSING` (начало и конец переправы) в [RoutePointKind](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.route-point-kind).
    
-   Добавлены значения для оповещений о событиях `BETTER_ROUTE` («маршрут лучше») и `HUMPS` (искусственные дорожные неровности) в [SoundCategory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.navigation.sound-category).
    

### 🛠 Исправления

-   Исправлена ошибка, из-за которой падало приложение при работе [SearchManager.createSmartManager()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager), если не было скачанных территорий.
    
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
