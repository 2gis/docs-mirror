# Релизы 2ГИС Про

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases/pro-releases

Чтобы установить 2ГИС Про версии 2.0.0 и выше, установите [утилиту 2GIS CLI версии 3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases/dgcli-releases#v3) и следуйте [инструкциям по обновлению](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

## 2.6.1

Дата релиза: 2026-10-12

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.6.1 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.11.1](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2111) |
| API-платформа | [2.59.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2590) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Исправленные ошибки и улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | Исправлена ошибка, возникавшая при синхронизации фильтров с 2ГИС Ситискан. |

## 2.6.0

Дата релиза: 2026-10-07

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.6.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.11.1](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2111) |
| API-платформа | [2.59.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2590) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | В параметре `api.settings.corsOrigins` больше не поддерживается значение `*`. Если CORS настроен в Ingress или прокси, убедитесь, что `cors-allow-credentials` включён, а `cors-allow-origin` передаёт источник запроса. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.6.0/charts/pro-api/values.yaml). |
| Pro UI | Удалён параметр `ui.immersiveModels`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.6.0/charts/pro-ui/values.yaml). |

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | Добавлены параметры:<br><br>-   `tasks.settings.features.assetChangesNotification.enabled` — включает уведомления об изменениях наборов данных через webhook.<br>-   `pagerenderer.settings.maxParallelRenders` — максимальное количество одновременных рендеров в одном поде.<br>-   `pagerenderer.settings.renderMemoryBudgetMb` — объём памяти для одного рендера. Новый рендер запускается, только если такой объём памяти доступен.<br>-   `pagerenderer.settings.memorySafetyFactor` — доля лимита памяти пода, которую могут занимать рендеры.<br>-   `pagerenderer.settings.memoryAdmissionTimeoutSeconds` — время ожидания свободной памяти. Если за это время память не освободится, рендер будет отклонён.<br>-   `pagerenderer.settings.releaseWebGlAfterMapScreen` — освобождать ли ресурсы WebGL после снимка экрана карты. Текстуры карты остаются в памяти до завершения рендера.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.6.0/charts/pro-api/values.yaml). |

Полный список продуктовых изменений см. в разделе [Релизы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/releases) с июля по август 2026 г.

## 2.5.0

Дата релиза: 2026-07-27

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.5.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.8.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#280) |
| API-платформа | [2.55.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2550) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | Теперь, если используется синхронизация фильтров с 2ГИС Ситискан, токену, указанному в параметре `pro.key` [конфигурации CityLens API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api), должно быть выдано разрешение `edit` на тип ресурса `asset`. |

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | Добавлены параметры `permissions.settings.auth.enabled` и `authProvider.enabled`, позволяющие включать или отключать аутентификацию для Permissions API и использование поставщика аутентификации соответственно. Оба параметра должны быть заданы согласованно: либо оба со значением `true`, либо оба со значением `false`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.5.0/charts/pro-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |

Полный список продуктовых изменений см. в разделе [Релизы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/releases) c мая по июль 2026 г.

## 2.4.0

Дата релиза: 2026-06-08

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.4.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.1.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#210) |
| API-платформа | [2.47.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2470) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | В блоке настроек `permissions.settings` переименованы параметры:<br><br>-   `default_permissions` в `defaultPermissions`,<br>-   `defaultPermissions.open_pro_ui` в `defaultPermissions.openProUi`,<br>-   `defaultPermissions.add_user_assets` в `defaultPermissions.addUserAssets`,<br>-   `defaultPermissions.addUserAssets.file_size` в `defaultPermissions.addUserAssets.fileSize`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.4.0/charts/pro-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Добавлен блок параметров `permissions.headlessService` для управления аннотациями и метками headless-сервиса Kubernetes.<br>-   Добавлен параметр `permissions.defaultPermissions.newUserExpirationDays`, позволяющий указать количество дней после регистрации, в течение которых у нового пользователя будет доступ.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.4.0/charts/pro-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |

Полный список продуктовых изменений см. в разделе [Релизы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/releases) c февраля по апрель 2026 г.

## 2.3.0

