# Пользователи

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/users

Подробнее о пользователях см. в разделе [Пользователи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/managing/users) Руководства администратора.

## Создание пользователя

Чтобы создать пользователя мобильного приложения со способом авторизации по логину, отправьте POST-запрос к [`/v1/users`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/createUser) и передайте в теле запроса следующие параметры:

-   `first_name` (обязательный параметр) — имя пользователя.
    
-   `second_name` — отчество пользователя.
    
-   `last_name` (обязательный параметр) — фамилия пользователя.
    
-   `username` (обязательный параметр) — логин пользователя.
    
-   `role` — роль пользователя. Если параметр не указан, создаётся пользователь с ролью **Сотрудник** (`user`). Доступные [роли](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/overview#role-model) и их соответствие названиям в веб-панели администратора:
    
    -   `admin` — Администратор компании,
    -   `dispatcher` — Диспетчер,
    -   `agent_group_admin` — Руководитель группы агентов,
    -   `user` — Сотрудник.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/users' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "first_name": "Иван",
      "second_name": "Сергеевич",
      "last_name": "Петров",
      "username": "ivanpetrov"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "590cef82-d71f-48a1-8f81-3118db444b92",
>     "username": "ivanpetrov",
>     "first_name": "Иван",
>     "last_name": "Петров",
>     "second_name": "Сергеевич",
>     "roles": [
>         "user"
>     ],
>     "status": "pending"
> }
> ```

Статус пользователя перейдёт в `active` после первого входа в мобильное приложение. Передайте пользователю логин и временный пароль для первого входа. При следующем входе он сможет задать постоянный пароль.

## Приглашение пользователя

Чтобы отправить пользователю приглашение в мобильное приложение со временным паролем для входа, отправьте POST-запрос к [`/v1/users/invite/by-login`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/inviteUserByLogin) и передайте в теле запроса обязательный параметр `username` — логин пользователя.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/users/invite/by-login' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "username": "ivanpetrov"
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "590cef82-d71f-48a1-8f81-3118db444b92",
>     "username": "ivanpetrov",
>     "temporary_password": "OY!iA25Q#CP8R6Mv",
>     "status": "pending"
> }
> ```

Статус пользователя перейдёт в `active` после регистрации.

## Получение списка пользователей

Вы можете получить список пользователей с данными о них: ID, логином, ролью, статусом учётной записи и другими данными, если они были указаны (например, имя, фамилия, отчество, телефон и т. д.).

Чтобы получить список пользователей, отправьте GET-запрос к [`/v1/users`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/listUsers) с параметром `limit` — максимальным количеством пользователей в ответе от 1 до 500.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/users?limit=3' \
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
>             "id": "0d359647-af89-43f6-9721-a18e24a726c5",
>             "username": "ivanov",
>             "first_name": "Иван",
>             "last_name": "Иванов",
>             "roles": [
>                 "super_admin"
>             ],
>             "status": "active"
>         },
>         {
>             "id": "a62cc015-a4a4-405f-a972-3754e436474e",
>             "username": "petrov",
>             "first_name": "Пётр",
>             "last_name": "Петров",
>             "roles": [
>                 "user"
>             ],
>             "status": "active"
>         },
>         {
>             "id": "a2e633f5-a6be-4895-8386-b560669f8918",
>             "username": "ivanpetrov",
>             "first_name": "Иван",
>             "last_name": "Петров",
>             "second_name": "Сергеевич",
>             "phone": "+7 (999) 999-99-99",
>             "roles": [
>                 "user"
>             ],
>             "status": "active"
>         }
>     ],
>     "cursor": {}
> }
> ```

Соответствие ролей в ответе названиям [ролей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/overview#role-model) в веб-панели администратора:

-   `super_admin` — Главный администратор,
-   `admin` — Администратор компании,
-   `dispatcher` — Диспетчер,
-   `agent_group_admin` — Руководитель группы агентов,
-   `user` — Сотрудник.

## Получение пользователя по ID

Вы можете получить данные пользователя по его идентификатору: логин, роль, статус учётной записи и другие данные, если они были указаны (например, имя, фамилия, отчество, телефон и т. д.).

Чтобы получить данные пользователя, отправьте GET-запрос к [`/v1/users/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/getUser), где `{id}` — идентификатор пользователя.

**Пример запроса:**

```bash
curl --request GET \
   --url 'https://geoflow.2gis.ru/api/public/v1/users/590cef82-d71f-48a1-8f81-3118db444b92' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "590cef82-d71f-48a1-8f81-3118db444b92",
>     "username": "ivanpetrov",
>     "first_name": "Иван",
>     "last_name": "Петров",
>     "second_name": "Сергеевич",
>     "roles": [
>         "user"
>     ],
>     "status": "active"
> }
> ```

