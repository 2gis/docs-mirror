# Categories API

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/overview

Categories API предоставляет информацию о категориях. Категория — это группа, объединяющая компании по сферам деятельности.

Когда пользователь хочет получить детальную информацию по одной интересующей его компании, он ищет её по названию. Когда пользователь ещё не знает, какая компания ему нужна, он сначала изучает список компаний в интересующей его категории. В этом случае Categories API предоставляет информацию о категориях.

В Categories API представлены два типа категорий:

-   Объединяющая категория — объект, который соответствует обобщённой сфере деятельности и содержит ссылки на дочерние категории. Дочерние категории соответствуют более конкретным направлениям деятельности в этой сфере.
-   Категория — объект, который соответствует определённой сфере деятельности.

> [!TIP]
>
> **Расширенные возможности**
>
> Изучите также [возможности других API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api-platform?tab=search) и дополните ваши сценарии работы с объектами на карте.

## Начало работы

1.  Получите ключ доступа:
    
    1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
        
        [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_categories)
    2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к API. Подробнее о стоимости сервиса см. в разделе [Тарифы](#tariffs).
        
2.  Изучите [формат запроса](#request-format) и [формат ответа](#response-format).
    
3.  Изучите [примеры запросов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/examples) к Categories API и полный [справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/reference/2.0/catalog/rubric/search).
    

## Формат запроса

Чтобы найти категорию, отправьте GET-запрос к [/2.0/catalog/rubric/search](https://docs.2gis.com/api/search/categories/reference/2.0/catalog/rubric/search).

**Пример запроса:**

```http
https://catalog.api.2gis.com/2.0/catalog/rubric/search?q=кафе&region_id=32&key=API_KEY
```

Параметры запроса:

-   `q=кафе` — поиск выполняется по названию категории «кафе».
-   `region_id=32` — идентификатор региона, в котором выполняется поиск.
-   `locale` (необязательный) — язык поиска и ответа, например `locale=ru_RU`. По умолчанию используется язык региона (например, для Казахстана — казахский).
-   `key=API_KEY` — ваш ключ API.

## Формат ответа

Ответ возвращается в формате JSON:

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
                "alias": "kafe_konditerskie_kofejjni",
                "branch_count": 3214,
                "caption": "Кофейни",
                "id": "162",
                "keyword": "Кафе-кондитерские / Кофейни",
                "name": "Кафе-кондитерские / Кофейни",
                "org_count": 1665,
                "parent_id": "2",
                "title": "Кофейни",
                "type": "rubric"
            },
         ...
        ],
        "total": 16
    }
}
```

Параметры ответа:

-   `result.items` — список найденных категорий:
    -   `alias` — псевдоним категории.
    -   `branch_count` — количество филиалов в категории.
    -   `id` — ID категории.
    -   `keyword` — ключевые слова категории.
    -   `name`, `caption`, `title` — название категории.
    -   `org_count` — количество организаций в категории.
    -   `parent_id` — ID объединяющей категории.
    -   `type` — тип категории: `rubric` (обычная) или `general_rubric` (объединяющая).
-   `result.total` — общее количество найденных категорий.

Подробнее о параметрах см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/reference/2.0/catalog/rubric/search).

## Пример использования

Например, чтобы получить список компаний в определённой категории, вы можете использовать Categories API совместно с [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview):

1 Отправьте запрос к Categories API на получение ID категории:

-   Вариант 1. Поиск по названию категории:

```http
     https://catalog.api.2gis.com/2.0/catalog/rubric/search?q=кафе&region_id=32&key=API_KEY
```

-   Вариант 2. Получение списка категорий и выбор нужной категории из списка:

```http
     https://catalog.api.2gis.com/2.0/catalog/rubric/list?region_id=32&key=API_KEY
```

2 Отправьте запрос к Places API на получение списка компаний в выбранной категории. В запрос можно передать несколько категорий через запятую:

-   Вариант 1. Поиск компаний по ключевому слову с фильтром по категории:

```http
     https://catalog.api.2gis.com/3.0/items?q=Буше&rubric_id=162&location=37.627798,55.755355&key=API_KEY
```

-   Вариант 2. Получение всех компаний в категории:

```http
     https://catalog.api.2gis.com/3.0/items?rubric_id=162&location=37.627798,55.755355&key=API_KEY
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

-   **Облако**: все методы Categories API доступны через публичные endpoint-ы 2ГИС.
-   **On-Premise**: все методы Categories API доступны при установке API-платформы 2ГИС в закрытом контуре. Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/catalog)
