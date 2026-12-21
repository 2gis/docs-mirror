# Предыдущие релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/previous

> [!WARNING]
>
> **предупреждение**
>
> Прекращена поддержка версий SDK, описанных ниже. Используйте [версию 13.0.0 и выше](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/latest). Cм. инструкции по [миграции с предыдущих версий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration).

## 12.10.0 (2025-12-19)

### 🌟 Новые возможности

-   [Marker.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker/var-suppress-on-overlap) и [MarkerOptions.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.marker-options/val-suppress-on-overlap) — свойство для управления видимостью иконки маркера при наложении объектов на карте.
-   [SimpleClusterObject.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.simple-cluster-object/var-suppress-on-overlap) и [SimpleClusterOptions.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.simple-cluster-options/val-suppress-on-overlap) — свойство для управления видимостью иконки кластерного объекта при наложении объектов на карте.

### 🛠 Исправления

-   Исправлена ошибка построения офлайн-маршрутов между регионами.

## 12.9.0 (2025-10-22)

### 🌟 Новые возможности

-   [StorageOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.storage-options) — класс параметров хранилища офлайн-данных. Передаётся в [DGis](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis) для указания пути к корневому каталогу основного хранилища загрузок.

## 12.8.1 (2025-08-26)

### 🌟 Новые возможности

