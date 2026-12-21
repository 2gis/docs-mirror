# Релизы 2ГИС Ситискан

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/releases

Чтобы установить 2ГИС Ситискан версии 2.0.0 и выше, установите [утилиту 2GIS CLI версии 3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/releases#v3) и следуйте [инструкциям по обновлению](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/update).

## 2.3.0

Дата релиза: 2026-06-10

### Зависимости

Перед обновлением 2ГИС Ситискан до версии 2.3.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | 3 |
| Базовые сервисы | 2.1.0 |
| API-платформа | 2.47.0 |
| 2ГИС Про | 2.1.0 |

Подробнее см. в разделе [Обновление 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/update).

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | Добавлена возможность [загружать точки из файла](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks#uploading-points) для создания маршрута в Планировщике задач. |
| CityLens Routes UI | <br><br>-   Добавлен параметр `progressDeadlineSeconds` для задания максимального времени на развёртывание сервиса в Kubernetes. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.3.0/charts/citylens-routes-ui/values.yaml).<br>-   В Планировщике задач добавлена возможность [исключать сегменты дорог](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks#roads) из маршрута.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | Добавлена ролевая модель для [управления доступом сотрудников](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/overview#role-model) к Планировщику задач:<br><br>-   Добавлены обязательные параметры `routes.endpointInternalApiKey.users` и `routes.adminCredentials.cookieSigningKey`.<br>-   Удалены параметры `routes.api.openApi` и `routes.realtimeDataApi.openApi`.<br>-   После обновления сервиса выполните миграцию существующих пользователей на новую ролевую модель: см. инструкцию [После установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#after-installing).<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.3.0/charts/citylens/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |
| CityLens Routes UI | Добавлен обязательный параметр `env.CATALOG_API_KEY` для указания API-ключа для работы с Catalog APIs. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.3.0/charts/citylens-routes-ui/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-ui). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | В Планировщике задач:<br><br>-   Теперь при редактировании задачи перестраивается маршрут при изменении фильтров для исключения дорог.<br>-   Исправлены ошибки получения статистики по объездам.<br>-   Исправлены ошибки в работе сервиса Hangfire: теперь создаются разовые CronJob-ы.<br>-   Теперь подложки карты привязываются к компании, а не к пользователю.<br>-   Улучшена обработка объездов в режиме реального времени.<br>-   Изменены коды системных ошибок.<br>-   Добавлена сортировка задач по статусу в списке на вкладке **Задачи**.<br>-   Теперь пользователю выдаётся доступ ко всем проектам территории, к которой у него есть доступ.<br>-   Добавлена возможность редактировать территории и проекты водителей.<br><br> |
| CityLens Routes UI | В Планировщике задач:<br><br>-   Добавлена сортировка водителей в списке по времени последней активности на вкладке **Водители**.<br>-   Исправлено отображение прогресса по задачам на странице проекта.<br>-   Добавлено перенаправление пользователей без компании в Менеджер Платформы.<br>-   Исправлено отображение данных в тултипе при наведении на полигон.<br>-   Добавлены переводы для ошибок в интерфейсе.<br>-   Исправлены ошибки в расчёте маршрута при изменении задачи.<br>-   Теперь при выборе дорог при создании задачи не выбираются туристические маршруты.<br><br> |

## 2.2.0

Дата релиза: 2025-12-05

### Зависимости

Перед обновлением 2ГИС Ситискан до версии 2.2.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | 3 |
| Базовые сервисы | 2.1.0 |
| API-платформа | 2.47.0 |
| 2ГИС Про | 2.1.0 |

Подробнее см. в разделе [Обновление 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/update).

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | Добавлена возможность [строить маршруты по точкам на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/citylens/administrator/planner/tasks#creating-task) в Планировщике задач. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | Добавлены обязательные параметры для доступа к Планировщику задач и внутренним сервисам:<br><br>-   `routes.adminCredentials.password`,<br>-   `routes.adminCredentials.username`,<br>-   `routes.endpointInternalApiKey.dataScience`,<br>-   `routes.endpointInternalApiKey.companies`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.2.0/charts/citylens/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |

## 2.1.0

Дата релиза: 2025-10-16

### Зависимости

Перед обновлением 2ГИС Ситискан до версии 2.1.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | 3 |
| Базовые сервисы | 2.0.0 |
| API-платформа | 2.44.0 |
| 2ГИС Про | 2.1.0 |

Подробнее см. в разделе [Обновление 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/update).

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | <br><br>-   Добавлена возможность логировать SQL-запросы: см. параметры `routes.api.logging.extendedSqlLogging`, `routes.worker.logging.extendedSqlLogging`, `routes.realtimeDataApi.logging.extendedSqlLogging`.<br>-   Добавлена возможность просматривать информацию о маршруте и точку последней активности водителя на карте в Планировщике задач.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.1.0/charts/citylens/values.yaml). |
| CityLens Routes UI | Добавлена переменная окружения `env.METRICS_API_URL`, которая определяет адрес сервиса для сбора метрик: см. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.1.0/charts/citylens-routes-ui/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| CityLens API и CityLens Routes API | <br><br>-   Параметр `routes.api.logging.extended` для логирования REST-запросов переименован в `routes.api.logging.extendedRestLogging`.<br>-   Вынесены в отдельный блок `routes.postgres` все настройки для подключения к базам данных:<br>    -   Группа параметров `routes.postgres` перемещена в `routes.postgres.api`.<br>    -   Группа параметров `routes.hangfire.postgres` перемещена в `routes.postgres.hangfire`.<br>    -   Группа параметров `routes.realtimeDataApi.postgres` перемещена в `routes.postgres.realtimeDataApi`.<br>    -   Параметры `routes.postgres.maxPoolSize` и `routes.postgres.pooling` для настройки пула соединений с PostgreSQL объединены в группу `routes.postgres.api.poolSize`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.1.0/charts/citylens/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |
| CityLens Routes UI | Добавлена обязательная переменная окружения `env.MAPGL_DEFAULT_CENTER`, которая определяет координаты центра карты по умолчанию: см. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Citylens-2.1.0/charts/citylens-routes-ui/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-ui). |

## 2.0.0

Дата релиза: 2025-09-30

### Зависимости

Перед обновлением 2ГИС Ситискан до версии 2.0.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | 3 |
| Базовые сервисы | 2.0.0 |
| API-платформа | 2.44.0 |
| 2ГИС Про | 2.0.0 |

Подробнее см. в разделе [Обновление 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/update).

## Предыдущие релизы

Информацию о релизах предыдущих версий можно найти в [архиве](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/previous-releases).
