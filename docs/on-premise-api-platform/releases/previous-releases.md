# Предыдущие релизы программного комплекса 2ГИС

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/previous-releases

> [!NOTE]
>
> **Требования к версии 2GIS CLI**
>
> С сентября 2025 г. новые версии всех сервисов внутри On-Premise могут быть установлены или обновлены только с помощью [последней версии утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/overview/2gis-cli/releases) и с соблюдением обновлённой процедуры установки. Вы можете продолжать пользоваться предыдущими версиями утилиты только для установки версий On-Premise 1.43.0 и ниже.

После версии On-Premise 1.43.0 релизы публикуются отдельно для каждого компонента с собственным версионированием:

-   [Базовые сервисы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core) (c версии 2.0.0) — включают сервис лицензий и сервис API-ключей;
-   [API-платформа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform) (с версии 2.44.0);
-   [2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases) (с версии 2.0.0);
-   [2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/releases) (с версии 2.0.0).

* * *

## 1.43.0

Дата релиза: 2025-08-26

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.62.0 по версию 1.63.0. |
| API навигации  <br>(Navi-Attractor) | <br><br>-   Добавлены параметры `attractor.castleUrl` и `attractor.castleUrlProxy` для указания URL сервиса Navi-Castle и URL прокси для этого сервиса соответственно.<br>-   Добавлена возможность настраивать отправку данных для мониторинга в Sentry: см. группу параметров `attractor.sentry`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.43.0/charts/navi-attractor/values.yaml). |
| API навигации  <br>(Navi-Back) | <br><br>-   Добавлена поддержка Pairs Directrions API. Чтобы начать работать с API, [обновите сервис API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/keys) и получите соответствующий токен.<br>-   Добавлена поддержка новых типов транспорта:<br>    <br>    -   мотоциклов для построения маршрутов с помощью Routing API;<br>    -   грузовых автомобилей для построения матриц расстояния с помощью Distance Matrix API.<br>    <br>    См. обновлённый [файл правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file).<br>-   Добавлен параметр `naviback.castleUrlProxy` для указания URL прокси для сервиса Navi-Castle.<br>-   Добавлен параметр `naviback.rulesUrl` для указания URL файла правил.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.43.0/charts/navi-back/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Navi-Attractor) | Группа параметров `attractor.rtr` переименована в `attractor.restrictions`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.43.0/charts/navi-attractor/values.yaml). |
| API навигации  <br>(Navi-Back) | <br><br>-   Группа параметров `naviback.rtr` переименована в `naviback.restrictions`.<br>-   Теперь gRPC-порт (параметр `naviback.grpcPort`) включён всегда.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.43.0/charts/navi-back/values.yaml). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Прокси для API пробок | Теперь в параметре `proxy.host` можно указывать URL публичного сервера обновлений. |

## 1.42.0

Дата релиза: 2025-08-01

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации | Добавлена поддержка автоматического разделения полигонов в Планировщике задач в 2ГИС Ситискан: см. обновлённое правило `route-planner` в [файле правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file). |
| 2ГИС Ситискан  <br>(CityLens Routes UI) | Добавлена возможность автоматически разделять полигоны на несколько задач в Планировщике задач. |

## 1.41.0

Дата релиза: 2025-07-28

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.61.0 по версию 1.62.0. |
| 2ГИС Про  <br>(Pro API) | Добавлены настройки для управления фоновыми задачами:<br><br>-   Количество потоков, которые будут использоваться сервером Hangfire для выполнения задач: см. параметр `tasks.settings.worker.longRunningTasksWorkersCount`.<br>-   Настройки Tasks Admin UI: см. блок настроек `tasks.settings.admin`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.41.0/charts/pro-api/values.yaml). |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Обновлён Node.js до версии 22.<br>-   Добавлены новые функции для совместной работы над дашбордами:<br>    -   Возможность выдавать совместный доступ на просмотр или редактирование дашборда другим пользователям.<br>    -   Возможность отправлять копию дашборда.<br>-   Добавлены новые типы виджетов:<br>    -   **Сравнение** для сравнения значений данных из разных групп в виде таблицы.<br>    -   **Статистика** для просмотра краткой статистики по данным.<br>    -   **Счётчик** для отслеживания значения атрибута данных из слоя.<br>-   Добавлена возможность использовать линейчатые диаграммы и столбчатые диаграммы с накоплением: объединять столбцы из одной группы в один столбец из нескольких сегментов.<br>-   Добавлена возможность фильтровать данные через виджет **Легенда**.<br><br> |
| 2ГИС Ситискан  <br>(CityLens Routes API) | <br><br>-   Добавлен новый сервис RealtimeData API для получения текущей геопозиции водителя: см. блок настроек `routes.realtimeDataApi`. Сервис доступен только внутри кластера Kubernetes.<br>-   Добавлена возможность отмечать задачу как внешнюю, чтобы выгружать геометрию задачи и работать с ней во внешних системах.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.41.0/charts/citylens/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |
| 2ГИС Ситискан  <br>(CityLens Routes UI) | Добавлены новые функции в Планировщике задач:<br><br>-   Возможность использовать в качестве полигонов стандартные территории (области, районы, населённые пункты и другие), которые можно найти по названию в поиске.<br>-   Фильтры для исключения дорог по классу: междугородние и федеральные трассы.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API поиска  <br>(Catalog APIs) | Добавлена поддержка типа хранилища [emptyDir](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir) в настройках процесса импорта (Kubernetes Importer job): см. блок параметров `emptyDir`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.41.0/charts/catalog-api/values.yaml). |
| 2ГИС Про  <br>(Pro API) | Добавлено кеширование данных. Для корректной работы настройте в политиках CORS (`nginx.ingress.kubernetes.io/cors-allow-headers`) разрешение на передачу заголовков `Cache-Control` и `Pragma`. |
| 2ГИС Про  <br>(Pro UI) | Для корректной работы сервиса обновите MapGL JS API до версии 1.61.0, а также данные для работы с новыми стилями. |
| 2ГИС Ситискан  <br>(CityLens Routes API) | <br><br>-   Добавлены обязательные параметры для использования RealtimeData API: имя базы данных PostgreSQL `routes.realtimeDataApi.postgres.database` и endpoint `routes.realtimeData.url`.<br>-   Удалён параметр `routes.features.proxyNaviKeyEnabled`.<br>-   Удалён параметр `routes.pro.mainTerritoryId`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.41.0/charts/citylens/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(Tiles API) | <br><br>-   Исправлена ошибка, из-за которой не запускалась миграция, если в момент релиза не требовался импорт данных.<br>-   Теперь значение параметра `consistencyLevelRead` для Apache Cassandra по умолчанию — `LOCAL_ONE`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.41.0/charts/tiles-api/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |
| API навигации  <br>(Navi-Front) | Удалён параметр для настройки таймаута для запросов `front.queryTimeouts`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.41.0/charts/navi-front/values.yaml). |
| 2ГИС Про  <br>(Pro API) | <br><br>-   Добавлена обработка пустых ячеек при загрузке файла в формате `.xlsx` с пользовательским набором данных.<br>-   Исправлена ошибка, когда при загрузке пользовательского набора данных предлагались недопустимые типы фильтров.<br>-   Исправлена ошибка сортировки атрибутов в виджетах с группировкой по двум уровням: теперь расположение атрибутов соответствует порядку, который настроил пользователь.<br><br> |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Добавлена возможность удалять главный файл `.shp` в форме загрузки пользовательского набора данных.<br>-   Добавлено предупреждение при изменении типа виджета, если используется группировка по двум уровням и новый тип виджета её не поддерживает.<br>-   Исправлено отображение значений в процентах на диаграммах, если используется группировка по двум уровням.<br>-   Теперь чекбокс **Показывать прочее** недоступен, если используется группировка по двум уровням или если выбран один из типов агрегации: **Среднее**, **Медиана**, **80-ый процентиль**, **95-ый процентиль** или **99-ый процентиль**.<br>-   Теперь в карточках **Новое в продукте** по умолчанию используется язык, выбранный в интерфейсе.<br>-   Исправлено поведение при переключении слоёв с разными способами визуализации: теперь настройки для каждого слоя переключаются независимо.<br>-   Исправлено отображение геофильтров, превью виджетов, всплывающих подсказок и попапов.<br>-   Исправлено округление чисел при использовании типа шкалы **Настраиваемая**.<br>-   Исправлена проблема при выборе неактивной территории при клике в карту.<br>-   Ускорено отображение точек с иконками на сценах дашборда.<br>-   Теперь слои с удалёнными или недоступными наборами данных скрываются в виджетах и в легенде.<br>-   Добавлено отображение предупреждений при загрузке пользовательского набора данных.<br>-   Исправлено дублирование категорий в форме создания виджета при выборе агрегирующего атрибута **Рейтинг** для набора данных **Фирмы**.<br>-   Исправлена ошибка с подстановкой неправильного типа агрегации при изменении атрибута.<br>-   Исправлена ошибка построения графика с областями с отрицательными значениями.<br><br> |
| 2ГИС Ситискан  <br>(CityLens Routes API) | В Планировщике задач:<br><br>-   Увеличено максимальное количество водителей на вкладке **Водители** до 100.<br>-   Изменён алгоритм расчёта процента выполнения задачи.<br>-   Улучшен поиск по водителям, территориям, проектам и задачам.<br>-   Теперь не отправляются повторные запросы к сервису навигации, если при редактировании задачи не меняются фильтры.<br>-   Исправлена работа фильтров при исключении дорог по классу дороги.<br>-   Исправлена обработка пустых ответов.<br>-   Исправлено архивирование территорий: теперь нельзя архивировать территории с активными проектами.<br>-   Исправлена передача списка фильтров в наборы данных для 2ГИС Про.<br><br> |
| 2ГИС Ситискан  <br>(CityLens Routes UI) | В Планировщике задач:<br><br>-   Теперь при открытии проекта на карте отображаются только задачи из этого проекта.<br>-   Теперь список задач автоматически обновляется после создания или редактирования задачи.<br>-   Теперь полигоны отображаются на карте при любом уровне масштабирования.<br>-   Исправлено отображение длинных названий проектов.<br><br> |

## 1.40.0

