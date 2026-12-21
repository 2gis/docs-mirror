# Создание слоя

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create

**Слой** — это сохранённая [выборка данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#usage-scenarios) с настроенной [визуализацией](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview) на карте.

Вы можете создавать:

-   [Слои с данными](#creating-data-layer) из системных или загруженных наборов. Для таких слоёв вы можете [изменять выборку данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/modify).
-   [Слои с точками](#creating-points-layer). Вы можете создавать точки, отмечая их на карте или указывая координаты, редактировать и удалять. Слой с точками можно использовать только в рамках дашборда, в котором он создан.

Для всех слоёв вы можете настраивать [визуализацию данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview) разными способами, даже если слои созданы из одной выборки данных. Работа со слоями происходит в рамках [сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) дашборда. Помимо слоёв вы можете добавлять на сцены [виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview): с диаграммами на основе данных слоёв, текстом и показателями.

> [!NOTE]
>
> **Доступность в демо-тарифе**
>
> Если у вас [демо-тариф](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/prices), вы можете создать не более трёх слоёв в рамках одной сцены дашборда.

## Создание слоя с данными

#### При работе с дашбордом

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  В верхнем меню дашборда нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg).
    
4.  Нажмите значок ![Создать слой с данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/create-layer-icon.svg).
    
    ![Создание слоя с данными при работе с дашбордом](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layer-create-dashboard-594.png)
5.  Выберите [системный](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#built-in-data) или [загруженный набор данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload).
    
6.  В окне **Настройки геофильтров** выберите до 50 территорий, для которых будет создана выборка данных. Вы можете использовать стандартные и собственные территории, а также строить полигоны, зоны доступности и окружности на карте. Подробнее см. в разделе [Геофильтры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters). После выбора территорий нажмите **Готово**.
    
7.  Если вы выбрали системный набор данных **Пешеходный трафик** или загруженные данные с геометриями в виде линий или полигонов, вверху вкладки **Фильтры** выберите способ отображения данных:
    
    -   **Точки**: в виде точек-центроидов (центров геометрии объектов).
    -   **Геометрии**: в виде реальных геометрий данных (линий или полигонов).
8.  На вкладке **Фильтры** настройте остальные фильтры при необходимости.
    
9.  Нажмите **Создать слой**.
    

Слой автоматически добавится в выбранную сцену дашборда.

#### При работе с данными

![Создание слоя с данными при работе с данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/data-overview.png)

1.  Перейдите на вкладку **Главная** или **Данные**.
    
2.  Выберите [системный](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#built-in-data) или [загруженный набор данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload).
    
3.  В окне **Настройки геофильтров** выберите до 50 территорий, для которых будет создана выборка данных. Вы можете использовать стандартные и собственные территории, а также строить полигоны, зоны доступности и окружности на карте. Подробнее см. в разделе [Геофильтры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters). После выбора территорий нажмите **Готово**.
    
4.  Если вы выбрали системный набор данных **Пешеходный трафик** или загруженные данные с геометриями в виде линий или полигонов, вверху вкладки **Фильтры** выберите способ отображения данных:
    
    -   **Точки**: в виде точек-центроидов (центров геометрии объектов).
    -   **Геометрии**: в виде реальных геометрий данных (линий или полигонов).
5.  На вкладке **Фильтры** настройте остальные фильтры при необходимости.
    
6.  Нажмите **Создать слой**.
    
7.  Введите название слоя.
    
8.  Если у вас создан хотя бы один дашборд, в диалоговом окне выберите дашборд и сцену, в которую добавится слой. Вы можете создать новый дашборд или новую сцену:
    
    -   Чтобы создать дашборд, нажмите **Новый дашборд** и введите название.
    -   Чтобы создать сцену в существующем дашборде, в поле **Выбрать сцену** нажмите значок ![Плюс](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/plus-icon.svg) и введите название.
    
    Нажмите **Создать**.
    
    Если у вас нет созданных дашбордов, будет создан дашборд с одной сценой, в которую автоматически добавится слой с данными.
    

## Создание слоя с точками

Вы можете создавать точки на дашборде, не [загружая набор данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload). Это удобно, если нужно быстро добавить несколько объектов на карту для дополнения анализа данных.

Например, вы создали слой с потенциальными местами для размещения бизнеса с данными по населению, спросу и т. д. Вы можете добавить к нему слой с точками: местами с планируемыми филиалами своей организации. После этого вы можете оценить эффективность каждой локации: настроить визуализацию точек, посчитать агрегированные значения или удельные показатели.

Слой с точками доступен только в рамках дашборда, в котором он создан. Его нельзя использовать в других дашбордах, но можно копировать в другие сцены этого дашборда. Также вы можете [экспортировать точки](#exporting-points).

### Создание точек

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  В верхнем меню дашборда нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg).
    
4.  Нажмите значок ![Создать слой с точками](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/create-points.svg).
    
    ![Создание слоя с точками](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layer-points-create.png)
5.  Нажмите **Добавить объект**.
    
    ![Добавление точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/adding-points-layer.png)
6.  Укажите обязательные параметры точки:
    
    -   **Название**: название точки.
        
    -   **Местоположение**: введите координаты точки вручную, отметьте точку на карте или переставьте значок ![Новый объект](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/add-object.svg) в нужное место на карте.
        
        ![Форма добавления точки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/adding-points-layer-form.png)
        
7.  Нажмите **Сохранить** и затем **Назад к слоям**.
    

### Редактирование точек

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  В верхнем меню дашборда нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите слой с точками.
    
4.  Нажмите значок ![Редактировать выборку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/edit-sample-icon.svg).
    
    ![Редактирование точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/editing-points-layer-823.png)
5.  Выберите точку.
    
6.  Нажмите **Изменить**.
    
7.  Внесите изменения. Вы можете отредактировать:
    
    -   **Название**: название точки.
    -   **Местоположение**: координаты точки. Введите координаты точки вручную, отметьте точку на карте или переставьте значок ![Новый объект](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/add-object.svg) в нужное место на карте.
8.  Нажмите **Сохранить** и затем **Назад к слоям**.
    

### Удаление точек

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  В верхнем меню дашборда нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите слой с точками.
    
4.  Нажмите значок ![Редактировать выборку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/edit-sample-icon.svg).
    
    ![Удаление точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/editing-points-layer-823.png)
5.  Выберите точку.
    
6.  Нажмите **Удалить** и подтвердите удаление.
    
7.  Нажмите **Назад к слоям**.
    

### Экспорт точек

Если вы владелец дашборда или вам [выдан доступ на редактирование дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#granting-access-to-dashboard), вы можете экспортировать точки в формате `.csv`.

1.  Перейдите на вкладку **Дашборды** и откройте дашборд.
    
2.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
3.  В верхнем меню дашборда нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите слой с точками.
    
4.  Нажмите значок ![Редактировать выборку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/edit-sample-icon.svg).
    
    ![Экспорт точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/editing-points-layer-823.png)
5.  Нажмите значок ![Экспортировать точки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/export-dataset.svg).
    
6.  Отметьте чекбоксы у атрибутов, которые нужно включить в итоговую выгрузку.
    
7.  Проверьте результат в режиме предпросмотра. В таблице будет показано только 10 первых строк.
    
8.  Нажмите **Экспорт**.
    
    ![Экспорт данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/dataset-export.png)

Вы можете [загрузить экспортированный набор данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) в 2ГИС Про и использовать его в дальнейшем в других дашбордах.

## Что дальше?

-   Посмотрите доступные [Операции со слоями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage).
-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Узнайте, как работать с [Данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview) и [Визуализацией данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
-   Узнайте о возможностях [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create), [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) и [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
-   Познакомьтесь с готовыми [Сценариями аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
