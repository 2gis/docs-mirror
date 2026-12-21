# Релизы API-платформы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform

Чтобы установить сервисы API-платформы версии 2.44.0 и выше, установите [утилиту 2GIS CLI версии 3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) и следуйте инструкциям по обновлению.

## 2.62.0

Дата релиза: 2026-12-02

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.62.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.12.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2120) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1820) с версии 1.80.0 по версию 1.82.0. |
| API карт  <br>(RasterJS API) | Добавлена возможность ограничить входящий и исходящий трафик сервиса с помощью [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/). Для этого добавлены блоки параметров:<br><br>-   `networkPolicy` — настройки ограничения входящего (`networkPolicy.ingress`) и исходящего (`networkPolicy.egress`) трафика;<br>-   `ingress.networkPolicyPeer` — селектор подов Ingress-контроллера, которым разрешён доступ к сервису, если включены и Ingress, и ограничение входящего трафика.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.62.0/charts/raster-js-api/values.yaml). |
| API поиска  <br>(Search API v8) | Добавлена возможность распределять индексы между пулами сервиса Unisearcher. Для этого добавлены:<br><br>-   блок параметров `unisearcherPools`;<br>-   параметры `unisearcher.syncer.poolId` и `unisearcher.syncer.assignmentPath`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.62.0/charts/search-api-v8/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(Tiles API) | <br><br>-   Импорт данных больше не использует доступ к Apache Cassandra по протоколу JMX.<br>-   Удалены параметры `cassandra.credentials.jmxUser`, `cassandra.credentials.jmxPassword` и `importer.clearSnapshots`.<br>-   Из образа импортера удалена утилита `nodetool`. Снимки (snapshots), которые Apache Cassandra создаёт при удалении пространств ключей, больше не удаляются в процессе импорта. Подробнее см. в разделе [Автоматическое удаление старых данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/maps#data-cleanup).<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.62.0/charts/tiles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |

## 2.61.0

Дата релиза: 2026-11-16

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.61.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.12.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2120) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска  <br>(Catalog APIs) | В рамках подготовки к будущим релизам базовых сервисов добавлена поддержка версии `3.0.0` сервиса лицензий. |

## 2.60.0

Дата релиза: 2026-10-29

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.60.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.12.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2120) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1800) с версии 1.78.1 по версию 1.80.0. |
| API карт  <br>(RasterJS API) | <br><br>-   Обновлён внутренний адрес, по которому сервис формирует запросы к Tiles API.<br>-   Добавлен параметр `api.tileSet` для указания типа набора тайлов.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.60.0/charts/raster-js-api/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
|  | Менеджер Платформы и Styles API стали частью базовых сервисов. Обновите базовые сервисы до версии [2.12.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2120) одновременно с API-платформой. |
| API навигации  <br>(Navi-Back) | Добавлен параметр `naviback.restrictions.indexName` для выбора индекса перекрытий. Возможные значения: `restrictions_index` для получения информации о перекрытиях от 2ГИС и `default` для получения только пользовательских перекрытий из сервиса Restrictions API. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.60.0/charts/navi-back/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back). |
| API карт  <br>(Tiles API) | Если CORS настроен на ingress или прокси, добавьте заголовок `X-Session-ID` в список разрешённых заголовков запросов: `nginx.ingress.kubernetes.io/cors-allow-headers` для nginx или `accessControlAllowHeaders` для Traefik. Иначе браузеры будут блокировать запросы тайлов, даже если на preflight-запрос возвращается HTTP-код `204`. |

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска  <br>(Search API v8) | Улучшен внутренний алгоритм поиска и исправлены уязвимости. |

## 2.59.0

