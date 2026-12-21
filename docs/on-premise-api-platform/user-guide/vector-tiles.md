# Подключение векторных тайлов в формате MVT

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/user-guide/vector-tiles

> [!NOTE]
>
> **примечание**
>
> Тайлы в формате MVT не входят в стандатную поставку. Если вы хотите подключить их, заполните форму на [dev.2gis.ru](https://dev.2gis.ru/onpremise#form).

Сервис Tiles API в составе API-платформы может предоставлять векторные тайлы карт 2ГИС в формате MVT (Mapbox Vector Tiles) для использования в вашей ГИС-системе.

Используйте векторные тайлы в формате MVT, если ваша ГИС-система может работать с ними и не поддерживает формат векторных тайлов 2ГИС или использование [MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/overview/features).

## Типы данных

Векторные тайлы 2ГИС в формате MVT содержат следующие типы данных:

-   полигоны (одноцветные плоские области: районы, озера, 2D-здания и т.д.);
-   линии (дороги, тонкие реки);
-   точки (иконки, надписи);
-   полигоны с высотой (3D-здания);
-   пунктирные линии («зебры», железные дороги);
-   надписи вдоль линий (подписи улиц).

  

Следующие типы данных не поддерживаются в векторных тайлах 2ГИС в формате MVT, но доступны в MapGL JS API:

-   линии с высотой (3D-заборы);
-   линии из стрелок (показывают направление движения на дорогах);
-   3D-модели (деревья, реалистичные здания);
-   точки с физическим размером (разметка на дорогах);
-   3D-полигоны (развязки, насыпи).

## Получение тайлов

1.  Убедитесь, что в вашем контуре установлена API-платформа с сервисом [Tiles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps).
    
2.  В [конфигурационном файле](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-tiles-api) для установки Tiles API укажите тип тайлов `mapbox`:
    
    ```json
    types:
        - kind: mapbox
    ```
    
3.  При использовании сторонних библиотек укажите этот endpoint в качестве источника векторных тайлов:
    
    ```http
    https://<domain>/mapbox/mapbox/{z}/{x}/{y}.mvt
    ```
    
    Где `domain` — доменное имя сервиса Tiles API, которое вы определили при установке.
    
    Объём тайлов — 6–14 ГБ.
    

## Пример

Пример использования тайлов 2ГИС в формате MVT с библиотекой [mapbox-gl-js](https://github.com/mapbox/mapbox-gl-js). Здесь ссылка на тайлы берётся из стиля, который загружается с заданного в `style` адреса.

```html
<!DOCTYPE html><html>
  <head>
      <meta charset="utf-8" />
      <title>MapGL JS API</title>
      <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
      <link href="https://api.mapbox.com/mapbox-gl-js/v3.5.1/mapbox-gl.css" rel="stylesheet" />
      <script src="https://api.mapbox.com/mapbox-gl-js/v3.5.1/mapbox-gl.js"></script>
      <style>
          body {
              margin: 0;
              padding: 0;
          }

          #map {
              position: absolute;
              top: 0;
              bottom: 0;
              width: 100%;
          }

          #zoom-level {
              position: absolute;
              padding: 5px;
              font-family: sans-serif;
              font-size: 14px;
              z-index: 1;
              top: 10px;
              right: 10px;
              background: rgba(255, 255, 255, 0.7);
              text-shadow: -1px -1px 2px #fff;
              border-radius: 5px;
          }

          #theme-switch {
              position: absolute;
              z-index: 1;
              top: 10px;
              right: 120px;
          }
      </style>
  </head>

  <body>
      <div id="theme-switch">
          <button id="theme-switcher" onclick="switchTheme()">day</button>
      </div>
      <div id="zoom-level"></div>
      <div id="map"></div>
      <script>
          mapboxgl.accessToken =
              'pk.eyJ1IjoidGFydGlrb3YiLCJhIjoiY2p1NGI0dGQzMGZ6YzN5czdrdTYwaGlvcyJ9.-JqYeHH6iwTYDuD_AfTulg';
          const tilesKey = 'Your API access key';

          let theme = 'day';

          const map = new mapboxgl.Map({
              container: 'map',
              style: 'https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapbox/style_day/style.json',
              zoom: 14,
              center: [52.30822, 54.898954],
              transformRequest: (inputUrl, resourceType) => {
                  const styleProtocol = 'style://';
                  let outputUrl = inputUrl
                      .replace(/{tilesKey}/g, tilesKey);
                  if (inputUrl.startsWith(styleProtocol)) {
                      outputUrl = new URL('https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapbox/style_' + theme + '/' + inputUrl.substr(styleProtocol.length)).href;
                  }
                  return {
                      url: outputUrl
                  };
              }
          });

          const zoomLevelDisplay = document.getElementById('zoom-level');
          function updateZoomLevel() {
             const zoom = map.getZoom().toFixed(2);
             zoomLevelDisplay.textContent = 'Zoom: ' + zoom;
          }
          map.on('zoom', updateZoomLevel);
          updateZoomLevel();

          function switchTheme() {
              const button = document.getElementById('theme-switcher');
              theme = theme === 'day' ? 'night' : 'day';
              button.innerText = theme;
              map.setStyle('https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapbox/style_' + theme + '/style.json', { diff: false });
          }
      </script>
  </body>
</html>
```
