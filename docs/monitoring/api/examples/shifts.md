# Смены

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/shifts

**Смена** — это период для планирования работы агентов, например дневная или ночная смена. Вы можете указать время начала и окончания, периодичность смены, списки задач и агентов. Смены могут пересекаться: несколько смен с агентами (в том числе с одними и теми же) могут проходить одновременно. Подробнее о сменах см. в разделе [Смены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/shifts) Руководства администратора.

## Создание смены

Вы можете создавать отдельные смены на определённый день или серии смен, повторяющиеся по расписанию.

### Отдельная смена

Чтобы создать отдельную смену, отправьте POST-запрос к [`/v1/shifts`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/createShift) и передайте в теле запроса следующие параметры:

-   `name` — название смены.
-   `start_at` — дата и время начала смены в формате RFC 3339.
-   `end_at` — дата и время окончания смены в формате RFC 3339. Минимальная продолжительность смены — 1 час, максимальная — 24 часа.
-   `full_day` — признак, что смена продолжается сутки (соответствует чекбоксу **Весь день** в веб-панели администратора).
-   `timezone` — часовой пояс, в котором указывается время начала и окончания смены, в формате IANA (например, `Europe/Moscow`).

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Утренняя смена",
      "start_at": "2026-11-26T10:00:00Z",
      "end_at": "2026-11-26T12:00:00Z",
      "full_day": false,
      "timezone": "Europe/Moscow"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb",
>     "name": "Утренняя смена",
>     "start_at": "2026-11-26T10:00:00Z",
>     "end_at": "2026-11-26T12:00:00Z",
>     "timezone": "Europe/Moscow",
>     "full_day": false,
>     "created_at": "2026-11-25T07:42:30.424742Z",
>     "updated_at": "2026-11-25T07:42:30.424742Z"
> }
> ```

### Серия смен

Чтобы создать серию смен, отправьте POST-запрос к [`/v1/shifts`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/createShift) и передайте в теле запроса следующие параметры:

-   `series` — серия смен:
    
    -   `name` (обязательный параметр) — название серии смен.
        
    -   `first_shift_start_at` (обязательный параметр) — дата и время начала первой смены в серии в формате RFC 3339.
        
    -   `first_shift_end_at` (обязательный параметр) — дата и время окончания первой смены в серии в формате RFC 3339.
        
    -   `full_day` — признак, что смены серии продолжаются сутки (соответствует чекбоксу **Весь день** в веб-панели администратора).
        
    -   `timezone` — часовой пояс, в котором указывается время начала и окончания смен в серии, в формате IANA (например, `Europe/Moscow`).
        
    -   `schedule` — расписание смен серии:
        
        -   `start_at` — дата и время начала смен серии в формате RFC 3339.
        -   `end_at` — дата и время окончания смен серии в формате RFC 3339.
        -   `rrule` — дни недели в формате RRULE, в которые будет повторяться смена.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "series": {
         "name": "Серия утренних смен",
         "first_shift_start_at": "2026-11-26T10:00:00Z",
         "first_shift_end_at": "2026-11-26T12:00:00Z",
         "full_day": false,
         "timezone": "Europe/Moscow",
         "schedule": {
            "start_at": "2026-11-26T10:00:00Z",
            "end_at": "2026-11-30T12:00:00Z",
            "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR"
         }
      }
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "80b28b0a-0aab-4ad5-9915-e5422edc70aa",
>     "name": "Серия утренних смен",
>     "timezone": "Europe/Moscow",
>     "full_day": false,
>     "schedule": {
>         "start_at": "2026-11-26T10:00:00Z",
>         "end_at": "2026-11-30T12:00:00Z",
>         "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR"
>     },
>     "created_at": "2026-11-25T07:26:11.601656Z",
>     "updated_at": "2026-11-25T07:26:11.601656Z"
> }
> ```

## Получение списка смен

Вы можете получить список смен за заданный период с данными о них: ID, названием, датой и временем начала и окончания смены, часовым поясом, признаком, что смена продолжается сутки, датой и временем создания и обновления.

Если смена принадлежит серии, ответ также содержит данные о серии: ID, название, часовой пояс, признак, что смены серии продолжаются сутки, и расписание.

