# Мобильный SDK

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/mobilesdk

Мобильный SDK предоставляет набор инструментов для добавления основных сервисов On-Premise (карта, поиск и навигация) в ваше мобильное приложение.

## Архитектура

![Архитектура мобильного SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/mobile-sdk-architecture.svg)

Мобильный SDK получает данные из следующих сервисов On-Premise:

-   [Сервисы карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) (Tiles API)
    
    Предоставляют мобильные тайлы (изображения участков карты) для отображения карты в приложении.
    
-   [Сервисы поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search)
    
    Предоставляют RESTful APIs, которые приложение может использовать для реализации поискового движка.
    
-   [Сервисы навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation)
    
    Предоставляют RESTful APIs, которые приложение может использовать для реализации навигатора и построения маршрутов.
    
-   [Прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy)
    
    Позволяет получать данные о пробках и дорожных перекрытиях в реальном времени с публичных серверов обновлений 2ГИС. Прокси должен быть предоставлен доступ в интернет.
    

## Зависимости

-   Требования для связанных сервисов: см. описания архитектуры сервисов по ссылкам выше. Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
-   Требования к мобильным устройствам: см. документацию:
    
    -   [Android Mobile SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/overview)
    -   [iOS Mobile SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/overview)
    -   [Flutter Mobile SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/overview)

## Что дальше?

-   Узнайте, как [установить мобильный SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-msdk)
    
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
