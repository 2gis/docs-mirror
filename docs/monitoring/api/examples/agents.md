# Агенты

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/agents

**Агенты** выполняют рабочие задачи, используются при планировании смен и отслеживаются во время мониторинга смен. Агентами могут быть мобильные сотрудники (например, операторы и курьеры), спецтехника и т. д. Подробнее об агентах см. в разделе [Агенты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/agents) Руководства администратора.

## Создание агента

Чтобы создать агента, отправьте POST-запрос к [`/v1/agents`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agents#tag/agents/operation/createAgent) и передайте в теле запроса следующие параметры:

-   `template_id` (обязательный параметр) — ID [шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates).
    
-   `attributes` (обязательный параметр) — массив атрибутов агента. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-agent-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-agent-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.
-   `data_sources` — массив источников данных о местоположении агента. Каждый источник данных содержит следующие параметры:
    
    -   `type` (обязательный параметр) — тип источника данных: `mobile` (мобильное приложение) или `device` (устройство трекинга).
        
    -   `value` (обязательный параметр) — значение источника данных. Зависит от типа источника:
        
        -   Для мобильного приложения (`"type": "mobile"`): `user_id` — ID пользователя в мобильном приложении.
        -   Для устройства трекинга (`"type": "device"`): `device_id` — ID устройства трекинга.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/agents' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
      "attributes": [
         {
            "data": {
               "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
               "type": "text",
               "value": "Николаев Николай"
            }
         },
         {
            "data": {
               "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
               "type": "transport_type",
               "value": "walking"
            }
         }
      ],
      "data_sources": [
         {
            "type": "mobile",
            "value": {
               "type": "mobile",
               "user_id": "df8fb7b2-d98b-4af8-8b3a-da47e22d0445"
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
>     "id": "60b80741-054b-41b0-a7f8-a9d470173103",
>     "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                 "type": "text",
>                 "value": "Николаев Николай"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                 "type": "transport_type",
>                 "value": "walking"
>             }
>         }
>     ],
>     "data_sources": [
>         {
>             "type": "mobile",
>             "value": {
>                 "type": "mobile",
>                 "user_id": "df8fb7b2-d98b-4af8-8b3a-da47e22d0445"
>             }
>         }
>     ],
>     "created_at": "2026-11-24T14:56:57.026896Z",
>     "updated_at": "2026-11-24T14:56:57.026896Z"
> }
> ```

## Получение списка агентов

Вы можете получить список агентов с данными о них: ID агента, ID шаблона, датой и временем создания и обновления, источниками данных о местоположении агента и списком атрибутов.

Чтобы получить список агентов, отправьте GET-запрос к [`/v1/agents`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agents#tag/agents/operation/listAgents) с параметром `limit` — максимальным количеством агентов в ответе от 1 до 500.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/agents?limit=2' \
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
>             "updated_at": "2026-11-24T14:48:25.690369Z"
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
>             "updated_at": "2026-11-24T14:49:19.363104Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Каждый источник данных содержит тип источника и ID пользователя или устройства трекинга. Каждый атрибут содержит ID, тип и значение.

## Получение агента по ID

Вы можете получить данные агента по его идентификатору: ID шаблона, дату и время создания и обновления, источники данных о местоположении агента и список атрибутов.

Чтобы получить данные агента, отправьте GET-запрос к [`/v1/agents/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agents#tag/agents/operation/getAgent), где `{id}` — идентификатор агента.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/agents/60b80741-054b-41b0-a7f8-a9d470173103' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "60b80741-054b-41b0-a7f8-a9d470173103",
>     "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                 "type": "text",
>                 "value": "Николаев Николай"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                 "type": "transport_type",
>                 "value": "walking"
>             }
>         }
>     ],
>     "data_sources": [
>         {
>             "type": "mobile",
>             "value": {
>                 "type": "mobile",
>                 "user_id": "df8fb7b2-d98b-4af8-8b3a-da47e22d0445"
>             }
>         }
>     ],
>     "created_at": "2026-11-24T14:56:57.026896Z",
>     "updated_at": "2026-11-24T14:56:57.026896Z"
> }
> ```

Каждый источник данных содержит тип источника и ID пользователя или устройства трекинга. Каждый атрибут содержит ID, тип и значение.

## Изменение агента

> [!WARNING]
>
> **предупреждение**
>
> Агент полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить агента, отправьте PUT-запрос к [`/v1/agents/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agents#tag/agents/operation/updateAgent), где `{id}` — идентификатор агента, и передайте в теле запроса новые значения параметров:

-   `template_id` (обязательный параметр) — ID [шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates).
    
-   `attributes` — массив атрибутов агента. Каждый атрибут содержит следующие параметры:
    
    -   `attribute_id` (обязательный параметр) — идентификатор атрибута, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-agent-template).
    -   `type` (обязательный параметр) — тип атрибута, указанный в [шаблоне агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates#getting-agent-template).
    -   `value` — значение атрибута. Тип значения зависит от типа атрибута.
-   `data_sources` — массив источников данных о местоположении агента. Каждый источник данных содержит следующие параметры:
    
    -   `type` (обязательный параметр) — тип источника данных: `mobile` (мобильное приложение) или `device` (устройство трекинга).
        
    -   `value` (обязательный параметр) — значение источника данных. Зависит от типа источника:
        
        -   Для мобильного приложения (`"type": "mobile"`): `user_id` — ID пользователя в мобильном приложении.
        -   Для устройства трекинга (`"type": "device"`): `device_id` — ID устройства трекинга.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/agents/60b80741-054b-41b0-a7f8-a9d470173103' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
      "attributes": [
         {
            "data": {
               "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
               "type": "text",
               "value": "Николаев Николай"
            }
         },
         {
            "data": {
               "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
               "type": "transport_type",
               "value": "bicycle"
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
>     "id": "60b80741-054b-41b0-a7f8-a9d470173103",
>     "template_id": "e79ed2b6-677d-472f-bdb3-ab9ea96e5d4a",
>     "attributes": [
>         {
>             "data": {
>                 "attribute_id": "de135d5f-740a-4df8-84c2-1c25e275f758",
>                 "type": "text",
>                 "value": "Николаев Николай"
>             }
>         },
>         {
>             "data": {
>                 "attribute_id": "9f0a3432-ab79-429c-93ba-2b48589ef5fe",
>                 "type": "transport_type",
>                 "value": "bicycle"
>             }
>         }
>     ],
>     "data_sources": [],
>     "created_at": "2026-11-24T14:56:57.026896Z",
>     "updated_at": "2026-11-24T15:02:32.303543Z"
> }
> ```

## Удаление агента

> [!WARNING]
>
> **предупреждение**
>
> Агент будет исключён из смен и задач. Восстановить агента после удаления невозможно.

Чтобы удалить агента, отправьте DELETE-запрос к [`/v1/agents/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/agents#tag/agents/operation/deleteAgent), где `{id}` — идентификатор агента.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/agents/76b51463-5203-474e-a53f-dac48434d33b' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