Дата релиза: 2026-09-29

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.59.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.11.1](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2111) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1781) с версии 1.77.0 по версию 1.78.1. |
| API карт  <br>(RasterJS API) | Удалены параметры `api.trafficTileServerUrl`, `api.trafficTimestampServerUrl` и `api.trafficScoreServerUrl`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.59.0/charts/raster-js-api/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска  <br>(Search API v8) | <br><br>-   Блок настроек `worker` переименован в `unisearcher`.<br>-   Переименованы параметры:<br>    -   `head.head.workerQueriesCount` в `head.head.unisearcherQueriesCount`,<br>    -   `head.head.workerRetryAttempts` в `head.head.unisearcherRetryAttempts`,<br>    -   `head.head.workerTimeoutMs` в `head.head.unisearcherTimeoutMs`,<br>    -   `head.envoy.faultInjection.clients.worker` в `head.envoy.faultInjection.clients.unisearcher`,<br>    -   `service.worker.port` в `service.unisearcher.port`,<br>    -   `sentry.workerDsn` в `sentry.unisearcherDsn`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.59.0/charts/search-api-v8/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/search-v8#install-search-api-v8). |
| API карт  <br>(RasterJS API) | <br><br>-   Переименованы параметры:<br>    -   `webApiKey` в `catalogApiKey`,<br>    -   `webApiServerUrl` в `catalogApiServerUrl`.<br>-   Теперь в параметре `api.protocol` протокол нужно указывать без двоеточия.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.59.0/charts/raster-js-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-rasterjs-api). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Менеджер Платформы | <br><br>-   Исправлена ошибка, из-за которой не отображалась статистика распределения запросов на вкладке **Статистика**.<br>-   Обновлён дизайн песочниц на вкладке **Песочницы**.<br><br> |
| API поиска  <br>(Catalog APIs) | Оптимизирован импорт сегментов в параллельных потоках. Инициализация партиций и копирование данных теперь выполняются в разных транзакциях, и блокировки удерживаются меньше. Это устраняет взаимные задержки между процессами и ускоряет импорт. |

## 2.58.0

Дата релиза: 2026-09-09

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.58.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.11.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2110) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Менеджер Платформы | <br><br>-   Добавлен параметр `ui.mapStyles.key` для указания ключа доступа к импорту стилей карт.<br>-   Добавлен параметр `ui.ingress.annotations.nginx.ingress.kubernetes.io/proxy-body-size`, ограничивающий максимальный размер тела запроса, обрабатываемого nginx Ingress-контроллером.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.58.0/charts/platform/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform). |
| API карт  <br>(Styles API) | Добавлен блок параметров `keys` для настройки валидации ключей доступа при импорте стилей карт. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.58.0/charts/styles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles-api). |
| API навигации  <br>(Navi-Splitter) | Добавлен блок параметров `telemetry`, позволяющий настроить экспорт телеметрии. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.58.0/charts/navi-splitter/values.yaml). |

## 2.57.0

Дата релиза: 2026-09-01

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.57.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.10.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#2100) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(RasterJS API) | Выпущен сервис RasterJS API — JavaScript-библиотека для интеграции двумерной карты 2ГИС на сайт. Подробнее см. в разделах [RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/overview) и [Установка сервиса RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-rasterjs-api). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1770) с версии 1.76.0 по версию 1.77.0. |
| API карт  <br>(Styles API) | Добавлена возможность автоматически подключать стиль карты по умолчанию при установке сервисов карт. Для этого добавлены блоки параметров:<br><br>-   `dgctlStorage` — настройки хранилища артефактов установки;<br>-   `stylesImport` — настройки импорта стилей.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.57.0/charts/styles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles-api). |
| API навигации  <br>(Navi-Castle) | Добавлены параметры:<br><br>-   `castle.onpremise.enabled` — включает добавление поля `backup_dir` и данных маршрутизации, необходимых для отображения списка резервных копий Castle в режиме On-Premise.<br>-   `castle.onpremise.routing` — задаёт типы маршрутизации, которые включаются в метаданные `import` и `restrictionImport` резервных копий, если включён режим совместимости с On-Premise.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.57.0/charts/navi-castle/values.yaml). |
| API навигации  <br>(Navi-Front) | <br><br>-   Добавлен параметр `nginx.mainConfig.omitUserWhenRunAsNonRoot`, позволяющий не указывать директиву `user` в основной конфигурации nginx, если для параметра `podSecurityContext.runAsUser` задано значение, отличное от `root`.<br>-   Удалён параметр `distMatrixCtxLocation`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.57.0/charts/navi-front/values.yaml). |
| Менеджер Платформы | Добавлена возможность редактировать JSON-параметры сервисов в ключе — например, для настройки размера матрицы в Distance Matrix API или доступных полей в Places API. Подробнее см. в разделе [Настройка JSON-параметров сервиса в ключе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#json-parameters). |

## 2.56.0

Дата релиза: 2026-07-31

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.56.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.9.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#290) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1760) с версии 1.75.0 по версию 1.76.0. |
| API поиска  <br>(Search API v8) | <br><br>-   Из блока настроек `ingressRouter` удалены параметры: `prometheusUrl`, `rateLimitRules`, `rateLimitComponent.enabled`.<br>-   Улучшен алгоритм поиска.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.56.0/charts/search-api-v8/values.yaml). |
| Менеджер Платформы | На вкладке **Статистика** добавлена разбивка статистики использования ключей: для месячной статистики — по дням и неделям, для годовой — по дням, неделям и месяцам. |

