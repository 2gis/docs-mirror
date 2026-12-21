# Сервис лицензий

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license

Сервис лицензий предоставляет доступ к остальным сервисам программного комплекса 2ГИС.

Для работы сервисов программного комплекса 2ГИС необходима лицензия. Лицензия генерируется на серверах 2ГИС и записывается в S3-совместимое хранилище или файловую систему в инфраструктуре партнёра. Сервис лицензий считывает лицензию из этого хранилища.

Лицензию можно получать в одном из двух режимов:

-   Офлайн-лицензирование (по умолчанию) — лицензия запрашивается с помощью утилиты [2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview) в режиме `license`. Доступ к интернету нужен только в момент запроса лицензии.
-   Онлайн-лицензирование (с версии базовых сервисов 2.14.0) — сервис лицензий сам получает и регулярно обновляет лицензию. Нужен постоянный доступ к серверу лицензий 2ГИС. Подробнее см. в разделе [Продвинутые способы получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced).

Сервис лицензий проверяет:

-   наличие и валидность лицензии;
-   разрешение у приобретённой лицензии на работу с определёнными сервисами программного комплекса;
-   срок действия лицензии (если она не бессрочная).

## Архитектура

![Архитектура сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/license-architecture.png)

## Зависимости

Общая инфраструктура: хранилище артефактов установки.

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license)
    -   [Продвинутые способы получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced)
    -   [Обновление сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/license)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
