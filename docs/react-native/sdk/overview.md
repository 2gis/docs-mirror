# React Native SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/overview

React Native SDK позволяет добавить карту 2ГИС в ваше приложение на платформе React Native. С помощью SDK можно отобразить карту на экране, получать информацию об объектах карты, строить маршруты, использовать навигатор и работать с офлайн-данными.

Примеры использования SDK см. в разделе [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/base).

Картографические данные поддерживают [стандарты OGC](https://ru.wikipedia.org/wiki/Open_Geospatial_Consortium).

Вы можете использовать React Native SDK на устройствах с операционными системами iOS и Android.

[В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_react_native)

> [!WARNING]
>
> **предупреждение**
>
> Текущая версия 14.0.0 является предварительной. API может изменяться без обратной совместимости в будущих минорных релизах 14.x.

## Версии SDK

Пакет React Native SDK в первом релизе доступен в версии **Map** ([@2gis/dgis-mobile-sdk-map](https://www.npmjs.com/package/@2gis/dgis-mobile-sdk-map)) — облегчённая версия, которая позволяет:

-   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои, работать со стилевыми атрибутами карты и т. д.
-   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory): организации, здания, места и другие.

Версия **Full**, которая позволяет работать с навигацией и оффлайн-данными, появится в будущих релизах.

## API для работы SDK

В зависимости от нужных функциональностей, для работы SDK требуются ключи доступа к API карт, поиска и навигации. Доступные возможности зависят от [версии SDK](#versions): **Full** или **Map**.

При использовании ключа оплачивается только доступ к используемым API, в зависимости от количества отправленных запросов и полученных ответов. Вы можете работать с ключами в личном кабинете [Менеджер Платформы](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_react_native).

### Карта

Подробнее о доступных возможностях см. в инструкции [Карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/map).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/map#creating-map)  <br>(компонент [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/method#map-view), классы [MapController](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#map-controller) и [MapControllerOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/struct#map-controller-options)) | <br><br>-   [Map Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/maptiles/overview)<br>-   [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview)<br><br> |
| [Отображение пробок на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/map#traffic)  <br>(класс [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#traffic-source)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Отображение поэтажных планов зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/map#floor-plans)  <br>(класс [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#indoor-manager)) | [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview) (доступ к планам этажей предоставляется по запросу и за дополнительную плату) |

### Справочник

Подробнее о доступных возможностях см. в инструкции [Справочник](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание поискового движка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory#creating-a-search-engine)  <br>(класс [SearchManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#search-manager)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Получение результатов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory#get-search-results)  <br>(метод [SearchManager.search()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#search-manager/search)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br>Получение некоторой информации об объектах доступно только при дополнительной настройке ключа за отдельную плату: см. раздел [Структура данных объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory#object-data-structure). |
| [Поиск объектов в справочнике по идентификатору](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory#create-search-query)  <br>(методы [SearchManager.searchByIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#search-manager/search-by-ids) и [SearchManager.searchByDirectoryObjectIds()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#search-manager/search-by-directory-object-ids)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br> |
| [Формирование поисковых подсказок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/examples/directory#search-suggestions)  <br>(метод [SearchManager.suggest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/react-native/sdk/reference/stable/class#search-manager/suggest)) | [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview) |

## Требования к устройствам

iOS 16 и выше / iPadOS 16 и выше.

## Варианты размещения

-   **Облако**: React Native SDK доступен для работы в облачной инфраструктуре 2ГИС.
-   **On-Premise**: доступность React Native SDK при установке API-платформы 2ГИС в закрытом контуре зависит от версии React Native SDK и набора включённых сервисов API-платформы.

Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).

## Помощь

-   Если у вас возникли вопросы при работе с React Native SDK, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности React Native SDK или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/mobile-sdk)
