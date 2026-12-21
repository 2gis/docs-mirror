# Релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/releases/latest

## 14.3.0 (2026-11-10)

### 🌟 Новые возможности

-   [MapObjectManager.setPreRenderProcessor()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-object-manager/set-pre-render-processor) — метод для подключения обработчика покадрового перемещения объектов. Чтобы отключить обработку и вернуть объекты в положения, заданные их геометрией, передайте в метод `nil`.
-   Добавлен встроенный экран настроек навигации в UIKit-элементы навигатора, ранее доступный только в SwiftUI. Для подключения используйте [NavigationViewOptions.navigationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view-options/var-navigation-settings). Вы можете открыть экран из дашборда навигатора, применять настройки во время навигации и использовать собственный обработчик [onSettingsClick](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-settings-configuration/var-on-settings-click). Если в конфигурации не заданы репозиторий и обработчик, создаётся стандартный репозиторий с хранением настроек в `UserDefaults.standard`.
-   [RouteEditorView.navigationSettings()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view/navigation-settings) — метод для отображения кнопки параметров маршрута и встроенного экрана настроек в SwiftUI-элементе для редактирования маршрутов. Вы можете использовать собственную тему и обработчик открытия настроек.
-   [NavigationSettingsKeys.soundDuckOtherAudio](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#navigation-settings-keys/static-let-sound-duck-other-audio), [SoundSettingsViewModel.duckOtherAudioEnabled](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#sound-settings-view-model/var-duck-other-audio-enabled) и [SoundSettingsViewModel.setDuckOtherAudioEnabled()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#sound-settings-view-model/set-duck-other-audio-enabled) — приглушение звука других приложений во время голосовых подсказок навигатора. Настройка применяется через [AudioSettings.audioFocusPolicy](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#audio-settings/var-audio-focus-policy).
-   [RouteEditorViewTheme.Icons.parameters](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view-theme) — свойство для настройки иконки кнопки параметров маршрута.
-   [NavigationSettingsViewTheme.Fonts.selectedVoiceName](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-settings-view-theme) — свойство для настройки шрифта названия выбранного голосового пакета.

### 🛠 Исправления

-   Исправлено обновление кластеризации объектов при их одновременном добавлении и удалении, изменении атрибутов и видимости. Теперь пересчёт кластеров и завершение загрузки объектов учитывают все незавершённые операции, в том числе при подключении источника к другой карте.
-   Исправлено отображение [DirectorySearchView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-search-view) в альбомной ориентации: результаты поиска отображаются в боковой панели, поле ввода запроса раскрывается на весь экран, а отступы видимой области карты обновляются при смене ориентации и фокуса.
-   Исправлены анимации раскрытия нижней панели в [RouteEditorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view), синхронизация горизонтального и вертикального списков маршрутов и размещение кнопки параметров маршрута.
-   Исправлены ошибки на экранах настроек навигации: переключение звуковых режимов и предупреждений, отображение выбранного голосового пакета, фильтры общественного транспорта и дублирование разделов транспорта. Обновлены разделители, размеры галочек и шрифты.

## 14.2.0 (2026-10-13)

### 🌟 Новые возможности

-   В SwiftUI-компонент [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view) добавлен встроенный экран настроек навигации. Для подключения используйте [NavigationViewOptions.navigationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view-options). Если параметр не задан, кнопка настроек на панели навигатора скрыта.
-   [NavigationSettingsConfiguration](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-settings-configuration), [NavigationSettingsRepository](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#navigation-settings-repository), [NavigationSettingsApplier](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/releases/ios/sdk/reference/stable/enumeration#navigation-settings-applier), [NavigationSettingsViewTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/releases/ios/sdk/reference/stable/struct#navigation-settings-view-theme), [NavigationViewSettingsSectionVisibility](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view-settings-section-visibility) — элементы для хранения, применения, темизации и настройки состава экранов с настройками навигатора.
-   Добавлены SwiftUI-экраны и модели настроек навигации: общие настройки навигации, специальные настройки для различных типов транспорта, настройки звуковых оповещений и голосовых пакетов.
-   В SwiftUI-компонент выбора маршрута [RouteEditorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view) добавлены настройки маршрута, чтобы пользователь мог менять параметры построения.

## 13.7.0 (2026-09-29)

Улучшена стабильность работы SDK и исправлены внутренние ошибки.

## 14.1.0 (2026-09-25)

### 🌟 Новые возможности

-   [ISourceFactory.createReliefSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/interface#isource-factory/create-relief-source) и [DgisSource.createReliefDgisSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/class#dgis-source/create-relief-dgis-source) — методы для создания источника 3D-рельефа из данных 2ГИС. Рельеф включается автоматически при [добавлении источника на карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#data-sources).
    
    Источник работает только в регионах, где поддерживаются данные рельефа от 2ГИС: см. список в разделе [Источник данных о 3D-рельефе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#relief-data-source).
    
-   В [IDirectoryViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/interface#idirectory-views-factory) добавлен вариант создания [DirectorySearchView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/struct#directory-search-view) с отдельной функцией обратного вызова `onObjectSuggestTap` для обработки нажатия на объектную подсказку.
    
-   [PackageInfo.description](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/struct#package-info/var-description) — локализованное развёрнутое описание пакета данных, в том числе голосовых пакетов и пакетов территорий.
    

### 🛠 Исправления

-   Исправлена работа источника рельефа: слой включается только в регионах, где поддерживаются данные рельефа от 2ГИС.
-   Улучшена потокобезопасность карты: обновление кластеризации при добавлении и удалении объектов.
-   Исправлено поведение подсказок в [DirectorySearchView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/14.1/struct#directory-search-view): текст запроса дополняется по словам, а объектные подсказки открывают объект через отдельный callback.

## 14.0.0 (2026-08-11)

### 🌟 Новые возможности

-   [MapTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-theme) и [MapAppearance](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#map-appearance) — API для выбора светлой, тёмной или стандартной темы карты.
-   [MapControllerOptions.styleFile](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options/var-style-file), [MapControllerOptions.mapAppearance](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options/var-map-appearance), [MapControllerOptions.maxFps](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options/var-max-fps) и [MapControllerOptions.powerSavingMaxFps](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options/var-power-saving-max-fps) — параметры создания карты.
-   [MapViewOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view-options) — настройки начального состояния [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-view) или [IMapUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-uiview): DPI, плотность экрана и фабрика слоя жестов.
-   [DirectorySearchView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-search-view) — SwiftUI-элемент поисковой выдачи справочника с подсказками, историей поиска, категориями, динамическими фильтрами и режимами раскрытия. Для настройки используйте [DirectorySearchViewConfiguration](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-search-view-configuration), [DirectorySearchViewExpansionState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#directory-search-view-expansion-state) и фабрики [IDirectoryViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#idirectory-views-factory) или [IDirectorySearchViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#idirectory-search-views-factory).
-   [Category](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#category), [CategoriesPage](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#categories-page) и [SearchCategoriesResult](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-categories-result) — API для работы с категориями справочника.
-   [CategorySearchQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#category-search-query-builder), [CategoryListQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#category-list-query-builder), [CategoryGetByIdsQueryBuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#category-get-by-ids-query-builder), [CategoryQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#category-query), [CategorySortType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#category-sort-type), [CategoryType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#category-type) и [CategoryGeoContext](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#category-geo-context) — типы для формирования запросов категорий.
-   [SearchManager.searchCategories()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-categories) — метод для получения категорий справочника.
-   [SearchManager.searchByIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-by-ids) и [SearchManager.searchByDirectoryObjectIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-by-directory-object-ids) — методы для batch-поиска объектов справочника по идентификаторам.
-   [WorkTimeFilter.isOpenAllDay](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#work-time-filter/is-open-all-day) и [IsOpenAllDay](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#is-open-all-day) — фильтр для поиска организаций, работающих круглосуточно.
-   [MapRenderedObjectObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-rendered-object-observer) и [MapController.renderedObjectObserver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller/var-rendered-object-observer) — API для наблюдения за взаимодействиями с отрисованными объектами карты.
-   [GestureManager.multiTouchShiftSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#gesture-manager/var-multi-touch-shift-settings) — отдельные настройки жеста сдвига карты несколькими пальцами.
-   [PublicTransportQuickFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#public-transport-quick-filter), [PublicTransportQuickFilterOptionSet](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-quick-filter-option-set), [PublicTransportRouteSearchOptions.quickFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-route-search-options/var-quick-filter) и [RouteEditorRoutesInfo.availablePublicTransportQuickFilters](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-routes-info/var-available-public-transport-quick-filters) — быстрые фильтры для маршрутов на общественном транспорте.
-   [RouteSummaryProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#route-summary-provider), [RouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#route-summary), [CarRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#car-route-summary), [MotorcycleRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#motorcycle-route-summary), [BicycleRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#bicycle-route-summary), [PedestrianRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#pedestrian-route-summary) и [ScooterRouteSummary](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#scooter-route-summary) — сводная информация о маршрутах разных типов.
-   [TripHighlightsCollector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#trip-highlights-collector), [TripHighlights](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#trip-highlights) и [NavigationManager.tripHighlightsCollector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#navigation-manager/var-trip-highlights-collector) — сбор статистики завершённой поездки.
-   [PublicTransportSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#public-transport-schedule), [PublicTransportPlatformSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-platform-schedule), [PublicTransportIntervalSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-interval-schedule) и [PublicTransportPreciseSchedule](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-precise-schedule) — расписания общественного транспорта в объектах справочника.

### ❗ Изменения, влияющие на обратную совместимость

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
-   Из [SoundCategory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#sound-category) удалено значение `humps`.

### 🛠 Исправления

-   Улучшена работа навигатора при нестабильной геопозиции: добавлены фильтрация входящих координат, учёт качества GNSS, защита от лишних перестроений маршрута и корректная обработка ручной точки старта.
-   Исправлены сценарии отображения маршрутов: баблы полосности, луч направления камеры, линия ориентации в навигаторе, дорожные события, конечный экран и скрытие линии маршрута после завершения.
-   Улучшены подсказки и озвучка в навигаторе: добавлены настройки повторного предупреждения о превышении скорости, поддержка новых типов камер и корректные приоритеты звуковых уведомлений.
-   Исправлены сценарии построения и выбора маршрутов: обработка ошибок в [RouteEditorRoutesInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-routes-info), batch-запросы маршрутов, быстрые фильтры общественного транспорта, платные дороги по расписанию и форматирование стоимости платных участков.
-   Исправлены сценарии общественного транспорта: схемы метро в транспортной выдаче, отображение метро, метротрамваев и электричек, быстрые фильтры и автоматический перепоиск при их изменении.
-   Исправлены ошибки в [DirectorySearchView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-search-view): размеры контента, ручная пагинация, отображение категорий, фильтров и подписей динамических фильтров.
-   Исправлены ошибки статусов работы организаций в справочнике, включая расписания «почти круглосуточно», ночные смены, перерывы и расписания для почти закрытых заведений.
-   Исправлены проблемы карты и рендеринга: повторное открытие карты, отображение маркеров с `visible = false`, исчезновение тайлов пробок при изменении масштаба, задержки при изменении размера маркера геопозиции и поток уничтожения динамических объектов.
-   Максимальный уровень масштабирования карты увеличен до 21.
-   Улучшены SwiftUI- и UIKit-элементы карты и навигатора: обновлены контролы пробок и парковок, indoor-контрол, дашборд навигатора, мини-карта и жесты раскрытия дашборда.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: добавлены и обновлены стили для слоя `Работа`, лёгкого метро, адаптивных светофоров, GPX-треков и пользовательских курсоров.
-   Исправлено отображение `all-tiers`\-подложки после загрузки иммерсивных дорог.
-   Добавлен стиль `UnderpassEntranceOrExit` для отображения входов и выходов из подземных переходов.

## 13.6.0 (2026-06-22)

### 🌟 Новые возможности

Добавлен класс MapController:

-   [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller) — класс для управления картой, объединяющий [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map) и [MapGestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-gesture-recognizer).
-   [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options) — структура с параметрами создания [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller).
-   [MapController.create()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller/create) — статический метод для асинхронного создания [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller) на основе [Context](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#context) и [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-controller-options).
-   [MapController.map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller/map) — свойство для получения объекта [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map) из [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller).
-   [MapController.gestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller/gesture-recognizer) — свойство для получения объекта [MapGestureRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-gesture-recognizer) из [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-controller).

### 🛠 Исправления

-   Изменено значение по умолчанию для [CameraZoomRestrictions.minZoom](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-zoom-restrictions/min-zoom) с `0` на `2`.
-   Теперь восстановление автонаклона камеры работает независимо от перелётов камеры.
-   Исправлена ошибка в [WorkStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status) для расписаний организаций, работающих почти круглосуточно.
-   Исправлена ошибка, из-за которой не работали повторные добавления и удаления дорожных событий через [RoadEventManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-manager).

## 13.5.0 (2026-05-19)

### 🌟 Новые возможности

-   [SearchQueryBuilder()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/init) — конструктор по умолчанию, который позволяет устанавливать различные параметры поиска: текст, идентификаторы рубрик, зданий или организаций.
-   [SearchQueryBuilder.setQueryText()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-query-text) — метод для задания текста поискового запроса.
-   [SearchQueryBuilder.setRubricIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-rubric-ids) — метод для задания идентификаторов рубрик в поисковом запросе.
-   [SearchQueryBuilder.setOrgId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-org-id) — метод для задания фильтра по идентификатору организации.
-   [SearchQueryBuilder.setBuildingId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-building-id) — метод для задания фильтра по идентификатору здания.
-   [SearchQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-restriction-geometry) — метод для задания строгого ограничения области поиска в виде геометрии.
-   [SearchQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-query-builder/set-territory-of-interest) — метод для задания нестрогого ограничения области поиска: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
-   [SuggestQueryBuilder.setRestrictionGeometry()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#suggest-query-builder/set-restriction-geometry) — метод для задания строгого ограничения области для поисковых подсказок в виде геометрии.
-   [SuggestQueryBuilder.setTerritoryOfInterest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#suggest-query-builder/set-territory-of-interest) — метод для задания нестрогого ограничения области для поисковых подсказок: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
-   [PackedSearchQuery.geometryRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-geometry-restriction) — свойство для получения геометрии, ограничивающей область поиска.
-   [PackedSearchQuery.territoryOfInterest](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#packed-search-query/var-territory-of-interest) — свойство для нестрогого ограничения области поиска объектов: если объект не попадает в область, он не отбрасывается, но его ранг в результатах поиска понижается.
-   [PolygonGeometry.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polygon-geometry/var-elevation) — свойство для задания высоты полигона над поверхностью.
-   [PolylineGeometry.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polyline-geometry/var-elevation) — свойство для задания высоты полилинии над поверхностью.
-   [Polyline.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polyline/var-elevation) — свойство для задания высоты полилинии над поверхностью.
-   [PolylineOptions.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#polyline-options/var-elevation) — свойство для задания высоты полилинии над поверхностью в параметрах полилинии.
-   [Polygon.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polygon/var-elevation) — свойство для задания высоты полигона над поверхностью.
-   [PolygonOptions.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#polygon-options/var-elevation) — свойство для задания высоты полигона над поверхностью в параметрах полигона.
-   [DashedPolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#dashed-polygon-options) — класс для параметров пунктирного контура полигона.
-   [Polygon.dashedPolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#polygon/var-dashed-polygon-options) — свойство для параметров пунктирного контура полигона.
-   [PolygonOptions.dashedPolygonOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#polygon-options/var-dashed-polygon-options) — свойство для настройки пунктирного контура полигона в параметрах полигона.
-   В SwiftUI-элемент [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view) добавлена возможность задавать выбранное на карте дорожное событие и отображать его через [RoadEventInfoView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-info-view).
-   [RouteEnclosingRectsOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-enclosing-rects-options) — класс для параметров получения прямоугольников, описанных вокруг упрощённой геометрии маршрута.
-   [getRouteEnclosingRects()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/function#get-route-enclosing-rects) — метод для получения набора прямоугольников вокруг упрощённой геометрии маршрута.
-   [SharedRouteData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#shared-route-data) — класс с информацией о заранее построенном маршруте и параметрах его поиска.
-   [TrafficRouter.fetchSharedRoute()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-router/fetch-shared-route) — метод для получения заранее построенного маршрута и параметров его поиска по идентификатору. Подробнее см. в примере [Готовый маршрут](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/routing#using-ready-route).

## 13.4.0 (2026-04-22)

### 🌟 Новые возможности

-   [IModernMapViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imodern-map-views-factory) — фабрика SwiftUI-элементов карты с обновлённым дизайном.
-   [IModernMapUIControlsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imodern-map-uicontrols-factory) — фабрика UIKit-элементов карты с обновлённым дизайном.
-   Дашборд в [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view) теперь поддерживает изменение состояния через распознаватель жестов.
-   Добавлено отображение ошибок в [RouteEditorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view) на основе [RouterErrorInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#router-error-info).
-   Свойство [IndoorControlModel.levelNames](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-control-model/var-level-names) теперь остаётся пустым, если на карте не отображается здание с этажными планами, даже если у здания один этаж.
-   [LocationQuality](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#location-quality) — качество определения текущего местоположения.
-   [MyLocationControlModel.locationQuality](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#my-location-control-model/var-location-quality) — свойство для получения качества определения текущего местоположения.
-   Увеличено максимальное значение угла наклона камеры [CameraPosition.tilt](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#camera-position/var-tilt) до 70.0.

### 🛠 Исправления

-   Добавлена поддержка моделей iPhone 17e и iPad Air M4 с учётом их PPI при вычислении DPI.
-   Исправлено отображение UI-элемента полной карточки объекта справочника [DirectoryObjectView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-object-view) в альбомной ориентации.
-   Исправлена ошибка, при которой свойство [LocationService.lastLocation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#location-service/var-last-location) оставалось пустым, если создать только объект [LocationService](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#location-service).
-   Скорректированы значения свойств [WorkStatus.openStatusHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-open-status-hint) и [WorkStatus.scheduleHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-schedule-hint) для заведений, работающих ночью.
-   Исправлено исчезновение тайлов пробок, полученных через источник [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-source), при изменении масштаба карты.
-   Исправлены сбои в работе [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-manager).
-   Улучшено скачивание голосовых пакетов и пакетов территорий через [Package.install()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#package/install).

## 13.3.1 (2026-03-20)

### 🌟 Новые возможности

-   Теперь вы можете создать и скачать файл ключа в Менеджере Платформы: см. [Получение ключей доступа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/start#get-api-key).
-   В манифесте ключа, передаваемого в [Container](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container), теперь необязательно наличие заполненного `restrictions/app_id`, если не планируется работа с офлайн-данными (`offlineRouting`, `offlineMap`, `offlineDirectory`). В противном случае наличие `restrictions/app_id` обязательно.
-   При передаче пустого идентификатора этажа в параметр [IndoorControlModel.activeLevelIndex](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-control-model/var-active-level-index) этажный план здания будет скрываться.
-   [Closed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#closed) — структура, представляющая статус `Закрыто` у объекта справочника с информацией о причине закрытия и времени до открытия.
-   [ClosedReason](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#closed-reason) — причины установки статуса `Закрыто` у объекта справочника.
-   [ClosingHours](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#closing-hours) — структура с информацией о нерабочих интервалах и причине закрытия объекта справочника.
-   [ClosingSoon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#closing-soon) — структура, представляющая статус `Скоро закроется` у объекта справочника с информацией о причине и времени закрытия.
-   [OpenStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#open-status) — класс, описывающий детализированный статус работы объекта справочника в данный момент (`Открыто`, `Скоро откроется`, `Скоро закроется`, `Закрыто`).
-   [Opened](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#opened) — структура, представляющая статус `Открыто` у объекта справочника с информацией о времени до закрытия.
-   [OpeningSoon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#opening-soon) — структура, представляющая статус `Скоро откроется` у объекта справочника с информацией о времени до открытия.
-   [OpeningHours.weekClosingHours](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#opening-hours/var-week-closing-hours) — свойство для получения списка нерабочих интервалов объекта справочника по каждому дню недели.
-   [OpeningHours.isOpen24x7](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#opening-hours/var-is-open24x7) — свойство для признака круглосуточной работы объекта справочника.
-   [WorkStatus.openStatus](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-open-status) — свойство с детальным статусом `Открыто` у объекта справочника.
-   [WorkStatus.openStatusHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-open-status-hint) — свойство текстовой подсказки о статусе `Открыто` у объекта справочника.
-   [WorkStatus.scheduleHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-schedule-hint) — свойство текстовой подсказки о расписании работы объекта справочника.
-   [WorkStatus.breakHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#work-status/var-break-hint) — свойство текстовой подсказки о текущем или ближайшем перерыве в работе объекта справочника.
-   [Reviews.countWithStars](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#reviews/var-count-with-stars) — свойство для общего количества оценок объекта справочника, включая отзывы без текста.

### ❗ Изменения, влияющие на обратную совместимость

-   Обновлен формат офлайн-пакетов для поддержки новых справочных данных.

### 🛠 Исправления

-   Запросы тайлов пробок через источник [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-source) теперь компонуются для оптимизации количества запросов.
-   Оптимизирована отрисовка тайлов карты, чтобы не нагружать все доступные ядра процессора.
-   Увеличен уровень масштабирования для растровых тайлов, добавляемых через источник [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#raster-tile-source), до 16.
-   Исправлена ошибка при добавлении анимированной модели [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#model-map-object), из-за которой не перезапускались анимации и не поворачивались модели к камере.
-   Исправлена работа канала готовности карты [Map.dataLoadingStateChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/var-data-loading-state-channel) в иммерсивном режиме (когда для [Map.graphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map/var-graphics-preset) установлено значение [GraphicsPreset.immersive](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#graphics-preset/immersive)).
-   Исправлено поведение значения [TextStyle.textPlacement](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#text-style/var-text-placement) в свойстве [Marker.textStyle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#marker/var-text-style): теперь при изменении значения корректно меняется положение текста относительно маркера.
-   В мини-карточке объектов [SearchResultItemView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#search-result-item-view) теперь используется корректное значение для количества отзывов ([Reviews.countWithStars](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#reviews/var-count-with-stars)) вместо общего количества отзывов.
-   Исправлены рывки и рассинхронизация отображения маркера геопозиции и линии маршрута при навигации по длительным маршрутам между регионами.
-   Исправлено отображение километров в баблах маршрутов в арабской локали.
-   Обновлены значения по умолчанию настроек [ZoomFollowSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#zoom-follow-settings) в навигаторе для корректного отображения видимого пространства на карте.
-   Исправлены UX-ошибки в [RouteEditorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view): например улучшена обработка жестов и скроллинга маршрутов в ландшафтном режиме.
-   Теперь для получения маршрутов на общественном транспорте через [PublicTransportRouteSearchOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-route-search-options) по умолчанию используется [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview).

## 13.2.0 (2026-01-22)

### 🌟 Новые возможности

-   [RouteEditorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view) — SwiftUI-элемент для отображения экрана выбора маршрута. Для настройки вы можете использовать [RouteEditorViewTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-view-theme).
-   [GestureManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#gesture-manager) и [IMapFactory.gestureManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory/var-gesture-manager) — класс для управления обработкой жестов карты.
-   [MapGestureRecognizerUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-gesture-recognizer-uiview-factory) — фабрика UIKit-элементов обработки жестов по умолчанию. Чтобы вернуть предыдущий механизм распознавания жестов карты, используйте фабрику [MapGestureUIViewFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#map-gesture-uiview-factory).
-   [TransformGestureOptionSet](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#transform-gesture-option-set) — типы жестов для управления картой.
-   [ScalingRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#scaling-recognize-settings) и [ScalingGestureSettings.recognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#scaling-gesture-settings/var-recognize-settings) — класс и свойство для управления настройками распознавания масштабирования.
-   [RotationRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#rotation-recognize-settings) и [RotationGestureSettings.recognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#rotation-gesture-settings/var-recognize-settings) — класс и свойство для управления настройками распознавания вращения.
-   [MultiTouchRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#multi-touch-recognize-settings) и [MultiTouchGestureSettings.recognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#multi-touch-gesture-settings/var-recognize-settings) — класс и свойство для управления настройками распознавания касания несколькими пальцами.
-   [TiltRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#tilt-recognize-settings) и [TiltGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#tilt-gesture-settings) — класс и свойство для управления настройками распознавания наклона.
-   [CommonGestureSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#common-gesture-settings) и [GestureManager.commonSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#gesture-manager/var-common-settings) — класс и свойство для доступа к общим настройкам жестов карты.
-   [CommonRecognizeSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#common-recognize-settings) — класс с настройками распознавания жестов карты.
-   [ScalingKinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#scaling-kinematic-settings) и [ScalingGestureSettings.kinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#scaling-gesture-settings/var-kinematic-settings) — класс и свойство для настройки кинематики масштабирования карты.
-   [RotationKinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#rotation-kinematic-settings) и [RotationGestureSettings.kinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#rotation-gesture-settings/var-kinematic-settings) — класс и свойство для настройки кинематики вращения карты.
-   [TiltKinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#tilt-kinematic-settings) и [TiltGestureSettings.kinematicSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#tilt-gesture-settings/var-kinematic-settings) — класс и свойство для настройки кинематики наклона карты.
-   [Marker.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#marker/var-suppress-on-overlap) и [MarkerOptions.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#marker-options/var-suppress-on-overlap) — свойство для управления видимостью иконки маркера при наложении объектов на карте.
-   [SimpleClusterObject.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#simple-cluster-object/var-suppress-on-overlap) и [SimpleClusterOptions.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#simple-cluster-options/var-suppress-on-overlap) — свойство для управления видимостью иконки кластерного объекта при наложении объектов на карте.
-   [RoadEventFilterData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-filter-data) — класс с данными о дорожном событии, которые используются для фильтрации.
-   [RoadEventFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#road-event-filter) и [RoadEventSource.roadEventFilter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-source/var-road-event-filter) — интерфейс фильтра отображаемых дорожных событий.
-   Добавлена возможность пересоздавать [Container](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container), чтобы освободить неиспользуемые ресурсы (например, кеш после первого создания карты).

### 🛠 Исправления

-   Исправлена ошибка построения офлайн-маршрутов между регионами.
-   Исправлена ошибка, из-за которой на карте не отображался активный бабл полосности при показе активного маршрута.
-   Исправлена ошибка при установке онлайн‑источника карты.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение баблов полосности в арабской локали.
-   Исправлены значения максимального уровня масштабирования у всех зданий и деревьев.

## 13.1.0 (2025-12-17)

### 🌟 Новые возможности

-   [Container.makeMapFactory()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container/make-map-factory) — асинхронный метод для создания фабрики [IMapFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#imap-factory).
-   [DirectoryObjectView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-object-view) — UI-элемент для отображения полной информации об объекте справочника. Для настройки вы можете использовать [DirectoryViewTheme.directoryObjectViewTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#directory-view-theme/var-directory-object-view-theme). Для переопределения внутренних UI-элементов — фабрику [IDirectoryObjectViewsFactory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#idirectory-object-views-factory).
-   [DirectoryObject.nearestParkingIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#directory-object/var-nearest-parking-ids) — свойство для получения списка ближайших парковок.
-   [DirectoryObject.nearestStations](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#directory-object/var-nearest-stations) — свойство для получения списка ближайших остановок или станций общественного транспорта.
-   [DirectoryObject.nearestPlatforms](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#directory-object/var-nearest-platforms) — свойство для получения списка ближайших остановочных платформ.
-   [NearestPlatform](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#nearest-platform) — класс с информацией о ближайшей остановочной платформе.
-   [NearestPlatformTransitionType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#nearest-platform-transition-type) — типы переходов между ближайшими остановочными платформами.
-   [NearestStation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#nearest-station) — класс с информацией о ближайшей остановке или станции общественного транспорта.
-   [LabelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#labeling-priority) — класс для управления приоритетом лейблинга (отображения подписи или иконки на карте).
-   [Marker.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#marker/var-labeling-priority), [MarkerOptions.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#marker-options/var-labeling-priority) и [SimpleClusterOptions.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#simple-cluster-options/var-labeling-priority) — свойства для управления приоритетом лейблинга маркера.
-   [TextStyle.labelingPriority](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#text-style/var-labeling-priority) — свойство для управления приоритетом лейблинга подписи маркера.
-   [MiniMapControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#mini-map-control-model) — класс модели для управления мини‑картой в навигационном UI-элементе.
-   [RouteEditorRoutesInfo.error](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-editor-routes-info/var-error) — свойство для получения детальной информации об ошибке при поиске маршрута.
-   [RouterErrorInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#router-error-info) — класс для описания ошибки при построении маршрута.
-   [RouterErrorCode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#router-error-code) — категории ошибок при построении маршрута.
-   [RouterErrorSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#router-error-source) — источники ошибок при построении маршрута.
-   Добавлен голосовой пакет с таджикским языком для навигатора.

### 🛠 Исправления

-   Исправлена утечка памяти при отображении пробок на карте.
-   Исправлены отступы, размеры и цвета для SwiftUI-элемента [RoadEventCreatorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-creator-view) и UIKit-элемента [IRoadEventCreatorUIView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#iroad-event-creator-uiview) для создания дорожных событий.
-   Из сборки удалена библиотека `CallKit`, которая использовалась для отслеживания телефонных вызовов при воспроизведении голосовых инструкций в навигаторе.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение стрелок входов в здание.
-   Добавлен слой `Route camera direction` для отображения луча направления камеры на маршруте.

## 13.0.0 (2025-10-13)

> [!NOTE]
>
> **Обновление с версии 12.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/releases/migration#from-12-to-13).

### 🌟 Новые возможности

-   [DgisSource.createImmersiveDgisSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#dgis-source) — источник иммерсивных данных.
-   [BaseCamera.changed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#base-camera) — канал для уведомлений об изменениях состояния камеры.
-   [CameraChange](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#camera-change) — класс с информацией об изменениях состояния камеры.
-   [CameraChangeReason](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#camera-change-reason) — причины изменения состояния камеры.
-   [LevelInfo.linkedLevelIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#level-info) — идентификаторы связанных этажных планов.
-   [BriefRoadEvent.trustworthy](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#brief-road-event) — флаг достоверности дорожного события.
-   [IndoorBuilding.mode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-building) и [IndoorBuilding.modeChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-building) — режим отображения зданий с этажными планами.
-   [IndoorBuilding.linkedWith()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-building) — метод для проверки связи между зданиями с этажными планами.
-   [RoadEvent.elevation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event) — высота дорожного события.
-   [BranchesInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#branches-info) и [DirectoryObject.branchesInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#directory-object) — информация о связанных организациях.
-   [FloorsInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#floors-info) и [BuildingInfo.floorsInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#building-info) — информация о количестве этажей в здании.
-   [SearchManager.search()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager) — метод для поиска объектов справочника по поисковым подсказкам [SuggestQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#suggest-query) и настройкам.
-   [SearchSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#search-settings) — настройки поиска объектов справочника.
-   [SearchHistoryKeyStrategy](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#search-history-key-strategy) и [SearchHistory.setKeyStrategy()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-history) — метод для установки политики создания ключей для элементов истории поиска.
-   [IncompleteTextHandler.searchQuery](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#incomplete-text-handler) — свойство поискового запроса.
-   [RouteCamera.mobility](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-camera) — флаг, указывающий на мобильность дорожной камеры.
-   [ObstacleInfo.objectId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#obstacle-info) — идентификатор объекта препятствия на маршруте.
-   [BicycleRouteSearchOptions.avoidUnpavedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#bicycle-route-search-options) — флаг для избегания грунтовых дорог на велосипедных маршрутах.
-   [PedestrianRouteSearchOptions.avoidUnpavedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#pedestrian-route-search-options) — флаг для избегания грунтовых дорог на пешеходных маршрутах.
-   [ScooterRouteSearchOptions.avoidUnpavedRoads](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#scooter-route-search-options) — флаг для избегания грунтовых дорог на маршрутах на самокате.
-   [DataPrefetcher](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#data-prefetcher) и [NavigationManager.dataPrefetcher](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#navigation-manager) — класс для предварительной загрузки тайлов карты на маршруте.
-   [FinishDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#finish-detector) и [NavigationManager.finishDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#navigation-manager) — класс для управления контроллером завершения маршрута.
-   [TrafficJamDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-jam-detector) и [NavigationManager.trafficJamDetector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#navigation-manager) — класс для обнаружения пробок на маршруте.
-   [MapLocationController.userControlOverMap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#map-location-controller) — флаг для применения пользовательских значений уровня масштабирования и наклона карты.
-   [CrossingType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#crossing-type) и [Route.crossingTypes](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#route) — типы переправ на маршруте.
-   [MotorcycleBriefRouteInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#motorcycle-brief-route-info) — класс с основной информацией о маршруте на мотоцикле.
-   [MotorcycleBriefRouteInfoTrafficSpeed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#motorcycle-brief-route-info-traffic-speed) — скорости движения для маршрутов на мотоцикле.
-   [MotorcycleRouteSearchOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#motorcycle-route-search-options) — класс с параметрами поиска маршрута на мотоцикле.
-   [PublicTransportInfo.routeInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-info) — описания маршрутов общественного транспорта.
-   [PublicTransportRouteInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-route-info) — класс с информацией о маршруте общественного транспорта.
-   [PublicTransportCostInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#public-transport-cost-info) — класс с информацией о стоимости проезда на общественном транспорте.
-   [RouteTollPaymentPointInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#route-toll-payment-point-info) и [Route.tollPaymentPointInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#route) — класс с информацией о пунктах оплаты проезда по платной дороге.
-   [RouteTollPaymentPointType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#route-toll-payment-point-type) — тип оплаты проезда по платной дороге.
-   [TraversalType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#traversal-type) — направление кольцевой линии общественного транспорта.
-   [Package.pause()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#package) — метод для постановки на паузу установки или обновления пакета.
-   [Package.install(InstallFallback)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#package) — метод для установки или обновления пакета с обработчиком ошибок.
-   [InstallFallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/interface#InstallFallback) — интерфейс для задания поведения при ошибках установки или обновления пакета.
-   [DefaultInstallFallback](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#default-install-fallback) — фабрика для создания стратегий обработки ошибок установки и обновления пакета.
-   [DefaultInstallFallback.noOperation()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#default-install-fallback) — метод для создания `InstallFallback`, не выполняющего операций.
-   [DefaultInstallFallback.retryOnError()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#default-install-fallback) — метод для создания `InstallFallback`, который вызывает повторную установку при ошибке загрузки пакета.
-   [VoiceManager.defaultVoice](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#voice-manager) — свойство для получения голосового пакета на основании списка локалей.
-   Добавлена возможность создавать дорожные события в [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view) с помощью [RoadEventCreatorView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#road-event-creator-view) в SwiftUI-элементе дашборда навигатора.

### ❗ Изменения, влияющие на обратную совместимость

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
    

### 🛠 Исправления

-   Исправлена ошибка, из-за которой падало приложение при работе [SearchManager.createSmartManager()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager), если не было скачанных территорий.
    
-   Добавлена поддержка моделей iPhone 17, iPhone 17 Pro, iPhone 17 Pro Max и iPhone Air с учётом их PPI при вычислении DPI.
    
-   Исправлена ошибка в истории поиска при многократном добавлении одного и того же элемента.
    
-   Исправлена проблема, из-за которой новые поисковые запросы не сохранялись в истории при достижении установленного лимита.
    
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
-   Исправлена вёрстка всех SwiftUI-элементов в [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view).
    
-   Исправлен возврат к слежению за позицией и уровнем масштабирования в [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#navigation-view). Теперь камера и режим слежения восстанавливаются корректно при выходе из обзора маршрута.
    

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлены ошибки отображения пользовательских и иммерсивных объектов.
-   Обновлены все слои групп `Roads` для отображения иммерсивных дорог в основном режиме карты.
-   Добавлена группа `Traffic v13.0.0` для отображения новых цветов тайлов с пробками.
-   Добавлена группа `Car route line v13.0.0` для отображения автомобильных маршрутов на иммерсивных дорогах.
