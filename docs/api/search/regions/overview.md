# Обзор

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview

Regions API используется для выбора региона, в границах которого выполняется поиск организаций, зданий и мест.

Регион (`region_id`) в поисковых API — это агломерация, включающая крупный город и ближайшие населённые пункты, а также города-спутники. Это территории с повышенной детализацией карты и подробным набором данных и атрибутов справочника. Территории за границами региона (населённые пункты, область в целом, край, республика и т. д.) называются сегментами (`segment_id`).

Обратите внимание, что регионы и сегменты отвечают только внутреннему формату хранения данных в 2ГИС и в общем случае никак не связаны с субъектами Российской Федерации.

Для работы с местами и компаниями за границами регионов используется поиск с геоограничениями.

> [!TIP]
>
> **Расширенные возможности**
>
> Изучите также [возможности других API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api-platform?tab=search) и дополните ваши сценарии работы с объектами на карте.

## Начало работы

1.  Получите ключ доступа:
    
    1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
        
        [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_regions)
    2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к API. Подробнее о стоимости сервиса см. в разделе [Тарифы](#tariffs).
        
2.  Изучите [формат запроса](#request) и [формат ответа](#response).
    
3.  Изучите [примеры запросов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/examples) к Regions API и полный [справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/reference/2.0/region/list).
    

## Формат запроса

Пример запроса:

```http
https://catalog.api.2gis.com/2.0/region/search?q=Москва&key=YOUR_KEY
```

В запросе используются следующие параметры:

-   `q=Москва` — поиск выполняется по запросу «Москва».
-   `key=YOUR_KEY` — ваш ключ API.

## Формат ответа

Ответ на запрос возвращается в формате JSON:

```json
{
    "meta": {
        "api_version": "2.0.448950",
        "code": 200,
        "issue_date": "20200629"
    },
    "result": {
        "items": [
            {
                "id": "32",
                "name": "Москва",
                "type": "region"
            }
        ],
        "total": 1
    }
}
```

## Примеры использования

### Определение области поиска

```http
https://catalog.api.2gis.com/2.0/region/search?q=Москва&key=YOUR_KEY
```

### Поиск категории с указанием области поиска

```http
https://catalog.api.2gis.com/2.0/catalog/rubric/search?q=кафе&region_id=32&key=YOUR_KEY
```

### Поиск филиалов в найденной рубрике

```http
https://catalog.api.2gis.com/3.0/items?rubric_id=162&sort_point=37.622161%2C55.751597&key=YOUR_KEY
```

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

-   **Облако**: все методы Regions API доступны через публичные endpoint-ы 2ГИС.
-   **On-Premise**: все методы Regions API доступны при установке API-платформы 2ГИС в закрытом контуре. Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/catalog)
