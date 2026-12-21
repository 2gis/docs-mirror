# Геозоны

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/geofences

**Геозоны** — это геометрии на карте, которые можно использовать для мониторинга агентов. По умолчанию для геозон включён **геофенсинг** — фиксация входов агентов в геозону и выходов из неё и отправка уведомлений. Для объединения геозон в группы и отображения в виде слоёв на карте используются **геослои**. Подробнее о геозонах и геослоях см. в разделе [Геозоны](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/geofences) Руководства администратора.

## Создание геослоя

Чтобы создать геослой, отправьте POST-запрос к [`/v1/geo-layers`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geolayers#tag/geo-layers/operation/createGeoLayer) и передайте в теле запроса обязательный параметр `name` — название геослоя.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/geo-layers' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Сады"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "7c13838e-e040-4310-9576-213baeb33f09",
>     "name": "Сады",
>     "external": false
> }
> ```

## Создание геозоны

Чтобы создать геозону, отправьте POST-запрос к [`/v1/geofences`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geofences#tag/geofences/operation/createGeofence) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название геозоны.
    
-   `layer_id` (обязательный параметр) — ID [геослоя](#getting-geolayers-list), которому будет принадлежать геозона.
    
-   `geometry` (обязательный параметр) — геометрия геозоны:
    
    -   `type` (обязательный параметр) — тип геометрии. Доступные значения: `Polygon` (полигон) и `Point` (точка).
    -   `coordinates` (обязательный параметр) — координаты геозоны в формате GeoJSON.
-   `style` (обязательный параметр) — стиль геозоны, зависит от типа геометрии.
    
    -   Для полигона (`"type": "Polygon"`):
        
        -   `color` — цвет заливки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `stroke_color` — цвет обводки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `stroke_width` — толщина обводки в пикселях.
        -   `type` — тип стиля. Для полигона используйте значение `polygon`.
    -   Для точки (`"type": "Point"`):
        
        -   `color` — цвет точки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `geozone_color` — цвет заливки круга с центром в указанной точке. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `icon` — иконка для отображения точки. Используйте значение `circle`.
        -   `type` — тип стиля. Используйте значение `point`.
-   `distance` (обязательный параметр для типа геометрии `Point`) — радиус круга в метрах.
    
-   `geofencing_enabled` — `true` для включения или `false` для отключения геофенсинга.
    

**Пример запроса для полигона:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
    --data '{
      "name": "Скважина 4",
      "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [37.6173, 55.7558],
            [37.6173, 55.7658],
            [37.6273, 55.7658],
            [37.6273, 55.7558],
            [37.6173, 55.7558]
          ]
        ]
      },
      "style": {
        "color": "teal",
        "stroke_color": "blue",
        "stroke_width": 10,
        "type": "polygon"
      },
      "geofencing_enabled": true
    }'
```

**Пример ответа для полигона:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "7174ff9d-97f7-491b-bcde-cfe583ae915f",
>     "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Скважина 4",
>     "geometry_type": "polygon",
>     "geometry": {
>         "type": "Polygon",
>         "coordinates": [
>             [
>                 [
>                     37.6173,
>                     55.7558
>                 ],
>                 [
>                     37.6173,
>                     55.7658
>                 ],
>                 [
>                     37.6273,
>                     55.7658
>                 ],
>                 [
>                     37.6273,
>                     55.7558
>                 ],
>                 [
>                     37.6173,
>                     55.7558
>                 ]
>             ]
>         ]
>     },
>     "style": {
>         "color": "teal",
>         "stroke_color": "blue",
>         "stroke_width": 10,
>         "type": "polygon"
>     },
>     "geofencing_enabled": true,
>     "external": false,
>     "created_at": "2026-11-24T12:12:05.987412Z",
>     "updated_at": "2026-11-24T12:12:05.987412Z"
> }
> ```

**Пример запроса для точки:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
    --data '{
      "name": "Скважина 5",
      "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
      "geometry": {
        "type": "Point",
        "coordinates": [37.6173, 54.8558]
      },
      "style": {
        "color": "purple",
        "geozone_color": "pink",
        "icon": "circle",
        "type": "point"
      },
      "distance": 150,
      "geofencing_enabled": true
    }'
```