Чтобы получить список смен, отправьте GET-запрос к [`/v1/shifts`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/listShifts) со следующими параметрами в строке запроса:

-   `from` — дата и время начала периода в формате RFC 3339.
-   `to` — дата и время окончания периода в формате RFC 3339.
-   `limit` — максимальное количество смен в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts?from=2026-11-20T00:00:00Z&to=2026-12-01T00:00:00Z&limit=10' \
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
>             "id": "0f1df83b-f650-4291-8a1c-e83fc22da7cc",
>             "name": "Утренняя смена",
>             "start_at": "2026-11-26T07:00:00Z",
>             "end_at": "2026-11-26T10:00:00Z",
>             "timezone": "Europe/Moscow",
>             "full_day": false,
>             "created_at": "2026-11-25T09:04:21.244201Z",
>             "updated_at": "2026-11-25T09:04:21.244201Z"
>         },
>         {
>             "id": "b67e8b10-75cb-4a9d-abce-253fe72cf115",
>             "name": "Серия дневных смен_2026-11-30",
>             "start_at": "2026-11-30T10:00:00Z",
>             "end_at": "2026-11-30T14:00:00Z",
>             "timezone": "Europe/Moscow",
>             "full_day": false,
>             "created_at": "2026-11-25T09:05:52.236237Z",
>             "updated_at": "2026-11-25T09:07:39.263964Z",
>             "series": {
>                 "id": "cb829941-dab0-4b14-9d26-8229993a4a8c",
>                 "name": "Серия дневных смен",
>                 "timezone": "Europe/Moscow",
>                 "full_day": false,
>                 "schedule": {
>                     "start_at": "2026-11-27T10:00:00Z",
>                     "end_at": "2026-12-27T10:00:00Z",
>                     "rrule": "RRULE:BYDAY=MO,TU,WE"
>                 },
>                 "created_at": "2026-11-25T09:05:52.236237Z",
>                 "updated_at": "2026-11-25T09:05:52.236237Z"
>             }
>         }
>     ],
>     "cursor": {}
> }
> ```

## Получение смены по ID

Вы можете получить данные о смене по её идентификатору: название, дату и время начала и окончания смены, часовой пояс, признак, что смена продолжается сутки, дату и время создания и обновления.

Если смена принадлежит серии, ответ также содержит данные о серии: ID, название, часовой пояс, признак, что смены серии продолжаются сутки, и расписание.

Чтобы получить данные о смене, отправьте GET-запрос к [`/v1/shifts/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/getShift), где `{id}` — идентификатор смены.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b67e8b10-75cb-4a9d-abce-253fe72cf115' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "b67e8b10-75cb-4a9d-abce-253fe72cf115",
>     "name": "Серия дневных смен_2026-11-30",
>     "start_at": "2026-11-30T10:00:00Z",
>     "end_at": "2026-11-30T14:00:00Z",
>     "timezone": "Europe/Moscow",
>     "full_day": false,
>     "created_at": "2026-11-25T09:05:52.236237Z",
>     "updated_at": "2026-11-25T09:07:39.263964Z",
>     "series": {
>         "id": "cb829941-dab0-4b14-9d26-8229993a4a8c",
>         "name": "Серия дневных смен",
>         "timezone": "Europe/Moscow",
>         "full_day": false,
>         "schedule": {
>             "start_at": "2026-11-27T10:00:00Z",
>             "end_at": "2026-12-27T10:00:00Z",
>             "rrule": "RRULE:BYDAY=MO,TU,WE"
>         },
>         "created_at": "2026-11-25T09:05:52.236237Z",
>         "updated_at": "2026-11-25T09:05:52.236237Z"
>     }
> }
> ```

## Получение списка доступных задач

Вы можете получить список задач, которые можно добавить в смену. Задача считается доступной, если она ещё не добавлена ни в одну смену. Дата выполнения задачи при этом не учитывается: в ответ попадают и задачи, в которых дата выполнения не совпадает с датой смены.

Чтобы получить список доступных задач, отправьте GET-запрос к [`/v1/shifts/{id}/available-tasks`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/listShiftAvailableTasks), где `{id}` — идентификатор смены, с параметром `limit` — максимальным количеством задач в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/available-tasks?limit=3' \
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
>             "id": "47a9bcb8-8831-4f23-93fb-81edaef53de2",
>             "template_id": "7234d0dd-644e-4789-8ac6-4380264d59da",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "75f77f6d-1415-40f2-a4d8-ec5d4576ff77",
>                         "type": "text",
>                         "value": "T-026"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "a721bb85-db90-4cc4-a84b-07f5896f8dca",
>                         "type": "time_windows_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "time_windows": [
>                                 {
>                                     "from": "2026-11-26T08:00:00.000Z",
>                                     "to": "2026-11-26T08:20:00.000Z"
>                                 }
>                             ],
>                             "is_hard": false
>                         }
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-11-23T11:42:31.133556Z",
>             "updated_at": "2026-11-25T07:39:43.513293Z"
>         },
>         {
>             "id": "6d41c9c8-b2b7-4fc0-a9b1-a074cf392003",
>             "template_id": "7234d0dd-644e-4789-8ac6-4380264d59da",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "75f77f6d-1415-40f2-a4d8-ec5d4576ff77",
>                         "type": "text",
>                         "value": "T-029"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "a721bb85-db90-4cc4-a84b-07f5896f8dca",
>                         "type": "time_windows_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "time_windows": [
>                                 {
>                                     "from": "2026-11-26T07:30:00.000Z",
>                                     "to": "2026-11-26T08:00:00.000Z"
>                                 }
>                             ],
>                             "is_hard": false
>                         }
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-11-25T07:38:58.023226Z",
>             "updated_at": "2026-11-25T07:38:58.023226Z"
>         },
>         {
>             "id": "2103be84-5b59-4ec3-a9be-c01cc18e0dc6",
>             "template_id": "7234d0dd-644e-4789-8ac6-4380264d59da",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "a721bb85-db90-4cc4-a84b-07f5896f8dca",
>                         "type": "time_windows_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "time_windows": [
>                                 {
>                                     "from": "2026-11-26T07:00:00.000Z",
>                                     "to": "2026-11-26T08:20:00.000Z"
>                                 }
>                             ],
>                             "is_hard": false
>                         }
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "75f77f6d-1415-40f2-a4d8-ec5d4576ff77",
>                         "type": "text",
>                         "value": "T-030"
>                     }
>                 }
>             ],
>             "status_alias": "created",
>             "created_at": "2026-11-25T07:39:11.898785Z",
>             "updated_at": "2026-11-25T07:39:11.898785Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Добавление задачи в смену

Чтобы добавить задачу в смену, отправьте POST-запрос к [`/v1/shifts/{id}/tasks`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/addShiftTask), где `{id}` — идентификатор смены, и передайте в теле запроса обязательный параметр `task_id` — идентификатор задачи.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/tasks' \
   --header 'Authorization: Bearer <token>' \
    --header 'Content-Type: application/json' \
    --data '{
        "task_id": "47a9bcb8-8831-4f23-93fb-81edaef53de2"
    }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "task_id": "47a9bcb8-8831-4f23-93fb-81edaef53de2",
>     "created_at": "2026-11-25T07:55:50.924159Z",
>     "updated_at": "2026-11-25T07:55:50.924159Z"
> }
> ```

