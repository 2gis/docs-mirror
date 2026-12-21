# Обзор

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/overview

Geocoder API позволяет преобразовывать координаты объекта в адрес и наоборот, адрес в координаты.

## Песочница

Посмотрите, как работает API 2ГИС в действии — прямо в браузере, без установки.

[![Geocoder API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/playgrounds/2gis-playground-preview-geocoder.webp)

ГеокодингПодсказки

Geocoder API

Получите координаты по адресу или адрес по координатам

Попробовать





](https://platform.2gis.ru/ru/playground/geocoder/?utm_source=docs&utm_medium=referral&utm_campaign=api_geocoder)

## Основные возможности

Вы можете использовать:

-   Прямое геокодирование: определить координаты объекта по его адресу. Например, вы можете указать адрес доставки на карте и получить координаты объекта: запрос `Москва, улица Каретный ряд, 3, ст1` вернёт координаты `55.770784, 37.609256`.
-   Обратное геокодирование: определить адрес объекта по его координатам. Например, вы можете указать точку на карте и получить адрес здания, ближайшего к этой точке: запрос `55.770784, 37.609256` вернёт адрес `Москва, улица Каретный ряд, 3 ст1`.

Также вы можете обрабатывать результаты поиска: сортировать их, получать нужную страницу и т. д. Подробнее о каждом параметре см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/reference/3.0/items/geocode) и в разделе [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/examples/direct).

> [!TIP]
>
> **Расширенные возможности**
>
> Изучите [возможности других API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/overview) и дополните ваши сценарии работы с объектами на карте. Например, чтобы формировать подсказки при поиске объектов, используйте [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview). Если вы хотите создать поисковый виджет на карте, изучите готовый пример [интеграции поисковых API в веб-приложение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/tutorial).

## Дополнительная информация по запросу