**Пример ответа для точки:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "f283ce61-fd42-4433-affe-ad2beb0ff279",
>     "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Скважина 5",
>     "geometry_type": "point",
>     "geometry": {
>         "type": "Point",
>         "coordinates": [
>             37.6173,
>             54.8558
>         ]
>     },
>     "style": {
>         "color": "purple",
>         "geozone_color": "pink",
>         "icon": "circle",
>         "type": "point"
>     },
>     "distance": 150,
>     "geofencing_enabled": true,
>     "external": false,
>     "created_at": "2026-11-24T12:13:50.509356Z",
>     "updated_at": "2026-11-24T12:13:50.509356Z"
> }
> ```

## Получение списка геослоёв

Вы можете получить список геослоёв с данными о них: ID, названием и признаком, импортирован ли геослой при интеграции 2ГИС ГеоПоток: Мониторинг.

Чтобы получить список геослоёв, отправьте GET-запрос к [`/v1/geo-layers`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geolayers#tag/geo-layers/operation/listGeoLayers) с параметром `limit` — максимальным количеством геослоёв в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/geo-layers?limit=2' \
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
>             "id": "025234e9-bd55-4fa9-a04f-19b18f369827",
>             "name": "Поля",
>             "external": false
>         },
>         {
>             "id": "04531ac8-480d-40e0-b378-baccef4876ac",
>             "name": "Скважины",
>             "external": false
>         }
>     ],
>     "cursor": {}
> }
> ```

## Получение списка геозон

Вы можете получить список геозон с данными о них: ID геозон, ID геослоя, названием, типом геометрии, геометрией, стилем и другими данными.

