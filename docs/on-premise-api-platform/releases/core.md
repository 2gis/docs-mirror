# Релизы базовых сервисов

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core

Чтобы установить базовые сервисы версии 2.0.0 и выше, установите [утилиту 2GIS CLI версии 3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) и следуйте инструкциям по обновлению.

## 2.14.0

Дата релиза: 2026-12-02

### Зависимости

Перед обновлением любого базового сервиса до версии 2.14.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3.8.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3.8.0) |

Подробнее см. в разделе **Обновление** текущей документации.

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Выпущен новый тип лицензирования — онлайн-лицензирование. При этом типе сервис лицензий сам запрашивает лицензию с сервера лицензий 2ГИС и регулярно её обновляет. См. раздел [Продвинутые способы получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced#online), [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.14.0/charts/license/values.yaml), а также [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license-service). |

## 2.13.0

Дата релиза: 2026-11-18

### Зависимости

Перед обновлением любого базового сервиса до версии 2.13.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3.8.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3.8.0) |
| API-платформа | [2.61.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2610) |

Подробнее см. в разделе **Обновление** текущей документации.

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Выпущена новая версия лицензирования с поддержкой бессрочных лицензий. Чтобы использовать новый вид лицензии, перед обновлением базовых сервисов обновите API-платформу до версии 2.61.0, а утилиту 2GIS CLI — до версии 3.8.0. |

### Новое

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Менеджер Платформы | В Менеджере Платформы теперь отображаются бессрочные лицензии. |

## 2.12.0

Дата релиза: 2026-10-29

### Зависимости

Перед обновлением любого базового сервиса до версии 2.12.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   Добавлен блок параметров `bootstrap` для настройки задания, которое при первом развёртывании создаёт партнёра по умолчанию, безлимитную подписку и API-ключ.<br>-   Веб-интерфейс сервиса API-ключей устарел. Для работы с ключами используйте [Менеджер Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager). Добавлен параметр `admin.enabled`, с помощью которого можно отключить веб-интерфейс.<br><br> |
| Platform ID | <br><br>-   Выпущен Platform ID — сервис для аутентификации и управления пользователями на базе Keycloak. Сервис Keycloak заменён на Platform ID. Helm-чарт и Helm-релиз `keycloak` переименованы в `platform-id`.<br>-   Задание `keycloak-config-cli` заменено на встроенный импорт realm-ов при запуске сервиса (`kc.sh start --import-realm`). Realm-ы из Helm-чарта применяются только при первом развёртывании — после этого конфигурация realm-ов хранится в самой установке, и изменять её нужно через Admin API или Administrative Console.<br>-   Образы `keycloak`, `keycloak-config-cli` и `keycloak-themes` больше не используются. Вместо них используется один образ `platform-id`.<br>-   Удалён блок параметров `keycloakThemes`. Параметр `keycloakConfigCli.enabled` теперь управляет обычным заданием `config-cli` с пустой конфигурацией.<br>-   Существующие realm-ы сохраняют текущую тему входа. В новых установках используется тема `platform-id-2gis` (вход по email).<br><br>Подробнее см. в разделах [Архитектура Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform-id) и [Установка Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform-id). |
| Менеджер Платформы | Менеджер Платформы стал частью базовых сервисов. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.12.0/charts/platform/values.yaml), а также см. обновлённую [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm). |
| Styles API | Сервис Styles API стал частью базовых сервисов. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.12.0/charts/styles-api/values.yaml), а также см. обновлённую [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles). |

### Новое

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   В блоки параметров `import`, `migrate` и `dispatcher.cleaner` добавлены параметры:<br>    -   `annotations` — [аннотации](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) Kubernetes для задания;<br>    -   `labels` — [метки](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) Kubernetes для задания;<br>    -   `podAnnotations` — [аннотации](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) Kubernetes для пода задания;<br>    -   `podLabels` — [метки](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) Kubernetes для пода задания.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.12.0/charts/keys/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys). |

## 2.11.1

Дата релиза: 2026-09-17

### Зависимости

Перед обновлением любого базового сервиса до версии 2.11.1 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Исправлена ошибка, из-за которой нельзя было редактировать информацию о партнёре в веб-интерфейсе сервиса API-ключей. |

## 2.11.0

Дата релиза: 2026-09-08

### Зависимости

Перед обновлением любого базового сервиса до версии 2.11.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   В список сервисов, которые интегрируются с сервисом API-ключей, добавлен Styles API. Теперь его можно включать в настройках ключа и подписки в веб-интерфейсе сервиса API-ключей.<br>-   Улучшена работа фильтров по дате в веб-интерфейсе сервиса API-ключей.<br>-   Удалён параметр `featureFlags.enableStatRedis`.<br><br> |

## 2.10.0

Дата релиза: 2026-08-25

### Зависимости

Перед обновлением любого базового сервиса до версии 2.10.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   Добавлен параметр `dispatcher.stat.url` для указания URL сервиса сбора статистики для отправки событий аудита. Этот параметр обязателен, если параметр `featureFlags.enableAuditBSS` имеет значение `true`.<br>-   Параметр `kafka.audit.topic` теперь обязателен, если у параметра `featureFlags.enableAuditKafka` значение `true`.<br>-   Устранены уязвимости в образах сервисов для повышения безопасности.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.10.0/charts/keys/values.yaml). |