## 2.55.0

Дата релиза: 2026-06-30

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.55.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.8.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#280) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт | Выпущен сервис Static API, позволяющий генерировать статичные изображения карт в формате PNG. Подробнее см. в разделах [Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/static/overview) и [Установка сервиса Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-static-api). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1750) с версии 1.73.0 по версию 1.75.0. |
| API поиска  <br>(Search API v8) | Добавлены параметры:<br><br>-   `head.envoy.ports.http` — для указания HTTP-порта, используемого Envoy;<br>-   `head.head.segmentDetectorClientTimeoutMs` — для задания таймаута (в миллисекундах) клиента SegmentDetector;<br>-   `portal.services.fsHeavyOpsTimeout` — для задания таймаута тяжёлых операций файлового хранилища;<br>-   `controller.projectsApiRequestTimeout` — для задания таймаута HTTP-запросов к API списка проектов;<br>-   `indexer.indexStatsMetricsEnabled` — для включения или отключения экспорта метрик `indexes_stats*` из индексатора.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.55.0/charts/search-api-v8/values.yaml). |
| API навигации  <br>(Distance Matrix Async API) | Добавлена возможность получать результаты расчётов из непубличного бакета S3. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска  <br>(Search API v8) | <br><br>-   Переименованы параметры:<br>    -   `head.envoy.faultInjection.clients.geodetector` в `head.envoy.faultInjection.clients.segmentDetector`;<br>    -   `geodetectorGrpcThreads` в `segmentDetectorGrpcThreads`;<br>    -   `geodetectorMainThreads` в `segmentDetectorMainThreads`;<br>    -   `geodetectorFsThreads` в `segmentDetectorFsThreads`;<br>    -   `geodetectorMonThreads` в `segmentDetectorMonThreads`;<br>    -   `service.geodetector.port` в `service.segmentDetector.port`;<br>    -   `sentry.geodetectorDsn` в `sentry.segmentDetectorDsn`.<br>-   Блок параметров `geodetector` переименован в `segmentDetector`.<br>-   Удалены блоки параметров:<br>    -   `head.nginx`,<br>    -   `controller.data`,<br>    -   `ingressRouter.routing.cluster1`,<br>    -   `ingressRouter.routing.cluster2`,<br>    -   `ingressRouter.routing.cluster3`,<br>    -   `ingressRouter.routing.sanitized`,<br>    -   `ingressRouter.debugRouting`.<br>-   Удалены параметры `ingressRouter.debugHeaders` и `ingressRouter.filteredUserAgentList`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.55.0/charts/search-api-v8/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/search-v8#install-search-api-v8). |

## 2.54.0