Чтобы получить список геозон, отправьте GET-запрос к [`/v1/geofences`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geofences#tag/geofences/operation/listGeofences) с параметром `limit` — максимальным количеством геозон в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences?limit=3' \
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
>             "id": "027b07c0-f7f2-4563-ab27-0a101491b3b1",
>             "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>             "name": "Скважина 2",
>             "geometry_type": "polygon",
>             "geometry": {
>                 "type": "Polygon",
>                 "coordinates": [
>                     [
>                         [
>                             37.799745879,
>                             56.547254546
>                         ],
>                         [
>                             37.804340027,
>                             56.549955799
>                         ],
>                         [
>                             37.808321615,
>                             56.548584093
>                         ],
>                         [
>                             37.805258847,
>                             56.546157107
>                         ],
>                         [
>                             37.799516169,
>                             56.545861637
>                         ],
>                         [
>                             37.799745879,
>                             56.547254546
>                         ]
>                     ]
>                 ]
>             },
>             "style": {
>                 "color": "blue",
>                 "stroke_width": 2,
>                 "type": "polygon"
>             },
>             "geofencing_enabled": true,
>             "external": false,
>             "created_at": "2026-10-13T11:57:19.605907Z",
>             "updated_at": "2026-10-13T11:57:19.605907Z"
>         },
>         {
>             "id": "cae0a596-7e04-4cef-abba-12491a8a6fe3",
>             "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>             "name": "Скважина 3",
>             "geometry_type": "point",
>             "geometry": {
>                 "type": "Point",
>                 "coordinates": [
>                     37.804022143,
>                     56.552708164
>                 ]
>             },
>             "style": {
>                 "color": "orange",
>                 "geozone_color": "green",
>                 "icon": "circle",
>                 "type": "point"
>             },
>             "distance": 100,
>             "geofencing_enabled": true,
>             "external": false,
>             "created_at": "2026-10-13T11:56:02.611658Z",
>             "updated_at": "2026-10-15T12:59:00.153752Z"
>         },
>         {
>             "id": "f99c3c62-b7c5-4197-abd4-07eae5521b2f",
>             "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>             "name": "Скважина 1",
>             "geometry_type": "point",
>             "geometry": {
>                 "type": "Point",
>                 "coordinates": [
>                     37.795119817,
>                     56.549704221
>                 ]
>             },
>             "style": {
>                 "color": "pink",
>                 "geozone_color": "red",
>                 "icon": "circle",
>                 "type": "point"
>             },
>             "distance": 200,
>             "geofencing_enabled": true,
>             "external": false,
>             "created_at": "2026-10-13T11:55:15.800572Z",
>             "updated_at": "2026-10-15T12:59:25.344658Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Получение геослоя по ID

Вы можете получить данные геослоя по его идентификатору: название и признак, был ли геослой импортирован при интеграции 2ГИС ГеоПоток: Мониторинг.

Чтобы получить данные геослоя, отправьте GET-запрос к [`/v1/geo-layers/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geolayers#tag/geo-layers/operation/getGeoLayer), где `{id}` — идентификатор геослоя.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/geo-layers/04531ac8-480d-40e0-b378-baccef4876ac' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Скважины",
>     "external": false
> }
> ```

## Получение геозоны по ID

Вы можете получить данные геозоны по её идентификатору: ID геослоя, название, тип геометрии, геометрию, стиль и другие данные.

Чтобы получить данные геозоны, отправьте GET-запрос к [`/v1/geofences/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geofences#tag/geofences/operation/getGeofence), где `{id}` — идентификатор геозоны.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences/f99c3c62-b7c5-4197-abd4-07eae5521b2f' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "f99c3c62-b7c5-4197-abd4-07eae5521b2f",
>     "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Скважина 1",
>     "geometry_type": "point",
>     "geometry": {
>         "type": "Point",
>         "coordinates": [
>             37.795119817,
>             56.549704221
>         ]
>     },
>     "style": {
>         "color": "pink",
>         "geozone_color": "red",
>         "icon": "circle",
>         "type": "point"
>     },
>     "distance": 200,
>     "geofencing_enabled": true,
>     "external": false,
>     "created_at": "2026-10-13T11:55:15.800572Z",
>     "updated_at": "2026-10-15T12:59:25.344658Z"
> }
> ```

## Переименование геослоя

Чтобы изменить название геослоя, отправьте PATCH-запрос к [`/v1/geo-layers/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geolayers#tag/geo-layers/operation/updateGeoLayer), где `{id}` — идентификатор геослоя, и передайте в теле запроса обязательный параметр `name` — новое название геослоя.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/geo-layers/04531ac8-480d-40e0-b378-baccef4876ac' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Нефтяные скважины"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Нефтяные скважины",
>     "external": false
> }
> ```

## Изменение геозоны

> [!WARNING]
>
> **предупреждение**
>
> Геозона полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить геозону, отправьте PUT-запрос к [`/v1/geofences/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geofences#tag/geofences/operation/updateGeofence), где `{id}` — идентификатор геозоны, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название геозоны.
    
-   `layer_id` — ID [геослоя](#getting-geolayers-list), которому принадлежит геозона. Если вы измените геослой, геозона будет удалена из старого геослоя и добавлена в новый.
    
-   `geometry` (обязательный параметр) — геометрия геозоны:
    
    -   `type` (обязательный параметр) — текущий тип геометрии, изменить его нельзя. Доступные значения: `Polygon` (полигон) и `Point` (точка).
    -   `coordinates` (обязательный параметр) — координаты геозоны в формате GeoJSON.
-   `style` (обязательный параметр) — стиль геозоны, зависит от типа геометрии.
    
    -   Для полигона (`"type": "Polygon"`):
        
        -   `color` — цвет заливки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `stroke_color` — цвет обводки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `stroke_width` — толщина обводки в пикселях.
        -   `type` — тип стиля. Для полигона используйте значение `polygon`.
    -   Для точки (`"type": "Point"`):
        
        -   `color` — цвет точки. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `geozone_color` — цвет заливки круга с центром в указанной точке. Доступные значения: `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`.
        -   `icon` — иконка для отображения точки. Используйте значение `circle`.
        -   `type` — тип стиля. Используйте значение `point`.
-   `distance` (обязательный параметр для типа геометрии `Point`) — радиус круга в метрах.
    

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences/5780cb86-5321-4240-8d28-1b32dbcd556f' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "name": "Новая скважина",
      "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [37.6173, 55.7558],
            [37.6173, 55.7658],
            [37.6273, 55.7658],
            [37.6273, 55.7558],
            [37.6173, 55.7558]
          ]
        ]
      },
      "style": {
        "color": "red",
        "stroke_color": "green",
        "stroke_width": 5,
        "type": "polygon"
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
>     "id": "5780cb86-5321-4240-8d28-1b32dbcd556f",
>     "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Новая скважина",
>     "geometry_type": "polygon",
>     "geometry": {
>         "type": "Polygon",
>         "coordinates": [
>             [
>                 [
>                     37.6173,
>                     55.7558
>                 ],
>                 [
>                     37.6173,
>                     55.7658
>                 ],
>                 [
>                     37.6273,
>                     55.7658
>                 ],
>                 [
>                     37.6273,
>                     55.7558
>                 ],
>                 [
>                     37.6173,
>                     55.7558
>                 ]
>             ]
>         ]
>     },
>     "style": {
>         "color": "red",
>         "stroke_color": "green",
>         "stroke_width": 5,
>         "type": "polygon"
>     },
>     "geofencing_enabled": true,
>     "external": false,
>     "created_at": "2026-11-24T12:20:05.406695Z",
>     "updated_at": "2026-11-24T12:21:48.09696Z"
> }
> ```

## Включение и отключение геофенсинга

Чтобы включить или отключить геофенсинг для геозоны, отправьте PATCH-запрос к [`/v1/geofences/{id}/geofencing`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geofences#tag/geofences/operation/setGeofencing), где `{id}` — идентификатор геозоны, и передайте в теле запроса обязательный параметр `geofencing_enabled` — `true` для включения или `false` для отключения геофенсинга. По умолчанию геофенсинг включён.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences/5780cb86-5321-4240-8d28-1b32dbcd556f/geofencing' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "geofencing_enabled": false
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "5780cb86-5321-4240-8d28-1b32dbcd556f",
>     "layer_id": "04531ac8-480d-40e0-b378-baccef4876ac",
>     "name": "Новая скважина",
>     "geometry_type": "polygon",
>     "geometry": {
>         "type": "Polygon",
>         "coordinates": [
>             [
>                 [
>                     37.6173,
>                     55.7558
>                 ],
>                 [
>                     37.6173,
>                     55.7658
>                 ],
>                 [
>                     37.6273,
>                     55.7658
>                 ],
>                 [
>                     37.6273,
>                     55.7558
>                 ],
>                 [
>                     37.6173,
>                     55.7558
>                 ]
>             ]
>         ]
>     },
>     "style": {
>         "color": "red",
>         "stroke_color": "green",
>         "stroke_width": 5,
>         "type": "polygon"
>     },
>     "geofencing_enabled": false,
>     "external": false,
>     "created_at": "2026-11-19T10:17:28.840109Z",
>     "updated_at": "2026-11-19T11:57:48.963875Z"
> }
> ```

## Удаление геослоя

> [!WARNING]
>
> **предупреждение**
>
> Все геозоны, которые принадлежат геослою, будут удалены. Восстановить геослой после удаления невозможно.

Чтобы удалить геослой, отправьте DELETE-запрос к [`/v1/geo-layers/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geolayers#tag/geo-layers/operation/deleteGeoLayer), где `{id}` — идентификатор геослоя.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/geo-layers/7c13838e-e040-4310-9576-213baeb33f09' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.

## Удаление геозоны

> [!WARNING]
>
> **предупреждение**
>
> Восстановить геозону после удаления невозможно.

Чтобы удалить геозону, отправьте DELETE-запрос к [`/v1/geofences/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/geofences#tag/geofences/operation/deleteGeofence), где `{id}` — идентификатор геозоны.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/geofences/5b389f5c-3480-450c-8c87-73d7e93b75dd' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