## 2.9.0

Дата релиза: 2026-07-28

### Зависимости

Перед обновлением любого базового сервиса до версии 2.9.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Исправлена неверная логика выставления уровня видимости сегментов в `keys-service-api`, из-за которой каталог не возвращал часть сегментов (географических территорий). |

## 2.8.0

Дата релиза: 2026-06-29

### Зависимости

Перед обновлением любого базового сервиса до версии 2.8.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | <br><br>-   Удалён сервис Public Transport API (объединён с Routing API).<br>-   Удалён сервис Truck Distance Matrix API (объединён с Distance Matrix API).<br>-   Добавлен сервис Static API. Поддержка сервиса будет добавлена в будущих [релизах API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).<br><br> |

## 2.7.0

Дата релиза: 2026-05-27

### Зависимости

Перед обновлением любого базового сервиса до версии 2.7.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис лицензий | Теперь, если у пользователя нет прав на получение событий об обновлениях файлов из хранилища MinIO, происходит автоматическое переключение на pull-режим для проверки обновлений файла с лицензией. |
| Сервис API-ключей | Добавлен параметр `KEYS_FEATURE_FLAGS_SINGLE_PARTNER_MODE` для получения первой компании пользователя, если отсутствует заголовок `X-Company-Id`. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | Для корректной работы Менеджера Платформы добавьте заголовок `X-Company-Id` в `Access-Control-Allow-Headers`. |

## 2.6.0

Дата релиза: 2026-04-01

### Зависимости

Перед обновлением любого базового сервиса до версии 2.6.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | Теперь в веб-интерфейсе сервиса API-ключей применённые фильтры учитываются при выгрузке списка API-ключей и партнёров. |

## 2.5.0

Дата релиза: 2026-03-04

### Зависимости

Перед обновлением любого базового сервиса до версии 2.5.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| API-платформа | [2.50.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2500) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | <br><br>-   Добавлены новые возможности в веб-интерфейсе сервиса API-ключей:<br>    -   Редактирование ограничений сервисов в настройках ключей: см. раздел [Редактирование ограничений сервиса в ключе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/keys#add-service-restrictions-in-a-key).<br>    -   Настройка доступных возможностей сервисов в подписке: см. раздел [Создание подписки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/keys#create-subscription).<br>-   API-ключ больше не отображается в сетевых запросах и URL-адресах в веб-интерфейсе сервиса API-ключей для повышения безопасности.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | Изменён URL endpoint-а сервиса API-ключей. Перед обновлением базовых сервисов:<br><br>1.  Обновите API-платформу до [версии 2.50.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform#2500).<br>2.  Укажите новый URL в конфигурационных файлах сервисов.<br><br> |

## 2.4.0

Дата релиза: 2026-02-18

### Зависимости

Перед обновлением любого базового сервиса до версии 2.4.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | Сервис API-ключей разделён на два компонента в рамках подготовки к изменениям в следующих релизах. Функциональность пока не изменилась, дополнительных действий не требуется. |

## 2.3.0

Дата релиза: 2026-01-22

### Зависимости

Перед обновлением любого базового сервиса до версии 2.3.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | <br><br>-   Добавлена возможность указывать URL эмитента OIDC-провайдера с помощью параметра `api.oidc.issuerUrl`, если он отличается от значения в параметре `api.oidc.url`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.3.0/charts/keys/values.yaml).<br>-   В URL-адресах веб-интерфейса сервиса API-ключей вместо UUID ключа теперь отображается его ID.<br><br> |

## 2.2.0

Дата релиза: 2025-12-05

### Зависимости

Перед обновлением любого базового сервиса до версии 2.2.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | <br><br>-   Добавлена возможность настраивать компонент Stat API сервиса сбора статистики с помощью блока параметров `statApi`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.2.0/charts/keys/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys-service).<br>-   Обновлена версия Go до 1.25 для поддержания стабильности и безопасности.<br><br> |

## 2.1.0

Дата релиза: 2025-11-19

### Зависимости

Перед обновлением любого базового сервиса до версии 2.1.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | Добавлена возможность включать или отключать Redis с помощью параметра `redis.enabled`. Значение параметра по умолчанию — `false`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Core-2.1.0/charts/keys/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys-service). |

## 2.0.0

Дата релиза: 2025-09-30

### Зависимости

Перед обновлением любого базового сервиса до версии 2.0.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис API-ключей | Изменён процесс создания API-ключей для партнёров: теперь набор доступных сервисов и лимиты их использования определяются в подписке, внутри которой создаются API-ключи, наследующие эти значения. Для всех существующих партнёров автоматически созданы безлимитные подписки, которые вы можете изменить. См. обновлённый раздел [Управление доступом к API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/keys). |

## Предыдущие релизы

Информацию о релизах предыдущих версий можно найти в [архиве](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/previous-releases).
