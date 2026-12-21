# Временная шкала

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/timeline

Временна́я шкала позволяет просматривать, как изменялись данные с течением времени: например, как менялся спрос на покупку недвижимости в разные сезоны года. С помощью временной шкалы вы можете:

-   Фильтровать данные слоя по атрибуту с типом `Дата` без изменения выборки данных. Для этого выберите на временной шкале период времени, для которого будут отображаться данные слоя на сцене дашборда.
-   Проигрывать анимацию изменения данных за выбранный период.
-   Просматривать график с распределением количества объектов в зависимости от периода времени.

Вы можете использовать временную шкалу для слоёв с любым [способом визуализации данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview), кроме способа **Здания**.

Пример работы с временной шкалой:

## Настройка виджета

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  Нажмите значок ![Временная шкала](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/timeline-icon-520.svg) в левом нижнем углу.
    
4.  Настройте [параметры](#parameters) временной шкалы.
    
5.  Управляйте просмотром данных с помощью проигрывателя любым из способов:
    
    -   с помощью кнопок ![Кнопка Play](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/play-icon.svg) и ![Кнопка Pause](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/pause-icon.svg) (недоступны для способа визуализации [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour));
    -   используйте стрелки ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg);
    -   передвигайте ползунок вручную.

## Параметры

![Параметры временной шкалы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/widgets-timeline-parameters.png)

| Параметр | Описание |
| --- | --- |
| **Источник данных** | Слой с данными. |
| **Атрибут времени** | Атрибут данных с типом `Дата`: только дата, дата и время или дата и время с указанием часового пояса. Убедитесь, что при [загрузке данных как файла](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) вы указали данные в поддерживаемых [форматах даты и времени](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload#dates-and-time) и выбрали в столбце **Тип** значение `Дата`. |
| **Размер шага** | Размер шага, на который сдвигаются границы временного интервала при проигрывании анимации. На графике временной шкалы будет отображаться распределение количества объектов в зависимости от заданного размера шага.  <br>Вы можете указать любое значение в секундах, минутах, часах, днях, месяцах и годах. |
| **Заданный интервал** | Границы временного интервала, за который будут отображаться данные. |
| **Режим анимации** | Как заданный временной интервал сдвигается при проигрывании анимации:<br><br>-   **Изменение**: обе границы временного интервала сдвигаются на размер шага.  <br>    <br>-   **Накопление**: левая граница интервала остаётся неизменной, а правая сдвигается на размер шага. Данные накапливаются с течением времени.  <br>    <br><br> |
| **Скорость анимации** | Скорость обновления данных на сцене дашборда при проигрывании анимации. Настраивается в левом нижнем углу временной шкалы. Например, `1.0` — один раз в секунду, `2.0` — два раза в секунду и т. д. |

## Что дальше?

-   Узнайте больше про другие типы [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Узнайте, как работать с [Данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview) и [Визуализацией данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
-   Узнайте о возможностях [Слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create), [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create) и [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create).
-   Познакомьтесь с готовыми [Сценариями аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
