# Начало работы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/start

Чтобы начать работу с RasterJS API, выполните следующие шаги:

1.  [Получите ключ доступа](#get-access-key).
2.  [Подключите библиотеку RasterJS API к вашему проекту](#install-library).
3.  [Инициализируйте карту](#initialize-map).
4.  (Опционально) [Добавьте маркер на карту](#add-marker).

## 1\. Получите ключ доступа

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_raster)
2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к сервису [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview), который предоставляет доступ к растровым тайлам карты. Подробнее о стоимости сервиса см. в разделе [Тарифы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/overview#tariffs).
    
    > [!TIP]
    > 
    > **подсказка**
    > 
    > Если у вас уже есть действующий API-ключ, полученный для RasterJS API, вы можете использовать его с Raster Tiles API до истечения срока действия подписки. Срок действия можно посмотреть в личном кабинете, на вкладке **Главная**.
    

## 2\. Подключите библиотеку

Добавьте следующую строку в код HTML-страницы:

```html
<script src="https://maps.api.2gis.ru/2.0/loader.js?pkg=full&key=YOUR_KEY"></script>
```

Если вы используете npm, см. раздел [Подключение API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-loading).

## 3\. Инициализируйте карту

Чтобы отобразить карту на странице, создайте HTML-элемент, который будет использоваться в роли контейнера, и укажите его размеры:

```html
<body>
    <div id="map" style="width:500px; height:400px"></div>
</body>
```

Чтобы инициализировать карту, вызовите метод [DG.map()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map) и укажите идентификатор контейнера. Ключ доступа уже передан в `loader.js` на шаге 2. Вы также можете указать начальные координаты карты и нужный масштаб:

```html
<script type="text/javascript">
    var map;

    DG.then(function () {
        map = DG.map('map', {
            center: [54.98, 82.89],
            zoom: 13,
        });
    });
</script>
```

Здесь:

-   `center` — координаты центра карты в формате `[широта, долгота]`;
-   `zoom` — уровень масштабирования карты в диапазоне от 1 до 18.

Полный список параметров карты см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map).

## 4\. Добавьте маркер

Чтобы добавить маркер на карту, вызовите метод [DG.marker()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/markers), укажите инстанс карты и координаты маркера:

```html
DG.marker([54.98, 82.89]).addTo(map);
```

Чтобы добавить на карту попап (всплывающий блок) с необходимой информацией, который будет отображаться при клике на маркер:

```html
DG.marker([54.98, 82.89]).addTo(map).bindPopup('Вы кликнули по мне!');
```

Полный список параметров маркера см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/markers).

## Пример кода

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Raster Tiles API</title>
        <script src="https://maps.api.2gis.ru/2.0/loader.js?pkg=full&key=<YOUR_KEY>"></script>
        <script type="text/javascript">
            var map;

            DG.then(function () {
                map = DG.map('map', {
                    center: [54.98, 82.89],
                    zoom: 13,
                });

                DG.marker([54.98, 82.89]).addTo(map).bindPopup('Вы кликнули на маркер');
            });
        </script>
    </head>
    <body>
        <div id="map" style="width:500px; height:400px"></div>
    </body>
</html>
```

## Что дальше?

-   [Примеры использования RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/base).
-   [Справочник RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-loading).
