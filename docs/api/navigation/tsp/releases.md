# Релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/releases

## 9 июня 2026 г.

-   Выпущена версия TSP API `2.0`: расширены параметры [точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#point-parameters), [маршрутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#route-types) и [курьеров](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#courier-parameters) и добавлена возможность [настраивать параметры складов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#depots). Поддержка версии API `1.1.0` будет прекращена в соответствии с политикой обратной совместимости. Подробнее см. в [Оферте](https://law.2gis.ru/offer-license-agreement-webapi).

## 1 декабря 2025 г.

-   Обновлена сетка тарифов на API-сервисы. Подробнее об изменениях см. в [личном кабинете](https://platform.2gis.ru/ru/tariffs?utm_source=docs&utm_medium=referral&utm_campaign=api_tsp).

## 10 ноября 2025 г.

-   Добавлена возможность задавать дополнительные ограничения для курьеров:
    
    -   [Максимальное количество точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#max-points), которое курьер может посетить за маршрут.
    -   [Максимальное время в пути и дистанцию](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#max-time-distance) для маршрута курьера.
-   Добавлена возможность указывать [навыки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#skills), которые необходимы курьеру для работы в точке.
    

## 3 февраля 2025 г.

-   Добавлена возможность строить [пешеходные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#walking), [велосипедные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#bicycle) и [самокатные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#scooter) маршруты.
-   Добавлен параметр запроса `need_altitudes`, с помощью которого можно получить информацию о высоте пешеходного и велосипедного маршрута при построении.

## 25 ноября 2024 г.

-   Параметр запроса `mode`, который указывает тип движения, заменён на параметр `transport`.

## 27 сентября 2024 г.

-   Добавлена возможность настраивать мягкие и жёсткие [временные окна](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/examples#time-windows) посещения точек маршрута.

## 5 июля 2024 г.

-   Поддержка версии API `1.0` будет прекращена в соответствии с политикой обратной совместимости. Используйте методы версии API `1.1.0`. Подробнее см. в [Оферте](https://law.2gis.ru/offer-license-agreement-webapi).

## 6 апреля 2023 г.

-   Добавлена [новая версия API 1.1.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/reference/create_110).
    -   Поддержка версии API `1.0` будет прекращена в будущих релизах. Настоятельно рекомендуется использовать методы версии API `1.1.0`.
-   Добавлены новые опции в блок маршрутизации `routing_options`: `exclude` — набор исключаемых областей, которые следует избегать при построении маршрута; `allow_locked_roads` — можно ли использовать при построении маршрута перекрытые дороги.
-   Поля `filters`, `type`, `mode` перенесены в блок маршрутизации `routing_options`.
-   Добавлена возможность добавлять приоритет точек на маршруте.

## 1 октября 2021 г.

Выпущен TSP API — алгоритм, который рассчитывает кратчайший маршрут обхода указанных точек для одного или нескольких курьеров.
