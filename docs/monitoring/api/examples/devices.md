# Устройства

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/devices

**Устройства** — это объекты, с которых собираются данные о местоположении агентов, например, EGTS-трекеры. Устройства привязываются к агентам в качестве источников локации. Подробнее об устройствах см. в разделе [Устройства](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/devices) Руководства администратора.

## Создание устройства

Чтобы создать устройство, отправьте POST-запрос к [`/v1/devices`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/devices#tag/devices/operation/createDevice) и передайте в теле запроса следующие параметры:

-   `identifier` (обязательный параметр) — уникальный идентификатор устройства:
    
    -   `type` (обязательный параметр) — тип идентификатора устройства: `imei` (IMEI устройства) или `tid` (Terminal ID).
        
    -   `value` (обязательный параметр) — значение идентификатора устройства, зависит от типа идентификатора.
        
        -   Для IMEI (`"type": "imei"`): уникальный идентификатор из 15–17 цифр, который производитель присваивает устройству. Обычно он указан на упаковке или на корпусе устройства.
        -   Для Terminal ID (`"type": "tid"`): уникальный числовой идентификатор устройства, который присваивается устройству при настройке.
-   `inactivity_timeout_minutes` (обязательный параметр) — время в минутах, по истечении которого устройство считается неактивным.
    
-   `model` — справочная информация о модели устройства.
    
-   `name` (обязательный параметр) — название устройства.
    
-   `protocol` (обязательный параметр) — протокол, по которому устройство будет передавать данные о местоположении. Доступное значение: `egts`.
    

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/devices' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "identifier": {
       "type": "imei",
       "value": "123456789012345"
     },
     "inactivity_timeout_minutes": 60,
     "model": "EGTS-трекер",
     "name": "Трекер 2",
     "protocol": "egts"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "5103ccd6-7f53-48d2-9933-1fa6205e494e",