Дата релиза: 2025-06-27

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(Tiles API) | Добавлена возможность настраивать контекст безопасности для контейнеров и подов Kubernetes: см. параметры `containerSecurityContext` и `podSecurityContext` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.40.0/charts/tiles-api/values.yaml). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.60.0 по версию 1.61.0. |
| API навигации  <br>(Navi-Back) | <br><br>-   Добавлена возможность устанавливать таймауты для запросов: см. параметр `naviback.queryTimeouts`.<br>-   Добавлена возможность устанавливать период ожидания после потери связи с сервисом лицензий: см. параметр `license.additionalTimeAfterConnectionLost`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.40.0/charts/navi-back/values.yaml). |
| API навигации  <br>(Navi-Front) | <br><br>-   Теперь таймауты устаналиваются автоматически по аннотациям из Navi-Back.<br>-   Добавлена возможность добавлять произвольные заголовки в проксируемый запрос для автоматически сгенерированных locations: см. параметр `front.locationExtraProxyHeaders`.<br>-   Добавлен location для запросов `/isochrone`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.40.0/charts/navi-front/values.yaml). |
| 2ГИС Про  <br>(Pro API) | Добавлены новые функции для совместной работы над дашбордами:<br><br>-   Возможность выдавать совместный доступ на просмотр или редактирование дашборда другим пользователям.<br>-   Возможность отправлять копию дашборда.<br><br> |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Добавлена возможность выбирать на карте с помощью клика стандартные территории и использовать их в качестве геофильтров.<br>-   Добавлен параметр `ui.zenith.hasAdmDivsLayers`, который указывает на наличие векторных тайлов, необходимых для создания геофильтров по клику на карту.<br>-   Добавлена возможность указывать собственные названия для осей на графиках для линейчатой диаграммы, столбчатой диаграммы, гистограммы, линейного графика и графика с областями.<br>-   Добавлена поддержка нового формата для вывода диапазонов по годам в виджете **Легенда**.<br>-   Добавлена возможность использовать второй атрибут группировки для линейчатой диаграммы и столбчатой диаграммы, чтобы сравнивать значения сразу по двум параметрам.<br>-   Добавлен график распределения населения по полу и возрасту в виде пирамиды в результатах фильтрации для набора данных **Половозрастной состав населения**.<br>-   Добавлена возможность показывать и скрывать сразу все слои сцены одной кнопкой.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.40.0/charts/pro-ui/values.yaml). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| 2ГИС Про  <br>(Pro API) | <br><br>-   Исправлена ошибка при изменении фильтров в наборе данных, загруженном по API.<br>-   Исправлена ошибка с доступом к наборам данных в дашборде, которым поделились по ссылке.<br><br> |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Улучшен интерфейс для пользователей браузера Safari.<br>-   Виджеты без доступа к данным теперь явно сообщают об этом пользователю.<br>-   В логах теперь указывается версия приложения.<br>-   Увеличено время показа всех тултипов до 1 секунды.<br>-   Отображение легенды теперь соответствует выбранным атрибутам для группировки и уровню группировки.<br>-   Исправлена ошибка с удалением данных из пользовательского набора через интерфейс.<br>-   Изменена логика просмотра фреймов в наборах данных с фотоверификацией: теперь фреймы пролистываются в рамках трека, к которому они принадлежат.<br>-   Улучшено отображение столбцов в столбчатых диаграммах.<br><br> |
| 2ГИС Ситискан  <br>(CityLens API) | Удалены ограничения на проксирование запросов к CityLens Routes API через endpoint `/routes-api/*`: теперь все запросы будут проксироваться в CityLens Routes API, если установлен параметр `api.routesApiBaseUrl` в `values.yaml`. |
| 2ГИС Ситискан  <br>(CityLens Web) | Устранены причины ошибок `Invalid delay between points`. |

## 1.39.1

Дата релиза: 2025-06-17

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Добавлен вспомогательный сервис Distance Matrix Async Merger: см. обновлённое [описание архитектуры сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api).<br>-   Удалена группа параметров `rbac` для настройки использования RBAC.<br>-   Обновлён набор параметров для обозначения топиков во второстепенном дата-центре (если сервис настроен на работу в нескольких дата-центрах): см. группу параметров `multiDc.secondaryTopics`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.39.1/charts/navi-async-matrix/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Удалён сервис архивирования: параметр `dm.archiver` заменён на параметр `dm.merger` для настройки нового сервиса Distance Matrix Async Merger.<br>-   Удалены параметры `kafka.statusTopic` и `kafka.archiveTopic`.<br>-   Добавлены новые обязательные параметры `kafka.mergerStatusTopic` и `kafka.mergerTaskTopic`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.39.1/charts/navi-async-matrix/values.yaml) и обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |

## 1.39.0

Дата релиза: 2025-06-09

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.57.0 по версию 1.60.0. |
| API навигации | <br><br>-   Добавлена поддержка [TSP API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/overview). Чтобы начать работать с TSP API, [обновите сервис API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/keys) и установите новые сервисы VRP Task Manager и VRP Solver: см. [описание архитектуры сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#tsp-api) и [руководство по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi).<br>-   Добавлен новый тип навигации `route_planner` для работы Планировщика 2ГИС Ситискан. Теперь для установки сервисов навигации Navi-Back и Navi-Router для 2ГИС Ситискан необходимо передать им новый [файл правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file).<br>-   Добавлена возможность указывать часовой пояс в формате IANA для контейнера: см. параметр `timezone` в примерах values.yaml на GitHub для сервисов [Navi-Attractor](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/navi-attractor/values.yaml), [Navi-Back](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/navi-back/values.yaml) и [Navi-Router](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/navi-router/values.yaml).<br>-   Добавлена возможность выбирать формат логов для сервиса Navi-Castle: см. параметр `castle.logFormat` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/navi-castle/values.yaml).<br><br> |
| 2ГИС Про  <br>(Pro API) | Добавлена возможность настраивать контекст безопасности для подов Kubernetes: см. параметры `api.pod.podSecurityContext`, `permissions.pod.podSecurityContext` и `tasks.pod.podSecurityContext` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/pro-api/values.yaml). |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Добавлена поддержка тёмной темы в интерфейсе.<br>-   В URL приложения добавлен GET-параметр `lang`, который показывает текущий язык приложения. Вы можете использовать этот параметр, чтобы изменить язык.<br>-   Добавлена возможность отображать только дату (без времени) в поле типа `date` в тултипе и карточке объекта.<br>-   Добавлена возможность редактировать выборку (например, добавлять объекты в виде точек), если из выборки удалены все объекты.<br>-   Добавлена возможность выбирать сцену для добавления нового слоя, если у пользователя только один дашборд.<br>-   Добавлен новый тип виджета **Текстовый виджет** для отображения блоков с текстом на сценах дашборда.<br>-   Добавлен новый тип виджета **График с областями**: аналог линейного графика с заливкой области между линией и осями.<br>-   Теперь при наведении курсора на визуализацию агрегированных данных отображается тип агрегации.<br><br> |
| 2ГИС Ситискан  <br>(CityLens API) | <br><br>-   Добавлена возможность указывать endpoint CityLens Routes API, чтобы предоставить доступ мобильного приложения к CityLens Routes API: см. параметр `api.routesApiBaseUrl`.<br>-   Добавлена возможность настраивать задание, чтобы автоматически обновлять фильтры в 2ГИС Про перед установкой новой версии 2ГИС Ситискан: см. группу параметров `jobs.proFiltersUpdate`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/citylens/values.yaml). |
| 2ГИС Ситискан  <br>(CityLens Routes UI) | <br><br>-   Добавлена возможность подключать карты из внешних источников в форматах WMS и WMTS.<br>-   Добавлена поддержка темы карты и единая переменная `env.MAPGL_STYLE_ID` заменена на спикок переменных для разных тем: `env.MAPGL_STYLE_ID_GRAYSCALE`, `env.MAPGL_STYLE_ID_DAY`, `env.MAPGL_STYLE_ID_NIGHT` и `env.MAPGL_STYLE_ID_PASTEL`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.39.0/charts/citylens-routes-ui/values.yaml).<br>-   Удалён фильтр по территориям в списке задач.<br><br> |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(Tiles API) | Исправлена ошибка при обновлении образа сервиса Tiles API без обновления данных (если обновление данных необязательно для корректной работы сервиса в новой версии). |
| 2ГИС Про  <br>(Pro API) | <br><br>-   Исправлены ошибки при удалении объектов из пользовательского набора данных через интерфейс.<br>-   Исправлены ошибки при загрузке файлов, которые содержат столбцы с одинаковыми названиями.<br>-   Исправлены ошибки при отображении виджетов в демо-дашборде при регистрации нового пользователя.<br>-   Исправлены ошибки в работе дашбордов с доступом по ссылке после внесения изменений в слои.<br>-   Исправлены ошибки при поиске по рубрикам в Permissions UI.<br><br> |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Исправлены ошибки при перелёте камеры в дашбордах с доступом по ссылке.<br>-   Исправлены проблемы с всплывающими подсказками при настройке слоя, которые блокировали пролистывание.<br>-   Исправлены ошибки при загрузке GeoJSON-файлов, которые содержат даты с указанием часового пояса.<br>-   Улучшен процесс скрытия виджетов и настроек временной шкалы во время перетаскивания виджетов и использования полноэкранного режима.<br>-   Теперь при открытии новой сцены остаются открытыми только окно со списком слоёв или окно со списком сцен.<br>-   Теперь при создании виджета список значений атрибута группировки учитывает фильтры из слоя.<br>-   Теперь фирмы с одинаковым названием (например, филиалы одной организации) объединяются в фильтре по названию фирмы.<br><br> |
| 2ГИС Ситискан  <br>(CityLens Routes UI) | <br><br>-   Добавлена валидация формы территории.<br>-   Теперь списки проектов и территорий обновляются без перезагрузки страницы.<br>-   Теперь при открытии карточки задачи на карте открывается территория, для которой создана задача.<br><br> |

## 1.38.0

