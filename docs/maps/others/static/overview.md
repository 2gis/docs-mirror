# Static API

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/static/overview

Сервис Static API создаёт и показывает изображение статической карты 2ГИС на веб-страницах и в приложениях без использования JavaScript.

Изображение создаётся на основе параметров, указанных в URL: размера изображения, координат центра карты, масштаба карты, а также параметров дополнительных объектов (маркеров, линий и многоугольников).

Используйте Static API в следующих случаях:

-   на сайтах для отображения превью карты;
-   в приложениях, где не нужна интерактивность;
-   на страницах, предназначенных для печати (например, листах доставки).

## Песочница

Посмотрите, как работает API 2ГИС в действии — прямо в браузере, без установки.

[![Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/playgrounds/2gis-playground-preview-static.webp)

Статичная карта

Static API

Получите карту как изображение для писем и страниц без JavaScript

Попробовать





](https://platform.2gis.ru/ru/playground/static/?utm_source=docs&utm_medium=referral&utm_campaign=api_static)

## Начало работы

> [!TIP]
>
> **MCP-сервер**
>
> Используйте [MCP-сервер 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/ai/mcp-server/overview) для доступа к геоданным при работе с AI-агентами.

### 1\. Получите ключ доступа

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_static)
2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к API. Подробнее о стоимости сервиса см. в разделе [Тарифы](#tariffs).
    

### 2\. Разместите карту

Создайте ссылку (URL), добавьте в неё ваш API-ключ и разместите её в теге `<img>` на вашем сайте или в приложении. Вы можете разместить изображение карты в любом месте на сайте.

Например, следующая ссылка генерирует изображение карты c набором дополнительных объектов:

```bash
https://static.maps.2gis.com/2.0?s=880x450&z=14&pt=55.03652,82.91871&ls=55.03652,82.91871,55.02711,82.92131,55.02470,82.92698~w:5&pt=55.02470,82.92698~k:c~n:1&ls=55.03652,82.91871,55.03758,82.93058,55.04042,82.92996~c:ff0000&pt=55.04042,82.92996~k:c~n:2&pn=55.03687,82.89827,55.04067,82.90925,55.03636,82.91355,55.03264,82.91062,55.03489,82.90021~c:03ee10~f:03ee10a0&pt=55.03484,82.92290~k:c~c:pe&key=API_KEY
```

![Карта на Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/static/static_map_example.png)

## Тарифы и лимиты

-   Стоимость сервиса рассчитывается исходя из количества успешных запросов в месяц. Один запрос соответствует загрузке одного статического изображения карты.
-   Для демо-ключей и ключей, созданных в рамках подписки, действуют лимиты на использование сервиса.
-   Актуальную стоимость и лимиты см. в инструкции [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).

## Варианты размещения

-   **Облако**: Static API доступен через публичные endpoint-ы 2ГИС.
-   **On-Premise**: Static API доступен при установке API-платформы 2ГИС в закрытом контуре.

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/static-api)

## Что дальше?

-   [Примеры использования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/static/examples).
-   [Справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/static/reference).