>     "name": "Трекер 2",
>     "protocol": "egts",
>     "identifier": {
>         "type": "imei",
>         "value": "123456789012345"
>     },
>     "model": "EGTS-трекер",
>     "inactivity_timeout_minutes": 60,
>     "created_at": "2026-11-20T12:46:54.46268Z",
>     "updated_at": "2026-11-20T12:46:54.46268Z"
> }
> ```

## Получение списка устройств

Вы можете получить список устройств с данными о них: ID устройства, названием, протоколом, уникальным идентификатором, моделью, временем неактивности, датой и временем создания и обновления. Чтобы получить информацию о привязанном к устройству агенте, [получите устройство по ID](#getting-device).

Чтобы получить список устройств, отправьте GET-запрос к [`/v1/devices`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/devices#tag/devices/operation/listDevices) с параметром `limit` — максимальным количеством устройств в ответе от 1 до 500.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/devices?limit=2' \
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
>             "id": "5103ccd6-7f53-48d2-9933-1fa6205e494e",
>             "name": "Трекер 2",
>             "protocol": "egts",
>             "identifier": {
>                 "type": "imei",
>                 "value": "123456789012345"
>             },
>             "model": "EGTS-трекер",
>             "inactivity_timeout_minutes": 60,
>             "created_at": "2026-11-20T12:46:54.46268Z",
>             "updated_at": "2026-11-20T12:46:54.46268Z"
>         },
>         {
>             "id": "20ba192d-6dba-452e-899a-44223047f47a",
>             "name": "Трекер 1",
>             "protocol": "egts",
>             "identifier": {
>                 "type": "imei",
>                 "value": "1234123451325145"
>             },
>             "inactivity_timeout_minutes": 10,
>             "created_at": "2026-09-07T12:14:04.522041Z",
>             "updated_at": "2026-09-07T12:14:04.522041Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Получение устройства по ID

Вы можете получить данные устройства по его идентификатору: название, протокол, уникальный идентификатор, модель, время неактивности, информацию о привязанном к устройству агенте, дату и время создания и обновления.

Чтобы получить данные устройства, отправьте GET-запрос к [`/v1/devices/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/devices#tag/devices/operation/getDevice), где `{id}` — идентификатор устройства.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/devices/20ba192d-6dba-452e-899a-44223047f47a' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "20ba192d-6dba-452e-899a-44223047f47a",
>     "name": "Трекер 1",
>     "protocol": "egts",
>     "identifier": {
>         "type": "imei",
>         "value": "1234123451325145"
>     },
>     "inactivity_timeout_minutes": 10,
>     "linked_agent": {
>         "id": "20f18fa6-43a1-4959-b947-71fd8f3bda6a",
>         "name": "Петров Пётр"
>     },
>     "created_at": "2026-09-07T12:14:04.522041Z",
>     "updated_at": "2026-09-07T12:14:04.522041Z"
> }
> ```

## Получение истории привязки устройства

Вы можете посмотреть историю привязок устройства к агентам: ID и имена агентов, которые использовали устройство в качестве источника локации, дату и время привязки устройства к агентам и отвязки от них, а также причины отвязок (например, ручная отвязка администратором).

Чтобы получить историю привязки устройства, отправьте GET-запрос к [`/v1/devices/{id}/binding-history`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/devices#tag/devices/operation/listDeviceBindingHistory), где `{id}` — идентификатор устройства, с параметром `limit` — максимальным количеством записей истории в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/devices/20ba192d-6dba-452e-899a-44223047f47a/binding-history?limit=2' \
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
>             "agent_id": "20f18fa6-43a1-4959-b947-71fd8f3bda6a",
>             "agent": {
>                 "id": "20f18fa6-43a1-4959-b947-71fd8f3bda6a",
>                 "name": "Петров Пётр"
>             },
>             "bound_at": "2026-11-20T12:54:40.483371Z"
>         },
>         {
>             "agent_id": "e00eedd4-4a0f-43e5-abe6-ff25e491df4a",
>             "agent": {
>                 "id": "e00eedd4-4a0f-43e5-abe6-ff25e491df4a",
>                 "name": "Николаев Иван"
>             },
>             "bound_at": "2026-09-07T12:14:06.180635Z",
>             "unbound_at": "2026-11-20T12:54:31.664661Z",
>             "unbind_reason": "manual_unbind"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Изменение устройства

Чтобы изменить устройство, отправьте PATCH-запрос к [`/v1/devices/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/devices#tag/devices/operation/updateDevice), где `{id}` — идентификатор устройства, и передайте в теле запроса параметры, которые нужно изменить. Вы можете изменить только следующие параметры:

-   `name` — название устройства.
-   `model` — справочная информация о модели устройства.
-   `inactivity_timeout_minutes` — время в минутах, по истечении которого устройство считается неактивным.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/devices/20ba192d-6dba-452e-899a-44223047f47a' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Трекер",
     "model": "EGTS-трекер v2",
     "inactivity_timeout_minutes": 15
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "20ba192d-6dba-452e-899a-44223047f47a",
>     "name": "Трекер",
>     "protocol": "egts",
>     "identifier": {
>         "type": "imei",
>         "value": "1234123451325145"
>     },
>     "model": "EGTS-трекер v2",
>     "inactivity_timeout_minutes": 15,
>     "linked_agent": {
>         "id": "20f18fa6-43a1-4959-b947-71fd8f3bda6a",
>         "name": "Петров Пётр"
>     },
>     "created_at": "2026-09-07T12:14:04.522041Z",
>     "updated_at": "2026-11-20T13:02:08.224023Z"
> }
> ```

## Удаление устройства

> [!WARNING]
>
> **предупреждение**
>
> Восстановить устройство после удаления невозможно.

Если устройство привязано к агенту, [отвяжите его от агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/agents#updating-agent) (удалите из поля `data_sources`) перед удалением.

Чтобы удалить устройство, отправьте DELETE-запрос к [`/v1/devices/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/devices#tag/devices/operation/deleteDevice), где `{id}` — идентификатор устройства.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/devices/20ba192d-6dba-452e-899a-44223047f47a' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
