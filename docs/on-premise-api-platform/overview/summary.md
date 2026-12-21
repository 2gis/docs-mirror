# Обзор продукта

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary

API-платформа для сервера — набор картографических и геопространственных сервисов 2ГИС для работы в вашей инфраструктуре, а также сервисов для управления API-ключами и лицензией.

Особенности программного комплекса On-Premise:

-   Работа в приватной сети без постоянного доступа к интернету. Доступ в интернет нужен только нескольким служебным сервисам — для получения данных о пробках, файлов лицензии и артефактов установки.
-   Самостоятельный выпуск и отзыв API-ключей для контроля доступа к продуктам.
-   Горизонтальное и вертикальное масштабирование.
-   Возможность реализации повышенных требований к информационной безопасности и выполнение регуляторных требований.
-   Построение отказоустойчивых решений и высоконагруженных систем с высокими требованиями к нагрузке и скорости отработки запросов (RPS).

Сервисы работают в кластере Kubernetes: они обновляются через Helm без ручной настройки зависимостей и запускаются в нескольких репликах для отказоустойчивости, а Ingress балансирует входящие запросы. Кеширование на разных архитектурных уровнях сокращает время обработки запросов.

В API-платформу для сервера входят все сервисы, доступные в версии On-Cloud, за исключением Radar API. Функциональность сервисов может отличаться от версии On-Cloud.

