# Элементы управления

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/controls

## Описание

Ниже приведены примеры добавления, размещения и работы с элементами управления. Для получения подробной информации о работе с элементами управления см. раздел [Элементы управления](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/controls).

## Скрытие элементов управления по умолчанию

Чтобы получить «чистую» карту без лишних элементов управления:

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Скрытие элементов управления по умолчанию" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              var map = DG.map('map', {
                  center: [54.98, 82.89],
                  zoom: 13,
                  fullscreenControl: false,
                  zoomControl: false,
                  key: 'Your API access key',
              });
          });
      </script>
  </body>
</html>
```
