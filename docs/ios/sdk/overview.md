# iOS SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/overview

iOS SDK позволяет добавить [карту 2ГИС](https://2gis.ru/) в ваше iOS-приложение. С помощью SDK можно отобразить карту на экране, получать информацию об объектах карты, строить маршруты, использовать навигатор и т. д.

Примеры использования SDK см. в разделе [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/base). Описание всех классов и методов см. в разделе [Справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class).

Картографические данные поддерживают [стандарты OGC](https://ru.wikipedia.org/wiki/Open_Geospatial_Consortium).

[В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_ios)

## Версии SDK

Пакеты iOS SDK доступны в двух версиях:

-   **Full** — полная версия, которая позволяет:
    -   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои (например, пробки), работать со стилями карты и т. д.
    -   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory): организации, здания, места и другие.
    -   Работать с [навигатором](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation) в приложении в трёх режимах: свободная навигация, ведение по маршруту и симуляция ведения.
    -   Строить оптимальные [маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/routing) на карте, в том числе внутри зданий.
    -   Использовать [офлайн-данные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/start#offline-mode).
-   **Map** — облегчённая версия, которая позволяет:
    -   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои (например, пробки), работать со стилями карты и т. д.
    -   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory): организации, здания, места и другие.

> [!WARNING]
>
> **предупреждение**
>
> Не используйте версии **Full** и **Map** вместе: это приведёт к ошибке сборки.

## API для работы SDK

В зависимости от нужных функциональностей, для работы SDK требуются ключи доступа к API карт, поиска и навигации. Доступные возможности зависят от [версии SDK](#versions): **Full** или **Map**.

При использовании ключа оплачивается только доступ к используемым API, в зависимости от количества отправленных запросов (и в некоторых случаях — полученных ответов). Вы можете работать с ключами в личном кабинете [Менеджер Платформы](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_ios).

### Карта (для Full и Map)

Подробнее о доступных возможностях см. в инструкции [Карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание векторной карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#creating-map)  <br>(метод [makeMapFactory()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container/var-marker-view-factory)) | <br><br>-   [Map Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/maptiles/overview)<br>-   [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview)<br><br> |
| [Отображение растровой карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#add-raster-map)  <br>(класс [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#raster-tile-source)) | [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview) |
| [Отображение пробок на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#traffic)  <br>(класс [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-source)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Отображение поэтажных планов зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#floor-plans)  <br>(класс [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#indoor-manager)) | [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview) (доступ к планам этажей предоставляется по запросу и за дополнительную плату) |

### Справочник (для Full и Map)

Подробнее о доступных возможностях см. в инструкции [Справочник](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание поискового движка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory#creating-a-search-engine)  <br>(класс [SearchManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Получение результатов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory#get-search-results)  <br>(метод [SearchManager.search()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br>Получение некоторой информации об объектах в доступно только при дополнительной настройке ключа за отдельную плату: см. раздел [Структура данных объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory#object-data-structure). |
| [Поиск объектов в справочнике по идентификатору](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory#create-search-query)  <br>(метод [SearchManager.searchById()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-by-id)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br> |
| [Формирование поисковых подсказок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory#search-suggestions)  <br>(метод [SearchManager.suggest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/suggest)) | [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview) |
| Получение категорий справочника  <br>(метод [SearchManager.searchCategories()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#search-manager/search-categories)) | [Categories API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/overview) |

### Маршруты (только для Full)

Подробнее о доступных возможностях см. в инструкции [Маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/routing).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Поиск оптимального маршрута с учётом пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/routing#building-route)  <br>(класс [TrafficRouter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#traffic-router)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Отображение маршрутов на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/routing#building-route)  <br>(класс [RouteEditorSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#route-editor-source)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |

### Навигация (только для Full)

Подробнее о доступных возможностях см. в инструкции [Навигация](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| Запуск навигатора (метод [NavigationManager.start()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#navigation-manager/start)):<br><br>-   [в режиме свободной навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#free-drive-mode),<br>-   [в режиме ведения по маршруту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#turn-by-turn-mode).<br><br> | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Поиск альтернативных маршрутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#alternative-routes)  <br>(класс [AlternativeRouteSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#alternative-route-selector)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Отображение дорожных событий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#dynamic-route-data)  <br>(класс [RoadEventSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#road-event-source)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |

## Требования к устройствам

-   Xcode 14.
-   iOS 16 и выше / iPadOS 16 и выше (это обусловлено использованием [SwiftUI](https://developer.apple.com/documentation/swiftui) в проекте).

## Демонстрационный проект

Демонстрационное приложение с исходным кодом см. в [GitHub-репозитории](https://github.com/2gis/mobile-sdk-ios-demo/).

## Варианты размещения

-   **Облако**: iOS SDK доступен для работы в облачной инфраструктуре 2ГИС.
    
-   **On-Premise**: iOS SDK доступен при установке API-платформы 2ГИС в закрытом контуре.
    
    -   Для версий SDK 13.0.0 и выше установите API-платформу версии 2.54.0 и выше и включите поддержку тайлов типа `native-v4`.
    -   Для версий SDK 12.10.0 и ниже установите API-платформу любой версии и включите поддержку тайлов типа `native`.
    
    Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).
    

## Помощь

-   Если у вас возникли вопросы при работе с iOS SDK, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности iOS SDK или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/mobile-sdk)