## Исключение задачи из смены

Чтобы исключить задачу из смены, отправьте DELETE-запрос к [`/v1/shifts/{id}/tasks/{task_id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/removeShiftTask), где:

-   `{id}` — идентификатор смены.
-   `{task_id}` — идентификатор задачи.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/tasks/47a9bcb8-8831-4f23-93fb-81edaef53de2' \
   --header 'Authorization: Bearer <token>'
```

При успешном исключении вернётся ответ со статусом `204 No Content`.

## Получение списка доступных агентов

Вы можете получить список агентов, которых можно добавить в смену. Агент считается доступным, если он не назначен на другую смену в это же время. График работы агента при этом не учитывается: в ответ попадают и агенты, у которых время смены выпадает на нерабочие часы.

Чтобы получить список доступных агентов, отправьте GET-запрос к [`/v1/shifts/{id}/available-agents`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/listShiftAvailableAgents), где `{id}` — идентификатор смены, с параметром `limit` — максимальным количеством агентов в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/available-agents?limit=3' \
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
>             "id": "76b51463-5203-474e-a53f-dac48434d33b",
>             "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                         "type": "text",
>                         "value": "Иванов Иван"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                         "type": "transport_type",
>                         "value": "driving"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "703d2ddd-11d7-44cf-8ded-bc2d7962568f",
>                         "type": "skill"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>                         "type": "work_time_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "rrule": "RRULE:BYDAY=MO,TU,WE",
>                             "time_windows": [
>                                 {
>                                     "from": "10:00",
>                                     "to": "20:00"
>                                 }
>                             ]
>                         }
>                     }
>                 }
>             ],
>             "data_sources": [
>                 {
>                     "type": "mobile",
>                     "value": {
>                         "type": "mobile",
>                         "user_id": "8d14030e-731d-4e37-9151-32e2c6d8f3a6"
>                     }
>                 }
>             ],
>             "created_at": "2026-11-24T14:48:25.690369Z",
>             "updated_at": "2026-11-25T08:11:28.362746Z"
>         },
>         {
>             "id": "a6537ad4-b322-4d10-945a-fc736afa45eb",
>             "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                         "type": "text",
>                         "value": "Петров Пётр"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                         "type": "transport_type",
>                         "value": "walking"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "703d2ddd-11d7-44cf-8ded-bc2d7962568f",
>                         "type": "skill"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>                         "type": "work_time_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
>                             "time_windows": [
>                                 {
>                                     "from": "09:00",
>                                     "to": "18:00"
>                                 }
>                             ]
>                         }
>                     }
>                 }
>             ],
>             "data_sources": [
>                 {
>                     "type": "mobile",
>                     "value": {
>                         "type": "mobile",
>                         "user_id": "e429ba29-c364-488d-8ba8-c960eb5fc560"
>                     }
>                 }
>             ],
>             "created_at": "2026-11-24T14:49:19.363104Z",
>             "updated_at": "2026-11-25T08:10:33.30423Z"
>         },
>         {
>             "id": "60b80741-054b-41b0-a7f8-a9d470173103",
>             "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>             "attributes": [
>                 {
>                     "data": {
>                         "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                         "type": "text",
>                         "value": "Николаев Николай"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                         "type": "transport_type",
>                         "value": "bicycle"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "703d2ddd-11d7-44cf-8ded-bc2d7962568f",
>                         "type": "skill"
>                     }
>                 },
>                 {
>                     "data": {
>                         "attribute_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>                         "type": "work_time_settings",
>                         "value": {
>                             "timezone": "Europe/Moscow",
>                             "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
>                             "time_windows": [
>                                 {
>                                     "from": "15:00",
>                                     "to": "20:00"
>                                 }
>                             ]
>                         }
>                     }
>                 }
>             ],
>             "data_sources": [
>                 {
>                     "type": "mobile",
>                     "value": {
>                         "type": "mobile",
>                         "user_id": "df8fb7b2-d98b-4af8-8b3a-da47e22d0445"
>                     }
>                 }
>             ],
>             "created_at": "2026-11-24T14:56:57.026896Z",
>             "updated_at": "2026-11-25T08:10:19.138647Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Добавление агента в смену

