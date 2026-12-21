# Готовые сценарии

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview

Вы можете создавать по готовым сценариям сцены с преднастроенными слоями, визуализацией и виджетами на основе системных данных 2ГИС.

## Доступные сценарии

> [!NOTE]
>
> **Доступность в демо-тарифе**
>
> Если у вас [демо-тариф](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/prices), в качестве территории для анализа вы можете выбрать только Василеостровский район Санкт-Петербурга.

-   [Конкуренты и спрос](#competitors): позволяет находить зоны с высоким спросом и низкой конкуренцией и определять лучшие локации для открытия бизнеса.
-   [Инфраструктура города](#infrastructure): помогает оценить плотность населения, транспортную доступность и типы застройки в разных районах города.
-   [Потенциал локации](#location): позволяет оценить потенциал места для открытия бизнеса из разных категорий, используя модель машинного обучения. Оценка локаций представлена в виде шкалы от 0 до 10.
-   [Демографический портрет населения](#population): позволяет исследовать половозрастную структуру населения и определить концентрацию целевой аудитории в разных частях города.
-   [Центры притяжения коммерции](#commercial): показывает ключевые точки притяжения деловой и торговой активности в городе.
-   [Транспортная доступность](#transport): помогает анализировать транспортную и пешеходную доступность территорий.

> [!TIP]
>
> **Подбор локаций**
>
> Не регистрируясь в 2ГИС Про, вы можете проанализировать потенциал мест для открытия малого и среднего бизнеса с помощью интерактивного дашборда [Подбор локаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/insights).

Чтобы посмотреть пример дашборда для сценария аналитики, перейдите на вкладку **Главная**, в блоке **Сценарии аналитики** наведите курсор на сценарий и нажмите **Посмотреть пример**.

## Данные в сценах

Созданные сцены содержат слои и виджеты для выбранных категорий данных и территорий, заданных в геофильтрах. В демо-тарифе доступен только Василеостровский район Санкт-Петербурга.

### Конкуренты и спрос

-   Слой **Открытие фирм**: выборка из набора данных [Динамика организаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/dynamics). Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Слой **Фирмы**: выборка из набора данных [Фирмы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/firms) по указанным категориям. Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Слой **Закрытие фирм**: выборка из набора данных [Динамика организаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/dynamics). Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Слой **Карта спроса**: выборка из набора данных [Карта спроса](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/demand) по указанным категориям. Способ визуализации — [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin).
-   Виджет **Рейтинг конкурентов**: [столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart) с рейтингом конкурентов из справочника 2ГИС.
-   Виджет **Отзывы конкурентов**: [гистограмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram) с распределением количества отзывов у конкурентов.
-   Виджет **Спрос за год**: [график с областями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/area-chart) с распределением спроса за последние 12 месяцев.

![Сценарий Конкуренты и спрос](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/presets-competitors.png)

### Инфраструктура города

-   Слой **Здания**: выборка из набора данных [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/buildings). Способ визуализации — [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings).
-   Слой **Проживающее население**: выборка из набора данных [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/buildings). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Автомобильный трафик (обобщённый)**: выборка из набора данных [Автомобильный трафик (обобщённый)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/cars). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Работающее население**: выборка из набора данных [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/buildings). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Остановки общественного транспорта**: выборка из набора данных [Остановки общественного транспорта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/stops). Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Слой **Парковки**: выборка из набора данных [Парковки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/parkings). Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Виджет **Топ-10 назначений зданий**: [круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart) с распределением зданий по назначению.
-   Виджет **Этажность зданий**: [столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart) с распределением зданий по количеству этажей.

![Сценарий Инфраструктура города](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/presets-infrastructure.png)

### Потенциал локации

-   Слой **Привлекательность локаций**: выборка из набора данных [Привлекательность локаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/attractiveness). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).

![Сценарий Потенциал локации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/presets-location.png)

### Демографический портрет населения

-   Слой **Половозрастной состав населения**: выборка из набора данных [Половозрастной состав населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/sex-age-composition). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Благосостояние населения**: выборка из набора данных [Благосостояние населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/welfare). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Проживающее население**: выборка из набора данных [Население](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/population). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Работающее население**: выборка из набора данных [Население](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/population). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Слой **Территориальное деление — районы**: выборка из набора данных [Территориальное деление](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/territorial). Способ визуализации — [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon).
-   Виджет **Распределение населения по полу**: [круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart) с распределением населения по полу.
-   Виджет **Распределение населения по возрасту**: [гистограмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram) с распределением населения по возрастным группам.
-   Виджет **Средний доход на чел. в месяц**: [индикатор](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/counter) с информацией о среднем доходе на человека в месяц.

![Сценарий Демографический портрет населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/presets-population-784.png)

### Центры притяжения коммерции

-   Слой **Бизнес-центры**: выборка из набора данных [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/buildings), отфильтрованная по назначению `Бизнес-центр`. Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Слой **Торговые центры**: выборка из набора данных [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/buildings), отфильтрованная по назначениям `Торгово-развлекательный комплекс` и `Торговый центр`. Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).

![Сценарий Центры притяжения коммерции](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/presets-commercial.png)

### Транспортная доступность

-   Слой **Остановки общественного транспорта**: выборка из набора данных [Остановки общественного транспорта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/stops). Способ визуализации — [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Слой **Пешеходный трафик**: выборка из набора данных [Пешеходный трафик](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/pedestrians). Способ визуализации — [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line).
-   Слой **Автомобильный трафик (детальный)**: выборка из набора данных [Автомобильный трафик (детальный)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/cars-detailed). Способ визуализации — [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line).
-   Слой **Парковки**: выборка из набора данных [Парковки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/parkings). Способ визуализации — [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).

![Сценарий Транспортная доступность](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/presets-transport.png)

## Начало работы

Чтобы создать сцену по сценарию аналитики:

1.  Перейдите на вкладку **Главная**.
    
2.  В блоке **Сценарии аналитики** выберите [сценарий](#scenarios).
    
3.  В окне **Настройки геофильтров** выберите до 50 территорий, для которых будет создана выборка данных. Вы можете использовать стандартные и собственные территории, а также строить полигоны, зоны доступности и окружности на карте. Подробнее см. в разделе [Геофильтры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters). После выбора территорий нажмите **Готово**.
    
    Если у вас демо-тариф, доступен только Василеостровский район Санкт-Петербурга.
    
4.  В панели слева для сценария **Конкуренты и спрос** выберите категории организаций из справочника 2ГИС, для сценария **Потенциал локации** — категорию бизнеса. Можно выбрать несколько категорий.
    
5.  Нажмите **Продолжить**.
    
6.  Добавьте сцену в дашборд одним из способов:
    
    -   В диалоговом окне выберите дашборд и нажмите **Добавить**.
    -   Чтобы создать новый дашборд и добавить в него сцену, нажмите **Новый дашборд**, введите его имя и нажмите **Добавить**.
    
    Если у вас нет созданных дашбордов, автоматически будет создан дашборд со сценой.
    

После создания сцены вы можете [изменить выборку данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/modify), настроить параметры [визуализации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview) для любого слоя и создать другие [виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).

## Что дальше?

-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Познакомьтесь с [описанием возможностей сервиса](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/overview).
-   Узнайте, как работать с [Данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview) и [Визуализацией данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
-   Узнайте о возможностях [Слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create), [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create), [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) и [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
