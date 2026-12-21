# API карт

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps

Сервисы карт позволяют отображать карты 2ГИС на сайтах, а также в веб- и мобильных приложениях.

В этой статье описывается, как установить и настроить сервисы карт в вашем окружении. Чтобы узнать, как использовать API, предоставляемые сервисами карт, обратитесь к [документации MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/overview/features).

## Архитектура

![Архитектура сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/maps-architecture-702.svg)

### Сервис MapGL JS API

Предоставляет файлы библиотеки MapGL JS API для использования на сайтах и в веб-приложениях.

### Прокси для API пробок

Предоставляет данные о пробках и дорожных перекрытиях в реальном времени с серверов 2ГИС. Конечные пользователи и приложения затем могут с помощью MapGL JS API или Mobile SDK отобразить пробки в виде цветных линий на отдельном слое карты.

### Tiles API

Предоставляет API для получения и отображения тайлов карты — квадратных изображений, соответствующих участку карты ([пример тайлированной карты](https://en.wikipedia.org/wiki/Tiled_web_map#/media/File:Tiled_web_map_Stevage.png)). С помощью тайлов можно отображать только видимую часть карты и загружать необходимые тайлы при перемещении по карте или при изменении её уровня масштабирования. Это помогает потреблять меньше памяти при работе с картой.

Тайлы, предоставляемые Tiles API:

| Вид тайлов | Потребители |
| --- | --- |
| Векторные | MapGL JS API, Mobile SDK |
| Мобильные | Mobile SDK |
| Растровые | MapGL JS API, Static API, Mobile SDK, RasterJS API |

Подробнее об архитектуре программного комплекса 2ГИС см. в разделе [Архитектура](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).

### Static API

Предоставляет API для генерации статических изображений карты в формате PNG. Сервис получает растровые тайлы от [Tiles API](#tiles-api), на их основе формирует изображение заданной области с указанным масштабом и наносит на него переданную в запросе информацию — области, линии, метки и другие объекты.

### RasterJS API

Предоставляет JavaScript-библиотеку для интеграции двумерной карты 2ГИС на сайт.

### Сервис лицензий

Предоставляет лицензию для доступа к сервису карт. Подробнее см. [архитектуру сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license).

### Сервис сбора статистики

Собирает статистику использования API-ключей для доступа к сервисам карт. Подробнее см. [архитектуру сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver).

### Сервис API-ключей

Предоставляет API-ключ для доступа к сервису карт. Подробнее см. [архитектуру сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys).

## Зависимости

Зависимости, обязательные для всех конфигураций:

-   Сервис лицензий.
-   Сервис API-ключей.
-   Хранилище данных Apache Cassandra для тайлов. Конфигурации с MapGL JS API и с Mobile SDK используют отдельные наборы тайлов.

> [!TIP]
>
> **Можно использовать аналог из реестра Минцифры**
>
> Доступные аналоги Apache Cassandra, включённые в реестр Минцифры, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

Опциональные зависимости, включение которых зависит от выбранной конфигурации:

-   [Прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy). Конфигурации с MapGL JS API и с Mobile SDK используют отдельные экземпляры.
-   Веб-сервер nginx, необходимый для загрузки стилей и иконок.

Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Установка сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps)
    -   [Продвинутая установка API карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/maps-advanced)
    -   [Обновление сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/maps)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
