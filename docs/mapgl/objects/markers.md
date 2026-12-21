# Маркеры

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/markers

## Один маркер

Чтобы добавить маркер (объект [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/class#marker)) на карту, укажите его координаты:

```js
const marker = new mapgl.Marker(map, {
    coordinates: [37.615655, 55.768005],
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Один маркер" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          const marker = new mapgl.Marker(map, {
              coordinates: [37.615655, 55.768005],
          });
      </script>
  </body>
</html>
```

## Несколько маркеров

Чтобы добавить несколько объектов [Marker](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/class#marker) на карту, используйте цикл:

```js
const coords = [
    [37.615655, 55.768005],
    [37.608676, 55.766095],
    [37.612247, 55.754607],
    [37.634183, 55.754402],
    [37.630123, 55.773231],
];
coords.forEach((coord) => {
    const marker = new mapgl.Marker(map, {
        coordinates: coord,
    });
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Несколько маркеров" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          const coords = [
                   [37.615655, 55.768005],
                   [37.608676, 55.766095],
                   [37.612247, 55.754607],
                   [37.634183, 55.754402],
                   [37.630123, 55.773231]
          ];
          coords.forEach((coord) => {
              const marker = new mapgl.Marker(map, {
                  coordinates: coord,
              });
          });
      </script>
  </body>
</html>
```

## Изменение иконки маркера

Чтобы изменить иконку маркера, укажите параметр `icon`:

```js
const marker = new mapgl.Marker(map, {
    coordinates: [37.615655, 55.768005],
    icon: 'https://docs.2gis.com/img/mapgl/marker.svg',
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Изменение иконки маркера" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          const marker = new mapgl.Marker(map, {
              coordinates: [37.615655, 55.768005],
              icon: 'https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/marker.svg',
          });
      </script>
  </body>
</html>
```

## Маркер с текстом

### Добавление текста

Чтобы добавить текст для маркера, укажите параметр `label`:

```js
const marker = new mapgl.Marker(map, {
    coordinates: [37.615655, 55.768005],
    label: {
        text: "Подпись маркера",
    },
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Маркер с текстом" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          const marker = new mapgl.Marker(map, {
              coordinates: [37.615655, 55.768005],
              label: {
                  text: "Подпись маркера",
              },
          });
      </script>
  </body>
</html>
```

### Выравнивание текста

Чтобы изменить расположение текста, укажите параметры `relativeAnchor` и `offset` у `label` (см. [LabelOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#label-options) для полного списка параметров):

```js
// Выравнивание справа по центру
const rightCenter = new mapgl.Marker(map, {
    coordinates: [37.615655, 55.768005],
    icon: '/img/mapgl/marker.svg',
    label: {
        text: 'Выравнивание справа по центру',
        offset: [20, 0],
        relativeAnchor: [0, 0.5],
    },
});
// Выравнивание по левому верхнему краю
const leftTop = new mapgl.Marker(map, {
    coordinates: [37.601921, 55.762252],
    icon: '/img/mapgl/marker.svg',
    label: {
        text: 'Выравнивание по левому верхнему краю',
        offset: [-10, -10],
        relativeAnchor: [1, 1],
    },
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Выравнивание текста" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          // Выравнивание справа по центру
          const rightCenter = new mapgl.Marker(map, {
              coordinates: [37.615655, 55.768005],
              icon: 'https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/marker.svg',
              label: {
                  text: 'Выравнивание справа по центру',
                  offset: [20, 0],
                  relativeAnchor: [0, 0.5],
              },
          });
          // Выравнивание по левому верхнему краю
          const leftTop = new mapgl.Marker(map, {
              coordinates: [37.601921, 55.762252],
              icon: 'https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/marker.svg',
              label: {
                  text: 'Выравнивание по левому верхнему краю',
                  offset: [-10, -10],
                  relativeAnchor: [1, 1],
              },
          });
      </script>
  </body>
</html>
```

### Фон текста

Чтобы добавить фоновое изображение для текста, укажите параметр `image` (см. [LabelImage](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#label-image) для более подробного описания параметров):

```js
const marker = new mapgl.Marker(map, {
    coordinates: [37.615655, 55.768005],
    label: {
        text: "Подпись маркера",
        offset: [0, 25],
        relativeAnchor: [0.5, 0],
        image: {
            url: 'tooltip-top.svg',
            size: [100, 50],
            stretchX: [
                [10, 40],
                [60, 90],
            ],
            stretchY: [[20, 40]],
            padding: [20, 10, 10, 10],
        },
    },
});
```

Подробнее о том, как правильно растягивать фоновое изображение, см. в [примерах текстовых меток](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/labels).

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Маркер с текстом и фоном" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          const marker = new mapgl.Marker(map, {
              coordinates: [37.615655, 55.768005],
              label: {
                  text: "Подпись маркера",
                  offset: [0, 25],
                  relativeAnchor: [0.5, 0],
                  image: {
                      url: 'https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/tooltip-top.svg',
                      size: [100, 50],
                      stretchX: [
                          [10, 40],
                          [60, 90],
                      ],
                      stretchY: [[20, 40]],
                      padding: [20, 10, 10, 10],
                  },
              },
          });
      </script>
  </body>
</html>
```

## События

Чтобы подписаться на события, такие как нажатие на маркер, используйте метод `on()` (см. [DynamicObjectEventTable](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#dynamic-object-event-table) для полного списка событий):

```js
const marker = new mapgl.Marker(map, {
    coordinates: [37.615655, 55.768005],
    icon: 'https://docs.2gis.com/img/mapgl/marker.svg',
});
marker.on('click', (e) => {
    alert('Вы кликнули на маркер');
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Обработка событий маркера" />
      <style>
          html,
          body,
          #container {
              margin: 0;
              width: 100%;
              height: 100%;
              overflow: hidden;
          }
      </style>
  </head>
  <body>
      <div id="container"></div>
      <script src="https://mapgl.2gis.com/api/js/v1"></script>
      <script>
          const map = new mapgl.Map('container', {
              center: [37.615655, 55.768005],
              zoom: 13,
              key: 'Your API access key',
          });
          const marker = new mapgl.Marker(map, {
              coordinates: [37.615655, 55.768005],
              icon: 'https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/marker.svg',
              label: {
                  text: "Подпись маркера",
              },
          });
          marker.on('click', (e) => {
              alert('Вы кликнули на маркер');
          });
      </script>
  </body>
</html>
```