К компонентам API-платформы для сервера относятся [базовые сервисы](#core-services) и [API-платформа](#api-platform). Их установка также необходима для работы продуктов [2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/summary) и [2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/summary).

## Базовые сервисы

Базовые сервисы обязательны для работы других компонентов программного комплекса 2ГИС — установите их до установки других компонентов.

### Сервис лицензий

Сервис лицензий отвечает за получение и проверку лицензии на использование установленных сервисов.

См. подробнее:

-   [Архитектура сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license)
-   [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license)
-   [Обновление сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/license)

### Сервис API-ключей

Сервис API-ключей отвечает за управление доступом конечных пользователей к установленным сервисам.

См. подробнее:

-   [Архитектура сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys)
-   [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys)
-   [Обновление сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/keys)

### Менеджер Платформы

[Менеджер Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager) — это инструмент администратора, который позволяет:

-   проверять статус работы API;
-   отслеживать срок действия лицензии;
-   создавать и редактировать API-ключи;
-   изменять роли пользователей;
-   загружать пользовательские стили для карты;
-   тестировать в локальной сети ключевые API карт, поиска и навигации;
-   просматривать статистику использования API-ключей и распределения запросов по сервисам.

См. подробнее:

-   [Архитектура Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform)
-   [Установка Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm)
-   [Обновление Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/platform)

### Styles API

Сервис Styles API отвечает за управление пользовательскими стилями карт.

См. подробнее:

-   [Архитектура Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api)
-   [Установка Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles)

### Platform ID

Platform ID — это сервис управления пользователями, сессиями и конфигурацией [realm-ов](https://www.keycloak.org/docs/latest/server_admin/#_configuring-realms) в API-платформе 2ГИС. Он обеспечивает аутентификацию и авторизацию пользователей.

См. подробнее:

-   [Архитектура Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform-id)
-   [Установка Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform-id)
-   [Обновление Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/platform-id)

## API-платформа

API-платформа — набор RESTful API для работы с данными и функциями, доступными в 2ГИС. Она позволяет интегрировать карты, справочник и навигацию 2ГИС в ваши приложения и сервисы.

### Сервис сбора статистики

Сервис сбора статистики принимает, обрабатывает и сохраняет данные об использовании API-ключей сервисами карт, поиска и навигации. Это необязательный сервис для работы API-платформы, но если вы хотите получать статистику по использованию API-ключей, сервис нужно установить до установки API ниже.

См. подробнее:

-   [Архитектура сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver)
-   [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat)
-   [Обновление сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/statreceiver)

### API карт

После установки API-платформы конечные пользователи смогут использовать следующие API для работы с картами:

| API | Описание |
| --- | --- |
| [MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/overview/features) | Позволяет интегрировать на сайт или в веб-приложение трёхмерную интерактивную карту на WebGL-движке. |
| [Map Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/maptiles/overview) | Предоставляет векторные тайлы для MapGL JS API. |
| [Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/static/overview) | Позволяет отобразить статическое изображение карты 2ГИС на сайте или в приложении. |
| [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview) | Предоставляет растровые тайлы для отображения двумерной карты на сайте или в веб-приложении. |
| [RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/overview) | Позволяет интегрировать двумерную карту на сайт. |

См. подробнее:

-   [Архитектура API карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps)
-   [Установка API карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps)
-   [Обновление API карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/maps)

### API поиска

После установки API-платформы конечные пользователи смогут использовать следующие API для работы с поиском:

| API | Описание |
| --- | --- |
| [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview) | Ищет по различным критериям организации, здания и места. |
| [Geocoder API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/overview) | Определяет координаты объекта по его адресу (прямой геокодинг) и наоборот (обратный геокодинг). Также предоставляет сведения об объекте. |
| [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview) | Предлагает подсказки при вводе, подходящие под заданные критерии поиска. |
| [Categories API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/overview) | Предоставляет информацию о категориях. Категория — это группа, объединяющая компании по сферам деятельности. Также предоставляет информацию о родительских и дочерних сферах деятельности для выбранной организации. Используется совместно с Places API. |
| [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview) | Позволяет выбрать территорию (города и ближайших населенных пунктов). Полученный идентификатор территории затем можно использовать в других API, чтобы ограничить область, в границах которой будет выполняться поиск организаций, зданий и мест. |

См. подробнее:

-   [Архитектура API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search)
-   [Установка API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search)
-   [Обновление API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/search)

### API навигации

После установки API-платформы (в зависимости от конфигурации компонентов) конечные пользователи смогут использовать следующие API навигации:

| API | Описание |
| --- | --- |
| [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) | Строит маршруты на автомобиле, грузовом транспорте, такси, велосипеде, самокате, мотоцикле, общественном транспорте, для экстренных служб и пешеходов. |
| [Distance Matrix API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/distance-matrix/overview) | Рассчитывает расстояние и время в пути для множества точек. Это позволяет найти точки с необходимым временем достижения. |
| [TSP API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/overview) | Решает задачу коммивояжёра (TSP/VRP): строит кратчайший по времени или расстоянию маршрут обхода указанных точек. |
| [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview) | Определяет область, достижимую за указанное время из заданной точки для разных типов маршрутов: автомобильного, велосипедного или пешеходного. Можно определять область доставки в зависимости от заданного времени доставки и доступных курьерам способов передвижения. |
| [Map Matching API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/map-matching/overview) | Строит автомобильный маршрут по набору точек, привязанных к автомобильным дорогам. Такой набор точек записывается транспортным средством. |

В инсталляцию также входят Directions API, Truck Directions API и Pairs Directions API — это служебные сервисы, которые нужны для работы других API навигации и не предназначены для самостоятельного использования.

См. подробнее:

-   [Архитектура API навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation)
-   [Установка API навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi)
-   [Обновление API навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/navigation)

### Прокси для API пробок

Прокси для API пробок позволяет получать данные о пробках и дорожных перекрытиях в реальном времени для сервисов программного комплекса 2ГИС, которым нужны эти данные. Установка прокси необязательна, если вам не нужны данные о пробках и дорожных перекрытиях.

См. подробнее:

-   [Архитектура прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy)
-   [Установка прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy)
-   [Обновление прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/trafficproxy)

### Мобильный SDK

С помощью мобильного SDK в мобильном приложении вы можете:

-   отображать карту 2ГИС и взаимодействовать с ней;
-   добавлять пользовательские объекты на карту (маркеры, геометрические фигуры и т. д.);
-   получать информацию об объектах на карте и искать объекты в справочнике;
-   строить маршруты для различных типов транспорта и запускать навигацию.

Вы можете подключить мобильный SDK для [iOS](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/overview), [Android](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/overview) и [Flutter](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/overview) к установленной API-платформе.

См. подробнее:

-   [Архитектура мобильного SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/mobilesdk)
-   [Установка мобильного SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-msdk)

## Начало работы

1.  Получите лицензионный ключ для доступа к репозиторию с артефактами установки программного комплекса 2ГИС. Для этого заполните форму на [dev.2gis.ru](https://dev.2gis.ru/onpremise#form).
    
2.  [Установите API-платформу](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation).
    

## Помощь

-   Если у вас возникли вопросы при работе с компонентами программного комплекса, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API-платформы для сервера и её интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/onpremise)
