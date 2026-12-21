# Шаблоны

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates

**Шаблоны** — это подготовленные наборы атрибутов для создания агентов и задач. Подробнее о шаблонах см. в разделе [Шаблоны](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/templates) Руководства администратора.

## Создание шаблона агента

Чтобы создать шаблон агента, отправьте POST-запрос к [`/v1/agent-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/agent-templates#tag/agent-templates/operation/createAgentTemplate) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название шаблона агента.
    
-   `icon` — иконка агента на карте:
    
    -   `name` (обязательный параметр) — вид иконки. Доступные значения: `walk`, `bicycle`, `car`, `truck`, `excavator`, `bus`, `fire`, `drop`, `danger`.
    -   `color` — цвет иконки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона агента. Каждый атрибут содержит следующие параметры:
    
    -   `name` — название атрибута.
    -   `type` (обязательный параметр) — тип атрибута. Доступные значения: `text`, `textarea`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `capacity`, `transport_type`, `location_start_finish`, `work_time_settings`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один атрибут с типом `text` и один с типом `transport_type`. Подробнее см. в разделе [Создание шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/templates#creating-agent-template).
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

Чтобы создать шаблон задачи, отправьте POST-запрос к [`/v1/task-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/task-templates#tag/task-templates/operation/createTaskTemplate) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название шаблона задачи.
    
-   `status` (обязательный параметр) — статус шаблона задачи:
    
    -   `name` (обязательный параметр) — название статуса. Может быть любым текстовым значением.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона задачи. Каждый атрибут содержит следующие параметры:
    
    -   `name` (обязательный параметр) — название атрибута.
    -   `type` (обязательный параметр) — тип атрибута. Доступные значения: `text`, `textarea`, `name`, `description`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `shipment_size`, `depot_info`, `time_windows_settings`, `destination`, `customer_info`, `completion_result`, `files`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один с типом `time_windows_settings`, один с `destination` и один с `depot_info`. Подробнее см. в разделе [Создание шаблона задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/templates#creating-task-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора задачи. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Доставка хрупких товаров",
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
          },
          {
              "name": "Местоположение",
              "type": "destination",
              "is_required": true
          },
          {
              "name": "Склад",
              "type": "depot_info",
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
>     "id": "ac25d090-3c42-4dab-9003-48525ba27d82",
>     "name": "Доставка хрупких товаров",
>     "status": {
>         "name": "Новый"
>     },
>     "attributes": [
>         {
>             "id": "af440297-d755-4583-8b9c-a111f542db4e",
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
>             "id": "790880c0-35c1-43a1-88db-336bcdbecea8",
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
>             "id": "d119e0dc-7639-4671-ab0b-755d790246ed",
>             "name": "Местоположение",
>             "type": "destination",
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
>             "id": "53ca9a00-69f8-4541-a11d-6a63f4e9cc0d",
>             "name": "Склад",
>             "type": "depot_info",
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
>     "created_at": "2026-11-25T13:59:48.595119Z",
>     "updated_at": "2026-11-25T13:59:48.595119Z"
> }
> ```

## Получение списка шаблонов агентов

Вы можете получить список шаблонов агентов с данными о шаблонах: ID, названием, иконкой агентов на карте, датой и временем создания и обновления и списком атрибутов.

Чтобы получить список шаблонов агентов, отправьте GET-запрос к [`/v1/agent-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/agent-templates#tag/agent-templates/operation/listAgentTemplates) с параметром `limit` — максимальным количеством шаблонов в ответе от 1 до 100.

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

Чтобы получить список шаблонов задач, отправьте GET-запрос к [`/v1/task-templates`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/task-templates#tag/task-templates/operation/listTaskTemplates) с параметром `limit` — максимальным количеством шаблонов в ответе от 1 до 100.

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
>                     "id": "235fd7ec-814e-4246-ba30-d679938d9e2c",
>                     "name": "Адрес клиента",
>                     "type": "destination",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 1,
>                     "meta": {
>                         "is_sortable": false,
>                         "is_deletable": true
>                     }
>                 },
>                 {
>                     "id": "a721bb85-db90-4cc4-a84b-07f5896f8dca",
>                     "name": "Дата и время",
>                     "type": "time_windows_settings",
>                     "is_required": true,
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
>                     "id": "de2a0731-fdb8-48bd-a49c-d302cf4c66bf",
>                     "name": "Склад",
>                     "type": "depot_info",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 3,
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
>                     "sort_order": 4,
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
>             "updated_at": "2026-11-25T14:09:50.972507Z"
>         },
>         {
>             "id": "ac25d090-3c42-4dab-9003-48525ba27d82",
>             "name": "Доставка хрупких товаров",
>             "status": {
>                 "name": "Новый"
>             },
>             "attributes": [
>                 {
>                     "id": "af440297-d755-4583-8b9c-a111f542db4e",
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
>                     "id": "790880c0-35c1-43a1-88db-336bcdbecea8",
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
>                 },
>                 {
>                     "id": "d119e0dc-7639-4671-ab0b-755d790246ed",
>                     "name": "Местоположение",
>                     "type": "destination",
>                     "is_required": true,
>                     "is_identifier": false,
>                     "show_in_list": false,
>                     "sort_order": 0,
>                     "meta": {
>                         "is_sortable": true,
>                         "is_deletable": true
>                     }
>                 },
>                 {
>                     "id": "53ca9a00-69f8-4541-a11d-6a63f4e9cc0d",
>                     "name": "Склад",
>                     "type": "depot_info",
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
>             "created_at": "2026-11-25T13:59:48.595119Z",
>             "updated_at": "2026-11-25T13:59:48.595119Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Получение шаблона агента по ID

Вы можете получить данные шаблона агента по его идентификатору: название, иконку агента на карте, дату и время создания и обновления и список атрибутов.

Чтобы получить данные шаблона агента, отправьте GET-запрос к [`/v1/agent-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/agent-templates#tag/agent-templates/operation/getAgentTemplate), где `{id}` — идентификатор шаблона агента.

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

Чтобы получить данные шаблона задачи, отправьте GET-запрос к [`/v1/task-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/task-templates#tag/task-templates/operation/getTaskTemplate), где `{id}` — идентификатор шаблона задачи.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates/ac25d090-3c42-4dab-9003-48525ba27d82' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "ac25d090-3c42-4dab-9003-48525ba27d82",
>     "name": "Доставка хрупких товаров",
>     "status": {
>         "name": "Новый"
>     },
>     "attributes": [
>         {
>             "id": "af440297-d755-4583-8b9c-a111f542db4e",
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
>             "id": "790880c0-35c1-43a1-88db-336bcdbecea8",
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
>             "id": "d119e0dc-7639-4671-ab0b-755d790246ed",
>             "name": "Местоположение",
>             "type": "destination",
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
>             "id": "53ca9a00-69f8-4541-a11d-6a63f4e9cc0d",
>             "name": "Склад",
>             "type": "depot_info",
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
>     "created_at": "2026-11-25T13:59:48.595119Z",
>     "updated_at": "2026-11-25T13:59:48.595119Z"
> }
> ```

Каждый атрибут содержит ID, название, тип, признак, является ли атрибут обязательным, и другие данные.

## Изменение шаблона агента

> [!WARNING]
>
> **предупреждение**
>
> Шаблон полностью заменяется. Если вы не указали в теле запроса параметр, он удалится. Редактирование шаблона (например, его атрибутов) изменяет настройки всех агентов, созданных по этому шаблону.

Чтобы изменить шаблон агента, отправьте PUT-запрос к [`/v1/agent-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/agent-templates#tag/agent-templates/operation/updateAgentTemplate), где `{id}` — идентификатор шаблона агента, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название шаблона агента.
    
-   `icon` — иконка агента на карте. Чтобы сбросить иконку шаблона до иконки по умолчанию, не указывайте `icon` в запросе.
    
    -   `name` (обязательный параметр) — вид иконки. Доступные значения: `walk`, `bicycle`, `car`, `truck`, `excavator`, `bus`, `fire`, `drop`, `danger`.
    -   `color` — цвет иконки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона агента. Каждый атрибут содержит следующие параметры:
    
    -   `name` — название атрибута.
    -   `id` — идентификатор атрибута. Чтобы добавить новый атрибут, добавьте его в массив `attributes`, но не указывайте его ID. Чтобы изменить атрибут, укажите его ID, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-agent-template), и измените необходимые поля.
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-agent-template). Нельзя изменить тип существующего атрибута. Доступные значения: `text`, `textarea`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `capacity`, `transport_type`, `location_start_finish`, `work_time_settings`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один атрибут с типом `text` и один с типом `transport_type`. Подробнее см. в разделе [Создание шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/templates#creating-agent-template).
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

Чтобы изменить шаблон задачи, отправьте PUT-запрос к [`/v1/task-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/task-templates#tag/task-templates/operation/updateTaskTemplate), где `{id}` — идентификатор шаблона задачи, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название шаблона задачи.
    
-   `status` (обязательный параметр) — статус шаблона задачи:
    
    -   `name` (обязательный параметр) — название статуса. Может быть любым текстовым значением.
-   `attributes` (обязательный параметр) — массив атрибутов шаблона задачи. Каждый атрибут содержит следующие параметры:
    
    -   `name` (обязательный параметр) — название атрибута.
    -   `id` — идентификатор атрибута. Чтобы добавить новый атрибут, добавьте его в массив `attributes`, но не указывайте его ID. Чтобы изменить атрибут, укажите его ID, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-task-template), и измените необходимые поля.
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/templates#getting-task-template). Нельзя изменить тип существующего атрибута. Доступные значения: `text`, `textarea`, `name`, `description`, `phone`, `number`, `email`, `boolean`, `dictionary`, `skill`, `shipment_size`, `depot_info`, `time_windows_settings`, `destination`, `customer_info`, `completion_result`, `files`.
    -   `is_required` — признак обязательности атрибута. Шаблон должен содержать обязательные атрибуты: один с типом `time_windows_settings`, один с `destination` и один с `depot_info`. Подробнее см. в разделе [Создание шаблона задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/templates#creating-task-template).
    -   `is_identifier` — признак, что атрибут используется для обозначения уникального идентификатора задачи. Шаблон должен содержать один атрибут с полем `"meta": {"alias": "identifier"}`. Нельзя назначить `"alias": "identifier"` другому атрибуту.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates/ac25d090-3c42-4dab-9003-48525ba27d82' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Доставка товаров",
      "status": {
          "name": "Изменён"
      },
      "attributes": [
          {
              "id": "af440297-d755-4583-8b9c-a111f542db4e",
              "name": "Идентификатор",
              "type": "text",
              "is_identifier": true,
              "meta": {
                  "alias": "identifier"
              }
          },
          {
              "id": "790880c0-35c1-43a1-88db-336bcdbecea8",
              "name": "Дата и время",
              "type": "time_windows_settings",
              "is_required": true
          },
          {
              "id": "d119e0dc-7639-4671-ab0b-755d790246ed",
              "name": "Местоположение",
              "type": "destination",
              "is_required": true
          },
          {
              "id": "53ca9a00-69f8-4541-a11d-6a63f4e9cc0d",
              "name": "Склад",
              "type": "depot_info",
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
>     "id": "ac25d090-3c42-4dab-9003-48525ba27d82",
>     "name": "Доставка товаров",
>     "status": {
>         "name": "Изменён"
>     },
>     "attributes": [
>         {
>             "id": "af440297-d755-4583-8b9c-a111f542db4e",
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
>             "id": "790880c0-35c1-43a1-88db-336bcdbecea8",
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
>             "id": "d119e0dc-7639-4671-ab0b-755d790246ed",
>             "name": "Местоположение",
>             "type": "destination",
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
>             "id": "53ca9a00-69f8-4541-a11d-6a63f4e9cc0d",
>             "name": "Склад",
>             "type": "depot_info",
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
>             "id": "4bc1f636-a518-48a2-b82b-fa13975fceaa",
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
>     "created_at": "2026-11-25T13:59:48.595119Z",
>     "updated_at": "2026-11-25T14:21:50.438861Z"
> }
> ```

## Удаление шаблона агента

Если по шаблону созданы агенты, [удалите их](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/agents#deleting-agent) до удаления шаблона.

Чтобы удалить шаблон агента, отправьте DELETE-запрос к [`/v1/agent-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/agent-templates#tag/agent-templates/operation/deleteAgentTemplate), где `{id}` — идентификатор шаблона агента.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/agent-templates/7130661a-d31c-4f84-9a95-e157b25284ad' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.

## Удаление шаблона задачи

Чтобы удалить шаблон задачи, отправьте DELETE-запрос к [`/v1/task-templates/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/task-templates#tag/task-templates/operation/deleteTaskTemplate), где `{id}` — идентификатор шаблона задачи. Если по шаблону созданы задачи, шаблон удалить нельзя.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/task-templates/f7a21219-f377-41ce-b4c1-a03c86009c4e' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
