# Архитектура 2ГИС Ситискан

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/architecture/citylens-architecture

![Архитектура сервиса  Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/citylens-architecture-532.svg)

Сервис 2ГИС Ситискан состоит из следующих компонентов:

-   Mobile Application — мобильное приложение водителя для сбора треков и кадров.
-   CityLens API — API для передачи данных из внешних приложений в Kafka (на схеме — **Broker**) и для проксирования запросов с мобильного приложения.
-   CityLens Routes API — API для создания задач на объезды и построения маршрутов.
-   CityLens Routes worker — сервис для работы внутренних служб планирования: чтение из Kafka (на схеме — **Broker**), аналитика проезда по задаче, отправка результатов в смежные сервисы (2ГИС Про).
-   CityLens Routes UI — веб-приложение на React для работы с задачами (Планировщик). Взаимодействует с CityLens Routes API по HTTP-протоколу.
-   CityLens Web — веб-приложение для работы с детальной информацией по задачам, водителям, детекциям и т.д.

## Зависимости

Общая инфраструктура:

-   Apache Kafka — хранилище для событий, связанных с API-ключами.
-   PostgreSQL — база данных для хранения задач.
-   S3-совместимое хранилище — хранилище данных кадров.
-   Поставщик OpenID Connect для авторизации пользователей по технологии единого входа (SSO). См. инструкцию по [настройке поставщика аутентификации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/authentication).

> [!TIP]
>
> **Можно использовать аналоги из реестра Минцифры**
>
> Доступные аналоги указанного программного обеспечения, включённые в реестр Минцифры, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/requirements).

Сервисы On-Premise:

-   [Сервис карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) (с MapGL JS API);
-   [Сервис поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search) (с Catalog APIs);
-   [Сервис навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation) (с Directions API);
-   [2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/architecture/pro-architecture).

Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/requirements).

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/requirements)
    -   [Подготовка к установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/preparation)
    -   [Установка 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation)
    -   [Обновление 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/update)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Обзор продукта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/summary)
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/architecture/solution-architecture)
