# Flutter SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/overview

Flutter SDK позволяет добавить [карту 2ГИС](https://2gis.ru/) в ваше приложение. С помощью SDK можно отобразить карту на экране, получать информацию об объектах карты, строить маршруты, использовать навигатор и т. д.

Примеры использования SDK см. в разделе [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/base).

Картографические данные поддерживают [стандарты OGC](https://ru.wikipedia.org/wiki/Open_Geospatial_Consortium).

Вы можете использовать Flutter SDK на устройствах с операционными системами iOS, Android и Аврора.

[В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_flutter)

## Версии SDK

Пакеты Flutter SDK доступны в `pub.dev` в двух версиях:

-   [Full](https://pub.dev/packages/dgis_mobile_sdk_full) — полная версия, которая позволяет:
    -   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои (например, пробки), работать со стилями карты и т. д.
    -   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory): организации, здания, места и другие.
    -   Работать с [навигатором](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation) в приложении в трёх режимах: свободная навигация, ведение по маршруту и симуляция ведения.
    -   Строить оптимальные [маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/routing) на карте, в том числе внутри зданий.
    -   Использовать [офлайн-данные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/start#offline-mode).
-   [Map](https://pub.dev/packages/dgis_mobile_sdk_map) — облегчённая версия, которая позволяет:
    -   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои (например, пробки), работать со стилями карты и т. д.
    -   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory): организации, здания, места и другие.

> [!WARNING]
>
> **предупреждение**
>
> Не используйте версии **Full** и **Map** вместе: это приведёт к ошибке сборки.

## API для работы SDK

В зависимости от нужных функциональностей, для работы SDK требуются ключи доступа к API карт, поиска и навигации. Доступные возможности зависят от [версии SDK](#versions): **Full** или **Map**.

При использовании ключа оплачивается только доступ к используемым API, в зависимости от количества отправленных запросов (и в некоторых случаях — полученных ответов). Вы можете работать с ключами в личном кабинете [Менеджер Платформы](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_flutter).

### Карта (для Full и Map)

Подробнее о доступных возможностях см. в инструкции [Карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map#creating-map)  <br>(класс [MapWidget](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/MapWidget-class.html)) | <br><br>-   [Map Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/maptiles/overview)<br>-   [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview)<br><br> |
| [Отображение растровой карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map#add-raster-map)  <br>(класс [RasterTileSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RasterTileSource-class.html)) | [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview) |
| [Отображение пробок на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map#traffic)  <br>(класс [TrafficSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficSource-class.html)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Отображение поэтажных планов зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/map#floor-plans)  <br>(класс [IndoorManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/IndoorManager-class.html)) | [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview) (доступ к планам этажей предоставляется по запросу и за дополнительную плату) |

### Справочник (для Full и Map)

Подробнее о доступных возможностях см. в инструкции [Справочник](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание поискового движка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory#creating-a-search-engine)  <br>(класс [SearchManager](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager-class.html)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Получение результатов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory#get-search-results)  <br>(метод [SearchManager.search()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/search.html)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br>Получение некоторой информации об объектах в доступно только при дополнительной настройке ключа за отдельную плату: см. раздел [Структура данных объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory#object-data-structure). |
| [Поиск объектов в справочнике по идентификатору](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory#create-search-query)  <br>(метод [SearchManager.searchById()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchById.html)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br> |
| [Формирование поисковых подсказок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/directory#search-suggestions)  <br>(метод [SearchManager.suggest()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/suggest.html)) | [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview) |
| Получение категорий справочника  <br>(метод [SearchManager.searchCategories()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/SearchManager/searchCategories.html)) | [Categories API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/overview) |

### Маршруты (только для Full)

Подробнее о доступных возможностях см. в инструкции [Маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/routing).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Поиск оптимального маршрута с учётом пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/routing#building-route)  <br>(класс [TrafficRouter](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/TrafficRouter-class.html)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Отображение маршрутов на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/routing#building-route)  <br>(класс [RouteEditorSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RouteEditorSource-class.html)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |

### Навигация (только для Full)

Подробнее о доступных возможностях см. в инструкции [Навигация](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| Запуск навигатора (метод [NavigationManager.start()](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/NavigationManager/start.html)):<br><br>-   [в режиме свободной навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#free-drive-mode),<br>-   [в режиме ведения по маршруту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#turn-by-turn-mode).<br><br> | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Поиск альтернативных маршрутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#alternative-routes)  <br>(класс [AlternativeRouteSelector](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/AlternativeRouteSelector-class.html)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Отображение дорожных событий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#dynamic-route-data)  <br>(класс [RoadEventSource](https://pub.dev/documentation/dgis_mobile_sdk_full/latest/dgis/RoadEventSource-class.html)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Вычисление местоположения устройства по сотовым вышкам и точкам доступа Wi-Fi](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/examples/navigation#radar-api)  <br>(использование [RadarApiSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.radar.radar-api-settings) в Android и `ru.dgis.sdk.positioning.RadarSettingsProvider`) | [Radar API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/radar/overview) |

## Варианты размещения

-   **Облако**: Flutter SDK доступен для работы в облачной инфраструктуре 2ГИС.
    
-   **On-Premise**: Flutter SDK доступен при установке API-платформы 2ГИС в закрытом контуре.
    
    -   Для версий SDK 13.0.0 и выше установите API-платформу версии 2.54.0 и выше и включите поддержку тайлов типа `native-v4`.
    -   Для версий SDK 12.10.0 и ниже установите API-платформу любой версии и включите поддержку тайлов типа `native`.
    
    Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).
    

## Помощь

-   Если у вас возникли вопросы при работе с Flutter SDK, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности Flutter SDK или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/mobile-sdk)
