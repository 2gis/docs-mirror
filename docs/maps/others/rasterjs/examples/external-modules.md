# Внешние модули

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/external-modules

## Описание

Ниже приведены примеры подключения и использования внешних модулей. Для получения подробной см. раздел [Внешние модули](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-external-modules).

## Кластеризатор

Кластеризатор часто используется для отображения большого количества маркеров. Код модуля и его документация доступна в [GitHub-репозитории](https://github.com/Leaflet/Leaflet.markercluster) автора. Чтобы подключить кластеризатор к карте:

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Кластеризатор" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
      <link
          rel="stylesheet"
          href="https://unpkg.com/leaflet.markercluster@1.4.1/dist/MarkerCluster.css"
      />
      <link
          rel="stylesheet"
          href="https://unpkg.com/leaflet.markercluster@1.4.1/dist/MarkerCluster.Default.css"
      />
      <script src="https://maps.api.2gis.ru/2.0/cluster_realworld.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              // Загрузка кода модуля
              return DG.plugin(
                  'https://unpkg.com/leaflet.markercluster@1.4.1/dist/leaflet.markercluster.js',
              );
          }).then(function () {
              map = DG.map('map', {
                  center: DG.latLng(54.92, 82.82),
                  zoom: 9,
                  key: 'Your API access key'
              });

              var markers = DG.markerClusterGroup();

              // Обработка координат для установки маркеров
              for (var i = 0; i < addressPoints.length; i++) {
                  var a = addressPoints[i];
                  var title = a[2];
                  var marker = DG.marker([a[0], a[1]], { title: title });
                  marker.bindPopup(title);
                  markers.addLayer(marker);
              }

              map.addLayer(markers);
          });
      </script>
  </body>
</html>
```

## Тепловая карта

Тепловая карта позволяет визуализировать количественные данные в зависимости от географического региона. Интенсивность окраски каждого региона зависит от соответствующих ему значений. Чтобы подключить тепловую карту:

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Тепловая карта" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
      <script src="https://maps.api.2gis.ru/2.0/heat_realworld.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              // Загрузка кода модуля
              return DG.plugin('https://unpkg.com/leaflet.heat@0.2.0/dist/leaflet-heat.js');
          }).then(function () {
              map = DG.map('map', {
                  center: DG.latLng(54.89, 82.45),
                  zoom: 10,
                  key: 'Your API access key'
              });

              DG.heatLayer(addressPoints1).addTo(map);
          });
      </script>
  </body>
</html>
```
