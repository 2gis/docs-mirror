# Подключение внешних карт

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/external

Вы можете подключить карту из внешнего источника (например, спутниковые снимки) в форматах Mapbox, TMS, WMS и WMTS. Новые данные накладываются на основную карту 2ГИС и отображаются как отдельный стиль карты.

## Подключение внешней карты

Вы можете добавить не более 15 источников внешних карт.

![Внешняя карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/external-map.png)

1.  Перейдите на вкладку **Главная**.
    
2.  Нажмите значок ![Менеджер стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-icon.svg) в правом нижнем углу карты.
    
3.  Нажмите **Добавить источник**.
    
4.  Укажите данные внешнего источника:
    
    ![Настройки данных карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/external-map-data.png)
    -   **Ссылка** (обязательный параметр): URL источника для получения карты.
        
    -   **Обложка**: изображение, которое будет отображаться для подключенной карты в окне **Настройки карты**. Можно загрузить новое изображение или оставить стандартное.
        
    -   **Тип источника** (обязательный параметр): характеристика источника данных по ссылке. Доступные варианты:
        
        -   **WMS**: стандарт динамического получения географических данных в виде изображений с привязкой к местности.
        -   **WMTS**: стандарт получения кешированных изображений.
        -   **TMS**: формат для отображения предварительно отрисованных тайлов карты через интернет.
        -   **Mapbox**: поставщик подложек для карт. Вместо URL для этого типа требуется указать токен доступа из аккаунта Mapbox.
    -   **Название стиля** (обязательный параметр): имя нового стиля.
        
    -   **Правообладатель**: имя правообладателя. Добавьте, если внешний источник требует его указать. Текст будет отображаться в левом нижнем углу карты.
        
5.  Нажмите **Далее**.
    
6.  Выберите один из вложенных слоёв для отображения. Список слоёв зависит от внешнего источника.
    
    ![Выбор вложенного слоя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/external-map-layer.png)
7.  Нажмите **Добавить**.
    

## Операции с внешними картами

### Редактирование карты

1.  Перейдите на вкладку **Главная**.
2.  Нажмите значок ![Менеджер стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-icon.svg) в правом нижнем углу карты.
3.  Наведите курсор на обложку внешней карты, нажмите значок ![Настройки карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-wheel-icon.svg) и выберите **Редактировать**.
4.  Внесите изменения в данные.

### Наложение карты

![Наложенная карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/external-map-overlay.png)

Вы можете отобразить две карты из внешних источников одновременно, наложив их друг на друга.

1.  Перейдите на вкладку **Главная**.
2.  Нажмите значок ![Менеджер стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-icon.svg) в правом нижнем углу карты.
3.  Наведите курсор на обложку внешней карты, которая будет отображаться сверху, нажмите значок ![Настройки карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-wheel-icon.svg) и выберите **Перекрыть карту**.
4.  Нажмите на обложку другой внешней карты, которая будет отображаться снизу.

Обложки обеих выбранных карт получат зелёную обводку, а на обложке верхней карты появится значок ![Перекрыть карту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/external-map-overlay-icon.svg).

### Снятие наложения карты

1.  Перейдите на вкладку **Главная**.
2.  Нажмите значок ![Менеджер стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-icon.svg) в правом нижнем углу карты.
3.  Нажмите на обложку внешней карты.

### Удаление карты

1.  Перейдите на вкладку **Главная**.
2.  Нажмите значок ![Менеджер стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-icon.svg) в правом нижнем углу карты.
3.  Наведите курсор на обложку внешней карты, нажмите значок ![Настройки карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/style-manager-wheel-icon.svg) и выберите **Удалить**.
4.  Чтобы подтвердить удаление, нажмите **Удалить**.

## Что дальше?

-   [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/start).
-   Узнайте, как [Управлять стилем карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/management).
-   Узнайте, как работать с [Данными](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview) и [Визуализацией данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
-   Узнайте о возможностях [Слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create), [Дашбордов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create), [Сцен](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) и [Виджетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview).
-   Познакомьтесь с готовыми [Сценариями аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
