# Планы этажей

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/configuration/floors

Для некоторых зданий доступны поэтажные планы. Они отображаются на стилевом масштабе 18 и выше.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Поэтажные планы" />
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
      <script>
          function initMap() {
              const map = new mapgl.Map('container', {
                  center: [37.625245, 55.759986],
                  zoom: 19,
                  rotation: -3,
                  pitch: 45,
                  key: 'Your API access key',
              });
          }
      </script>
      <script src="https://mapgl.2gis.com/api/js/v1?callback=initMap" async defer></script>
  </body>
</html>
```

## События

При показе поэтажного плана вызывается событие `floorplanshow` (см. [FloorPlanShowEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#floor-plan-show-event)). При скрытии поэтажного плана вызывается событие `floorplanhide` (см. [FloorPlanHideEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#floor-plan-hide-event)).

Если при показе поэтажного плана был изменён номер текущего этажа (используя [кнопки этажей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/configuration/controls#floor-control) или метод [setFloorPlanLevel()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/class#map/set-floor-plan-level)), то будет вызвано событие `floorlevelchange` (см. [FloorLevelChangeEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#floor-level-change-event)).

Чтобы подписаться на эти события, нужно использовать метод `on()`.

```js
map.on('floorplanshow', (e) => {
    alert('План ' + e.floorPlanId + ' показан.');
});
map.on('floorplanhide', (e) => {
    alert('План ' + e.floorPlanId + ' скрыт.');
});
map.on('floorlevelchange', (e) => {
    alert('Изменён номер этажа.');
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="События в поэтажных планах" />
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
      <script>
          function initMap() {
              const map = new mapgl.Map('container', {
                  center: [37.625245, 55.759986],
                  zoom: 16,
                  rotation: -3,
                  pitch: 45,
                  key: 'Your API access key',
              });

             map.on('floorplanshow', (e) => {
                alert('План ' + e.floorPlanId + ' показан.');
             });

             map.on('floorplanhide', (e) => {
                alert('План ' + e.floorPlanId + ' скрыт.');
             });
          }
      </script>
      <script src="https://mapgl.2gis.com/api/js/v1?callback=initMap" async defer></script>
  </body>
</html>
```

## Изменение номера этажа

Чтобы изменить номер отображаемого этажа, нужно вызвать метод [setFloorPlanLevel()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/class#map/set-floor-plan-level) и указать два параметра: идентификатор плана и индекс этажа. Оба этих значения можно получить, подписавшись на событие [FloorPlanShowEvent](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#floor-plan-show-event).

Пример ниже меняет поведение карты, чтобы при показе поэтажного плана первоначально отображался последний этаж здания. Для этого в обработчике события `floorplanshow` вызывается метод `setFloorPlanLevel()`, в который передаётся индекс последнего этажа.

```js
map.on('floorplanshow', (e) => {
    const length = e.floorLevels.length;
    const { floorLevelIndex } = e.floorLevels[length - 1];
    map.setFloorPlanLevel(e.floorPlanId, floorLevelIndex);
});
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Изменение номера этажа в поэтажных планах" />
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
      <script>
          function initMap() {
              const map = new mapgl.Map('container', {
                  center: [37.625245, 55.759986],
                  zoom: 19,
                  rotation: -3,
                  pitch: 45,
                  key: 'Your API access key',
              });

              map.on('floorplanshow', (e) => {
                  const length = e.floorLevels.length;
                  const { floorLevelIndex } = e.floorLevels[length - 1];
                  map.setFloorPlanLevel(e.floorPlanId, floorLevelIndex);
              });
          }
      </script>
      <script src="https://mapgl.2gis.com/api/js/v1?callback=initMap" async defer></script>
  </body>
</html>
```
