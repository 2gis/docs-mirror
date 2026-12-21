# Справочники

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/directories

**Справочники** — это группы признаков, которые содержат дополнительную справочную информацию об агентах или задачах. Подробнее о справочниках см. в разделе [Справочники](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/directories) Руководства администратора.

## Создание справочника

Чтобы создать справочник, отправьте POST-запрос к [`/v1/dictionaries`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/createDictionary) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название справочника.
    
-   `items` — массив объектов справочника:
    
    -   `label` (обязательный параметр) — название объекта справочника.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Тип транспорта",
     "items": [
       {
         "label": "Автомобиль"
       },
       {
         "label": "Велосипед"
       }
     ]
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "17bdb2d4-403a-433a-bf66-d9683a4b499d",
>     "name": "Тип транспорта",
>     "items": [
>         {
>             "id": "69aa36d1-0c1d-437c-9867-e703f9d94499",
>             "label": "Автомобиль",
>             "ordering": 0,
>             "created_at": "2026-11-19T08:32:07.430888Z",
>             "updated_at": "2026-11-19T08:32:07.430888Z"
>         },
>         {
>             "id": "ad804b02-2ff8-4688-b4cc-956952b104a9",
>             "label": "Велосипед",
>             "ordering": 1,
>             "created_at": "2026-11-19T08:32:07.430888Z",
>             "updated_at": "2026-11-19T08:32:07.430888Z"
>         }
>     ],
>     "created_at": "2026-11-19T08:32:07.430888Z",
>     "updated_at": "2026-11-19T08:32:07.430888Z"
> }
> ```

## Получение списка справочников

Вы можете получить список справочников с данными о них: ID, названием, датой и временем создания и обновления и списком объектов справочника.

Чтобы получить список справочников и их объектов, отправьте GET-запрос к [`/v1/dictionaries`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/listDictionaries) с параметром `limit` — максимальным количеством справочников в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries?limit=2' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "items": [
>         {
>             "id": "4596eb86-fd9d-442e-9304-d3c567db0f17",
>             "name": "Тип транспорта",
>             "items": [
>                 {
>                     "id": "faa298c1-9cde-4f6a-9424-c66deb626814",
>                     "label": "Автомобиль",
>                     "ordering": 0,
>                     "created_at": "2026-09-03T12:03:16.487584Z",
>                     "updated_at": "2026-09-03T12:03:16.487584Z"
>                 },
>                 {
>                     "id": "fbae8d16-7382-4937-b0de-0814125fc5c1",
>                     "label": "Велосипед",
>                     "ordering": 1,
>                     "created_at": "2026-09-03T12:03:16.487584Z",
>                     "updated_at": "2026-09-03T12:03:16.487584Z"
>                 }
>             ],
>             "created_at": "2026-09-03T12:03:16.487584Z",
>             "updated_at": "2026-09-03T12:03:16.487584Z"
>         },
>         {
>             "id": "14407f90-e695-4857-b62e-d5c3c7540733",
>             "name": "Навыки доставки",
>             "items": [
>                 {
>                     "id": "dcbcc460-92b5-4e97-991c-153c83cd09a7",
>                     "label": "Хрупкое",
>                     "ordering": 0,
>                     "created_at": "2026-09-03T11:54:59.634812Z",
>                     "updated_at": "2026-09-03T11:54:59.634812Z"
>                 },
>                 {
>                     "id": "bfbb64ea-450f-4684-ae74-39d53ce55502",
>                     "label": "Документы",
>                     "ordering": 1,
>                     "created_at": "2026-09-03T11:54:59.634812Z",
>                     "updated_at": "2026-09-03T11:54:59.634812Z"
>                 }
>             ],
>             "created_at": "2026-09-03T11:54:59.634812Z",
>             "updated_at": "2026-09-03T11:54:59.634812Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый объект содержит ID, название, порядок в списке, дату и время создания и обновления.

## Получение справочника по ID

Вы можете получить данные справочника по его идентификатору: название, дату и время создания и обновления и список объектов справочника.

Чтобы получить данные справочника, отправьте GET-запрос к [`/v1/dictionaries/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/getDictionary), где `{id}` — идентификатор справочника.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries/17bdb2d4-403a-433a-bf66-d9683a4b499d' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "17bdb2d4-403a-433a-bf66-d9683a4b499d",
>     "name": "Тип транспорта",
>     "items": [
>         {
>             "id": "69aa36d1-0c1d-437c-9867-e703f9d94499",
>             "label": "Автомобиль",
>             "ordering": 0,
>             "created_at": "2026-11-19T08:32:07.430888Z",
>             "updated_at": "2026-11-19T08:32:07.430888Z"
>         },
>         {
>             "id": "ad804b02-2ff8-4688-b4cc-956952b104a9",
>             "label": "Велосипед",
>             "ordering": 1,
>             "created_at": "2026-11-19T08:32:07.430888Z",
>             "updated_at": "2026-11-19T08:32:07.430888Z"
>         }
>     ],
>     "created_at": "2026-11-19T08:32:07.430888Z",
>     "updated_at": "2026-11-19T08:32:07.430888Z"
> }
> ```

Каждый объект содержит ID, название, порядок в списке, дату и время создания и обновления.

## Переименование справочника

Чтобы изменить название справочника, отправьте PUT-запрос к [`/v1/dictionaries/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/updateDictionary), где `{id}` — идентификатор справочника, и передайте в теле запроса обязательный параметр `name` — новое название справочника.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries/17bdb2d4-403a-433a-bf66-d9683a4b499d' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Возможные типы транспорта"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "17bdb2d4-403a-433a-bf66-d9683a4b499d",
>     "name": "Возможные типы транспорта",
>     "items": [
>         {
>             "id": "69aa36d1-0c1d-437c-9867-e703f9d94499",
>             "label": "Автомобиль",
>             "ordering": 0,
>             "created_at": "2026-11-19T08:32:07.430888Z",
>             "updated_at": "2026-11-19T08:32:07.430888Z"
>         },
>         {
>             "id": "ad804b02-2ff8-4688-b4cc-956952b104a9",
>             "label": "Велосипед",
>             "ordering": 1,
>             "created_at": "2026-11-19T08:32:07.430888Z",
>             "updated_at": "2026-11-19T08:32:07.430888Z"
>         }
>     ],
>     "created_at": "2026-11-19T08:32:07.430888Z",
>     "updated_at": "2026-11-19T08:40:38.374802Z"
> }
> ```

## Добавление объекта в справочник

Чтобы добавить объект в справочник, отправьте POST-запрос к [`/v1/dictionaries/{id}/items`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/createDictionaryItem), где `{id}` — идентификатор справочника, и передайте в теле запроса обязательный параметр `label` — название объекта справочника.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries/17bdb2d4-403a-433a-bf66-d9683a4b499d/items' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "label": "Общественный транспорт"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "35de7ff7-bf93-4eeb-b8a8-3e88d54ac42f",
>     "label": "Общественный транспорт",
>     "ordering": 2,
>     "created_at": "2026-11-19T08:43:45.391621Z",
>     "updated_at": "2026-11-19T08:43:45.391621Z"
> }
> ```

