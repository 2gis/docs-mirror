# Планировщик задач

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/overview

В Планировщике задач пользователи могут создавать проекты для различных территорий и добавлять в них задачи (запланированные маршруты). Создавать маршруты можно разными способами: рисовать полигоны, выделять дороги или отмечать точки на интерактивной карте, а также загружать собственные полигоны. Пользователи могут назначать задачи водителям и просматривать статистику выполнения.

Для управления доступом к Планировщику задач используются [роли пользователей](#role-model).

## Роли пользователей

-   **Водитель** — имеет доступ только к [мобильному приложению](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/driver/start) для выполнения задач.
-   **Менеджер** — может просматривать, создавать и редактировать [проекты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/projects), [задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks) и [водителей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/drivers), но только в [территориях](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/territories), к которым у него есть доступ.
-   **Администратор** — может просматривать, создавать и редактировать всех пользователей (в том числе [водителей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/drivers)), все [территории](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/territories), [проекты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/projects) и [задачи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks).
-   **Владелец** — выполняет те же функции, что администратор, но может быть только один в организации. Чтобы назначить роль владельца пользователю или передать её другому сотруднику, обратитесь к менеджеру 2ГИС.

## Интерфейс Планировщика задач

Работайте со следующими вкладками в Планировщике задач в зависимости от вашей роли:

-   **Задачи** (доступна пользователям с ролью **Владелец**, **Администратор** и **Менеджер**): для создания и управления [территориями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/territories), [проектами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/projects) и [задачами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks).
-   **Водители** (доступна пользователям с ролью **Владелец**, **Администратор** и **Менеджер**): для просмотра данных о [водителях](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/drivers) и статистике их работы.
-   **Пользователи** (доступна пользователям с ролью **Владелец** и **Администратор**): для управления доступом [пользователей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/users) к Планировщику задач.

Все пользователи Планировщика задач могут управлять настройками [стиля карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/styles).

## Начало работы

Выполните подготовительные шаги в зависимости от вашей роли в Планировщике задач.

#### Владелец

В роли владельца добавьте администраторов в Планировщик задач:

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=citylens)
2.  [Отправьте администраторам приглашения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/users#adding-user) в организацию через Менеджер Платформы. При отправке приглашения укажите роль **Администратор**.
    
3.  Откройте Планировщик задач.
    
4.  [Загрузите администраторов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/users#importing-users) из Менеджера Платформы в Планировщик задач.
    
5.  [Назначьте им роль **Администратор**](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/users#changing-role).
    

#### Администратор

В роли администратора добавьте менеджеров и водителей в Планировщик задач:

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=citylens)
2.  [Отправьте менеджерам и водителям приглашения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/users#adding-user) в организацию через Менеджер Платформы. При отправке приглашения укажите роль **Пользователь**.
    
3.  Откройте Планировщик задач.
    
4.  [Загрузите менеджеров и водителей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/users#importing-users) из Менеджера Платформы в Планировщик задач.
    
5.  [Назначьте им роли **Менеджер** и **Водитель**](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/users#changing-role).
    
6.  [Создайте территорию](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/territories#creating-a-territory).
    
7.  [Добавьте доступ к территориям](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/users#changing-access) менеджерам.
    

#### Менеджер

В роли менеджера начните работу с задачами и водителями:

1.  Откройте Планировщик задач.
2.  [Создайте проект в рамках территории](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/projects#creating-project).
3.  [Создайте задачу в рамках проекта и назначьте её водителю](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks#creating-task).
4.  Дождитесь, пока водитель возьмёт задачу в работу в мобильном приложении.
5.  Когда водитель закончит маршрут, проверьте выполнение и [завершите задачу](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks#completing-task). Вы можете завершить задачу, даже если прогресс её выполнения меньше 100%.

## Загрузка данных в 2ГИС Про

После завершения задачи её данные автоматически загружаются в [2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/pro/overview). Задача считается завершённой при одном из условий:

-   Водитель завершил задачу не менее чем на 90% и отправил записанные данные.
-   Администратор [отметил задачу как завершённую](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks#completing-task) в Планировщике задач.

Вы можете сравнить план задач с фактическими данными с помощью следующих наборов данных 2ГИС Про:

-   [Задачи (План)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/pro/tasks-planned) с деталями задач и траекториями запланированных маршрутов.
-   [Объезды (Факт)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/pro/tasks-actual) с траекториями фактических маршрутов водителей по задачам.
