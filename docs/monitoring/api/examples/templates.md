# Шаблоны

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates

**Шаблоны** — это подготовленные наборы атрибутов для создания агентов, задач и объектов. Подробнее о шаблонах см. в разделе [Шаблоны](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates) Руководства администратора.

## Создание шаблона агента

Чтобы создать шаблон агента, отправьте POST-запрос к [`/v1/agent-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agent-templates#tag/agent-templates/operation/createAgentTemplate) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название шаблона агента.
    
-   `icon` — иконка агента на карте:
    
    -   `name` (обязательный параметр) — вид иконки. Доступные значения: `walk`, `bicycle`, `car`, `truck`, `excavator`, `bus`, `fire`, `drop`, `danger`.
    -   `color` — цвет иконки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона агента. Каждый атрибут содержит следующие параметры:
    
    -   `name` — название атрибута.
    -   `type` (обязательный параметр) — тип атрибута. Доступные значения: `text`, `textarea`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `capacity`, `transport_type`, `location_start_finish`, `work_time_settings`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один атрибут с типом `text` и один с типом `transport_type`. Подробнее см. в разделе [Создание шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-agent-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора агента. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/agent-templates' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Доставка хрупких грузов",
     "icon": {
       "name": "truck",
       "color": "yellow"
     },
     "attributes": [
       {
         "name": "Наименование",
         "type": "text",
         "is_required": true,
         "is_identifier": true,
         "meta": {
           "alias": "identifier"
         }
       },
       {
         "name": "Транспорт",
         "type": "transport_type",
         "is_required": true
       },
       {
         "name": "Навыки",
         "type": "skill",
         "is_required": false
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
>     "id": "7130661a-d31c-4f84-9a95-e157b25284ad",
>     "name": "Доставка хрупких грузов",
>     "icon": {
>         "name": "truck",
>         "color": "yellow"
>     },
>     "attributes": [
>         {
>             "id": "26ea2de6-21ec-4167-aa35-f64d75f57d22",
>             "name": "Наименование",
>             "type": "text",
>             "is_required": true,
>             "is_identifier": true,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "1a7c5e90-6223-474c-871e-03faa745f51e",
>             "name": "Транспорт",
>             "type": "transport_type",
>             "is_required": true,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         },
>         {
>             "id": "dbe208db-7550-4ed0-9206-86fc1de5d652",
>             "name": "Навыки",
>             "type": "skill",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         },
>         {
>             "id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "name": "Рабочее время",
>             "type": "work_time_settings",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0
>         }
>     ],
>     "created_at": "2026-11-23T09:22:38.753239Z",
>     "updated_at": "2026-11-23T09:22:38.753239Z"
> }
> ```

## Создание шаблона задачи

Чтобы создать шаблон задачи, отправьте POST-запрос к [`/v1/task-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/task-templates#tag/task-templates/operation/createTaskTemplate) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название шаблона задачи.
    
-   `status` (обязательный параметр) — статус шаблона задачи:
    
    -   `name` (обязательный параметр) — название статуса. Может быть любым текстовым значением.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона задачи. Каждый атрибут содержит следующие параметры:
    
    -   `name` (обязательный параметр) — название атрибута.
    -   `type` (обязательный параметр) — тип атрибута. Доступные значения: `text`, `textarea`, `name`, `description`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `shipment_size`, `depot_info`, `time_windows_settings`, `destination`, `customer_info`, `completion_result`, `files`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательный атрибут с типом `time_windows_settings`. Подробнее см. в разделе [Создание шаблона задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-task-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора задачи. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Инспекция",
      "status": {
          "name": "Новый"
      },
      "attributes": [
          {
              "name": "Идентификатор",
              "type": "text",
              "is_identifier": true,
              "meta": {
                  "alias": "identifier"
              }
          },
          {
              "name": "Дата и время",
              "type": "time_windows_settings",
              "is_required": true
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
>     "id": "07571d4f-ccde-4d91-82ef-cb1caba9ef5e",
>     "name": "Инспекция",
>     "status": {
>         "name": "Новый"
>     },
>     "attributes": [
>         {
>             "id": "5d92364a-6685-4e26-9942-790d97f870e1",
>             "name": "Идентификатор",
>             "type": "text",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "492c43e3-5a75-4c3a-95eb-4a79f3c2fa63",
>             "name": "Дата и время",
>             "type": "time_windows_settings",
>             "is_required": true,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         }
>     ],
>     "created_at": "2026-11-25T13:59:23.453988Z",
>     "updated_at": "2026-11-25T13:59:23.453988Z"
> }
> ```

## Создание шаблона объекта

Чтобы создать шаблон объекта, отправьте POST-запрос к [`/v1/infrastructure-object-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-object-templates#tag/infrastructure-object-templates/operation/createInfrastructureObjectTemplate) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название шаблона объекта.
    
-   `icon` (обязательный параметр) — иконка объекта на карте:
    
    -   `name` (обязательный параметр) — вид иконки. Доступные значения: `circle`, `square`, `triangle`, `pentagon`, `rhombus`, `hexagon`.
    -   `color` — цвет иконки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона объекта. Каждый атрибут содержит следующие параметры:
    
    -   `name` (обязательный параметр) — название атрибута.
    -   `type` (обязательный параметр) — тип атрибута. Доступные значения: `text`, `textarea`, `number`, `date`, `boolean`, `dictionary`, `user`, `contact`, `address_assignment`, `file`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один атрибут с типом `text` и один с типом `address_assignment`. Подробнее см. в разделе [Создание шаблона объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-object-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора объекта. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-object-templates' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
    --data '{
        "name": "Скважины",
        "icon": {
            "name": "circle",
            "color": "teal"
        },
        "attributes": [
            {
                "name": "Наименование",
                "type": "text",
                "is_required": true,
                "is_identifier": true,
                "meta": {
                    "alias": "identifier"
                }
            },
            {
                "name": "Адрес",
                "type": "address_assignment",
                "is_required": true,
                "meta": {}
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
>     "id": "c2163c36-446a-4bf0-a2e8-02f320595185",
>     "name": "Скважины",
>     "icon": {
>         "name": "circle",
>         "color": "teal"
>     },
>     "attributes": [
>         {
>             "id": "eb7b0cc5-91ad-4fd7-b061-6037edba459e",
>             "name": "Наименование",
>             "type": "text",
>             "is_required": true,
>             "meta": {
>                 "alias": "identifier"
>             }
>         },
>         {
>             "id": "cc6ddc0b-9286-484b-a3b4-003b56113662",
>             "name": "Адрес",
>             "type": "address_assignment",
>             "is_required": true,
>             "meta": {}
>         }
>     ],
>     "created_at": "2026-11-25T14:02:08.091053Z",
>     "updated_at": "2026-11-25T14:02:08.091053Z"
> }
> ```

## Получение списка шаблонов агентов

Вы можете получить список шаблонов агентов с данными о шаблонах: ID, названием, иконкой агентов на карте, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список шаблонов агентов, отправьте GET-запрос к [`/v1/agent-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agent-templates#tag/agent-templates/operation/listAgentTemplates) с параметром `limit` — максимальным количеством шаблонов в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/agent-templates?limit=2' \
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
>             "id": "d615e0e6-e479-443a-b72e-6ee49cc15f6f",
>             "name": "Доставка",
>             "icon": {
>                 "name": "car",
>                 "color": "green"
>             },
>             "attributes": [
>                 {
>                     "id": "d34a2782-07b2-4a8e-95b2-a9ec931d1263",
>                     "name": "Идентификатор",
>                     "type": "text",
>                     "is_required": true,
>                     "is_identifier": true,
>                     "show_in_list": false,
>                     "sort_order": 0,
>                     "meta": {
>                         "alias": "identifier",
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "852ffb9d-0149-4e6a-a645-2db5733737e3",
>                     "name": "Транспорт",
>                     "type": "transport_type",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 1,
>                     "meta": {
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "be553579-2836-441c-89a0-cb7050738d26",
>                     "name": "Вместимость",
>                     "type": "capacity",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 2,
>                     "meta": {
>                         "is_sortable": true,
>                         "is_deletable": true
>                     },
>                     "extra": {
>                         "is_multi": false,
>                         "is_time_limited_field": false,
>                         "is_time_limited_field_required": false,
>                         "is_units_field": true,
>                         "is_units_field_required": false,
>                         "is_weight_field": true,
>                         "is_weight_field_required": false,
>                         "is_volume_field": true,
>                         "is_volume_field_required": false,
>                         "is_dimensions_field": false,
>                         "is_dimensions_field_required": false,
>                         "is_depot_ready_time_field": false,
>                         "is_depot_ready_time_field_required": false,
>                         "is_depot_duration_field": false,
>                         "is_depot_duration_field_required": false,
>                         "is_name_field": false,
>                         "is_name_field_required": false,
>                         "is_job_title_field": false,
>                         "is_job_title_field_required": false,
>                         "is_phone_field": false,
>                         "is_phone_field_required": false,
>                         "is_email_field": false,
>                         "is_email_field_required": false,
>                         "is_comment_field": false,
>                         "is_comment_field_required": false,
>                         "is_camera_only": false,
>                         "is_required_for_completion_result": false
>                     }
>                 },
>                 {
>                     "id": "d615e0e6-e479-443a-b72e-6ee49cc15f6f",
>                     "name": "Рабочее время",
>                     "type": "work_time_settings",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 0
>                 }
>             ],
>             "created_at": "2026-09-03T10:07:43.790995Z",
>             "updated_at": "2026-11-24T10:03:48.232931Z"
>         },
>         {
>             "id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "name": "Курьер",
>             "icon": {
>                 "name": "walk",
>                 "color": "blue"
>             },
>             "attributes": [
>                 {
>                     "id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                     "name": "Идентификатор",
>                     "type": "text",
>                     "is_required": true,
>                     "is_identifier": true,
>                     "show_in_list": false,
>                     "sort_order": 0,
>                     "meta": {
>                         "alias": "identifier",
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                     "name": "Транспорт",
>                     "type": "transport_type",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 1,
>                     "meta": {
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "703d2ddd-11d7-44cf-8ded-bc2d7962568f",
>                     "name": "Навыки",
>                     "type": "skill",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 2,
>                     "meta": {
>                         "is_sortable": true,
>                         "is_deletable": true
>                     }
>                 },
>                 {
>                     "id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>                     "name": "Рабочее время",
>                     "type": "work_time_settings",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 0
>                 }
>             ],
>             "created_at": "2026-09-01T14:20:08.365071Z",
>             "updated_at": "2026-11-24T13:09:10.693016Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Получение списка шаблонов задач

Вы можете получить список шаблонов задач с данными о шаблонах: ID, названием, статусом, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список шаблонов задач, отправьте GET-запрос к [`/v1/task-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/task-templates#tag/task-templates/operation/listTaskTemplates) с параметром `limit` — максимальным количеством шаблонов в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates?limit=2' \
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
>             "id": "7234d0dd-644e-4789-8ac6-4380264d59da",
>             "name": "Выдача карт",
>             "status": {
>                 "name": "Статус"
>             },
>             "attributes": [
>                 {
>                     "id": "75f77f6d-1415-40f2-a4d8-ec5d4576ff77",
>                     "name": "Идентификатор",
>                     "type": "text",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 0,
>                     "meta": {
>                         "alias": "identifier",
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "a721bb85-db90-4cc4-a84b-07f5896f8dca",
>                     "name": "Дата и время",
>                     "type": "time_windows_settings",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 1,
>                     "meta": {
>                         "is_sortable": false,
>                         "is_deletable": true
>                     },
>                     "extra": {
>                         "is_multi": false,
>                         "is_time_limited_field": false,
>                         "is_time_limited_field_required": false,
>                         "is_units_field": false,
>                         "is_units_field_required": false,
>                         "is_weight_field": false,
>                         "is_weight_field_required": false,
>                         "is_volume_field": false,
>                         "is_volume_field_required": false,
>                         "is_dimensions_field": false,
>                         "is_dimensions_field_required": false,
>                         "is_depot_ready_time_field": false,
>                         "is_depot_ready_time_field_required": false,
>                         "is_depot_duration_field": false,
>                         "is_depot_duration_field_required": false,
>                         "is_name_field": false,
>                         "is_name_field_required": false,
>                         "is_job_title_field": false,
>                         "is_job_title_field_required": false,
>                         "is_phone_field": false,
>                         "is_phone_field_required": false,
>                         "is_email_field": false,
>                         "is_email_field_required": false,
>                         "is_comment_field": false,
>                         "is_comment_field_required": false,
>                         "is_camera_only": false,
>                         "is_required_for_completion_result": false
>                     }
>                 },
>                 {
>                     "id": "7fa854c4-b8a8-49d3-83ec-0589f7d21bc0",
>                     "name": "Имя клиента",
>                     "type": "customer_info",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 2,
>                     "meta": {
>                         "is_sortable": false,
>                         "is_deletable": true
>                     },
>                     "extra": {
>                         "is_multi": false,
>                         "is_time_limited_field": false,
>                         "is_time_limited_field_required": false,
>                         "is_units_field": false,
>                         "is_units_field_required": false,
>                         "is_weight_field": false,
>                         "is_weight_field_required": false,
>                         "is_volume_field": false,
>                         "is_volume_field_required": false,
>                         "is_dimensions_field": false,
>                         "is_dimensions_field_required": false,
>                         "is_depot_ready_time_field": false,
>                         "is_depot_ready_time_field_required": false,
>                         "is_depot_duration_field": false,
>                         "is_depot_duration_field_required": false,
>                         "is_name_field": true,
>                         "is_name_field_required": false,
>                         "is_job_title_field": false,
>                         "is_job_title_field_required": false,
>                         "is_phone_field": false,
>                         "is_phone_field_required": false,
>                         "is_email_field": false,
>                         "is_email_field_required": false,
>                         "is_comment_field": false,
>                         "is_comment_field_required": false,
>                         "is_camera_only": false,
>                         "is_required_for_completion_result": false
>                     }
>                 }
>             ],
>             "created_at": "2026-11-23T11:42:11.494519Z",
>             "updated_at": "2026-11-25T14:11:50.687442Z"
>         },
>         {
>             "id": "07571d4f-ccde-4d91-82ef-cb1caba9ef5e",
>             "name": "Инспекция",
>             "status": {
>                 "name": "Новый"
>             },
>             "attributes": [
>                 {
>                     "id": "5d92364a-6685-4e26-9942-790d97f870e1",
>                     "name": "Идентификатор",
>                     "type": "text",
>                     "is_required": false,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 0,
>                     "meta": {
>                         "alias": "identifier",
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "492c43e3-5a75-4c3a-95eb-4a79f3c2fa63",
>                     "name": "Дата и время",
>                     "type": "time_windows_settings",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 0,
>                     "meta": {
>                         "is_sortable": true,
>                         "is_deletable": true
>                     }
>                 }
>             ],
>             "created_at": "2026-11-25T13:59:23.453988Z",
>             "updated_at": "2026-11-25T13:59:23.453988Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Получение списка шаблонов объектов

Вы можете получить список шаблонов объектов с данными о шаблонах: ID, названием, иконкой объектов на карте, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список шаблонов объектов, отправьте GET-запрос к [`/v1/infrastructure-object-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-object-templates#tag/infrastructure-object-templates/operation/listInfrastructureObjectTemplates) с параметром `limit` — максимальным количеством шаблонов в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-object-templates?limit=2' \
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
>             "id": "ac03e039-8f03-41c5-ac0f-30274c5c85d2",
>             "name": "Скважины",
>             "icon": {
>                 "name": "circle",
>                 "color": "teal"
>             },
>             "attributes": [
>                 {
>                     "id": "31bc6147-f82f-4935-9350-cc12ba14ef2a",
>                     "name": "Наименование",
>                     "type": "text",
>                     "is_required": true,
>                     "meta": {
>                         "alias": "identifier"
>                     }
>                 },
>                 {
>                     "id": "3872ff06-ca75-438c-a803-b6367aafc557",
>                     "name": "Местоположение",
>                     "type": "address_assignment",
>                     "is_required": true,
>                     "meta": {}
>                 }
>             ],
>             "created_at": "2026-11-23T13:09:55.853755Z",
>             "updated_at": "2026-11-23T13:09:55.853755Z"
>         },
>         {
>             "id": "9ce8fea2-4d82-4c87-a4ef-2caba114a175",
>             "name": "Здания",
>             "icon": {
>                 "name": "square",
>                 "color": "green"
>             },
>             "attributes": [
>                 {
>                     "id": "a42623da-2bb7-4127-9172-716f9a7b5aab",
>                     "name": "Наименование",
>                     "type": "text",
>                     "is_required": true,
>                     "meta": {
>                         "alias": "identifier",
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "9372bea8-f62f-465c-b9e2-851cbfda7bae",
>                     "name": "Местоположение",
>                     "type": "address_assignment",
>                     "is_required": true,
>                     "sort_order": 1,
>                     "meta": {
>                         "is_sortable": false,
>                         "is_deletable": false
>                     }
>                 },
>                 {
>                     "id": "3d3e4754-aff5-4bae-860e-c13359e8fbf8",
>                     "name": "Файл",
>                     "type": "file",
>                     "sort_order": 2,
>                     "meta": {
>                         "is_sortable": true,
>                         "is_deletable": true
>                     },
>                     "extra": {}
>                 }
>             ],
>             "created_at": "2026-10-13T12:16:21.966849Z",
>             "updated_at": "2026-10-14T08:42:25.761085Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Получение шаблона агента по ID

Вы можете получить данные шаблона агента по его идентификатору: название, иконку агента на карте, дату и время создания и обновления и список атрибутов.

Чтобы получить данные шаблона агента, отправьте GET-запрос к [`/v1/agent-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agent-templates#tag/agent-templates/operation/getAgentTemplate), где `{id}` — идентификатор шаблона агента.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/agent-templates/e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>     "name": "Курьер",
>     "icon": {
>         "name": "walk",
>         "color": "blue"
>     },
>     "attributes": [
>         {
>             "id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>             "name": "Идентификатор",
>             "type": "text",
>             "is_required": true,
>             "is_identifier": true,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>             "name": "Транспорт",
>             "type": "transport_type",
>             "is_required": true,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 1,
>             "meta": {
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "703d2ddd-11d7-44cf-8ded-bc2d7962568f",
>             "name": "Навыки",
>             "type": "skill",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 2,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         },
>         {
>             "id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "name": "Рабочее время",
>             "type": "work_time_settings",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0
>         }
>     ],
>     "created_at": "2026-09-01T14:20:08.365071Z",
>     "updated_at": "2026-11-24T13:09:10.693016Z"
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Получение шаблона задачи по ID

Вы можете получить данные шаблона задачи по его идентификатору: название, статус, дату и время создания и обновления и список атрибутов.

Чтобы получить данные шаблона задачи, отправьте GET-запрос к [`/v1/task-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/task-templates#tag/task-templates/operation/getTaskTemplate), где `{id}` — идентификатор шаблона задачи.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates/07571d4f-ccde-4d91-82ef-cb1caba9ef5e' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "07571d4f-ccde-4d91-82ef-cb1caba9ef5e",
>     "name": "Инспекция",
>     "status": {
>         "name": "Новый"
>     },
>     "attributes": [
>         {
>             "id": "5d92364a-6685-4e26-9942-790d97f870e1",
>             "name": "Идентификатор",
>             "type": "text",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "492c43e3-5a75-4c3a-95eb-4a79f3c2fa63",
>             "name": "Дата и время",
>             "type": "time_windows_settings",
>             "is_required": true,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         }
>     ],
>     "created_at": "2026-11-25T13:59:23.453988Z",
>     "updated_at": "2026-11-25T13:59:23.453988Z"
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Получение шаблона объекта по ID

Вы можете получить данные шаблона объекта по его идентификатору: название, иконку объекта на карте, дату и время создания и обновления и список атрибутов.

Чтобы получить данные шаблона объекта, отправьте GET-запрос к [`/v1/infrastructure-object-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-object-templates#tag/infrastructure-object-templates/operation/getInfrastructureObjectTemplate), где `{id}` — идентификатор шаблона объекта.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-object-templates/9ce8fea2-4d82-4c87-a4ef-2caba114a175' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "9ce8fea2-4d82-4c87-a4ef-2caba114a175",
>     "name": "Здания",
>     "icon": {
>         "name": "square",
>         "color": "green"
>     },
>     "attributes": [
>         {
>             "id": "a42623da-2bb7-4127-9172-716f9a7b5aab",
>             "name": "Наименование",
>             "type": "text",
>             "is_required": true,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "9372bea8-f62f-465c-b9e2-851cbfda7bae",
>             "name": "Местоположение",
>             "type": "address_assignment",
>             "is_required": true,
>             "sort_order": 1,
>             "meta": {
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "3d3e4754-aff5-4bae-860e-c13359e8fbf8",
>             "name": "Файл",
>             "type": "file",
>             "sort_order": 2,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             },
>             "extra": {}
>         }
>     ],
>     "created_at": "2026-10-13T12:16:21.966849Z",
>     "updated_at": "2026-10-14T08:42:25.761085Z"
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Изменение шаблона агента

> [!WARNING]
>
> **предупреждение**
>
> Шаблон полностью заменяется. Если вы не указали в теле запроса параметр, он удалится. Редактирование шаблона (например, его атрибутов) изменяет настройки всех агентов, созданных по этому шаблону.

Чтобы изменить шаблон агента, отправьте PUT-запрос к [`/v1/agent-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agent-templates#tag/agent-templates/operation/updateAgentTemplate), где `{id}` — идентификатор шаблона агента, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название шаблона агента.
    
-   `icon` — иконка агента на карте. Чтобы сбросить иконку шаблона до иконки по умолчанию, не указывайте `icon` в запросе.
    
    -   `name` (обязательный параметр) — вид иконки. Доступные значения: `walk`, `bicycle`, `car`, `truck`, `excavator`, `bus`, `fire`, `drop`, `danger`.
    -   `color` — цвет иконки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона агента. Каждый атрибут содержит следующие параметры:
    
    -   `name` — название атрибута.
    -   `id` — идентификатор атрибута. Чтобы добавить новый атрибут, добавьте его в массив `attributes`, но не указывайте его ID. Чтобы изменить атрибут, укажите его ID, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-agent-template), и измените необходимые поля.
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-agent-template). Нельзя изменить тип существующего атрибута. Доступные значения: `text`, `textarea`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `capacity`, `transport_type`, `location_start_finish`, `work_time_settings`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один атрибут с типом `text` и один с типом `transport_type`. Подробнее см. в разделе [Создание шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-agent-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора агента. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`. Нельзя назначить `"alias": "identifier"` другому атрибуту.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/agent-templates/7130661a-d31c-4f84-9a95-e157b25284ad' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Доставка грузов",
     "icon": {
       "name": "truck",
       "color": "blue"
     },
     "attributes": [
       {
         "id": "26ea2de6-21ec-4167-aa35-f64d75f57d22",
         "name": "Идентификатор",
         "type": "text",
         "is_required": true,
         "is_identifier": true,
         "meta": {
           "alias": "identifier"
         }
       },
       {
         "id": "1a7c5e90-6223-474c-871e-03faa745f51e",
         "name": "Транспорт",
         "type": "transport_type",
         "is_required": true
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
>     "id": "7130661a-d31c-4f84-9a95-e157b25284ad",
>     "name": "Доставка грузов",
>     "icon": {
>         "name": "truck",
>         "color": "blue"
>     },
>     "attributes": [
>         {
>             "id": "26ea2de6-21ec-4167-aa35-f64d75f57d22",
>             "name": "Идентификатор",
>             "type": "text",
>             "is_required": true,
>             "is_identifier": true,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "1a7c5e90-6223-474c-871e-03faa745f51e",
>             "name": "Транспорт",
>             "type": "transport_type",
>             "is_required": true,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         },
>         {
>             "id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "name": "Рабочее время",
>             "type": "work_time_settings",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0
>         }
>     ],
>     "created_at": "2026-11-23T09:22:38.753239Z",
>     "updated_at": "2026-11-23T09:48:36.171482Z"
> }
> ```

## Изменение шаблона задачи

> [!WARNING]
>
> **предупреждение**
>
> Шаблон полностью заменяется. Если вы не указали в теле запроса параметр, он удалится. Редактирование шаблона (например, его атрибутов) изменяет настройки всех задач, созданных по этому шаблону.

Чтобы изменить шаблон задачи, отправьте PUT-запрос к [`/v1/task-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/task-templates#tag/task-templates/operation/updateTaskTemplate), где `{id}` — идентификатор шаблона задачи, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название шаблона задачи.
    
-   `status` (обязательный параметр) — статус шаблона задачи:
    
    -   `name` (обязательный параметр) — название статуса. Может быть любым текстовым значением.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона задачи. Каждый атрибут содержит следующие параметры:
    
    -   `name` (обязательный параметр) — название атрибута.
    -   `id` — идентификатор атрибута. Чтобы добавить новый атрибут, добавьте его в массив `attributes`, но не указывайте его ID. Чтобы изменить атрибут, укажите его ID, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-task-template), и измените необходимые поля.
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-task-template). Нельзя изменить тип существующего атрибута. Доступные значения: `text`, `textarea`, `name`, `description`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `shipment_size`, `depot_info`, `time_windows_settings`, `destination`, `customer_info`, `completion_result`, `files`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательный атрибут с типом `time_windows_settings`. Подробнее см. в разделе [Создание шаблона задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-task-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора задачи. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`. Нельзя назначить `"alias": "identifier"` другому атрибуту.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates/07571d4f-ccde-4d91-82ef-cb1caba9ef5e' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Инспекция магазина",
      "status": {
          "name": "Изменён"
      },
      "attributes": [
          {
              "id": "5d92364a-6685-4e26-9942-790d97f870e1",
              "name": "Идентификатор",
              "type": "text",
              "is_identifier": true,
              "meta": {
                  "alias": "identifier"
              }
          },
          {
              "id": "492c43e3-5a75-4c3a-95eb-4a79f3c2fa63",
              "name": "Дата и время",
              "type": "time_windows_settings",
              "is_required": true
          },
          {
              "name": "Описание",
              "type": "description"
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
>     "id": "07571d4f-ccde-4d91-82ef-cb1caba9ef5e",
>     "name": "Инспекция магазина",
>     "status": {
>         "name": "Изменён"
>     },
>     "attributes": [
>         {
>             "id": "5d92364a-6685-4e26-9942-790d97f870e1",
>             "name": "Идентификатор",
>             "type": "text",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "alias": "identifier",
>                 "is_sortable": false,
>                 "is_deletable": false
>             }
>         },
>         {
>             "id": "492c43e3-5a75-4c3a-95eb-4a79f3c2fa63",
>             "name": "Дата и время",
>             "type": "time_windows_settings",
>             "is_required": true,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         },
>         {
>             "id": "273b7b98-bbc7-459a-89f4-8d69d8bc58a2",
>             "name": "Описание",
>             "type": "description",
>             "is_required": false,
>             "is_identifier": false,
>             "show_in_list": false,
>             "sort_order": 0,
>             "meta": {
>                 "is_sortable": true,
>                 "is_deletable": true
>             }
>         }
>     ],
>     "created_at": "2026-11-25T13:59:23.453988Z",
>     "updated_at": "2026-11-25T14:16:51.828832Z"
> }
> ```

## Изменение шаблона объекта

> [!WARNING]
>
> **предупреждение**
>
> Редактирование шаблона (например, его атрибутов) изменяет настройки всех объектов, созданных по этому шаблону.

Чтобы изменить шаблон объекта, отправьте PATCH-запрос к [`/v1/infrastructure-object-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-object-templates#tag/infrastructure-object-templates/operation/updateInfrastructureObjectTemplate), где `{id}` — идентификатор шаблона объекта, и передайте в теле запроса параметры, которые нужно изменить. Вы можете изменить только следующие параметры:

-   `name` — название шаблона объекта.
    
-   `icon` — иконка объекта на карте:
    
    -   `name` (обязательный параметр) — вид иконки. Доступные значения: `circle`, `square`, `triangle`, `pentagon`, `rhombus`, `hexagon`.
    -   `color` — цвет иконки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
-   `attributes` — массив атрибутов шаблона объекта. Каждый атрибут содержит следующие параметры:
    
    -   `name` (обязательный параметр) — название атрибута.
    -   `id` — идентификатор атрибута. Чтобы добавить новый атрибут, добавьте его в массив `attributes`, но не указывайте его ID. Чтобы изменить атрибут, укажите его ID, указанный в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-object-template), и измените необходимые поля.
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-object-template). Нельзя изменить тип существующего атрибута. Доступные значения: `text`, `textarea`, `number`, `date`, `boolean`, `dictionary`, `user`, `contact`, `address_assignment`, `file`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один атрибут с типом `text` и один с типом `address_assignment`. Подробнее см. в разделе [Создание шаблона объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-object-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора объекта. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-object-templates/c2163c36-446a-4bf0-a2e8-02f320595185' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
    --data '{
        "attributes": [
            {
                "id": "eb7b0cc5-91ad-4fd7-b061-6037edba459e",
                "name": "Наименование",
                "type": "text",
                "is_required": true,
                "meta": {
                    "alias": "identifier"
                }
            },
            {
                "id": "cc6ddc0b-9286-484b-a3b4-003b56113662",
                "name": "Адрес",
                "type": "address_assignment",
                "is_required": true,
                "meta": {}
            },
            {
                "name": "Описание",
                "type": "textarea",
                "is_required": false,
                "meta": {}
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
>     "id": "c2163c36-446a-4bf0-a2e8-02f320595185",
>     "name": "Скважины",
>     "icon": {
>         "name": "circle",
>         "color": "teal"
>     },
>     "attributes": [
>         {
>             "id": "34f74709-1af0-4713-b7c7-eb87fdbdf8bf",
>             "name": "Описание",
>             "type": "textarea",
>             "meta": {}
>         },
>         {
>             "id": "cc6ddc0b-9286-484b-a3b4-003b56113662",
>             "name": "Адрес",
>             "type": "address_assignment",
>             "is_required": true,
>             "meta": {}
>         },
>         {
>             "id": "eb7b0cc5-91ad-4fd7-b061-6037edba459e",
>             "name": "Наименование",
>             "type": "text",
>             "is_required": true,
>             "meta": {
>                 "alias": "identifier"
>             }
>         }
>     ],
>     "created_at": "2026-11-25T14:02:08.091053Z",
>     "updated_at": "2026-11-25T14:24:09.648035Z"
> }
> ```

## Удаление шаблона агента

Если по шаблону созданы агенты, [удалите их](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/agents#deleting-agent) до удаления шаблона.

Чтобы удалить шаблон агента, отправьте DELETE-запрос к [`/v1/agent-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agent-templates#tag/agent-templates/operation/deleteAgentTemplate), где `{id}` — идентификатор шаблона агента.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/agent-templates/7130661a-d31c-4f84-9a95-e157b25284ad' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.

## Удаление шаблона задачи

Чтобы удалить шаблон задачи, отправьте DELETE-запрос к [`/v1/task-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/task-templates#tag/task-templates/operation/deleteTaskTemplate), где `{id}` — идентификатор шаблона задачи. Если по шаблону созданы задачи, шаблон удалить нельзя.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates/b8e80904-ead3-4610-b109-4bca3a606647' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.

## Удаление шаблона объекта

> [!WARNING]
>
> **предупреждение**
>
> При удалении шаблона удаляются объекты, созданные по нему.

Чтобы удалить шаблон объекта, отправьте DELETE-запрос к [`/v1/infrastructure-object-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/infrastructure-object-templates#tag/infrastructure-object-templates/operation/deleteInfrastructureObjectTemplate), где `{id}` — идентификатор шаблона объекта.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/infrastructure-object-templates/ac03e039-8f03-41c5-ac0f-30274c5c85d2' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