Получение некоторой информации об объектах доступно только по запросу и за дополнительную плату. Чтобы приобрести доступ к полям ниже, свяжитесь с [отделом продаж 2ГИС](https://dev.2gis.ru/api#form).

Поля (указываются с помощью параметра `fields`):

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

Выполните шаги ниже, чтобы познакомиться с возможностями Geocoder API и отправить запросы на поиск объектов по адресу и координатам.

### Получение ключа доступа

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_geocoder)
2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к API. Подробнее о стоимости сервиса см. в разделе [Тарифы](#tariffs).
    
    > [!NOTE]
    > 
    > **Данные по запросу**
    > 
    > Для получения некоторой информации об объектах требуется дополнительное согласование. Изучите список полей для получения [дополнительной информации по запросу](#info-on-demand).
    

> [!TIP]
>
> **MCP-сервер**
>
> Используйте [MCP-сервер 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/ai/mcp-server/overview) для доступа к геоданным при работе с AI-агентами.

### Пример запроса

#### Прямое геокодирование

Запрос к Geocoder API для прямого геокодирования должен содержать:

1.  Адрес объекта, координаты которого нужно получить. Для повышения точности поиска укажите населённый пункт или регион в текстовом запросе или другое геоограничение поиска. Подробнее см. в инструкции [Поиск по адресу](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/examples/direct).
2.  Поле `fields=items.point,items.geometry.centroid` для получения координат объекта в ответе.
3.  Ваш [API-ключ](#get-access-key).

Чтобы получить координаты объекта по его адресу, отправьте GET-запрос к `/3.0/items/geocode`:

```bash
https://catalog.api.2gis.com/3.0/items/geocode?q=Москва, улица Каретный ряд, 3&fields=items.point,items.geometry.centroid&key=API_KEY
```

В запросе укажите:

-   `q=Москва, улица Каретный ряд, 3` — текстовый запрос для поиска объекта по адресу.
-   `fields=items.point,items.geometry.centroid` — включает в ответ поля с координатами объекта.
-   `key=API_KEY` — значение API-ключа.

#### Обратное геокодирование

Запрос к Geocoder API для обратного геокодирования должен содержать:

1.  Координаты точки, адрес которой нужно получить.
    
2.  (Рекомендуется) Детализация адреса в ответе с помощью параметра `fields=items.adm_div,items.address,items.full_address_name`, где:
    
    -   `items.adm_div` — детали административных единиц, к которым относится точка. Эти данные полезны в случаях, когда точка поиска попадает не в здание с конкретным адресом, а, например, на дорогу.
        
    -   `items.address` — детализированный адрес объекта с индексом и достопримечательностью поблизости.
        
    -   `items.full_address_name` — полный адрес объекта в виде строки в формате `<город>, <улица>, <дом с указанием корпуса, строения, литеры и т. д.>`. Этот готовый формат для использования в ваших сценариях или в других запросах для поиска и геокодирования.
        
        > [!NOTE]
        > 
        > **Формат адреса**
        > 
        > Приведённый выше формат адреса используется по умолчанию в объектах в Российской Федерации. Если вас интересует формат адреса в других регионах, обратитесь в службу поддержки: отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
        
3.  Ваш [API-ключ](#get-access-key).
    

Чтобы получить адрес объекта по его координатам, отправьте GET-запрос к `/3.0/items/geocode`:

```bash
https://catalog.api.2gis.com/3.0/items/geocode?lon=37.609484&lat=55.770763&fields=items.adm_div,items.address,items.full_address_name&key=API_KEY
```

В запросе укажите:

-   `lon=37.609484` — долгота точки.
-   `lat=55.770763` — широта точки.
-   `fields=items.adm_div,items.address,items.full_address_name` — включает в ответ поля с деталями адреса и полным адресом объекта.
-   `key=API_KEY` — значение API-ключа.

### Пример ответа

Ответы на запросы возвращаются в формате JSON.

#### Прямое геокодирование

Пример ответа:

```json
{
    "meta": {
        "api_version": "3.0.21070",
        "code": 200,
        "issue_date": "20260806"
    },
    "result": {
        "items": [
            {
                "address_name": "улица Каретный Ряд, 3 ст1",
                "full_name": "Москва, улица Каретный Ряд, 3 ст1",
                "geometry": {
                    "centroid": "POINT(37.609256 55.770784)"
                },
                "id": "4504235282731438",
                "name": "улица Каретный Ряд, 3 ст1",
                "point": {
                    "lat": 55.770784,
                    "lon": 37.609256
                },
                "purpose_name": "Культурно-развлекательный комплекс",
                "type": "building"
            }
        ],
        "total": 1
    }
}
```

Где:

-   `result.items` — массив объектов, соответствующих запросу. Каждый объект содержит:
    
    -   `address_name` — адрес объекта.
    -   `full_name` — полное название объекта.
    -   `geometry.centroid` — координаты центра объекта.
    -   `id` — ID объекта.
    -   `name` — название объекта.
    -   `point` — координаты объекта.
    -   `purpose_name` — назначение объекта.
    -   `type` — тип объекта.
-   `result.total` — общее количество объектов, соответствующих запросу.
    

Чтобы получить в ответе дополнительные поля, укажите их в параметре `fields` запроса. Подробнее о каждом параметре см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/reference/3.0/items/geocode).

#### Обратное геокодирование

Пример ответа:

```json
{
    "meta": {
        "api_version": "3.0.22125",
        "code": 200,
        "issue_date": "20261119"
    },
    "result": {
        "items": [
            {
                "address": {
                    "building_id": "4504235282731438",
                    "components": [
                        {
                            "number": "3 ст1",
                            "street": "улица Каретный Ряд",
                            "street_id": "4504338361748615",
                            "type": "street_number"
                        }
                    ],
                    "landmark_name": "сад Эрмитаж",
                    "postcode": "127006"
                },
                "address_name": "улица Каретный Ряд, 3 ст1",
                "adm_div": [
                    {
                        "id": "1",
                        "name": "Россия",
                        "type": "country"
                    },
                    {
                        "id": "5349042514588558",
                        "name": "Москва",
                        "type": "region"
                    },
                    {
                        "city_alias": "moscow",
                        "flags": {
                            "is_default": true,
                            "is_region_center": true
                        },
                        "id": "4504222397630173",
                        "is_default": true,
                        "name": "Москва",
                        "type": "city"
                    },
                    {
                        "id": "4504209512726536",
                        "name": "Тверской",
                        "type": "district"
                    }
                ],
                "building_name": "Здание театра Эрмитаж",
                "full_address_name": "Москва, улица Каретный Ряд, 3 ст1",
                "full_name": "Москва, улица Каретный Ряд, 3 ст1",
                "id": "4504235282731438",
                "name": "улица Каретный Ряд, 3 ст1",
                "purpose_name": "Культурно-развлекательный комплекс",
                "type": "building"
            },
            {
                "adm_div": [
                    {
                        "id": "1",
                        "name": "Россия",
                        "type": "country"
                    },
                    {
                        "id": "5349042514588558",
                        "name": "Москва",
                        "type": "region"
                    },
                    {
                        "city_alias": "moscow",
                        "flags": {
                            "is_default": true,
                            "is_region_center": true
                        },
                        "id": "4504222397630173",
                        "is_default": true,
                        "name": "Москва",
                        "type": "city"
                    }
                ],
                "full_name": "Москва, Сад Эрмитаж",
                "id": "4504286822140845",
                "name": "Сад Эрмитаж",
                "subtype": "place",
                "type": "adm_div"
            },
            {
                "adm_div": [
                    {
                        "id": "1",
                        "name": "Россия",
                        "type": "country"
                    },
                    {
                        "id": "5349042514588558",
                        "name": "Москва",
                        "type": "region"
                    },
                    {
                        "city_alias": "moscow",
                        "flags": {
                            "is_default": true,
                            "is_region_center": true
                        },
                        "id": "4504222397630173",
                        "is_default": true,
                        "name": "Москва",
                        "type": "city"
                    }
                ],
                "full_name": "Москва, Тверской",
                "id": "4504209512726536",
                "name": "Тверской",
                "subtype": "district",
                "type": "adm_div"
            },
            {
                "adm_div": [
                    {
                        "id": "1",
                        "name": "Россия",
                        "type": "country"
                    },
                    {
                        "id": "5349042514588558",
                        "name": "Москва",
                        "type": "region"
                    },
                    {
                        "city_alias": "moscow",
                        "flags": {
                            "is_default": true,
                            "is_region_center": true
                        },
                        "id": "4504222397630173",
                        "is_default": true,
                        "name": "Москва",
                        "type": "city"
                    }
                ],
                "full_name": "Москва, Центральный административный округ",
                "id": "4504647599390721",
                "name": "Центральный административный округ",
                "subtype": "division",
                "type": "adm_div"
            },
            {
                "adm_div": [
                    {
                        "id": "1",
                        "name": "Россия",
                        "type": "country"
                    },
                    {
                        "id": "5349042514588558",
                        "name": "Москва",
                        "type": "region"
                    }
                ],
                "full_name": "Москва",
                "id": "4504222397630173",
                "name": "Москва",
                "subtype": "city",
                "type": "adm_div"
            },
            {
                "full_name": "Москва город федерального значения",
                "id": "5349042514588558",
                "name": "Москва город федерального значения",
                "subtype": "region",
                "type": "adm_div"
            }
        ],
        "total": 6
    }
}
```

Где:

-   `result.items` — массив объектов, соответствующих запросу. Каждый объект содержит:
    
    -   `address` — адрес объекта:
        
        -   `building_id` — ID здания.
        -   `components` — массив компонентов адреса объекта.
        -   `landmark_name` — название достопримечательностей, расположенных рядом с объектом.
        -   `postcode` — почтовый индекс объекта.
    -   `address_name` — адрес объекта.
        
    -   `full_address_name` — полный адрес объекта с указанием города.
        
    -   `adm_div` — административные деления, которым принадлежит адрес объекта.
        
    -   `full_name` — полное название объекта.
        
    -   `id` — ID объекта.
        
    -   `name` — название объекта.
        
    -   `purpose_name` — назначение объекта.
        
    -   `subtype` — подтип объекта.
        
    -   `type` — тип объекта.
        
-   `result.total` — общее количество объектов, соответствующих запросу.
    

Чтобы получить в ответе дополнительные поля, укажите их в параметре `fields` запроса. Подробнее о каждом параметре см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/reference/3.0/items/geocode).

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

-   **Облако**: все актуальные методы Geocoder API доступны через публичные endpoint-ы 2ГИС.
-   **On-Premise**: при установке API-платформы 2ГИС в закрытом контуре доступны все актуальные методы Geocoder API, кроме геокодирования по IP-адресу ([/3.0/items/geocode/byip](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/reference/3.0/items/geocode/byip)). Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).

Методы, отмеченные как `deprecated`, устарели и не поддерживаются в обоих вариантах размещения.

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/geocoder)

## Что дальше?

-   [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/examples/direct) работы Geocoder API.
-   [Справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/reference/3.0/items/geocode).