Соответствие ролей в ответе названиям [ролей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/overview#role-model) в веб-панели администратора:

-   `super_admin` — Главный администратор,
-   `admin` — Администратор компании,
-   `dispatcher` — Диспетчер,
-   `agent_group_admin` — Руководитель группы агентов,
-   `user` — Сотрудник.

## Изменение пользователя

Чтобы изменить пользователя, отправьте PATCH-запрос к [`/v1/users/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/updateUser), где `{id}` — идентификатор пользователя, и передайте в теле запроса параметры, которые нужно изменить. Вы можете изменить только следующие параметры:

-   `first_name` — имя пользователя. Недоступно, если способ авторизации пользователя — почта.
    
-   `second_name` — отчество пользователя. Недоступно, если способ авторизации пользователя — почта.
    
-   `last_name` — фамилия пользователя. Недоступно, если способ авторизации пользователя — почта.
    
-   `phone_number` — номер телефона пользователя.
    
-   `roles` — массив ролей пользователя. Доступные [роли](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/administrator/overview#role-model) и их соответствие названиям в веб-панели администратора:
    
    -   `admin` — Администратор компании,
    -   `dispatcher` — Диспетчер,
    -   `agent_group_admin` — Руководитель группы агентов,
    -   `user` — Сотрудник.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/users/ca227b79-df88-481e-b43f-ba46d02d1b99' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "first_name": "Пётр",
      "last_name": "Иванов",
      "roles": [ "dispatcher" ]
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "ca227b79-df88-481e-b43f-ba46d02d1b99",
>     "username": "petrovivan",
>     "first_name": "Пётр",
>     "last_name": "Иванов",
>     "second_name": "Сергеевич",
>     "roles": [
>         "dispatcher"
>     ],
>     "status": "pending"
> }
> ```

## Блокировка и разблокировка пользователя

> [!WARNING]
>
> **предупреждение**
>
> При блокировке пользователь не сможет входить в систему (веб-панель или мобильное приложение) и будет исключён из маршрутных планов и задач. Данные пользователя сохранятся, и вы сможете разблокировать его позже.

Чтобы заблокировать или разблокировать пользователя, отправьте PATCH-запрос к [`/v1/users/{id}/enabled`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/setUserEnabled), где `{id}` — идентификатор пользователя, и передайте в теле запроса обязательный параметр `enabled`: `false` для блокировки или `true` для разблокировки пользователя.

**Пример запроса:**

```bash
curl --request PATCH \
   --url 'https://geoflow.2gis.ru/api/public/v1/users/97bbc31c-3762-4fc8-87eb-f2a67ba45ec4/enabled' \
   --header 'Authorization: Bearer <token>' \
   --header 'Content-Type: application/json' \
   --data '{
      "enabled": true
   }'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "id": "97bbc31c-3762-4fc8-87eb-f2a67ba45ec4",
>     "username": "petrov",
>     "first_name": "Иван",
>     "last_name": "Петров",
>     "roles": [
>         "user"
>     ],
>     "status": "active"
> }
> ```

## Сброс пароля пользователя

Чтобы сбросить пароль пользователя, отправьте POST-запрос к [`/v1/users/{id}/password-reset`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/resetUserPassword), где `{id}` — идентификатор пользователя.

Если способ авторизации — почта, пользователю будет отправлено письмо со ссылкой для сброса пароля, и в ответе вернётся `"initiated_via_email": true`. Если способ авторизации — логин, в ответе вернётся новый временный пароль в поле `"temporary_password"`. При следующем входе пользователь сможет задать новый постоянный пароль.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://geoflow.2gis.ru/api/public/v1/users/97bbc31c-3762-4fc8-87eb-f2a67ba45ec4/password-reset' \
   --header 'Authorization: Bearer <token>'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "temporary_password": "TQ7GUct6<li(bv50",
>     "initiated_via_email": false
> }
> ```

## Удаление пользователя

> [!WARNING]
>
> **предупреждение**
>
> Пользователь будет исключён из маршрутных планов и задач. Восстановить пользователя после удаления невозможно.

Чтобы удалить пользователя, отправьте DELETE-запрос к [`/v1/users/{id}`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/reference/users#tag/users/operation/deleteUser), где `{id}` — идентификатор пользователя.

Если пользователь выбран в качестве источника данных о местоположении для агента, [выберите другой источник данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/agents#updating-agent) или [удалите агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/logistics/api/examples/agents#deleting-agent). Если пользователь является последним пользователем с ролью **Главный администратор** (`super_admin`), его нельзя удалить.

**Пример запроса:**

```bash
curl --request DELETE \
   --url 'https://geoflow.2gis.ru/api/public/v1/users/694cbb82-00e6-4da7-af1e-971c63f93c36' \
   --header 'Authorization: Bearer <token>'
```

При успешном удалении вернётся ответ со статусом `204 No Content`.
