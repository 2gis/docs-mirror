# Менеджер Платформы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform

Менеджер Платформы — инструмент администратора установленного комплекса On-Premise, который позволяет:

-   проверить статус работы сервисов;
-   загрузить пользовательские стили карты (если установлен [Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api));
-   протестировать в локальной сети ключевые API: [карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) (Map Tiles API), [поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search) (Geocoder API) и [навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation) (Directions API);
-   посмотреть статистику запросов к сервисам (если установлен [сервис сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver)).

## Архитектура

![Архитектура сервиса On-Premise Менеджер Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/platform-manager-architecture-826.svg)

Менеджер Платформы:

-   Отправляет запрос к сервисам карт, поиска и навигации с помощью API-ключей и использует полученные данные для отображения примеров интерактивной карты, определения координат объекта и построения маршрутов на вкладке **Песочницы**.
-   Обращается к сервису Styles API для импорта архива с пользовательским стилем карты.
-   Обращается к сервису сбора статистики для получения статистических данных о запросах к сервисам и их отображения на вкладке **Статистика**.
-   Обращается к сервису API-ключей для получения информации о компании, к которой относится пользователь. На основе этой информации Менеджер Платформы предоставляет пользователю доступ к ключам его компании на вкладке **Статистика**.

## Зависимости

Сервисы On-Premise:

-   [Сервис API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys).
-   [Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api) (опционально).
-   [Сервисы карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps): MapGL JS API (опционально).
-   [Сервис поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search): Geocoder API (опционально).
-   [Сервис навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation): Directions API (опционально).
-   [Сервис сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver): Stat API (опционально).

Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Установка Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm)
    -   [Обновление Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/platform)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
