# Векторные слои

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/examples/vector-layers

## Описание

Ниже приведены базовые примеры использования геометрических объектов. Для получения подробной информации о работе с векторными слоями см. раздел [Векторные слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/vector-layers).

## Отображение линии

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Отображение линии" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 500px"></div>
      <script>
          DG.then(function () {
              var map, coordinates, polyline;

              map = DG.map('map', {
                  center: [55.036446, 82.897983],
                  zoom: 11,
                  key: 'Your API access key'
              });

              coordinates = [
                  [55.069288, 82.991367],
                  [55.069288, 82.816615],
                  [55.011648, 82.902103],
                  [54.944714, 82.903152],
                  [54.928935, 82.850967],
                  [54.928541, 82.97628],
                  [54.944517, 82.916541],
                  [55.011704, 82.916885],
                  [55.056508, 82.973514],
                  [55.056508, 82.835498],
                  [55.056705, 82.973857],
                  [55.069288, 82.991367],
                  [55.069288, 82.941928],
                  [55.097193, 82.959094],
                  [55.046282, 82.919956],
                  [55.045692, 82.904163],
                  [55.036446, 82.897983],
                  [55.029756, 82.907596],
                  [55.018932, 82.903819],
                  [55.029362, 82.914119],
                  [55.030543, 82.927165],
                  [55.037823, 82.933345],
                  [55.045101, 82.925105],
                  [55.069681, 82.941928],
              ];

              // Создание линии из массива географических точек
              polyline = DG.polyline(coordinates, {
                  color: 'blue',
              }).addTo(map);

              // Подстройка центра карты и масштаб, чтобы линию было видно
              map.fitBounds(polyline.getBounds());
          });
      </script>
  </body>
</html>
```

## Отображение прямоугольников

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Отображение прямоугольников" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              var map,
                  coords1 = [
                      [54.98, 82.87],
                      [54.975, 82.91],
                  ],
                  coords2 = [
                      [54.985, 82.87],
                      [54.982, 82.91],
                  ],
                  coords3 = [
                      [54.99, 82.87],
                      [54.987, 82.91],
                  ],
                  rectangles = DG.featureGroup();

              map = DG.map('map', {
                  center: [54.98, 82.89],
                  zoom: 14,
                  key: 'Your API access key'
              });

              // Добавление прямоугольников в группу
              DG.rectangle(coords1, { color: 'blue' }).addTo(rectangles);
              DG.rectangle(coords2, { color: 'red' }).addTo(rectangles);
              DG.rectangle(coords3, { color: 'green' }).addTo(rectangles);

              // Добавление группы на карту
              rectangles.addTo(map);

              // Подстройка границ карты
              map.fitBounds(rectangles.getBounds());
          });
      </script>
  </body>
</html>
```

## Отображение многоугольников

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Отображение многоугольников" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              var map,
                  coords1 = [
                      [54.98, 82.87],
                      [54.975, 82.91],
                      [54.974, 82.915],
                      [54.971, 82.918],
                      [54.97, 82.921],
                  ],
                  coords2 = [
                      [54.985, 82.875],
                      [54.98, 82.96],
                      [54.979, 82.92],
                      [54.976, 82.923],
                  ],
                  coords3 = [
                      [54.99, 82.88],
                      [54.985, 82.971],
                      [54.984, 82.925],
                      [54.981, 82.928],
                      [54.98, 82.931],
                  ],
                  polygons = DG.featureGroup();

              map = DG.map('map', {
                  center: [54.98, 82.89],
                  zoom: 13,
                  key: 'Your API access key'
              });

              // Добавление многоугольников в группу
              DG.polygon(coords1, { color: 'blue' }).addTo(polygons);
              DG.polygon(coords2, { color: 'red' }).addTo(polygons);
              DG.polygon(coords3, { color: 'green' }).addTo(polygons);

              // Добавление группы на карту
              polygons.addTo(map);

              // Подстройка границ карты
              map.fitBounds(polygons.getBounds());
          });
      </script>
  </body>
</html>
```

## Отображение окружности и круглого маркера

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Отображение окружности и круглого маркера" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              var map = DG.map('map', {
                  center: [54.98, 82.89],
                  zoom: 14,
                  key: 'Your API access key'
              });

              DG.circle([54.98, 82.89], 200, { color: 'red' }).addTo(map);
              DG.circleMarker([54.985, 82.89]).setRadius(100).addTo(map);
          });
      </script>
  </body>
</html>
```

## Векторные слои с подсказками и попапами

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Векторные слои с подсказками и попапами" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          DG.then(function () {
              var map = DG.map('map', {
                  center: [54.98, 82.89],
                  zoom: 14,
                  key: 'Your API access key'
              });

              DG.circle([54.98, 82.87], 200, { color: 'red' })
                  .bindPopup('Круг')
                  .bindLabel('Нажмите на круг')
                  .addTo(map);

              DG.circleMarker([54.985, 82.89])
                  .bindPopup('Круглый маркер')
                  .bindLabel('Нажмите на круглый маркер')
                  .setRadius(100)
                  .addTo(map);

              DG.rectangle(
                  [
                      [54.98, 82.87],
                      [54.975, 82.91],
                  ],
                  { color: 'green' },
              )
                  .bindPopup('Прямоугольник')
                  .bindLabel('Нажми на прямоугольник')
                  .addTo(map);

              DG.polygon(
                  [
                      [54.985, 82.875],
                      [54.98, 82.96],
                      [54.979, 82.92],
                  ],
                  { color: 'yellow' },
              )
                  .bindPopup('Многоугольник')
                  .bindLabel('Нажмите на многоугольник')
                  .addTo(map);
          });
      </script>
  </body>
</html>
```

## Анимация отрисовки ломаной

```html
<!DOCTYPE html>
<html>
  <head>
      <title>RasterJS API</title>
      <meta name="description" content="Анимация отрисовки ломаной" />
      <script src="https://maps.api.2gis.ru/2.0/loader.js"></script>
  </head>
  <body>
      <input id="playAnimation" type="button" value="Запустить анимацию" />
      <div id="map" style="width: 100%; height: 400px"></div>
      <script>
          var playAnimationButton = document.getElementById('playAnimation');

          DG.then(function () {
              var map = DG.map('map', {
                  center: [54.98, 82.94],
                  zoom: 13,
                  key: 'Your API access key'
              });

              playAnimation.onclick = function () {
                  var polyline = DG.polyline([]).addTo(map),
                      counter = 0;

                  (function draw() {
                      polyline.addLatLng([54.98, 82.89 + counter / 10000]);

                      if (++counter < 1000) {
                          window.setTimeout(draw, 10);
                      } else {
                          counter = 0;
                          draw();
                      }
                  })();
              };
          });
      </script>
  </body>
</html>
```