Дата релиза: 2025-04-29

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Navi-Back) | <br><br>-   Добавлена возможность получать более точные данные о пробках при построении длинных маршрутов (более 1 часа) с помощью прокси для API пробок: см. параметр `naviback.longForecastUrl`.<br>-   Добавлена возможность указывать таймаут для сервиса дорожных перекрытий: см. параметр `naviback.rtr.timeoutSeconds`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/navi-back/values.yaml). |
| API навигации  <br>(Navi-Router) | Добавлена возможность создавать резервные порты для сервиса: см. группу параметров `router.backupPorts` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/navi-router/values.yaml). |
| 2ГИС Про  <br>(Pro API) | <br><br>-   Добавлена возможность предоставлять доступ пользователю ко всем наборам данных в Permissions UI: см. параметр `permissions.settings.allowPermissionsToAnyAsset`.<br>-   Добавлена возможность предоставлять доступ к Pro UI всем пользователям: см. параметр `permissions.settings.default_permissions.open_pro_ui`.<br>-   Добавлена возможность настраивать набор прав по умолчанию для новых пользователей: см. группу параметров `permissions.settings.default_permissions`.<br>-   Добавлена поддержка нескольких узлов Elasticsearch: см. параметр `elastic.nodes`.<br>-   Добавлена поддержка контекстных фильтров при загрузке данных по API.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/pro-api/values.yaml). |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Параметр `authPlatformManagerHost` теперь необязателен.<br>-   Добавлена возможность настраивать, какое количество завершённых заданий нужно хранить: см. параметр `stylesImporter.successfulJobsHistoryLimit`.<br>-   Добавлена возможность создавать сцены для работы с разными сценариями аналитики данных в одном дашборде.<br>-   Добавлены новые функции временной шкалы:<br>    -   Возможность строить график с распределением количества объектов в зависимости от периода времени.<br>    -   Возможность указывать размер шага в месяцах и годах.<br>-   Теперь на главной странице отображаются три последних открытых дашборда.<br>-   Добавлены подписи для слоя с типом визуализации **Кластер**.<br>-   Добавлена возможность использовать экспоненциальный и пользовательский тип шкалы для отображения элементов на карте и в легенде.<br>-   Добавлена возможность использовать типы агрегации по медиане, 80-ому, 95-ому и 99-ому процентилю.<br>-   Добавлена возможность фильтровать данные по нажатию на виджет.<br>-   Добавлена возможность настраивать порядок слоёв в виджете Легенда.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/pro-ui/values.yaml). |
| 2ГИС Ситискан  <br>(CityLens Routes API) | <br><br>-   В Планировщике задач добавлены новые возможности:<br>    -   Группировать задачи по территориям и проектам.<br>    -   Создавать задачи с линейной геометрией (выбирать только нужные улицы).<br>-   Добавлены новые наборы данных в 2ГИС Про для отслеживания плановых и фактических объездов водителей.<br>-   Добавлена возможность включить расширенное логирование ошибок с информацией о запросе: см. параметр `routes.api.logging.extended`.<br>-   Добавлена возможность управлять авторизацией: см. параметр `routes.features.authorizationEnabled`.<br>-   Добавлена возможность управлять отправкой данных о задачах в 2ГИС Про: см. параметр `routes.features.tasksAssetEnabled` и группу параметров `routes.tasksAssetSettings`.<br>-   Добавлена возможность настраивать точность вычисления длины маршрута в метрах: см. параметр `routes.worker.routesSettings.routePointsMatchDistanceMeters`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/citylens/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(Tiles API) | Теперь для доступа к Tiles API используются отдельные сервисные токены для векторных и растровых данных. Параметр `proxy.access.token` заменён на следующие параметры:<br><br>-   `proxy.access.vector.token` для доступа к векторным данным;<br>-   `proxy.access.raster.token` для доступа к растровым данным.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/tiles-api/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |
| 2ГИС Про  <br>(Pro API) | <br><br>-   Минимальная поддерживаемая версия PostgreSQL обновлена до 15.<br>-   Изменены метки (labels) в `tasks-api/deployment-worker.yaml`. Необходимо удалить и снова установить `tasks-worker`.<br>-   Изменён способ указания адреса хоста и порта Elasticsearch: параметры `elastic.host` и `elastic.port` заменены на `elastic.nodes`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.38.0/charts/pro-api/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |
| 2ГИС Ситискан  <br>(CityLens Routes UI) | Удалён параметр `env.SSO_PROXY_ENABLED`. |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| 2ГИС Про  <br>(Pro API) | <br><br>-   Отключено автоматическое удаление пользователей, которые были неактивны 180 дней и более.<br>-   Исправлена ошибка с обработкой мультиязычного названия группы атрибутов при отправке данных по API.<br>-   Исправлена ошибка с потерей данных, отправленных по API.<br>-   Исправлена ошибка при изменении фильтров набора данных, загруженного по API.<br>-   Исправлена ошибка при создании набора данных из CSV-файла с разделителем в виде точки с запятой (`;`).<br>-   Исправлено добавление фильтров, в значении которых есть запятая.<br><br> |
| 2ГИС Про  <br>(Pro UI) | <br><br>-   Исправлена работа опции «Показывать пустые диапазоны» при редактировании виджета.<br>-   Исправлено автоматическое сокращение длинного имени слоя в списке слоев на дашборде с доступом по ссылке.<br>-   Исправлено обновление визуализации точками при использовании геофильтров и отображение значений в легенде.<br>-   Исправлено переименование виджета по двойному клику и автоматическое сокращение имени виджета.<br>-   Исправлены ошибки локализации виджетов.<br>-   Исправлено падение при попытке отредактировать виджет, для которого нет данных.<br>-   Исправлено обновление токена авторизации при активном `refresh_token`.<br>-   Исправлена ошибка вывода данных о количестве этажей в визуализации H3.<br>-   Исправлено отображение тултипа при наведении на иконку точки.<br>-   Исправлено позиционирование карты при работе со слоями с типом визуализации **Зоны доступности**.<br>-   Исправлено отображение геометрий при создании слоя.<br><br> |
| 2ГИС Ситискан  <br>(CityLens Routes API) | Оптимизировано хранение и возвращение геометрии маршрута. |

## 1.37.1

Дата релиза: 2025-04-10

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Добавили возможность подключаться к дополнительным хостам PostgreSQL: см. параметр `db.extraHosts`.<br>-   Добавили возможность настраивать периодичность очистки результатов в базе данных: см. параметры `db.expirationSec` и `db.expirationPeriodSec`.<br>-   Добавили возможность настраивать период очистки результатов в S3-совместимом хранилище: см. параметр `s3.expirationDays`.<br>-   Добавили отдельный endpoint для скачивания результатов напрямую из сервиса: `/download/{task_id}?key={key}`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.37.1/charts/navi-async-matrix/values.yaml). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(Floors API) | Сервис Floors API удалён. Теперь данные этажных планов поставляются в составе векторных тайлов, отдельный сервис устанавливать не нужно. |
| API карт  <br>(MapGL JS API) | Удалена переменная окружения `env.MAPGL_FLOORSSERVER`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.37.1/charts/mapgl-js-api/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-mapgl-js-api). |
| 2ГИС Ситискан | Изменены имена переменных окружения для установки CityLens Routes UI:<br><br>-   `env.PLATFORM_MANAGER_API_URL` переименован в `env.SSO_API_URL`;<br>-   `env.PLATFORM_MANAGER_CLIENT_ID` переименован в `env.SSO_CLIENT_ID`;<br>-   `env.PLATFORM_MANAGER_CLIENT_SECRET` переименован в `env.SSO_CLIENT_SECRET`;<br>-   `env.PLATFORM_MANAGER_SCOPE` переименован в `env.SSO_SCOPE`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.37.1/charts/citylens-routes-ui/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-ui). |
| API навигации  <br>(Distance Matrix Async API) | Настройки `dm.archiver`, `rbac.create` и `serviceAccount.create` теперь обязательны для построения любых типов маршрутов (автомобильных и грузовых). См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.37.1/charts/navi-async-matrix/values.yaml), а также обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |

## 1.37.0

Дата релиза: 2025-03-27

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | <br><br>-   Добавлена возможность отключать проверку прав доступа для дашбордов, доступных по ссылке: см. параметр `api.settings.auth.skipShareLinksPermissionsCheck`.<br>-   Добавлена возможность указывать ID датацентра для установки сервиса: см. параметр `api.settings.dataCenterId`. Это может быть полезно для корректного запуска фоновых задач. Если для всех задач используется один датацентр, параметр не используется.<br>-   Поддерживаемая версия Elasticsearch обновлена до 8.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.37.0/charts/pro-api/values.yaml). |
| Catalog APIs | <br><br>-   Добавлена возможность искать компании по ФИАС-коду: см. метод `/3.0/items/byfias`.<br>-   Способы поиска компаний по ИНН, торговой лицензии и обслуживаемому зданию вынесены в отдельные методы `/3.0/items/byitin`, `/3.0/items/bytradelicense` и `/3.0/items/byservicing` соответственно.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | <br><br>-   Добавлены настройки микросервиса для управления фоновыми задачами: см. группу параметров `tasks.settings`. Микросервис по умолчанию включен (`tasks.settings.enabled: true`).<br>-   Добавлены обязательные настройки для доступа к базам данных PostgreSQL для микросервисов управления фоновыми задачами и правами доступа: см. группы параметров `postgres.tasks` и `postgres.permissions` соответственно.<br>-   Изменён формат обязательных параметров для Elasticsearch:<br>    -   Изменён формат указания хоста и порта: теперь хост и порт указываются в отдельных параметрах `elastic.host` и `elastic.port` соответственно.<br>    -   Удалён параметр `elastic.credentials`. Для указания имени пользователя и пароля используйте новые параметры `elastic.username` и `elastic.password` соответственно.<br>    -   Добавлена возможность настроить доступ по HTTPS: см. обязательный параметр `elastic.secure`.<br>-   Теперь значение переменной `tasksApi.useForLayerDataPreparation` по умолчанию — `true`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.37.0/charts/pro-api/values.yaml). |
| Pro UI | Обновлёна схема конфигурации приложения и процесс её верификации. В случае ошибок в конфигурации работа приложения будет остановлена. |

## 1.36.0

