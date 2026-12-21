# Модель С4

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/c4-diagrams

[Модель С4](https://c4model.com/) используется для графического изображения архитектуры системы и объяснения декомпозиции системы на элементы. Диаграммы в этой модели организуются по принципу увеличения детализации — от контекста системы до её компонентов. В архитектурных диаграммах каждого сервиса описан уровень 3 (диаграмма компонентов).

> [!TIP]
>
> **подсказка**
>
> Чтобы рассмотреть диаграммы в увеличенном масштабе, кликните по нужному изображению правой кнопкой мыши и выберите **Открыть картинку в новой вкладке** или **Сохранить картинку как**.

## Общая архитектура

![Общая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/general-diagram-ru.svg)

## Диаграммы компонентов

Диаграммы компонентов детализируют внутреннее устройство каждого контейнера. Компонент — это логический модуль внутри сервиса, реализующий конкретную задачу. Компоненты взаимодействуют между собой внутри контейнера, а также могут обращаться к компонентам других контейнеров для выполнения задач.

Ниже для каждого контейнера представлены отдельные диаграммы компонентов.

### Утилита 2GIS CLI

![Уровень 3: фокус на утилите 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/dgCtl-c3-ru.svg)

Утилита 2GIS CLI загружает артефакты установки и обновления с серверов 2ГИС, сохраняет их в S3-совместимое хранилище или файловую систему и восстанавливает для установки сервисов.

Подробнее о структуре утилиты 2GIS CLI см. в разделе [Архитектура утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview#architecture).

### Сервис лицензий

![Уровень 3: фокус на сервисе лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/license-c3-ru.svg)

Сервис лицензий обеспечивает доступ к сервисам программного комплекса 2ГИС. Утилита 2GIS CLI запрашивает лицензию на серверах 2ГИС и записывает её в S3-совместимое хранилище или файловую систему. Продукты программного комплекса On-Premise обращаются к сервису лицензий, чтобы проверить наличие лицензии, срок её действия и разрешение на использование конкретных сервисов.

Подробнее о структуре сервиса лицензий:

-   [Архитектура сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license)
-   [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license)

### Сервис API-ключей

![Уровень 3: фокус на сервисе API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/keys-c3-ru.svg)

Сервис API-ключей состоит из административного веб‑интерфейса для управления API-ключами и бэкенд-сервиса для взаимодействия с другими сервисами через RESTful API. Сервисы комплекса отправляют метаданные запросов в сервис ключей, который читает события из хранилища и ведёт счётчики использования ключей.

Подробнее о структуре сервиса API-ключей:

-   [Архитектура сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys)
-   [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys)

### Менеджер Платформы

![Уровень 3: фокус на Менеджере Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/platform-manager-c3-ru.svg)

Менеджер Платформы предоставляет интерфейс для проверки статуса работы сервисов, загрузки стилей карты, управления доступами пользователей и локального тестирования ключевых API.

Для аутентификации пользователей используется Platform ID или внешний поставщик OIDC. Для тестирования сервисов на странице **Песочницы** Менеджер Платформы отправляет запросы к MapGL JS API, сервисам поиска и навигации с использованием API-ключей. Также Менеджер Платформы взаимодействует со Styles API для импорта и хранения пользовательских стилей карт.

Подробнее о структуре Менеджера Платформы:

-   [Архитектура Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform)
-   [Установка Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm)

### Styles API

![Уровень 3: фокус на Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/styles-c3-ru.svg)

Styles API — сервис для загрузки, хранения и предоставления стилей карт. Менеджер Платформы инициирует загрузку пользовательского стиля и передаёт запрос в Styles API. API карт и Mobile SDK запрашивают данные о стиле у Styles API и используют их для отображения карт в веб‑ и мобильных приложениях.

### Сервис сбора статистики

![Уровень 3: фокус на сервисе сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/statistics-service-c3-ru.svg)

Сервис сбора статистики состоит из двух компонентов:

-   компонент Stat Receiver принимает от сервисов карт, поиска и навигации данные об использовании API‑ключей и передаёт их в брокер сообщений, откуда они загружаются в аналитическую СУБД;
-   компонент Stat API считывает данные из аналитической СУБД и отображает их на вкладке **Статистика** в Менеджере Платформы.

Подробнее о структуре сервиса сбора статистики:

-   [Архитектура сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver)
-   [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat)

### API карт

![Уровень 3: фокус на API карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/maps-c3-ru-630.svg)

API карт состоит из взаимодействующих компонентов для отображения тайлов в веб- и мобильных приложениях. Tiles API предоставляет векторные, мобильные и растровые тайлы из хранилища. Static API получает растровые тайлы от Tiles API для создания статичных изображений карт. Styles API позволяет загружать пользовательские стили для векторных карт. Прокси для API пробок получает данные о трафике с серверов 2ГИС, которые затем отображаются на карте. Доступ ко всем компонентам контролируется через сервисы лицензий и API-ключей, а сервис сбора статистики отслеживает использование API-ключей.

Подробнее о структуре API карт:

-   [Архитектура сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps)
-   [Установка сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps)

#### Прокси для API пробок

![Уровень 3: фокус на прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/traffic-proxy-c3-ru.svg)

Прокси для API пробок получает данные о пробках и дорожных перекрытиях с серверов 2ГИС. Конечные приложения и сервисы навигации затем запрашивают эти данные для отображения пробок на карте.

### API поиска

![Уровень 3: фокус на API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/search-c3-ru.svg)

Сервисы поиска состоят из Catalog APIs, которые предоставляют RESTful APIs для конечных пользователей, и Search API — поискового движка для обработки запросов. Catalog APIs обращаются к Search API для выполнения поиска. Сервисы взаимодействуют с сервисами лицензий, API-ключей и сбора статистики для контроля доступа.

Подробнее о структуре API поиска:

-   [Архитектура сервисов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search)
-   [Установка сервисов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search)

### API навигации

![Уровень 3: фокус на API навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/navigation-c3-ru.svg)

API навигации используют масштабируемую архитектуру с разделением ролей между компонентами: Navi-Front принимает запросы, Navi-Router проверяет доступ и маршрутизирует запросы, Navi-Back обрабатывает запросы на основе данных от Navi-Castle. Система регионов и правил позволяет распределять нагрузку между несколькими инстансами Navi-Back, каждый из которых обрабатывает свою часть регионов. Navi-Attractor притягивает точки к дорожному графу, а Restrictions API предоставляет информацию об ограничениях на дорогах.

Подробнее о структуре API навигации:

-   [Архитектура сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation)
-   [Установка сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi)

#### Обработка асинхронных запросов

![Уровень 3: фокус на API навигации с асинхронными запросами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/navigation-distance-matrix-async-c3-ru.svg)

Distance Matrix Async API предназначен для расчёта матриц расстояний для большого количества точек в асинхронном режиме. Сервис взаимодействует с Navi-Back через S3-совместимое хранилище и брокер сообщений, используя данные от Navi-Castle для определения подходящего инстанса для обработки запроса. Информация о статусе выполнения запросов хранится в СУБД, а пользователь получает результаты через периодические запросы статуса.

Подробнее о структуре сервисов навигации c Distance Matrix Async API см. в разделе [Обработка асинхронных запросов к Distance Matrix API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api).

#### Решение задачи коммивояжёра

![Уровень 3: фокус на API навигации с решением задачи коммивояжёра](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/navigation-traveling-salesman-c3-ru.svg)

Для решения задачи коммивояжёра используется сервис TSP API, который состоит из двух компонентов: VRP Task Manager и VRP Solver. Сервис принимает список точек, оптимизирует порядок их обхода и возвращает оптимальный маршрут с учётом расстояний и времени в пути. Взаимодействует с основными сервисами навигации для расчёта матриц расстояний и построения итогового маршрута.

Подробнее о структуре сервисов навигации c TSP API см. в разделе [Решение задачи коммивояжёра](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#tsp-api).

### 2ГИС Про

![Уровень 3: фокус на  Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/pro-c3-ru.svg)

2ГИС Про состоит из компонентов Pro UI и Pro Backend (Pro API и assetImporter). Pro API взаимодействует с Elasticsearch для фильтрации, агрегирования и геопоиска, с СУБД для хранения метаданных и пользовательских проектов и с S3-совместимым хранилищем для доступа к подготовленным наборам данных. Пользователи могут работать со встроенными наборами данных или загружать свои данные вручную или через API.

Подробнее о структуре 2ГИС Про:

-   [Архитектура 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/architecture/pro-architecture)
-   [Установка 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation)

### 2ГИС Ситискан

![Уровень 3: фокус на  Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/citylens-c3-ru.svg)

2ГИС Ситискан состоит из мобильного приложения водителя, API для передачи данных, сервиса планирования маршрутов и веб-интерфейса для работы с задачами. CityLens Routes worker обрабатывает события, поступающие из брокера сообщений, анализирует проезды по задачам и отправляет результаты в смежные сервисы. Данные кадров хранятся в S3-совместимом хранилище, информация о задачах — в СУБД, а компоненты взаимодействуют через брокер сообщений.

Подробнее о структуре 2ГИС Ситискан:

-   [Архитектура 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/architecture/citylens-architecture)
-   [Установка 2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation)

### Мобильный SDK

![Уровень 3: фокус на мобильном SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/c4/msdk-c3-ru.svg)

Мобильный SDK получает мобильные тайлы через Tiles API для отображения карты, использует RESTful APIs сервисов поиска для реализации поискового движка и APIs навигации для построения маршрутов. Прокси для API пробок предоставляет данные о дорожной ситуации в реальном времени с публичных серверов 2ГИС.

Подробнее о структуре мобильного SDK:

-   [Архитектура мобильного SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/mobilesdk)
-   [Установка мобильного SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-msdk)
