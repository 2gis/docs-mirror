# Обзор

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview

Places API позволяет искать различные объекты: организации, здания, достопримечательности, остановки транспорта, парковки и многое другое.

## Песочница

Посмотрите как работают API 2ГИС в действии — прямо в браузере, без установки.

[![Search Box](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/playgrounds/2gis-playground-preview-searchbox.webp)

СправочникПоиск

Search Box

Найдите и покажите объекты из справочника 2ГИС на карте

Попробовать





](https://platform.2gis.ru/ru/playground/searchbox/?utm_source=docs&utm_medium=referral&utm_campaign=api_places)

Чтобы самостоятельно реализовать сценарий, представленный в песочнице, см. раздел [Интеграция поиска в веб-приложение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/tutorial).

## Основные возможности

Вы можете искать объекты по:

-   названию организации («ИП Иванов»);
-   категории или сфере деятельности («рестораны» или «магазины музыкальных инструментов»);
-   атрибутам услуг и товаров («кафе с итальянской кухней» или «русская баня на дровах с бассейном»);
-   адресу («улица Бауманская, 32»);
-   географическому критерию в текстовом запросе («цветы у Бауманской») или в радиусе точки, районе, здании, городе и т. д.;
-   координатам («37.630866,55.752256»);
-   типу объекта (парковки, остановки, здания, улицы и другие);
-   идентификатору объекта («70000001029535674»);
-   сайту («2gis.ru»);
-   номеру телефона («667-02-99»);
-   ИНН («5405276278»);
-   торговой лицензии;
-   коду ФИАС;
-   бренду, времени работы, дате открытия и другим параметрам.

Places API выполняет поиск только по активным (работающим) объектам.

Также вы можете сортировать результаты поиска и работать с настройками поискового движка. Подробнее о каждом параметре см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items) и в разделе [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/objects).

> [!TIP]
>
> **Расширенные возможности**
>
> Изучите также [возможности других API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api-platform?tab=search) и дополните ваши сценарии работы с объектами на карте. Например, чтобы формировать подсказки при поиске объектов, используйте [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview).

## Дополнительная информация по запросу

