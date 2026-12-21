# Обзор

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/overview

Публичный API помогает автоматизировать работу с 2ГИС ГеоПоток: Мониторинг.

## Основные возможности

С помощью Публичного API вы можете создавать, просматривать, изменять и удалять:

-   [пользователей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/users) мобильного приложения, а также отправлять им приглашения, блокировать и разблокировать их;
-   [справочники](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/directories) и [навыки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/skills);
-   [устройства](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/devices), а также привязывать их к агентам и отвязывать от них, смотреть историю привязок;
-   [геослои и геозоны](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/geofences), а также включать и выключать геофенсинг;
-   [шаблоны](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/templates) агентов, задач и объектов;
-   [агентов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/agents);
-   [объекты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/objects);
-   [задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/tasks), а также изменять их статус;
-   [смены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/shifts), а также управлять назначениями смены, добавлять и удалять агентов и задачи.

Также вы можете просматривать данные [мониторинга](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/monitoring): последние местоположения агентов и историю их перемещений.

Подробнее см. в [примерах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/users) и в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/token).

## Начало работы

### Получение токена доступа

Вы можете отправлять запросы к [`/v1/healthcheck`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/healthcheck#tag/health/operation/healthcheck) и [`/oauth/token`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/token#tag/oauth/operation/exchangeToken) без токена. Для работы с остальными endpoint-ами получите Bearer-токен доступа. Для получения токена нужно создать учётные данные (Client ID и Client Secret), так как запросы к API выполняются не от имени пользователя, а от имени организации.

1.  Чтобы активировать возможность создания учётных данных, обратитесь к менеджеру 2ГИС.
    
2.  Откройте веб-панель администратора 2ГИС ГеоПоток: Мониторинг.
    
    [Открыть 2ГИС ГеоПоток: Мониторинг](https://geoflow.2gis.ru/)
3.  Перейдите на вкладку **Компания → API**.
    
4.  Нажмите **Добавить учётные данные**.
    
5.  Укажите параметры учётных данных:
    
    -   **Название** (обязательный параметр).
    -   **Окончание действия**: дата и время, когда пара Client ID и Client Secret перестанет действовать. Доступ к ним закроется автоматически. Чтобы сделать срок действия неограниченным, оставьте поле пустым.
    
    ![Создание учётных данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/issuing-credentials.png)
    
6.  Нажмите **Добавить**.
    
7.  Чтобы скопировать значение Client Secret, нажмите **Скопировать**. Скопировать его повторно нельзя. При потере Client Secret создайте новые учётные данные.
    
    Пример учётных данных:
    
    ```bash
    {
       "client_id": "7e1*****2f1",
       "client_secret": "Rd5*****Lxc"
    }
    ```
    
8.  Чтобы выпустить токен доступа, отправьте POST-запрос к [`/oauth/token`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/token#tag/oauth/operation/exchangeToken):
    
    ```bash
    curl --request POST \
       --url 'https://geoflow.2gis.ru/api/public/oauth/token' \
       --header 'Content-Type: application/x-www-form-urlencoded' \
       --data 'grant_type=client_credentials' \
       --data 'client_id=<client_id>' \
       --data 'client_secret=<client_secret>'
    ```
    
    Где:
    
    -   `grant_type=client_credentials` — тип авторизации.
    -   `client_id` и `client_secret` — значения, полученные при создании учётных данных.

  

Передавайте полученный токен в заголовках запросов:

```http
Authorization: Bearer <token>
```

> [!WARNING]
>
> **предупреждение**
>
> Токен доступа имеет ограниченное время жизни. Срок действия в секундах возвращается в поле `expires_in` ответа при POST-запросе к `/oauth/token`. В настоящее время он составляет пять минут. После истечения срока или при ответе `401` на защищённый метод получите новый токен.

### Пример запроса

Например, чтобы получить список навыков, отправьте GET-запрос к `/v1/skills`:

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/skills?limit=3' \
   --header 'Authorization: Bearer <token>'
```

В запросе укажите `token` — значение токена доступа.

### Пример ответа

Ответы на запросы возвращаются в формате JSON.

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
>             "updated_at": "2026-08-20T10:11:43.641298Z"
>         }
>     ],
>     "cursor": {}
> }
> ```

Все методы, кроме [`/v1/monitoring/agents/last-locations`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/monitoring#tag/monitoring/operation/listAgentLastLocations) и [`/v1/monitoring/agents/{id}/timeline`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/monitoring#tag/monitoring/operation/getAgentTimeline), поддерживают пагинацию. Чтобы получить результаты следующей или предыдущей страницы, используйте параметр `cursor` в строке запроса.

## Управление учётными данными

![Работа с учётными данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/managing-credentials.png)

### Изменение учётных данных

Вы можете изменить название и срок действия пары Client ID и Client Secret. Изменить сами значения нельзя, поэтому при необходимости создайте новые учётные данные.

1.  Перейдите на вкладку **Компания → API**.
2.  В строке учётных данных нажмите значок ![Меню данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/menu-dots-horizontal.svg) и выберите **Изменить**.
3.  Внесите изменения.
4.  Нажмите **Сохранить**.

### Отзыв учётных данных

При отзыве учётных данных вы не сможете использовать их для получения токена доступа.

1.  Перейдите на вкладку **Компания → API**.
2.  В строке учётных данных нажмите значок ![Меню данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/menu-dots-horizontal.svg) и выберите **Отозвать**.
3.  Подтвердите отзыв учётных данных.

## Что дальше?

-   [Примеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/examples/users) работы Публичного API.
-   [Справочник API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/api/reference/token).
