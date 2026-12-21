# Легенда

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/legend

С помощью виджета **Легенда** вы можете просматривать информацию о данных для слоёв, которые добавлены в сцену дашборда. Виджет создаётся автоматически при создании сцены, а все изменения данных в слоях (например, изменение выборки) отражаются в легенде.

Пример виджета **Легенда**:

![Виджет Легенда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/widgets-legend.png)

## Основные особенности

-   Цветовая палитра и диапазоны данных наследуются в легенду из настроек [визуализации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview) слоя с данными. При необходимости вы можете [настроить цветовую палитру и диапазоны данных для легенды](#customize-color-scale), [изменить порядок блоков с данными слоёв](#changing-order-of-data-layers) в виджете, [скрыть или показать слои](#layer-visibility) на сцене.
    
-   При наведении на элемент визуализации на карте появляется подсказка с легендой:
    
    ![Легенда в подсказках на карте для точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/widgets-legend-tooltip-point.png)
    
      
    
    ![Легенда в подсказках на карте для сот](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/widgets-legend-tooltip-hexbin.png)
    
-   Если на сцене дашборда применена фильтрация по территориям или атрибутам данных, в виджете отобразятся только значения, соответствующие фильтрам. Подробнее см. в инструкции [Фильтрация данных на сцене](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering).
    

## Настройка цветовой палитры и диапазонов данных для легенды

Вы можете настроить условные обозначения для легенды, изменив цветовую палитру и диапазоны данных в настройках [визуализации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview) слоя. Настройка диапазонов недоступна для способа визуализации **Тепловая карта**.

![Настройки легенды через визуализацию слоя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/widgets-legend-customize-color.png)

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
3.  Чтобы открыть слой, нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите нужный слой.
4.  Настройте параметры легенды в зависимости от [способа визуализации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).

## Изменение порядка слоёв в легенде

По умолчанию блоки со слоями в виджете **Легенда** отображаются в том порядке, в котором расположены слои в сцене. Вы можете настроить собственный порядок слоёв в легенде, не изменяя порядок в списке слоёв, например, если требуется показать в начале легенды определённые слои.

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
3.  Если легенда не показана на карте, в верхнем меню дашборда нажмите значок ![Виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/widgets-icon.svg). В списке виджетов отметьте чекбокс (![Чекбокс](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/checkbox-icon.svg)) у легенды или нажмите значок ![Меню виджета](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/menu-dots.svg) и выберите **Показать на карте**.
4.  Зажмите значок ![Перемещение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/drag-n-drop-icon.svg) у нужного слоя и перетащите его.

## Скрытие и показ слоёв на сцене

-   Чтобы скрыть слой на сцене, напротив слоя нажмите значок ![Скрыть слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/hide-eye-icon.svg).
-   Чтобы включить отображение слоя на сцене, напротив слоя нажмите значок ![Показать слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/open-eye-icon.svg).

## Что дальше?

-   Узнайте больше про другие типы [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
-   Посмотрите доступные [Операции с виджетами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/manage).
-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Узнайте, как работать с [Данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview) и [Визуализацией данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
-   Узнайте о возможностях [Слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create), [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create) и [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create).
-   Познакомьтесь с готовыми [Сценариями аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