## Изменение объекта справочника

Чтобы изменить объект справочника, отправьте PATCH-запрос к [`/v1/dictionaries/{id}/items/{item_id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/updateDictionaryItem), где:

-   `{id}` — идентификатор справочника.
-   `{item_id}` — идентификатор объекта справочника.

Передайте в теле запроса обязательный параметр `label` — название объекта справочника.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries/17bdb2d4-403a-433a-bf66-d9683a4b499d/items/f1283159-cbc7-4030-bd4e-556432378e59' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "label": "Мотоцикл"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "f1283159-cbc7-4030-bd4e-556432378e59",
>     "label": "Мотоцикл",
>     "ordering": 2,
>     "created_at": "2026-11-19T08:50:06.542952Z",
>     "updated_at": "2026-11-19T08:51:01.213888Z"
> }
> ```

## Удаление объекта из справочника

Чтобы удалить объект из справочника, отправьте DELETE-запрос к [`/v1/dictionaries/{id}/items/{item_id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/deleteDictionaryItem), где:

-   `{id}` — идентификатор справочника.
-   `{item_id}` — идентификатор объекта справочника.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries/17bdb2d4-403a-433a-bf66-d9683a4b499d/items/35de7ff7-bf93-4eeb-b8a8-3e88d54ac42f' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.

## Удаление справочника

> [!WARNING]
>
> **предупреждение**
>
> Справочник будет удалён из всех шаблонов, в которые был добавлен. Восстановить справочник после удаления невозможно.

Чтобы удалить справочник, отправьте DELETE-запрос к [`/v1/dictionaries/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/directories#tag/dictionaries/operation/deleteDictionary), где `{id}` — идентификатор справочника.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/dictionaries/17bdb2d4-403a-433a-bf66-d9683a4b499d' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
