# Задачи

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/tasks

Вы можете создавать **задачи** для агентов, например: доставить груз, провести инспекцию и т. д. Подробнее о задачах см. в разделе [Задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/tasks) Руководства администратора.

## Создание задачи

Чтобы создать задачу, отправьте POST-запрос к [`/v1/tasks`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/tasks#tag/tasks/operation/createTask) и передайте в теле запроса следующие параметры:

-   `template_id` (обязательный параметр) — ID [шаблона задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates).
    
-   `attributes` (обязательный параметр) — массив атрибутов задачи. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-task-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-task-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
      "attributes": [
         {
            "data": {
               "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
               "type": "destination",
               "value": {
                  "sub_type": "address",
                  "address": {
                     "name": "Москва, ул. Тверская, 7",
                     "point": {
                        "lat": 55.7601,
                        "lon": 37.6189
                     }
                  }
               }
            }
         },
         {
            "data": {
               "attribute_id": "173c199b-2d20-4872-81f5-37c85aca9628",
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
         },
         {
             "data": {
                 "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
                 "type": "depot_info",
                 "value": {
                     "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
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
>     "id": "13fce8a0-ab6b-44b2-adfc-8be0661fe195",
>     "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                 "type": "text",
>                 "value": "T-028"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
>                 "type": "destination",
>                 "value": {
>                     "sub_type": "address",
>                     "address": {
>                         "name": "Москва, ул. Тверская, 7",
>                         "point": {
>                             "lat": 55.760101318359375,
>                             "lon": 37.618900299072266
>                         }
>                     }
>                 }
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
>                             "from": "2026-11-25T09:00:00Z",
>                             "to": "2026-11-25T12:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
>                 "type": "depot_info",
>                 "value": {
>                     "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
>                 }
>             }
>         }
>     ],
>     "status_alias": "created",
>     "created_at": "2026-11-24T17:34:04.77096Z",
>     "updated_at": "2026-11-24T17:34:04.77096Z"
> }
> ```

## Получение списка задач

Вы можете получить список задач с данными о них: ID задачи, ID шаблона, статусом, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список задач, отправьте GET-запрос к [`/v1/tasks`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/tasks#tag/tasks/operation/listTasks) с параметром `limit` — максимальным количеством задач в ответе от 1 до 100.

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
>             "id": "13fce8a0-ab6b-44b2-adfc-8be0661fe195",
>             "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                         "type": "text",
>                         "value": "T-028"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
>                         "type": "destination",
>                         "value": {
>                             "sub_type": "address",
>                             "address": {
>                                 "name": "Москва, ул. Тверская, 7",
>                                 "point": {
>                                     "lat": 55.760101318359375,
>                                     "lon": 37.618900299072266
>                                 }
>                             }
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
>                                     "from": "2026-11-25T09:00:00Z",
>                                     "to": "2026-11-25T12:00:00Z"
>                                 }
>                             ],
>                             "is_hard": false
>                         }
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
>                         "type": "depot_info",
>                         "value": {
>                             "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
>                         }
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-11-24T17:34:04.77096Z",
>             "updated_at": "2026-11-24T17:34:04.77096Z"
>         },
>         {
>             "id": "c30ca609-9949-4b85-81ef-808b20203b81",
>             "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                         "type": "text",
>                         "value": "T-029"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
>                         "type": "destination",
>                         "value": {
>                             "sub_type": "address",
>                             "address": {
>                                 "name": "Москва, ул. Арбат, 12",
>                                 "point": {
>                                     "lat": 55.752023,
>                                     "lon": 37.592546
>                                 }
>                             }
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
>                                     "from": "2026-11-25T14:00:00Z",
>                                     "to": "2026-11-25T17:00:00Z"
>                                 }
>                             ],
>                             "is_hard": false
>                         }
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
>                         "type": "depot_info",
>                         "value": {
>                             "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
>                         }
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-11-24T17:35:10.123456Z",
>             "updated_at": "2026-11-24T17:35:10.123456Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, тип и значение.

## Получение задачи по ID

Вы можете получить данные задачи по её идентификатору: ID шаблона, статус, дату и время создания и обновления и список атрибутов.

Чтобы получить данные задачи, отправьте GET-запрос к [`/v1/tasks/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/tasks#tag/tasks/operation/getTask), где `{id}` — идентификатор задачи.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks/13fce8a0-ab6b-44b2-adfc-8be0661fe195' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "13fce8a0-ab6b-44b2-adfc-8be0661fe195",
>     "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                 "type": "text",
>                 "value": "T-028"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
>                 "type": "destination",
>                 "value": {
>                     "sub_type": "address",
>                     "address": {
>                         "name": "Москва, ул. Тверская, 7",
>                         "point": {
>                             "lat": 55.760101318359375,
>                             "lon": 37.618900299072266
>                         }
>                     }
>                 }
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
>                             "from": "2026-11-25T09:00:00Z",
>                             "to": "2026-11-25T12:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
>                 "type": "depot_info",
>                 "value": {
>                     "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
>                 }
>             }
>         }
>     ],
>     "status_alias": "created",
>     "created_at": "2026-11-24T17:34:04.77096Z",
>     "updated_at": "2026-11-24T17:34:04.77096Z"
> }
> ```

Каждый атрибут содержит ID, тип и значение.

## Изменение задачи

> [!WARNING]
>
> **предупреждение**
>
> Задача полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить задачу, отправьте PUT-запрос к [`/v1/tasks/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/tasks#tag/tasks/operation/updateTask), где `{id}` — идентификатор задачи, и передайте в теле запроса новые значения параметров:

-   `id` (обязательный параметр) — идентификатор задачи, должен совпадать с идентификатором в URL.
    
-   `attributes` — массив атрибутов задачи. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-task-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-task-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks/13fce8a0-ab6b-44b2-adfc-8be0661fe195' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "id": "13fce8a0-ab6b-44b2-adfc-8be0661fe195",
      "attributes": [
         {
            "data": {
               "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
               "type": "destination",
               "value": {
                  "sub_type": "address",
                  "address": {
                     "name": "Москва, Большой театр",
                     "point": {
                        "lat": 55.7601,
                        "lon": 37.6189
                     }
                  }
               }
            }
         },
         {
            "data": {
               "attribute_id": "173c199b-2d20-4872-81f5-37c85aca9628",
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
         },
         {
            "data": {
               "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
               "type": "depot_info",
               "value": {
                  "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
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
>     "id": "13fce8a0-ab6b-44b2-adfc-8be0661fe195",
>     "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
>                 "type": "destination",
>                 "value": {
>                     "sub_type": "address",
>                     "address": {
>                         "name": "Москва, Большой театр",
>                         "point": {
>                             "lat": 55.760101318359375,
>                             "lon": 37.618900299072266
>                         }
>                     }
>                 }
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
>                             "from": "2026-11-26T10:00:00Z",
>                             "to": "2026-11-26T13:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
>                 "type": "depot_info",
>                 "value": {
>                     "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
>                 }
>             }
>         }
>     ],
>     "status_alias": "created",
>     "created_at": "2026-11-24T17:34:04.77096Z",
>     "updated_at": "2026-11-24T17:38:40.194785Z"
> }
> ```

## Изменение статуса задачи

Чтобы изменить статус задачи, отправьте PUT-запрос к [`/v1/tasks/{id}/status`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/tasks#tag/tasks/operation/setTaskStatus), где `{id}` — идентификатор задачи, и передайте в теле запроса обязательный параметр `status_alias` — новый статус задачи.

Возможные статусы задач:

-   `created` — создана,
-   `ready` — готова к выполнению,
-   `in_progress` — выполняется,
-   `completed` — выполнена,
-   `cancelled` — отменена.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/tasks/13fce8a0-ab6b-44b2-adfc-8be0661fe195/status' \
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
>     "id": "13fce8a0-ab6b-44b2-adfc-8be0661fe195",
>     "template_id": "22fe47d4-3c9b-4f61-acc0-df66cefd3eb4",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "1495ec00-bbaf-41ec-8cbc-5c79ef56882d",
>                 "type": "text",
>                 "value": "T-028"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "14755f34-201b-411e-936e-22c3d67fc9d1",
>                 "type": "destination",
>                 "value": {
>                     "sub_type": "address",
>                     "address": {
>                         "name": "Москва, Большой театр",
>                         "point": {
>                             "lat": 55.760101318359375,
>                             "lon": 37.618900299072266
>                         }
>                     }
>                 }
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
>                             "from": "2026-11-26T10:00:00Z",
>                             "to": "2026-11-26T13:00:00Z"
>                         }
>                     ],
>                     "is_hard": false
>                 }
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "ac618f3c-6c07-45c6-92b3-5258e4ef12fc",
>                 "type": "depot_info",
>                 "value": {
>                     "depot_id": "4805bf41-494d-481e-b961-bec936df02c5"
>                 }
>             }
>         }
>     ],
>     "status_alias": "completed",
>     "created_at": "2026-11-24T17:34:04.77096Z",
>     "updated_at": "2026-11-24T17:39:43.477119Z"
> }
> ```