Чтобы добавить агента в смену, отправьте POST-запрос к [`/v1/shifts/{id}/agents`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/addShiftAgent), где `{id}` — идентификатор смены, и передайте в теле запроса обязательный параметр `agent_id` — идентификатор агента.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/agents' \
   --header 'Authorization: Bearer <token>' \
    --header 'Content-Type: application/json' \
    --data '{
        "agent_id": "76b51463-5203-474e-a53f-dac48434d33b"
    }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "agent_id": "76b51463-5203-474e-a53f-dac48434d33b"
> }
> ```

## Исключение агента из смены

Если агенту назначена задача в смене, сначала [снимите её с агента](#assigning-task-to-agent).

Чтобы исключить агента из смены, отправьте DELETE-запрос к [`/v1/shifts/{id}/agents/{agent_id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/removeShiftAgent), где:

-   `{id}` — идентификатор смены.
-   `{agent_id}` — идентификатор агента.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/agents/76b51463-5203-474e-a53f-dac48434d33b' \
   --header 'Authorization: Bearer <token>'
```

При успешном исключении вернётся ответ со статусом `204 No Content`.

## Назначение задачи агенту в смене

Чтобы назначить задачу агенту в смене, отправьте PUT-запрос к [`/v1/shifts/{id}/tasks/{task_id}/agent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/setShiftTaskAgent), где:

