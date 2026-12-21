# Миграция с предыдущих мажорных версий SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/releases/migration

## С версий 13.x на 14.x

### Для версий Full и Map

-   Повторно выгрузите стили: добавлены и обновлены стили для слоя `Работа`, лёгкого метро, адаптивных светофоров, GPX-треков и пользовательских курсоров.
-   Удалён `MapOptions`. Параметры создания карты перенесены в [MapControllerOptions](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapControllerOptions-class.html), параметры отображения Flutter-виджета — в `MapWidgetOptions`.
-   Изменено создание `MapWidgetController`: используйте конструктор от `sdk.Context` с `controllerOptions` или `MapWidgetController.fromMapController(...)`; вместо `getMapAsync()` используйте `mapAsync`, `isReady` и обнуляемое свойство `map`.
-   Flutter-классы темизации `MapTheme`, `MapAppearance`, `DefaultAppearance`, `UniversalAppearance`, `AutomaticAppearance` и `MapThemeColorMode` заменены типами [MapTheme](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapTheme-class.html), [MapAppearance](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapAppearance-class.html), [BySystem](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/BySystem-class.html) и [Fixed](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/Fixed-class.html).
-   Удалены одиночные методы поиска `SearchManager.searchById()`, `SearchManager.searchByDirectoryObjectId()`, `SearchManager.searchByIdWithLocale()` и `SearchManager.searchByDirectoryObjectIdWithLocale()`. Используйте [SearchManager.searchByIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchByIds.html) и [SearchManager.searchByDirectoryObjectIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchByDirectoryObjectIds.html).
-   Удалены статические методы `SearchQueryBuilder.fromQueryText()`, `SearchQueryBuilder.fromRubricIds()`, `SearchQueryBuilder.fromQueryTextAndRubricIds()`, `SearchQueryBuilder.fromOrgId()`, `SearchQueryBuilder.fromBuildingId()` и `SearchQueryBuilder.fromGeoPoint()`. Используйте конструктор [SearchQueryBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder-class.html), [SearchQueryBuilder.setQueryText()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setQueryText.html), [SearchQueryBuilder.setRubricIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRubricIds.html), [SearchQueryBuilder.setOrgId()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setOrgId.html) и [SearchQueryBuilder.setBuildingIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setBuildingIds.html).
-   [SearchQueryBuilder.setOrgId()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setOrgId.html) теперь принимает обязательный параметр `OrgId`, а `SearchQueryBuilder.setBuildingId()` заменён на [SearchQueryBuilder.setBuildingIds()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setBuildingIds.html).
-   Удалены `SearchQueryBuilder.setSpatialRestriction()` и `SearchQueryBuilder.setGeoPoint()`. Используйте [SearchQueryBuilder.setRestrictionGeometry()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setRestrictionGeometry.html) и [SearchQueryBuilder.setTerritoryOfInterest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchQueryBuilder/setTerritoryOfInterest.html).
-   В [SuggestQueryBuilder](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder-class.html) удалены статический метод `fromQueryText()` и метод `setSpatialRestriction()`. Используйте конструктор [SuggestQueryBuilder(String queryText)](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/SuggestQueryBuilder.html), [SuggestQueryBuilder.setRestrictionGeometry()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/setRestrictionGeometry.html) и [SuggestQueryBuilder.setTerritoryOfInterest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SuggestQueryBuilder/setTerritoryOfInterest.html).
-   В [PackedSearchQuery](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery-class.html) поля `orgId`, `buildingId`, `spatialRestriction` и `geoPoint` заменены на [orgIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/orgIds.html), [buildingIds](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/buildingIds.html), [geometryRestriction](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/geometryRestriction.html), [areaOfInterest](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/areaOfInterest.html) и [territoryOfInterest](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/PackedSearchQuery/territoryOfInterest.html).
-   Из [WorkStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus-class.html) удалены `isOpen` и `description`. Используйте [openStatus](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatus.html), [openStatusHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/openStatusHint.html), [scheduleHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/scheduleHint.html) и [breakHint](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/WorkStatus/breakHint.html).
-   В [GestureManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager-class.html) `multitouchShiftSettings` переименован в [multiTouchShiftSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/GestureManager/multiTouchShiftSettings.html), а в [MultiTouchRecognizeSettings](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MultiTouchRecognizeSettings-class.html) `multitouchShiftThresholdMm` переименован в [multiTouchShiftThresholdMm](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MultiTouchRecognizeSettings/multiTouchShiftThresholdMm.html).
-   Из [RoadEventSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource-class.html) удалены getter и setter `visibleEvents`. Используйте [RoadEventSource.roadEventFilter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource/roadEventFilter.html).

### Дополнительно для версии Full

-   Из [SoundCategory](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SoundCategory.html) удалено значение `humps`.

## С версий 12.x на 13.x

### Для версий Full и Map

-   Повторно выгрузите стили: исправлены ошибки отображения пользовательских и иммерсивных объектов.
    
-   Обновлены все слои групп `Roads` для отображения иммерсивных дорог в основном режиме карты.
    
-   Добавлена группа `Traffic v13.0.0` для отображения новых цветов тайлов с пробками.
    
-   Добавлена группа `Car route line v13.0.0` для отображения автомобильных маршрутов на иммерсивных дорогах.
    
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
    

### Дополнительно для версии Full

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