-   Теперь SDK поддерживает использование [Dynamic Feature Delivery](https://developer.android.com/guide/playcore/feature-delivery). **Важно**: если вы используете стандартный способ [инициализации SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#initialize) (добавляете файл с ключом доступа в `assets` приложения), ключ должен находиться в `assets` модуля `feature`.

### 🛠 Исправления

-   Исправлены проблемы с загрузкой нативной библиотеки (формат `.so`), которые приводили к ошибке `UnsatisfiedLinkError` в некоторых сессиях.

## 12.8.0 (2025-08-14)

### 🌟 Новые возможности

-   Добавлена поддержка армянского языка на карте, в справочнике и при построении маршрутов. Также добавлены голосовые пакеты уведомлений на армянском языке.
-   В [TrafficRouter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-router) добавлена возможность задавать тип поисковика маршрутов (онлайн, офлайн или гибрид) с помощью [RouterType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.routing.router-type).
-   В [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager) и [RouteEditor](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-editor) добавлена возможность указывать поисковик маршрутов ([TrafficRouter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-router)).

### 🛠 Исправления

-   Добавлена опция линковщика для установки размера страницы памяти 16 КБ при сборке библиотеки.
-   Данные о пробках через источник [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.traffic-source) теперь не запрашиваются и не обновляются в фоновом режиме приложения.
-   Исправлена утечка памяти в [SearchLayout](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-layout), которая происходила при смене конфигурации устройства.

## 12.7.2 (2025-06-20)

### 🌟 Новые возможности

-   [DirectoryObject.platformIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-platform-ids) — информация об идентификаторах платформ общественного транспорта в объекте справочника.
-   [EntranceInfo.entranceNumber](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.entrance-info/val-entrance-number) — номер входа на станцию общественного транспорта.

### 🛠 Исправления

-   [DirectoryObject.routeInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-route-infos) теперь возвращает корректную информацию о маршрутах, проходящих через определённую платформу общественного транспорта.
-   [DirectoryObject.entrances](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-entrances) теперь возвращает корректную информацию о входах в метро.

## 12.7.0 (2025-06-03)

### 🌟 Новые возможности

-   [DirectoryObject.routeInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-route-infos) — информация о маршрутах общественного транспорта в объекте справочника.
-   [ItemMarkerInfo.tradeLicense](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.item-marker-info/val-trade-license) — информация о торговой лицензии организации в маркере.
-   [SearchResult.nearbyRequested](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-result/val-nearby-requested) — признак в результатах поиска, что при поиске были запрошены объекты поблизости.
-   [TrafficRoute.routeTollPaymentInfos](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-route/val-route-toll-payment-infos) — информация о стоимости проезда по платным участкам маршрута.
-   [RoadMacroGraph](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/ru.dgis.sdk.routing.RoadMacroGraph) — пакет глобального дорожного графа будет удалён в следующих версиях. Вы можете строить маршруты между регионами на основе скачанных [офлайн-данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#offline-mode).

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: в навигаторе исправлено отображение иммерсивных дорог и тумана.

## 12.6.3 (2025-05-13)

### 🛠 Исправления

-   Оптимизирована работа [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.traffic-source):
    
    -   Тайлы с пробками запрашиваются при изменении масштаба карты и по таймеру.
    -   Уровень пробок в баллах обновляется при смене региона и по таймеру.
-   Улучшена производительность карты при добавлении полигонов с большим количеством вершин через [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager).
    

## 12.6.2 (2025-04-23)

### 🛠 Исправления

-   Исправлено отображение динамических объектов, добавленных через [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager), на некоторых устройствах Huawei.

## 12.6.0 (2025-04-17)

### 🌟 Новые возможности

-   В источник геопозиции [DefaultLocationSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.default-location-source) добавлена возможность настроить использование сервиса [Radar API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/radar/overview) для геопозиционирования устройства по точкам доступа Wi-Fi и сотовым вышкам. Настроить использование Radar API можно через [RadarApiSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.radar.radar-api-settings). Подробнее см. в разделе [Использование Radar API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#radar-api).
-   [TextStyle.suppressOnOverlap](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.text-style/val-suppress-on-overlap) — опция для скрытия текста подписи маркера при пересечении с другими объектами.

### 🛠 Исправления

-   Исправлено обновление генерализации при изменении атрибутов объектов, добавленных через метод [MapObjectManager.withGeneralization()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/with-generalization).
-   Исправлена ошибка, при которой приложение падало при логировании сетевых запросов.

## 12.5.0 (2025-03-25)

### 🌟 Новые возможности

-   [SearchQueryBuilder.setLocale()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-locale) — метод для задания локали, в которой выполняется поисковый запрос.
-   [DirectoryObject.group](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-group) — объединение объектов разного типа в одной карточке. Например, карточка здания суда содержит информацию о здании как геообъекте и о суде как организации в здании.
-   [SearchQueryWithInfo.rubrics](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-with-info/val-rubrics) — список рубрик, по которым производится запрос.
-   [PackedSearchQuery.locale](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.packed-search-query/val-locale) — локаль для поискового запроса.

### 🛠 Исправления

-   Исправлена ошибка, при которой маркер местоположения, добавленный через [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object-source), исчезал при первом перелёте камеры.
-   Исправлено отображение информации о маршруте на карте при направлении текста справа налево (RTL) для источника данных [RouteEditorSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.route-editor-source).
-   Изменены настройки кеширования данных из источника на маршруте. Теперь данные кешируются на расстоянии 4000 метров впереди от текущей позиции на маршруте вместо 20000.

### 🗺 Изменения в стилях карты

-   Повторно выгрузите стили: исправлено отображение информации о маршруте на карте при направлении текста справа налево.

## 12.4.3 (2025-02-19)

### 🌟 Новые возможности

-   [Projection.distanceOnMap()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.projection/distance-on-map) — метод для вычисления расстояния между точками на карте, которые соответствуют указанным точкам на экране.
-   [Projection.distanceOnScreen()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.projection/distance-on-screen) — метод для вычисления расстояния между точками на экране, которые соответствуют указанным точкам на карте.

### 🛠 Исправления

-   Исправлено отображение окружности на карте при добавлении объекта [Circle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.circle) в [MapObjectManager.withClustering](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/with-generalization) и [MapObjectManager.withGeneralization](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/with-generalization).

## 12.4.0 (2025-01-30)

### 🌟 Новые возможности

-   [SpeechRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.directory.speech-recognizer) и [DefaultSpeechRecognizer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.default-speech-recognizer) — возможность запускать распознавание речи и обрабатывать результаты через функции обратного вызова.
-   [Map.sublayerAttributes](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/sublayer-attributes) — возможность переопределения атрибутов конкретного слоя карты.
-   [SearchHistory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-history) — класс для работы с историей поисковых запросов: чтения, добавления и удаления записей с информацией о результате работы поиска и поисковых подсказках.
-   [SearchQueryBuilder.fromOrgId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/from-org-id) — метод для формирования поискового запроса по идентификатору организации.
-   [SearchQueryBuilder.fromBuildingId()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/from-building-id) — метод для формирования поискового запроса по идентификатору здания.
-   [SearchQueryBuilder.fromGeoPoint()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/from-geo-point) — метод для формирования поискового запроса c центром области поиска.
-   [SearchQueryBuilder.setGeoPoint()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-geo-point) и [SearchQueryBuilder.setRadius()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-query-builder/set-radius) — методы для установки центра области поиска и радиуса при формировании поискового запроса.
-   [DirectoryObject.orgInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.directory-object/val-org-info) — информация об организации в объекте справочника.
-   [MyLocationMapObject.setModelData()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object) — метод для установки 3D-модели маркера геопозиции.
-   [BaseCamera.viewPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.base-camera/var-view-point) — возможность изменения точки обзора камеры относительно размера области видимости карты.
-   [AnimationSettings.animationName](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.animation-settings/var-animation-name) — возможность переключения анимации 3D-модели по названию.
-   Добавлена инструкция по работе с UI-элементами через [Android Compose](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose).
-   Добавлена инструкция по [управлению стилями карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map_styles).

### 🛠 Исправления

-   Теперь положение 3D-модели совпадает с направлением камеры, если значение угла поворота не задано в [ModelMapObject.mapDirection](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-map-object/var-map-direction).
-   Исправлена некорректная установка атрибутов для генерализуемых объектов, добавленных на карту через [MapObjectManager.withClustering](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-object-manager/with-generalization). Теперь изменение атрибутов объектов на определённом zoom-уровне распространяется на все уровни.
-   Исправлена работа атрибута для управления видимостью объекта на карте [SimpleMapObject.isVisible](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.simple-map-object) при генерализации и кластеризации объектов.

### 🗺 Изменения в стилях карты

-   Исправлен приоритет обработки нажатий между маркером геопозиции и зданиями на карте.

## 12.3.0 (2024-12-18)

### 🌟 Новые возможности

-   [ModelMapObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.map.model-map-object) и [ModelMapObjectOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.map.model-map-object-options) — классы для создания и настройки динамических объектов с 3D-моделями. Вы можете добавить данные объекты на карту с помощью [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.map.map-object-manager).
-   [ModelData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.map.model-data) и методы [createModelData(context, loader)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/method#ru.dgis.sdk.map.create-model-data-context-loader-), [createModelData(context, data)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/method#ru.dgis.sdk.map.create-model-data-context-data-), [modelDataFromAsset(context, assetName)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/method#ru.dgis.sdk.map.model-data-from-asset-context-asset-name-) — возможность загрузки пользовательских 3D-моделей.
-   Теперь при добавлении [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.map.traffic-source) на карту тайлы с пробками запрашиваются на основе области видимости экрана независимо от обновления конфигурационного файла SDK.
-   [DirectoryObject.rubricIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.directory.directory-object) — идентификаторы рубрик в объекте справочника.
-   Добавлена возможность отслеживать изменения в стабильной ([AndroidAutoMapSession.onStableAreaChanged](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.androidauto.android-auto-map-session)) и видимой ([AndroidAutoMapSession.onVisibleAreaChanged](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.androidauto.android-auto-map-session)) области карты в Android Auto.
-   [FreeRoamSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.navigation.free-roam-selector) и [NavigationManager.freeRoamSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.navigation.navigation-manager) — возможность включения и выключения перевода навигатора в режим `FreeRoam` при слишком долгом перестроении маршрута.
-   [RouteRebuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.navigation.route-rebuilder) и [NavigationManager.routeRebuilder](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.navigation.navigation-manager) — возможность включения и выключения поиска нового маршрута при сходе с текущего маршрута.
-   [TrafficRouter.requestRoute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.routing.traffic-router) — возможность поиска маршрута по ранее сериализованным параметрам.

### 🛠 Исправления

-   Исправлено дублирование числа филиалов для категорий организаций в [Suggest.subtitle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.directory.suggest).
-   Исправлена ошибка получения координат объекта при обработке клика на [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.3/class#ru.dgis.sdk.map.marker), добавленный на карту перед первичной загрузкой карты.
-   Исправлено отображение 3D-модели маркера геопозиции навигатора для всех типов маршрута, кроме пешеходного. Для пешеходного маршрута отображается обычная модель маркера геопозиции.
-   Обновлена конфигурация навигатора для улучшения работы при плохом сигнале GPS.

### 🗺 Изменения в стилях карты

-   Добавлен слой для отображения динамических 3D-моделей.

## 12.2.1 (2024-12-03)

### 🛠 Исправления

-   Исправлены ошибки, которые приводили к снижению производительности при отображении большого количества объектов на карте.

## 12.2.0 (2024-11-15)

### 🌟 Новые возможности

-   [AnimationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.animation-settings) — класс для настройки анимаций объектов карты. Применяется для объектов с типами слоя `3D model` и `Directional model`.
-   [MyLocationMapObject.animationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.my-location-map-object) — возможность настройки анимаций для маркера геопозиции, если в качестве модели в стилях загружена анимированная модель.
-   [MyLocationMapObject.objectAttributes](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.my-location-map-object) — возможность настройки атрибутов стилей для маркера геопозиции. Возможные значения атрибутов можно увидеть в стилях для соответствующего слоя.
-   [RoadEventMapObject.animationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.road-event-map-object) — возможность настройки анимаций для дорожных событий, если в качестве модели в стилях загружена анимированная модель.
-   [RoadEvent.id](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.road-events.road-event) — идентификатор дорожного события.
-   [ParkingControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.parking-control-model) — модель для удобного переключения видимости парковок на карте.
-   [ItemMarkerInfo.rubricIds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.directory.item-marker-info) — идентификаторы рубрик, к которым относится объект маркера.
-   [TextHorizontalAlignment](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/enumeration#ru.dgis.sdk.map.text-horizontal-alignment) — настройка для выравнивания надписи по горизонтали в [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.marker) через [TextStyle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.text-style).
-   [RouteMapObjectsProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.navigation.route-map-objects-provider) и [NavigationManager.routeMapObjectsProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.navigation.navigation-manager) — класс для получения объектов маршрута на карте.
-   [RouteMapObject.roadEventObjects](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.route-map-object) — дорожные события на карте для соответствующего маршрута.
-   [MyLocationMapObjectSourceProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.navigation.my-location-map-object-source-provider) и [NavigationManager.myLocationMapObjectSourceProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.navigation.navigation-manager) — класс для получения источника маркера геопозиции в навигаторе.

### 🛠 Исправления

-   Исправлен ряд ошибок для корректного отображения карты в Android Auto.
-   Доработан механизм получения названия объекта маркера [ItemMarkerInfo.title](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.directory.item-marker-info). Теперь учитывается, что маркер может быть без названия.
-   Исправлена потенциальная проблема при инициализации карты, когда стиль устанавливался раньше, чем завершался процесс инициализации.
-   Исправлено потенциальное зависание в [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.map-object-manager) при частом добавлении и удалении объектов через метод [MapObjectManager.removeAndAddObjects](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.2/class#ru.dgis.sdk.map.map-object-manager/remove-and-add-objects).
-   Исправлена ошибка, при которой для некоторых регионов не работало отображение дорожных событий на карте.
-   Исправлено отображение стрелок маршрута относительно иммерсивных дорог реальной ширины в режиме навигатора.
-   Исправлена потенциальная проблема, при которой не отображались баблы полосности на маршруте в режиме навигатора.

### 🗺 Изменения в стилях карты

-   Исправлены ошибки в стилях при отображении маркера геопозиции в режиме навигатора с иммерсивными дорогами реальной ширины.
-   Исправлены ошибки в стилях при отображении этажных планов зданий.

## 12.1.0 (2024-09-24)

### 🌟 Новые возможности

-   [ItemMarkerInfo.title](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.1/class#ru.dgis.sdk.directory.item-marker-info) — название объекта маркера.
-   [AndroidAutoMapSession.onSurfaceAvailable()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.1/class#ru.dgis.sdk.androidauto.android-auto-map-session/on-surface-available) и [AndroidAutoMapSession.onSurfaceDestroyed()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.1/class#ru.dgis.sdk.androidauto.android-auto-map-session/on-surface-destroyed) — методы для предоставления пользовательского объекта `Surface` в Android Auto для отрисовки дополнительного контента.
-   Отображение копирайта в Android Auto.
-   [DirectoryObject.chargingStation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.1/class#ru.dgis.sdk.directory.directory-object) — информация о станциях зарядки электромобилей в объекте справочника.

### 🛠 Исправления

-   [DgisSource.createDgisSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.1/class#ru.dgis.sdk.map.dgis-source/create-dgis-source) теперь возвращает гибридный источник тайлов карты по умолчанию в полной (**Full**) версии SDK.
-   Различные улучшения работы иммерсивных дорог реальной ширины в режиме навигатора.

### 🗺 Изменения в стилях карты

-   Исправлены ошибки в стилях при отображении иммерсивных дорог реальной ширины.
-   Исправлено отображение тумана при различных углах наклона карты.

## 12.0.0 (2024-08-19)

> [!NOTE]
>
> **Обновление с версии 10.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-10-to-12).

### 🌟 Новые возможности

-   Иммерсивные дороги реальной ширины отображаются в режиме навигации, если:
    
    -   В поле [Map.graphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.map/var-graphics-preset) установлено значение `IMMERSIVE`.
    -   `HttpCache` включен с помощью [HttpOptions.useCache](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.platform.http-options/val-use-cache).
    
    На момент релиза дороги реальной ширины доступны только в некоторых крупных городах России.
    
-   Отображение тумана для отсечения отдалённых объектов карты при наклоне камеры.
    
-   Пакет `ru.dgis.sdk.androidauto` для интегрирования SDK в Android Auto.
    
-   [BaseCamera.viewportRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.base-camera/var-viewport-restriction) — свойство для установки области видимости камеры.
    
-   [MapOptions.graphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.map-options/var-graphics-preset) — свойство для установки графического режима через [GraphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.map.graphics-preset) при инициализации карты.
    
-   [Map.graphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.map/var-graphics-preset) — свойство для установки графического режима через [GraphicsPreset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.map.graphics-preset) для созданной карты.
    
-   [Map.graphicsPresetHint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.map/val-graphics-preset-hint) — свойство для получения рекомендуемого графического режима для данного устройства.
    
-   Добавлена возможность наклона карты до 70 градусов, начиная с уровня масштабирования карты 18.
    
-   [RasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.raster-url-template) — возможность задания шаблона URL для запроса растровых тайлов. Может иметь два значения: [DefaultRasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.default-raster-url-template) для общего шаблона и [WmsRasterUrlTemplate](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.wms-raster-url-template) для растровых тайлов стандарта WMS.
    
-   [MapLocationController.mapToNorthOrientation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.navigation.map-location-controller) — свойство для включения принудительной ориентации карты на север.
    
-   [RouteCamera.maxSpeedLimit](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.routing.route-camera/val-max-speed-limit) — свойство для установки скорости в м/с, превышение которой фиксируется камерой.
    
-   [NavigationFollowController.cameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.navigation.navigation-follow-controller/var-camera-behaviour) — режим слежения камеры за маркером геопозиции в навигаторе.
    
-   При отображении дорожных событий и данных о пробках на маршруте теперь учитывается высота рельефа.
    
-   Если текущая позиция на маршруте находится на расстоянии более 500 метров от следующего манёвра, произносится фраза «Двигайтесь прямо».
    
-   Добавлена поддержка звуковых инструкций для велосипедных и самокатных перекрёстков.
    
-   [RouterType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.routing.router-type) — возможность установки типа поисковика в [AlternativeRoutesProviderSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.navigation.alternative-routes-provider-settings) для поиска альтернативных маршрутов.
    
-   `toRoutePoint` в методе [MillisecondsRouteAttribute.calculateDuration()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.routing.milliseconds-route-attribute/calculate-duration) — параметр для вычисления длительности движения по участку маршрута до конкретной точки.
    
-   [TerritoryManager.findByPoint()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.update.territory-manager/find-by-point) и [TerritoryManager.findByRect()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.update.territory-manager/find-by-rect) — методы для фильтрации офлайн-регионов, доступных для скачивания, по `GeoPoint` и `GeoRect`.
    

### ❗ Изменения, влияющие на обратную совместимость

-   `KeySource`, `KeyFromAsset`, `KeyFromFile` и `KeyFromString` перенесены в `ru.dgis.sdk.platform`.
-   `VendorConfig`, `VendorConfigFromAsset`, `VendorConfigFromFile` и `VendorConfigFromString` перенесены в `ru.dgis.sdk.platform`.
-   `LogOptions`, `LogLevel`, `LogMessage` и `LogSink` перенесены в `ru.dgis.sdk.platform`.
-   `HttpOptions`, `Certificate`, `CertificateFromAsset`, `CertificateFromFile`, `SystemCertificate` и `HttpProxyOptions` перенесены в `ru.dgis.sdk.platform`.
-   Удалены `MyLocationController` и `MapLocationController.myLocationIndicatorController`. Для настройки источника маркера геопозиции используйте [MyLocationControllerSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.my-location-controller-settings). В [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.navigation.navigation-view) теперь не происходит подмена источника геопозиции.
-   Добавлено значение `GEO_POSITION` в [EventsProcessingSettings.rotationCenter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.events-processing-settings) и [EventsProcessingSettings.scalingCenter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.events-processing-settings) для установки режима работы жеста относительно геопозиции. Для задания позиции, относительно которой будет работать жест, используйте метод [GestureManager.setTargetGeoPoint()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.gesture-manager/set-target-geo-point).
-   Перенесён [Meter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.meter) из модуля `ru.dgis.sdk.map` в `ru.dgis.sdk`.
-   Удалено значение `CameraState.FOLLOW_POSITION`. Вместо него используйте значение [Camera.behaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.camera-behaviour).
-   Добавлены значения для [SuggestedType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.directory.suggested-type), [SuggestorType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.directory.suggestor-type) и [ObjectType](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.directory.object-type) и теперь соответствуют результатам Places API.
-   Удалён метод `createRasterTileDataSource()`. Добавлен новый источник [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.map.raster-tile-source) с возможностью задания прозрачности растровых тайлов.
-   Удалён `AudioVolume`. Теперь вы можете задавать громкость инструкций от 0 до 100 через [AudioSettings.volume](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/class#ru.dgis.sdk.platform.audio-settings/var-volume).
-   [RouteMapObjectDisplayFlag.IMMERSIVE\_ROUTE\_PARTS](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/12.0/enumeration#ru.dgis.sdk.map.route-map-object-display-flag/immersive-route-parts) — флаг для использования иммерсивной геометрии для отрезков маршрута.

### 🛠 Исправления

-   Оптимизировано кеширование дорожных событий при отображении на карте.
-   Исправлены артефакты при повороте экрана при включении `Vulkan`.
-   Исправлена ошибка, при которой варианты проезда не отображались, если среди маршрутов на общественном транспорте предлагался нерабочий вариант.
-   Исправлен учёт пройденного расстояния вдоль альтернативного маршрута.
-   Доработано отображение остановок на маршруте на общественном транспорте.
-   Доработано стирание маршрута при достижении финишной точки маршрута.
-   Исправлено отображение активного маршрута при плохом сигнале GPS.
-   Не озвучиваются голосовые инструкции во время навигации при плохом сигнале GPS.
-   Не озвучивается расстояние до следующей камеры, если оно меньше 150 метров.
-   Не озвучиваются голосовые инструкции при старте навигации.
-   Не озвучивается расстояние до камер контроля перекрёстка, полосы общественного транспорта и разметки.
-   Инструкция навигации «До конца маршрута осталось» не озвучивается, если впереди по маршруту есть другие инструкции.
-   Не озвучиваются пешеходные препятствия и подтипы дорог для непешеходных маршрутов.

### 🗺 Изменения в стилях карты

-   Добавлены слои с иммерсивными дорогами реальной ширины.
-   Доработаны различные слои, чтобы они корректно отображались при наличии иммерсивных дорог реальной ширины на карте.
-   Обновлены дизайны маркера геопозиции в обычном режиме и в режиме навигации. Также отображение маркера в дневной и ночной темах приведены к одному виду.
-   Добавлена поддержка новой ветки Московского метро МЦД-4А (литера А).
-   Исправлены стили веток Московского метро МЦД-3, МЦД-4, МЦД-4А и МЦД-5.
-   Добавлены подписи остановок на маршруте общественного транспорта.
-   Добавлены подписи остановок при просмотре полного маршрута выбранного общественного транспорта.

## 10.8.0 (2024-11-02)

### 🛠 Исправления

-   Исправлено потенциальное зависание в [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.8/class#ru.dgis.sdk.map.map-object-manager) при частом добавлении и удалении объектов через метод [MapObjectManager.removeAndAddObjects](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.8/class#ru.dgis.sdk.map.map-object-manager/remove-and-add-objects).
-   Исправлена ошибка, при которой приложение падало при логировании сетевых запросов.
-   Исправлена ошибка, при которой для некоторых регионов не работало отображение дорожных событий на карте.

## 10.7.0 (2024-08-13)

### 🌟 Новые возможности

-   [CustomDashboardButton](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.7/class#ru.dgis.sdk.navigation.custom-dashboard-button) и [DashboardButtonAbsent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.7/class#ru.dgis.sdk.navigation.dashboard-button-absent) для настройки кнопки добавления дорожных событий в дашборде навигатора.

## 10.6.0 (2024-08-07)

### 🌟 Новые возможности

-   [PackageInfo.finalSizeOnDisk](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.6/class#ru.dgis.sdk.update.package-info/val-final-size-on-disk) — размер места на диске, которое территория занимает после установки, в байтах.
-   [PackageInfo.currentSizeOnDisk](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.6/class#ru.dgis.sdk.update.package-info/val-current-size-on-disk) — размер места на диске, которое занимают установленные файлы территории на данный момент, в байтах.

### 🛠 Исправления

-   Исправлено обновление позиции в дереве кластеризации через [MapObjectManager.withClustering](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.6/class#ru.dgis.sdk.map.map-object-manager) при изменении позиции маркера.
-   Обновлён дизайн копирайта снимка карты, полученного методом [MapView.takeSnapshot](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.6/class#ru.dgis.sdk.map.map-view/take-snapshot).
-   В [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.6/class#ru.dgis.sdk.navigation.navigation-view) UI-элемент спидометра теперь отображается при навигации по велосипедным маршрутам.
-   В [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.6/class#ru.dgis.sdk.navigation.navigation-view) UI-элемент слежения за позицией теперь не скрывается при пешей навигации.

## 10.5.0 (2024-06-05)

### 🌟 Новые возможности

-   В настройках ключа можно задавать каскадный `appId`. Благодаря этой настройке вы можете привязать ключ не к конкретному приложению, а к группе приложений с одинаковой шаблонной частью в идентификаторе.
-   Обновлён дизайн копирайта.
-   Добавлен [TiltSettings.maxParallelsDeviationDeg](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.5/class#ru.dgis.sdk.map.tilt-settings) для настройки жеста наклона карты.

### 🛠 Исправления

-   Исправлена работа канала [MapView.fpsChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.5/class#ru.dgis.sdk.map.map-view).
-   При отображении маркеров с помощью [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.5/class#ru.dgis.sdk.map.marker) текстовые подписи не перекрывают друг друга.
-   Исправлено отображение маркера геопозиции, когда перестают поступать данные от датчика направления.

## 10.4.0 (2024-05-20)

### 🌟 Новые возможности

-   Добавлен [DGis.initialize](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.dgis) с параметром для переопределения аудиодрайвера для воспроизведения звуков SDK. Добавлен интерфейс [AudioDriver](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/interface#ru.dgis.sdk.platform.audio-driver) для задания платформенной реализации аудиодрайвера.
-   [ZoomFollowSettings.speedRangeToStyleZoomFreeRoamSequence](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.navigation.zoom-follow-settings) стал сеттером.

### 🛠 Исправления

-   Исправлена ошибка, при которой изменение этажа через [IndoorBuilding.activeLevelIndex](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.map.indoor-building) не влияло на отображение [IndoorControl](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.map.indoor-control).
-   Исправлена обработка жестов, когда карта работает в фоновом режиме.
-   В [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.navigation.navigation-view) источник геопозиции заменяется на источник с контроллером навигатора только при старте навигации.

### ❗ Изменения, влияющие на обратную совместимость

-   В объект карты [Map](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.map.map) теперь можно добавить только один источник текущего местоположения [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.4/class#ru.dgis.sdk.map.my-location-map-object-source).

## 10.3.0 (2024-05-06)

### 🌟 Новые возможности

-   Теперь информация о пробках в регионах обновляется независимо от обновления конфигурационного файла SDK.
-   Теперь при zoom-уровне выше 2 карту нельзя сдвинуть для отображения пустых полос сверху и снизу.
-   Добавлен голосовой пакет с арабским языком для навигатора.

### 🛠 Исправления

-   Исправлена работа кластеризации через [MapObjectManager.withClustering](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.3/class#ru.dgis.sdk.map.map-object-manager). Теперь иерархия кластеров перестраивается, если позиция одного из маркеров изменилась через [Marker.position](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.3/class#ru.dgis.sdk.map.marker).
-   Исправлена некорректная обработка тапа в [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.3/class#ru.dgis.sdk.map.marker) с Lottie-анимацией.
-   [Map.dataLoadingStateChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.3/class#ru.dgis.sdk.map.map) больше не зависает в состоянии `loading` при режиме слежения за геопозицией.
-   Исправлена ошибка, при которой `sources.jar` в релизном пакете генерировался пустым.
-   Исправлено отображение дашборда в [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.3/class#ru.dgis.sdk.navigation.navigation-view) в режиме `FreeRoam`.

## 10.2.0 (2024-03-07)

### 🌟 Новые возможности

-   Опции [CircleOptions.dashedStrokeOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.2/class#ru.dgis.sdk.map.circle-options) и [Circle.dashedStrokeOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.2/class#ru.dgis.sdk.map.circle) для создания пунктирной окружности или добавления пунктира для уже созданной окружности.
-   Метод [RoadEventSource.setHighlighted](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.2/class#ru.dgis.sdk.map.road-event-source) для выделения дорожных событий с идентификаторами из [RoadEventMapObject.id](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.2/class#ru.dgis.sdk.map.road-event-map-object).
-   Функция [calculateClosestPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.2/method#ru.dgis.sdk.routing.calculate-closest-point-route-geometry-point-) для получения ближайшей точки на маршруте относительно переданной точки.

### 🛠 Исправления

-   Исправлена ошибка в работе `layedId`, который задается в [MapObjectManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.2/class#ru.dgis.sdk.map.map-object-manager): теперь он влияет на отображение кластеризованных маркеров.

### 🗺 Изменения в стилях карты

-   Для корректной работы пунктирных окружностей нужно заново выгрузить стили.

## 10.1.0 (2024-01-16)

### 🌟 Новые возможности

-   Добавлена структура [DirectoryObject.buildingInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.1/class#ru.dgis.sdk.directory.directory-object) со справочной информацией о здании: `buildingName`, `purposeName`, `purposeCode` и `buildingLevels`. [DirectoryObject.buildingLevels](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.1/class#ru.dgis.sdk.directory.directory-object) помечено `deprecated` и будет удалено в будущих мажорных релизах.
-   Добавлен [DirectoryObject.address.fiasCode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.1/class#ru.dgis.sdk.directory.directory-object) — ФИАС-код объекта справочника.
-   В [DirectoryObject.address.components](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.1/class#ru.dgis.sdk.directory.directory-object) в структурах [AddressComponent.streetAddress](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.1/class#ru.dgis.sdk.directory.address-component) и [AddressComponent.number](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.1/class#ru.dgis.sdk.directory.address-component) добавлено поле `fiasCode` — ФИАС-код улицы.

## 10.0.0 (2023-12-29)

> [!NOTE]
>
> **Обновление с версии 7.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-7-to-10).

### 🌟 Новые возможности

-   Поддержан Vulkan. Если Vulkan недоступен на девайсе, то используется OpenGL версии 3. По умолчанию включен OpenGL, так как поддержка Vulkan находится в процессе доработки и является экспериментальной фичей.
-   Иммерсивные деревья на карте отображаются по умолчанию.
-   Поддержана новая модель для отображения маркера текущего местоположения. Если необходимо переопределить иконку текущего местоположения, нужно передать [MyLocationMapObjectMarkerType.SVG\_ICON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.map.my-location-map-object-marker-type) в конструктор [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.my-location-map-object-source), а в стилях отредактировать соответствующий слой.
-   Добавлен метод [BaseCamera.changePosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.base-camera) для изменения только части параметров позиции камеры. Метод принимает новую структуру [CameraPositionChange](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.camera-position-change).
-   Добавлен метод [Camera.move](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.camera) для запуска анимированного перемещения карты с возможностью сброса слежения за наклоном.
-   Добавлен параметр `styleZoomToTiltRelation` для функций [calcPosition](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/method#ru.dgis.sdk.map.calc-position-camera-geometry-style-zoom-to-tilt-relation-screen-area-tilt-bearing-size-) и [zoomOutToFit](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/method#ru.dgis.sdk.map.zoom-out-to-fit-camera-geometry-style-zoom-to-tilt-relation-size-): функция зависимости угла наклона камеры от стилевого zoom-уровня.
-   Добавлена новая функция [createDefaultStyleZoomToTiltRelation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/method#ru.dgis.sdk.map.create-default-style-zoom-to-tilt-relation--) для получения зависимости угла наклона камеры от стилевого zoom-уровня для стандартного контроллера слежения за наклоном.
-   Добавлен enum [BearingSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.map.bearing-source) — источник направления.
-   В [DGis.initialize](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.DGis) добавлена возможность переопределения сетевого клиента с помощью интерфейса [HttpClient](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/interface#ru.dgis.sdk.platform.http-client).
-   Добавлены [MarkerOptions.iconAnimationMode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.marker-options) и [Marker.iconAnimationMode](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.marker) для возможности задания режима анимации в маркерах. Режим может быть обычным или зацикленным.
-   Добавлены [SearchResult.actionWidgets](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.directory.search-result) и [SearchResult.mainWidgets](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.directory.search-result) для динамической фильтрации уже полученной поисковой выдачи. Добавлен базовый класс [Widget](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.directory.widget), представляющий виджет для фильтрации поисковой выдачи.
-   В [LocaleManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.platform.locale-manager) добавлены методы `locales` и `systemLocales` и соответствующие каналы для получения всех локалей приложения и системных локалей.
-   Добавлена функция [createDefaultMaxTiltRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/method#ru.dgis.sdk.map.create-default-max-tilt-restriction--) для получения дефолтной зависимости ограничения угла наклона от масштаба. По умолчанию эта зависимость устанавливается при создании карты — [BaseCamera.maxTiltRestriction](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.base-camera).
-   Добавлен метод [IndoorManager.setIndoorState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.indoor-manager) для управления отображением этажных планов на карте.
-   Добавлен интерфейс [LocationService](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/interface#ru.dgis.sdk.positioning.location-service) для удобного получения последнего значения геопозиции пользователя.
-   Добавлен новый UI-элемент [SearchLayout](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.directory.search-layout), реализующий логику поисковой строки: поиск, предложения, отображение поисковой выдачи.
-   Добавлено поле [PackedMapState.cameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.packed-map-state) для сериализации режима слежения камеры.
-   В [PackageInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.update.package-info) добавлено поле `error` — ошибка, произошедшая при попытке загрузки и/или установки пакета.
-   Добавлено поле [NavigationManager.alternativeRouteSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.navigation-manager) для выбора альтернативного маршрута.
-   Добавлено поле [Route.bicycleLanes](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.routing.route) — признак наличия выделенной велополосы.
-   Добавлено значение [RoutePointKind.BICYCLE\_LANE](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.map.route-point-kind) — начало и конец велополосы.
-   Добавлен флаг [PedestrianRouteSearchOptions.avoidUnderpassesAndOverpasses](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.routing.pedestrian-route-search-options) — избегать подземных и надземных переходов.
-   Добавлен метод [RouteMapObjectSource.replaceObject](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.route-map-object-source) для замены одного объекта маршрута в источнике на другой.
-   Добавлено поле [NavigationFollowController.mapLocationController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.navigation-follow-controller). [MapLocationController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.map-location-controller) — контроллер для управления позиционированием карты в навигаторе.
-   Добавлено поле [NavigationFollowController.cameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.navigation-follow-controller) для возможности менять режим слежения карты за маркером геопозиции.
-   Добавлено поле [ZoomFollowSettings.speedRangeToStyleZoomFreeRoamSequence](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.zoom-follow-settings) — последовательность интервалов скоростей и соответствующих им масштабов при ведении в режиме FreeRoam.

### ❗ Изменения, влияющие на обратную совместимость

-   Изменена работа с [FollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.follow-controller):
    
    -   Удалены методы `createRawMyLocationController()` и `createSmoothMyLocationController()`. Добавлен конструктор [MyLocationController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.my-location-controller) для создания контроллера перемещения маркера геопозиции.
    -   Удалены значения `FollowBearing.SATELLITE` и `FollowBearing.MAGNETIC`, т. к. теперь не нужно указывать источник направления. Добавлено значение [FollowBearing.ON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.map.follow-bearing) для включения слежения — источник выбирается автоматически.
    -   Удалено поле `FollowPosition.tilt`. Слежение за наклоном теперь нужно включать отдельно. Добавлен параметр `tilt` в конструктор [CameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.camera-behaviour) для слежения за наклоном.
    -   Удалены значения `FollowValue.SATELLITE_BEARING`, `FollowValue.MAGNETIC_BEARING` и `FollowValue.ACCURACY`. Вместо них добавлено значение [FollowValue.BEARING](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.map.follow-value) с автоматическим выбором источника.
    -   Удалены методы `satelliteBearing()`, `magneticBearing()` и `accuracy()` из интерфейса [CustomFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/interface#ru.dgis.sdk.map.custom-follow-controller). Вместо них добавлен метод [CustomFollowController.bearing()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/interface#ru.dgis.sdk.map.custom-follow-controller).
    -   Удалены методы `setClock()`, `satelliteBearing()`, `magneticBearing()` и `accuracy()` из [FollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.follow-controller). Вместо них добавлены методы `onAddedToMap()`, `onRemovedFromMap()` и `bearing()`.
    -   Удалён канал `FollowController.nextTimestampChannel`. Вместо него добавлен [FollowController.changedChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.follow-controller).
    -   Изменена сигнатура метода [FollowController.updateValues()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.follow-controller).
    -   Удалён контроллер `PlatformLocationFollowController`. Вместо него добавлены контроллеры [BearingFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.bearing-follow-controller) и [CoordinatesFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.coordinates-follow-controller) для слежения за направлением карты и за координатами позиции карты, соответственно.
    -   Изменён конструктор контроллера [StyleZoomFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.style-zoom-follow-controller). Удалён метод `StyleZoomFollowController.setAnimationDuration()`.
    -   Изменён конструктор контроллера [TiltFollowController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.tilt-follow-controller). Удалены методы `TiltFollowController.setTilt()` и `TiltFollowController.setAnimationDuration()`.
    -   Изменены параметры метода [FollowController.setThresholds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.follow-controller) на типизированные.
    -   Удалён класс `FollowControllerClock`. Тип параметра в методе [FollowController.setClock()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.follow-controller) заменён на timestamp.
    -   Удалён `TransitionType`. Конструктор [MyLocationControlModel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.my-location-control-model) теперь не принимает `transitionType`. Удалено поле `CameraBehaviour.transitionType`. Удалён параметр `transitionType` из конструктора [CameraBehaviour](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.camera-behaviour).
    -   Удалён `MyLocationDirectionBehaviour`. Конструктор источника геопозиции [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.my-location-map-object-source) теперь не принимает `directionBehaviour`. Удалён метод `MyLocationMapObjectSource.setDirectionBehaviour()`.
-   Удалено поле `BaseCamera.styleZoomToTiltRelation`.
    
-   Класс `MagneticHeadingProvider` переименован в `HeadingProvider`.
    
-   Метод [LocaleManager.overrideLocales()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.platform.locale-manager) теперь принимает список структур `Locale` с отдельными полями `language` и `region`.
    
-   Из Map-сборки удалены [PackageManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.update.package-manager) и [Package](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.update.package), что уменьшило размер продукта.
    
-   Метод [Voice.playWelcome()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.voice) теперь возвращает [Future](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/interface#ru.dgis.sdk.future), который становится готовым, когда проигрывание сэмпла завершается.
    
-   Удалено поле `RoadSubtype.STAIRWAY`. Вместо него добавлены поля [RoadSubtype.STAIRWAY\_UP](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.routing.road-subtype) и [RoadSubtype.STAIRWAY\_DOWN](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/enumeration#ru.dgis.sdk.routing.road-subtype) для использования лестниц с явным направлением.
    
-   Удалено поле `NavigationFollowController.mapTiltController`.
    
-   При запуске навигатора в режиме ведения или симуляции с маршрутом на общественном транспорте теперь генерируется исключение.
    
-   Отключено кеширование тайлов `FreeRoam` при навигации.
    
-   [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.my-location-map-object-source) для навигатора теперь устанавливается внутри [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.navigation-view).
    
-   В [MapOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map-options) удалены поля `lightTheme` и `darkTheme`. Теперь для выставления темы нужно использовать класс [MapTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map-theme) в методах [MapOptions.setTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map-options) и [MapView.setTheme](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map-view).
    

### ❗ Известные ошибки

-   При частом обновлении динамических объектов (около 100 FPS) зависает карта.

### 🛠 Исправления

-   Оптимизирована перерисовка кадров карты при любых изменениях.
    
-   Исправлено отображение пробок на карте в зависимости от zoom-уровня.
    
-   Исправлено неплавное обновление маркера геопозиции.
    
-   Исправлена работа метода [SimpleClusterObject.setIcon](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.simple-cluster-object) при первом вызове.
    
-   При получении снапшота карты методом [MapView.takeShapshot](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map-view) теперь учитывается прогруженность карты — значение `loaded` в [Map.dataLoadingState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map).
    
-   Исправлена работа кластеризации через [MapObjectManager.withClustering](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.map.map-object-manager), если передать дробные значения `minZoom` и `maxZoom`.
    
-   Обновлен логотип 2ГИС в копирайте на снапшотах карты.
    
-   Теперь возвращается корректное исключение, если в карту загрузить битые стили.
    
-   Исправлено отображение UI-элементов из [DefaultNavigationControls](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.default-navigation-controls) в арабской локали.
    
-   При расчёте дистанции для проигрывания предварительной инструкции о манёвре учитывается полосность.
    
-   При проигрывании финишной фразы в режиме навигатора учитывается пеший маршрут.
    
-   Исправлена ошибка, при которой баблы полосности не отображают направление маршрута.
    
-   Исправлено формирование баблов полосности, чтобы не учитывалось ограничение по скорости.
    
-   Исправлено отображение баблов автобусной полосы, идущей прямо, со знаком «Въезд запрещен» для остального транспорта.
    
-   Исправлено отображение предложенных маршрутов:
    
    -   Не убирается предложенный маршрут лучше с карты, если пользователь явно отказался переходить на него.
    -   Убираются с карты альтернативные маршруты, от развилки с которыми уже слежение уехало слишком далеко, даже если к ним всё ещё можно притянуться.
    -   Откидываются альтернативные маршруты, ответвляющиеся от основного маршрута в одной и той же точке и идущие в одну и ту же сторону.
    -   Предложение маршрута лучше отзывается в случае, когда после обновления данных о пробках маршрут лучше перестаёт быть таковым.
-   Не озвучиваются предупреждения о камерах-муляжах.
    
-   В [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/10.0/class#ru.dgis.sdk.navigation.navigation-view) при отображении полного маршрута отображается только оставшаяся часть маршрута.
    
-   По умолчанию отключено кэширование тайлов `FreeRoam` при навигации для уменьшения запросов к бэкендам.
    

### 🗺 Изменения в стилях карты

-   Добавлены стили светофоров.
-   Добавлены иммерсивные модели деревьев и зданий.
-   Поддержаны новые ветки Московского метро МЦД-3 и МЦД-4.
-   Оптимизированы модели иммерсивных деревьев.
-   Добавлена новая модель для отображения маркера текущего местоположения.

## 7.4.0 (2023-11-15)

### 🌟 Новые возможности

-   Добавлены `MarkerOptions.iconAnimationMode` и `Marker.iconAnimationMode` для возможности задания режима анимации в маркерах. Режим может быть обычным или зацикленным.
-   В `DGis.initialize` добавлен параметр `platformHttpClient` для задания пользовательской реализации сетевого клиента. Для переопределения сетевого клиента нужно сделать реализацию интерфейса `HttpClient`.

### 🛠 Исправления

-   Исправлена работа метода `SimpleClusterObject.setIcon` при первом вызове.
-   Исправлена работа кластеризации через `MapObjectManager.withClustering`, если передать дробные значения `minZoom` и `maxZoom`.
-   Обновлен логотип 2ГИС в копирайте на снапшотах карты.
-   В `NavigationView` при отображении полного маршрута отображается только оставшаяся часть маршрута.
-   По умолчанию отключено кэширование тайлов `FreeRoam` при навигации для уменьшения запросов к бэкендам.

## 7.3.1 (2023-08-16)

### 🛠 Исправления

-   Теперь при формировании запроса в справочник через `SearchQueryBuilder` для определения локали всегда берется первое значение из метода `LocaleManager.locales`, если не удалось определить локаль по области поиска.

## 7.3.0 (2023-08-07)

### 🛠 Исправления

-   Теперь при формировании запроса в справочник через `SearchQueryBuilder` для определения локали не используется текущая геопозиция пользователя, а берется первое значение из метода `LocaleManager.locales`, если в `SearchQueryBuilder` явно не задана область для поиска.
-   Исправлена ошибка, возникающая при обращении к полям `SimpleClusterObject` при формировании кластера в реализации метода `SimpleClusterRenderer.renderCluster`.

## 7.2.1 (2023-07-31)

### 🌟 Новые возможности

-   Добавлены два метода `SearchQueryBuilder.fromRubricIds` и `SearchQueryBuilder.fromQueryTextAndRubricIds` для создания поисковых запросов с фильтрацией по идентификаторам рубрик.
-   Добавлено новое поле `DirectoryObject.tradeLicense` с информацией о лицензии организации.

## 7.1.0 (2023-07-20)

### 🛠 Исправления

-   Поддержана работа справочника с новым форматом ключей.
-   Исправлено падение при изменении доступности GPS при использовании `DefaultLocationSource`.
-   Исправлен расчет оставшегося рабочего времени организации в `Directory.workStatus` при офлайн поиске.
-   Контрол `TUGC` в режиме `FreeRoam` доступен только при добавлении `RoadEventSource` на карту.

## 5.4.0 (2023-07-20)

### 🛠 Исправления

-   Поддержана работа справочника с новым форматом ключей.

## 5.3.1 (2023-06-27)

### 🛠 Исправления

-   Исправлено падение при изменении доступности GPS при использовании `DefaultLocationSource`.

## 5.3.0 (2023-06-19)

### 🌟 Новые возможности

-   Появилась возможность задавать исключаемые области через `ExcludedArea` при поиске маршрутов.

### 🛠 Исправления

-   Исправлено потенциальное падение при добавлении маркера на карту с подписью через `Marker`.

## 7.0.0 (2023-06-16)

> [!NOTE]
>
> **Обновление с версии 5.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-5-to-7).

### 🌟 Новые возможности

-   Добавлена возможность устанавливать Lottie-анимацию у маркера через `Marker.icon`. Добавлен метод `imageFromLottieJSON`. Метод `imageFromAsset` поддерживает JSON-файл с Lottie-анимацией.
-   В `SearchResult` добавлено поле `dynamicFilters` - динамические фильтры, которые можно дополнительно применить для поисковой выдачи.
-   В `DirectoryFilter` добавлено поле `dynamic` для передачи динамических фильтров.
-   Добавлен метод `BaseCamera.maxTiltRestriction` для задания и получения функции зависимости максимального угла наклона камеры от стилевого zoom-уровня.
-   Добавлена возможность создать `MapObjectManager` с генерализацией объектов через `MapObjectManager.withGeneralization`.
-   Добавлен метод `Projection.screenToMapClipped`, который возвращает ближайшую точку карты к проекции указанной точки экрана.
-   В режиме навигатора теперь отображаются альтернативные маршруты, которые могут быть предложены как маршрут лучше. `Model.betterRouteChannel` — канал для оповещений о появлении альтернативного маршрута. `Model.betterRouteResponse` — метод для подтверждения альтернативного маршрута. Маршруты настраиваются с помощью `NavigationManager.alternativeRoutesProviderSettings`.
-   Добавлен метод `Voice.playWelcome` для воспроизведения образца голоса в навигаторе.
-   В `RoutePointKind` добавлено больше типов для идентификации точечных объектов на маршруте.
-   Появилась возможность задавать исключаемые области при поиске маршрутов через `ExcludedArea`.

### ❗️ Изменения, влияющие на обратную совместимость

-   Методы `DgisSource.createOnlineDgisSource` и `DgisSource.createOfflineDgisSource` удалены. Вместо них нужно использовать `DgisSource.createDgisSource` с дополнительным параметром `DgisSourceWorkingMode` - режим работы карты. Сейчас доступно четыре режима работы: `ONLINE`, `OFFLINE`, `HYBRID_ONLINE_FIRST` и `HYBRID_OFFLINE_FIRST`.
-   `FollowController` теперь возвращает `StyleZoom`, а не `Zoom`.
-   `FollowValue.ZOOM` переименован в `FollowValue.STYLE_ZOOM`.
-   `ZoomFollowController` переименован в `StyleZoomFollowController`.
-   `ZoomToTiltRelation` переименован в `StyleZoomToTiltRelation`.
-   `SpeedRangeToZoom` переименован в `SpeedRangeToStyleZoom`.
-   Метод `Projection.screenToMap` теперь вместо исключения возвращает пустое значение, если точка находится за пределами карты.
-   Методы `BaseCamera.setPadding` и `BaseCamera.setPositionPoint` удалены. Enum `CameraPositionPointChangeBehaviour` также удален. Поля `BaseCamera.padding` и `BaseCamera.positionPoint` теперь являются сеттерами.
-   Методы `Camera.animatedMoveStarted` и `Camera.animatedMoveFinished` удалены. Вместо них можно использовать канал `Camera.stateChannel`.
-   Каналы `IndoorControlModel.levelNames` и `IndoorControlModel.activeLevelIndex` переименованы в `IndoorControlModel.levelNamesChannel` и `IndoorControlModel.activeLevelIndexChannel` соответственно. Метод `IndoorControlModel.onLevelClicked` удален. Метод `IndoorControlModel.isMarkedLevel` переименован в `IndoorControlModel.isLevelMarked`.
-   Изменены названия в `ZoomFollowSettings`, чтобы лучше соответствовать назначению.
-   Метод `Model.applyBetterRoute` удален. Вместо него добавлен метод `Model.betterRouteResponse` и enum `BetterRouteResponse` для работы с альтернативными маршрутами.
-   Удалено значение `State.FREE_ROAM`. Теперь для определения, что навигатор в режиме Free Roam, нужно смотреть на значение `RouteInfo.routeBuildOptions` - оно должно быть пустым.

### 🛠 Исправления

-   Уменьшен размер Full сборки за счет уменьшения зависимости Offline справочника от других модулей.
-   Исправлены утечки памяти при разрушении карты с активным перелётом.
-   Оптимизировали использование одного источника данных `DgisSource`, добавленного в 2 и более объектов `Map`.
-   Исправили работу канала `Map.dataLoadingStateChannel`, который теперь учитывает любую работу с картой (добавление объектов, изменение темы, добавление источников данных и т.д.).
-   В случаях, когда точка позиции камеры расположена ближе к нижнему краю экрана, значение максимального угла наклона камеры может быть уменьшено.
-   Теперь маршрут не будет отображаться на карте в режиме навигации до появления позиции на нем.
-   Исправлен возврат в режим слежения при работе навигатора по умолчанию.

### 🗺 Изменения в стилях карты

-   Добавлена поддержка иконки `автобус + знак "Въезд запрещен"` в баблах полосности.
-   Установлены цвета для градиента линии неактивного маршрута.

## 5.2.2 (2023-04-26)

### 🛠 Исправления

-   Исправили падение, когда в ключе указаны ограничения по регионам, у которых нет офлайн-данных.

## 5.2.1 (2023-03-27)

### 🛠 Исправления

-   Исправлено потенциальное падение при вращении карты.
-   Исправлено потенциальное падение при анимации появления маркеров с SVG изображением.

## 5.2.0 (2023-03-16)

### 🌟 Новые возможности

-   В метод `DgisSource.setHighlighted` теперь можно передавать идентификаторы входов в здание для их выделения/снятия выделения.

### 🛠 Исправления

-   Исправлено отображение маркеров с SVG изображением.

### 🗺 Изменения в стилях карты

-   У слоёв `Parking lots with unknown price`, `Parking for persons with disabilities`, `Parking for residents`, `Parking for taxi`, `Free parking` и `Covered parking` поменялся размер иконки.
-   В ночной теме в каталоге `POI icons` у слоёв `Airport`, `Railway station`, `Bus terminal` и `Port` поменялся цвет подписи.
-   Изменения для выделенного состояния:
    -   Цвета заливки и обводки: каталог `Flat buildings`.
    -   Цвета заливки верхней плоскости, стены и обводки: каталог `Building 3D`.
    -   Иконка: слои `Entrances, under buildings`, `Entrances, over buildings`, `Small gates`, `Boom gates`, `Parking lots with unknown price`, `Parking for persons with disabilities`, `Parking for residents`, `Parking for taxi`, `Free parking`, `Covered parking`.
    -   Иконка: каталоги `Sights` (кроме слоя `Park` в ночной теме), `POI icons` (только в дневной теме), `Transport landmarks` (только в дневной теме), `Public transport stops icons` (кроме слоёв `Railway station point` и `Stop point`).
    -   Размер иконки: каталоги `Parking lots bubbles` (слои `Paid parking`, `Parking lots with unknown price`, `Parking for residents`, `Parking for persons with disabilities`, `Parking for taxi`, `Free parking`), `POI icons` (только в ночной теме), `Transport landmarks` (только в ночной теме), слой `Park` каталога `Sights` (только в ночной теме).
    -   Иконка и цвет подписи: каталог `Metro stations icons` (кроме слоёв `MCD 1`, `MCD 2`), `Metro exits icons` (кроме слоёв `MCD 1`, `MCD 2`).
    -   Размер иконки и цвет подписи: каталог `Metro stations icons` (слои `MCD 1`, `MCD 2`), `Metro exits icons` (слои `MCD 1`, `MCD 2`).
    -   Цвет заливки и ширина линии: каталог `Roads` в дневной теме (кроме `Walkways`, `Intercity, background`, `Federal, background`).
    -   Цвет заливки: каталог `Roads` в ночной теме, каталог `Roads` в дневной теме (слой `Walkways`).
-   Добавился слой `Entrances, arrows` только с выделенным состоянием.

## 5.1.2 (2023-02-15)

### 🛠 Исправления

-   Исправлено падение при уничтожении объекта `Context`.
-   Исправлено падение, когда не удалось закэшировать тайлы карты.

## 5.1.0 (2023-01-11)

### 🌟 Новые возможности

-   В метод `calcPosition` добавлен параметр `size` - размер карты.

### 🛠 Исправления

-   Исправлена ошибка, при которой настройка `HttpOptions.timeout` никак не влияла на таймаут запросов через `OnlineSearchManager`/`SmartSearchManager`.
-   Удалено появление `OpenStreetMap` в копирайте.
-   Исправлено падение при навигации в случае, если голосовой инструкции нет в пакете данных.
-   Исправлено определение локали при формировании запросов через `OnlineSearchManager`.

## 5.0.1 (2022-12-08)

### 🛠 Исправления

-   Исправлена проблема, при которой после завершения навигации оставался периодический перелет к текущему местоположению, если камера находилась в состоянии покоя.

## 5.0.0 (2022-12-06)

> [!NOTE]
>
> **Обновление с версии 4.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-4-to-5).

### 🌟 Новые возможности

-   Добавлена пешая навигация в здании. Включается, когда маршрут построен с учетом этажей (с флагом `PedestrianRouteSearchOptions.useIndoor`) при входе в здание. UI навигатора меняется - отображается контрол переключения этажей с пометками, через какие этажи проходит маршрут, в нижней панели отображается номер этажа точки назначения. В `NavigationManager` добавлен `IndoorDetector` для определения нахождения пользователя в помещении в режиме навигации.
-   Добавлена возможность поиска и отображения пешеходных маршрутов в зданиях с этажными планами.
    -   При поиске должно быть включено `PedestrianRouteSearchOptions.useIndoor` (по умолчанию включено).
    -   Маршрут в здании отображается пунктиром на активном этаже, а при включенном `RouteMapObjectDisplayFlag.inactiveFloors` - на всех этажах.
    -   На переходах между этажами отображаются иконки с инструкциями, их видимостью управляет `RouteMapObjectDisplayFlag.indoorInstructions`.
    -   Получить информацию об этажах, через которые проходит маршрут, можно с помощью `Route.levels`.
-   Добавлен класс `BaseCamera` для хранения основных настроек камеры. Класс `Camera` является наследником `BaseCamera`. В `BaseCamera` также добавлен метод `clone` для копирования камеры.
-   Добавлены перегрузки для методов `zoomOutToFit` и `calcPosition`, принимающие вместо геометрий массив объектов карты `SimpleMapObject`.
-   Добавлен метод быстрого получения базовой информации о маршрутах (время в пути, длина и др.) без их построения - `TrafficRouter.findBriefRouteInfos`.
-   Добавлен поиск проезда на самокатах. Для этого необходимо задать `ScooterRouteSearchOptions` в `TrafficRouter.findRoute`.
-   Добавлена информация об уровне высот на маршруте - `Route.altitudes`.
-   Добавлена информация о запретах перемещения по маршруту - `Route.truckRestrictedAreas`, `Route.vehicleRestrictedAreas`.
-   Добавлена возможность "съедать" маршрут с любого конца - `RouteMapObject.passedDistanceVisualization`.
-   Добавлен метод для одновременного задания нескольких отображаемых маршрутов `RouteMapObject.replaceAllObjects`.
-   Добавлены настройки отображения баблов на маршруте `RouteMapObject.calloutLabelFlags`, `RouteMapObject.calloutLabelDisplayMode`.
-   Появилась возможность не скрывать некоторые элементы маршрута по мере его "съедания" - `RouteMapObject.permanentDisplayFlags`.
-   Добавлен класс для управления слежением карты за маркером геопозиции в навигаторе - `NavigationFollowController`.
-   Добавлена возможность получить бабл маршрута через `Map.getRenderedObject`, возвращаемый объект имеет тип `RouteInfoCalloutMapObject`.
-   Улучшена работа `SmartSearchManager` - теперь при любых исключениях в `OnlineSearchManager` происходит переключение на `OfflineSearchManager`.
-   Появилась возможность задавать идентификатор для запросов в WebAPI для On-Premise ключей.
-   Обновлен логотип 2ГИС в копирайте на карте.
-   В `DefaultLocationSource` добавлено свойство `lastPosition` - последнее известное местоположение пользователя.
-   Реализованы методы `MapView.addObjectTappedCallback`, `MapView.addObjectLongTouchCallback`, `MapView.removeObjectTappedCallback`, `MapView.removeLongTouchCallback` для добавления и удаления `MapObjectTappedCallback` - обработчиков тапа и долгого нажатия на карту.

### ❗️ Изменения, влияющие на обратную совместимость

-   Изменена сигнатура методов `zoomOutToFit` и `calcPosition`. `zoomOutToFit` теперь принимает только камеру и геометрию. В `calcPosition` теперь помимо камеры и геометрии можно передать активную область, угол наклона и поворота карты, поэтому теперь необязательно предварительно настраивать камеру для расчета позиции.
-   Удален `RoutePosition` - избыточный класс, вместо него используется `RoutePoint`.
-   Удалено `Model.cameraProgressChannel`, вместо него необходимо использовать класс `CameraNotifier`.
-   `Traffic.durations` теперь имеет тип `MillisecondsRouteAttribute` вместо `SecondsRouteLongAttribute` и большую точность значений.
-   `Route.obstacles` теперь имеет тип `ObstacleInfoRouteAttribute` и помимо типа препятствия содержит дополнительную информацию.
-   Конструктор `ZoomFollowController` теперь принимает параметром `Map`.
-   В `MapView` был удален метод `showOsmCopyright`.

### 🛠 Исправления

-   Увеличена точность отображения оставшегося времени в пути в навигаторе.
-   В случае пустого результата `OfflineSearchManager` не кидает исключение, а возвращает пустой список.
-   Более корректное вычисление точки расхождения между основным маршрутом и маршрутом лучше.
-   Исправлено определение локали в поисковых запросах. Теперь регион определяется через область интереса или текущее местоположение пользователя.
-   Добавлена проверка на добавление пользовательских маркеров с пустым изображением.
-   Исправлена проблема, при которой маршрут лучше исчезал вместе с панелью выбора маршрута по истечению таймаута.

### 🗺 Изменения в стилях карты

-   У пешего маршрута (группа Pedestrian route line) и объектов на маршруте (Point A, Point B, Route joints, Intermediate route points в группе Dynamic objects) добавлена логика отображения на этажах.
-   Добавлены инструкции навигации в здании - группа Indoor instructions.
-   Cлой "Point A" теперь не отображается в режиме навигации.
-   Выключено отображение слоёв "Region border" и "Regions".
-   Установлены цвета для градиента линии неактивного маршрута.
-   Исправлен селектор для платных парковок.
-   Слои "Intermediate route points", "Route joints", "Point A", "Point B" теперь сразу после слоя "Location precision radius".

## v4.6.1

**Release Date:** 11.01.2023

### 🛠 Исправления

-   Исправлено падение при навигации в случае, если голосовой инструкции нет в пакете данных.

## v4.6.0

**Release Date:** 30.12.2022

### 🛠 Исправления

-   Исправлена ошибка, при которой настройка `HttpOptions.timeout` никак не влияла на таймаут запросов через `OnlineSearchManager`/`SmartSearchManager`.
-   Удалено появление `OpenStreetMap` в копирайте.

## v4.5.0

**Release Date:** 16.11.2022

### 🌟 Новые возможности

-   Улучшена работа `SmartSearchManager` - теперь при любых исключениях в `OnlineSearchManager` происходит переключение на `OfflineSearchManager`.
-   Появилась возможность задавать идентификатор для запросов в WebAPI для On-Premise ключей.

### 🛠 Исправления

-   В случае пустого результата `OfflineSearchManager` не кидает исключение, а возвращает пустой список.

## v5.0.0-beta.4

**Release Date:** 08.11.2022

### 🌟 Новые возможности

-   Реализованы методы `MapView.addObjectTappedCallback`, `MapView.addObjectLongTouchCallback`, `MapView.removeObjectTappedCallback`, `MapView.removeLongTouchCallback` для добавления и удаления `MapObjectTappedCallback` - обработчиков тапа и долгого нажатия на карту.

### 🛠 Исправления

-   Более корректное вычисление точки расхождения между основным маршрутом и маршрутом лучше.
-   Исправлено определение локали в поисковых запросах. Теперь регион определяется через область интереса или текущее местоположение пользователя.

## v5.0.0-beta.3

**Release Date:** 31.10.2022

### 🌟 Новые возможности

-   В `DefaultLocationSource` добавлено свойство `lastPosition` - последнее известное местоположение пользователя.

### 🛠 Исправления

-   Исправлена проблема, при которой маршрут лучше исчезал вместе с панелью выбора маршрута по истечению таймаута.

## v4.4.1

**Release Date:** 31.10.2022

### 🛠 Исправления

-   Исправлена проблема, при которой маршрут лучше исчезал вместе с панелью выбора маршрута по истечению таймаута.

## v5.0.0-beta.2

**Release Date:** 13.10.2022

### 🌟 Новые возможности

-   Обновлен логотип 2ГИС в копирайте на карте.

## v4.4.0

**Release Date:** 13.10.2022

### 🌟 Новые возможности

-   Обновлен логотип 2ГИС в копирайте на карте.

## v2.8.2

**Release Date:** 13.10.2022

### 🌟 Новые возможности

-   Обновлен логотип 2ГИС в копирайте на карте.

## v5.0.0-beta.1

**Release Date:** 29.09.2022

### 🌟 Новые возможности

-   Добавлена возможность поиска и отображения пешеходных маршрутов в зданиях с этажными планами.
    -   При поиске должно быть включено `PedestrianRouteSearchOptions.useIndoor` (по умолчанию включено).
    -   Маршрут в здании отображается пунктиром на активном этаже, а при включенном `RouteMapObjectDisplayFlag.INACTIVE_FLOORS` - на всех этажах.
    -   На переходах между этажами отображаются иконки с инструкциями, их видимостью управляет `RouteMapObjectDisplayFlag.INDOOR_INSTRUCTIONS`.
    -   Получить информацию об этажах, через которые проходит маршрут, можно с помощью `Route.levels`.
-   Добавлена пешая навигация в здании (возможность экспериментальная и будет дорабатываться). Включается, когда маршрут построен с учетом этажей (с флагом `PedestrianRouteSearchOptions.useIndoor`) при входе в здание. UI навигатора меняется - отображается контрол переключения этажей с пометками, через какие этажи проходит маршрут, в нижней панели отображается номер этажа точки назначения.
-   Добавлен метод быстрого получения базовой информации о маршрутах (время в пути, длина и др.) без их построения - `TrafficRouter.findBriefRouteInfos`.
-   Добавлен поиск проезда на самокатах. Для этого необходимо задать `ScooterRouteSearchOptions` в `TrafficRouter.findRoute`.
-   Добавлена информация об уровне высот на маршруте - `Route.altitudes`.
-   Добавлена информация о запретах перемещения по маршруту - `Route.truckRestrictedAreas`, `Route.vehicleRestrictedAreas`.
-   Добавлена возможность "съедать" маршрут с любого конца - `RouteMapObject.passedDistanceVisualization`.
-   Добавлен метод для одновременного задания нескольких отображаемых маршрутов `RouteMapObject.replaceAllObjects`.
-   Добавлены настройки отображения баблов на маршруте `RouteMapObject.calloutLabelFlags`, `RouteMapObject.calloutLabelDisplayMode`.
-   Появилась возможность не скрывать некоторые элементы маршрута по мере его "съедания" - `RouteMapObject.permanentDisplayFlags`.
-   Добавлен класс для управления слежением карты за маркером геопозиции в навигаторе - `NavigationFollowController`.
-   Добавлена возможность получить бабл маршрута через `Map.getRenderedObject`, возвращаемый объект имеет тип `RouteInfoCalloutMapObject`.

### 🛠 Исправления

-   Увеличена точность отображения оставшегося времени в пути в навигаторе.

### ❗️ Изменения, влияющие на обратную совместимость

-   Удален `RoutePosition` - избыточный класс, вместо него используется `RoutePoint`.
-   Удалено `Model.cameraProgressChannel`, вместо него необходимо использовать класс `CameraNotifier`.
-   `Traffic.durations` теперь имеет тип `MillisecondsRouteAttribute` вместо `SecondsRouteLongAttribute` и большую точность значений.
-   `Route.obstacles` теперь имеет тип `ObstacleInfoRouteAttribute` и помимо типа препятствия содержит дополнительную информацию.
-   Конструктор `ZoomFollowController` теперь принимает параметром `Map`.

### 🗺 Изменения в стилях карты

-   У пешего маршрута (группа Pedestrian route line) и объектов на маршруте (Point A, Point B, Route joints, Intermediate route points в группе Dynamic objects) добавлена логика отображения на этажах.
-   Добавлены инструкции навигации в здании - группа Indoor instructions.

## v4.3.0

**Release Date:** 26.08.2022

### 🌟 Новые возможности

-   Возможность задать шрифт надписей маркеров, указав `TextStyle.fontName` - название шрифта из редактора стилей.
-   Новое значение enum-a `CameraState.FOLLOW_POSITION` - камера находится в режиме слежения за позицией.

### 🛠 Исправления

-   Оптимизирован офлайн поиск проезда - не грузим лишние данные регионов.
-   Исправлены рывки камеры во время навигации при близкорасположенных манёврах.
-   Исправлено "съедание" маршрута при повторном запуске навигации.
-   Исправлено падение при удалении источника пробок.
-   Исправлено отображение манёвров навигатора при левостороннем движении.
-   Улучшена работа `MyLocationControl` - призумливание к геопозиции, переключение между тремя режимами слежения, отображение текущего режима.
-   Уменьшено количество сетевых запросов данных о пробках при быстром перемещении карты.
-   Ошибки таймаута при скачивании пробочного балла не логируются как ошибка.
-   Исправлено отображение маршрута лучше в навигаторе в случае, если на устройстве отключены анимации.

## v4.2.0

**Release Date:** 04.08.2022

### 🌟 Новые возможности

-   Источник геопозиции, который можно использовать по-умолчанию - `DefaultLocationSource`. Для этого его экземпляр нужно передать в `registerPlatformLocationSource`.

### 🛠 Исправления

-   Исправлено исключение в `Map.visibleArea`.
-   Для локализации надписей на карте теперь используются все заданные в системе языки.
-   Локализация надписей дорожных событий.
-   Исправлено перестроение маршрута во время навигации.
-   Изменено значение по умолчанию параметра `radius` в `Map.getRenderedObjects`.

## v4.1.0

**Release Date:** 15.07.2022

### 🛠 Исправления

-   Исправлено мерцание пробок при масштабировании карты.
-   Исправление отображения остановок и точек соединения на маршрутах.
-   Исправлено обновление карты при изменении локали.
-   `DirectoryObject.markerPosition.elevation` теперь может иметь ненулевое значение - высота над поверхностью.
-   Увеличен таймаут сетевых запросов поиска проезда (предыдущего не хватало для дальних маршрутов).
-   Теперь в ключе не обязательно задавать `deactivation_time`, если не используются offline-возможности.
-   Исправлено падение при проверке пересечения геометрий методом `Geometry.intersects`.
-   Исправлено падение при клике в логотип на карте, когда в системе отсутствовал браузер.
-   Исправлены потенциальные падения при работе карты.

### ❗️ Изменения, влияющие на обратную совместимость

-   Значение enum-а `RouteMapObjectDisplayFlag.TRANPORT_CONNECTION_POINTS` переименовано в `TRANSPORT_CONNECTION_POINTS` - исправлена опечатка.

## v2.8.1

**Release Date:** 13.07.2022

### 🛠 Исправления

-   Исправлено падение при проверке пересечения геометрий методом `Geometry.intersects`.
-   Исправлено падение при клике в логотип на карте, когда в системе отсутствовал браузер.
-   Исправлены потенциальные падения при работе карты.

## v4.0.0

**Release Date:** 17.06.2022

> [!NOTE]
>
> **Обновление с версии 2.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-2-to-4).

### 🌟 Новые возможности

-   Гибридный режим работы.
    -   Добавлена возможность скачать данные для работы карты, справочника и поиска проезда, которые в дальнейшем будут использоваться при отсутствии Интернет-соединения. Для скачивания данных о территориях и получении информации о них служит `TerritoryManager`.
    -   Карта по умолчанию работает в гибридном режиме - одновременно использует источники, созданные через `DGisSource.createOnlineDgisSource` и `DGisSource.createOfflineDgisSource`. Это можно изменить, указав при создании `MapOptions.sources`, например, использовать только online или только offline.
    -   Гибридный поисковик по справочнику - `SearchManager.createSmartManager` (но есть так же отдельные `createOnlineManager` и `createOfflineManager`).
    -   Поиск проезда (`TrafficRouter`) всегда гибридный - использует online/offline данные в зависимости от их доступности.
    -   С помощью `TerritoriesAlongRouteProvider` можно получить список территорий, через которые проходит маршрут.
-   Отображение этажных планов.
    -   Происходит автоматически при приближении карты к крупным зданиям (торговым центрам, аэропортам и т. д.).
    -   Для получения информации об этажных планах и их переключения служит `IndoorManager`.
    -   Есть готовый UI контрол для управления этажами - `IndoorControl`.
    -   Динамические объекты (`SimpleMapObject`) можно разместить на конкретном этажном плане с помощью параметра `levelId`.
-   Отображения всплывающих подсказок с полосностью над маршрутом навигатора.
    -   По умолчанию `RouteMapObjectDisplayFlag.LANES_BUBBLES` включен.
    -   Позиции подсказок на маршруте можно получить с помощью `RouteMapObject.lanesCalloutPositions`.
-   Информация о событиях и пробках на маршруте в навигаторе - `Model.dynamicRouteInfo`. Для настройки параметров её обновления служит `NavigationManager.dynamicRouteInfoSettings`.
-   Настройка параметров отображения маршрута в навигаторе - `NavigationManager.routeMapSettings`.
-   Автоматический переход в режим Free Roam при сходе с маршрута.
-   Добавлены настройки поиска маршрута лучше - `NavigationManager.betterRouteProviderSettings`.
-   Добавлены поля с границами зоны действия знака полосности - `RouteLaneSign.signStartPoint`, `signPoint`, `signEndPoint`.
-   Добавлена опция "избегать лестниц" на пешеходных маршрутах - `PedestrianRouteSearchOptions.avoidStairways`.
-   Возможность настройки таймаута для HTTP запросов - `HttpOptions.timeout`.
-   Изменена логика работы с ключами. В `assets` приложения нужно добавить файл `dgissdk.key`, который содержит информацию о ключе.
-   Новый дизайн UI навигатора `NavigationView` вместе со всеми контролами. Теперь дизайн совпадает с новым навигатором приложения 2ГИС.
-   Помимо обновленного дизайна контролов в новом навигаторе:
    -   Появилась возможность задавать цветовые схемы всех контролов.
    -   Появилась возможность задавать функцию обратного вызова на кнопку завершения поездки. Если callback не задан, то кнопка не будет отображаться в нижней всплывающей панели.
    -   По умолчанию включено отображение баблов полосности.
    -   Новый контрол `AddRoadEventControls` для добавления дорожных событий.
-   Для велосипедных маршрутов добавляются специфичные для них атрибуты, такие как:
    -   `Route.badRoads` - плохой ли участок дороги.
    -   `ExtraInstructionInfo.bicycleCrossroad` - велосипедные инструкции `BicycleInstructionCrossroad`, `BicycleInstructionCrossroadManeuver`, `BicycleInstructionCrossroadManeuverDirection`, `BicycleInstructionCrossroadLandmark`.
-   По умолчанию включено кэширование `Free roam` тайлов в режиме движения по маршруту. Для настройки кэширования используются `FreeRoamSettings.onRoutePrefetchLength`, `FreeRoamSettings.onRoutePrefetchRadiusMeters` и `FreeRoamSettings.cachePrefetchRadiusMeters`.
-   Добавлен флаг `TruckRouteSearchOptions.fallbackOnCar`, который позволяет искать автомобильный маршрут при невозможности найти грузовой маршрут.
-   В баблах полосности появились указатели съездов.
-   Добавлена информация о подъездах в `DirectoryObject` - `EntranceInfo`.
-   Доработан `SearchManager.suggest` для отображения подъездов и квартир.
-   Доработаны `SearchManager.searchByDirectoryObjectId` и `SearchManager.searchById` для поиска подъезда по идентификатору.
-   Добавлена возможность настраивать отображение активного и неактивного маршрутов через `RouteEditorSource.activeDisplayFlags` и `RouteEditorSource.inactiveDisplayFlags`.
-   Добавлен флаг `RouteMapObjectDisplayFlag.BUBBLES` для управление видимостью баблов на маршрутах.
-   Добавлены приоритеты для сетевых запросов, чтобы загружались в первую очередь более приоритетные данные.
-   Добавлен канал `Map.dataLoadingState` для отслеживания состояния загруженности карты.
-   Возможность привязки UI View к позиции на карте - `SnapToMapLayout`.
-   Обработка кликов по входам в здания. Добавлено поле `DgisObjectId.entranceId` - идентификатор входа. Оно заполняется для входов, полученных через `Map.getRenderedObjects`. Поддержка входов в справочнике будет добавлена в следующих релизах.
-   Контрол навигатора, отображающий пробки на маршруте - `TrafficLineControl`.
-   Обзор маршрута в навигаторе. Включается при выборе соответствующего действия на Dashboard или нажатии на `TrafficLineControl`.

### 🛠 Исправления

-   Кеширование данных Free Roam. Настроить параметры кеширования можно с помощью `NavigationManager.freeRoamSettings`.
-   Исправлена проблема, при которой камера, озвученная при прохождении на маршруте один раз, больше не озвучивалась при повторном проезде через неё.
-   Исправлен поиск в офлайн и гибридном режимах.
-   Оптимизировано обновление пробок.
-   Отключение отображения этажных планов в режиме навигации.
-   Оптимизирована отправка статистики в режиме навигации.
-   Оптимизирована логика перезапроса маршрутов.
-   Исправлена проблема, когда при завершении поездки построенный маршрут оставался на карте.
-   Исправлено отображение пробок во время слежения.
-   Уменьшен размер map сборки Mobile SDK.
-   Исправлен порядок отрисовки маршрутов.

### 🗺 Изменения в стилях карты

-   Отображение этажных планов.
    -   Появились новые каталоги со слоями: "Площади этажей", "Площадники организаций", "Стены этажей", "Якоря организаций", "Достопримечательности этажей", "Подписи этажей".
    -   У всех слоёв в каталоге "3D дома", а также у слоя "3D модели" поменялось условие выбора данных.
-   Требуется перевыгрузка стилей из редактора для того, чтобы появились подсказки полосности.
-   Названия слоев переведены на английский язык.
-   Слой "Driveways above houses" стал интерактивным - доступным для получения через `Map.getRenderedObjects`.
-   Удалены слои "Пробки обводка уровень \[-3..3\]".
-   Изменена ширина линий у "Traffic jams, background", "Traffic jams fill color level \[-3..3\]".
-   Добавились параметры стрелок в каталоке "Car route line" у слоев "Maneuver arrows, large scale, tracking mode", "Maneuver arrows, fine scale, tracking mode".
-   В ночной теме поменялся цвет текста, цвет halo и размер halo в каталогах "Traffic alerts along the route" и "Traffic alerts along the route, tracking mode" у слоев "Small gates", "Stairs up", "End of pedestrian underpass", "Beginning of pedestrian underpass", "Stairs down", "Boom gate", "Speed hump".
-   Изменения для нового навигатора: цвета/размеры пробок, маршрута, манёвров, новая модель стрелки.
-   Поддержка размещения объектов `SimpleMapObject` на этажах.

## v2.8.0

**Release Date:** 09.06.2022

### 🌟 Новые возможности

-   Свойство `MapObjectManager.isVisible` - включение/выключение отображения всех объектов одновременно.

### 🛠 Исправления

-   Исправлена потенциальная блокировка UI-потока на длительное время при работе с сетью.

## v2.7.2

**Release Date:** 30.05.2022

### 🛠 Исправления

-   Исправлена ошибка загрузки сетевых сертификатов на некоторых устройствах.

## v4.0.0-beta.2

**Release Date:** 25.05.2022

### 🌟 Новые возможности

-   Свойство `MapObjectManager.isVisible` - включение/выключение отображения всех объектов одновременно.
-   Возможность привязки UI View к позиции на карте - `SnapToMapLayout`.
-   Обработка кликов по входам в здания. Добавлено поле `DgisObjectId.entranceId` - идентификатор входа. Оно заполняется для входов, полученных через `Map.getRenderedObjects`. Поддержка входов в справочнике будет добавлена в следующих релизах.
-   Контрол навигатора, отображающий пробки на маршруте - `TrafficLineControl`.
-   Обзор маршрута в навигаторе. Включается при выборе соответствующего действия на Dashboard или нажатии на `TrafficLineControl`.

### 🛠 Исправления

-   Исправлено отображение пробок во время слежения.

### ❗️ Изменения, влияющие на обратную совместимость

-   Удалены `Model.durationChannel`, `Model.routeDurationChannel`, вместо них необходимо использовать `Model.dynamicRouteInfo.traffic.durations.calculateDuration(routePoint)`.
-   Изменен набор значений enum-a `RoadSurface`.
-   Удалены `Model.navigationActiveChannel`, `NavigationManager.uiSettings`, вместо них для получения активности навигатора служит новый класс `ActivityTracker`.

### 🗺 Изменения в стилях карты

-   Названия слоев переведены на английский язык.
-   Слой "Driveways above houses" стал интерактивным - доступным для получения через `Map.getRenderedObjects`.
-   Удалены слои "Пробки обводка уровень \[-3..3\]".
-   Изменена ширина линий у "Traffic jams, background", "Traffic jams fill color level \[-3..3\]".
-   Добавились параметры стрелок в каталоке "Car route line" у слоев "Maneuver arrows, large scale, tracking mode", "Maneuver arrows, fine scale, tracking mode".
-   В ночной теме поменялся цвет текста, цвет halo и размер halo в каталогах "Traffic alerts along the route" и "Traffic alerts along the route, tracking mode" у слоев "Small gates", "Stairs up", "End of pedestrian underpass", "Beginning of pedestrian underpass", "Stairs down", "Boom gate", "Speed hump".

## v2.7.1

**Release Date:** 24.05.2022

### 🛠 Исправления

-   Статическое содержимое карты теперь загружается с большим приоритетом, чем динамическое.
-   Добавлено логирование загрузки сетевых сертификатов.

## v2.7.0

**Release Date:** 18.05.2022

### 🌟 Новые возможности

-   Добавлена возможность задания слоя отрисовки `SimpleObject` при создании `MapObjectManager`. Добавлен параметр - `layerId` - ID слоя нового типа `Динамический объект`. Когда он задан, объекты размещаются на этом слое, что позволяет задать их порядок относительно других слоев.

### 🛠 Исправления

-   Исправлены зависания карты при больших значениях zoom и угла наклона.
-   Исправлена проблема, когда при загрузке карты в гибридном режиме на какое-то время все заполнял полигон воды.
-   Исправлена проблема, когда на разных zoom изменялась толщина добавленного объекта `Polygon`.
-   Оптимизировано обновление пробок - теперь они кэшируются в зависимости от style zoom.
-   Исправлена проблема, когда при использовании `MapView` в xml-верстке переставала отображаться `Preview`.

## v4.0.0-beta.1

**Release Date:** 04.05.2022

### 🌟 Новые возможности

-   Изменена логика работы с ключами. В `assets` приложения нужно добавить файл `dgissdk.key`, который содержит информацию о ключе.
-   Новый дизайн UI навигатора `NavigationView` вместе со всеми контролами. Теперь дизайн совпадает с новым навигатором приложения 2ГИС.
-   Помимо обновленного дизайна контролов в новом навигаторе:
    -   Появилась возможность задавать цветовые схемы всех контролов.
    -   Появилась возможность задавать функцию обратного вызова на кнопку завершения поездки. Если callback не задан, то кнопка не будет отображаться в нижней всплывающей панели.
    -   По умолчанию включено отображение баблов полосности.
    -   Новый контрол `AddRoadEventControls` для добавления дорожных событий.
-   Добавлена возможность задания слоя отрисовки `SimpleObject` при создании `MapObjectManager`. Добавлен параметр - `layerId` - ID слоя нового типа `Динамический объект`. Когда он задан, объекты размещаются на этом слое, что позволяет задать их порядок относительно других слоев.
-   Для велосипедных маршрутов добавляются специфичные для них атрибуты, такие как:
    -   `Route.badRoads` - плохой ли участок дороги.
    -   `ExtraInstructionInfo.bicycleCrossroad` - велосипедные инструкции `BicycleInstructionCrossroad`, `BicycleInstructionCrossroadManeuver`, `BicycleInstructionCrossroadManeuverDirection`, `BicycleInstructionCrossroadLandmark`.
-   По умолчанию включено кэширование `Free roam` тайлов в режиме движения по маршруту. Для настройки кэширования используются `FreeRoamSettings.onRoutePrefetchLength`, `FreeRoamSettings.onRoutePrefetchRadiusMeters` и `FreeRoamSettings.cachePrefetchRadiusMeters`.
-   Добавлен флаг `TruckRouteSearchOptions.fallbackOnCar`, который позволяет искать автомобильный маршрут при невозможности найти грузовой маршрут.
-   Отправка нового поля passedDistance в событиях статистики навигатора.

### 🛠 Исправления

-   Ускорено добавление сложных полигонов на карту.
-   Исправлена проблема, при которой камера, озвученная при прохождении на маршруте один раз, больше не озвучивалась при повторном проезде через неё.
-   Исправлен поиск в офлайн и гибридном режимах.
-   Оптимизировано обновление пробок.
-   Отключение отображения этажных планов в режиме навигации.
-   Оптимизирована отправка статистики в режиме навигации.
-   Оптимизирована логика перезапроса маршрутов.
-   Исправлена проблема, когда при завершении поездки построенный маршрут оставался на карте.
-   Обработка изменения сетевого соединения.
-   Исправлена работа `Channel` - теперь значения не могут приходить после закрытия соединения.
-   Исправлено падение при разрушении карты.

### ❗️ Изменения, влияющие на обратную совместимость

-   Структура `ApiKeys` была удалена. Соответствующий параметр в `DGis.initialize` также был удален. Теперь нужно добавлять файл `dgissdk.key` в `assets` приложения.
-   Удалены методы `SearchQueryBuilder.setLocation` и `SuggestQueryBuilder.setLocation` - значение автоматически берется из источника геопозиции.
-   Удален метод `PackedSearchQuery.location`.
-   Удалены `SearchResultMarkerObject` и `SearchResultMarkerSource` для генерализации маркеров поисковой выдачи по причине отсутствия возможности динамически добавлять или удалять объекты. В качестве альтернативы пользователю предлагается самому реализовать генерализацию маркеров или воспользоваться кластеризацией.
-   При создании `MyLocationMapObjectSource` по умолчанию используется `SmoothMyLocationController` вместо `RawMyLocationController`.
-   `PersonalDataCollectionConsent` становится последним параметром в методе `DGis.initialize`.

### 🗺 Изменения в стилях карты

-   Изменения для нового навигатора: цвета/размеры пробок, маршрута, манёвров, новая модель стрелки.
-   Поддержка размещения объектов `SimpleMapObject` на этажах.

## v2.6.0

**Release Date:** 19.04.2022

### 🌟 Новые возможности

-   Отправка нового поля passedDistance в событиях статистики навигатора.

### 🛠 Исправления

-   Ускорено добавление сложных полигонов на карту.
-   Исправлено обновление пробок на маршруте.
-   Кэширование дорожных событий.
-   Исправлено падение при разрушении карты на Android 5.
-   Улучшен алгоритм обновления ETA на маршруте.
-   Обработка изменения сетевого соединения.
-   Исправлена работа `Channel` - теперь значения не могут приходить после закрытия соединения.

### ❗️ Изменения, влияющие на обратную совместимость

-   Методы `SearchQueryBuilder.setLocation` и `SuggestQueryBuilder.setLocation` помечены как устаревшие - значение автоматически берется из источника геопозиции.

## v4.0.0-alpha.1

**Release Date:** 04.04.2022

### 🌟 Новые возможности

-   Гибридный режим работы.
    -   Добавлена возможность скачать данные для работы карты, справочника и поиска проезда, которые в дальнейшем будут использоваться при отсутствии Интернет-соединения. Для скачивания данных о территориях и получении информации о них служит `TerritoryManager`.
    -   Карта по умолчанию работает в гибридном режиме - одновременно использует источники, созданные через `DGisSource.createOnlineDgisSource` и `DGisSource.createOfflineDgisSource`. Это можно изменить, указав при создании `MapOptions.sources`, например, использовать только online или только offline.
    -   Гибридный поисковик по справочнику - `SearchManager.createSmartManager` (но есть так же отдельные `createOnlineManager` и `createOfflineManager`).
    -   Поиск проезда (`TrafficRouter`) всегда гибридный - использует online/offline данные в зависимости от их доступности.
    -   С помощью `TerritoriesAlongRouteProvider` можно получить список территорий, через которые проходит маршрут.
-   Отображение этажных планов.
    -   Происходит автоматически при приближении карты к крупным зданиям (торговым центрам, аэропортам и т. д.).
    -   Для получения информации об этажных планах и их переключения служит `IndoorManager`.
    -   Есть готовый UI контрол для управления этажами - `IndoorControl`.
    -   Динамические объекты (`SimpleMapObject`) можно разместить на конкретном этажном плане с помощью параметра `levelId`.
-   Отображения всплывающих подсказок с полосностью над маршрутом навигатора.
    -   По умолчанию выключено. Включить можно, задав `RouteMapObjectDisplayFlag.LANES_BUBBLES` в `RouteMapObject.displayFlags`, `RouteMapSettings.onRouteDisplayFlags` или `RouteMapSettings.freeRoamDisplayFlags`.
    -   Позиции подсказок на маршруте можно получить с помощью `RouteMapObject.lanesCalloutPositions`.
-   Информация о событиях и пробках на маршруте в навигаторе - `Model.dynamicRouteInfo`. Для настройки параметров её обновления служит `NavigationManager.dynamicRouteInfoSettings`.
-   Настройка параметров отображения маршрута в навигаторе - `NavigationManager.routeMapSettings`.
-   Автоматический переход в режим Free Roam при сходе с маршрута.
-   Добавлены настройки поиска маршрута лучше - `NavigationManager.betterRouteProviderSettings`.
-   Добавлены поля с границами зоны действия знака полосности - `RouteLaneSign.signStartPoint`, `signPoint`, `signEndPoint`.
-   Добавлена опция "избегать лестниц" на пешеходных маршрутах - `PedestrianRouteSearchOptions.avoidStairways`.
-   Возможность настройки таймаута для HTTP запросов - `HttpOptions.timeout`.

### 🛠 Исправления

-   Исправлено обновление пробок на маршруте.
-   Кеширование данных Free Roam. Настроить параметры кеширования можно с помощью `NavigationManager.freeRoamSettings`.
-   Кэширование дорожных событий.
-   Исправлено падение при разрушении карты на Android 5.

### ❗️ Изменения, влияющие на обратную совместимость

Map-версия:

-   Класс `directory.DirectoryObjectId` переименован в `DgisObjectId`.
-   Вместо `MapOptions.source` теперь `MapOptions.sources` - список источников.
-   Удалены функции `serialize`, `deserialize` для `CameraPosition` вместо них нужно использовать новый механизм сериализации - `PackedMapState`.

Full-версия:

-   Удалены списки с информацией о маршруте в `RouteInfo` - `cameras`, `instructions`, `laneSigns` и т. д. и индексы текущих элементов - `Model.cameraIndexChannel`, `Model.instructionIndexChannel`. Вместо этого информацию необходимо получать непосредственно из маршрута и текущей позиции, например, получение ближайшей камеры - `Model.route.route.cameras.findNearForward(position)`.
-   Переименованы параметры поиска маршрута:
    -   `BicycleRouteSearchOptions.avoidUnderpasses` -> `avoidUnderpassesAndOverpasses`.
    -   `CarRouteSearchOptions.avoidFerry` -> `avoidFerries`.
    -   `TruckRouteSearchOptions actualWeight`, `maxPermissibleWeight` -> `actualMass`, `maxPermittedMass`.
-   Значение enum-a `RoadType.ROAD` разделено на подтипы `RoadType.HIGHWAY`, `RoadType.FEDERAL_ROAD` и др.
-   Метод `VoiceSelector.setVoice` заменен на свойство `voice`.

### 🗺 Изменения в стилях карты

-   Отображение этажных планов.
    -   Появились новые каталоги со слоями: "Площади этажей", "Площадники организаций", "Стены этажей", "Якоря организаций", "Достопримечательности этажей", "Подписи этажей".
    -   У всех слоёв в каталоге "3D дома", а также у слоя "3D модели" поменялось условие выбора данных.
-   Требуется перевыгрузка стилей из редактора для того, чтобы появились подсказки полосности.

## v2.5.0

**Release Date:** 23.03.2022

### 🌟 Новые возможности

-   Событие в статистике об изменение настроек навигатора во время ведения.
-   События в статистике навигатора о сходе с маршрута и возврате на него.

### 🛠 Исправления

-   Исправлена работа `Map.getRenderedObjects` с прозрачными полигонами.
-   Исправлено обновление пробочных данных в UI-модели навигатора (`RouteInfo.trafficRoute.traffic`).
-   Исправлен порядок наложения стрелок манёвров в навигаторе.
-   Велосипедные маршруты теперь проходят по тротуару, а не проезжей части.
-   Обработка нулевого идентификатора в методах `SearchManager.searchById`, `searchByDirectoryObjectId`.

### 🗺 Изменения в стилях карты

> [!NOTE]
>
> **Список изменений**
>
> ```
> "Океан"
> Для дневной и ночной темы размер шрифта на [z2:9.15 .. z4:12.5]
> отступы лейблинга для текста в ночной теме изменены с 10.1 до 20, теперь как в дневной теме
>
> "Крупное море"
> Для дневной и ночной темы размер шрифта на [z3:9.15 .. z5:10.85]
>
> "Малое море и крупное озеро"
> Для дневной и ночной темы размер шрифта на [z3.5:9.5 .. z6:11.65]
> отступы лейблинга для текста в дневной теме изменены с 40.1 до 20, теперь как в ночной теме
>
> "Малое озеро"
> Для дневной и ночной темы размер шрифта изменён на 9.15
> отступы лейблинга для текста в ночной теме изменены с 20 до 0, теперь как в дневной теме
>
> "Страны 2ГИС"
> Для дневной и ночной темы размер шрифта на [z2:10 .. z5:15]
> Для дневной и ночной темы отступы лейблинга изменены на 5
>
> "Крупные страны"
> Для дневной и ночной темы размер шрифта на [z2:10 .. z5:15]
>
> "Средние страны"
> Для дневной и ночной темы размер шрифта на [z2:10 .. z4:12.5]
> Для дневной и ночной темы отступы лейблинга изменены на 10
>
> "Малые страны"
> Для дневной и ночной темы размер шрифта изменён на 10.85
> Для дневной и ночной темы отступы лейблинга изменены на 5
>
> "Области"
> Для дневной и ночной темы размер шрифта на [z6:10.85 .. z9:16.65]
>
> "Средние города"
> Для дневной и ночной темы размер шрифта на [z6:10 .. z9:13.75]
>
> "Малые города"
> Для дневной и ночной темы размер шрифта на [z6:9.15 .. z9:12.9]
> Для ночной темы фильтр sublayer изменён на "City_small", теперь как в дневной теме
> Для ночной и дневной темы фильтр object_class изменён на "universe_city"
>
> "Региональные центры"
> Для дневной и ночной темы размер шрифта на [z4.5:9.15 .. z9:13.75]
>
> "Малые города 2ГИС"
> Для дневной и ночной темы размер шрифта на [z6:10 .. z9:13.75]
>
> "Крупные города"
> Для дневной и ночной темы размер шрифта на [z5:10 .. z9:15]
> Для дневной и ночной темы изменен размер иконки на 5.85
> Для ночной темы изменены отступы лейблинга на 20
>
> "Средние города 2ГИС"
> Для дневной и ночной темы размер шрифта на [z4:8.35 .. z9:15]
> Для дневной и ночной темы изменен размер иконки на 5.85
>
> "Крупные города 2ГИС"
> Для дневной и ночной темы изменен размер иконки на 5.85
> Для дневной и ночной темы изменён размер шрифта на [z3:8.35 .. z9:15]
> Для дневной и ночной темы изменены отступы лейблинга на 5
> Для ночной темы изменены фильтры выборки: sublayer = City_2gis_big, objectClass = universe_city_2gis, universe_city_2gis_rc, теперь как в дневной теме
>
> "Малые столицы"
> Для дневной и ночной темы изменен размер иконки на 7.5
> Для дневной и ночной темы изменен размер шрифта на [z6:11.65 .. z11:18.35]
> Для дневной темы изменены фильтры выборки, приведены в соответствие ночной теме
> Для дневной и ночной темы изменены отступы лейблинга на 4
>
> "Столицы"
> Для ночной темы изменены фильтры выборки, приведены в соответствие дневной теме
> Для дневной и ночной темы изменены размеры шрифта на [z3:9.15 .. z11:18.35]
> Для дневной и ночной темы изменен размер иконки на 7.5
>
> "Столицы 2ГИС"
> Для дневной и ночной темы диапазон изменены размеры шрифта на [z3:9.15 .. z11:18.35]
> Для дневной и ночной темы изменен размер иконки на 7.5
> Для дневной и ночной темы отступы лейблинга изменены на 4
>
> "Магистрали"
> Для ночной темы основание для логарифма интерполяции ширины изменено на 2, теперь как в дневной теме
>
> "Пешеходные дорожки"
> Для ночной темы изменена ширина на [z16.5:1.1 .. z19:3], также изменена интерполяция на линейную, теперь как в дневной теме
> Для ночной и дневной темы изменен фильтр по db_sublayer, добавлены "Pedestrian_road_park_footpath", "Pedestrian_road_park_path" и "Pedestrian_street"
>
> "Стрелки внутриквартальные"
> Для дневной темы изменён отступ от краев линии для размещения стрелок на 2, теперь как в ночной теме
> Для ночной темы изменён фильтр sublayer на Oneway_internal_road
>
> "Стрелки прочие"
> Для дневной темы изменён отступ от краев линии для размещения стрелок на 2, теперь как в ночной теме
> Для ночной темы фильтр sublayer приведён в соответствие дневной теме.
>
> "Стрелки магистралей"
> Для дневной темы отступ от краев линии для размещения стрелок изменен на 2, теперь как в ночной теме
>
> "Пробки подложка", "Пробки заливка уровень -3", "Пробки заливка уровень -2", "Пробки заливка уровень -1", "Пробки заливка уровень 0", "Пробки заливка уровень 1", "Пробки заливка уровень 2", "Пробки заливка уровень 3"
> Для ночной темы изменён тип анимации у сдвига линии, теперь линейная как в дневной теме.
>
> "Водный транспорт"
> Для ночной темы длина штриха изменена на [z14:2.3 .. z20:4.1], теперь как в дневной теме
>
> "Трамвай пунктир"
> Для ночной темы длина промежутка между штрихами изменена на [z15:8 .. z19:40.1], теперь как в дневной теме
>
> "Подъезды под домами"
> Для ночной темы размер иконки изменен на [z17:6 .. z18.5:11], теперь как в дневной теме
>
> "Подъезды над домами"
> Для ночной темы размер иконки изменен на [z17:6 .. z18.5:11], теперь как в дневной теме
>
> "Линия маршрута на метро подложка", "Линия маршрута на метро контур"
> В дневной теме из фильтров убран s_dvg_public_pedestrian_route_mobile
>
> "Смотровая площадка", "Памятник природы", "Водопад", "Вертолетная площадка", "Пляж", "Лыжная база", "Информация", "Сад", "Мост", "Лодочная станция", "Скейт-парк", "Спасатель", "Раздевалка", "Вода", "Каток", "Прокат зимнего инвентаря", "Деревья", "Аттракционы", "Руины", "Пейнтбол", "Сцена", "Танцпол", "Душевая кабина", "Ёлочный базар", "Вольер", "Усадьба", "Переезд", "Памятник", "Декоративное сооружение", "Беседка", "Буккроссинг", "Граффити", "Фонтан", "Место для выгула собак", "Тир", "Прокат инвентаря", "Детская площадка", "Картинг", "Туалет", "Спортивный инвентарь"
> Для дневной темы размер иконки изменен на [z14:12 .. z16:14], теперь как в ночной теме
>
> "Смотровая площадка", "Памятник природы", "Водопад", "Парк", "Пляж"
> Размеров шрифта изменён на 16
>
> "Парк"
> Для ночной темы размер иконки изменен на [z14:18 .. z18:24], теперь как в дневной теме
>
> "Вода" (POI)
> В дневной теме в фильтры добавлен "springs" в objectClass
>
> "Тир"
> В ночной теме заменена иконка на "poi_shootingrange", теперь как в дневной теме
>
> "Спортивный инвентарь"
> Для ночной и дневной темы изменены отступы лейблинга на 5
> Для дневной темы размер иконки изменен на [z14:12 .. z16:14], теперь как в ночной теме
>
> "Прочие подписи"
> Для ночной темы фильтр sublayer изменён на "Other_caption_point", теперь как в дневной теме
> Для ночной темы изменён минимальный зум на 15, теперь как в дневной теме
>
> "Прочие подписи вдоль линии"
> Для ночной и дневной темы изменён отступ от краев линии для размещения надписи на 5
> Для ночной и дневной темы изменено расстояние между дубликатами надписи вдоль линии на 1000
> Для ночной и дневной темы изменены дополнительные отступы лейблинга по краям на 5
> Для ночной и дневной темы изменён размер шрифта, теперь [z15.5:10 .. z18:14]
>
> "Специальные подписи вдоль линии"
> Для дневной темы явно указан шрифт Noto_Sans, теперь как в ночной теме
> Для ночной и дневной темы изменён отступ от краев линии для размещения надписи на 0
> Для ночной и дневной темы изменены дополнительные отступы лейблинга по краям на 8
> Для ночной темы изменено расстояние между дубликатами надписи вдоль линии на 200, как в дневной теме
>
> "Подписи рек"
> Для ночной темы изменён отступ от краев линии для размещения надписи на 0, теперь как в дневной теме
> Для ночной и дневной темы textDuplicationSpacing изменен на [z12:500 .. z18:1000]
>
> "Номера домов"
> Для ночной темы изменён минимальный зум на 15.3, теперь как в дневной теме
>
> "Банкомат"
> Для ночной темы изменён фильтр для sublayer, теперь "Low_zoom_poi_navigator", как в дневной теме
>
> "Магазин одежды", "Красота", "Кофейня", "Картинг", "Фитнес-клуб", "Бар", "Часовня", "Авиаклуб", "Автосервис", "Обувной магазин"
> Для ночной темы изменён фильтр sublayer, теперь "Low_zoom_poi", как в дневной теме
>
> "Детский сад", "Билетная касса", "Теннисный клуб", "Бассейн", "Каток", "Почта", "Образование", "Библиотека", "Церковь", "Синагога", "Дацан", "Мечеть", "Медицинское учреждение", "Санаторий", "Гостиница"
> Для ночной темы изменён фильтр sublayer, теперь "Medium_zoom_poi", как в дневной теме
>
> "Торговый центр", "Администрация", "Аптека", "Полиция"
> Для ночной темы изменён фильтр sublayer, теперь "Medium_zoom_poi_navigator", как в дневной теме
> Для ночной и дневной темы размер иконки изменён на [z14:18 .. z18:24]
>
> "Театр", "Кинотеатр", "Гольфклуб", "Ипподром", "Стадион", "Бизнес-центр"
> Для ночной темы изменён фильтр sublayer, теперь "High_zoom_poi", как в дневной теме
>
> "ТРЦ", "Заправочная станция", "Зарядная станция"
> Для ночной темы изменён фильтр sublayer, теперь "High_zoom_poi_navigator", как в дневной теме
>
> "Аэропорт"
> В каталоге "Иконки POI" для ночной темы размер шрифтов изменен на [z14.5:10.1 .. z18:12], теперь как в дневной теме
> В каталоге "Транспортные достопримечательности" для ночной и дневной темы изменён минимальный зум на 7.5
>
> "Ж/Д вокзал"
> В каталоге "Иконки POI" для ночной темы размер шрифтов изменен на [z14.5:10.1 .. z18:12], теперь как в дневной теме
> В каталоге "Транспортные достопримечательности" для дневной темы изменён на минимальный зум стал 7.5
>
> "Автовокзал"
> В каталоге "Иконки POI" для ночной темы изменён фильтр object_class, теперь "bus_station", как в дневной теме
> В каталоге "Транспортные достопримечательности"  для ночной и дневной темы изменён минимальный зум на 11
>
> "Порт"
> В каталоге "Иконки POI" для ночной темы размер иконок изменен на [z14:18 .. z18:24], теперь как в дневной теме
> В каталоге "Транспортные достопримечательности" для ночной и дневной темы изменён минимальный зум на 11
>
> "Ж/Д станции точка"
> Для дневной темы размер иконки изменен на 6, теперь как в ночной теме
>
> "Кресельный подъемник"
> Для ночной темы иконка заменена на "chairlift", теперь как в дневной теме
>
> "Бугельный подъемник"
> Для ночной темы иконка заменена на "bugel", теперь как в дневной теме
>
> "Тёмно-зелёная" из каталога "Иконки станций метро"
> Для ночной темы ширина иконки заменена на 12, теперь как в дневной теме
>
> "МЦД 1", "МЦД 2" из каталога "Иконки станций метро"
> Для ночной темы минимальный зум заменён на 12, теперь как в дневной теме
>
> "МЦД 1", "МЦД 2" из каталога "Иконки выходов метро"
> Для дневной темы ширина иконки из метро заменена на 22, теперь как в ночной теме
>
> "Бирюзовая", "Голубая", "Жёлтая", "Зелёная", "Коричневая", "Красная", "Оранжевая", "Серая", "Синяя", "Тёмно-зелёная", "Фиолетовая", "Серо-голубая", "МЦК", "Розовая" из каталога "Иконки выходов метро"
> Для дневной темы ширина иконки заменена на 15, теперь как в ночной теме
>
> "Салатовая" из каталога "Иконки выходов метро"
> Для ночной и дневной темы ширина иконки заменена на 15
>
> "Подписи городов с точками"
> Для ночной и дневной темы размер шрифтов заменён на [z6:11.5 .. z15:20]
> Для ночной и дневной темы отступы лейблинга заменены на 16
>
> "Подпись главного города"
> Для ночной темы размер шрифта изменён на [z0:10.1 .. z11:22 .. z11.9:22 .. z12:24], теперь как в дневной теме
> для ночной темы изменены отступы лейблинга на 30, теперь как в дневной теме.
>
> "Камера неизвестного назначения", "Камера контроля скорости" и другие в каталогах "Транспортные события на маршруте" и "Транспортные события на маршруте в режиме ведения"
> Для ночной темы изменены приоритет текста и приоритет иконок для лейблинга на 160, теперь как в дневной теме
>
> "Камера неизвестного назначения"
> В каталоге "Транспортные события на маршруте" для дневной темы изменены приоритеты текста и иконок для лейблинга на 160
>
> "Камера контроля скорости_80"
> В каталоге "Транспортные события на маршруте" для дневной темы фильтр sublayer изменён на "s_dvg_route_camera_80", теперь как в ночной теме
>
> "Камера контроля скорости" из каталога "Транспортные события на маршруте в режиме ведения"
> Для ночной темы размер иконки заменен на 28, теперь как в дневной теме
> Для ночной темы в фильтре условие для navigatorOn теперь как в дневной теме
>
> "Камера контроля скорости_100"
> В каталоге "Транспортные события на маршруте в режиме ведения" для дневной темы изменена точка привязки иконки на [0.4, 1], теперь как в ночной теме
>
> Изменён порядок отрисовок пробок, теперь они рисуются перед домами.
>
> В ночной теме слои (их два) "Линия активного подземного пешего маршрута копия" переименованы в "Линия активного подземного пешего маршрута"
>
> В ночной теме слой "Линия активного пешего маршрута копия" переименован в "Линия активного пешего маршрута"
>
> В ночной теме слой "Прочие подписи линия" переименован в "Прочие подписи вдоль линии"
>
> В ночной теме слой "Специальные подписи линия" переименован в "Специальные подписи вдоль линии"
>
> В ночной теме слой "Промышленная территорияя" переименован в "Промышленная территория"
>
> В ночной теме слой "Начало и конец платных дорог копия" переименован в "Начало и конец платных дорог"
>
> Добавлен слой "Автостанция" в дневной и ночной теме.
>
> У слоёв "Обувной магазин" и "Кинотеатр" в дневной теме изменился фильтр выборки данных
>
> У слоя "Камера контроля скорости" в каталоге “Транспортные события на маршруте” в дневной теме приоритет иконки изменён на 160
>
> У слоя "Камера неизвестного назначения" в каталоге "Транспортные события на маршруте в режиме ведения" в дневной теме приоритет иконки изменён на 160
>
> У слоя "Граффити" в ночной теме изменился размер иконки на z14:12 .. z16:14
>
> У всех слоёв в каталоге "Иконки POI" в ночной теме теперь размер иконки z14:18 .. z18:24
>
> У слоёв "Аэропорт", "Ж/Д вокзал", "Автовокзал", "Порт" в каталоге "Иконки POI" в ночной теме теперь цвет обводки rgba(255,255,255,0.5)
>
> Слои "Линия неактивного маршрута на авто" и "Линия неактивного маршрута на авто подложка" выделены в отдельный каталог "Линия неактивного маршрута на авто".
>
> У слоя "Камера контроля скорости" в каталоге "Транспортные события на маршруте в режиме ведения" приоритет иконки изменён на 160.
>
> Максимальный масштаб в редакторе — это строгая граница. Поскольку в Mobile SDK можно выставить z 20, и на некоторых широтах ему соответствует и style z 20, то объекты с проставленным максимальным масштабом 20 могут в такой ситуации скрыться. В связи с этим в редакторе теперь можно выставить максимальный масштаб больше 20, в шаблонах стилей для Mobile SDK во всех таких слоях проставлен максимальный масштаб 21.
>
> В ночной теме у всех слоёв в каталоге "Иконки POI" цвет обводки изменён на rgba(0,0,0,0.19).
> ```

## v2.4.2

**Release Date:** 16.03.2022

### 🛠 Исправления

-   Отключен `accessibility` в контроле копирайта.

## v2.4.1

**Release Date:** 11.03.2022

### 🛠 Исправления

-   Исправлено обновление пробок вдоль маршрута.
-   Поправлена ошибка при отправке статистики поиска проезда.

## v2.4.0

**Release Date:** 04.03.2022

### 🌟 Новые возможности

-   Добавлены предупреждения и ошибки в лог в случае, если заканчивается или закончился срок поддержки конкретной версии MobileSDK.
-   Поддержан фильтр `CarRouteSearchOptions.avoidFerry` на запрет паромных переправ.
-   При отправке статистики обрабатываются события:
    -   завершения запроса альтернативных маршрутов;
    -   изменения индекса следующей промежуточной точки маршрута;
    -   обновления динамической информации о маршруте.

### 🛠 Исправления

-   Исправлено падение, которое могло возникнуть при разрушении объекта карты.
-   Исправлена ошибка, при которой на маршрутах на общественном транспорте при отсутствии информации о вагонах было невалидное описание посадки в вагон.
-   Теперь при вызове `Camera.setPadding` и `Camera.setPositionPoint` с параметром `CameraPositionPointChangeBehaviour.KEEP_CAMERA` сбрасывается слежение за позицией.
-   Исправлена проблема отрисовки некоторых регионов.
-   Исправлена ошибка при отправке статистики, связанная с генерацией события после достижения конечной точки.
-   Теперь если отправили запрос на поиск нового маршрута, но до его получения вернулись на текущий маршрут, то отправляются запросы на маршрут лучше.

### ❗️ Изменения, влияющие на обратную совместимость

-   Теперь метод `TrafficRouter.findRoute` не кидает исключение, если маршруты не найдены, а возвращает пустой список.

## v1.6.18

**Release Date:** 25.02.2022

### 🛠 Исправления

-   Исправлено падение, которое могло возникнуть при разрушении объекта карты.

## v2.3.2

**Release Date:** 21.02.2022

### 🛠 Исправления

-   Исправлена отправка статистики о старте навигации.

## v2.3.0

**Release Date:** 10.02.2022

### 🌟 Новые возможности

-   Плавный перелет при активации слежения за геопозицией - `CameraBehaviour.transitionType` (по умолчанию `TransitionType.SMOOTH` - включено).
-   Возможность задания настроек, недоступных через API (например, URL-ов web-сервисов) - параметр `vendorConfig` в `DGis.initialize` - json-файл с настройками. Набор настроек на данный момент не документирован.
-   Автоматическое переключение на маршрут лучше, если пользователь продолжил движение по нему.
-   Отправка статистики о работе поиска проезда и навигации.
-   Текстовое описание вагонов, рекомендуемых для посадки - `PublicTransportInfo.boardingSuggest`. Например, "садитесь в первый вагон".
-   Отображение вагонов, рекомендуемых для посадки, в карточке маршрута (`PublicTransportCard`).
-   Информация о расписании действия дорожного события - `RoadEvent.schedule`.
-   Отображения расписания дорожного события в карточке события (`RoadEventCard`).
-   Вспомогательные методы `GeoPoint.isValid`, `GeoRect.isValid`, `GeoRect.contains`, `GeoRect.intersects`, `GeoRect.expand`.
-   Получение ограничивающего прямоугольника геометрии - `Geometry.bounds`, `GeometryMapObject.bounds`, `SimpleMapObject.bounds`.
-   Возможность получить текущий голос навигатора - `VoiceSelector.voice`.

### 🛠 Исправления

-   Оптимизация отображения пробок на карте.
-   Оптимизация добавления маршрута на карту.
-   Настройка громкости звука (`SoundNotificationSettings.notificationVolume`) теперь влияет лишь на навигатор, а не на системную громкость.
-   Исправлено определение маршрута лучше после схода с маршрута и возврата обратно.
-   Исправлено дрожания компаса.
-   Убрано ошибочное оповещение о плохом сигнале GPS при старте симуляции навигации (`NavigationManager.startSimulation`).
-   Исправлена ошибка в логе при задании `MapView.setTouchEventsObserver` во время жеста.

### ❗️ Изменения, влияющие на обратную совместимость

-   Параметр `accuracy` в `MagneticChangeListener.onValueChanged` теперь имеет тип `float` и означает среднеквадратичное отклонение угла.

## v1.6.15

**Release Date:** 24.01.2022

### 🛠 Исправления

-   Добавлено логирование позиции камеры в случае, если в методы `Camera.move`, `Camera.position` и `MapOptions.position` передать некорректное значение позиции.

## v1.6.14

**Release Date:** 10.01.2022

### 🛠 Исправления

-   Исправили падения в `MagneticHeadingProvider`, связанные с системным сигналом SIGABRT.
-   Исправили проблему, когда не загружались тайлы при включённом AdGuard VPN.
-   Исправили падения при считывании состояния сети.
-   Убрали запись ошибок в логи, когда объект карты разрушается сразу после создания.
-   Исправили падения в сетевом кэше.
-   Добавили логирование запроса при ошибках работы с сетью.
-   Убрали ошибки в логах при обработке тайлов карты.
-   Исправлены редкие падения при создании карты в разных потоках.
-   Исправлены ошибки в логах при добавлении маркера на карту.

## v2.2.0

**Release Date:** 29.12.2021

### 🌟 Новые возможности

-   Сохранение и восстановление маршрута и состояния навигатора - `PackedNavigationState`, `TrafficRoute.fromNavigationState`.
-   Добавлено свойство `PublicTransportTransfer.startPointName` - название точки начала участка маршрута.
-   Отображение номеров и цвета линий метро в карточке общественного транспорта (`PublicTransportCard`).

### 🛠 Исправления

-   Исправлено падение при изменении настроек масштабирование карты в навигаторе (`NavigationManager.zoomFollowSettings`).
-   Исправлена работа `PublicTransportInfo.color` для типов транспорта отличных от метро.
-   Исправлен цвет текста в `SpeedInfoControl` в темной теме.
-   Период обновления данных о пробках ограничен снизу 30-ю секундами.

### ❗️ Изменения, влияющие на обратную совместимость

-   Свойство `PublicTransportTransfer.waypointName` переименовано в `finishPointName`.

### 🗺 Изменения в стилях карты

-   Изменения для поиска проезда на общественном транспорте.
    
    -   В каталоге "Линия пешего маршрута" добавлены слои "Линия неактивного подземного пешего маршрута" (два слоя с одинаковым названием), "Линия неактивного пешего маршрута", "Линия активного подземного пешего маршрута" (два слоя), "Линия активного пешего маршрута", удалены слои "Линия подземного пешего маршрута" (два слоя) и "Линия пешего маршрута".
    -   В каталоге "Линия пешего маршрута в ведении" добавлены слои "Линия неактивного подземного пешего маршрута", "Линия неактивного пешего маршрута", "Линия активного подземного пешего маршрута", "Линия активного пешего маршрута", удалены слои "Линия подземного пешего маршрута", "Линия пешего маршрута".
    -   Слой "Стрелки манёвров мелкий масштаб в режиме ведения копия" переименован в "Стрелки манёвров мелкий масштаб в режиме ведения".
    -   Добавлен каталог со слоями "Линия маршрута на общественном транспорте".
-   Чтобы модели и здания не закрывали маршруты, каталоги "Пробки", "Линия пешего маршрута", "Линия пешего маршрута в ведении", "Линия маршрута на авто" перемещены выше. Теперь они находятся над слоем "3D модели".
    
-   Поправлено отображение стрелок — у слоёв "Стрелки прочие", "Стрелки магистралей" изменено условие выбора объектов (выберите JSON, чтобы посмотреть текущее условие и сравнить с условием в ваших стилях).
    
-   Для слоя "Остановка высадки Желтой ветки метро в активном состоянии" отключен лейбелинг (в шаблонах через добавление новой группы лейбелинга, но проще включить галочку "Оставить видимым при наложении на другие объекты").
    
-   У слоя "Генерализованный маркер" добавилась группа лейбелинга изображения "search\_marker\_icon", чтобы он не скрывался другими объектами.
    
-   Изменены несоответствия дневной и ночной тем.
    
    -   В дневной теме:
        -   Убран шрифт у слоёв "Смотровая площадка", "Памятник природы", "Водопад", "Парк", "Пляж".
        -   У слоёв "Детская площадка", "Спортивный инвентарь" minzoom изменён с 18 на 17.
        -   У слоёв "Сад", "Лыжная база" minzoom изменён с 12 на 14.
        -   У слоя "Трамвай пунктир" minzoom изменён с 16.5 на 15.5, чтобы соответствовало слою "Трамвай".
        -   У слоя "Камера контроля скорости\_100" отображение текста изменено с 17 на 16 zoom.
    -   В ночной теме:
        -   У слоя "Ж/Д линия" maxzoom изменён с 13.5 до 13, чтобы стыковалось с "Ж/Д пунктир".
        -   У слоёв "Лестницы", "Зебры" minzoom изменён с 16.5 на 16.
        -   У всех слоёв каталога "Плоские дома" maxzoom изменён с 20 на 16, чтобы не отображались одновременно с трёхмерными домами.
        -   У слоёв "Сады" и "Школы" в каталоге "Плоские дома" minzoom изменён с 15 на 14.
        -   У слоя "Территория парковки" minzoom изменён с 17.5 на 17.
        -   У слоя "Крупные города 2ГИС" minzoom изменён с 4 на 3.
        -   У слоя "Средние города 2ГИС" minzoom изменён с 6 на 4.
        -   У слоя "Малые города" minzoom изменён с 7 на 6.
        -   У слоёв "Крупные страны" и "Страны 2ГИС" maxzoom изменён с 8 на 6.
        -   Значение zoom'а в interpolate ширины линии слоя "Стрелки манёвров мелкий масштаб в режиме ведения" изменён с 19 на 20.
        -   Добавлены группы лейбелинга search\_marker\_icon и search\_marker\_text, и эти группы указаны в слое "Поисковой маркер".
        -   В слое "Поисковой маркер выделение" указаны группы лейбелинга "selection\_marker" и "selection\_marker\_text".
    -   Некоторые несоответствия тем возникли из-за использования диапазона из данных. Чтобы такого не случилось в будущем, все масштабы в шаблонах теперь заданы явно.

## v2.1.0

**Release Date:** 24.12.2021

### 🌟 Новые возможности

-   Добавлены перешеходные и велосипедные маршруты, а также маршруты на общественном траспорте.
-   Добавлена возможность отключения инструкций о завершении маршрута и о потере сигнала GPS.
-   В структуре `Location` появились 2 поля - название источника геопозиции `source` и временная точка, в которой была определена геопозиция, `timestamp`.
-   Класс `PackedMapState` для сериализации и десериализации состояния карты. Старые методы `serialize(cameraPosition:)` и `deserialize(positionString:)` помечены, как deprecated.
-   Класс `PackedSearchQuery` для сериализации и десериализации поискового запроса.
-   Добавлен метод `mapToScreen(geoPointWithElevation:)` в структуру `Projection`.
-   Реализован контрол отображения маршрутов на общественном транспорте.
-   Реализована отправка статистики для навигатора.

### 🛠 Исправления

-   Исправлена ошибка, когда при переходе из режима `FreeRoam` в режим навигации проигрывалась инструкция о перестроении маршрута.
-   Исправлено пропадание промежуточных точек при перестроении маршрута.
-   Добавлен таймер в 30 секунд на озвучивание инструкции о перестроении маршрута.
-   Исправлена работа с дорожными событиями для анонимных пользователей.
-   Убрано отображение контрола скорости для пешеходного и велосипедного маршрутов.
-   Убрано оповещение о плохом сигнале GPS при старте симуляции навигации.
-   Исправлена ошибка, при которой не загружались тайлы карты при включенном AdGuard VPN.
-   Оптимизировано отображение пробок на карте.
-   Исправлено падение при получении данных о сети.
-   Исправлено падение в `MagneticHeadingProvider`.

## v1.6.12

**Release Date:** 08.12.2021

### 🛠 Исправления

-   Исправили падения, связанные с системным сигналом SIGABRT.

## v2.0.0

**Release Date:** 02.12.2021

> [!NOTE]
>
> **Обновление с версии 1.x**
>
> Перед обновлением см. [инструкцию по миграции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/releases/migration#from-1-to-2).

### 🌟 Новые возможности

-   В результат поиска `SearchResult` добавлено поле `SearchResultType` - информация о типе результата.
-   В `SearchQueryBuilder` появилась возможность задавать фильтрацию через `SearchQueryBuilder.setDirectoryFilter(directoryFilter)` и сортировку через `SearchQueryBuilder.setSortingType(sortingType)`. На данный момент реализованы фильтрация по времени открытия (`открыто сейчас` и `открыто на конкретное время`) и сортировки по релевантности, по рейтингу и по расстоянию от текущего местоположения пользователя.
-   В `SearchQueryBuilder` появилась возможность задавать текущее положение пользователя для поискового запроса через `SearchQueryBuilder.setLocation(locationPoint)`.
-   У классов `GeoPoint` и `GeoPointWithElevation` добавлены методы `bearing(point)`, `distance(point)` и `move(bearing, meter)`.
-   Добавлено поле `RouteDistance.kilometers`.
-   Добавлена функция `TimePoint.now()`.

### 🛠 Исправления

-   Исправлено отображение камер на маршруте. Теперь камеры, которые ближе к началу маршрута, всегда отображаются приоритетнее, чем камеры, которые дальше.
-   Исправлено падение при работе `MyLocationController`.
-   Исправлена ошибка, при которой камеры в режиме `free roam` иногда отображались без учета просчета на 2 км вперед по направлению движения.

### ❗️ Изменения, влияющие на обратную совместимость

-   Изменена сигнатура методов `NavigationManager.start` и `NavigationManager.startSimulation`. Теперь они вместе с маршрутом принимают `RouteBuildOptions`.
-   Метод `Geometry.hasIntersection` переименован в `Geometry.intersects`.
-   В `ParkingPurpose` удалено состояние `TRUCK`. Вместо этого был добавлен флаг `ParkingInfo.forTruck`.
-   Функция `toMapGeometry(route: TrafficRoute)` заменена на функцию `toMapGeometry(geometry: GeoPointRouteAttribute)`.
-   Удалено поле `BetterRouteInfo.duration`. Вместо него добавлены `BetterRouteInfo.trafficRoute` и `BetterRouteInfo.startPoint`.
-   Структуры `DayTime`, `WeekDay`, `WeekTime` и `WeekTimeInterval` перемещены из `ru.dgis.sdk.road_events` в `ru.dgis.sdk`.
-   Добавлены классы `Route` и `Traffic`. У `TrafficRoute` вместо прошлого набора свойств теперь лишь `route` и `traffic`, через которые можно получить полную информацию о маршруте.
-   Удалены `BicycleRouteSearchOptions` и `PedestrianRouteSearchOptions` - перенесены на будущие релизы.
-   `RouteParams` переименован в `RouteEditorRouteParams`.

### 🗺 Изменения в стилях карты

-   В редакторе стилей на вкладке `Динамические объекты` у объекта `Радиус точности геопозиции` должен использоваться подслой `s_dvg_accuracy_circle` (если есть ещё 2 - это нормально, они оставлены для совместимости с первой версией).
-   У слоёв `Камера контроля скорости` в каталогах `Слой транспортных событий в режиме ведения`, `Слой транспортных событий`, `Транспортные события на маршруте в режиме ведения` и `Транспортные события на маршруте` поменялся масштаб отображения на 13-14.
-   Добавился слой `Территория парковки автосгенеренная для режима парковок`.
-   Удалён слой `Парковки`.
-   Добавились слои `Парковки с неизвестной ценой`, `Парковки для инвалидов`, `Парковки для резидентов`, `Парковки такси`, `Парковки бесплатные`.
-   В каталогах `Транспортные события на маршруте в режиме ведения` и `Транспортные события на маршруте` появились новые слои. Добавьте их в свои стили, чтобы продолжали отображаться камеры на маршруте, а также появились новые события.
-   Добавились каталоги со слоями `Слой транспортных событий в режиме ведения` и `Слой транспортных событий` для нового слоя дорожных событий.
-   Добавился каталог слоёв `Пузырьки парковок`, а также слои `Зона запрета парковки для включенного слоя парковки` и `Территория парковки для режима парковок`. Эти данные отображаются только в случае, когда у карты задан атрибут `parkingOn` со значением true.
-   Слой `Территория парковки` теперь отображается, когда у карты атрибут `parkingOn` отсутствует или выставлен в false.

## v1.6.10

**Release Date:** 25.11.2021

### 🛠 Исправления

-   Теперь создание карты с размером 0x0 валидно.
-   Исправлено падение при работе `MyLocationController`.

## v2.0.0-beta.8

**Release Date:** 18.11.2021

### 🌟 Новые возможности

-   Добавлены сбор и отправка данных о пробках во время навигации. По умолчанию включено, выключить можно с помощью `TrafficCollector.trafficCollectingAllowed`.
-   Данные о парковках в справочнике - `DirectoryObject.parkingInfo`.
-   Данные об отзывах в справочнике - `DirectoryObject.reviews`.
-   Данные о статусе работы в справочнике - `DirectoryObject.workStatus`.
-   События в статистике о создании и удалении источников карты.

### 🛠 Исправления

-   Зависание при плохом сетевом соединении.
-   Отображение дорожных событий в навигаторе.
-   Убрана задержка старта навигации.
-   Неправильное значение `Model.state` при переключении с режима free-roam на движение по маршруту.
-   Неправильный статус обновления макрографа - `RoadMacroGraph.info.updateStatus`.
-   Поведение в случае изменения размера карты во время перелета.
-   Поведение `Camera.padding` при маленьком размере карты.

### ❗️ Изменения, влияющие на обратную совместимость

-   Метод `LocaleManager.setOverridedLocales` переименован в `overrideLocales`.

### ❗️ Прочее

-   Требуется перевыгрузить стили из редактора. Исправляет отображение железных дорог, а также исправляет падение в одном из сценариев.

## v1.6.6

**Release Date:** 15.11.2021

### 🛠 Исправления

-   Исправлено зависание при плохом сетевом соединении.
-   Исправлено падение в загрузке тайлов карты.
-   Круг(`Circle`) мерцал при перемещении.

### ❗️ Прочее

-   Требуется перевыгрузить стили из редактора. Исправляет отображение железных дорог, а также исправляет падение в одном из сценариев.

## v2.0.0-beta.7

**Release Date:** 10.11.2021

### 🌟 Новые возможности

-   Добавлены подписи у маркеров дорожных событий.
-   Возможность включения/выключения озвучки инструкций, препятствий и подтипа дороги - `SoundCategory.INSTRUCTIONS`, `SoundCategory.OBSTACLES`, `SoundCategory.ROAD_SUBTYPES`.
-   Отправляем статистику о параметрах используемых карт - размер, DPI и т. д.

### 🛠 Исправления

-   Не озвучивались дорожные события, у которых не указана полоса.
-   Не позволяем масштабировать карту двойным нажатием, когда масштабирование отключено в настройках.
-   Круг(`Circle`) мерцал при перемещении.
-   Убрана озвучка лежачих полицейских (она и раньше не работала - нет таких звуков, вместо них была пустота).

## v2.0.0-beta.6

**Release Date:** 29.10.2021

### 🛠 Изменения

-   Получение фотографий дорожных событий - `RoadEvent.photos`.
-   Отображение фотографии в карточке дорожного события `RoadEventCard`.
-   Возможность создания дорожных событий - `RoadEventManager` с методами `createAccident`, `createCamera` и др.
-   Карточка создания дорожного события - `AddRoadEventCard`.
-   Возможность удалить дорожное событие - `RoadEvent.remover`.
-   Возможность совершать действия с дорожными событиями (подтвердить, опровергнуть, лайкнуть и т. д.) - `RoadEvent.availableActions`.
-   Улучшено описание дорожных событий-камер.
-   Исправлено отображение иконок двусторонних перекрытий - раньше отображалось лишь с одной стороны.
-   Возможность задать размер карты у функций вычисления позиции камеры - параметр `size` у `calcPosition` и `zoomOutToFit`.
-   Настройки маршрута `RouteMapObjectSource.routeSourceSettings`, `NavigationManager.routeSourceSettings`, с помощью которых можно задать параметры отображения стрелок манёвров.
-   Озвучивание перестроения маршрута в навигаторе.
-   Исправлено озвучивание сгруппированных камер - озвучивается лишь самая приоритетная.
-   Настройка громкости озвучки в навигаторе - `NavigationManager.soundNotificationSettings.notificationVolume`.
-   Неактивное состояние UI навигатора при отстутсвии GPS.
-   Исправлена ошибка при отправке статистики, при которой было мало событий `MapSource` с типом `2gis.online`.
-   Исправлено падение при использовании `LogSink`.
-   Исправлены потенциальные падения в обработке сетевых запросов.
-   Подробное логирование информации о сетевых запросах при уровне `LogLevel.VERBOSE`.

### ❗️ Изменения, влияющие на обратную совместимость

-   Класс `ScreenSize` перенесён из `ru.dgis.map` в `ru.dgis.common`.

## v1.6.5

**Release Date:** 29.10.2021

-   Исправлено падение при использовании `LogSink`.

## v1.6.4

**Release Date:** 29.10.2021

-   Исправлены потенциальные падения в обработке сетевых запросов.

## v1.6.3

**Release Date:** 26.10.2021

-   Исправлена ошибка при отправке статистики, при которой было мало событий `MapSource` с типом `2gis.online`.
-   Исправлено падение при работе `MyLocationController`.

## v2.0.0-beta.5

**Release Date:** 21.10.2021

### 🛠 Изменения

-   Исправлена ошибка при скачивании территорий.
-   Добавлена возможность обработки клика по дорожному событию на маршруте.
-   Поддержана отрисовка камер в режиме `FreeRoam` при использовании офлайн источника дорожного графа.
-   Исправлена ошибка, при которой не отображались камеры при первом построении маршрута.
-   Исправлено падение при работе `MyLocationController`.
-   Исправлены ошибки при отображении дорожных событий.
-   Исправлена ошибка, при которой не отображались иконки камеры контроля перекрестка.
-   Добавлена возможность отключать озвучку по типу через `NavigationManager.soundNotificationSettings.enabledSoundCategories`.

## v2.0.0-beta.4

**Release Date:** 14.10.2021

### 🛠 Изменения

-   Исправления в источнике дорожных событий (`RoadEventSource`).
-   Аттрибут `dgis_renderMode` у `MapView` для задания `MapOptions.renderMode`.
-   Исправлена работа suggest-ов для некоторых запросов.
-   Повторный поиск маршрута в навигаторе, если предыдущая попытка была неуспешной.
-   Возможность получить из модели навигатора текущую геопозицию, с которой работает навигатор - `Model.location`.
-   Исправление в озвучивании камер в навигаторе - теперь сообщается расстояние до камеры, а не до начала ее действия.
-   Дополнительное описание типа дороги - `RouteInfo.roadSubtypes`.
-   Дабавлены значения по умолчанию для параметров поиска маршрута на грузовом транспорте (`TruckRouteSearchOptions`).
-   Задание proxy для сетевых запросов - `HttpOptions.proxy`.

### ❗️ Изменения, влияющие на обратную совместимость

-   Исправления и изменение API пользовательских контроллеров камеры - теперь контроллер может быть лишь один, добавляется/удаляется методами `Camera.setCustomFollowController`/`Camera.removeCustomFollowController`.
-   `NavigationView` не создает маркер геопозиции на карте (`MyLocationMapObjectSource`), это нужно делать в пользовательском коде. Для перемещения маркера навигатора в создание источника необходимо добавить контроллер позиции, например, через `createSmoothMyLocationController()`.
-   `Model.routeInfo` переименовано в `Model.route`, `Model.currentRoutePosition` в `Model.routePosition`, вместо `Model.badLocation` теперь противоположное `Model.locationAvailable`, вместо `Model.currentSpeedChannel` теперь `Model.locationChannel.groundSpeed`.

### 🗺 Изменения в стилях карты

-   У слоёв "Камера контроля скорости" в каталогах "Слой транспортных событий в режиме ведения", "Слой транспортных событий", "Транспортные события на маршруте в режиме ведения" и "Транспортные события на маршруте" поменялся масштаб отображения на 13-14.
-   У слоёв "Территория парковки" и "Территория парковки для режима парковок" задан цвет для выделенного состояния
-   Добавился слой "Территория парковки автосгенеренная для режима парковок".
-   У слоёв в каталоге "Пузырьки парковок" приоритет иконки поднят до 1, чтобы они вытесняли обычные значки парковок
-   Удалён слой "Парковки".
-   Добавились слои "Парковки с неизвестной ценой", "Парковки для инвалидов", "Парковки для резидентов", "Парковки такси", "Парковки бесплатные".

## v2.0.0-beta.3

**Release Date:** 07.10.2021

-   Отображение дорожных событий на карте (не привязанных к конкретному маршруту) - `RoadEventSource`, `RoadEvent`, `RoadEventCard`.
-   Возможность задать пользовательский контроллер слежения камерой - `CustomFollowController`.
-   Исправлена регрессия: не работало перетаскивание маркеров без текста.
-   Отображение на карте начала и конца платных дорог.
-   Поддержка межрегионального офлайн поиска проезда.
-   Поддержка такси как отдельного вида транспорта - `TaxiRouteSearchOptions`.
-   Поддержка пропусков для грузового транспорта - `TruckRouteSearchOptions.passId`, `TrafficRoute.truckPassZoneIds`.
-   Исправлено озвучивание дополнительного манёвра в навигаторе.
-   Озвучивание аварий и дорожных работ в навигаторе.
-   Голосовое оповещение о промежуточных точках в навигаторе.
-   Исправление в притяжке к дорожному графу в навигаторе при нулевой скорости.
-   Отображение следующего манёвра и номера съезда в UI навигатора.
-   Возможность настроить цвета стандартного UI навигатора, для этого нужно задать у `NavigationView` тему, отнаследованную от `"DGisTheme.Navigation"`.
-   _Изменения, влияющие на обратную совместимость в API навигатора._ Информация о маршруте - `RoadTypeInfo`, `TransportTypeInfo`, `RoadSurfaceInfo`, `SpeedLimitInfo`, `RoadNameInfo`, `TollInfo` - теперь расположена в `RouteInfo` в виде списков, текущее зачение можно получить из них, обратившись по соответствующему индексу в `navigation.Model` - `Model.roadTypeIndex`, `Model.transportTypeIndex` и т. д.
-   Изменения в стилях карты:
    -   _Ломающее изменение._ В каталогах "Транспортные события на маршруте в режиме ведения” и "Транспортные события на маршруте” появились новые слои. Добавьте их в свои стили, чтобы продолжали отображаться камеры на маршруте, а также появились новые события.
    -   Добавились каталоги со слоями "Слой транспортных событий в режиме ведения” и "Слой транспортных событий” для нового слоя дорожных событий
    -   Добавился каталог слоёв "Пузырьки парковок", а также слои "зона запрета парковки для включенного слоя парковки” и "Территория парковки для режима парковок". Эти данные отображаются только в случае, когда у карты задан атрибут parkingOn со значением true.
    -   Слой "Территория парковки". теперь отображается, когда у карты атрибут parkingOn отсутствует или выставлен в false.

## v2.0.0-beta.2

**Release Date:** 28.09.2021

-   Исправлен баг с низкой производительностью карты при большом масштабе.
-   Исправлена гонка в `RouteMapObject`, что могло приводить к его неправильному отображению.
-   Добавлено отображение на карте и озвучка новых типов камер.
-   Добавлено свойство `Camera.size` - размер области просмотра в пикселях.
-   _Изменения, влияющие на обратную совместимость_ в API навигатора:
    -   свойство `Model.maneuverInstructionIndex` переименовано в `instructionIndex`;
    -   `RoadRule` перемещен из `dgis.sdk.navigation` в `dgis.sdk.routing`;
    -   Для получения информации о инструкциях навигатора служит `RouteInfo.instructions`, получить название манёвра из которых можно с помощью функции `getInstructionManeuver`
-   Исправлено слежение за геопозицией при использовании навигатора с несколькими картами одновременно.
-   Убран лишний переход `Model` в состояние `State.DISABLED` при перепоиске маршрута.
-   _Ломающее изменение._ Вместо свойств `HttpOptions.userSslCerts`, `HttpOptions.disableSystemSslCerts` теперь свойство `HttpOptions.certificates`, позволяющее задать список сертификатов.

## v1.6.2

**Release Date:** 23.09.2021

-   Исправлены проблемы, которые возникли после доработки перемещения маркеров без текста - медленно работали статичные маркеры без текста и для маркеров без текста не устанавливалась прозрачность.
-   Обновлен размер логотипа 2ГИС на карте.
-   Исправлена проблема, когда при задании угла наклона при создании карты, угол наклона сбрасывался при любом изменении карты.

## v2.0.0-beta.1.2

**Release Date:** 23.09.2021

-   Исправлены проблемы, которые возникли после доработки перемещения маркеров без текста - медленно работали статичные маркеры без текста и для маркеров без текста не устанавливалась прозрачность.
-   Обновлен размер логотипа 2ГИС на карте.
-   Исправлена проблема, когда при задании угла наклона при создании карты, угол наклона сбрасывался при любом изменении карты.

## v1.6.0

**Release Date:** 21.09.2021

-   Существенно ускорено перемещение маркеров без текста.  
    **Важно:** необходимо переэкспортировать стиль из редактора стилей, без этого маркеры не будут отображаться.
-   Изменена логика кластеризации - в качестве центра кластера берется центр масс подкластеров предыдущего уровня.
-   Исправлена ошибка, когда в режиме кластеризации при удалении маркера удалялись соседние близко расположенные маркеры.
-   Исправлена работа `SuggestQueryBuilder.setSuggestorType` - ранее эта опция не влияла на результат.

## v2.0.0-beta.1

**Release Date:** 21.09.2021

-   Существенно ускорено перемещение маркеров без текста.  
    **Важно:** необходимо переэкспортировать стиль из редактора стилей, без этого маркеры не будут отображаться.
-   Изменена логика кластеризации - в качестве центра кластера берется центр масс подкластеров предыдущего уровня.
-   Исправлена ошибка, когда в режиме кластеризации при удалении маркера удалялись соседние близко расположенные маркеры.
-   Добавлен контрол компаса - `CompassControl`.
-   Добавлен контрол позволящий управлять padding-ом карты из верстки - `MapPaddingControl`.
-   Исправлена работа `SuggestQueryBuilder.setSuggestorType` - ранее эта опция не влияла на результат.
-   Добавлены свойства `TrafficRoute.startPoint`, `TrafficRoute.finishPoint` - начальная и конечная точка маршрута.
-   Добавлены настройки управления масштабированием в навигаторе - `NavigationManager.zoomFollowSettings`.
-   Добавлены настройки обновления пробочных данных в навигаторе - `NavigationManager.trafficSettings`.
-   _Ломающее изменение_. `NavigationView` теперь не создает `NavigationManager`, его нужно задавать снаружи через свойство `navigationManager`.
-   UI навигатора локализован на русский и английский.
-   В UI навигатора добавлены контролы управления картой.
-   Добавлена нотификация в UI о состоянии навигатора - перепоиск, отсутствие сигнала GPS.
-   Новый дизайн контролов навигации в режиме Free Roam.
-   Переключение между временем прибытия и временем до прибытия в `RemainingRouteInfoControl`.
-   `BetterRoutePromptControl` при отсутствии с ним взаимодействия переходит в свернутое состояние.

## v1.5.0

**Release Date:** 07.09.2021

-   Исправлена проблема смены иконки у маркера через `Marker.icon`, при которой до появления нового загруженного изображения отрисовывалась пустая иконка. Теперь до загрузки нового изображения отображается старое.
-   Доработана отрисовка перекрытий на дороге поверх пробок.

## v2.0.0-alpha.8

**Release Date:** 03.09.2021

-   Навигатор автоматически меняет zoom-уровень карты в зависимости от скорости (пока что без возможности настройки).
-   Исправлено отображение пробок на карте при максимальных значениях zoom-уровня.
-   Исправлена проблема смены иконки у маркера через `Marker.icon`, при которой до появления нового загруженного изображения отрисовывалась пустая иконка. Теперь до загрузки нового изображения отображается старое.
-   Переделан расчет зоны действия камеры на маршруте.
-   Сделано исправление ошибки, при которой слежение за позицией включается не сразу при старте навигации.
-   В базовых UI контрола навигатора поддержаны различные режимы работы навигатора, такие как `RouteSearch`, `Finished`, `Disabled`.
-   Доработана отрисовка перекрытий на дороге поверх пробок.
-   _Ломающее изменение_. Класс `RouteSearchOptions` был заменён на variant, который может содержать один из конкретных классов - `CarRouteSearchOptions`, `PedestrianRouteSearchOptions`, `BicycleRouteSearchOptions`, `PublicTransportRouteSearchOptions` или `TruckRouteSearchOptions`.
-   _Ломающее изменение_. Был удален enum `RoutingType`. Вместо него стоит использовать `RouteSearchOptions`.
-   _Ломающее изменение_. У класса `NavigationManager.uiModel` удален канал `distanceCountersChannel`. Вместо него теперь нужно использовать `currentRoutePositionChannel` для расчета оставшегося расстояния до ближайшего манёвра или до конца маршрута. Классы `DistanceCounters` и `HumpPoint` были удалены. Добавлен класс `IntermediatePoint`, описывающий промежуточную точку на маршруте. Информацию о текущей позиции на маршруте содержит новый класс `RoutePosition`.
-   _Ломающее изменение_. Удален класс `TrafficManager`. Класс `TrafficScore` переименован в `TrafficScoreProvider` и становится основным классом для работы с пробками. Класс `TrafficScoreValue` переименован в `TrafficScore`.
-   _Ломающее изменение_. Поменялись базовые стили. В редакторе стилей на вкладке `Динамические объекты` у объекта `Радиус точности геопозиции` должен использоваться подслой `s_dvg_accuracy_circle` (если есть ещё 2 - это нормально, они оставлены для совместимости с первой версией).

## v2.0.0-alpha.7

**Release Date:** 26.08.2021

-   Исправлена проблема, при которой `MapObjectManager.removeObject` не отрабатывал, если параллельно у удаляемого объекта изменять атрибуты.
-   Доработана кластеризация, формируемая через `MapObjectManager.withClustering`. Теперь при удалении маркеров из `MapObjectManager` позиция кластеров корректируется в случае, если был удален кластерообразующий маркер.
-   Теперь `CameraPositionPoint` учитывается при расчете позиции камеры `CameraPosition` с помощью функции `calcPosition`.
-   _Ломающее изменение_. Доработано отображение маркера текущего местоположения - теперь иконку с направлением можно рисовать всегда, независимо от режима навигации. В случае использования кастомных стилей, в редакторе стилей нужно поправить динамические объекты текущего местоположения следующим образом:
    1.  У `Маркер на авто` и `Маркер на авто, устаревшая позиция` в пункте `Видимость` перевести тумблер `Режим навигатора` и выбрать пункт `Включен`.
    2.  У `Маркер с направлением`, `Маркер без направления` и `Маркер без направления, устаревшая позиция` в пункте `Видимость` перевести тумблер `Режим навигатора` и выбрать пункт `Выключен`.
-   Контрол о проезде зоны действия камеры - `CameraControl`
-   Исправлено зависание в `TrafficSource`
-   Исправления в притяжке к маршруту в режиме Free Roam
-   Исправлено падение при создании большого количества маркеров с установленной `userData`

## v1.4.1

**Release Date:** 25.08.2021

-   Поправили конфиг ProGuard для корректной сборки

## v1.4.0

**Release Date:** 24.08.2021

-   Исправлена проблема, при которой `MapObjectManager.removeObject` не отрабатывал, если параллельно у удаляемого объекта изменять атрибуты.
-   Доработана кластеризация, формируемая через `MapObjectManager.withClustering`. Теперь при удалении маркеров из `MapObjectManager` позиция кластеров корректируется в случае, если был удален кластерообразующий маркер.
-   Теперь `CameraPositionPoint` учитывается при расчете позиции камеры `CameraPosition` с помощью функции `calcPosition`.
-   _Ломающее изменение_. Доработано отображение маркера текущего местоположения - теперь иконку с направлением можно рисовать всегда, независимо от режима навигации. В случае использования кастомных стилей, в редакторе стилей нужно поправить динамические объекты текущего местоположения следующим образом:
    1.  У `Маркер на авто` и `Маркер на авто, устаревшая позиция` в пункте `Видимость` перевести тумблер `Режим навигатора` и выбрать пункт `Включен`.
    2.  У `Маркер с направлением`, `Маркер без направления` и `Маркер без направления, устаревшая позиция` в пункте `Видимость` перевести тумблер `Режим навигатора` и выбрать пункт `Выключен`.

## v1.3.1

**Release Date:** 17.08.2021

-   Исправлено падение в `NetworkConnectionManager`.

## v2.0.0-alpha.6

**Release Date:** 13.08.2021

-   Добавлена возможность настройки пешеходной озвучки маршрута при навигации.
-   В `NavigationManager.uiModel` добавлен канал `navigationActiveChannel`, который возвращает два состояния - `active` и `inactive`. Второе состояние выставляется, когда пользователь закончил движение на автомобиле, и навигатор можно выключить.
-   Исправлено падение при параллельном изменении позиции маркера и переинициализации `MapObjectManager`.
-   Исправлена ошибка, при которой переставала работать кластеризация при малых значениях zoom-уровня (0 или 1).
-   Исправлено некорректное поведение при клике в кластер при отображении кластеризации.
-   Исправлена ошибка, при которой карта в неинтерактивном режиме все равно оставалась кликабельной.
-   Убрано исключение при повторных удалениях подписок к каналам `Channel`.

## v1.3.0

**Release Date:** 12.08.2021

-   Исправлено падение при параллельном изменении позиции маркера и переинициализации `MapObjectManager`.
-   Исправлена ошибка, при которой переставала работать кластеризация при малых значениях zoom-уровня (0 или 1).
-   Исправлено некорректное поведение при клике в кластер при отображении кластеризации.
-   Исправлена ошибка, при которой карта в неинтерактивном режиме все равно оставалась кликабельной.
-   Убрано исключение при повторных удалениях подписок к каналам `Channel`.

## v2.0.0-alpha.5

**Release Date:** 06.08.2021

-   Исправлена проблема в навигаторе, при которой в режиме навигации происходили продолжительные фризы, а маркер позиции имел некорректное направление и смещался в случайное положение.
-   В `MapObjectManager` появился метод `clusteringObjects(сameraPosition)` для получения объектов кластеризации для заданной позиции камеры. Метод возвращает как кластеры `SimpleClusterObject`, так и маркеры `Marker`.
-   С помощью объекта `SimpleClusterObject` теперь можно изменять атрибуты кластера также, как и атрибуты маркеров `Marker`, за исключением позиции кластера.
-   Исправлена утечка памяти при удалении карты.
-   Исправлена проблема, при которой невозможно было выбрать маршрут при максимальных значениях zoom-уровня.
-   Убрали подвисание слежения за текущей позицией при смене длительности анимации в навигаторе.

## v1.2.0

**Release Date:** 05.08.2021

-   В `MapObjectManager` появился метод `clusteringObjects(сameraPosition)` для получения объектов кластеризации для заданной позиции камеры. Метод возвращает как кластеры `SimpleClusterObject`, так и маркеры `Marker`.
-   С помощью объекта `SimpleClusterObject` теперь можно изменять атрибуты кластера также, как и атрибуты маркеров `Marker`, за исключением позиции кластера.
-   Исправлена утечка памяти при удалении карты.

## v2.0.0-alpha.4

**Release Date:** 28.07.2021

-   В классе `RouteMapObject` добавлен канал `calloutPositionChannel` с позицией баблика над маршрутом.
-   В структуру `Camera`, которую возвращает `NavigationManager`, добавлено поле `range` - информация о радиусе действия камеры.
-   Была разделена озвучка навигатора в зависимости от типа маршрута - пешеходный/велосипедный/автомобильный.

## v1.1.0

**Release Date:** 28.07.2021

-   Исправлена ошибка, когда через `MapObjectManager` добавляется на карту маркер до полной загрузки изображения.
    
-   Обновлен логотип 2ГИС + СБЕР на карте.
    
-   Оптимизация создания/удаления `MapTextureView`.
    
-   Исправлена ошибка, при которой карта не обновлялась, когда удалялись маркера при кластеризации через `MapObjectManager`.
    
-   Теперь события в `MapEventProcessor` не обрабатываются, если карта не интерактивна.
    
-   Обновлены общие стили:
    
    1.  В редактор перенесены:
        
        A. Стрелки манёвров (Линия маршрута на авто => 4 слоя `Стрелки манёвров*`).
        
        B. Начальная, конечная, промежуточная точка маршрута, а также точка соединения разных частей маршрутов (слои `Точка Б`, `Точка А`, `Соединительные точки`, `Промежуточные точки` в каталоге `Динамические объекты`).
        
        C. Маркеры поисковой выдачи (слои `Поисковой маркер выделение`, `Поисковой маркер`, `Генерализованный маркер` в каталоге `Динамические объекты`).
        
        D. Объекты на маршруте (слои в каталогах `TUGC на маршруте в режиме ведения` и `TUGC на маршруте`).
        
        E. Пешеходные части маршрутов (слои в каталогах `Линия пешего маршрута в ведении` и `Линия пешего маршрута`).
        
        F. Маркер геопозиции для пешеходного режима (слои `Маркер с направлением`, `Маркер без направления`, `Устаревший маркер без направления` в каталоге `Динамические объекты`).
        
        Теперь эти объекты настраиваются из редактора и не отображаются безусловно поверх всего. Слои нужно скопировать в свои стили и расположить в аналогичном порядке, чтобы все объекты отображались с новой версией SDK корректно. Для копирования слоя можно выделить нужные слои, нажать `Ctrl+C/Cmd+C` и открыть _в том же окне_ другой стиль.
        
    2.  Удалён слой `Маркер пешком`. Его также нужно удалить в собственных стилях.
        
    3.  Изменены слои для отображения подъездов (слои `Подъезды над домами` и `Подъезды под домами`). Теперь данные задаются не через JSON, а выбраны правильные слои во вкладке `Данные`. Также в ночной теме у подъездов под домами убран шрифт, чтобы они отображались без подписей. Нужно внести аналогичные изменения в собственных стилях.
        
    4.  В ночную тему в каталог `Подписи гео объектов` добавлены слои `Подписи горных хребтов` и `Подписи платформ`, а в каталог `Достопримечательности` — слой `Граффити`.
        
    5.  В дневную тему в каталог `Достопримечательности` добавлены слои `Ёлочный базар`, `Полиция`, `Душевая кабина`, `Танцпол`.
        
    6.  Изменены слои в каталоге `Дороги`, требуется их обновить в собственных стилях.
        

## v2.0.0-alpha.3

**Release Date:** 23.07.2021

-   Исправлена проблема с ведением по длинному маршруту: обновление маркера геопозиции и всей карты происходило рывками. Теперь обновление карты происходит плавно.
    
-   Исправлена ошибка, когда через `MapObjectManager` добавляется на карту маркер до полной загрузки изображения.
    
-   Обновлен логотип 2ГИС + СБЕР на карте.
    
-   Оптимизация создания/удаления `MapTextureView`.
    
-   Исправлена ошибка, при которой карта не обновлялась, когда удалялись маркера при кластеризации через `MapObjectManager`.
    
-   Теперь события в `MapEventProcessor` не обрабатываются, если карта не интерактивна.
    
-   Обновлены общие стили:
    
    1.  В редактор перенесены:
        
        A. Стрелки манёвров (Линия маршрута на авто => 4 слоя `Стрелки манёвров*`).
        
        B. Начальная, конечная, промежуточная точка маршрута, а также точка соединения разных частей маршрутов (слои `Точка Б`, `Точка А`, `Соединительные точки`, `Промежуточные точки` в каталоге `Динамические объекты`).
        
        C. Маркеры поисковой выдачи (слои `Поисковой маркер выделение`, `Поисковой маркер`, `Генерализованный маркер` в каталоге `Динамические объекты`).
        
        D. Объекты на маршруте (слои в каталогах `TUGC на маршруте в режиме ведения` и `TUGC на маршруте`).
        
        E. Пешеходные части маршрутов (слои в каталогах `Линия пешего маршрута в ведении` и `Линия пешего маршрута`).
        
        F. Маркер геопозиции для пешеходного режима (слои `Маркер с направлением`, `Маркер без направления`, `Устаревший маркер без направления` в каталоге `Динамические объекты`).
        
        Теперь эти объекты настраиваются из редактора и не отображаются безусловно поверх всего. Слои нужно скопировать в свои стили и расположить в аналогичном порядке, чтобы все объекты отображались с новой версией SDK корректно. Для копирования слоя можно выделить нужные слои, нажать `Ctrl+C/Cmd+C` и открыть _в том же окне_ другой стиль.
        
    2.  Удалён слой `Маркер пешком`. Его также нужно удалить в собственных стилях.
        
    3.  Изменены слои для отображения подъездов (слои `Подъезды над домами` и `Подъезды под домами`). Теперь данные задаются не через JSON, а выбраны правильные слои во вкладке `Данные`. Также в ночной теме у подъездов под домами убран шрифт, чтобы они отображались без подписей. Нужно внести аналогичные изменения в собственных стилях.
        
    4.  В ночную тему в каталог `Подписи гео объектов` добавлены слои `Подписи горных хребтов` и `Подписи платформ`, а в каталог `Достопримечательности` — слой `Граффити`.
        
    5.  В дневную тему в каталог `Достопримечательности` добавлены слои `Ёлочный базар`, `Полиция`, `Душевая кабина`, `Танцпол`.
        
    6.  Изменены слои в каталоге `Дороги`, требуется их обновить в собственных стилях.
        

## v2.0.0-alpha.2

**Release Date:** 13.07.2021

-   Поиск пешеходных маршрутов - `RoutingType.PEDESTRIAN`, `RouteInfo.pedestrianObstacles`
-   Поиск маршрутов на общественном транспорте - `RoutingType.PUBLIC`, `TrafficRoute.publicTransport`
-   Возможность выбора голоса навигатора - `NavigationManager.voiceSelector`, `VoiceManager`
-   Скачивание offline-территорий - `TerritoryManager`
-   Управление этажными планами - `Map.indoorManager`
-   Получение и установка уровня отрисовки объектов карты - `SimpleMapObject.zIndex`
-   Возможность указать, какие части маршрута отображаются на карте - `RouteMapObject.displayFlags`
-   Получение изображений полосности - `getLanesControlImages`
-   Обновление маркера местоположения в навигаторе при сходе с маршрута
-   Обновленный copyright на карте
-   _Ломающее изменение:_ В `RouteInfo` вместо длины маршрута теперь маршрут(`TrafficRoute`) целиком

## v1.0.1

**Release Date:** 09.07.2021

🎉 Первый публичный релиз! 🎉

-   _Ломающее изменение:_ Изменено разбиение по пакетам - удален `ru.dgis.sdk.context`, его содержимое расположено в `ru.dgis.sdk`
-   Кластеризация для `Marker`\-ов - `MapObjectManager.withClustering`, `SimpleClusterRenderer`, `SimpleClusterOptions`
-   Уменьшен размер map-сборки - убрали работу с offline справочником и картой
-   UI контрол пробок - `TrafficControl`
-   Задание частоты обновления карты в режиме энергосбережения - `MapOptions.powerSavingMaxFps`
-   Задание расположения надписи относительно маркера - `TextStyle.textPlacement`, `TextStyle.textOffset`
-   Возможность задать обработчик при нажатии на копирайт - `MapView.setUriOpener`
-   _Ломающее изменение:_ Функция `toMapGeometry(trafficRoute, routePoint)` переименована в `remainingRouteGeometry`
-   Оптимизация работы с сетевыми соединениями

## v0.16.1

**Release Date:** 07.06.2021

-   Обновлены стандартные стили карты - исправлены размеры надписей и иконок

## v0.16.0

**Release Date:** 03.06.2021

-   Возможность задания порядка отображения объектов карты - `MarkerOptions.zIndex`, `PolygonOptions.zIndex`, и тд.
-   Возможность отключения анимации появления/исчезновения маркеров `MarkerOptions.animatedAppearance`
-   Учет локалей при отображении карты и поиске, возможность задания локалей, отличных от системных - `LocaleManager.setOverridedLocales`
-   Возможность определения геометрии оставшейся части маршрута - `toMapGeometry(trafficRoute, currentRoutePoint)`
-   _Ломающее изменение:_ Вместо `MapOptions.style` теперь `MapOptions.styleFile`, что позволяет задать стиль синхронно. Методы `StyleBuilder.loadStyleFromXxx` заменены на `StyleBuilder.loadStyle(styleFile)`
-   _Ломающее изменение:_ Удален устаревший класс `MarkerBuilder`, вместо него нужно использовать `Marker`, `MapObjectManager`
-   _Ломающее изменение:_ Изменена размерность `LogicalPixel` - теперь они совпадают с `dp` (в дюйме 160 логических пикселей). Это приводит к изменению размеров объектов карты, нужно заново настроить стили, зато карта в приложении выглядит так же, как в редакторе
-   Скрыты классы предназначенные для внутреннего использования
-   Исправлено отображение карты при нулевом z-уровне

## v0.15.1

**Release Date:** 27.05.2021

-   Исправлена обработка долгого нажатия на карту - `TouchEventsObserver.onLongTouch`

## v0.15.0

**Release Date:** 25.05.2021

-   Возможность задания угла наклона камеры в зависимости от масштаба - `ZoomToTiltRelation`, `Camera.zoomToTiltRelation`
-   Проверка пересечения геометрий - `Geometry.hasIntersection`
-   Возможность задать пользовательский обработчик логирования - `LogOptions.customSink`
-   Возможность задать пользовательский обработчик жестов - `MapGestureRecognitionEngine`, `MapView.useCustomGestureRecognitionEngine`
-   Режим масштабирования карты теперь задается через `GestureManager.setSettingsAboutMapPositionPoint` и влияет на все жесты
-   Признак, что первый элемент поисковой выдачи пригоден для непосредственного использования - `SearchResult.autoUseFirstResult`
-   Изменение интерфейса `MapObjectManager` - конструкторы `Marker`, `Polygon` и тд. вместо `MapObjectManager.createMarker/createPolygon`, методы `MapObjectManager.addObject/addObjects/removeObject` и др.
-   Изменён порядок параметров в `calcPosition` и `zoomOutToFit`
-   `DataCollectStatus` переименован в `PersonalDataCollectionConsent`
-   Упрощена инициализация SDK из Java - некоторые параметры `DGis.initialize` стали опциональными
-   Исправление в кешировании тайлов карты

## v0.14.0

**Release Date:** 05.05.2021

-   Исправлена ошибка при добавлении маркера - по умолчанию, он направлен вверх экрана независимо от поворота карты.
-   _Ломающее изменение_. Изначальный поворот маркера (`MarkerOptions.iconMapDirection`) и поворот существующего маркера (`Marker.iconMapDirection`) теперь optional.

## v0.13.0

**Release Date:** 30.04.2021

-   Исправлено промаргивание карты черным цветом при ее создании
-   Возможность задать поворот маркера `MarkerOptions.iconMapDirection`, `Marker.iconMapDirection`
-   В копирайте на карте по умолчанию не отображается версия SDK, чтобы включить нужно задать `MapView.showApiVersionInCopyrightView = true`
-   Информация о положении камер в навигаторе - `Camera.geoPoint, Camera.bearing`
-   Возможность задать `positionPoint` в функциях `calcPosition` и `zoomOutToFit`
-   Функции для создания объектов заменены на конструкторы `createMapObjectManager` -> `MapObjectManager`, `Geometry.createPoint` -> `PointGeometry` и т. д.

## v0.12.1

**Release Date:** 23.04.2021

-   исправлен учет масштаба карты
-   минимальный масштаб (`CameraZoomRestrictions.minZoom`) теперь по умолчанию - 2
-   убрано вытеснение маркеров друг другом
-   исправление в обработке статистики

## v0.12

**Release Date:** 22.04.2021

-   возможность использования SVG изображений для маркеров - `imageFromAsset(context, "some.svg"), imageFromSvg(context, svgData)`
-   исправлены падения при оптимизации кода с помощью ProGuard
-   исправлен учет видимости полилинии `PolylineOptions.visible, Polyline.isVisible`
-   добавили сбор анонимной статистики использования, по умолчанию включено (параметр `dataCollectStatus` в `DGis.initialize`), отключать рекомендуется только в случае явного выбора пользователем(например, отказ GDPR)
-   на изображении карты(`MapView.takeSnapshot`) отображается копирайт
-   возможность задать собственную траекторию перемещения камеры - `Camera.move(moveController)`
-   свойство `padding` перемещено из `Map` в `Camera`
-   возможность задать поведение камеры при изменении `padding` - `Camera.setPadding(padding, positionPointChangeBehaviour)`
-   при поиске(`SearchManager`) учитывается местоположение пользователя
-   свойство `GeometryMapObject.originalGeometry` переименовано в `geometry`
-   удалено свойство `GeometryMapObject.shift` вместо него нужно использовать установку `geometry`
-   Исправлены типы параметров `registerPlatformLocationSource`, `registerPlatformMagneticSource` - `LocationSource`, `MagneticHeadingSource` вместо `Any`
-   ускорено получение результата срабатывания `Future` и `Channel`
-   удалены устаревшие методы `Future` и `Channel`

## v0.11

**Release Date:** 14.04.2021

-   возможность задать произвольную тему карты - `MapOptions.lightTheme`, `MapOptions.darkTheme`, `Map.setTheme(light, dark)`, `Map.setTheme(name)`
-   управление и получение информации о http-кэше - `HttpCacheManager`
-   дополнительные конструкторы data-типов - `GeoPoint(lat: Double, lon: Double)`, `Color(r, g, b, a)` и др.
-   информация о полосах движения маршрута - `RouteInfo.laneSigns`
-   возможность вращать/масштабировать карту относительно ее центра(а не центра жеста) - `RotationSettings.rotateAboutMapPositionPoint`, `ScalingSettings.scalingAboutMapPositionPoint`
-   возможность задать скорость движения в симуляции навигации - `SimulationSettings.speed`
-   убрана тонкая черная граница у объектов карты, когда она не задана
-   исправлено падение при удалении карты на эмуляторах
-   исправлено падение при задании `LocationSource`
-   _Ломающиее изменение:_ `TextStyle.fontSize`, `TextStyle.strokeWidth` имеют тип `LogicalPixel`, а не `Float`
-   _Ломающиее изменение:_ вместо `navigation.Model.laneSign` теперь `navigation.Model.laneSignIndex`, а `LaneSign` можно получить по этому индексу из `RouteInfo.laneSigns`

## v0.10

**Release Date:** 07.04.2021

-   добавили метод `takeSnapshot` для получения последнего отрисованного кадра в картинку
-   параметр `interactive` для отключения возможности взаимодействия пользователя с картой
-   добавили `renderMode`. Теперь можно отрисовывать карту в TextureView
-   добавили полилинию с градиентом
-   _Ломающее изменение:_ обновили класс `GeoRect`
-   `removeSource` больше не бросает исключение. Даже если источник не был добавлен на карту

## v0.9

**Release Date:** 24.03.2021

-   добавили возможность рисовать пунктирную линию
-   `opacity` для Marker
-   функции конверторы для работы со Style Zoom(`projectionZToStyleZ`, `styleZToProjectionZ`)
-   для работы с атрибутами карты добавлен новый тип `AttributeValue`
-   `showApiVersionInCopyrightView` для отображения версии SDK в copyright
-   исправлено падение при вызове `getMapAsync` из не приатаченного View
-   из `DgisMapObject` больше нельзя получить Future на объект справочника. Для этого нужно использовать `SearchManager`.

## v0.8

**Release Date:** 17.03.2021

-   _Ломающее изменение:_ мы изменили формат работы с подписками на изменения свойств. Раньше такие поля как `camera.position` имели тип `StatefulChannel`. Для того чтобы получать уведомления об изменениях данных в `Channel` нужно вызвать `camera.position.connect()`, а получить текущее значение можно через `camera.position.value`. Такой API вызывал вопросы, поэтому в новой версии `camera.position`(и другие свойства `StatefulChannel`) это просто getter/setter. А для подписки на изменение нужно использовать `camera.positionChannel`
-   добавили кэш для тайлов на карте. По умолчанию кэш _включен_, и максимальный размер хранилища 300Мб. Его можно отключить или изменить его размер в настройках `HttpOptions`
-   `Padding` на карте
-   для объектов Polygon/Polyline добавилась возможность изменить текущую геометрию
-   добавили источник для растровых тайлов(см. `createRasterTileDataSource`)
-   поддержали атрибут theme для стилей карты выгруженных из редактора
-   методы для создания иконки маркера _imageFromAsset/imageFromCanvas/imageFromResource_ переместили в пакет `ru.dgis.sdk.map`
-   сконвертировали методы в property в случаях когда такая форма более логична(напр. `enabledGestures`)

## v0.7

**Release Date:** 04.03.2021

-   высокоуровневый API для динамических объектов карты(см. `MapObjectManager`)
-   методы `visibleArea` и `visibleRect` для получения видимой области карты
-   источник `TrafficSource` для отображения пробочных тайлов на карте
-   получение геометрии из TrafficRoute
-   исправления в сигнатурах функций. Большинство методов теперь возвращает non-nullable значения

## v0.6.0

**Release Date:** 15.02.2021

-   разделили SDK на 2 артефакта. **sdk-map** - версия для тех кому нужна только карта и справочник. **sdk-full** - более полная, содержит в себе навигатор. В _build.gradle_ необходимо указать нужную версию(напр. `implementation 'ru.dgis.sdk:sdk-map:0.6.0'`)
-   карта и контролы теперь доступны и в темной теме
-   \`добавили уровень логирования. По умолчанию SDK пишет только Warning и более критичные сообщения
-   методы для вычисления позиции камеры и `Zoom Level` по заданной геометрии
-   источник для данных с кластеризацией
-   добавили возможность задать координату с высотой для маркера
-   для динамических объектов на карте, добавили возможность определить пользовательские данные
-   поддержали создание маркера с текстом, без иконки
-   _Ломающее изменение:_ иконку маркера необходимо указывать через объект стилей. Формирование стиля маркера с иконкой может занимать значительное время т.к. для этого может понадобится растеризация/сжатие изображения. Мы настоятельно рекомендуем делать это в фоновом потоке и переиспользовать MarkerStyle для однотипных маркеров.

## v0.5.0

**Release Date:** 04.02.2021

-   исправлен баг с ключами API(проявлялось как 403 от сервера тайлов)
-   звуковое оповещение о превышении скорости в навигаторе
-   получение пробочного балла в `TrafficManager`
-   landscape Ui в навигаторе

## v0.4.6

**Release Date:** 26.01.2021

-   приглушение других звуков при проигрывании инструкций навигатора
-   редизайн Ui навигатора
-   исправление ошибок

## v0.4.5

**Release Date:** 20.01.2021

-   вернули _map.camera_

## v0.4.4

**Release Date:** 19.01.2021

-   _ViewportPoint_ переименован в _ScreenPoint_, _ViewportSize_ -> _ScreenSize_
-   фикс слоя для маркеров
-   добавлен `GestureManager`
-   добавили возможность отменять `Future`
-   изменили работу с `Any`\-типами

## v0.4.3

**Release Date:** 22.12.2020

-   режим слежения за маркером местоположения
-   поддержка offline данных в downloads директории
-   воспроизведение голосовых инструкций с учетом скорости на маршруте
-   `searchById` в модуле справочника
-   добавили свойство `renderView` у объекта MapView

## v0.4.2

**Release Date:** 15.12.2020

-   голосовые инструкции в навигаторе во время ведения по маршруту
-   поддержали жест наклона карты

## v0.4.1

**Release Date:** 09.12.2020

-   добавлен новый `DgisSource`. Для работы c объектами 2ГИС
-   _Ломающее изменение:_ DgisSourceCreator был удален. Вместо него стоит использовать статические методы `DgisSource`
-   в `RouteParams` добавлена поддержка промежуточных точек

## v0.4.0

**Release Date:** 03.12.2020

-   уменьшили размер библиотеки
-   UI контролы карты и навигатора
-   баблики с дополнительной информацией по найденному маршруту

## v0.3.3

**Release Date:** 24.11.2020

-   добавили возможность делать подпись к маркерам
-   для объектов справочника доступны дополнительные атрибуты
-   _Ломающее изменение:_ необходимо отказаться от методов tryCastTo\* в пользу обычного приведения типов
-   уменьшили размер зашитых в библиотеку данных

## v0.3.2

**Release Date:** 17.11.2020

-   данные, необходимые для инициализации SDK, теперь зашиты в пакет. Больше нет необходимости в предустановленных данных
-   отображение поисковой выдачи с генерализацией как в мобильном 2ГИС
-   работа с FollowManager. Позволяет следить за точкой на карте
-   для карты Online Data Source выбирается по умолчанию
-   научили наш 3d engine работать с SVG
-   в стриме событий навигатора добавилась координата следующего манёвра

## v0.3.1

**Release Date:** 09.11.2020

-   поддержка drag для объектов карты
-   в RouteEditor теперь можно выбирать маршрут по клику в него
-   "съедание" маршрута при запуске навигатора
-   исправления в расчете ETA

## v0.3.0

**Release Date:** 02.11.2020

-   добавлены методы отображения маркеров на карте
-   оповещение о манёврах, камерах, улице, времени до конца маршрута и т. д.
-   получение информации об объектах по клику в картинку

## v0.2.2

**Release Date:** 27.10.2020

-   исправлен баг c _ClassLoader_ при использовании _sharedUserId_
-   в найденном маршруте можно получить расстояние в метрах через `route.length`
-   добавлен обработчик для уменьшения потребления памяти
-   в `MapView` добавлена работа с `TouchEventsObserver`

## v0.2.1

**Release Date:** 20.10.2020

-   отображение маркера текущего местоположения
-   добавили использование API key
-   починили работу https
-   изменен интерфейс NavigationManager

## v0.2.0

**Release Date:** 08.10.2020

-   поддержали добавление кастомного источника геопозиции
-   работа с объектами из GeoJSON
-   поиск о отображение маршрута на карте

## v0.1.2

**Release Date:** 22.09.2020

-   добавление кастомных геометрий

подробнее: [https://telegra.ph/NativeSDK-012-09-22](https://telegra.ph/NativeSDK-012-09-22)

## v0.1.1

**Release Date:** 15.09.2020

-   темная тема карты

подробнее: [https://telegra.ph/NativeSDK-011-09-15](https://telegra.ph/NativeSDK-011-09-15)

## v0.1.0

**Release Date:** 08.09.2020

-   online карта
-   изменения в API для инициализации SDK
-   гибридный справочник(online + offline)

подробнее: [https://telegra.ph/NativeSDK-010-09-08](https://telegra.ph/NativeSDK-010-09-08)

## v0.0.1

**Release Date:** 21.08.2020

-   online справочник

подробнее: [https://telegra.ph/NativeSDK-001-08-20](https://telegra.ph/NativeSDK-001-08-20)
