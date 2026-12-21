# MapGL JS API

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/overview/features

MapGL JS API — это JavaScript-библиотека, при помощи которой вы можете добавить карту 2ГИС в ваше веб-приложение или сайт.

[В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_vector)

Библиотека позволяет:

-   Добавлять трехмерную карту, использующую технологию WebGL и картографические данные 2ГИС, в веб-приложения и сайты.
-   [Вращать, наклонять и масштабировать](https://2gis.github.io/demo/fly/) карту при помощи мыши или сенсорных жестов.
-   Отображать [планы этажей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/configuration/floors) торговых центров и аэропортов.
-   Настраивать внешний вид карты с помощью [редактора стилей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/overview), включая [3D-модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/models), [рельеф](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/terrain) и другие [иммерсивные возможности](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/overview).
-   Добавлять на карту [одиночные маркеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/markers) и [группы маркеров](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/clustering).
-   Добавлять [текстовые метки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/labels) и рисовать [геометрические фигуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/geometries).
-   Строить [автомобильные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/tools/directions#car-route) и [пешеходные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/tools/directions#pedestrian-route) маршруты.
-   Добавлять [попапы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/popups) и [подсказки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/tooltips) к объектам на карте.
-   Настраивать [элементы управления](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/configuration/controls) картой.
-   Работать с [GeoJSON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/geodata/geojson) и [растровыми источниками WMS/WMTS](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/geodata/raster).

Картографические данные поддерживают [стандарты OGC](https://ru.wikipedia.org/wiki/Open_Geospatial_Consortium).

Попробуйте переместить центр карты ниже и изменить масштаб и наклон, чтобы оценить иммерсивный графический режим MapGL JS API:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="Карта MapGL JS API" />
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
              center: [37.643659, 55.746647],
              zoom: 17.5,
              pitch: 45,
              rotation: 1000,
              key: 'Your API access key',
              graphicsPreset: 'immersive',
              style: '8780eed4-0428-4982-b615-aa6cf04d8f5f',
              styleState: {
                  immersiveRoadsOn: true,
              },
          });
      </script>
  </body>
</html>
```

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/map-tiles)

> [!WARNING]
>
> **предупреждение**
>
> Используйте только описанные в документации поля и методы MapGL JS API. Обратная совместимость для недокументированных возможностей не гарантирована.
