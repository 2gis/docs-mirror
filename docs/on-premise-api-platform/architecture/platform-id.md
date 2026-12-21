# Platform ID

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform-id

Platform ID — сервис аутентификации и управления пользователями на базе Keycloak с поддержкой протокола [OpenID Connect (OIDC)](https://openid.net/connect/). С Platform ID можно использовать программный комплекс 2ГИС без настройки внешнего сервиса аутентификации.

Если у вас уже есть поставщик OIDC, вы можете подключить Менеджер Платформы к нему вместо Platform ID. Подробнее см. в разделе [Настройка аутентификации пользователей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#authentication).

## Архитектура

![Архитектура Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/platform-id-architecture.svg)

Порядок аутентификации пользователя в Менеджере Платформы с Platform ID:

1.  Менеджер Платформы перенаправляет браузер пользователя на форму входа Platform ID.
2.  Platform ID проверяет учётные данные пользователя и выдаёт OIDC-токен.
3.  Менеджер Платформы обращается к сервису API-ключей от имени пользователя. Сервис API-ключей проверяет токены в Platform ID и привязывает пользователей к компании.
4.  Последующие запросы пользователя выполняются в рамках сессии продукта.

Информация о пользователях хранится в [realm-ах](https://www.keycloak.org/docs/latest/server_admin/#_configuring-realms) — изолированных пространствах со своими пользователями, клиентами и настройками аутентификации.

## Зависимости

Общая инфраструктура:

-   Хранилище PostgreSQL для хранения пользователей и сессий.

> [!TIP]
>
> **Можно использовать аналоги из реестра Минцифры**
>
> Доступные аналоги указанного программного обеспечения, включённые в реестр Минцифры, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

## Что дальше?

-   Узнайте, как установить сервис: [Установка Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform-id).
    
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