Дата релиза: 2026-05-27

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.54.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.7.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#270) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1730) с версии 1.72.0 по версию 1.73.0. |
| API карт  <br>(Tiles API) | <br><br>-   Добавлена поддержка векторных тайлов версии 4 для версий мобильного SDK выше 12.10.0 (`types[0].kind: native-v4`).<br>-   Изменён формат названия пространств ключей (keyspace) Cassandra, которые создаются автоматически: префикс `dgis_tileserver_` заменён на `ts_`. Автоматическая очистка применяется только к пространствам ключей с новым префиксом `ts_`. После обновления вручную удалите пространства ключей со старым префиксом `dgis_tileserver_`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.54.0/charts/tiles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |
| API поиска  <br>(Search API v8) | <br><br>-   Добавлены параметры `worker.gracefulShutdownInterval`, `head.head.gracefulShutdownInterval`, `ingressRouter.gracefulShutdownInterval` и `geodetector.gracefulShutdownInterval` для задания времени, в течение которого приложение завершает обработку текущих запросов перед остановкой.<br>-   Добавлен параметр `controller.allowedProjectKeys` для управления списком проектов, которые должны быть проиндексированы.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.54.0/charts/search-api-v8/values.yaml). |
| Менеджер Платформы | <br><br>-   Добавлен параметр `ui.bffSecure` для включения протокола HTTPS при использовании cookies.<br>-   Добавлен параметр `ui.license.url` для указания URL сервиса лицензий.<br>-   Добавлено значение `license` параметра `ui.pages` для отображения страницы **Лицензии** в приложении. На странице отображается список лицензий для сервисов, установленных в комплексе On-Premise, и их срок действия: подробнее см. в разделе [Просмотр лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#viewing-licenses).<br>-   Добавлено отображение уведомлений об истечении лицензии на страницах **Пользователи** и **Лицензии**.<br>-   Добавлено значение `static` параметра `ui.playgrounds` для отображения песочницы сервиса Static API в приложении. Сервис Static API будет доступен в следующих релизах.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.54.0/charts/platform/values.yaml), а также [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска  <br>(Search API v8) | <br><br>-   Переименованы параметры:<br>    -   `worker.loggerLevel` в `worker.logLevel`,<br>    -   `worker.loggerFormat` в `worker.logFormat`,<br>    -   `head.head.loggerLevel` в `head.head.logLevel`,<br>    -   `head.head.loggerFormat` в `head.head.logFormat`,<br>    -   `s3.endpoint` в `s3.host`,<br>    -   `ingressRouter.loggerLevel` в `ingressRouter.logLevel`,<br>    -   `ingressRouter.loggerFormat` в `ingressRouter.logFormat`,<br>    -   `ingressRouter.headers` в `ingressRouter.routeHeader`,<br>    -   `ingressRouter.debug_headers` в `ingressRouter.debugHeaders`,<br>    -   `ingressRouter.debug_routing` в `ingressRouter.debugRouting`,<br>    -   `geodetector.loggerLevel` в `geodetector.logLevel`,<br>    -   `geodetector.loggerFormat` в `geodetector.logFormat`.<br>-   Удалены параметры `worker.prestopHook.enabled` и `geodetector.prestopHook.enabled`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.54.0/charts/search-api-v8/values.yaml). |
| Менеджер Платформы | Для отображения страницы **Лицензии** обновите базовые сервисы до [версии 2.7.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#270). |

## 2.53.0

Дата релиза: 2026-04-29

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.53.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.6.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#260) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1720) с версии 1.71.0 по версию 1.72.0. |
| API навигации  <br>(Distance Matrix Async API) | Добавлены параметры `pdb.component` и `dm.merger.pdb.component`, позволяющие добавлять метки, чтобы защита с использованием Pod Disruption Budget применялась к определённым подам и не затрагивала прочие. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.53.0/charts/navi-async-matrix/values.yaml). |
| API навигации  <br>(Navi-Attractor) | Обновлена структура конфигурационного файла:<br><br>-   Добавлен блок параметров `httpRoute` для настройки [HTTPRoute](https://gateway-api.sigs.k8s.io/api-types/httproute/).<br>-   Добавлен блок параметров `attractor.telemetry`, позволяющий настроить экспорт телеметрии.<br>-   Блок настроек `attractor.sentry` дополнен параметрами `environment`, `minSeverityLevel` и `logsBufferSize`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.53.0/charts/navi-attractor/values.yaml). |
| API навигации  <br>(Navi-Back) | Обновлена структура конфигурационного файла:<br><br>-   Добавлен блок параметров `httpRoute` для настройки [HTTPRoute](https://gateway-api.sigs.k8s.io/api-types/httproute/).<br>-   Добавлен блок параметров `naviback.telemetry`, позволяющий настроить экспорт телеметрии.<br>-   Блок настроек `naviback.sentry` дополнен параметрами `environment`, `minSeverityLevel` и `logsBufferSize`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.53.0/charts/navi-back/values.yaml). |
| API навигации  <br>(Navi-Router) | Обновлена структура конфигурационного файла:<br><br>-   Добавлен блок параметров `router.telemetry`, позволяющий настроить экспорт телеметрии.<br>-   Блок настроек `router.sentry` дополнен параметрами `environment`, `minSeverityLevel` и `logsBufferSize`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.53.0/charts/navi-router/values.yaml). |
| API навигации  <br>(Navi-Front) | Добавлен блок параметров `httpRoute` для настройки [HTTPRoute](https://gateway-api.sigs.k8s.io/api-types/httproute/). См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.53.0/charts/navi-front/values.yaml). |
| API карт  <br>(Tiles API) | При скором истечении лицензии и наступлении периода soft block на растровых тайлах больше не отображается водяной знак с текстом предупреждения. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Navi-Router) | Public Transport API стал частью Routing API. Если для построения маршрутов вы используете Public Transport API, обновите базовые сервисы до [версии 2.6.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#260). Routing API подключится автоматически с сохранением прежних лимитов и условий, а статистика расходования лимитов и распределения запросов для Public Transport API сохранится. |

## 2.52.0

Дата релиза: 2026-03-26

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.52.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.4.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#240) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1710) с версии 1.70.1 по версию 1.71.0. |
| API карт  <br>(Tiles API) | Удалён блок параметров `proxy.access.skipExactOrigins`. |
| API поиска  <br>(Search API) | <br><br>-   Добавлена возможность искать адреса с почтовым индексом.<br>-   В поисковые конфигурации добавлена привязка к городу для уточнения результатов поиска в случаях, когда название улицы совпадает с названием города.<br>-   Теперь при поиске достопримечательностей доступны дополнительные фильтры для уточнения результатов поисковой выдачи.<br><br> |

## 2.51.0

Дата релиза: 2026-03-19

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.51.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.4.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#240) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Navi-Back) | Добавлены параметры `naviback.handlersNumber` и `kafka.handlersNumber`, управляющие балансом между числом одновременно извлекаемых задач из Apache Kafka и числом потоков для расчётов. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.51.0/charts/navi-back/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back). |
| API навигации  <br>(Distance Matrix Async API) | Изменена структура конфигурационного файла:<br><br>-   Добавлены параметры для управления передаваемыми данными через Apache Kafka: `kafka.maxMessageSizeBytes` и `kafka.compressionType`.<br>-   Добавлены настройки PDB (Pod Disruption Budget) для управления количеством доступных подов при обновлениях или перезапусках сервиса Distance Matrix Async Merger: см. блок параметров `dm.merger.pdb`.<br>-   Добавлен блок параметров `cronjob` для управления [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/).<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.51.0/charts/navi-async-matrix/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(VRP Task Manager) | Добавлен параметр `cities.linkToCitiesFile`, указывающий ссылку на файл `cities.conf`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.51.0/charts/navi-vrp-task-manager/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-vrp-task-manager). |

## 2.50.0

Дата релиза: 2026-02-26

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.50.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.4.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#240) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска | Выпущен сервис Search API v8 с более высокой точностью поисковой выдачи. См. [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/search-v8) и [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/search-api-v8/values.yaml). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1701) с версии 1.69.1 по версию 1.70.1. |
| API карт  <br>(Tiles API) | Добавлены блоки параметров, позволяющие задать настройки для повторных запросов к сервисам:<br><br>-   `importer.cqlRetryPolicy`,<br>-   `api.cqlRetryPolicy`,<br>-   `tilegen.cqlRetryPolicy`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/platform-2.50.0/charts/tiles-api/values.yaml). |
| Менеджер Платформы | <br><br>-   Добавлен параметр `ui.publicPages`, позволяющий задавать список страниц, доступных без авторизации. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.50.0/charts/platform/values.yaml).<br>-   Скрыты API-ключи из сетевых запросов и URL-адресов внутри приложения для повышения безопасности.<br>-   Пункт **Все сервисы** больше не отображается в боковом меню, если не указано значение параметра `entryPageUrl` ни для одного сервиса.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API поиска  <br>(Catalog APIs) | Изменён URL endpoint-а сервиса API-ключей. Для корректной работы сервиса:<br><br>1.  Обновите базовые сервисы до [версии 2.4.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#240).<br>2.  При обновлении API-платформы в конфигурационном файле для параметра `keys.url` укажите значение `http://keys-service-api`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/platform-2.50.0/charts/catalog-api/values.yaml). |
| API карт  <br>(Tiles API) | Изменён URL endpoint-а сервиса API-ключей. Для корректной работы сервиса:<br><br>1.  Обновите базовые сервисы до [версии 2.4.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#240).<br>2.  При обновлении API-платформы в конфигурационном файле для параметра `proxy.access.url` укажите значение `http://keys-service-api`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/platform-2.50.0/charts/tiles-api/values.yaml). |
| API навигации  <br>(Distance Matrix Async API,  <br>Navi-Router,  <br>VRP Task Manager) | Изменён URL endpoint-а сервиса API-ключей. Для корректной работы сервисов:<br><br>1.  Обновите базовые сервисы до [версии 2.4.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#240).<br>2.  При обновлении API-платформы в конфигурационных файлах для параметра `keys.url` укажите значение `http://keys-service-api/service/v1/keys`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/platform-2.50.0/charts/navi-vrp-task-manager/values.yaml) (пример для VRP Task Manager). |
| API навигации  <br>(VRP Solver) | Параметр `naviBack` переименован в `naviFront`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/platform-2.50.0/charts/navi-vrp-solver/values.yaml) и [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-vrp-solver). |

## 2.49.0

Дата релиза: 2026-01-29

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.49.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.2.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#220) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | <br><br>-   Добавлена поддержка [3D-рельефа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/terrain).<br>-   См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1691) с версии 1.67.0 по версию 1.69.1.<br><br> |
| API карт  <br>(Tiles API) | Для параметра `types.subtype` добавлено значение `relief`, которое возвращает векторные тайлы с трёхмерным рельефом местности. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.49.0/charts/tiles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Navi-Back) | Блок параметров `transmitter` переименован в `remoteAttractor`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.49.0/charts/navi-back/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back). |