-   `{id}` — идентификатор смены.
-   `{task_id}` — идентификатор задачи.

Передайте в теле запроса параметр `agent_id` — идентификатор агента.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/tasks/47a9bcb8-8831-4f23-93fb-81edaef53de2/agent' \
   --header 'Authorization: Bearer <token>' \
    --header 'Content-Type: application/json' \
    --data '{
        "agent_id": "76b51463-5203-474e-a53f-dac48434d33b"
    }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "task_id": "47a9bcb8-8831-4f23-93fb-81edaef53de2",
>     "agent_id": "76b51463-5203-474e-a53f-dac48434d33b",
>     "created_at": "2026-11-25T08:27:51.423753Z",
>     "updated_at": "2026-11-25T08:27:51.423753Z"
> }
> ```

Чтобы назначить задачу другому агенту, отправьте PUT-запрос и передайте в теле запроса параметр `agent_id` с новым ID агента.

Чтобы снять задачу с агента в смене, отправьте PUT-запрос и передайте в теле запроса параметр `agent_id` со значением пустой строки.

## Получение назначений смены

Чтобы получить назначения смены, отправьте GET-запрос к [`/v1/shifts/{id}/assignments`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/getShiftAssignments), где `{id}` — идентификатор смены.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/assignments' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "shift_id": "b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb",
>     "agent_assignments": [
>         {
>             "agent_id": "76b51463-5203-474e-a53f-dac48434d33b"
>         },
>         {
>             "agent_id": "60b80741-054b-41b0-a7f8-a9d470173103"
>         },
>         {
>             "agent_id": "a6537ad4-b322-4d10-945a-fc736afa45eb"
>         }
>     ],
>     "task_assignments": [
>         {
>             "task_id": "2103be84-5b59-4ec3-a9be-c01cc18e0dc6",
>             "agent_id": "60b80741-054b-41b0-a7f8-a9d470173103",
>             "created_at": "2026-11-25T08:38:16.329461Z",
>             "updated_at": "2026-11-25T08:38:16.329461Z"
>         },
>         {
>             "task_id": "47a9bcb8-8831-4f23-93fb-81edaef53de2",
>             "agent_id": "76b51463-5203-474e-a53f-dac48434d33b",
>             "created_at": "2026-11-25T08:27:51.423753Z",
>             "updated_at": "2026-11-25T08:27:51.423753Z"
>         },
>         {
>             "task_id": "6d41c9c8-b2b7-4fc0-a9b1-a074cf392003",
>             "agent_id": "a6537ad4-b322-4d10-945a-fc736afa45eb",
>             "created_at": "2026-11-25T08:38:16.329461Z",
>             "updated_at": "2026-11-25T08:38:16.329461Z"
>         },
>         {
>             "task_id": "db7ca70e-98eb-48b8-a6bf-0aadc727b894",
>             "agent_id": "60b80741-054b-41b0-a7f8-a9d470173103",
>             "created_at": "2026-11-25T08:38:16.329461Z",
>             "updated_at": "2026-11-25T08:38:16.329461Z"
>         }
>     ]
> }
> ```

## Изменение назначений смены

> [!WARNING]
>
> **предупреждение**
>
> Все предыдущие назначения полностью заменяются. Если вы не указали в теле запроса агента или задачу, они удалятся из смены.

Чтобы изменить назначения смены, отправьте POST-запрос к [`/v1/shifts/{id}/assignments`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/setShiftAssignments), где `{id}` — идентификатор смены, и передайте в теле запроса новые значения параметров:

-   `agent_ids` — массив идентификаторов агентов, которых нужно добавить в смену.
    