Дата релиза: 2025-03-11

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | <br><br>-   Добавлена возможность указывать уровень логирования: см. параметр `license.log.level`.<br>-   Добавлена возможность указывать формат логов: см. параметр `license.log.format`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.36.0/charts/license/values.yaml). |
| Сервис API-ключей | Добавлена возможность указывать [tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) в Kubernetes: см. параметры `import.tolerations` и `migrate.tolerations`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.36.0/charts/keys/values.yaml). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.56.0 по версию 1.57.0. |
| API карт  <br>(Styles API) | Добавлена возможность указывать [tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) в Kubernetes: см. параметр `migrate.tolerations`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.36.0/charts/styles-api/values.yaml). |
| API поиска  <br>(Catalog APIs) | Добавлена возможность указывать [tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) в Kubernetes: см. параметр `importer.tolerations`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.36.0/charts/catalog-api/values.yaml). |
| API навигации  <br>(Navi-Router) | Добавлена возможность указывать сервисный токен для сохранения статистики использования Routing API: см. параметр `keys.apis.routing-api`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.36.0/charts/navi-router/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-router). |
| Pro API | Добавлена возможность указывать [tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) в Kubernetes: см. параметр `assetImporter.tolerations`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.36.0/charts/pro-api/values.yaml). |
| 2ГИС Ситискан  <br>(Routes UI) | Добавлена поддержка дополнительной проверки ключа PKCE (Proof Key for Code Exchange) для аутентификации OIDC (OpenID Connect). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Удалена возможность настраивать Redis в конфигурационном файле. Если вы использовали экземпляр Redis, настроенный в конфигурационном файле, перед обновлением версии сервиса API-ключей настройте внешний экземпляр Redis и перенесите на него рабочие нагрузки. См. [руководство по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Исправлено отображение года окончания лицензии при запросе статуса и в логах: теперь отображается полный год вместо двух последних цифр. |

## 1.35.0

Дата релиза: 2025-02-26

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   Обновлён Node.js до версии 22.<br>-   Добавлен параметр для включения режима единого партнёра, к которому привязаны все пользователи, при использовании внешнего провайдера для аутентификации OIDC (OpenID Connect): см. параметр `api.oidc.enableSinglePartnerMode`.<br>-   Добавлен параметр для включения внешнего провайдера OIDC без доступа к управлению пользователями: см. параметр `api.oidc.enableExternalProvider`.<br>-   Добавлена возможность задавать ограничение размера истории невыполненных cron-заданий: см. параметр `cron.failedJobsHistoryLimit`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/keys/values.yaml). |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.55.0 по версию 1.56.0. |
| API карт  <br>(Styles API) | <br><br>-   Добавлен параметр, который задаёт регион S3-совместимого хранилища: см. параметр `s3.region`.<br>-   Добавлена возможность подключения к S3-совместимому хранилищу по HTTPS: см. параметры `s3.secure` и `s3.verifySsl`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/styles-api/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles-api). |
| API карт  <br>(Tilegen API) | Добавлен новый сервис Tilegen API для создания векторных тайлов из пользовательских данных. См. [обновлённое описание архитектуры сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) и инструкцию по установке Tilegen API. |
| API навигации  <br>(Navi-Castle,  <br>Navi-Restrictions) | Добавлена возможность задавать ограничение размера истории невыполненных cron-заданий: см. параметр `cron.failedJobsHistoryLimit` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/navi-castle/values.yaml) (пример для Navi-Castle), а также см. обновлённые [конфигурационные файлы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi). |
| API навигации  <br>(Navi-Router) | <br><br>-   Добавлен параметр, который задаёт задержку времени перед завершением контейнера: см. параметр `preStopDelay`.<br>-   Добавлен параметр, который задаёт грейс-период в Kubernetes: см. параметр `terminationGracePeriodSeconds`.<br>-   Добавлена возможность указывать название поля в логах: см. параметр `router.logMessageField`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/navi-router/values.yaml). |
| API навигации  <br>(Navi-Front) | <br><br>-   Добавлена возможность указывать список дополнительных sidecar-контейнеров: см. параметр `sidecars`.<br>-   Добавлена поддержка мультимодального сервиса навигации: см. блок параметров `front.multimod`.<br>-   Добавлена возможность задавать настройки keepalive-соединения: см. параметр `front.keepalive`.<br>-   Добавлена возможность добавлять несколько сервисов в пространство имён: см. параметр `navigroup`.<br>-   Добавлен блок для настройки nginx: см. блок параметров `nginx`.<br>-   Добавлена возможность переопределять значения местоположений по умолчанию: см. параметры `locationBlock`, `carroutingLocation`, `distMatrixCtxLocation`, `hullLocation` и `multimodLocation`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/navi-front/values.yaml). |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Добавлена поддержка построения маршрутов для грузового транспорта. Чтобы использовать этот тип навигации, укажите соответствующее правило в файле `rules.yaml`, установите отдельный сервис Navi-Attractor и укажите в файле `values.yaml` для Distance Matrix Async API блоки настроек `dm.archiver.enabled`, `rbac`, `serviceAccount`, `kafka.taskTopicRules`, `kafka.attractTopicRules`, а также параметр `keys.truckToken`. См. [инструкции по установке сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi).<br>-   Добавлен параметр, который задаёт регион S3-совместимого хранилища: см. параметр `s3.region`.<br>-   Добавлен блок для настройки работы Kafka в нескольких дата-центрах (создания multi-DC архитектуры): см. блок параметров `multiDc`.<br>-   Добавлены новые топики Kafka:<br>    -   Топик для получения результатов задач Navi-Attractor: см. параметр `kafka.attractTopic`.<br>    -   Топик для получения результатов задач типа oneToMany: см. параметр `kafka.oneToManyTopic`.<br>    -   Топик для интеграции с сервисом VRP: см. параметр `kafka.vrpStatusTopic`.<br>-   Добавлена возможность указывать тип транспорта для построения маршрутов (автомобильных или грузовых) в топиках, в которые сервис Distance Matrix Async API направляет запросы: см. параметр `kafka.taskTopicRules.type`.<br>-   Добавлен блок для настройки правил для соотнесения типов запросов с топиками задач Navi-Attractor: см. блок параметров `kafka.attractTopicRules`.<br>-   Добавлен параметр для указания сервисного токена для грузовых маршрутов: см. параметр `keys.truckToken`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/navi-async-matrix/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |
| Pro API | <br><br>-   Добавлена возможность указывать количество реплик для пода Permissions API: см. параметр `permissions.pod.replicaCount`.<br>-   Добавлены новые параметры для настройки cron-задания для импорта данных:<br>    -   Добавлена возможность указывать Kubernetes Secrets для доступа к реестру Docker, в котором находятся образы сервисов: см. параметр `assetImporter.settings.imagePullSecrets`.<br>    -   Добавлена возможность задавать время жизни для выполненных cron-заданий в Kubernetes: см. параметр `assetImporter.settings.ttlSecondsAfterFinished`.<br>    -   Добавлена возможность задавать ограничение размера истории невыполненных cron-заданий: см. параметр `assetImporter.failedJobsHistoryLimit`.<br>-   Добавлена возможность автоматического создания топиков Kafka: см. параметр `kafka.createTopics`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/pro-api/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |
| Pro UI | <br><br>-   Обновлён конфигурационный файл:<br>    <br>    -   Добавлена возможность указывать бренд в Platform Manager: см. параметр `ui.auth.brand`.<br>    -   Добавлена возможность работать с пользовательскими тайлами: см. блок параметров `ui.zenith`.<br>    <br>    См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/pro-ui/values.yaml).<br>-   Добавлена возможность настраивать список атрибутов данных в краткой справке (в тултипе), появляющейся при наведении курсора на элемент на карте.<br>-   Добавлена возможность открывать бессрочный доступ к просмотру дашборда по ссылке, а также открывать доступ незарегистрированным пользователям.<br><br> |
| 2ГИС Ситискан | <br><br>-   Добавлена возможность указывать настройки CityLens Routes API: см. блок параметров `routes`.<br>-   Добавлена поддержка отображения информации о водителях от провайдера OIDC из ​​CityLens Web и наборов данных **Кадры** и **Водители** в 2ГИС Про: см. параметр `api.auth.storeOIDCUserinfoFields`.<br>-   Добавлена возможность указывать протокол безопасности в Kafka: см. параметр `kafka.securityProtocol`.<br>-   Добавлена возможность настраивать аутентификацию SASL (Simple Authentication and Security Layer) в Kafka: см. параметр `kafka.saslMechanism`.<br>-   Добавлен параметр для указания ID набора данных для загрузки объектов: см. параметр `pro.objectsAssetId`.<br>-   Добавлен сервис Detection Localizer для локализации распознанных объектов (набор данных **Объекты** в 2ГИС Про): см. блок параметров `worker.detectionLocalizer`. Если вы добавляете этот блок, убедитесь, что в конфигурационный файл добавлен параметр `kafka.topics.objectsLifecycle`, а в топике `kafka.topics.proObjects` указан набор данных **Объекты** в 2ГИС Про.<br>-   Добавлен контроллер жизненного цикла Lifecycle Controller: см. блок параметров `worker.lifecycleController`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/citylens/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |
| Менеджер Платформы | <br><br>-   Добавлен сервис Styles API на страницу мониторинга (Status Page).<br>-   Обновлён конфигурационный файл:<br>    <br>    -   Добавлен параметр для настройки статусов в Styles API: см. параметр `ui.status.mapStyles`.<br>    -   Добавлена возможность указывать домены, на которые разрешён редирект со страницы аутентификации (`/signup`) в Менеджере Платформы после завершения аутентификации: см. параметр `ui.redirectSafeDomains`.<br>    -   Добавлена возможность настраивать аутентификацию OIDC в приложении: см. блок параметров `ui.oauth`.<br>    -   Добавлен параметр, который задаёт URL-адрес хоста сервиса API-ключей: см. параметр `ui.platform.api.url`.<br>    -   Добавлены параметры для настройки Ingress: см. параметры `ui.ingress.className`, `ui.ingress.hosts` и `ui.ingress.tls`.<br>    <br>    См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/platform/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform).<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Navi-Front,  <br>Navi-Router) | Обновлена структура конфигурационного файла: параметры политик масштабирования `hpa.scaleDownStabilizationWindowSeconds` и `hpa.scaleUpStabilizationWindowSeconds` переименованы в `hpa.scaleUp` и `hpa.scaleDown`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/navi-front/values.yaml) (пример для Navi-Front). |
| API навигации  <br>(Distance Matrix Async API) | <br><br>-   Добавлена поддержка построения маршрутов для грузового транспорта и изменена схема установки Distance Matrix Async API, в том числе для автомобильных маршрутов. Чтобы продолжить использовать Distance Matrix Async API для построения маршрутов для автомобилей, укажите соответствующее правило в файле `rules.yaml`, установите отдельный сервис Navi-Attractor и укажите в файле `values.yaml` блоки настроек `kafka.taskTopicRules` и `kafka.attractTopicRules`. См. [обновлённое описание архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation) и [инструкцию по установке сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi).<br>-   Если вы используете базы данных PostgreSQL для Distance Matrix Async API с публичными схемами, обновите типы статусов задачи, выполнив запросы:<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'ATTRACT_PUSHED'`;<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'ATTRACT_READY';`<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'ATTRACT_PROCESSED';`<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'ONE_TO_MANY_PUSHED';`<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'ONE_TO_MANY_READY';`<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'MERGER_PUSHED';`<br>    -   `ALTER TYPE public."statusvalues" ADD VALUE 'MERGER_IN_PROGRESS';`<br><br> |
| Pro API | Обновлена структура конфигурационного файла:<br><br>-   Удалён параметр `api.settings.allowAnyOrigin` для настройки политик CORS и заменён на `api.settings.corsOrigins`.<br>-   Удалён параметр `assetImporter.enabled`, теперь для настройки cron-заданий для импорта данных используется обязательный блок параметров `assetImporter`.<br>-   Удалён параметр `api.openApi.servers`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/pro-api/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |
| Pro UI | <br><br>-   Для работы с пользовательскими тайлами обновите версию MapGL JS API до версии 1.54.1 или выше.<br>-   Удалено значение `ugc` параметра `ui.auth.oAuthProvider`. Новые доступные значения: `keycloak` (deprecated) и `openid`.<br>-   Удалён параметр для ограничения размера истории выполненных cron-заданий `stylesImporter.successfulJobsHistoryLimit`.<br>-   Удалён параметр `ui.auth.userDataApiUrl` и заменён на параметр `ui.auth.platformManagerHost`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/pro-ui/values.yaml). |
| 2ГИС Ситискан | <br><br>-   Теперь для работы 2ГИС Ситискан требуется установить сервисы CityLens Routes API, CityLens Routes worker и CityLens Routes UI. См. [обновлённое описание архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/architecture/citylens-architecture) и [инструкцию по установке 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation).<br>-   Перед обновлением версии подготовьте базу данных PostgreSQL для 2ГИС Ситискан и обновите все значения в столбце `localization_status`, выполнив запрос:  <br>    `UPDATE tracks SET localization_status = 2006;`<br>-   Добавлены обязательные параметры для настройки CityLens Routes API:<br>    -   Имя БД PostgreSQL: см. параметр `routes.postgres.database`.<br>    -   Имя БД PostgreSQL для доступа hangfire (Планировщика задач): см. параметр `routes.hangfire.postgres.database`.<br>    -   URL для интеграции API навигации: см. параметр `routes.navi.url`.<br>-   Удалён параметр `worker.reporterProTracks.enabled` и заменён на параметр `worker.reporterPro.enabled` для включения интеграции сервиса с 2ГИС Про.<br>-   Удалён блок параметров `reporters` и заменён на следующие параметры:<br>    -   Настройка источников для локализации детекций: см. параметр `worker.reporterPro.predictors`.<br>    -   Лимит времени, после которого трек будет считаться загруженным: см. параметр `worker.reporterPro.trackTimeoutDays`.<br>-   Добавлен обязательный топик Kafka для синхронизации Detection Localizer с 2ГИС Про: см. параметр `kafka.topics.proObjects`.<br>-   Добавлен обязательный топик Kafka для событий жизненного цикла объектов: см. параметр `kafka.topics.objectsLifecycle`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/citylens/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-citylens-api). |
| Менеджер Платформы | Теперь список доступных песочниц в приложении задаётся с помощью параметра `ui.playgrounds`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/platform/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-platform). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | <br><br>-   Добавлена поддержка мультиязычности в API для [загрузки данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload).<br>-   Теперь при загрузке пользовательского набора данных координаты объектов сохраняются в их карточках.<br>-   Теперь для подключения к PostgreSQL в режиме read-only (только для чтения) используется пароль, указанный в параметре `postgres.api.ro.password`. Если он не указан, то используется пароль, указанный в параметре `postgres.api.rw.password`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.35.0/charts/pro-api/values.yaml).<br><br> |
| Pro UI | <br><br>-   Исправлена ошибка отображения виджетов на сетке экрана.<br>-   Добавлена возможность отображать значения в процентах в легенде для всех виджетов (поле **Значения в процентах**).<br>-   Добавлена возможность выбирать до 30 организаций в фильтре **Фирмы** (поиск организации по названию) при создании выборки данных.<br><br> |
| Менеджер Платформы | <br><br>-   Исправлен код ошибки при построении маршрута в песочнице Routing API, если между точками не найден маршрут.<br>-   Обновлён интерфейс Менеджера Платформы:<br>    -   Обновлены изображения на превью песочниц на странице **Песочницы**.<br>    -   Теперь нельзя изменить адрес электронной почты пользователя на странице **Профиль**.<br>    -   Перенесены поля **Страна** и **Город** в раздел **Компания** на странице **Профиль**.<br>    -   Скрыты ссылки на Пользовательское соглашение.<br><br> |

