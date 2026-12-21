# Навыки

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/skills

**Навыки** определяют, какие задачи может выполнять агент. Назначить задачу агенту в маршрутном плане можно, если он обладает всеми навыками, которые требуются для её выполнения. Подробнее о навыках см. в разделе [Навыки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/skills) Руководства администратора.

## Создание навыка

Чтобы создать навык, отправьте POST-запрос к [`/v1/skills`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/skills#tag/skills/operation/createSkill) и передайте в теле запроса следующие параметры:

-   `name` (обязательный параметр) — название навыка.
-   `description` — описание навыка.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/skills' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Навык доставки",
     "description": "Доставка хрупких товаров"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "f05183ea-cdfb-4b3c-8982-5e6112eab2b6",
>     "name": "Навык доставки",
>     "description": "Доставка хрупких товаров",
>     "created_at": "2026-11-19T12:55:33.976707Z",
>     "updated_at": "2026-11-19T12:55:33.976707Z"
> }
> ```

## Получение списка навыков

Вы можете получить список навыков с данными о них: ID, названием, описанием, датой и временем создания и обновления.

Чтобы получить список навыков, отправьте GET-запрос к [`/v1/skills`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/skills#tag/skills/operation/listSkills) с параметром `limit` — максимальным количеством навыков в ответе от 1 до 100.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/skills?limit=3' \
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
>             "id": "374af95f-4370-4091-8ea7-dcdc3542f296",
>             "name": "Доставка хрупких товаров",
>             "created_at": "2026-08-20T08:13:11.10992Z",
>             "updated_at": "2026-08-20T08:13:11.10992Z"
>         },
>         {
>             "id": "46a71b6b-e124-475f-b63e-0ff8f3f0506a",
>             "name": "Проезд по пропускам",
>             "created_at": "2026-08-20T10:11:39.051787Z",
>             "updated_at": "2026-08-20T10:11:39.051787Z"
>         },
>         {
>             "id": "8c80a174-8b51-4e39-89c2-f4038739c064",
>             "name": "Доставка документов",
>             "created_at": "2026-08-20T10:11:43.641298Z",
>             "updated_at": "2026-08-20T10:11:43.641298Z",
>             "description": "Доставка документов в пределах города"
>         }
>     ],
>     "cursor": {}
> }
> ```

## Получение навыка по ID

Вы можете получить данные навыка по его идентификатору: название, описание, дату и время создания и обновления.

Чтобы получить данные навыка, отправьте GET-запрос к [`/v1/skills/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/skills#tag/skills/operation/getSkill), где `{id}` — идентификатор навыка.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/skills/f05183ea-cdfb-4b3c-8982-5e6112eab2b6' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "f05183ea-cdfb-4b3c-8982-5e6112eab2b6",
>     "name": "Навык доставки",
>     "description": "Доставка хрупких товаров",
>     "created_at": "2026-11-19T12:55:33.976707Z",
>     "updated_at": "2026-11-19T12:55:33.976707Z"
> }
> ```

## Изменение навыка

> [!WARNING]
>
> **предупреждение**
>
> Навык полностью заменяется. Если вы не указали в теле запроса параметр, он удалится.

Чтобы изменить навык, отправьте PUT-запрос к [`/v1/skills/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/skills#tag/skills/operation/updateSkill), где `{id}` — идентификатор навыка, и передайте в теле запроса новые значения параметров:

-   `name` (обязательный параметр) — название навыка.
-   `description` — описание навыка.

**Пример запроса:**

```bash
curl --request PUT \
   --url 'https://geoflow.2gis.ru/api/public/v1/skills/f05183ea-cdfb-4b3c-8982-5e6112eab2b6' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
     "name": "Навык доставки",
     "description": "Доставка хрупких товаров и документов"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "f05183ea-cdfb-4b3c-8982-5e6112eab2b6",
>     "name": "Навык доставки",
>     "description": "Доставка хрупких товаров и документов",
>     "created_at": "2026-11-19T12:55:33.976707Z",
>     "updated_at": "2026-11-19T12:59:39.730352Z"
> }
> ```

## Удаление навыка

> [!WARNING]
>
> **предупреждение**
>
> Навык будет удалён из всех задач и агентов, для которых был указан. Восстановить навык после удаления невозможно.

Чтобы удалить навык, отправьте DELETE-запрос к [`/v1/skills/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/skills#tag/skills/operation/deleteSkill), где `{id}` — идентификатор навыка.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/skills/f05183ea-cdfb-4b3c-8982-5e6112eab2b6' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
