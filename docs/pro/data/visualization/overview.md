# Обзор

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview

Сервис [2ГИС Про](https://pro.2gis.ru/) предоставляет несколько способов визуализации данных:

-   [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point)
-   [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid)
-   [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin)
-   [Тепловая карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/heatmap)
-   [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings)
-   [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour)
-   [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster)
-   [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3)
-   [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line)
-   [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon)

Для каждого [слоя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create) вы можете настроить визуализацию разными способами, даже если слои созданы из одной выборки данных. Для способов визуализации доступны разные настройки. Вы можете изменить визуализацию слоя в любое время.

## Начало работы

![Визуализация данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/visualization-hexbin-823.png)

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
3.  Чтобы открыть слой, нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите нужный слой.
4.  В блоке **Базовые настройки** выберите способ визуализации.
5.  Настройте остальные параметры визуализации при необходимости. Списки параметров см. в описании каждого способа визуализации, например, [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point#parameters).

Данные будут визуализированы на сцене дашборда.

## Просмотр информации об элементе

Чтобы посмотреть информацию об элементе визуализации (точке, ячейке сетки, соте и т. д.) на карте, используйте следующие способы:

-   Нажмите на элемент на карте. В открывшейся панели отобразится:
    
    -   Вкладка **Данные слоя**: информация о слое в рамках выбранного элемента визуализации (статистика и список результатов).
        
        ![Полная информация об элементе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/item-full-information.png)
    -   Вкладка **На карте**: информация об отдельном элементе на карте: организации, здании, улице и т. д.
        
        ![Элемент на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/item-full-information-map.png)
-   Наведите курсор на элемент. Откроется всплывающая подсказка с краткой справкой об элементе — тултип. В тултипе отобразится:
    
    -   Список атрибутов данных и их значения.
        
        Вы можете настроить список атрибутов, их порядок, а также тип агрегации (только для числовых атрибутов): подробнее см. в разделе [Настройка тултипа](#configuring-tooltip).
        
        ![Тултип с краткой справкой об элементе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/item-tooltip.png)
    -   Цвет элемента визуализации и тип агрегации цвета (функция, на основе которой агрегируются значения атрибута в одном элементе визуализации).
        
        Вы можете выбрать атрибут данных для определения цвета элемента с помощью параметра **Цвет на основе** для любых способов визуализации, а тип агрегации цвета — с помощью параметра **Тип агрегации цвета** (только для способов визуализации [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid), [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin), [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings), [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour), [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster) и [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3)).
        
        ![Тултип с типом агрегации цвета](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/item-tooltip-color.png)

## Настройка тултипа

При настройке визуализации слоя вы можете настроить тултип, указав:

-   Список атрибутов данных, которые будут отображаться в тултипе, и их порядок. Можно настроить список для [одного слоя](#for-one-layer) или сразу для [нескольких слоёв](#for-multiple-layers) (только для наборов данных, загруженных как файл).
    
    Настройка списка атрибутов доступна для слоёв со способами визуализации [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point), [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid), [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin), [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings), [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour), [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster), [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3), [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line) и [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon).
    
-   Тип агрегации атрибута (только для числовых атрибутов): функцию, на основе которой агрегируются значения атрибута, расположенные в одном элементе визуализации.
    
    Настройка типа агрегации атрибута доступна для слоёв со способами визуализации [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid), [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin), [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings), [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour), [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster) и [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
    

### Для одного слоя

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  Чтобы открыть слой, нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите нужный слой.
    
4.  Включите опцию **Настройка тултипа**. Если опция выключена и слой создан из [системного набора данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#built-in-data), в тултипе будут отображаться атрибуты по умолчанию.
    
5.  Настройте тултип:
    
    -   Отметьте атрибуты, которые будут отображаться в тултипе элемента. Доступные значения зависят от данных в выборке.
        
    -   Чтобы изменить порядок атрибутов в тултипе, зажмите атрибут и переместите его в нужное место в списке.
        
    -   Чтобы изменить тип агрегации атрибута (только для числовых атрибутов), нажмите значок ![Меню атрибута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/menu-dots.svg) у нужного атрибута и выберите тип агрегации в списке:
        
        -   `Сумма` — сумма значений.
        -   `Среднее` — среднее значение.
        -   `Медиана` — медианное значение, которое равно или больше, чем 50% значений в группе.
        -   `Минимум` — минимальное значение.
        -   `Максимум` — максимальное значение.
    
      
    ![Настройка списка атрибутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/configuring-tooltip-list.png)

### Для всех слоёв из одного набора данных

Вы можете настроить список атрибутов в тултипе для всех слоёв, созданных из [набора данных, загруженного как файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload). Все слои, созданные из набора, будут по умолчанию использовать эти настройки.

1.  Перейдите на вкладку **Данные**.
    
2.  В карточке нужного набора данных нажмите значок ![Меню набора данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/menu-dots.svg) и выберите **Редактировать**.
    
3.  Включите опцию **Настройка тултипа**. Если опция выключена, в тултипе будут отображаться все атрибуты из набора данных в порядке, указанном при загрузке.
    
4.  Настройте тултип:
    
    -   Отметьте атрибуты, которые будут отображаться в тултипе элемента. Доступные значения зависят от данных в выборке.
        
    -   Чтобы изменить порядок атрибутов в тултипе, зажмите атрибут и переместите его в нужное место в списке.
        
        ![Настройка списка атрибутов для набора данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/configuring-tooltip.png)
5.  В поле **Тултип** справа от списка атрибутов проверьте, как будет отображаться тултип. Нажмите **Применить**.
    

## Что дальше?

-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Узнайте, как работать с [Данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview).
-   Узнайте о возможностях [Слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create), [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create), [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) и [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
-   Познакомьтесь с готовыми [Сценариями аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
