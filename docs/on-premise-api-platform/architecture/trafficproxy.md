# Прокси для API пробок

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy

Сервис прокси позволяет получать данные о пробках и дорожных перекрытиях в реальном времени для сервисов программного комплекса 2ГИС, которым нужны эти данные.

## Архитектура

![Архитектура прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/traffic-proxy-architecture.png)

Этот сервис включает в себя только сервис nginx (обратный прокси).

Обратный прокси nginx:

1.  Получает данные о пробках и дорожных перекрытиях в реальном времени с публичных серверов обновлений для пробок 2ГИС.
    
    Прокси для API пробок может быть установлен в разных конфигурациях, которые зависят от используемых серверов обновлений:
    
    -   Если прокси использует серверы обновлений `https://datagateway.api.2gis.com`, то данные о пробках и перекрытиях предоставляются для использования сервисами навигации.
    -   Если прокси использует серверы обновлений `https://jam.api.2gis.com`, то данные о пробках и перекрытиях предоставляются в векторном и растровом форматах для использования сервисами карт.
2.  Раздаёт эти данные по HTTP.
    
    > [!NOTE]
    > 
    > **Особенности настройки прокси для API пробок**
    > 
    > Различные сервисы требуют установки определённой конфигурации прокси для API пробок, [использующей конкретные серверы обновлений для пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy) (настройка `proxy.host`). См. детали в документации соответствующих сервисов.
    
    Обычно прокси раздаёт данные о пробках и дорожных перекрытиях конечным пользователям и приложениям, которые пользуются сервисами. Однако прокси, который раздаёт данные о пробках и дорожных перекрытиях в формате для навигации, недоступен для конечных пользователей и приложений и предоставляет данные исключительно сервису [Navi-Back](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation).
    
    Пример для сервиса карт в конфигурации с MapGL JS API и Tiles API:
    
    ![Пример организации доступа в интернет для сервиса карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/internet-access-maps.png)
    

## Зависимости

Обратному прокси nginx должен быть предоставлен доступ в интернет, чтобы этот сервис мог обращаться к публичным серверам обновлений для пробок 2ГИС.

Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

## Использование сервиса

Настройте сервис на использование адреса, указанного в параметре `ingress.hosts.host`, в качестве Traffic API endpoint. См. детали в документации соответствующих сервисов.

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Установка прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy)
    -   [Обновление прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/trafficproxy)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