Получение некоторой информации об объектах доступно только по запросу и за дополнительную плату. Чтобы приобрести доступ к методам и полям ниже, свяжитесь с [отделом продаж 2ГИС](https://dev.2gis.ru/api#form).

-   Методы API:
    
    -   [/3.0/items/bysite](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/bysite) — поиск организаций по сайту;
    -   [/3.0/items/byphone](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byphone) — поиск организаций по номеру телефона;
    -   [/3.0/items/byitin](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byitin) — поиск организаций по ИНН;
    -   [/3.0/items/bytradelicense](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/bytradelicense) — поиск организаций по торговой лицензии;
    -   [/3.0/items/byfias](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byfias) — поиск организаций по коду ФИАС.
-   Поля (указываются с помощью параметра `fields`):
    
    -   `items.contact_groups` — контакты компании (телефон, сайт, e-mail);
    -   `items.floors` — количество этажей;
    -   `items.floor_plans` — планы этажей;
    -   `items.links.database_entrances.apartments_info` — информация о квартирах в доме;
    -   `items.employees_org_count` — численность сотрудников организации;
    -   `items.itin` — индивидуальный номер налогоплательщика;
    -   `items.trade_license` — торговая лицензия филиала;
    -   `items.fias_code` — код ФИАС улиц и административных территорий;
    -   `items.address.components.fias_code` — код ФИАС зданий;
    -   `items.fns_code` — код ФНС административных территорий;
    -   `items.okato` — код ОКАТО улиц и административных территорий;
    -   `items.address.components.okato` — код ОКАТО зданий;
    -   `items.oktmo` — код ОКТМО улиц и административных территорий;
    -   `items.address.components.oktmo` — код ОКТМО зданий;
    -   `items.structure_info.material` — материал здания;
    -   `items.structure_info.apartments_count` — количество квартир;
    -   `items.structure_info.porch_count` — количество подъездов;
    -   `items.structure_info.floor_type` — тип перекрытий в здании;
    -   `items.structure_info.gas_type` — тип газоснабжения здания;
    -   `items.structure_info.year_of_construction` — год постройки здания;
    -   `items.structure_info.elevators_count` — количество лифтов в здании;
    -   `items.structure_info.is_in_emergency_state` — факт признания дома аварийным;
    -   `items.structure_info.project_type` — серия или проект постройки здания;
    -   `items.structure_info.chs_name` — название объекта культурного наследия;
    -   `items.structure_info.chs_category` — категория объекта культурного наследия.

## Начало работы

Выполните шаги ниже, чтобы познакомиться с возможностями Places API и отправить запрос на поиск кафе рядом с точкой на карте.

### Получение ключа доступа

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_places)
2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к API. Подробнее о стоимости сервиса см. в разделе [Тарифы](#tariffs).
    
    > [!NOTE]
    > 
    > **Данные по запросу**
    > 
    > Для получения некоторой информации об объектах требуется дополнительное согласование. Изучите список методов и полей для получения [дополнительной информации по запросу](#info-on-demand).
    

> [!TIP]
>
> **MCP-сервер**
>
> Используйте [MCP-сервер 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/ai/mcp-server/overview) для доступа к геоданным при работе с AI-агентами.

### Пример запроса

Запрос к Places API должен содержать:

1.  Объект, который нужно найти. Вы можете искать здания, организации, остановки транспорта, парковки, достопримечательности и другие объекты. Подробнее см. в инструкциях [Поиск объектов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/objects) и [Фильтрация по атрибутам](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/filtering).
2.  Геоограничение поиска: где нужно искать объект. Подробнее см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).
3.  Ваш [API-ключ](#get-access-key).

Также вы можете [получать дополнительную информацию об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional), [обрабатывать результаты поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/results), [настраивать алгоритм поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/settings) и т. д.

  

Чтобы найти кафе рядом с точкой на карте, отправьте GET-запрос к `/3.0/items`:

```bash
https://catalog.api.2gis.com/3.0/items?q=кафе&location=37.630866,55.752256&key=API_KEY
```

В запросе укажите:

-   `q=кафе` — текстовый запрос для поиска объекта: «кафе».
-   `location=37.630866,55.752256` — геоограничение: координаты точки, рядом с которой выполняется поиск.
-   `key=API_KEY` — значение API-ключа.

### Пример ответа

Ответы на запросы возвращаются в формате JSON.

Краткий пример ответа:

```json
{
    "meta": {
        "api_version": "3.0.20949",
        "code": 200,
        "issue_date": "20260703"
    },
    "result": {
        "items": [
            {
                "address_name": "улица Варварка, 6 ст3",
                "id": "70000001029535674",
                "name": "Зарядье, гастрономический центр",
                "type": "branch"
            },
            ...
        ],
        "total": 1289
    }
}
```

Где:

-   `result.items` — массив объектов, соответствующих запросу. Каждый объект содержит:
    
    -   `address_name` — адрес объекта.
    -   `id` — ID объекта.
    -   `name` — название объекта.
    -   `type` — тип объекта.
-   `result.total` — общее количество объектов, соответствующих запросу.
    

Чтобы получить в ответе дополнительные поля, укажите их в параметре `fields` запроса. Подробнее см. в инструкции [Дополнительная информация об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional).

Подробнее о каждом параметре см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items).

## Тарифы и лимиты

-   Стоимость сервиса рассчитывается исходя из количества успешных запросов в месяц. Успешным запросом к API считается запрос, который возвращает HTTP-код 200 в поле `meta.code` в теле ответа, например:
    
    ```json
    {
        "meta": {
            "api_version": "3.0.17799",
            "code": 200,
            "issue_date": "20240524"
        },
        ...
    }
    ```
    
-   Для демо-ключей и ключей, созданных в рамках подписки, действуют лимиты на использование сервиса.
    
-   Актуальную стоимость и лимиты см. в инструкции [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).
    

## Варианты размещения

-   **Облако**: все актуальные методы Places API доступны через публичные endpoint-ы 2ГИС.
-   **On-Premise**: все актуальные методы Places API доступны при установке API-платформы 2ГИС в закрытом контуре. Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).

Методы, отмеченные как `deprecated`, устарели и не поддерживаются в обоих вариантах размещения.

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/places-api)

## Что дальше?

-   [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/objects) работы Places API.
-   [Справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items).
