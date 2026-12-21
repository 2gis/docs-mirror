# GeoJSON

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/geojson

## Описание

Ниже приведен пример работы с GeoJSON. Для получения подробной информации см. раздел [GeoJSON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/other-layers#dggeojson).

## Пример использования

Отображение объектов, описанных в формате GeoJSON:

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Работа с GeoJSON" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              var map = DG.map('map', {
                  center: [55.042136, 82.91699],
                  zoom: 16,
                  key: 'Your API access key'
              });

              var data = [
                  {
                      type: 'Feature',
                      properties: {
                          info: 'Маркер',
                      },
                      geometry: {
                          type: 'Point',
                          coordinates: [82.91799, 55.043136],
                      },
                  },
                  {
                      type: 'Feature',
                      properties: {
                          info: 'Полигон',
                      },
                      geometry: {
                          type: 'Polygon',
                          coordinates: [
                              [
                                  [82.91699, 55.042136],
                                  [82.917522, 55.040187],
                                  [82.918063, 55.040235],
                                  [82.91754, 55.042184],
                                  [82.91699, 55.042136],
                              ],
                          ],
                      },
                  },
              ];

              DG.geoJson(data, {
                  onEachFeature: function (feature, layer) {
                      layer.bindPopup(feature.properties.info);
                  },
              }).addTo(map);
          });
      </script>
  </body>
</html>
```
