# Объекты

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/objects

**Объекты** — это реальные объекты инфраструктуры, которые вы можете отмечать на карте и отображать в виде слоёв. Объектами могут быть здания, сооружения, скважины и т. д. Подробнее об объектах см. в разделе [Объекты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/objects) Руководства администратора.

## Создание объекта

Чтобы создать объект, отправьте POST-запрос к [`/v1/infrastructure-objects`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-objects#tag/infrastructure-objects/operation/createInfrastructureObject) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название объекта.
    
-   `template_id` (обязательный параметр) — ID [шаблона объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates).
    
-   `attributes` — массив атрибутов объекта. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-object-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-object-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-objects' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Здание 2",
     "template_id": "9ce8fea2-4d82-4c87-a4ef-2caba114a175",
     "attributes": [
       {
         "attribute_id": "a42623da-2bb7-4127-9172-716f9a7b5aab",
         "type": "text",
         "value": "Здание 2"
       },
       {
         "attribute_id": "9372bea8-f62f-465c-b9e2-851cbfda7bae",
         "type": "address_assignment",
         "value": {
           "name": "Москва, Петровский парк",
           "point": {
             "lat": 55.792146,
             "lon": 37.555828
           }
         }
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
>     "id": "bd196207-2ee9-4348-b747-3485aaa7daa1",
>     "template_id": "9ce8fea2-4d82-4c87-a4ef-2caba114a175",
>     "name": "Здание 2",
>     "attributes": [
>         {
>             "attribute_id": "a42623da-2bb7-4127-9172-716f9a7b5aab",
>             "type": "text",
>             "value": "Здание 2"
>         },
>         {
>             "attribute_id": "9372bea8-f62f-465c-b9e2-851cbfda7bae",
>             "type": "address_assignment",
>             "value": {
>                 "name": "Москва, Петровский парк",
>                 "point": {
>                     "lat": 55.792146,
>                     "lon": 37.555828
>                 }
>             }
>         }
>     ],
>     "created_at": "2026-11-24T14:23:35.241241Z",
>     "updated_at": "2026-11-24T14:23:35.241241Z"
> }
> ```

## Получение списка объектов

Вы можете получить список объектов с данными о них: ID объекта, ID шаблона, названием, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список объектов, отправьте GET-запрос к [`/v1/infrastructure-objects`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-objects#tag/infrastructure-objects/operation/listInfrastructureObjects) с параметром `limit` — максимальным количеством объектов в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-objects?limit=3' \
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
>             "id": "7738a70c-eaa9-41e6-a7de-c707e6f7e3cc",
>             "template_id": "9ce8fea2-4d82-4c87-a4ef-2caba114a175",
>             "name": "Здание 1",
>             "attributes": [
>                 {
>                     "attribute_id": "a42623da-2bb7-4127-9172-716f9a7b5aab",
>                     "type": "text",
>                     "value": "Здание 1"
>                 },
>                 {
>                     "attribute_id": "9372bea8-f62f-465c-b9e2-851cbfda7bae",
>                     "type": "address_assignment",
>                     "value": {
>                         "name": "Талдомский городской округ",
>                         "point": {
>                             "lat": 56.8356198744327,
>                             "lon": 37.96529973745086
>                         }
>                     }
>                 },
>                 {
>                     "attribute_id": "3d3e4754-aff5-4bae-860e-c13359e8fbf8",
>                     "type": "file",
>                     "value": {
>                         "file_ids": [
>                             "0f20d11e-29b7-4d7f-aa41-d6bae02a75cb"
>                         ]
>                     }
>                 }
>             ],
>             "created_at": "2026-10-14T08:43:34.052291Z",
>             "updated_at": "2026-10-14T08:44:21.537582Z"
>         },
>         {
>             "id": "7e851bc0-4a2c-4c19-b39f-d3b37f2b8a53",
>             "template_id": "e450eb6a-b910-41e2-a5e5-30726271f3b0",
>             "name": "Скважина 2",
>             "attributes": [
>                 {
>                     "attribute_id": "6fcd9e3e-0c45-423b-a625-44c00658585a",
>                     "type": "text",
>                     "value": "Скважина 2"
>                 },
>                 {
>                     "attribute_id": "2e23a761-473c-428b-ac5e-027a8ae87bd0",
>                     "type": "address_assignment",
>                     "value": {
>                         "name": "Сергиево-Посадский городской округ",
>                         "point": {
>                             "lat": 56.63885470421875,
>                             "lon": 37.80856535454424
>                         }
>                     }
>                 }
>             ],
>             "created_at": "2026-10-13T12:12:25.150209Z",
>             "updated_at": "2026-10-13T12:12:25.150209Z"
>         },
>         {
>             "id": "d40e1d37-667c-43ee-9d2b-f6a808b65954",
>             "template_id": "e450eb6a-b910-41e2-a5e5-30726271f3b0",
>             "name": "Скважина 1",
>             "attributes": [
>                 {
>                     "attribute_id": "6fcd9e3e-0c45-423b-a625-44c00658585a",
>                     "type": "text",
>                     "value": "Скважина 1"
>                 },
>                 {
>                     "attribute_id": "2e23a761-473c-428b-ac5e-027a8ae87bd0",
>                     "type": "address_assignment",
>                     "value": {
>                         "name": "Сергиево-Посадский городской округ",
>                         "point": {
>                             "lat": 56.63259177067098,
>                             "lon": 37.80084469317761
>                         }
>                     }
>                 }
>             ],
>             "created_at": "2026-10-13T12:12:13.799126Z",
>             "updated_at": "2026-10-13T12:12:13.799126Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, тип и значение.

## Получение объекта по ID

Вы можете получить данные объекта по его идентификатору: ID шаблона, название, дату и время создания и обновления и список атрибутов.

Чтобы получить данные объекта, отправьте GET-запрос к [`/v1/infrastructure-objects/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-objects#tag/infrastructure-objects/operation/getInfrastructureObject), где `{id}` — идентификатор объекта.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-objects/d40e1d37-667c-43ee-9d2b-f6a808b65954' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "d40e1d37-667c-43ee-9d2b-f6a808b65954",
>     "template_id": "e450eb6a-b910-41e2-a5e5-30726271f3b0",
>     "name": "Скважина 1",
>     "attributes": [
>         {
>             "attribute_id": "6fcd9e3e-0c45-423b-a625-44c00658585a",
>             "type": "text",
>             "value": "Скважина 1"
>         },
>         {
>             "attribute_id": "2e23a761-473c-428b-ac5e-027a8ae87bd0",
>             "type": "address_assignment",
>             "value": {
>                 "name": "Сергиево-Посадский городской округ",
>                 "point": {
>                     "lat": 56.63259177067098,
>                     "lon": 37.80084469317761
>                 }
>             }
>         }
>     ],
>     "created_at": "2026-10-13T12:12:13.799126Z",
>     "updated_at": "2026-10-13T12:12:13.799126Z"
> }
> ```

Каждый атрибут содержит ID, тип и значение.

## Изменение объекта

> [!WARNING]
>
> **предупреждение**
>
> Объект полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить объект, отправьте PUT-запрос к [`/v1/infrastructure-objects/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-objects#tag/infrastructure-objects/operation/updateInfrastructureObject), где `{id}` — идентификатор объекта, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название объекта.
    
-   `attributes` (обязательный параметр) — массив атрибутов объекта. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-object-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-object-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-objects/d40e1d37-667c-43ee-9d2b-f6a808b65954' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Новая скважина",
     "attributes": [
       {
         "attribute_id": "6fcd9e3e-0c45-423b-a625-44c00658585a",
         "type": "text",
         "value": "Новая скважина"
       },
       {
         "attribute_id": "2e23a761-473c-428b-ac5e-027a8ae87bd0",
         "type": "address_assignment",
         "value": {
           "name": "Московская область",
           "point": {
             "lat": 56.63259177067098,
             "lon": 37.80084469317761
           }
         }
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
>     "id": "d40e1d37-667c-43ee-9d2b-f6a808b65954",
>     "template_id": "e450eb6a-b910-41e2-a5e5-30726271f3b0",
>     "name": "Новая скважина",
>     "attributes": [
>         {
>             "attribute_id": "6fcd9e3e-0c45-423b-a625-44c00658585a",
>             "type": "text",
>             "value": "Новая скважина"
>         },
>         {
>             "attribute_id": "2e23a761-473c-428b-ac5e-027a8ae87bd0",
>             "type": "address_assignment",
>             "value": {
>                 "name": "Московская область",
>                 "point": {
>                     "lat": 56.63259177067098,
>                     "lon": 37.80084469317761
>                 }
>             }
>         }
>     ],
>     "created_at": "2026-10-13T12:12:13.799126Z",
>     "updated_at": "2026-11-24T14:31:20.176489Z"
> }
> ```

## Удаление объекта

> [!WARNING]
>
> **предупреждение**
>
> Восстановить объект после удаления невозможно.

Чтобы удалить объект, отправьте DELETE-запрос к [`/v1/infrastructure-objects/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-objects#tag/infrastructure-objects/operation/deleteInfrastructureObject), где `{id}` — идентификатор объекта.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-objects/d40e1d37-667c-43ee-9d2b-f6a808b65954' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