-   `task_assignments` — массив назначений задач агентам в смене. Каждый элемент содержит следующие параметры:
    
    -   `task_id` (обязательный параметр) — идентификатор задачи.
    -   `agent_id` — идентификатор агента, которому назначается задача. Если поле `agent_id` пустое, задача снимается с агента.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb/assignments' \
   --header 'Authorization: Bearer <token>' \
    --header 'Content-Type: application/json' \
    --data '{
        "agent_ids": [
            "76b51463-5203-474e-a53f-dac48434d33b",
            "60b80741-054b-41b0-a7f8-a9d470173103",
            "a6537ad4-b322-4d10-945a-fc736afa45eb"
        ],
        "task_assignments": [
            {
                "task_id": "2103be84-5b59-4ec3-a9be-c01cc18e0dc6",
                "agent_id": "76b51463-5203-474e-a53f-dac48434d33b"
            },
            {
                "task_id": "47a9bcb8-8831-4f23-93fb-81edaef53de2",
                "agent_id": "a6537ad4-b322-4d10-945a-fc736afa45eb"
            },
            {
                "task_id": "6d41c9c8-b2b7-4fc0-a9b1-a074cf392003",
                "agent_id": "60b80741-054b-41b0-a7f8-a9d470173103"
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
>     "shift_id": "b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb",
>     "agent_assignments": [
>         {
>             "agent_id": "76b51463-5203-474e-a53f-dac48434d33b"
>         },
>         {
>             "agent_id": "60b80741-054b-41b0-a7f8-a9d470173103"
>         },
>         {
>             "agent_id": "a6537ad4-b322-4d10-945a-fc736afa45eb"
>         }
>     ],
>     "task_assignments": [
>         {
>             "task_id": "2103be84-5b59-4ec3-a9be-c01cc18e0dc6",
>             "agent_id": "76b51463-5203-474e-a53f-dac48434d33b",
>             "created_at": "2026-11-25T08:38:16.329461Z",
>             "updated_at": "2026-11-25T08:38:16.329461Z"
>         },
>         {
>             "task_id": "47a9bcb8-8831-4f23-93fb-81edaef53de2",
>             "agent_id": "a6537ad4-b322-4d10-945a-fc736afa45eb",
>             "created_at": "2026-11-25T08:27:51.423753Z",
>             "updated_at": "2026-11-25T08:27:51.423753Z"
>         },
>         {
>             "task_id": "6d41c9c8-b2b7-4fc0-a9b1-a074cf392003",
>             "agent_id": "60b80741-054b-41b0-a7f8-a9d470173103",
>             "created_at": "2026-11-25T08:38:16.329461Z",
>             "updated_at": "2026-11-25T08:38:16.329461Z"
>         }
>     ]
> }
> ```

## Изменение смены

> [!WARNING]
>
> **предупреждение**
>
> Смена полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить смену, отправьте PUT-запрос к [`/v1/shifts/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/updateShift), где `{id}` — идентификатор смены, и передайте в теле запроса новые значения параметров:

-   `name` — название смены.
-   `start_at` — дата и время начала смены в формате RFC 3339.
-   `end_at` — дата и время окончания смены в формате RFC 3339. Минимальная продолжительность смены — 1 час, максимальная — 24 часа.
-   `full_day` — признак, что смена продолжается сутки (соответствует чекбоксу **Весь день** в веб-панели администратора).
-   `timezone` — часовой пояс, в котором указывается время начала и окончания смены, в формате IANA (например, `Europe/Moscow`).

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Смена",
      "start_at": "2026-11-27T10:00:00Z",
      "end_at": "2026-11-27T12:00:00Z",
      "full_day": false,
      "timezone": "Europe/Moscow"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb",
>     "name": "Смена",
>     "start_at": "2026-11-27T10:00:00Z",
>     "end_at": "2026-11-27T12:00:00Z",
>     "timezone": "Europe/Moscow",
>     "full_day": false,
>     "created_at": "2026-11-25T07:42:30.424742Z",
>     "updated_at": "2026-11-25T08:58:21.601887Z"
> }
> ```

## Удаление смены

Чтобы удалить смену, отправьте DELETE-запрос к [`/v1/shifts/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/deleteShift), где `{id}` — идентификатор смены.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b02fa1bd-65c7-46fa-90ab-a98b5fa1bfcb' \
   --header 'Authorization: Bearer <token>'
```

Чтобы удалить серию смен, отправьте DELETE-запрос к [`/v1/shifts/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/shifts#tag/shifts/operation/deleteShift), где `{id}` — идентификатор любой смены в серии, с параметром `scope`, равным `series`. Например:

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/shifts/b67e8b10-75cb-4a9d-abce-253fe72cf115?scope=series' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
