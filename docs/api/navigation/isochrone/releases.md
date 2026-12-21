# Релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/releases

## 2 марта 2026 г.

-   Добавлена возможность получить в ответе API статус построения каждой зоны доступности отдельно с помощью параметра `detailed_response`: см. [Статус построения зон доступности](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/examples#calculation-status).

## 1 декабря 2025 г.

-   Обновлена сетка тарифов на API-сервисы. Подробнее об изменениях см. в [личном кабинете](https://platform.2gis.ru/ru/tariffs?utm_source=docs&utm_medium=referral&utm_campaign=api_isochrone).

## 28 апреля 2025 г.

-   Поддержка методов `/isochrone/1.0.0` и `/get_hull` будет прекращена в соответствии с политикой обратной совместимости. Используйте метод `/isochrone/2.0.0`. Подробнее см. в [Оферте](https://law.2gis.ru/offer-license-agreement-webapi).

## 25 ноября 2024 г.

-   Параметр запроса `mode`, который указывает тип движения, заменён на параметр `transport`.

## 28 апреля 2024 г.

-   Добавлена возможность построения зон доступности для общественного транспорта (параметр запроса `transport: "public_transport"`). Полный список видов общественного транспорта см. в параметре [public\_transport\_types](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/reference/isochrone_200#:~:text=public_transport_types).

## 30 июня 2021 г.

-   Добавлена возможность указать велосипед в качестве средства передвижения (параметр запроса `mode: "bicycle"`).

## 30 марта 2021 г.

-   Добавлена возможность изменить направление движения, чтобы двигаться _к_ указанной точке, а не _от_. Для этого используется параметр запроса [reverse](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/reference/get_hull#:~:text=reverse).
-   Добавлена возможность указать детализированность многоугольника для полученной области (см. параметр [simplify](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/reference/get_hull#:~:text=simplify)).