## 1.34.0

Дата релиза: 2025-01-27

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Обновлена структура конфигурационного файла:<br><br>-   Добавлена поддержка TLS для подключения к Kafka: см. блок `kafka.tls` для настройки TLS.<br>-   Добавлена возможность указывать протокол безопасности в Kafka: см. параметр `kafka.securityProtocol`.<br>-   Добавлена возможность настраивать аутентификацию SASL (Simple Authentication and Security Layer) в Kafka: см. параметры `kafka.saslMechanism`, `kafka.username` и `kafka.password`.<br>-   Добавлена возможность настраивать аутентификацию OIDC (OpenID Connect): см. блок `api.oidc`.<br>-   Добавлена поддержка подключения к PostgreSQL с нескольких хостов.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.34.0/charts/keys/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys). |
| API навигации  <br>(Navi-Back) | Добавлена возможность настраивать расчётное время прибытия (ETA): см. параметр `naviback.etaScheduleIndex.etaScheduleNodes` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.34.0/charts/navi-back/values.yaml). |
| API навигации  <br>(Navi-Castle) | Обновлена структура конфигурационного файла:<br><br>-   Добавлена возможность указывать проекты для исключения: см. параметр `castle.excludeProjects`.<br>-   Добавлена возможность указывать уровень логирования: см. параметр `castle.logLevel`.<br>-   Добавлена возможность настраивать срок хранения данных: см. блок `castle.storePeriod`.<br>-   Добавлена возможность включать заголовок с именем узла (X-Node): см. параметр `nginx.nodeHeader`.<br>-   Добавлена поддержка [Ephemeral Persistent Volumes](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/) и возможность указывать тип хранилища: см. параметр `persistentVolume.type`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.34.0/charts/navi-castle/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-castle). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   Затронута обратная совместимость версий сервиса API-ключей. Если вы планируете обновить сервис до следующих версий, сначала обновите его до текущей версии (1.34.0).<br>-   Если вы планируете обновление любых сервисов навигации, сначала обновите сервис API-ключей.<br>-   Добавлен единый сервис для построения маршрутов Routing API. При обновлении сервиса API-ключей выполняется миграция данных и активируется доступ к сервису Routing API для ключей, которые используются для доступа к Directions API, Pairs Directions API и Truck Directions API.<br>-   Теперь ID группы Kafka задаётся через переменную окружения `KEYS_KAFKA_MAIN_GROUP_ID`.<br>-   Обновлена структура конфигурационного файла: параметры `kafka.audit.bootstrapServers`, `kafka.audit.username` и `kafka.audit.password` перенесены из блока настроек `audit` и переименованы в `kafka.bootstrapServers`, `kafka.username` и `kafka.password`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.34.0/charts/keys/values.yaml).<br><br> |
| API навигации  <br>(Navi-Back) | Добавлена поддержка нового формата данных. Прошлый формат перестанет поддерживаться через 90 дней. Обновите сервис Navi-Back до текущей версии (1.34.0), чтобы продолжать получать актуальные навигационные данные. |
| API навигации  <br>(Navi-Castle) | Обновлена структура конфигурационного файла:<br><br>-   Параметр `castle.restrictions.host` для базового URL Restrictions API переименован в `castle.restrictions.url`. Теперь параметр по умолчанию имеет пустое значение.<br>-   Теперь параметр `persistentVolume.storageClass` по умолчанию имеет пустое значение.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.34.0/charts/navi-castle/values.yaml). |
| API навигации  <br>(Navi-Router) | Добавлен новый обязательный сервисный токен `keys.apis.routing-api` для отправки запросов к Routing API (`/routing/7.0.0`). См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.34.0/charts/navi-router/values.yaml). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Команда `keysctl import` для импорта данных в On-Premise теперь выдаёт ошибку, если в данных есть невалидные сегменты. |
| Catalog APIs | Улучшен процесс импорта данных:<br><br>-   Теперь импорт выполняется для каждого проекта в своей транзакции.<br>-   При кратковременной потере соединения с базой данных импорт продолжается без ошибок.<br><br> |

## 1.33.1

Дата релиза: 2025-01-09

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт,  <br>API поиска,  <br>прокси для API пробок | Исправлены ошибки при запуске Floors API, Search API и прокси для API пробок от имени непривелигированного пользователя. |

## 1.33.0

Дата релиза: 2024-12-27

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт | <br><br>-   См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) MapGL JS API с версии 1.53.0 по версию 1.55.0.<br>-   Для MapGL JS API и Floors API обновлена структура конфигурационного файла:<br>    -   Добавлена возможность добавлять сервисы в переменные среды в Kubernetes: см. параметр `enableServiceLinks`.<br>    -   Добавлена возможность указывать грейс-период в Kubernetes: см. параметр `terminationGracePeriodSeconds`.<br><br>См. [примеры values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.33.0/charts/mapgl-js-api/values.yaml) (пример для MapGL JS API). |
| API поиска  <br>(Search API) | <br><br>-   Добавлена возможность добавлять сервисы в переменные среды в Kubernetes: см. параметр `enableServiceLinks`.<br>-   Добавлена возможность указывать грейс-период в Kubernetes: см. параметр `terminationGracePeriodSeconds`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.33.0/charts/search-api/values.yaml). |
| API навигации | Для Navi-Castle и Navi-Front добавлена возможность добавлять сервисы в переменные среды в Kubernetes: см. параметр `enableServiceLinks`. См. [примеры values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.33.0/charts/navi-castle/values.yaml) (пример для Navi-Castle). |
| 2ГИС Ситискан | <br><br>-   Добавлена поддержка [Map Matching API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/map-matching/overview) для треков и кадров: см. блок настроек `worker.mapMatcher`.<br>-   Добавлена возможность указывать максимальное количество дополнительных соединений в пуле: см. параметр `web.pgPoolMaxOverflow`.<br>-   Добавлена возможность указывать таймаут в Kafka: см. параметр `kafka.produceTimeoutSeconds`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.33.0/charts/citylens/values.yaml). |
| Прокси для API пробок | <br><br>-   Добавлена возможность добавлять сервисы в переменные среды в Kubernetes: см. параметр `enableServiceLinks`.<br>-   Добавлена возможность указывать грейс-период в Kubernetes: см. параметр `terminationGracePeriodSeconds`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.33.0/charts/traffic-proxy/values.yaml). |
| Администрирование | Добавлена инструкция по [чистке старых данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/overview/lifecycle#data-cleanup) в хранилище. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Обновлена структура конфигурационного файла:<br><br>-   Удалён параметр `permissions.settings.enabled`, теперь для использования Permissions API обязательно указывать параметр `permissions.settings.auth.apiKey`.<br>-   Параметры `postgres.connectionString`, `postgres.connectionStringReadonly`, `postgres.password` заменены на блоки настроек `postgres.api.rw` и `postgres.api.ro`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.33.0/charts/pro-api/values.yaml), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| 2ГИС Ситискан | Улучшена точность расстояний в км, пройденных водителем, в наборе данных **Водители** в Про. |

## 1.32.0

Дата релиза: 2024-11-28

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Добавлена поддержка TLS для подключения к PostgreSQL: см. блоки настроек `postgres.rw.tls` и `postgres.ro.tls` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.32.0/charts/keys/values.yaml). |
| Catalog APIs | Добавлена поддержка настройки политик безопасности для подов: см. параметр `podSecurityContext` в [примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.32.0/charts/catalog-api/values.yaml). |
| Pro UI | <br><br>-   Добавлена возможность [создавать дашборды](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create) вместо групп слоёв.<br>-   Добавлена возможность создавать [виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview) на дашбордах с различными типами графиков для визуализации выборок данных.<br>-   Добавлена возможность до создания слоя во время работы с набором данных [просматривать данные в виде их реальных геометрий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#getting-started): линий и полигонов.<br>-   Добавлено отображение тумана и неба на карте и возможность установить больший угол наклона карты.<br><br> |
| Pro API | <br><br>-   Добавлена возможность загружать файлы с данными с форматом даты и времени `YYYY-MM-DD HH:MM:SS`.<br>-   Добавлена возможность просматривать дашборд, которым поделились по ссылке, без авторизации в Про.<br>-   Добавлена поддержка PostgreSQL 15.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Tiles API | Обновлена структура конфигурационного файла:<br><br>-   параметр `proxy.access.bss.enabled` переименован в `proxy.access.stat.enabled`,<br>-   параметр `proxy.access.bss.url` переименован в `proxy.access.stat.url`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.32.0/charts/tiles-api/values.yaml). |
| Pro UI | Группы слоёв заменены на дашборды с таким же ID. Теперь управлять слоями можно только в рамках дашборда. |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | <br><br>-   Исправлена ошибка, появляющаяся при обновлении фильтров при параллельных запросах.<br>-   Запрещено добавление прав на все территории (`*`) одновременно с определёнными территориями в Permission UI.<br>-   Улучшен процесс импорта данных:<br>    -   Исправлена ошибка при падении импорта данных из-за большого количества файлов в S3-совместимом хранилище.<br>    -   Добавлена проверка доступности всех S3-совместимых хранилищ перед стартом импорта данных в режиме scheduler.<br>    -   Добавлен лимит на количество упавших заданий для импорта данных.<br><br> |
| Pro UI | <br><br>-   Обновлена структура основных вкладок в меню слева: удалена вкладка **Слои** и добавлена вкладка **Дашборды**.<br>-   Обновлено меню и добавлено отображение ID наборов данных, загруженных по API, на вкладке **Данные**.<br>-   Прекращена поставка иммерсивных моделей в сборку On-Premise.<br>-   В диалоговом окне настройки параметров [агрегации данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/aggregation):<br>    -   Добавлена возможность перемещать параметры.<br>    -   Исправлен механизм выбора доступных атрибутов.<br><br> |
| 2ГИС Ситискан | Улучшена стабильность загрузки кадров для мобильного приложения. |

## 1.31.0

Дата релиза: 2024-11-07

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.51.0 по версию 1.53.0. |
| API карт  <br>(Floors API) | Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps). |
| API навигации  <br>(Navi-Back) | Добавлена возможность настраивать следующие значения:<br><br>-   пороговое значение использования памяти, при котором происходит очистка кеша, в параметре `naviback.clearCacheThreshold`;<br>-   временные интервалы между обновлениями движка в параметре `naviback.clearCacheThreshold`.<br><br>Подробнее см. в [примерe values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.31.0/charts/navi-back/values.yaml). |

## 1.30.0