## 2.48.0

Дата релиза: 2025-12-26

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.48.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.2.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#220) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| Сервис сбора статистики | Добавлен сервис исторической статистики Stat API, позволяющий отобразить информацию о распределении запросов на вкладке **Статистика** в Менеджере Платформы. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/stat-receiver/values.yaml), а также см. [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat-api). |
| API карт  <br>(Tiles API) | Добавлена возможность использовать существующий секрет Kubernetes с TLS-сертификатом для подключения к Apache Cassandra. См. блок параметров `cassandra.tls.existingSecret` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/tiles-api/values.yaml). |
| API навигации  <br>(Distance Matrix Async API) | Обновлена структура конфигурационного файла:<br><br>-   Добавлен блок параметров `startupProbe` для настройки Startup Probe.<br>-   Добавлены параметры для настройки Readiness и Liveness Probe для Distance Matrix Async Merger, а также возможность использовать собственные проверки. См. блоки параметров `livenessProbe`, `readinessProbe`, а также параметры `customLivenessProbe` и `customReadinessProbe`.<br>-   Добавлена возможность искать остановочные платформы при построении маршрутов на общественном транспорте: см. параметры `kafka.findPlatformTopic` и `kafka.findPlatformTopicRules`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-async-matrix/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |
| API навигации  <br>(Navi-Attractor) | Добавлена возможность указывать максимальное количество запросов в очереди: см. параметр `attractor.queueSize`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-attractor/values.yaml). |
| API навигации  <br>(Navi-Back) | <br><br>-   Добавлена поддержка маршрутов на общественном транспорте: см. обновлённый [файл правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file).<br>-   Добавлена возможность включить персонализированные опции отображения времени прибытия: см. параметр `etaDisplayOptions.enabled`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-back/values.yaml). |
| API навигации  <br>(Navi-Front) | Добавлена возможность задать путь к пользовательскому конфигурационному файлу nginx: см. параметр `nginx.customConfigPath`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-front/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Для корректной работы сервиса обновите базовые сервисы до версии 2.2.0.<br>-   Обновлена структура конфигурационного файла:<br>    -   Параметр `keys.truckToken` удалён. Теперь параметр `keys.token` используется и для автомобильных, и для грузовых маршрутов.<br>    -   Блок параметров `bss` переименован в `stat`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-async-matrix/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |
| API навигации  <br>(Navi-Back) | Обновлена структура конфигурационного файла:<br><br>-   Блок параметров `naviback.bss` переименован в `naviback.stat`.<br>-   Параметр `naviback.bss.client.serviceRemoteAddress` переименован в `naviback.stat.url`.<br>-   Блок параметров `naviback.validation.bss` переименован в `naviback.validation.stat`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-back/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back). |
| API навигации  <br>(VRP Task Manager) | Блок параметров `bss` переименован в `stat`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.48.0/charts/navi-vrp-task-manager/values.yaml). |

