# Сервис сбора статистики

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver

Сервис сбора статистики позволяет анализировать использование API-ключей и отображать сводные данные в Менеджере Платформы. Он необязателен для работы API-платформы и его можно не устанавливать, если сбор статистики не требуется.

Сервис состоит из двух компонентов:

-   Stat Receiver — принимает и отправляет в Apache Kafka данные об использовании API-ключей при обращениях к сервисам карт, поиска и навигации.
-   Stat API — считывает исторические данные из ClickHouse и предоставляет их для отображения на вкладке **Статистика** в Менеджере Платформы. Если вы не планируете использовать эту вкладку, установка Stat API не требуется.

Сервис API-ключей использует данные от этих компонентов для подсчёта расхода лимитов и отображения распределения запросов в Менеджере Платформы.

## Архитектура

![Архитектура сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/stat-receiver-architecture-532.svg)

Сервисы карт (Tiles API), поиска (Catalog APIs) и навигации (Navi-Back) отправляют сервису Stat Receiver по HTTP API информацию о совершённых запросах к сервисам с использованием API-ключа. После этого:

1.  Сервис Stat Receiver обрабатывает данные и записывает их в Apache Kafka (на схеме — **Broker**).
    
2.  Данные из Apache Kafka мигрируют в базу ClickHouse (на схеме — **Analytical DBMS**) для хранения.
    
3.  Сервис Stat API считывает данные из ClickHouse, чтобы предоставлять агрегированные метрики сервису API-ключей.
    
4.  Сервис API-ключей:
    
    1.  Получает от Stat API историческую статистику по количеству запросов, которые отображаются на вкладке **Статистика** в Менеджере Платформы.
    2.  Обновляет счётчики использования ключей в хранилище Redis (на схеме — **Redis-like DBMS**) для контроля расхода лимитов по ключам и принятия мер в отношении ключей, которые превысили лимиты.
    
    Статистика расходования лимитов обновляется с задержкой (около минуты) после запроса к сервисам с использованием API-ключа.
    

## Зависимости

-   Для сервиса Stat Receiver: хранилище Apache Kafka для событий, связанных с API-ключами.
-   Для сервиса Stat API: сервис Stat Receiver и база данных ClickHouse для хранения статистических данных, связанных с API-ключами.

Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

> [!TIP]
>
> **Можно использовать аналоги из реестра Минцифры**
>
> Доступные аналоги Apache Kafka и ClickHouse, включённые в реестр Минцифры, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat)
    -   [Обновление сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/statreceiver)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
