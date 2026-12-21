# Склады

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/depots

**Склады** — это точки, в которых агенты могут забирать заказы или груз. Склады используются при создании задач в маршрутных планах. Агенты могут начинать или заканчивать работу на складе, также склад может быть промежуточной точкой. Подробнее о складах см. в разделе [Склады](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/depots) Руководства администратора.

## Создание склада

Чтобы создать склад, отправьте POST-запрос к [`/v1/depots`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/depots#tag/depots/operation/createDepot) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название склада.
    
-   `description` — описание склада.
    
-   `address` (обязательный параметр) — адрес склада:
    
    -   `name` (обязательный параметр) — название адреса.
        
    -   `point` (обязательный параметр) — координаты адреса:
        
        -   `lat` (обязательный параметр) — широта.
        -   `lon` (обязательный параметр) — долгота.
-   `work_time_settings` (обязательный параметр) — рабочее время склада:
    
    -   `timezone` (обязательный параметр) — часовой пояс, в котором указывается время работы склада, в формате IANA (например, `Europe/Moscow`).
        
    -   `rrule` — дни недели в формате RRULE, в которые работает склад.
        
    -   `is_hard_time_window` — признак, что склад можно посещать только в указанное время. Если агент не сможет попасть на склад в указанный временной интервал, склад будет исключён из расчёта маршрута. Если указано значение `false`, то при расчёте алгоритм учитывает расширенный временной интервал работы склада: к нему прибавляется один час до начала работы и один час после окончания работы.
        
    -   `time_windows` — массив временных интервалов, в которые работает склад. Каждый интервал содержит следующие параметры:
        
        -   `from` (обязательный параметр) — время начала работы склада в формате `HH:MM`.
        -   `to` (обязательный параметр) — время окончания работы склада в формате `HH:MM`.
    -   `service_duration_s` — время, необходимое для сборки заказа на складе, в секундах.
        

**Пример запроса:**

```bash
curl --request POST \
    --url 'https://geoflow.2gis.ru/api/public/v1/depots' \
    --header 'Authorization: Bearer <token>' \
    --header 'Content-Type: application/json' \
    --data '{
        "name": "Склад для товаров",
        "description": "Склад для хранения товаров",
        "address": {
            "name": "Москва, Измайлово",
            "point": {
                "lat": 55.793877,
                "lon": 37.750385
            }
        },
        "work_time_settings": {
            "timezone": "Europe/Moscow",
            "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
            "is_hard_time_window": false,
            "time_windows": [
                {
                    "from": "08:00",
                    "to": "20:00"
                }
            ],
            "service_duration_s": 1200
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
>     "id": "53c3d02a-7773-41cd-970d-6da1bd6daaca",
>     "name": "Склад для товаров",
>     "description": "Склад для хранения товаров",
>     "address": {
>         "name": "Москва, Измайлово",
>         "point": {
>             "lat": 55.79387664794922,
>             "lon": 37.75038528442383
>         }
>     },
>     "work_time_settings": {
>         "timezone": "Europe/Moscow",
>         "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
>         "is_hard_time_window": false,
>         "time_windows": [
>             {
>                 "from": "08:00",
>                 "to": "20:00"
>             }
>         ],
>         "service_duration_s": 1200
>     },
>     "created_at": "2026-11-24T18:29:17.840601Z",
>     "updated_at": "2026-11-24T18:29:17.840601Z"
> }
> ```

## Получение списка складов

Вы можете получить список складов с данными о них: ID, названием, описанием, адресом, рабочим временем, датой и временем создания и обновления.

Чтобы получить список складов, отправьте GET-запрос к [`/v1/depots`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/depots#tag/depots/operation/listDepots) с параметром `limit` — максимальным количеством складов в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/depots?limit=2' \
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
>             "id": "bb6a3d94-056f-4efa-a6b4-640e23e68adb",
>             "name": "Склад продуктов",
>             "address": {
>                 "name": "Москва, Гоголевский бульвар, 5 ст1 / Гагаринский переулок, 2",
>                 "point": {
>                     "lat": 55.745174407958984,
>                     "lon": 37.599613189697266
>                 }
>             },
>             "work_time_settings": {
>                 "timezone": "Europe/Moscow",
>                 "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR,SA,SU",
>                 "is_hard_time_window": true,
>                 "time_windows": [
>                     {
>                         "from": "06:00",
>                         "to": "22:00"
>                     }
>                 ]
>             },
>             "created_at": "2026-09-07T12:09:33.546281Z",
>             "updated_at": "2026-11-19T13:38:38.111341Z"
>         },
>         {
>             "id": "53c3d02a-7773-41cd-970d-6da1bd6daaca",
>             "name": "Склад для товаров",
>             "description": "Склад для хранения товаров",
>             "address": {
>                 "name": "Москва, Измайлово",
>                 "point": {
>                     "lat": 55.79387664794922,
>                     "lon": 37.75038528442383
>                 }
>             },
>             "work_time_settings": {
>                 "timezone": "Europe/Moscow",
>                 "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
>                 "is_hard_time_window": false,
>                 "time_windows": [
>                     {
>                         "from": "08:00",
>                         "to": "20:00"
>                     }
>                 ],
>                 "service_duration_s": 1200
>             },
>             "created_at": "2026-11-24T18:29:17.840601Z",
>             "updated_at": "2026-11-24T18:29:17.840601Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Получение склада по ID

Вы можете получить данные склада по его идентификатору: название, описание, адрес, рабочее время, дату и время создания и обновления.

Чтобы получить данные склада, отправьте GET-запрос к [`/v1/depots/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/depots#tag/depots/operation/getDepot), где `{id}` — идентификатор склада.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/depots/53c3d02a-7773-41cd-970d-6da1bd6daaca' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "53c3d02a-7773-41cd-970d-6da1bd6daaca",
>     "name": "Склад для товаров",
>     "description": "Склад для хранения товаров",
>     "address": {
>         "name": "Москва, Измайлово",
>         "point": {
>             "lat": 55.79387664794922,
>             "lon": 37.75038528442383
>         }
>     },
>     "work_time_settings": {
>         "timezone": "Europe/Moscow",
>         "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
>         "is_hard_time_window": false,
>         "time_windows": [
>             {
>                 "from": "08:00",
>                 "to": "20:00"
>             }
>         ],
>         "service_duration_s": 1200
>     },
>     "created_at": "2026-11-24T18:29:17.840601Z",
>     "updated_at": "2026-11-24T18:29:17.840601Z"
> }
> ```

## Изменение склада

> [!WARNING]
>
> **предупреждение**
>
> Склад полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить склад, отправьте PUT-запрос к [`/v1/depots/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/depots#tag/depots/operation/updateDepot), где `{id}` — идентификатор склада, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название склада.
    
-   `description` — описание склада.
    
-   `address` (обязательный параметр) — адрес склада:
    
    -   `name` (обязательный параметр) — название адреса.
        
    -   `point` (обязательный параметр) — координаты адреса:
        
        -   `lat` (обязательный параметр) — широта.
        -   `lon` (обязательный параметр) — долгота.
-   `work_time_settings` (обязательный параметр) — рабочее время склада:
    
    -   `timezone` (обязательный параметр) — часовой пояс, в котором указывается время работы склада, в формате IANA (например, `Europe/Moscow`).
        
    -   `rrule` — дни недели в формате RRULE, в которые работает склад.
        
    -   `is_hard_time_window` — признак, что склад можно посещать только в указанное время. Если агент не сможет попасть на склад в указанный временной интервал, склад будет исключён из расчёта маршрута. Если указано значение `false`, то при расчёте алгоритм учитывает расширенный временной интервал работы склада: к нему прибавляется один час до начала работы и один час после окончания работы.
        
    -   `time_windows` — массив временных интервалов, в которые работает склад. Каждый интервал содержит следующие параметры:
        
        -   `from` (обязательный параметр) — время начала работы склада в формате `HH:MM`.
        -   `to` (обязательный параметр) — время окончания работы склада в формате `HH:MM`.
    -   `service_duration_s` — время, необходимое для сборки заказа на складе, в секундах.
        

**Пример запроса:**

```bash
curl --request PUT \
    --url 'https://geoflow.2gis.ru/api/public/v1/depots/53c3d02a-7773-41cd-970d-6da1bd6daaca' \
    --header 'Authorization: Bearer <token>' \
    --header 'Content-Type: application/json' \
    --data '{
        "name": "Склад в Измайлово",
        "address": {
            "name": "Москва",
            "point": {
                "lat": 55.793877,
                "lon": 37.750385
            }
        },
        "work_time_settings": {
            "timezone": "Europe/Moscow",
            "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
            "is_hard_time_window": false,
            "time_windows": [
                {
                    "from": "09:00",
                    "to": "18:00"
                }
            ],
            "service_duration_s": 600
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
>     "id": "53c3d02a-7773-41cd-970d-6da1bd6daaca",
>     "name": "Склад в Измайлово",
>     "address": {
>         "name": "Москва",
>         "point": {
>             "lat": 55.79387664794922,
>             "lon": 37.75038528442383
>         }
>     },
>     "work_time_settings": {
>         "timezone": "Europe/Moscow",
>         "rrule": "RRULE:BYDAY=MO,TU,WE,TH,FR",
>         "is_hard_time_window": false,
>         "time_windows": [
>             {
>                 "from": "09:00",
>                 "to": "18:00"
>             }
>         ],
>         "service_duration_s": 600
>     },
>     "created_at": "2026-11-24T18:29:17.840601Z",
>     "updated_at": "2026-11-24T18:34:23.816481Z"
> }
> ```

## Удаление склада

> [!WARNING]
>
> **предупреждение**
>
> Склад будет исключён из маршрутных планов и задач. Восстановить склад после удаления невозможно.

Чтобы удалить склад, отправьте DELETE-запрос к [`/v1/depots/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/depots#tag/depots/operation/deleteDepot), где `{id}` — идентификатор склада.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/depots/53c3d02a-7773-41cd-970d-6da1bd6daaca' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
