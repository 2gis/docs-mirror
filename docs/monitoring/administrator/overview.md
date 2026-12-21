# Обзор веб-панели администратора

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/overview

В веб-панели администратора 2ГИС ГеоПоток: Мониторинг пользователи могут управлять агентами (сотрудниками и транспортом), планировать рабочие смены, отслеживать местоположение агентов в режиме реального времени и просматривать историю их перемещений.

![Веб-панель администратора](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/monitoring-agents-744.png)

Вы можете управлять доступом к веб-панели с помощью [ролей пользователей](#role-model).

## Интерфейс веб-панели

Работайте со следующими вкладками в веб-панели администратора в зависимости от вашей роли:

-   **Мониторинг**: для просмотра:
    
    -   информации о текущей смене в режиме реального времени и прошедших сменах;
    -   информации об агентах: их эффективности, местоположении, истории перемещений и статусе;
    -   геозон и объектов инфраструктуры на карте.
-   **Отчёты**: для просмотра отчётов о работе агентов.
    
-   **Смены**: для планирования рабочих смен и добавления в них задач и агентов.
    
-   **Задачи**: для работы с задачами, которые выполняют агенты.
    
-   **Проекты**: для работы с проектами, которые объединяют задачи по цели.
    
-   **Управление**: для работы с пользователями, справочниками, геослоями и геозонами, навыками, шаблонами, объектами, агентами, группами агентов и устройствами.
    
-   **Уведомления**: для просмотра уведомлений о событиях.
    

Все пользователи веб-панели могут управлять настройками [стиля карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/styles).

## Роли пользователей

-   **Сотрудник** — имеет доступ только к [мобильному приложению](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/operator/start) для выполнения задач.
-   **Руководитель группы агентов** — имеет доступ к информации об агентах из своих групп.
-   **Диспетчер** — имеет доступ к информации обо всех группах агентов и данным мониторинга, может управлять навыками, группами агентов, отчётами, задачами, проектами и сменами.
-   **Администратор компании** — имеет полный доступ к системе, кроме настроек компании.
-   **Главный администратор** — выполняет те же функции, что и администратор компании, но может быть только один в компании. Роль главного администратора присваивается пользователю, который создал компанию.

|  | Руководитель группы агентов | Диспетчер | Администратор компании | Главный администратор |
| --- | --- | --- | --- | --- |
| **Управление  <br>[пользователями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/users)** | ✗ | ✗  <br>(только просмотр) | ✓  <br>(кроме роли  <br>**Администратор компании**) | ✓ |
| **Управление  <br>[справочниками](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/directories)** | ✗  <br>(только просмотр) | ✗  <br>(только просмотр) | ✓ | ✓ |
| **Управление  <br>[геослоями и геозонами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/geofences)** | ✗ | ✗  <br>(только просмотр) | ✓ | ✓ |
| **Управление  <br>[навыками](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/skills)** | ✗  <br>(только просмотр) | ✓ | ✓ | ✓ |
| **Управление  <br>[шаблонами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates)** | ✗  <br>(только просмотр) | ✗  <br>(только просмотр) | ✓ | ✓ |
| **Управление  <br>[объектами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/objects)** | ✗  <br>(только просмотр) | ✗  <br>(только просмотр) | ✓ | ✓ |
| **Управление  <br>[агентами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/agents)** | ✗  <br>(только просмотр  <br>агентов из своих групп) | ✗  <br>(только просмотр) | ✓ | ✓ |
| **Управление  <br>[группами агентов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/groups)** | ✗  <br>(только просмотр  <br>своих групп) | ✓ | ✓ | ✓ |
| **Управление  <br>[устройствами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/devices)** | ✗ | ✗  <br>(только просмотр) | ✓ | ✓ |
| **Управление  <br>[отчётами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/reports)** | ✗  <br>(только просмотр отчётов  <br>своих групп) | ✓ | ✓ | ✓ |
| **Управление  <br>[задачами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/tasks)** | ✗  <br>(только просмотр задач  <br>своих групп) | ✓ | ✓ | ✓ |
| **Управление  <br>[проектами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/projects)** | ✗  <br>(только просмотр проектов  <br>своих групп) | ✓ | ✓ | ✓ |
| **Планирование  <br>[смен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/shifts)** | ✗  <br>(только просмотр) | ✓ | ✓ | ✓ |
| **Просмотр  <br>данных  <br>[мониторинга](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/monitoring)** | ✓  <br>(только  <br>своих групп) | ✓ | ✓ | ✓ |
| **Просмотр  <br>[уведомлений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/notifications)** | ✓ | ✓ | ✓ | ✓ |
| **Управление  <br>[стилем карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/styles)** | ✓ | ✓ | ✓ | ✓ |
| **Управление  <br>настройками  <br>компании** | ✗ | ✗ | ✗ | ✓ |
