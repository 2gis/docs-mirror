# RasterJS API

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/overview

RasterJS API — это JavaScript-библиотека, с помощью которой вы можете добавить двумерную карту 2ГИС на ваш сайт.

[В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_raster)

Библиотека позволяет:

-   создавать интерактивные карты на веб-странице;
-   показывать на карте маркеры, попапы и геометрические объекты;
-   определять координаты геообъектов по их названиям и названия по координатам.

```html
<!DOCTYPE html>
<html>

<head>
  <title>RasterJS API</title>
  <meta name="description" content="Карта RasterJS API" />
  <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  <style>
      html,
      body,
      #map {
          height: 100%;
          margin: 0;
      }
  </style>
</head>

<body>
  <div id="map"></div>
  <script>
      DG.then(function () {
          DG.map('map', {
              center: [55.768005, 37.615655],
              zoom: 13,
              key: 'Your API access key',
          });
      });
  </script>
</body>

</html>
```

Вы можете посмотреть примеры использования библиотеки в документации [RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/base).

Исходный код RasterJS API доступен на [GitHub](https://github.com/2gis/mapsapi), проект открыт к предложениям и пулл-реквестам.

## Тарифы и лимиты

-   Стоимость сервиса рассчитывается исходя из количества успешных запросов в месяц к сервису [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview), который предоставляет доступ к растровым тайлам карты. Один запрос соответствует загрузке одного растрового тайла в формате PNG размером 256×256 пикселей.
    
-   Чтобы определить точное количество тайлов для отображения карты:
    
    1.  Определите размер карты для отображения в пикселях (ширина и высота).
    2.  Разделите ширину и высоту карты на 256 (размер одного тайла) и округлите полученные значения до ближайшего целого числа в большую сторону.
    3.  Умножьте количество тайлов по горизонтали на количество тайлов по вертикали.
    
    Полученное число — минимальное количество тайлов, необходимое для отображения видимой области карты. Рекомендуется добавить по одному тайлу с каждой стороны, чтобы обеспечить плавную прокрутку и масштабирование.
    
    Например, чтобы отобразить область карты размером 800×600 пикселей, нужно минимум 12 тайлов (4 по горизонтали и 3 по вертикали), а оптимально — 30 тайлов (6 по горизонтали и 5 по вертикали).
    
-   Безлимитный доступ к библиотеке RasterJS API предоставляется бесплатно.
    
-   Для демо-ключей и ключей, созданных в рамках подписки, действуют лимиты на использование сервиса.
    
-   Актуальную стоимость и лимиты см. в инструкции [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).
    

## Использование с Raster Tiles API

Вы можете использовать библиотеку RasterJS API с сервисом Raster Tiles API в зависимости от варианта его размещения:

-   **Облако**: RasterJS API доступна для использования с облачной версией [Raster Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rastertiles/overview).
-   **On-Premise**: RasterJS API доступна для использования с Tiles API, установленным в закрытом контуре в качестве компонента [API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary) 2ГИС.

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/raster-tiles)

## Что дальше?

-   [Начало работы с RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/start).
-   [Примеры использования RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/base).
-   [Справочник RasterJS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-loading).