Дата релиза: 2024-10-24

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   Добавлен сервис FreeRoam API для режима свободной навигации без маршрута.<br>-   Добавлен рабочий процесс `dispatcher` для отправки аудит-логов в Kafka через таблицу и cron-задача `cleaner` для очистки отправленных записей из таблицы с аудит-логами. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.30.0/charts/keys/values.yaml).<br>-   Добавлены метрики количества созданных аудит-логов `keys_audit_occurred_events_total` и количества отправленных в Kafka аудит-логов `keys_audit_delivered_events_total`.<br><br> |
| Tiles API | Добавлен параметр `region`, который задаёт регион хранилища артефактов установки. См. блок настроек `dgctlStorage` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api). |
| Прокси для API пробок | Добавлена возможность:<br><br>-   настраивать рабочие процессы: см. блок настроек `worker`;<br>-   настраивать логирование: см. блок настроек `log`;<br>-   настраивать таймаут для запросов: см. параметр `keepaliveTimeout`;<br>-   добавлять пользовательские блоки `location` и `server`.<br><br>См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy). |
| Pro API | <br><br>-   Добавлен блок настроек `api.settings.layerGeneration` и параметр `isochroneLayerMaxPointsCount` для ограничения построения изохронов в зависимости от количества точек в слое.<br>-   Добавлен параметр `kafka.useReplicaTopics` для использования реплики топика, если создано несколько кластеров Kafka.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.30.0/charts/pro-api/values.yaml). |
| 2ГИС Ситискан | Добавлен параметр `web.pgPoolSize` для настройки размера пула соединений. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.30.0/charts/citylens/values.yaml#L281). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Обновлена структура конфигурационного файла:<br><br>-   параметр имени сервиса `appName` перенесён из блока настроек `api.pod` в группу блоков `api`;<br>-   параметры `enableUserAssetsImporter` и `enableAssetsStreaming` перенесены в блок настроек `api.settings.backgroundJobs`;<br>-   параметр `permissionsApiKey` переименован в `apiKey` и перенесён в блок настроек `permissions.setting.auth`.<br><br>См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.30.0/charts/pro-api/values.yaml). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Добавлено автоматическое создание пустой группы слоёв для новых пользователей, если включена автоматическая регистрация. |
| 2ГИС Ситискан | <br><br>-   Улучшен механизм проверки и обработки EXIF-изображений.<br>-   Добавлено поле **Версия приложения** в карточки кадров из набора данных **Кадры** в Про.<br><br> |

## 1.29.0