Дата релиза: 2026-02-27

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.3.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.1.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#210) |
| API-платформа | [2.47.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2470) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Удалён блок настроек `tasks.settings.admin`.<br>-   Добавлены параметры для настройки доступа к Permissions UI и Tasks Admin UI:<br>    -   `tasks.settings.auth.enabled`,<br>    -   `tasks.settings.auth.apiKey`,<br>    -   `tasks.settings.auth.adminRequiredRoles`.<br>-   Добавлена возможность настроить внешнего поставщика аутентификации для Permissions UI с помощью блока параметров `authProvider`.<br>-   Удалён параметр `tasks.settings.features.removeExpiredSmbDashboards`.<br>-   Удалён параметр `pagerenderer.settings.auth.apiKey`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.3.0/charts/pro-api/values.yaml). |

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Обновлена структура конфигурационного файла:<br>    <br>    -   Добавлен параметр `permissions.settings.auth.uiRequiredRoles`, позволяющий указывать роли, необходимые для доступа к Permissions UI.<br>    -   Добавлен блок параметров `authProvider` для настройки поставщика аутентификации для Permissions UI.<br>    -   Добавлена поддержка значения `Plaintext` для параметра `kafka.securityProtocol`.<br>    <br>    См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.3.0/charts/pro-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api).<br>-   Добавлены наборы данных:<br>    -   [Динамика организаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/dynamics),<br>    -   [Территориальное деление](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/territorial).<br><br> |
| Pro UI | <br><br>-   Добавлена возможность рассчитывать удельные показатели (отношение двух значений атрибутов) при агрегации данных.<br>-   Улучшен процесс выдачи доступа к дашборду:<br>    -   Теперь можно выдавать ограниченный по времени доступ к дашборду.<br>    -   В окне выдачи доступа к дашборду добавлен блок **Ограничить территорию**, в котором можно настроить фильтры по территориям.<br>    -   Удалена кнопка **Поделиться дашбордом** из карточки дашборда на вкладке **Дашборды**. Теперь настроить доступ к дашборду можно только в самом дашборде.<br>-   Теперь можно выбирать пользовательские цвета для раскраски диапазонов в настройках визуализации.<br>-   Добавлена возможность использовать сквозные атрибуты из разных наборов данных при фильтрации данных на сцене через виджеты.<br><br> |

### Исправленные ошибки и улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | Приведено к единообразию отображение системных наборов данных по умолчанию. |
| Pro UI | <br><br>-   Исправлено неверное отображение чисел в тултипах.<br>-   Исправлена ошибка, из-за которой не сохранялось состояние слоёв в легенде дашборда для пользователей с правами редактирования.<br>-   При использовании способа визуализации **Здания** и отдалении карты отключено отображение атрибутов в тултипах.<br><br> |

## 2.2.0

Дата релиза: 2025-12-10

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.2.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.1.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#210) |
| API-платформа | [2.47.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2470) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Добавлены параметры настройки PDB (Pod Disruption Budget) для управления количеством доступных подов при обновлениях или перезапусках: см. блоки параметров `api.pdb`, `tasks.pdb` и `permissions.pdb`.<br>-   Добавлены параметры `permissions.settings.httpPort` и `permissions.settings.grpcPort`, позволяющие задавать порты для взаимодействия сервиса с REST API и gRPC API.<br>-   Прекращена поддержка логирования в PostgreSQL: параметры `api.settings.logging.targets` и `tasks.settings.logging.targets` удалены.<br>-   Удалён параметр `permissions.settings.default_permissions.analytics`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.2.0/charts/pro-api/values.yaml). |
| Pro UI | <br><br>-   Добавлены параметры настройки PDB (Pod Disruption Budget) для управления количеством доступных подов при обновлениях или перезапусках:<br>    -   `pdb.enabled`,<br>    -   `pdb.minAvailable`,<br>    -   `pdb.maxUnavailable`.<br>-   В пользовательский интерфейс добавлено уведомление о скором окончании срока действия тарифа.<br>-   При использовании нескольких цветов в форме настройки виджета цвет отображается рядом с его индексом.<br>-   Добавлена возможность группировать данные по дате в форме настройки виджетов.<br>-   Тип форматирования числа для атрибута группировки в виджетах с диаграммами теперь применяется и для легенды диаграммы.<br>-   Добавлено предупреждение о сбросе заданных вручную цветов при смене типа диаграммы.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.2.0/charts/pro-ui/values.yaml). |

### Исправленные ошибки и улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro UI | <br><br>-   Теперь при экспорте данных в виде отчёта поддерживается выбранный в системе язык.<br>-   Уведомление об обновлении дашборда при совместном доступе больше не отображается повторно при отсутствии новых изменений.<br>-   Исправлено некорректное поведение диаграмм при клике на них и изменении их цвета при двухуровневой группировке значений в виджетах.<br>-   Исправлена ошибка, возникающая при редактировании виджета **Статистика**.<br>-   Исправлена ошибка, возникающая при скрытии одного виджета из нескольких.<br>-   Исправлено некорректное отображение всплывающей подсказки при наведении на количество диапазонов в настройках виджета.<br>-   Исправлена ошибка, из-за которой в виджетах не отображалась настройка **Показывать легенду**.<br><br> |