## 2.47.1

Дата релиза: 2025-12-11

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.47.1 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.1.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#210) |

Подробнее см. в разделе **Обновление** текущей документации.

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Distance Matrix Async API) | Исправлена ошибка, при которой завершённые задачи не удалялись из базы данных в соответствии с таймером. |

## 2.47.0

Дата релиза: 2025-11-27

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.47.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.1.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#210) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(Styles API) | Обновлена версия сервиса, поддерживающая обновлённые версии MapGL и Zenith. |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases#v1670) с версии 1.66.0 по версию 1.67.0. |
| API карт  <br>(Tiles API) | <br><br>-   Добавлена возможность подключения к Apache Cassandra через TLS.<br>-   В конфигурационный файл добавлены параметры: `cassandra.tls.enableHostVerification`, `cassandra.tls.deploySecret`, `cassandra.tls.ca`, `cassandra.tls.cert` и `cassandra.tls.key`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.47.0/charts/tiles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |
| Прокси для API пробок | Обновлена структура конфигурационного файла:<br><br>-   Теперь в параметре `proxy.host` нужно указывать хост `jam.api.2gis.com` для сервисов карт и `datagateway.api.2gis.com` для сервисов навигации.<br>-   Параметр `proxy.licenseKey` теперь обязателен, если `proxy.locationDG` имеет значение `true`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.47.0/charts/traffic-proxy/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy). |
| Менеджер Платформы | <br><br>-   Выпущена мобильная версия Менеджера Платформы.<br>-   В конфигурационный файл установки Менеджера Платформы добавлены новые параметры для указания URL сервисов: `ui.mapStyles.entryPageUrl`, `ui.pro.entryPageUrl`, `ui.cityLens.entryPageUrl`, `ui.onpremise.entryPageUrl`, `ui.kitDocs.entryPageUrl`.<br>-   Улучшен пользовательский интерфейс веб-версии:<br>    -   Основная навигация перенесена из верхней панели в боковую панель слева.<br>    -   В навигационное меню добавлены ссылки на сервисы: **Документация**, **Редактор стилей**, **Про**, **Ситискан**, **On-Premise**.<br>    -   Добавлено всплывающее уведомление об использовании файлов Cookie.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.47.0/charts/platform/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(Tiles API) | Параметр `cassandra.ssl` переименован в `cassandra.tls`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.47.0/charts/tiles-api/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |
| API поиска  <br>(Catalog APIs) | <br><br>-   Теперь расширение JsQuery не требуется для работы сервиса.<br>-   Для оптимальной производительности рекомендуется обновить данные и запустить приложение с новой версией манифеста.<br><br> |
| Прокси для API пробок | Параметр `proxy.apiKey` переименован в `proxy.licenseKey`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.47.0/charts/traffic-proxy/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy). |
| Сервис сбора статистики | Обновлена структура конфигурационного файла:<br><br>-   Параметр `kafka.sasl.createSecret` удалён. Если в параметре `kafka.sasl.secretName` не указано имя секрета, новый секрет будет создан автоматически.<br>-   Параметр `kafka.sasl.jaas` удалён. Вместо него используйте параметры `kafka.sasl.jaasLoginModule`, `kafka.sasl.username` и `kafka.sasl.password` для аутентификации в Apache Kafka по логину и паролю.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.47.0/charts/stat-receiver/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat-services). |
| Менеджер Платформы | Для корректной работы сервиса обновите сервис API-ключей до версии 1.140.0. |

