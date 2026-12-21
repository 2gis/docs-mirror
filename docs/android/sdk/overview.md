# Android SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/overview

Android SDK позволяет добавить [карту 2ГИС](https://2gis.ru/) в ваше Android-приложение. С помощью SDK можно отобразить карту на экране, получать информацию об объектах карты, строить маршруты, использовать навигатор и т. д.

Примеры использования SDK см. в разделе [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/base). Описание всех классов и методов см. в разделе [Справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class).

Картографические данные поддерживают [стандарты OGC](https://ru.wikipedia.org/wiki/Open_Geospatial_Consortium).

[В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_android)

## Версии SDK

Пакеты Android SDK доступны в двух версиях:

-   **Full** — полная версия, которая позволяет:
    -   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои (например, пробки), работать со стилями карты и т. д.
    -   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory): организации, здания, места и другие.
    -   Работать с [навигатором](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation) в приложении в трёх режимах: свободная навигация, ведение по маршруту и симуляция ведения.
    -   Строить оптимальные [маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing) на карте, в том числе внутри зданий.
    -   Использовать [офлайн-данные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#offline-mode).
-   **Map** — облегчённая версия, которая позволяет:
    -   Добавлять [карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map) в приложение и управлять ей: добавлять маркеры и геометрические фигуры, управлять движением камеры, отображать слои (например, пробки), работать со стилями карты и т. д.
    -   Искать объекты в [справочнике](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory): организации, здания, места и другие.

> [!WARNING]
>
> **предупреждение**
>
> Не используйте версии **Full** и **Map** вместе: это приведёт к ошибке сборки.

## API для работы SDK

В зависимости от нужных функциональностей, для работы SDK требуются ключи доступа к API карт, поиска и навигации. Доступные возможности зависят от [версии SDK](#versions): **Full** или **Map**.

При использовании ключа оплачивается только доступ к используемым API, в зависимости от количества отправленных запросов (и в некоторых случаях — полученных ответов). Вы можете работать с ключами в личном кабинете [Менеджер Платформы](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_android).

### Карта (для Full и Map)

Подробнее о доступных возможностях см. в инструкции [Карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#creating-map)  <br>(класс [MapView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map-view)) | <br><br>-   [Map Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/maptiles/overview)<br>-   [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview)<br><br> |
| [Отображение растровой карты в приложении](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#add-raster-map)  <br>(класс [RasterTileSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.raster-tile-source)) | [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview) |
| [Отображение пробок на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#traffic)  <br>(класс [TrafficSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.traffic-source)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Отображение поэтажных планов зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#floor-plans)  <br>(класс [IndoorManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru-dgis-sdk-map-indoormanager)) | [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview) (доступ к планам этажей предоставляется по запросу и за дополнительную плату) |

### Справочник (для Full и Map)

Подробнее о доступных возможностях см. в инструкции [Справочник](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Создание поискового движка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory#creating-a-search-engine)  <br>(класс [SearchManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Получение результатов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory#get-search-results)  <br>(метод [SearchManager.search()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br>Получение некоторой информации об объектах в доступно только при дополнительной настройке ключа за отдельную плату: см. раздел [Структура данных объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory#object-data-structure). |
| [Поиск объектов в справочнике по идентификатору](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory#create-search-query)  <br>(метод [SearchManager.searchById()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-by-id)) | <br><br>-   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview)<br>-   [Markers API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/overview)<br><br> |
| [Формирование поисковых подсказок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory#search-suggestions)  <br>(метод [SearchManager.suggest()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/suggest)) | [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview) |
| Получение категорий справочника  <br>(метод [SearchManager.searchCategories()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.directory.search-manager/search-categories)) | [Categories API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/overview) |

### Маршруты (только для Full)

Подробнее о доступных возможностях см. в инструкции [Маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| [Поиск оптимального маршрута с учётом пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing#building-route)  <br>(класс [TrafficRouter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-router)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Отображение маршрутов на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing#building-route)  <br>(класс [RouteEditorSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.route-editor-source)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |

### Навигация (только для Full)

Подробнее о доступных возможностях см. в инструкции [Навигация](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation).

| <br><br>Функциональность<br><br> | API |
| --- | --- |
| Запуск навигатора (метод [NavigationManager.start()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager/start)):<br><br>-   [в режиме свободной навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#free-drive-mode),<br>-   [в режиме ведения по маршруту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#turn-by-turn-mode).<br><br> | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Поиск альтернативных маршрутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#alternative-routes)  <br>(класс [AlternativeRouteSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.alternative-route-selector)) | <br><br>-   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) — все маршруты, кроме общественного транспорта.<br>-   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) — маршруты общественного транспорта.<br>-   [Truck Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/truck-directions/overview) — зоны движения грузовиков по пропускам.<br><br> |
| [Отображение дорожных событий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#dynamic-route-data)  <br>(класс [RoadEventSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.road-event-source)) | [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) |
| [Вычисление местоположения устройства по сотовым вышкам и точкам доступа Wi-Fi](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#radar-api)  <br>(использование [RadarApiSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.radar.radar-api-settings) в [DefaultLocationSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.default-location-source)) | [Radar API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/radar/overview) |

## Требования к устройствам

-   Android 6.0 (Marshmallow) и выше.
-   Поддерживаемые архитектуры: x86\_64, x86, armeabi-v7a, arm64-v8a.
-   OpenGL ES 3.1.

## Демонстрационный проект

Демонстрационное приложение с исходным кодом см. в [GitHub-репозитории](https://github.com/2gis/mobile-sdk-android-demo/).

## Размер приложения

Размер вашего приложения может заметно увеличиться после добавления SDK в проект. См. ниже описание причины и возможные стратегии для борьбы с этим увеличением.

### Процессорные архитектуры

Современные устройства Android могут иметь различные типы процессоров: x86-64, x86, ARMv7 и ARMv8. Для кода, написанного на Java или Kotlin, это не является проблемой, так как он исполняется в виртуальной машине и абстрагируется от конкретного железа. Однако, для нативного кода тип процессора играет важную роль.

Наша библиотека содержит четыре версии для всех типов ABI (Application Binary Interface), чтобы обеспечить поддержку всех этих типов процессоров.

### Оптимизация размера

Чтобы сократить размер приложения, вы можете использовать разделение APK по типам ABI. Это позволит собирать и загружать только необходимые библиотеки для конкретного устройства пользователя. См. инструкции по сборке и загрузке в [документации Android](https://developer.android.com/build/configure-apk-splits#configure-abi-split). Если вы используете Android App Bundle, Google Play может автоматически пересобирать приложение под нужные типы процессоров для конкретных устройств пользователей.

### Проверка размера

Чтобы увидеть фактический размер APK, который будет загружаться пользователем, рекомендуется использовать инструмент [bundletool](https://developer.android.com/tools/bundletool). Это поможет получить APK, содержащий только необходимые библиотеки для конкретного устройства:

1.  Соберите app bundle, выбрав этот вариант сборки в Gradle.
2.  Получите APK по необходимым критериям (например, только для arm64-v8a) из app bundle с помощью bundletool.

Полученный APK будет отражать реальный размер, который получит пользователь при загрузке приложения из Google Play.

## Варианты размещения

-   **Облако**: Android SDK доступен для работы в облачной инфраструктуре 2ГИС.
    
-   **On-Premise**: Android SDK доступен при установке API-платформы 2ГИС в закрытом контуре.
    
    -   Для версий SDK 13.0.0 и выше установите API-платформу версии 2.54.0 и выше и включите поддержку тайлов типа `native-v4`.
    -   Для версий SDK 12.10.0 и ниже установите API-платформу любой версии и включите поддержку тайлов типа `native`.
    
    Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).
    

## Помощь

-   Если у вас возникли вопросы при работе с Android SDK, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности Android SDK или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/mobile-sdk)