Дата релиза: 2024-10-02

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Добавлен параметр `region`, который задаёт регион хранилища артефактов установки и хранилища для состояний сервиса лицензий. См. блоки настроек `dgctlStorage` и `persistence` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license). |
| API навигации | Для Navi-Castle, Navi-Back, Distance Matrix Async API, Restrictions API добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs` в обновлённых [конфигурационных файлах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-castle) (пример для Navi-Castle). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| MapGL JS API | Переименованы параметры:<br><br>-   `MAPGL_ICONSPATH` в `MAPGL_ICONS_URL`,<br>-   `MAPGL_MODELSPATH` в `MAPGL_MODELS_URL`.<br><br>См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-mapgl-js-api). |
| Pro API | Обновлена структура конфигурационного файла:<br><br>-   параметры, связанные с настройкой сервиса (например `resources`, `ingress`), и параметр ключа лицензии `licenseKey` перенесены из самостоятельных блоков настроек в группу блоков `api`;<br>-   параметры из блока настроек `api` (например `serviceAccount`, `tempPath`) перенесены в отдельные блоки группы `api`, например `api.service`, `api.settings`;<br>-   параметры разрешений (permissions) перенесены в отдельный блок настроек `permissions`;<br>-   параметр имени cron-задания для импорта данных `appAssetImporterName` перенесён в блок настроек `assetImporter`, а некоторые параметры из блока настроек `assetImporter` (например `maxParallelJobs`) перенесены в отдельный блок `assetImporter.settings`.<br><br>См. полный [список изменённых параметров](https://github.com/2gis/on-premise-helm-charts/blob/1.29.0/Breaking-Changes.md#pro-api) на GitHub, а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | <br><br>-   Улучшен механизм создания файлов для запроса лицензии: теперь они создаются синхронно перед запуском приложения.<br>-   Обновлена [инструкция по получению лицензии после обновления сертификата сервера Kubernetes API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced#kubernetes-certificate).<br><br> |
| 2ГИС Ситискан | Улучшен механизм загрузки кадров для мобильного приложения. |

## 1.28.2

Дата релиза: 2024-09-18

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(MapGL JS API) | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.50.1 по версию 1.51.0. |

## 1.28.0

Дата релиза: 2024-09-11

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Менеджер Платформы | Добавлена возможность загружать стили карт, созданные в [Редакторе стилей](https://styles.2gis.com/) (необходима установка Styles API). См. инструкцию по загрузке в разделе [Установка API для работы с картами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#adding-map-style).<br><br>-   В интерфейс Менеджера Платформы добавлены новые страницы: список стилей карты и загрузка архива со стилем. Чтобы включить эти страницы, добавьте `map_styles` в список значений параметра `ui.pages` (см. [пример `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.28.0/charts/platform/values.yaml#L58)).<br>-   В песочнице MapGL JS API добавлена возможность указать ID стиля карты, что позволяет проверить вид стиля перед использованием.<br>-   В конфигурационный файл установки Менеджера Платформы добавлен новый параметр `ui.mapStyles.url` для указания URL API стилей. См. [пример `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.28.0/charts/platform/values.yaml#L97).<br><br> |
| API карт | Добавлен новый сервис Styles API для удобной загрузки пользовательских стилей в контур On-Premise. См. обновлённое [описание архитектуры сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) и [инструкцию по установке Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-styles-api). |
| API навигации  <br>(Navi-Back) | <br><br>-   Добавлена поддержка идентификаторов карточек для барьеров.<br>-   В Isochrone API и Distance Matrix API параметр `mode` переименован в `transport` с поддержкой обратной совместимости.<br>-   В Pairs Directions API и Routing API значения `car` и `pedestrian` параметра `transport` переименованы в `driving` и `walking` соответственно (с поддержкой обратной совместимости).<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Distance Matrix Async API) | Значение параметра `s3.publicNetloc` теперь обязано содержать схему: `http://` или `https://`. См. [пример `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.28.0/charts/navi-async-matrix/values.yaml#L373). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API навигации  <br>(Navi-Back) | <br><br>-   Улучшен алгоритм выбора промежуточного участка в маршрутах с промежуточными точками.<br>-   При поиске маршрута на общественном транспорте без учёта расписания теперь учитываются сезонные ограничения.<br>-   Содержание логов очищено от шума.<br>-   Исправлен процесс обновления движков при завершении работы сервиса.<br>-   Исправлена ошибка конфигурации префикса при логировании в JSON-режиме.<br>-   Исправлена ошибка с изменением времени начала маршрута на общественном транспорте, если пеший отрезок от начальной точки до метро отсутствует.<br><br> |
| API навигации  <br>(Distance Matrix Async API) | Исправлены проблемы с подключением к Apache Kafka через mTLS. |

## 1.27.0

Дата релиза: 2024-08-30

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API карт  <br>(MapGL JS API) | <br><br>-   Добавлены новые переменные окружения: см. блок настроек `env` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-mapgl-js-api).<br>-   См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.49.0 по версию 1.50.1.<br><br> |
| API поиска  <br>(Catalog APIs) | Добавлены настройки количества подключений к сервису Search API. См. параметры `search.minConnections`, `search.maxConnections` и `search.maxOpenRequests` в [примере `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.27.0/charts/catalog-api/values.yaml#L220). |
| API поиска  <br>(Search API) | Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search-api). |
| Pro API | <br><br>-   Добавлена возможность загружать пользовательские данные по API.<br>-   Добавлена возможность загружать файлы с пользовательскими данными в формате `.kml`, `.kmz` и `.shp`.<br>-   Добавлена поддержка Well-Known OpenID Configuration: см. параметр `auth.wellKnownConfigEndpoint` в [примере `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.27.0/charts/pro-api/values.yaml#L211).<br>-   Удалён параметр `appUserAssetImporterName`.<br><br> |
| Pro UI | <br><br>-   Добавлена возможность загружать пользовательские данные с атрибутами типа `Дата`.<br>-   Добавлено создание цветной легенды для атрибутов текстового типа.<br><br> |
| Менеджер Платформы | Минимальная версия Node.js обновлена до 20.0.0. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| API поиска  <br>(Catalog APIs) | Обновлена интеграция с сервисом лицензий:<br><br>-   Затронута обратная совместимость c версией On-Premise 1.8.0 и ниже.<br>-   Для подключения Catalog APIs к сервису лицензий необходимо использовать протокол HTTPS: см. параметр `license.url` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-catalog-apis).<br><br> |
| Pro UI | Обновлена структура конфигурационного файла: параметры, связанные с настройкой деплоя, перенесены из группы настроек `ui` в самостоятельные группы. См. полный список перемещённых параметров на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.27.0/Breaking-Changes.md#pro-ui), а также см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-ui). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Менеджер Платформы | <br><br>-   Добавлено автоматическое определение локали пользователя при посещении главной страницы.<br>-   На страницы песочниц добавлены ссылки на документацию соответствующего сервиса.<br>-   Исправлена ошибка с пропадающим маркером в песочнице Geocoder API.<br>-   Исправлена ошибка, при которой адрес запроса в песочнице Geocoder API мог формироваться некорректно.<br><br> |

## 1.26.0

Дата релиза: 2024-07-25

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Все сервисы | В конфигурационные файлы всех сервисов добавлен параметр `revisionHistoryLimit`, который задаёт ограничение истории версий. См. [все файлы на GitHub](https://github.com/2gis/on-premise-helm-charts/tree/1.26.0/charts). |
| API навигации | Добавлена поддержка режима свободной навигации без маршрута (free roam). Чтобы использовать этот тип навигации, укажите соответствующее правило в файле `rules.yaml` и установите отдельную сущность Navi-Back. См. [инструкции по установке сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi). |
| Pro UI | Изменены параметры конфигурационного файла:<br><br>-   Параметр `appStylesImporterName` заменён на `stylesImporter.name`.<br>-   Параметр `stylesImporter.serviceAccount` удалён.<br><br>См. [полный пример `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.26.0/charts/pro-ui/values.yaml). |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.47.1 по версию 1.49.0. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| 2ГИС Ситискан | <br><br>-   Добавлены настройки для нового рабочего процесса `worker.dashboardBatchEvents` (см. [полный пример `values.yaml` на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.26.0/charts/citylens/values.yaml#L584)).<br>-   Добавлены новые топики для Apache Kafka:<br>    <br>    -   `kafka.topics.proDrivers` для синхронизации треков водителей с 2ГИС Про;<br>    -   `kafka.topics.tracksLifecycle` для событий жизненного цикла треков.<br>    <br>    См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-services).<br><br> |

## 1.25.0

Дата релиза: 2024-06-27

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Добавлена возможность использовать существующий сервисный аккаунт Kubernetes: см. параметр `api.serviceAccountOverride` в [полном примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.25.0/charts/pro-api/values.yaml#L173). |

## 1.24.0

Дата релиза: 2024-06-19

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Мобильный SDK | Добавлено описание [архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/mobilesdk) и [установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-msdk) мобильного SDK. |
| MapGL JS API | <br><br>-   Обновлены значения и описания параметров блока `env` (см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-mapgl-js-api).<br>-   См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.45.1 по версию 1.47.1.<br><br> |
| Floors API | Удалён параметр `import.enabled`, регулирующий задачи импорта. См. [полный пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.24.0/charts/floors-api/values.yaml). |
| Pro UI | <br><br>-   Добавлена возможность настраивать таймаут для запросов к API со стороны клиента и сервера. См. параметры `ui.api.timeout` и `ui.api.serverTimeout` в [полном примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.24.0/charts/pro-ui/values.yaml#L115).<br>-   Добавлена возможность установить пользовательский заголовок вкладки браузера для приложения через Whitelabel Config.<br><br> |
| 2ГИС Ситискан | Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs` в обновлённом [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-services). |
| Администрирование | Добавлена возможность изменять логин менеджера (администратора, добавившего партнёра в систему) при [редактировании данных партнёра](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/keys#edit-partner). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Добавлена интеграция с сервисом лицензий:<br><br>-   Добавлены обязательные параметры `licenseKey` и `license.url`.<br>-   Удалён параметр `api.licensePartner`.<br><br>См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api). |
| 2ГИС Ситискан | Параметр `pro.url` заменён на комбинацию параметров `pro.baseUrl` и `pro.framesAssetId` для указания URL Pro API и набора данных для загрузки фреймов соответственно. См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation#install-services). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | В спецификацию пода добавлен параметр `automountServiceAccountToken: true` для обязательного монтирования директории с сертификатом Kubernetes. |
| Pro API | Исправлены ошибки в названиях категорий в агрегатах фирм и спроса. |
| Pro UI | Исправлены ошибки с отображением всплывающих подсказок в настройках визуализации. |
| 2ГИС Ситискан | <br><br>-   Обновлена интеграция с CamCom.<br>-   Улучшено логирование.<br><br> |
| Администрирование | Исправлена ошибка, при которой данные в модальных окнах на странице ключа могли быть неактуальны после редактирования. |

## 1.23.0

Дата релиза: 2024-05-28

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro UI | <br><br>-   Добавлена возможность подключать подложки карт из внешних источников в формате WMS/WMTS. Чтобы включить эту возможность, установите значение `true` для параметра `ui.externalStyleManager.enabled`: cм. [полный пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.23.0/charts/pro-ui/values.yaml).<br>-   Добавлена возможность добавлять подложки от Mapbox в качестве стилей карты (требуется подключение к интернету). Чтобы включить эту возможность, получите доступ к ресурсу `mapbox_layout` в Permission UI, а затем при установке Pro UI передайте токен доступа Mapbox в параметр `ui.mapbox.styleToken`.<br>-   Удалён параметр `ui.mapgl.styleId`.<br>-   Обновлён внешний вид интерфейса на арабском языке: теперь тексты и элементы интерфейса ориентированы справа налево (RTL).<br><br> |
| Tiles API | Добавлена возможность управлять попытками создания задач импорта: см. параметры `importer.retryInterval` и `importer.retryCount` в [полном примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.23.0/charts/tiles-api/values.yaml#L377). |
| Сервис лицензий | Добавлены инструкции по [продвинутым способам получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced) в частных случаях, когда обычный способ получения недоступен. |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro UI | <br><br>-   Обновлена навигация в интерфейсе Про: вкладки для работы с данными и слоями, а также вкладка личного аккаунта перенесены в меню слева.<br>-   Обновлена политика совместного доступа к группе слоёв: теперь по ссылке для просмотра группы будут также доступны выбранные для неё внешние подложки (карты из внешних источников).<br>-   Исправлены ошибки при отображении настроек слоя.<br>-   Исправлены ошибки при авторизации.<br><br> |

## 1.22.0

Дата релиза: 2024-05-06

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | <br><br>-   Добавлена поддержка нескольких форматов изображений для предпросмотра внешней карты: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.webp` и `.heic`.<br>-   Добавлена возможность настраивать копирование и импорт данных при установке новой версии сервиса: см. параметр `assetImporter.startOnDeployMode` в [полном примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.22.0/charts/pro-api/values.yaml#L397).<br><br> |
| API поиска | Добавлена поддержка TLS для подключения Catalog APIs к PostgreSQL: см. группы параметров `api.postgres.tls` и `importer.postgres.tls` в [полном примере values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.22.0/charts//catalog-api/values.yaml#L177). |
| API навигации | Обновлён процесс загрузки артефактов установки для сервисов навигации: теперь для загрузки любых данных навигации (включая дорожные перекрытия) используется флаг `--services=navi`. Значение `--services=navi-restrictions` удалено. См. [Обновление API для работы с навигацией](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/navigation). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Добавлены параметры `kafka.eventsTopic.name` и `kafka.eventsTopic.readerGroupId` для настройки топика управления событиями. См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation). |
| 2ГИС Ситискан | Удалён параметр `kafka.predictors`. Теперь настройки топиков для прогнозов задаются параметром `kafka.topics.predictions`. См. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro UI | <br><br>-   Исправлен механизм выбора языка для текста ошибок: теперь учитывается язык, выбранный в UI.<br>-   Улучшены тексты модальных окон подтверждения при удаления сущностей.<br><br> |
| Pro API | <br><br>-   Улучшено логирование ошибок с кодом 401 и 403.<br>-   Исправлены ошибки с сохранением сообщений от Apache Kafka.<br>-   Улучшен механизм фильтрации: теперь при выборе фирмы в фильтре возвращается название фирмы, а не её филиала.<br><br> |
| Сервис API-ключей | <br><br>-   Исправлена отображение номера телефона при редактировании данных партнёра.<br>-   Исправлено отображение кнопки для переключения видимости пароля в браузере Safari.<br><br> |

## 1.21.0

Дата релиза: 2024-04-02

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | <br><br>-   Обновлен [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) для установки сервиса:<br>    -   Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs`.<br>    -   Добавлены новые параметры в блоке настроек `dgctlStorage` для работы с S3-совместимым хранилищем артефактов развертывания.<br>-   Добавлено [руководство администратора по управлению API-ключами пользователей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/api-keys).<br><br> |
| API поиска | Обновлен [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search) для установки сервиса Catalog APIs:<br><br>-   Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs`.<br>-   Добавлены новые параметры в блоке настроек `dgctlStorage` для работы с S3-совместимым хранилищем артефактов развертывания.<br><br> |
| API навигации | Изменён ряд параметров для [установки Restrictions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-restrictions-api):<br><br>-   Блок `db` изменен на `postgres`.<br>-   Добавлены параметры `naviBackHost` и `naviCastleHost`.<br>-   Параметр `api.api_key` изменен на `api.key`.<br>-   Параметр `cron.max_attributes_fetcher_rps` изменен на `cron.maxAttributesFetcherRps`.<br><br>Полный список параметов см. [на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.21.0/charts/navi-restrictions/values.yaml). |
| 2ГИС Ситискан | Изменено описание параметров блока `kafka.topic`: см. обновлённый [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| 2ГИС Ситискан | Параметр `worker.reporterProTracks.replicas` изменен на `worker.reporterProTracks.enabled`. См. [пример values.yaml на GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.21.0/charts/citylens/values.yaml#L468). |

## 1.20.2

Дата релиза: 2024-03-20

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Добавлена возможность отправлять аудит-логи в Apache Kafka. Логи регистрируют события аутентификации пользователя в интерфейсе администратора и создании ключа в интерфейсе администратора. Чтобы настроить аудит-логи, включите функцию в параметре `featureFlags.enableAudit` и настройте отправку сообщений через `kafka.audit` (см. [helm-чарт сервиса API-ключей в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.20.2/charts/keys/README.md)). |

## 1.20.0

Дата релиза: 2024-03-18

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Описания системных наборов данных переведены на арабский язык. |
| Pro UI | <br><br>-   Добавлены обязательные параметры в конфигурационный файл для установки сервиса (см. [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-ui)):<br>    -   Блок настроек `dgctlStorage` для работы с хранилищем артефактов развертывания;<br>    -   Новые параметры в блок настроек `ui.mapgl` для управления стилями карты.<br>-   Добавлены дополнительные параметры для установки сервиса (см. [полный values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/1.20.0/charts/pro-ui/README.md)):<br>    -   Параметр `ui.auth.oAuthProvider` для работы с инструментами аутентификации по стандартам oAuth и OpenID Connect;<br>    -   Блок `ui.whiteLabel` для изменения логотипа и фавиконки приложения на пользовательские;<br>    -   Блок `stylesImporter` для загрузки стилей;<br>    -   Блок `hpa` для настройки автомасштабирования.<br><br> |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| 2ГИС Ситискан | <br><br>-   Добавлена интеграция с сервисом лицензий. См. обновлённую [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation).<br>-   Параметр `api.auth.camcomToken` изменен на `api.auth.predictorsTokens.camcom`.<br>-   Добавлен обязательный параметр `map.tileserverUrl`, указывающий на сервер для получения растровых тайлов.<br><br> |
| API навигации | Изменены имена ряда параметров для [установки Navi-Router](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-router):<br><br>-   Блок `router.keyManagementService` изменен на `keys`.<br>-   Параметр `keyManagementService.host` изменен на `keys.url`.<br>-   Параметр `router.castleHost` изменен на `router.castleUrl`.<br><br> |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | Исправлены ошибки при чтении стриминговых наборов данных. |

## 1.19.0

Дата релиза: 2024-02-27

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | -   Добавлена возможность указывать регион хранилища артефактов установки и отключать в нём проверку целостности, а также обновлен список настроек бакетов S3. См. обновленный [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation).<br>-   Изменён инструмент для записи файлов в S3-совместимое хранилище: теперь используется клиент Ceph. |
| Pro UI | -   Добавлена возможность агрегировать данные для полигонов: вы можете посчитать общее количество объектов, а также максимальное и минимальное значение заданной величины.<br>-   Добавлена возможность изменить логотип Про на пользовательский через Whitelabel Config. |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.42.0 по версию 1.45.1. |
| Менеджер Платформы | Добавлена документация для сервиса Менеджер Платформы: см. [описание архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform) и [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm). |
| 2ГИС Ситискан | Добавлена документация для сервиса 2ГИС Ситискан: см. [описание архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/architecture/citylens-architecture) и [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | -   Улучшена проверка прав пользователя на доступ к проекту.<br>-   Исправлена обработка запросов на получение фильтров, если переданы повторяющиеся атрибуты.<br>-   Улучшен процесс кеширования фильтров данных (для загруженных и стриминговых наборов данных).<br>-   Исправлены ошибки при агрегации данных для слоёв с полигонами.<br>-   В системные наборы данных добавлена информация о территориях. |
| Pro UI | -   Добавлено уведомление о необходимости перезагрузить страницу браузера, если пользователь использует Про больше 5 дней без перезагрузки.<br>-   Сняты ограничения на размер создаваемой выборки данных.<br>-   В библиотеку данных добавили информацию о количестве объектов в каждом наборе.<br>-   Добавлена информация о слое-источнике в подсказку, которая отображается при наведении на визуализацию агрегированных данных.<br>-   Исправлен поиск фирм в фильтрах в различных наборах данных.<br>-   Исправлены ошибки в переводных текстах. |

## 1.18.0

Дата релиза: 2024-01-24

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | -   Добавлена информация о клиентских и сервисных лицензиях в `/status` API.<br>-   Обновлены настройки для доступа к Trusted Platform Module (TPM): теперь не нужно настраивать доступ к хосту TPM через параметр `tpm.securityContext` (см. обновленный [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license)). |
| Pro UI | -   Добавлена возможность загружать пользовательские данные.<br>-   Создана библиотека данных, которая позволяет удобным образом просматривать и группировать наборы данных, а также управлять ими.<br>-   Добавлено поле для поиска и фильтрации наборов в библиотеке данных.<br>-   Добавлена возможность установить для приложения локаль по умолчанию через переменную окружения `APP_LOCALE`. Например, если установить для переменной значение `ar-AE`, то при старте приложения интерфейс будет отображаться на арабском языке.<br>-   Добавлена базовая информация о наборе данных (описание, дата создания или обновления, количество объектов), которая отображается при выборе набора, пока не указана территория для фильтрации данных. |
| Pro API | -   Добавлен интерфейс для управления тарифами пользователей Про.<br>-   Переведены названия фильтров данных на арабский язык. |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro UI | -   Исправлено поведение клика и наведения курсора на точечные данные, для которых настроена визуализация с помощью иконок.<br>-   Исправлена проблема с добавлением нового слоя в группу слоёв при поиске в наборе данных. |
| Pro API | -   Исправлена проблема c импортом файлов с большим объемом данных.<br>-   Улучшен процесс обновления фильтров в стриминговых ассетах: теперь изменения видны сразу после обновления.<br>-   Исправлена проверка наличия прав для загрузки пользовательских данных.<br>-   Исправлен алгоритм определения списка территорий в наборе данных с учетом региона.<br>-   Ограничен доступ к системным наборам данных: теперь по умолчанию доступны только Фирмы и Здания.<br>-   Удалено отображение списка территорий в системных наборах данных.<br>-   Остановлено кеширование фильтров стриминговых наборов данных, если не заданы территории. |

## 1.17.0

Дата релиза: 2023-12-29

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | -   Прекращена поддержка Kubernetes Persistent Volume как типа хранилища для состояний сервиса лицензий. Теперь вы можете использовать только S3-совместимое хранилище (см. обновленный блок настроек `persistence` в [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license)).<br>-   Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs` в [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license). |
| Tiles API | -   Добавлена возможность настраивать пользовательские сертификаты: см. блок настроек `customCAs` в [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api).<br>-   Изменен способ настройки пользовательского сертификата для Apache Cassandra: используйте новый блок настроек `customCAs` вместо параметра `cassandra.ssl.caCrt`. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Затронута обратная совместимость версий сервиса лицензирования. Если вы выполняете обновление с версии On-Premise 1.9.1 или ниже, вам необходимо сначала обновить комплекс до версии 1.16.0 (чтобы получить последнюю версию сервиса лицензирования), а затем - до версии 1.17.0. |
| Navigation API | -   Переименован параметр `naviback.ecaHost` для определения доменного имени прокси для API пробок. Новое имя параметра: `naviback.ecaUrl` (см. обновлённый [конфигурационный файл Navi Back](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back)).<br>-   Переименован параметр `naviback.castleHost` для указания доменного имени сервиса Navi-Castle. Новый параметр `naviback.castleUrl` используется для указания URL сервиса Navi-Castle. (см. обновлённый [конфигурационный файл Navi Back](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back)).<br>-   Добавлена интеграция Navi Back с сервисом лицензий. См. обновлённую [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Tiles API | -   Исправлена ошибка, из-за которой запросы к векторным тайлам могли возвращать ошибку 500 вместо 204, если запрашивался отсутствующий набор тайлов.<br>-   Исправлены граничные тайлы сегментов для Mapbox: теперь они возвращаются целиком, а не частично. |
| Navigation API | Исправлены ошибки с запуском Navi Castle в случае, если данные импортируются слишком долго. |

## 1.16.0

Дата релиза: 2023-12-12

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro UI | Добавлен перевод текстов интерфейса на арабский язык. |
| Pro API | -   Добавлены описания подготовленных наборов данных на русском и английском языках.<br>-   Добавлено отображение даты последнего изменения набора данных или файла.<br>-   Добавлена возможность удалить все данные из стримингового набора (например, набора данных Frames). Для этого достаточно отправить объект с ID = `__delete_all_objects`.<br>-   Добавлена возможность авторизации в API по нескольким API-ключам с разными привилегиями.<br>-   Добавлен параметр `dgctlStorage.secure: bool` в [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api) для подключения к S3-совместимому хранилищу по HTTPS. |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.40.0 по версию 1.42.0. |
| Catalog API | Добавлена поддержка подключения к PostgreSQL по SSL. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Catalog API | Затронута обратная совместимость версий данных для Catalog API. Обновите сервис до версии 1.16.0, чтобы использовать актуальные данные. Изменения также описаны в [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/Breaking-Changes.md#1160). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro API | -   Исправлены ошибки при загрузке пользовательских наборов данных.<br>-   Исправлено распознавание арабских символов в загружаемых данных. |
| Search API | -   Улучшена работа поиска административных объектов по запросам с указанием уточняющих слов (например, "район" или "город") на арабском языке.<br>-   Улучшена работа поисковых подсказок. Теперь если при поиске объекта выбрать улицу, район или микрорайон из списка поисковых подсказок, то соответствующий объект открывается сразу (только для проектов в Королевстве Саудовская Аравия). |

## 1.15.0

Дата релиза: 2023-12-01

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Navigation API | -   Для Navi-Castle добавлены новые параметры в блоке настроек `dgctlStorage` для работы с S3-совместимым хранилищем артефактов развертывания и новый блок `init` для настройки импорта данных при старте сервиса. См. обновленный [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-castle).<br>-   Артефакты для сервиса Restrictions API теперь можно скачать/обновить с помощью параметра `--services` утилиты 2GIS CLI. См. [справку по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/overview/2gis-cli/help). |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Navigation API | Обновлены имена сервисных токенов `router.keyManagementService.apis.*` в конфигурационном файле Navi-Router. См. обновленный [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-router). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Navigation API | -   Добавлено сообщение об ошибке, которое возвращается, если Navi-Back не удалось загрузить пакет данных.<br>-   Добавлено сообщение об ошибке критического уровня, которое возвращается, если Navi-Castle не удалось скачать файлы из S3. |

## 1.14.0

Дата релиза: 2023-11-15

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Tiles API | Добавлена поддержка Mapbox API: `/mapbox/{tileset}/{z}/{x}/{y}.mvt` |
| Pro UI | -   Обновлён Node.js до версии 20.<br>-   Добавлена возможность [добавлять точки в загруженные данные вручную](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#adding-points), а также удалять их из загруженных данных. |
| Pro API | -   Добавлена возможность обновлять фильтры любых загруженнных наборов данных с помощью метода `PUT /asset/filters`.<br>-   Добавлен опциональный параметр `asset_group_id` в метод создания набора данных для указания группы, в которую нужно поместить созданный набор. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис API-ключей | Добавлен обязательный блок настроек `dgctlStorage` для работы с хранилищем артефактов развертывания. См. обновленный [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Pro UI | Исправлены проблемы с редактированием слоя с выборкой данных. |
| Pro API | -   Изменён код ответа при отмене запроса клиента: теперь возвращается ошибка 2хх.<br>-   Исправлены ошибки доступа при создании и удалении объекта в загруженных данных.<br>-   Изменена логика предоставления доступов к территориям при авторегистрации пользователей. |

## 1.13.0

Дата релиза: 2023-10-25

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Navigation API | Добавлена функциональность [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview). |
| Tiles API | Добавлен новый endpoint `/wmts/WMTSCapabilities.xml` для поддержки WMTS-данных. |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.39.0 по версию 1.40.0. |
| Pro UI | -   Удален тип атрибута `ID` из формы заполнения атрибутов при загрузке данных.<br>-   Добавлена визуализация маркеров камеры при выборе объектов в наборе данных Frames. |
| Pro API | Добавлено:<br>-   запрос метаданных для загружаемых наборов данных;<br>-   подсказка об ограниченной визуализации набора данных Здания как одного слоя в проекте;<br>-   клонирование проекта от одного пользователя к другому;<br>-   дополнительная фильтрация по контексту при импорте набора данных Фирмы. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Затронута обратная совместимость версий сервиса лицензирования. Если вы выполняете обновление с версии On-Premise 1.9.1 или ниже, вам необходимо обновить сервис лицензий перед обновлением других сервисов. |

## 1.12.0

Дата релиза: 2023-10-13

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Navigation API  <br>(Distance Matrix  <br>Async API) | -   Добавлена возможность подключения к БД PostgreSQL по mTLS. Используйте блок параметров `dm.tls` в [конфигурационном файле Helm](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix).<br>-   Добавлена возможность использования непубличных схем в PostgreSQL. Используйте для этого параметр `dm.schema` в [конфигурационном файле Helm](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-async-matrix). |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Navigation API | Теперь весь Python-код в образах Doсker поставляется для Distance Matrix Async API в виде двоичных файлов. |

## 1.11.0

Дата релиза: 2023-09-22

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Tiles API | Добавлена настройка параметров авторизации для работы с Cassandra через переменные среды. |
| Floors API | Добавлены новые параметры для работы с S3-совместимым хранилищем. Подробнее см. [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps). |
| Search API | Добавлены новые параметры для работы с S3-совместимым хранилищем. Подробнее см. [инструкцию по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search-api). |

## 1.10.0

Дата релиза: 2023-09-06

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Добавлен параметр `secure: bool` в [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license) для подключения к S3-совместимому хранилищу по HTTPS. |
| Tiles API | -   Добавлена загрузка иммерсивных тайлов. Используйте новые параметры `subtype: immersive` в [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps).<br>-   Добавлен параметр `secure: bool` в [конфигурационный файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps) для подключения к S3-совместимому хранилищу по HTTPS. |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.38.1 по версию 1.39.0. |

## 1.9.1

Дата релиза: 2023-08-23

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Floors API | Добавлена поддержка [Floors API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) для отображения на карте этажных 3D-планов зданий. |
| Сервис лицензий | Обновлен [процесс получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license). |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.36.1 по версию 1.38.1. |
| Search API | Улучшена работа с поиском, в частности:<br>-   Расширен набор синонимов в поисковых данных.<br>-   Улучшена обработка опечаток.<br>-   Повышена точность списка слов, используемых для поиска объектов. |

### Изменения, влияющие на обратную совместимость

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Сервис лицензий | Добавлены параметры `license.type` и `persistence` в конфигурационный файл сервиса. |

### Исправленные ошибки/Улучшения

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| Tiles API | Исправлены проблемы с подключением сервера Tiles API к Cassandra. Раньше после перезапуска кластера Cassandra и изменения всех IP-адресов Tiles API не мог повторно подключиться к Cassandra. |

## 1.5.0

Дата релиза: 2022-12-06

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| MapGL JS API | См. [полный список изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/releases) с версии 1.30.0 по версию 1.32.1. |
| Places API /  <br>Geocoder API /  <br>Suggest API | -   Добавлена поддержка PostgreSQL v14, версия PostgreSQL v11 является устаревшей.<br>-   Добавлена поддержка PostGIS v3.3, версия PostGIS v2.5 является устаревшей. |
| Navigation APIs | -   Добавлена поддержка [Restrictions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#restrictions-api).<br>-   Добавлена поддержка [маршрутов для экстренных служб](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/examples#%D0%BC%D0%B0%D1%80%D1%88%D1%80%D1%83%D1%82-%D0%B4%D0%BB%D1%8F-%D1%8D%D0%BA%D1%81%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D1%85-%D1%81%D0%BB%D1%83%D0%B6%D0%B1) в Directions API.<br>-   Добавлена поддержка [асинхронных запросов к Distance Matrix Async API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api). |
| Сервис API-ключей | Golang обновлен до версии v1.19.1. |

## 1.1.0

Дата релиза: 2022-07-04

### Новое

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| GIS-платформа | -   Добавлена настройка `portal.max_body_size` в Helm-чарт, регулирующая максимальный размер файла, загружаемого через Portal web UI.<br>-   Добавлен аргумент `-k`, позволяющий пропустить проверку безопасности соединения при подключении по HTTPS, в скрипт `configure.sh`. |

## 0.1.9

Дата релиза: 2022-04-05

Первый релиз On-Premise включает следующие сервисы:

| <br><br>Сервис/API<br><br> | Описание |
| --- | --- |
| [Maps](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps) | Набор сервисов для отображения карт 2ГИС в веб-приложениях и на веб-сайтах. |
| [Search](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search) | Набор сервисов для поиска и получения информации по различным объектам, таким как организации, здания, общественные места и т.п. |
| [Navigation](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation) | Набор сервисов, позволяющий строить маршруты и получать информацию о времени пути и расстоянии между точками на карте. |
| [GIS-платформа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-gis-platform/architecture/gis-platform-architecture) | Веб-продукт для работы с геопространственными слоями и выполнения геоаналитических задач. |