## 2.46.0

Дата релиза: 2025-11-17

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.46.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.0.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#200) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Navi-Back) | <br><br>-   Параметр `naviback.app_rule` переименован в `naviback.appRule`. Предыдущее имя параметра действительно, но работает с предупреждением. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-back/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back).<br>-   Параметр `app_project` переименован в `appProject`. Предыдущее имя параметра действительно, но работает с предупреждением. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-back/values.yaml).<br><br> |
| API навигации  <br>(Navi-Attractor) | <br><br>-   Параметр `attractor.app_rule` переименован в `attractor.appRule`. Предыдущее имя параметра действительно, но работает с предупреждением. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-attractor/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-attractor).<br>-   Параметр `app_project` переименован в `appProject`. Предыдущее имя параметра действительно, но работает с предупреждением. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-attractor/values.yaml).<br><br> |
| API навигации  <br>(Navi-Splitter) | <br><br>-   Параметр `splitter.app_rule` переименован в `splitter.appRule`. Предыдущее имя параметра действительно, но работает с предупреждением. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-splitter/values.yaml), а также см. [обновлённый конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-splitter).<br>-   Добавлена возможность переопределять точку монтирования файлов конфигурации: см. параметр `envoy.configFilepath` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-splitter/values.yaml).<br><br> |
| API навигации  <br>(Distance Matrix Async API) | Параметр `s3.publicNetloc` переименован в `s3.publicUrl`. Предыдущее имя параметра действительно, но работает с предупреждением. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.46.0/charts/navi-async-matrix/values.yaml). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API навигации  <br>(Navi-Back, Navi-Attractor) | Обновлён путь к сертификатам Apache Kafka. |
| API навигации  <br>(Distance Matrix Async API) | Оптимизирована подготовка задач для больших матриц. |

