# Задачи

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/tasks

Вы можете создавать **задачи** для агентов, например: доставить груз, провести инспекцию и т. д. Подробнее о задачах см. в разделе [Задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/tasks) Руководства администратора.

## Создание задачи

Чтобы создать задачу, отправьте POST-запрос к [`/v1/tasks`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/tasks#tag/tasks/operation/createTask) и передайте в теле запроса следующие параметры:

-   `template_id` (обязательный параметр) — ID [шаблона задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates).
    
-   `attributes` (обязательный параметр) — массив атрибутов задачи. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-task-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-task-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "template_id": "ba92abba-3cfe-4611-8be5-608c208b8273",
      "attributes": [
         {
            "data": {
               "attribute_id": "c29c9443-4f1d-4488-ae1f-0e0a7f039150",
               "type": "time_windows_settings",
               "value": {
                  "timezone": "Europe/Moscow",
                  "time_windows": [
                     {
                        "from": "2026-11-25T09:00:00Z",
                        "to": "2026-11-25T12:00:00Z"
                     }
                  ]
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
>     "id": "2206e14e-195e-43be-97b5-3e9ca53f032a",
>     "template_id": "ba92abba-3cfe-4611-8be5-608c208b8273",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "e69a5ebf-7cc0-4cde-a942-afbae7c60480",
>                 "type": "text",
>                 "value": "T-027"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "c29c9443-4f1d-4488-ae1f-0e0a7f039150",
>                 "type": "time_windows_settings",
>                 "value": {
>                     "timezone": "Europe/Moscow",
>                     "time_windows": [
>                         {
>                             "from": "2026-11-25T09:00:00Z",
>                             "to": "2026-11-25T12:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         }
>     ],
>     "status_alias": "created",
>     "created_at": "2026-11-24T17:00:21.111305Z",
>     "updated_at": "2026-11-24T17:00:21.111305Z"
> }
> ```

## Получение списка задач

Вы можете получить список задач с данными о них: ID задачи, ID шаблона, статусом, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список задач, отправьте GET-запрос к [`/v1/tasks`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/tasks#tag/tasks/operation/listTasks) с параметром `limit` — максимальным количеством задач в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks?limit=2' \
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
>             "id": "8d7f74f6-1727-4380-a730-75b3f4adcdfa",
>             "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "173c199b-2d20-4872-81f5-37c85aca9628",
>                         "type": "time_windows_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "time_windows": [
>                                 {
>                                     "from": "2026-09-08T07:00:00.000Z",
>                                     "to": "2026-09-08T13:00:00.000Z"
>                                 }
>                             ],
>                             "is_hard": false,
>                             "service_duration_min": 30
>                         }
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                         "type": "text",
>                         "value": "Задача 1"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "35b72fd7-f039-4799-896b-f7623902631b",
>                         "type": "skill",
>                         "value": [
>                             "8568767c-1c2a-4a29-9160-d14d1bd55993"
>                         ]
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "6f777856-d6a0-486e-a268-92a6f2b5a0f9",
>                         "type": "customer_info",
>                         "value": {
>                             "name": "Анна"
>                         }
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-09-01T14:11:37.451586Z",
>             "updated_at": "2026-11-24T16:55:12.770537Z"
>         },
>         {
>             "id": "e6d3e178-fe65-4201-95e7-37f5f4d94741",
>             "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "35b72fd7-f039-4799-896b-f7623902631b",
>                         "type": "skill"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "6f777856-d6a0-486e-a268-92a6f2b5a0f9",
>                         "type": "customer_info",
>                         "value": {
>                             "name": "Иван"
>                         }
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "173c199b-2d20-4872-81f5-37c85aca9628",
>                         "type": "time_windows_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "time_windows": [
>                                 {
>                                     "from": "2026-09-08T07:00:00.000Z",
>                                     "to": "2026-09-08T17:00:00.000Z"
>                                 }
>                             ],
>                             "is_hard": false,
>                             "service_duration_min": 20
>                         }
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                         "type": "text",
>                         "value": "Задача 2"
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-09-01T14:12:31.855837Z",
>             "updated_at": "2026-11-24T16:55:28.126418Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, тип и значение.

## Получение задачи по ID

Вы можете получить данные задачи по её идентификатору: ID шаблона, статус, дату и время создания и обновления и список атрибутов.

Чтобы получить данные задачи, отправьте GET-запрос к [`/v1/tasks/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/tasks#tag/tasks/operation/getTask), где `{id}` — идентификатор задачи.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks/8d7f74f6-1727-4380-a730-75b3f4adcdfa' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "8d7f74f6-1727-4380-a730-75b3f4adcdfa",
>     "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                 "type": "text",
>                 "value": "Задача 1"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "173c199b-2d20-4872-81f5-37c85aca9628",
>                 "type": "time_windows_settings",
>                 "value": {
>                     "timezone": "Europe/Moscow",
>                     "time_windows": [
>                         {
>                             "from": "2026-09-08T07:00:00.000Z",
>                             "to": "2026-09-08T13:00:00.000Z"
>                         }
>                     ],
>                     "is_hard": false,
>                     "service_duration_min": 30
>                 }
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "35b72fd7-f039-4799-896b-f7623902631b",
>                 "type": "skill",
>                 "value": [
>                     "8568767c-1c2a-4a29-9160-d14d1bd55993"
>                 ]
>             }
>         }
>     ],
>     "status_alias": "created",
>     "created_at": "2026-09-01T14:11:37.451586Z",
>     "updated_at": "2026-11-24T16:55:12.770537Z"
> }
> ```

Каждый атрибут содержит ID, тип и значение.

## Изменение задачи

> [!WARNING]
>
> **предупреждение**
>
> Задача полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить задачу, отправьте PUT-запрос к [`/v1/tasks/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/tasks#tag/tasks/operation/updateTask), где `{id}` — идентификатор задачи, и передайте в теле запроса новые значения параметров:

-   `id` (обязательный параметр) — идентификатор задачи, должен совпадать с идентификатором в URL.
    
-   `attributes` — массив атрибутов задачи. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-task-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-task-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks/2206e14e-195e-43be-97b5-3e9ca53f032a' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "id": "2206e14e-195e-43be-97b5-3e9ca53f032a",
      "attributes": [
         {
            "data": {
               "attribute_id": "c29c9443-4f1d-4488-ae1f-0e0a7f039150",
               "type": "time_windows_settings",
               "value": {
                  "timezone": "Europe/Moscow",
                  "time_windows": [
                     {
                        "from": "2026-11-26T10:00:00Z",
                        "to": "2026-11-26T13:00:00Z"
                     }
                  ]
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
>     "id": "2206e14e-195e-43be-97b5-3e9ca53f032a",
>     "template_id": "ba92abba-3cfe-4611-8be5-608c208b8273",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "c29c9443-4f1d-4488-ae1f-0e0a7f039150",
>                 "type": "time_windows_settings",
>                 "value": {
>                     "timezone": "Europe/Moscow",
>                     "time_windows": [
>                         {
>                             "from": "2026-11-26T10:00:00Z",
>                             "to": "2026-11-26T13:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         }
>     ],
>     "status_alias": "created",
>     "created_at": "2026-11-24T17:00:21.111305Z",
>     "updated_at": "2026-11-24T17:06:58.121715Z"
> }
> ```

## Изменение статуса задачи

Чтобы изменить статус задачи, отправьте PUT-запрос к [`/v1/tasks/{id}/status`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/tasks#tag/tasks/operation/setTaskStatus), где `{id}` — идентификатор задачи, и передайте в теле запроса обязательный параметр `status_alias` — новый статус задачи.

Возможные статусы задач:

-   `created` — создана,
-   `ready` — готова к выполнению,
-   `in_progress` — выполняется,
-   `completed` — выполнена,
-   `cancelled` — отменена.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks/2206e14e-195e-43be-97b5-3e9ca53f032a/status' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "status_alias": "completed"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "2206e14e-195e-43be-97b5-3e9ca53f032a",
>     "template_id": "ba92abba-3cfe-4611-8be5-608c208b8273",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "e69a5ebf-7cc0-4cde-a942-afbae7c60480",
>                 "type": "text",
>                 "value": "T-027"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "c29c9443-4f1d-4488-ae1f-0e0a7f039150",
>                 "type": "time_windows_settings",
>                 "value": {
>                     "timezone": "Europe/Moscow",
>                     "time_windows": [
>                         {
>                             "from": "2026-11-26T10:00:00Z",
>                             "to": "2026-11-26T13:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         }
>     ],
>     "status_alias": "completed",
>     "created_at": "2026-11-24T17:00:21.111305Z",
>     "updated_at": "2026-11-24T17:09:13.609193Z"
> }
> ```
