# Изменение выборки данных

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/modify

После [создания выборки данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#usage-scenarios) вы можете её изменить:

-   Применить к исходным данным геофильтры (фильтры по территориям).
-   Применить к исходным данным фильтры по параметрам.
-   Изменить результаты фильтрации вручную, убрав определённые объекты.

Изменить выборку можно для наборов [системных данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#built-in-data) и собственных данных: [загруженных как файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) и [загруженных по API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/api-upload/dynamic-upload).

Если на основе выборки данных созданы слои и виджеты, при изменении выборки в них автоматически отразятся эти изменения. При любых изменениях выборки данные из набора не удаляются.

Также вы можете выполнять с выборками данных другие операции:

-   Применить дополнительную фильтрацию к выборкам данных при работе с дашбордом, не изменяя при этом выборку. См. подробнее в инструкции [Фильтрация данных на сцене](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering).
-   Экспортировать выборки из пользовательских наборов данных. См. подробнее в разделе [Экспорт данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#exporting-data).
-   Если вы [загрузили набор данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) с объектами в виде точек, вы можете вручную добавить новые точки в набор, отредактировать или удалить существующие. См. подробнее в разделе [Изменение набора данных с точками](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#managing-points).

## Изменение выборки

1.  Перейдите на вкладку **Дашборды**.
    
2.  Откройте дашборд.
    
3.  Откройте сцену с помощью стрелок ![Стрелка влево](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/left-arrow-icon.svg) и ![Стрелка вправо](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/right-arrow-icon.svg). Если в дашборде одна сцена, она откроется автоматически.
    
4.  В верхнем меню дашборда нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) и выберите нужный слой.
    
5.  Нажмите значок ![Редактировать выборку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/edit-sample-icon.svg).
    
    ![Кнопка Редактировать выборку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/modify-data-dashboard-823.png)
6.  Чтобы отфильтровать данные по территориям, в окне **Настройки геофильтров** выберите до 50 территорий, для которых будет создана выборка данных. Вы можете использовать стандартные и собственные территории, а также строить полигоны, зоны доступности и окружности на карте. Подробнее см. в разделе [Геофильтры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters). После выбора территорий нажмите **Готово**.
    
7.  Чтобы отфильтровать данные по параметрам, на вкладке **Фильтры** настройте нужные фильтры.
    
8.  Чтобы изменить результаты фильтрации:
    
    1.  Перейдите в раздел **Результаты** и нажмите **Изменить список**.
        
        ![Изменение результатов выборки для созданного слоя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/modify-data-existing-layer.png)
        
    2.  Выберите объекты, которые нужно оставить в выборке.
        
    3.  Нажмите **Применить**.
        
9.  Чтобы закончить редактирование выборки данных, нажмите одну из кнопок:
    
    -   **Обновить слой**: все изменения будут сохранены, и слой будет обновлен.
    -   **Создать слой**: будет создан новый слой, который автоматически добавится на текущую сцену дашборда.
    -   **Назад к слою**: изменения не будут сохранены, откроется текущая сцена дашборда.

## Что дальше?

-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Узнайте, как работать с [Визуализацией данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
-   Узнайте о возможностях [Слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create), [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create), [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) и [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
-   Познакомьтесь с готовыми [Сценариями аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