## 2.1.0

Дата релиза: 2025-10-09

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.1.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.0.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#200) |
| API-платформа | [2.44.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2440) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Поддерживаемая версия .NET обновлена до 9.<br>-   Добавлено ограничение на количество одновременных запросов к API для загрузки пользовательских наборов данных. Допускается не более 10 одновременных запросов и 20 запросов в очереди.<br>-   Добавлен сбор метрик для сервиса задач.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.1.0/charts/pro-api/values.yaml). |
| Pro UI | <br><br>-   Добавлена возможность строить на карте полигоны и использовать их в качестве геофильтров.<br>-   Добавлена возможность копировать слой из одной сцены дашборда в другую.<br>-   Добавлена возможность экспортировать данные из пользовательских наборов.<br>-   Добавлена возможность экспортировать сцены дашборда в файл в формате PDF.<br>-   Добавлена возможность использовать агрегацию цвета и высоты по медиане, минимуму и максимуму в некоторых способах визуализации.<br>-   Добавлена возможность использовать единый цвет столбцов для линейчатой диаграммы и столбчатой диаграммы при выборе текстового атрибута группировки.<br>-   Добавлена возможность вручную обновлять содержимое дашборда, к которому выдан доступ на просмотр. Если автор дашборда внёс изменения, пользователь получит уведомление.<br>-   Добавлена возможность строить зоны доступности для общественного транспорта.<br>-   Добавлена возможность строить сплошные зоны доступности.<br>-   Добавлена возможность группировать значения в виджете **Сравнение** по элементам визуализации на карте.<br>-   При выборе территории в виджете **Сравнение** теперь отображается история выбора территорий.<br>-   Обновлён логотип 2ГИС Про.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.1.0/charts/pro-ui/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Удалена группа параметров `keys` для доступа к сервису API-ключей.<br>-   Параметр `kafka.eventsTopic.readerGroupId` теперь обязателен для установки сервиса задач (tasks-worker).<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/PRO-2.1.0/charts/pro-api/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |

### Исправленные ошибки и улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Pro API | <br><br>-   Улучшена точность расчёта при агрегации данных по перцентилям.<br>-   Исправлена ошибка с кешированием библиотеки данных при изменении списка наборов данных.<br>-   Добавлена проверка прав пользователя при удалении данных из пользовательского набора данных по API.<br>-   Добавлена ошибка о введении неверного или неполного email при предоставлении доступа к дашборду.<br><br> |
| Pro UI | <br><br>-   Исправлена логика валидации дублируемого дашборда на уникальность названия.<br>-   Ширина системных виджетов теперь не изменяется при изменении размера окна.<br>-   Исправлено отображение визуализации при клике на здание с входами.<br>-   Добавлено отображение цвета в тултипе при наведении на элементы графиков и диаграмм в виджетах.<br>-   Теперь выбор цветовой палитры сбрасывается при смене типа виджета.<br>-   Добавлена единая ошибка, которая сообщает о том, что набор данных недоступен для отображения в виджете.<br>-   Изменён расчёт максимальной высоты столбцов в диаграммах.<br>-   Отключена возможность переименовывать геофильтры по административным единицам.<br>-   Исправлен формат запроса к источнику WMS-тайлов.<br>-   Исправлена проблема с некорректными данными о количестве точек в форме редактирования зон доступности.<br>-   Исправлены ошибки с очисткой кеша.<br>-   Исправлена ошибка с обновлением информации о данных в слое после редактирования набора данных.<br>-   Убраны ограничения на использование параметра **Показать прочее** при двухуровневой группировке значений в виджетах.<br>-   Добавлено уведомление об отсутствии данных при применённых геофильтрах и атрибутах.<br><br> |

## 2.0.0

Дата релиза: 2025-09-30

### Зависимости

Перед обновлением любого сервиса в составе 2ГИС Про до версии 2.0.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.0.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#200) |
| API-платформа | [2.44.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2440) |

Подробнее см. в разделе [Обновление 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).

## Предыдущие релизы

Информацию о релизах предыдущих версий можно найти в [архиве](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/previous-releases).
