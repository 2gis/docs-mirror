# Styles API

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api

Сервис предоставляет стили карты по умолчанию и API для подключения пользовательских стилей. Вы можете создать собственный стиль в [Редакторе стилей](https://styles.2gis.com/), загрузить его в контур On-Premise через интерфейс [Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform) и подключить к своей карте в настройках MapGL JS API. Подробнее см. в инструкции [Загрузка и применение стиля карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#adding-map-style).

Если Styles API не установлен, к карте применится стиль по умолчанию, поставляемый с MapGL JS API.

![Архитектура сервиса Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/styles-api-architecture.svg)

## Зависимости

-   Сервисы On-Premise:
    
    -   [Сервис лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license).
    -   [Сервис API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys).
    -   [Менеджер Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform).
-   Общая инфраструктура:
    
    -   S3-совместимое хранилище.
    -   PostgreSQL.

## Что дальше?

-   Узнайте, как установить сервис: [Установка Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles-api).
    
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