## 2.45.0

Дата релиза: 2025-10-30

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.45.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.0.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#200) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(Tiles API) | <br><br>-   Добавлена возможность указывать источник, запросы из которого к Tiles API не будут проходить проверку ключа доступа: см. параметр `proxy.access.skipExactOrigins`.<br>-   Добавлена возможность указывать определённые хосты Tiles API, данные о запросах к которым будут отправляться в сервис сбора статистики: см. параметр `proxy.access.stat.registerExactHosts`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.45.0/charts/tiles-api/values.yaml). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.65.0 по версию 1.66.0. |
| API навигации | Добавлена возможность строить маршруты на общественном транспорте при помощи мобильного SDK. Чтобы начать работать с маршрутами на общественном транспорте, переустановите сервисы навигации с обновлённым [файлом правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file) и затем используйте endpoint `/ctx/3.0`. |
| API навигации  <br>(Navi-Attractor) | Добавлена возможность переопределять точку монтирования файлов конфигурации: см. параметр `attractor.configFilepath` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.45.0/charts/navi-attractor/values.yaml). |
| API навигации  <br>(Navi-Back) | Добавлена возможность переопределять точку монтирования файлов конфигурации: см. параметры `naviback.configFilepath` и `envoy.configFilepath` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.45.0/charts/navi-back/values.yaml). |
| API навигации  <br>(Navi-Router) | Добавлена возможность переопределять имя файла с информацией о городах, предоставляемой сервисом Navi-Castle: см. параметр `router.citiesFilename` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.45.0/charts/navi-router/values.yaml). |
| API навигации  <br>(Navi-Front) | Добавлена возможность настраивать пробы работоспособности и пробы готовности контейнеров: см. группы параметров `livenessProbe` и `readinessProbe` и параметры `customLivenessProbe` и `customReadinessProbe` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.45.0/charts/navi-front/values.yaml). |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Добавлена возможность настраивать пробы работоспособности и пробы готовности контейнеров: см. группы параметров `livenessProbe` и `readinessProbe` и параметры `customLivenessProbe` и `customReadinessProbe`.<br>-   Добавлена возможность настраивать формат логов: см. параметр `dm.logFormat`.<br>-   Добавлена возможность переопределять точку монтирования файлов конфигурации: см. параметр `dm.configFilepath`.<br>-   Удалён параметр `dm.taskSplitSize`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/Platform-2.45.0/charts/navi-async-matrix/values.yaml). |

## 2.44.0

Дата релиза: 2025-09-30

### Зависимости

Перед обновлением любого сервиса в составе API-платформы версии 2.44.0 убедитесь, что установлены компоненты-зависимости нужных версий:

| <br><br>Компонент<br><br> | Минимальная версия |
| --- | --- |
| Утилита 2GIS CLI | [3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/dgcli-releases#v3) |
| Базовые сервисы | [2.0.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core#200) |

Подробнее см. в разделе **Обновление** текущей документации.

### Новое

| <br><br>Сервис<br><br> | Изменения |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.63.0 по версию 1.65.0. |
| API поиска  <br>(Catalog APIs) | В тело ответа на запрос к endpoint `3.0/markers` добавлено поле `items.trade_license` с информацией о торговой лицензии организации. |
| Сервис сбора статистики | Добавлен новый сервис для сбора статистики использования API и расходования лимитов в рамках API-ключей. См. описание [архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver) и [установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat) сервиса. |

## Предыдущие релизы

Информацию о релизах предыдущих версий можно найти в [архиве](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/previous-releases).
