# Способы передвижения

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/types

Чтобы указать способ передвижения по маршруту (вид транспорта или движение пешком), используйте параметр `transport`.

Для общественного транспорта необходимо явно указать его вид: один или несколько. Для остальных способов передвижения по умолчанию строится маршрут на автомобиле: в запросе передаётся значение параметра `transport: driving`. Вы можете указать другой способ передвижения.

Пример построения маршрутов для разных способов передвижения:

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Routing API</title>
  <meta name="description" content="Построение маршрутов с разными способами передвижения через Routing API" />
  <style>
      html,
      body,
      #container {
          margin: 0;
          width: 100%;
          height: 100%;
          overflow: hidden;
      }

      select {
          border: 0;
          padding: 4px 10px;
          font-size: 13px;
          box-shadow: 0 1px 3px 0 rgba(38, 38, 38, 0.5);
          border-radius: 4px;
      }
  </style>
</head>

<body>
  <div id="container"></div>
  <script src="https://mapgl.2gis.com/api/js/v1"></script>
  <script>
      const reqUrl = `https://routing.api.2gis.com/routing/7.0.0/global?key=Your directions API access key`;

      let points = [
          {
              "type": "stop",
              "lon": 37.582591,
              "lat": 55.775364
          },
          {
              "type": "stop",
              "lon": 37.656625,
              "lat": 55.765036
          }
      ];

      const map = new mapgl.Map('container', {
          center: [37.615655, 55.768005],
          zoom: 13,
          key: 'Your API access key',
      });

      const controlsHtml = `<div class="controls">
          <select name="transport">
             <option value="driving" selected>На автомобиле</option>
             <option value="taxi">На такси</option>
             <option value="bicycle">На велосипеде</option>
             <option value="scooter">На самокате</option>
             <option value="motorcycle">На мотоцикле</option>
             <option value="truck">На грузовом транспорте</option>
             <option value="walking">Пешком</option>
          </select>
       </div>`;

      new mapgl.Control(map, controlsHtml, {
          position: "topLeft"
      });

      const transportSelectEl = document.querySelector('select[name="transport"]');

      const startMarker = new mapgl.Marker(map, {
          coordinates: [points[0].lon, points[0].lat],
          size: [32, 32],
          anchor: [16, 32],
          icon: 'https://disk.2gis.com/styles/assets/icons/start-2ec1e40c6a9f2b81815b42a4932012e3d6eda12e44b8591415424847c0f35260.svg'
      });

      const endMarker = new mapgl.Marker(map, {
          coordinates: [points[1].lon, points[1].lat],
          size: [32, 32],
          anchor: [16, 32],
          icon: 'https://disk.2gis.com/styles/assets/icons/finish-22966aee51020ebd9f1a6c0a4a5e4333cb5f8a18fbffeeee693b7e18e6e5df78.svg'
      });

      let routeLine;

      function fetchRoute() {
          const transport = transportSelectEl.value;

          let filters = [];
          switch (transport) {
              case "driving":
                  filters = ["dirt_road", "toll_road", "ferry"];
                  break;
              case "taxi":
                  filters = ["dirt_road", "toll_road", "ferry"];
                  break;
              case "bicycle":
                  filters = ["ban_car_road", "ban_stairway"];
                  break;
              case "scooter":
                  filters = ["ban_car_road", "ban_stairway"];
                  break;
              case "motorcycle":
                  filters = ["dirt_road", "toll_road", "ferry"];
                  break;
              case "truck":
                  filters = ["dirt_road", "toll_road"];
                  break;
              case "walking":
                  filters = ["dirt_road", "ferry", "highway", "ban_stairway"];
                  points = points.map(point => ({ ...point, type: "walking" }));
                  break;
              default:
                  points = points.map(point => ({ ...point, type: "stop" }));
                  break;
          }

          fetch(reqUrl, {
              method: "POST",
              headers: {
                  "Content-Type": "application/json"
              },
              body: JSON.stringify({
                  points,
                  locale: "ru",
                  transport,
                  filters,
                  output: "detailed"
              })
          })
              .then((res) => {
                  if (!res.ok) {
                      throw new Error(`Ошибка HTTP! Статус: ${res.status}`);
                  }
                  return res.json();
              })
              .then((parsed) => {
                  if (parsed.result && parsed.result.length > 0) {
                      const coordinates = parsed.result[0].maneuvers
                          .flatMap((maneuver) => {
                              if (
                                  maneuver.outcoming_path &&
                                  maneuver.outcoming_path.geometry &&
                                  maneuver.outcoming_path.geometry.length > 0
                              ) {
                                  return maneuver.outcoming_path.geometry
                                      .flatMap((geometry) => {
                                          const selection = geometry.selection;
                                          return selection
                                              .replace("LINESTRING(", "")
                                              .replace(")", "")
                                              .split(",")
                                              .map((point) => point.trim().split(" ").map(Number));
                                      });
                              }
                              return [];
                          });

                      if (coordinates.length > 0) {
                          renderRoute(coordinates);
                      } else {
                          console.error("Координаты не найдены в ответе");
                      }
                  } else {
                      console.error("Маршрут не найден в ответе");
                  }
              })
              .catch((err) => console.error("Ошибка при получении данных маршрута:", err.message || err));
      }

      function renderRoute(coordinates) {
          if (routeLine) {
              routeLine.destroy();
          }
          routeLine = new mapgl.Polyline(map, {
              coordinates,
              width: 6,
              color: "#0078FF",
          });
      }

      transportSelectEl.addEventListener("change", fetchRoute);

      fetchRoute();
  </script>
</body>

</html>
```

## На автомобиле

Чтобы построить маршрут на автомобиле, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
    
-   `transport: driving` — способ передвижения: на автомобиле.
    
-   `filters` — избегание определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги.
    -   `toll_road` — платные дороги.
    -   `ferry` — переправы.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "stop",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "stop",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "driving",
    "filters": [
        "dirt_road",
        "toll_road",
        "ferry"
    ],
    "output": "detailed",
    "locale": "ru"
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "toll_road",
>             "ferry"
>         ],
>         "locale": "ru",
>         "output": "detailed",
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "stop"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "stop"
>             }
>         ],
>         "transport": "driving"
>     },
>     "result": [
>         {
>             "algorithm": "с учётом пробок",
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "5529894481513881746",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "8510204947968158096",
>                     "outcoming_path": {
>                         "distance": 1018,
>                         "duration": 400,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 300,
>                                 "selection": "LINESTRING(37.583086 55.775486, 37.583150 55.775405, 37.583231 55.775307, 37.583253 55.775281, 37.583307 55.775231, 37.583444 55.775139, 37.583539 55.775074, 37.583571 55.775051, 37.583758 55.774941, 37.584051 55.774769, 37.584528 55.774490, 37.584715 55.774380, 37.584995 55.774215, 37.585056 55.774180, 37.585086 55.774162, 37.585701 55.773802, 37.586019 55.773616, 37.586202 55.773508, 37.586336 55.773430)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 329,
>                                 "selection": "LINESTRING(37.586336 55.773430, 37.586461 55.773356, 37.586789 55.773163, 37.587075 55.772996, 37.587113 55.772973, 37.587238 55.772900, 37.587446 55.772778, 37.587668 55.772648, 37.587824 55.772557, 37.588158 55.772360, 37.588212 55.772329, 37.588581 55.772112, 37.588708 55.772038, 37.588822 55.771970, 37.589876 55.771353, 37.589952 55.771308, 37.590055 55.771248)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 39,
>                                 "selection": "LINESTRING(37.590055 55.771248, 37.590487 55.770994)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 144,
>                                 "selection": "LINESTRING(37.590487 55.770994, 37.590573 55.770943, 37.590753 55.770838, 37.591406 55.770455, 37.592022 55.770093, 37.592101 55.770047)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.592101 55.770047, 37.592212 55.769983)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.592212 55.769983, 37.592449 55.769843)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 176,
>                                 "selection": "LINESTRING(37.592449 55.769843, 37.592770 55.769654, 37.593209 55.769397, 37.593661 55.769131, 37.593700 55.769108, 37.593817 55.769040, 37.593994 55.768937, 37.594028 55.768916, 37.594239 55.768793, 37.594289 55.768763, 37.594431 55.768680)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "1 км прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Большая Садовая",
>                     "icon": "crossroad_right",
>                     "id": "2802699180434504310",
>                     "outcoming_path": {
>                         "distance": 1626,
>                         "duration": 268,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 746,
>                                 "selection": "LINESTRING(37.594431 55.768680, 37.594346 55.768628, 37.593543 55.768059, 37.593308 55.767862, 37.592814 55.767453, 37.592717 55.767386, 37.592365 55.767140, 37.591674 55.766659, 37.591448 55.766501, 37.591024 55.766200, 37.590734 55.765995, 37.590646 55.765932, 37.590323 55.765704, 37.590212 55.765625, 37.589852 55.765370, 37.589556 55.765142, 37.589238 55.764885, 37.588929 55.764616, 37.588592 55.764313, 37.588277 55.764015, 37.588007 55.763744, 37.587735 55.763438, 37.587531 55.763196)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 269,
>                                 "selection": "LINESTRING(37.587531 55.763196, 37.587417 55.763061, 37.587347 55.762978, 37.586968 55.762487, 37.586911 55.762414, 37.586792 55.762252, 37.586305 55.761590, 37.586265 55.761535, 37.585827 55.760940)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 204,
>                                 "selection": "LINESTRING(37.585827 55.760940, 37.585436 55.760408, 37.585400 55.760360, 37.585361 55.760297, 37.585229 55.760091, 37.584994 55.759724, 37.584986 55.759712, 37.584873 55.759517, 37.584848 55.759474, 37.584719 55.759224, 37.584702 55.759192)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 41,
>                                 "selection": "LINESTRING(37.584702 55.759192, 37.584583 55.758920, 37.584552 55.758831)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 244,
>                                 "selection": "LINESTRING(37.584552 55.758831, 37.584540 55.758798, 37.584481 55.758631, 37.584447 55.758512, 37.584395 55.758321, 37.584344 55.758079, 37.584186 55.757315, 37.584176 55.757269, 37.584125 55.757023, 37.584043 55.756629)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 122,
>                                 "selection": "LINESTRING(37.584043 55.756629, 37.583822 55.755538)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Большая Садовая"
>                         ]
>                     },
>                     "outcoming_path_comment": "1.6 км прямо",
>                     "turn_angle": 83,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь правее на ул. Новинский бульвар",
>                     "icon": "crossroad_keep_right",
>                     "id": "18368196783820151025",
>                     "outcoming_path": {
>                         "distance": 287,
>                         "duration": 39,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 145,
>                                 "selection": "LINESTRING(37.583822 55.755538, 37.583700 55.755320, 37.583677 55.755270, 37.583651 55.755185, 37.583580 55.754874, 37.583460 55.754497, 37.583368 55.754261)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 26,
>                                 "selection": "LINESTRING(37.583368 55.754261, 37.583347 55.754147, 37.583324 55.754018)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 73,
>                                 "selection": "LINESTRING(37.583324 55.754018, 37.583209 55.753360)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 43,
>                                 "selection": "LINESTRING(37.583209 55.753360, 37.583139 55.752970)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новинский бульвар"
>                         ]
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 10,
>                     "turn_direction": "keep_right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Новинский бульвар",
>                     "icon": "turn_over_right_hand",
>                     "id": "8365504894827299474",
>                     "outcoming_path": {
>                         "distance": 91,
>                         "duration": 17,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 45,
>                                 "selection": "LINESTRING(37.583139 55.752970, 37.583154 55.752938, 37.583184 55.752911, 37.583221 55.752892, 37.583281 55.752879, 37.583339 55.752872, 37.583584 55.752866, 37.583623 55.752870, 37.583655 55.752880, 37.583683 55.752898, 37.583702 55.752933)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 46,
>                                 "selection": "LINESTRING(37.583702 55.752933, 37.583775 55.753348)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новинский бульвар"
>                         ]
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь левее на ул. Новинский бульвар",
>                     "icon": "crossroad_keep_left",
>                     "id": "11221678527303585669",
>                     "outcoming_path": {
>                         "distance": 6154,
>                         "duration": 1147,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 215,
>                                 "selection": "LINESTRING(37.583775 55.753348, 37.584019 55.754613, 37.584049 55.754877, 37.584040 55.754980, 37.584014 55.755103, 37.583987 55.755277)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 1714,
>                                 "selection": "LINESTRING(37.583987 55.755277, 37.583989 55.755285, 37.584368 55.757099, 37.584373 55.757134, 37.584393 55.757231, 37.584599 55.758224, 37.584616 55.758305, 37.584701 55.758610, 37.584799 55.758885, 37.584902 55.759123, 37.584918 55.759161, 37.584980 55.759280, 37.585062 55.759437, 37.585108 55.759517, 37.585197 55.759670, 37.585321 55.759863, 37.585480 55.760112, 37.585610 55.760316, 37.585641 55.760359, 37.585860 55.760655, 37.586396 55.761385, 37.586592 55.761651, 37.586717 55.761822, 37.586860 55.762016, 37.587004 55.762212, 37.587116 55.762364, 37.587445 55.762789, 37.587551 55.762927, 37.587782 55.763201, 37.587849 55.763280, 37.587936 55.763384, 37.588134 55.763606, 37.588203 55.763684, 37.588416 55.763898, 37.588471 55.763953, 37.588784 55.764248, 37.588984 55.764428, 37.589118 55.764549, 37.589422 55.764814, 37.589738 55.765068, 37.590030 55.765294, 37.590045 55.765304, 37.590722 55.765784, 37.590908 55.765916, 37.591349 55.766228, 37.591622 55.766422, 37.591802 55.766547, 37.591951 55.766651, 37.592175 55.766807, 37.592529 55.767054, 37.592988 55.767375, 37.593622 55.767817, 37.594008 55.768087, 37.594339 55.768318, 37.594632 55.768511, 37.594932 55.768694, 37.595214 55.768858, 37.595486 55.769004)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 81,
>                                 "selection": "LINESTRING(37.595486 55.769004, 37.596007 55.769269, 37.596454 55.769495)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.596454 55.769495, 37.596797 55.769669)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 87,
>                                 "selection": "LINESTRING(37.596797 55.769669, 37.597193 55.769869, 37.597838 55.770195)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 464,
>                                 "selection": "LINESTRING(37.597838 55.770195, 37.598115 55.770332, 37.598389 55.770458, 37.598674 55.770579, 37.599125 55.770758, 37.599606 55.770937, 37.599820 55.771001, 37.600450 55.771189, 37.600775 55.771293, 37.601329 55.771460, 37.602336 55.771763, 37.602421 55.771789, 37.602861 55.771922, 37.603929 55.772247, 37.604227 55.772338)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 832,
>                                 "selection": "LINESTRING(37.604227 55.772338, 37.604516 55.772426, 37.605210 55.772564, 37.605213 55.772565, 37.605268 55.772575, 37.605728 55.772651, 37.605822 55.772664, 37.607062 55.772839, 37.607333 55.772877, 37.607382 55.772884, 37.608251 55.772986, 37.608986 55.773080, 37.609121 55.773096, 37.609234 55.773109, 37.610156 55.773194, 37.610728 55.773247, 37.611026 55.773277, 37.611498 55.773310, 37.612248 55.773363, 37.612442 55.773370, 37.613457 55.773408, 37.615054 55.773470, 37.617345 55.773557)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 370,
>                                 "selection": "LINESTRING(37.617345 55.773557, 37.619000 55.773621, 37.619209 55.773628, 37.621035 55.773684, 37.621922 55.773690, 37.623161 55.773671, 37.623250 55.773668)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 250,
>                                 "selection": "LINESTRING(37.623250 55.773668, 37.624510 55.773622, 37.625672 55.773548, 37.625906 55.773531, 37.626549 55.773483, 37.627213 55.773398)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 63,
>                                 "selection": "LINESTRING(37.627213 55.773398, 37.627407 55.773378, 37.627898 55.773317, 37.628220 55.773274)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 937,
>                                 "selection": "LINESTRING(37.628220 55.773274, 37.629057 55.773153, 37.630300 55.772978, 37.630537 55.772946, 37.631810 55.772768, 37.631859 55.772761, 37.632302 55.772699, 37.632528 55.772668, 37.633038 55.772597, 37.633286 55.772569, 37.633809 55.772511, 37.635934 55.772276, 37.636482 55.772197, 37.636863 55.772130, 37.637246 55.772053, 37.637383 55.772024, 37.637746 55.771946, 37.638398 55.771787, 37.638671 55.771709, 37.639223 55.771539, 37.639458 55.771467, 37.640138 55.771258, 37.641596 55.770815, 37.642386 55.770573)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 23,
>                                 "selection": "LINESTRING(37.642386 55.770573, 37.642720 55.770474)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 207,
>                                 "selection": "LINESTRING(37.642720 55.770474, 37.642942 55.770406, 37.643525 55.770234, 37.643708 55.770178, 37.643975 55.770092, 37.644348 55.769976, 37.644647 55.769882, 37.645657 55.769580)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.645657 55.769580, 37.645818 55.769531)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.645818 55.769531, 37.646121 55.769442)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 114,
>                                 "selection": "LINESTRING(37.646121 55.769442, 37.646389 55.769364, 37.647223 55.769158, 37.647789 55.769017)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 737,
>                                 "selection": "LINESTRING(37.647789 55.769017, 37.648564 55.768776, 37.649337 55.768557, 37.649691 55.768459, 37.649817 55.768424, 37.649886 55.768391, 37.650113 55.768283, 37.650280 55.768171, 37.651022 55.767635, 37.651497 55.767307, 37.651966 55.766988, 37.652654 55.766522, 37.653423 55.765990, 37.653591 55.765874, 37.653911 55.765652, 37.654967 55.764923, 37.655597 55.764466, 37.655881 55.764258)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новинский бульвар"
>                         ]
>                     },
>                     "outcoming_path_comment": "6.2 км прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "keep_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Садовая-Черногрязская",
>                     "icon": "turn_over_right_hand",
>                     "id": "962700350221198162",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 56,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.655881 55.764258, 37.655917 55.764246, 37.655955 55.764239, 37.655993 55.764237, 37.656027 55.764240, 37.656049 55.764245, 37.656067 55.764253, 37.656086 55.764271, 37.656095 55.764288, 37.656094 55.764310, 37.656076 55.764339)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.656076 55.764339, 37.655591 55.764691)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "639459655903424408",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691, 37.655782 55.764778, 37.655867 55.764818)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818, 37.656014 55.764887)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.656014 55.764887, 37.656064 55.764909)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "13491273228026454946",
>                     "outcoming_path": {
>                         "distance": 93,
>                         "duration": 27,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.656064 55.764909, 37.656554 55.764570, 37.656591 55.764558, 37.656635 55.764560, 37.656674 55.764578, 37.656728 55.764601, 37.656741 55.764609, 37.656749 55.764617, 37.656755 55.764630, 37.656755 55.764641, 37.656749 55.764655, 37.656538 55.764857)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "2775084780291387804",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.656538 55.764857, 37.656510 55.764857, 37.656485 55.764865, 37.656303 55.764992)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -46,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "9319051003474376131",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 5,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656303 55.764992, 37.656543 55.765075, 37.656553 55.765080)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 0.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-cr-back.m9/carrouting/1772714887.499477",
>             "total_distance": 9415,
>             "total_duration": 1977,
>             "type": "carrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "9.4"
>             },
>             "ui_total_duration": "32 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "с учётом пробок",
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "4369426651612749916",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "7045656088097411278",
>                     "outcoming_path": {
>                         "distance": 30,
>                         "duration": 11,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.583086 55.775486, 37.583150 55.775405)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.583150 55.775405, 37.583231 55.775307, 37.583253 55.775281, 37.583307 55.775231)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "16647374906835537493",
>                     "outcoming_path": {
>                         "distance": 164,
>                         "duration": 140,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.583307 55.775231, 37.583561 55.775318)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 58,
>                                 "selection": "LINESTRING(37.583561 55.775318, 37.583628 55.775341, 37.583734 55.775385, 37.583827 55.775434, 37.584035 55.775570, 37.584217 55.775689)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 72,
>                                 "selection": "LINESTRING(37.584217 55.775689, 37.584347 55.775775, 37.584624 55.775956, 37.584979 55.776188)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 16,
>                                 "selection": "LINESTRING(37.584979 55.776188, 37.585058 55.776240, 37.585154 55.776303)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -92,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "8719336620023475404",
>                     "outcoming_path": {
>                         "distance": 2824,
>                         "duration": 1102,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 278,
>                                 "selection": "LINESTRING(37.585154 55.776303, 37.585445 55.776157, 37.585492 55.776131, 37.585658 55.776039, 37.586214 55.775714, 37.588010 55.774663, 37.588280 55.774505)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 365,
>                                 "selection": "LINESTRING(37.588280 55.774505, 37.590369 55.773281, 37.590635 55.773126, 37.592026 55.772311, 37.592333 55.772132)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 158,
>                                 "selection": "LINESTRING(37.592333 55.772132, 37.594081 55.771108)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 244,
>                                 "selection": "LINESTRING(37.594081 55.771108, 37.594993 55.770574, 37.595598 55.770219, 37.595740 55.770136, 37.595903 55.770019, 37.596125 55.769859, 37.596682 55.769461, 37.596711 55.769445)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 211,
>                                 "selection": "LINESTRING(37.596711 55.769445, 37.597332 55.769104, 37.598026 55.768722, 37.599143 55.768109)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 444,
>                                 "selection": "LINESTRING(37.599143 55.768109, 37.599686 55.767811, 37.600043 55.767616, 37.600420 55.767408, 37.600897 55.767147, 37.601521 55.766805, 37.601900 55.766596, 37.602422 55.766310, 37.603289 55.765833, 37.603830 55.765536, 37.604201 55.765332, 37.604264 55.765298)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 83,
>                                 "selection": "LINESTRING(37.604264 55.765298, 37.605221 55.764772)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 589,
>                                 "selection": "LINESTRING(37.605221 55.764772, 37.605331 55.764712, 37.605589 55.764564, 37.605755 55.764468, 37.605892 55.764379, 37.605943 55.764346, 37.606052 55.764261, 37.606330 55.764042, 37.607409 55.763195, 37.608277 55.762513, 37.608419 55.762402, 37.608663 55.762210, 37.608964 55.761973, 37.609189 55.761797, 37.609668 55.761364, 37.610581 55.760402)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 153,
>                                 "selection": "LINESTRING(37.610581 55.760402, 37.611732 55.759187)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 19,
>                                 "selection": "LINESTRING(37.611732 55.759187, 37.611881 55.759030)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 156,
>                                 "selection": "LINESTRING(37.611881 55.759030, 37.612156 55.758740, 37.612480 55.758397, 37.612745 55.758176, 37.613042 55.757957, 37.613061 55.757943, 37.613220 55.757842)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 124,
>                                 "selection": "LINESTRING(37.613220 55.757842, 37.613439 55.757702, 37.614188 55.757327, 37.614359 55.757241, 37.614424 55.757209, 37.614692 55.757075)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "1-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "2.8 км прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Охотный Ряд",
>                     "icon": "crossroad_left",
>                     "id": "12294848244034193524",
>                     "outcoming_path": {
>                         "distance": 711,
>                         "duration": 138,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 25,
>                                 "selection": "LINESTRING(37.614692 55.757075, 37.614880 55.756984, 37.615022 55.756943)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 182,
>                                 "selection": "LINESTRING(37.615022 55.756943, 37.615076 55.756942, 37.615157 55.756952, 37.615216 55.756962, 37.615276 55.756977, 37.615375 55.757008, 37.615474 55.757045, 37.615885 55.757209, 37.616106 55.757348, 37.617164 55.758021)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.617164 55.758021, 37.617490 55.758218)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 228,
>                                 "selection": "LINESTRING(37.617490 55.758218, 37.617688 55.758337, 37.617914 55.758435, 37.618154 55.758495, 37.618405 55.758539, 37.618690 55.758588, 37.619878 55.758794, 37.620053 55.758825, 37.620388 55.758883, 37.620854 55.758964)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 246,
>                                 "selection": "LINESTRING(37.620854 55.758964, 37.621520 55.759079, 37.622236 55.759179, 37.622780 55.759255, 37.623755 55.759390, 37.624658 55.759515)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Охотный Ряд"
>                         ]
>                     },
>                     "outcoming_path_comment": "700 м прямо",
>                     "turn_angle": -60,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь правее на ул. Новая площадь",
>                     "icon": "crossroad_keep_right",
>                     "id": "3061145068364379463",
>                     "outcoming_path": {
>                         "distance": 477,
>                         "duration": 101,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 142,
>                                 "selection": "LINESTRING(37.624658 55.759515, 37.625049 55.759532, 37.625210 55.759535, 37.625387 55.759532, 37.625526 55.759521, 37.625663 55.759504, 37.625747 55.759487, 37.625791 55.759478, 37.625904 55.759444, 37.625994 55.759402, 37.626075 55.759353, 37.626542 55.759020)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 320,
>                                 "selection": "LINESTRING(37.626542 55.759020, 37.626797 55.758837, 37.627134 55.758596, 37.627309 55.758471, 37.627604 55.758260, 37.627872 55.758068, 37.629510 55.756897, 37.629731 55.756739)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.629731 55.756739, 37.629801 55.756689, 37.629850 55.756654, 37.629895 55.756632)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новая площадь"
>                         ]
>                     },
>                     "outcoming_path_comment": "500 м прямо",
>                     "turn_angle": 10,
>                     "turn_direction": "keep_right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. площадь Ильинские Ворота",
>                     "icon": "crossroad_left",
>                     "id": "9271194936881460459",
>                     "outcoming_path": {
>                         "distance": 1861,
>                         "duration": 601,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 19,
>                                 "selection": "LINESTRING(37.629895 55.756632, 37.629978 55.756619, 37.630038 55.756617, 37.630106 55.756623, 37.630198 55.756645)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 106,
>                                 "selection": "LINESTRING(37.630198 55.756645, 37.630971 55.756953, 37.631358 55.757108, 37.631510 55.757168, 37.631622 55.757199)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 878,
>                                 "selection": "LINESTRING(37.631622 55.757199, 37.631670 55.757213, 37.631827 55.757252, 37.631923 55.757272, 37.632087 55.757308, 37.632317 55.757358, 37.632359 55.757366, 37.632614 55.757414, 37.632704 55.757432, 37.633055 55.757485, 37.633207 55.757503, 37.633488 55.757537, 37.633724 55.757566, 37.633783 55.757573, 37.634140 55.757600, 37.634746 55.757634, 37.635261 55.757663, 37.635590 55.757681, 37.635743 55.757690, 37.636312 55.757722, 37.636337 55.757724, 37.636550 55.757739, 37.636752 55.757770, 37.636968 55.757820, 37.637080 55.757845, 37.637735 55.757996, 37.638128 55.758086, 37.638437 55.758157, 37.638642 55.758204, 37.639772 55.758464, 37.639913 55.758496, 37.640505 55.758599, 37.640845 55.758658, 37.641213 55.758722, 37.641348 55.758745, 37.641594 55.758788, 37.641693 55.758805, 37.642116 55.758876, 37.643212 55.759058, 37.643303 55.759069, 37.643928 55.759139, 37.643976 55.759145, 37.644427 55.759197, 37.645136 55.759277, 37.645355 55.759302)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 48,
>                                 "selection": "LINESTRING(37.645355 55.759302, 37.646107 55.759386)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 810,
>                                 "selection": "LINESTRING(37.646107 55.759386, 37.646278 55.759405, 37.646352 55.759417, 37.646405 55.759425, 37.646523 55.759444, 37.646640 55.759462, 37.647064 55.759528, 37.647326 55.759581, 37.647435 55.759604, 37.647605 55.759639, 37.647686 55.759656, 37.647877 55.759695, 37.648082 55.759738, 37.648147 55.759758, 37.648266 55.759794, 37.648531 55.759893, 37.648620 55.759926, 37.648975 55.760098, 37.649122 55.760169, 37.649457 55.760331, 37.649506 55.760360, 37.649573 55.760399, 37.649617 55.760428, 37.649720 55.760498, 37.649886 55.760610, 37.649948 55.760653, 37.650400 55.760959, 37.650498 55.761026, 37.650552 55.761063, 37.650625 55.761112, 37.650686 55.761152, 37.650723 55.761176, 37.651595 55.761747, 37.651709 55.761822, 37.651900 55.761947, 37.651980 55.761999, 37.652258 55.762182, 37.652370 55.762250, 37.652487 55.762314, 37.652695 55.762420, 37.652816 55.762482, 37.652856 55.762503, 37.653203 55.762681, 37.653603 55.762887, 37.653911 55.763044, 37.654023 55.763099, 37.654131 55.763152, 37.654208 55.763189, 37.654436 55.763298, 37.654489 55.763323, 37.654911 55.763513, 37.655096 55.763596, 37.655188 55.763638, 37.655250 55.763663, 37.655523 55.763774, 37.655742 55.763856, 37.655887 55.763910, 37.655978 55.763942, 37.656208 55.764020)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Ильинские Ворота"
>                         ]
>                     },
>                     "outcoming_path_comment": "1.9 км прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Садовая-Черногрязская",
>                     "icon": "crossroad_left",
>                     "id": "6987007306150548910",
>                     "outcoming_path": {
>                         "distance": 98,
>                         "duration": 89,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.656208 55.764020, 37.656416 55.764092)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 83,
>                                 "selection": "LINESTRING(37.656416 55.764092, 37.656235 55.764223, 37.656076 55.764339, 37.655591 55.764691)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": -97,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "2317707450621278900",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691, 37.655782 55.764778, 37.655867 55.764818)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818, 37.656014 55.764887)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.656014 55.764887, 37.656064 55.764909)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "3927960075168426733",
>                     "outcoming_path": {
>                         "distance": 93,
>                         "duration": 26,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.656064 55.764909, 37.656554 55.764570, 37.656591 55.764558, 37.656635 55.764560, 37.656674 55.764578, 37.656728 55.764601, 37.656741 55.764609, 37.656749 55.764617, 37.656755 55.764630, 37.656755 55.764641, 37.656749 55.764655, 37.656538 55.764857)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "598799797993451626",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.656538 55.764857, 37.656510 55.764857, 37.656485 55.764865, 37.656303 55.764992)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -46,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "6909168488469301390",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 5,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656303 55.764992, 37.656543 55.765075, 37.656553 55.765080)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 0.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-cr-back.m9/carrouting/1772714887.500813",
>             "total_distance": 6333,
>             "total_duration": 2229,
>             "type": "carrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.3"
>             },
>             "ui_total_duration": "37 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## На такси

При построении маршрута на такси учитываются параметры обычного автомобильного маршрута и выделенные полосы для общественного транспорта.

Чтобы построить маршрут на такси, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
    
-   `transport: taxi` — способ передвижения: на такси.
    
-   `filters` — исключение определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги.
    -   `toll_road` — платные дороги.
    -   `ferry` — переправы.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "stop",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "stop",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "taxi",
    "filters": [
        "dirt_road",
        "toll_road",
        "ferry"
    ],
    "output": "detailed",
    "locale": "ru"
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "toll_road",
>             "ferry"
>         ],
>         "locale": "ru",
>         "output": "detailed",
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "stop"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "stop"
>             }
>         ],
>         "transport": "taxi"
>     },
>     "result": [
>         {
>             "algorithm": "учтём выделенные полосы и пробки",
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "920465216353754945",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "6806775436618891899",
>                     "outcoming_path": {
>                         "distance": 509,
>                         "duration": 244,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.583086 55.775486, 37.583150 55.775405)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.583150 55.775405, 37.583231 55.775307, 37.583253 55.775281, 37.583307 55.775231)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 270,
>                                 "selection": "LINESTRING(37.583307 55.775231, 37.583444 55.775139, 37.583539 55.775074, 37.583571 55.775051, 37.583758 55.774941, 37.584051 55.774769, 37.584528 55.774490, 37.584715 55.774380, 37.584995 55.774215, 37.585056 55.774180, 37.585086 55.774162, 37.585701 55.773802, 37.586019 55.773616, 37.586202 55.773508, 37.586336 55.773430)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 165,
>                                 "selection": "LINESTRING(37.586336 55.773430, 37.586461 55.773356, 37.586789 55.773163, 37.587075 55.772996, 37.587113 55.772973, 37.587238 55.772900, 37.587446 55.772778, 37.587668 55.772648, 37.587824 55.772557, 37.588158 55.772360, 37.588212 55.772329)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 44,
>                                 "selection": "LINESTRING(37.588212 55.772329, 37.588581 55.772112, 37.588708 55.772038)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "500 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Васильевская",
>                     "icon": "crossroad_left",
>                     "id": "6609757881067630408",
>                     "outcoming_path": {
>                         "distance": 230,
>                         "duration": 97,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 223,
>                                 "selection": "LINESTRING(37.588708 55.772038, 37.588824 55.772103, 37.588938 55.772168, 37.589561 55.772519, 37.589644 55.772566, 37.589753 55.772628, 37.590258 55.772912, 37.590321 55.772949, 37.590525 55.773064, 37.590635 55.773126, 37.590786 55.773209, 37.590890 55.773267, 37.591282 55.773479)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 7,
>                                 "selection": "LINESTRING(37.591282 55.773479, 37.591366 55.773525)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Васильевская"
>                         ]
>                     },
>                     "outcoming_path_comment": "250 м прямо",
>                     "turn_angle": -91,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 2-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "7487395249727778111",
>                     "outcoming_path": {
>                         "distance": 301,
>                         "duration": 155,
>                         "geometry": [
>                             {
>                                 "color": "slow-jams",
>                                 "length": 120,
>                                 "selection": "LINESTRING(37.591366 55.773525, 37.591455 55.773474, 37.591671 55.773347, 37.591824 55.773258, 37.592596 55.772807, 37.592733 55.772726)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 181,
>                                 "selection": "LINESTRING(37.592733 55.772726, 37.592824 55.772674, 37.593035 55.772550, 37.593465 55.772299, 37.593484 55.772289, 37.593690 55.772168, 37.593771 55.772121, 37.593907 55.772041, 37.594263 55.771833, 37.594718 55.771567, 37.594780 55.771531)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "2-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. 1-й Тверской-Ямской переулок",
>                     "icon": "crossroad_left",
>                     "id": "10467114520665200312",
>                     "outcoming_path": {
>                         "distance": 174,
>                         "duration": 70,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 174,
>                                 "selection": "LINESTRING(37.594780 55.771531, 37.594841 55.771564, 37.594881 55.771585, 37.595304 55.771812, 37.595704 55.772027, 37.595806 55.772081, 37.595894 55.772128, 37.596753 55.772588, 37.596834 55.772632)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "1-й Тверской-Ямской переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 4-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "14596483624217727211",
>                     "outcoming_path": {
>                         "distance": 183,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 183,
>                                 "selection": "LINESTRING(37.596834 55.772632, 37.596908 55.772588, 37.597141 55.772452, 37.597349 55.772331, 37.597721 55.772113, 37.598051 55.771921, 37.598556 55.771625, 37.598820 55.771471, 37.598908 55.771419)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "4-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Оружейный переулок",
>                     "icon": "crossroad_right",
>                     "id": "5908701774774351299",
>                     "outcoming_path": {
>                         "distance": 89,
>                         "duration": 24,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 89,
>                                 "selection": "LINESTRING(37.598908 55.771419, 37.597742 55.770949)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Оружейный переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 98,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь левее",
>                     "icon": "crossroad_keep_left",
>                     "id": "14967175616974165852",
>                     "outcoming_path": {
>                         "distance": 112,
>                         "duration": 51,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 112,
>                                 "selection": "LINESTRING(37.597742 55.770949, 37.597322 55.770779, 37.597245 55.770734, 37.597197 55.770689, 37.597175 55.770645, 37.597174 55.770599, 37.597186 55.770557, 37.597215 55.770514, 37.597261 55.770473, 37.597375 55.770397, 37.597450 55.770347, 37.597491 55.770320, 37.597716 55.770172)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": -29,
>                     "turn_direction": "keep_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Садовая-Триумфальная",
>                     "icon": "crossroad_left",
>                     "id": "1002878907772941043",
>                     "outcoming_path": {
>                         "distance": 4041,
>                         "duration": 856,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 19,
>                                 "selection": "LINESTRING(37.597716 55.770172, 37.597809 55.770140, 37.597831 55.770135, 37.597862 55.770132, 37.597883 55.770133, 37.597914 55.770137, 37.598008 55.770158)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 457,
>                                 "selection": "LINESTRING(37.598008 55.770158, 37.598076 55.770192, 37.598210 55.770249, 37.599275 55.770728, 37.599882 55.770936, 37.600050 55.770989, 37.600407 55.771103, 37.600831 55.771230, 37.600914 55.771254, 37.600957 55.771272, 37.601329 55.771460, 37.602336 55.771763, 37.602421 55.771789, 37.602861 55.771922, 37.603929 55.772247, 37.604227 55.772338)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 185,
>                                 "selection": "LINESTRING(37.604227 55.772338, 37.604516 55.772426, 37.605210 55.772564, 37.605213 55.772565, 37.605268 55.772575, 37.605728 55.772651, 37.605822 55.772664, 37.607062 55.772839)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.607062 55.772839, 37.607333 55.772877)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 105,
>                                 "selection": "LINESTRING(37.607333 55.772877, 37.607382 55.772884, 37.608251 55.772986, 37.608986 55.773080)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 525,
>                                 "selection": "LINESTRING(37.608986 55.773080, 37.609121 55.773096, 37.609234 55.773109, 37.610156 55.773194, 37.610728 55.773247, 37.611026 55.773277, 37.611498 55.773310, 37.612248 55.773363, 37.612442 55.773370, 37.613457 55.773408, 37.615054 55.773470, 37.617345 55.773557)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 370,
>                                 "selection": "LINESTRING(37.617345 55.773557, 37.619000 55.773621, 37.619209 55.773628, 37.621035 55.773684, 37.621922 55.773690, 37.623161 55.773671, 37.623250 55.773668)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 293,
>                                 "selection": "LINESTRING(37.623250 55.773668, 37.624510 55.773622, 37.625672 55.773548, 37.625906 55.773531, 37.626549 55.773483, 37.627213 55.773398, 37.627407 55.773378, 37.627898 55.773317)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 154,
>                                 "selection": "LINESTRING(37.627898 55.773317, 37.628220 55.773274, 37.629057 55.773153, 37.630300 55.772978)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 100,
>                                 "selection": "LINESTRING(37.630300 55.772978, 37.630537 55.772946, 37.631810 55.772768, 37.631859 55.772761)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.631859 55.772761, 37.632302 55.772699)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 94,
>                                 "selection": "LINESTRING(37.632302 55.772699, 37.632528 55.772668, 37.633038 55.772597, 37.633286 55.772569, 37.633809 55.772511)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 231,
>                                 "selection": "LINESTRING(37.633809 55.772511, 37.635934 55.772276, 37.636482 55.772197, 37.636863 55.772130, 37.637246 55.772053, 37.637383 55.772024)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 429,
>                                 "selection": "LINESTRING(37.637383 55.772024, 37.637746 55.771946, 37.638398 55.771787, 37.638671 55.771709, 37.639223 55.771539, 37.639458 55.771467, 37.640138 55.771258, 37.641596 55.770815, 37.642386 55.770573, 37.642720 55.770474, 37.642942 55.770406, 37.643525 55.770234)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 32,
>                                 "selection": "LINESTRING(37.643525 55.770234, 37.643708 55.770178, 37.643975 55.770092)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 26,
>                                 "selection": "LINESTRING(37.643975 55.770092, 37.644348 55.769976)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 104,
>                                 "selection": "LINESTRING(37.644348 55.769976, 37.644647 55.769882, 37.645657 55.769580, 37.645818 55.769531)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 135,
>                                 "selection": "LINESTRING(37.645818 55.769531, 37.646121 55.769442, 37.646389 55.769364, 37.647223 55.769158, 37.647789 55.769017)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 644,
>                                 "selection": "LINESTRING(37.647789 55.769017, 37.648564 55.768776, 37.649337 55.768557, 37.649691 55.768459, 37.649817 55.768424, 37.649886 55.768391, 37.650113 55.768283, 37.650280 55.768171, 37.651022 55.767635, 37.651497 55.767307, 37.651966 55.766988, 37.652654 55.766522, 37.653423 55.765990, 37.653591 55.765874, 37.653911 55.765652, 37.654967 55.764923)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.654967 55.764923, 37.655597 55.764466, 37.655881 55.764258)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Триумфальная"
>                         ]
>                     },
>                     "outcoming_path_comment": "4 км прямо",
>                     "turn_angle": -91,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Садовая-Черногрязская",
>                     "icon": "turn_over_right_hand",
>                     "id": "13286414157113954509",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 52,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.655881 55.764258, 37.655917 55.764246, 37.655955 55.764239, 37.655993 55.764237, 37.656027 55.764240, 37.656049 55.764245, 37.656067 55.764253, 37.656086 55.764271, 37.656095 55.764288, 37.656094 55.764310, 37.656076 55.764339)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.656076 55.764339, 37.655591 55.764691)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "2719051255351405144",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691, 37.655782 55.764778, 37.655867 55.764818)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818, 37.656014 55.764887)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.656014 55.764887, 37.656064 55.764909)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "5346105627530538634",
>                     "outcoming_path": {
>                         "distance": 93,
>                         "duration": 25,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.656064 55.764909, 37.656554 55.764570, 37.656591 55.764558, 37.656635 55.764560, 37.656674 55.764578, 37.656728 55.764601, 37.656741 55.764609, 37.656749 55.764617, 37.656755 55.764630, 37.656755 55.764641, 37.656749 55.764655, 37.656538 55.764857)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "1318899555527200608",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.656538 55.764857, 37.656510 55.764857, 37.656485 55.764865, 37.656303 55.764992)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -46,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "16299676055191541528",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 5,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656303 55.764992, 37.656543 55.765075, 37.656553 55.765080)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 0.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-tax-back.m1/taxirouting/1772715395.984578",
>             "total_distance": 5878,
>             "total_duration": 1648,
>             "type": "taxirouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "5.9"
>             },
>             "ui_total_duration": "27 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "учтём выделенные полосы и пробки",
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "10953371326689827522",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "11211916664825199617",
>                     "outcoming_path": {
>                         "distance": 30,
>                         "duration": 13,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.583086 55.775486, 37.583150 55.775405, 37.583231 55.775307, 37.583253 55.775281, 37.583307 55.775231)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "11384896322393880127",
>                     "outcoming_path": {
>                         "distance": 164,
>                         "duration": 68,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.583307 55.775231, 37.583561 55.775318)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 58,
>                                 "selection": "LINESTRING(37.583561 55.775318, 37.583628 55.775341, 37.583734 55.775385, 37.583827 55.775434, 37.584035 55.775570, 37.584217 55.775689)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 79,
>                                 "public_transport_lane": true,
>                                 "selection": "LINESTRING(37.584217 55.775689, 37.584347 55.775775, 37.584624 55.775956, 37.584979 55.776188, 37.585058 55.776240)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 9,
>                                 "public_transport_lane": true,
>                                 "selection": "LINESTRING(37.585058 55.776240, 37.585154 55.776303)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -92,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "17862837784226229369",
>                     "outcoming_path": {
>                         "distance": 2824,
>                         "duration": 843,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 491,
>                                 "selection": "LINESTRING(37.585154 55.776303, 37.585445 55.776157, 37.585492 55.776131, 37.585658 55.776039, 37.586214 55.775714, 37.588010 55.774663, 37.588280 55.774505, 37.590369 55.773281, 37.590635 55.773126)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 125,
>                                 "selection": "LINESTRING(37.590635 55.773126, 37.592026 55.772311)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 27,
>                                 "selection": "LINESTRING(37.592026 55.772311, 37.592333 55.772132)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 158,
>                                 "selection": "LINESTRING(37.592333 55.772132, 37.594081 55.771108)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 244,
>                                 "selection": "LINESTRING(37.594081 55.771108, 37.594993 55.770574, 37.595598 55.770219, 37.595740 55.770136, 37.595903 55.770019, 37.596125 55.769859, 37.596682 55.769461, 37.596711 55.769445)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 211,
>                                 "selection": "LINESTRING(37.596711 55.769445, 37.597332 55.769104, 37.598026 55.768722, 37.599143 55.768109)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 152,
>                                 "selection": "LINESTRING(37.599143 55.768109, 37.599686 55.767811, 37.600043 55.767616, 37.600420 55.767408, 37.600897 55.767147)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 964,
>                                 "selection": "LINESTRING(37.600897 55.767147, 37.601521 55.766805, 37.601900 55.766596, 37.602422 55.766310, 37.603289 55.765833, 37.603830 55.765536, 37.604201 55.765332, 37.604264 55.765298, 37.605221 55.764772, 37.605331 55.764712, 37.605589 55.764564, 37.605755 55.764468, 37.605892 55.764379, 37.605943 55.764346, 37.606052 55.764261, 37.606330 55.764042, 37.607409 55.763195, 37.608277 55.762513, 37.608419 55.762402, 37.608663 55.762210, 37.608964 55.761973, 37.609189 55.761797, 37.609668 55.761364, 37.610581 55.760402)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 208,
>                                 "selection": "LINESTRING(37.610581 55.760402, 37.611732 55.759187, 37.611881 55.759030, 37.612156 55.758740)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 103,
>                                 "selection": "LINESTRING(37.612156 55.758740, 37.612480 55.758397, 37.612745 55.758176, 37.613042 55.757957)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 141,
>                                 "selection": "LINESTRING(37.613042 55.757957, 37.613061 55.757943, 37.613220 55.757842, 37.613439 55.757702, 37.614188 55.757327, 37.614359 55.757241, 37.614424 55.757209, 37.614692 55.757075)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "1-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "2.8 км прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Охотный Ряд",
>                     "icon": "crossroad_left",
>                     "id": "4877605771334156066",
>                     "outcoming_path": {
>                         "distance": 711,
>                         "duration": 142,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 25,
>                                 "selection": "LINESTRING(37.614692 55.757075, 37.614880 55.756984, 37.615022 55.756943)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 440,
>                                 "selection": "LINESTRING(37.615022 55.756943, 37.615076 55.756942, 37.615157 55.756952, 37.615216 55.756962, 37.615276 55.756977, 37.615375 55.757008, 37.615474 55.757045, 37.615885 55.757209, 37.616106 55.757348, 37.617164 55.758021, 37.617490 55.758218, 37.617688 55.758337, 37.617914 55.758435, 37.618154 55.758495, 37.618405 55.758539, 37.618690 55.758588, 37.619878 55.758794, 37.620053 55.758825, 37.620388 55.758883, 37.620854 55.758964)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 188,
>                                 "public_transport_lane": true,
>                                 "selection": "LINESTRING(37.620854 55.758964, 37.621520 55.759079, 37.622236 55.759179, 37.622780 55.759255, 37.623755 55.759390)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 58,
>                                 "public_transport_lane": true,
>                                 "selection": "LINESTRING(37.623755 55.759390, 37.624658 55.759515)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Охотный Ряд"
>                         ]
>                     },
>                     "outcoming_path_comment": "700 м прямо",
>                     "turn_angle": -60,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь правее на ул. Новая площадь",
>                     "icon": "crossroad_keep_right",
>                     "id": "6522967238110211462",
>                     "outcoming_path": {
>                         "distance": 477,
>                         "duration": 165,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 462,
>                                 "selection": "LINESTRING(37.624658 55.759515, 37.625049 55.759532, 37.625210 55.759535, 37.625387 55.759532, 37.625526 55.759521, 37.625663 55.759504, 37.625747 55.759487, 37.625791 55.759478, 37.625904 55.759444, 37.625994 55.759402, 37.626075 55.759353, 37.626542 55.759020, 37.626797 55.758837, 37.627134 55.758596, 37.627309 55.758471, 37.627604 55.758260, 37.627872 55.758068, 37.629510 55.756897, 37.629731 55.756739)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.629731 55.756739, 37.629801 55.756689, 37.629850 55.756654, 37.629895 55.756632)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новая площадь"
>                         ]
>                     },
>                     "outcoming_path_comment": "500 м прямо",
>                     "turn_angle": 10,
>                     "turn_direction": "keep_right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. площадь Ильинские Ворота",
>                     "icon": "crossroad_left",
>                     "id": "6693510811665348416",
>                     "outcoming_path": {
>                         "distance": 1861,
>                         "duration": 572,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 19,
>                                 "selection": "LINESTRING(37.629895 55.756632, 37.629978 55.756619, 37.630038 55.756617, 37.630106 55.756623, 37.630198 55.756645)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 88,
>                                 "selection": "LINESTRING(37.630198 55.756645, 37.630971 55.756953, 37.631358 55.757108)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 465,
>                                 "selection": "LINESTRING(37.631358 55.757108, 37.631510 55.757168, 37.631622 55.757199, 37.631670 55.757213, 37.631827 55.757252, 37.631923 55.757272, 37.632087 55.757308, 37.632317 55.757358, 37.632359 55.757366, 37.632614 55.757414, 37.632704 55.757432, 37.633055 55.757485, 37.633207 55.757503, 37.633488 55.757537, 37.633724 55.757566, 37.633783 55.757573, 37.634140 55.757600, 37.634746 55.757634, 37.635261 55.757663, 37.635590 55.757681, 37.635743 55.757690, 37.636312 55.757722, 37.636337 55.757724, 37.636550 55.757739, 37.636752 55.757770, 37.636968 55.757820, 37.637080 55.757845, 37.637735 55.757996, 37.638128 55.758086, 37.638437 55.758157, 37.638642 55.758204)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 76,
>                                 "selection": "LINESTRING(37.638642 55.758204, 37.639772 55.758464)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.639772 55.758464, 37.639913 55.758496)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 346,
>                                 "selection": "LINESTRING(37.639913 55.758496, 37.640505 55.758599, 37.640845 55.758658, 37.641213 55.758722, 37.641348 55.758745, 37.641594 55.758788, 37.641693 55.758805, 37.642116 55.758876, 37.643212 55.759058, 37.643303 55.759069, 37.643928 55.759139, 37.643976 55.759145, 37.644427 55.759197, 37.645136 55.759277, 37.645355 55.759302)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 48,
>                                 "selection": "LINESTRING(37.645355 55.759302, 37.646107 55.759386)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 14,
>                                 "selection": "LINESTRING(37.646107 55.759386, 37.646278 55.759405, 37.646352 55.759417)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 796,
>                                 "selection": "LINESTRING(37.646352 55.759417, 37.646405 55.759425, 37.646523 55.759444, 37.646640 55.759462, 37.647064 55.759528, 37.647326 55.759581, 37.647435 55.759604, 37.647605 55.759639, 37.647686 55.759656, 37.647877 55.759695, 37.648082 55.759738, 37.648147 55.759758, 37.648266 55.759794, 37.648531 55.759893, 37.648620 55.759926, 37.648975 55.760098, 37.649122 55.760169, 37.649457 55.760331, 37.649506 55.760360, 37.649573 55.760399, 37.649617 55.760428, 37.649720 55.760498, 37.649886 55.760610, 37.649948 55.760653, 37.650400 55.760959, 37.650498 55.761026, 37.650552 55.761063, 37.650625 55.761112, 37.650686 55.761152, 37.650723 55.761176, 37.651595 55.761747, 37.651709 55.761822, 37.651900 55.761947, 37.651980 55.761999, 37.652258 55.762182, 37.652370 55.762250, 37.652487 55.762314, 37.652695 55.762420, 37.652816 55.762482, 37.652856 55.762503, 37.653203 55.762681, 37.653603 55.762887, 37.653911 55.763044, 37.654023 55.763099, 37.654131 55.763152, 37.654208 55.763189, 37.654436 55.763298, 37.654489 55.763323, 37.654911 55.763513, 37.655096 55.763596, 37.655188 55.763638, 37.655250 55.763663, 37.655523 55.763774, 37.655742 55.763856, 37.655887 55.763910, 37.655978 55.763942, 37.656208 55.764020)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Ильинские Ворота"
>                         ]
>                     },
>                     "outcoming_path_comment": "1.9 км прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Садовая-Черногрязская",
>                     "icon": "crossroad_left",
>                     "id": "2816043834990064336",
>                     "outcoming_path": {
>                         "distance": 98,
>                         "duration": 72,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.656208 55.764020, 37.656416 55.764092)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 83,
>                                 "selection": "LINESTRING(37.656416 55.764092, 37.656235 55.764223, 37.656076 55.764339, 37.655591 55.764691)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": -97,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "6926332735164478758",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691, 37.655782 55.764778, 37.655867 55.764818)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818, 37.656014 55.764887)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.656014 55.764887, 37.656064 55.764909)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "5367251321083571674",
>                     "outcoming_path": {
>                         "distance": 93,
>                         "duration": 25,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.656064 55.764909, 37.656554 55.764570, 37.656591 55.764558, 37.656635 55.764560, 37.656674 55.764578, 37.656728 55.764601, 37.656741 55.764609, 37.656749 55.764617, 37.656755 55.764630, 37.656755 55.764641, 37.656749 55.764655, 37.656538 55.764857)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "11008284284218689129",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.656538 55.764857, 37.656510 55.764857, 37.656485 55.764865, 37.656303 55.764992)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -46,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "15296099717473006539",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 5,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656303 55.764992, 37.656543 55.765075, 37.656553 55.765080)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 0.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-tax-back.m1/taxirouting/1772715395.985619",
>             "total_distance": 6333,
>             "total_duration": 1920,
>             "type": "taxirouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.3"
>             },
>             "ui_total_duration": "32 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## На велосипеде

При построении маршрута для проезда на велосипеде учитываются автомобильные дороги, велосипедные дорожки и тротуары. Вы можете настроить избегание автомобильных дорог и лестниц без пандусов, а также включить в ответ информацию о перепадах высот на маршруте.

Чтобы построить маршрут на велосипеде, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
    
-   `transport: bicycle` — способ передвижения: на велосипеде.
    
-   `filters` — исключение определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги.
    -   `ferry` — паромные переправы.
    -   `highway` — магистральные дороги (магистральные улицы города, междугородние трассы и федеральные трассы).
    -   `ban_car_road` — автомобильные дороги.
    -   `ban_stairway` — лестницы без пандусов.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    
-   `need_altitudes: true` — информация о высотах на маршруте.
    

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "stop",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "stop",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "bicycle",
    "filters": [
        "dirt_road",
        "ferry",
        "highway",
        "ban_car_road",
        "ban_stairway"
    ],
    "output": "detailed",
    "locale": "ru",
    "need_altitudes": true
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "ferry",
>             "highway",
>             "ban_car_road",
>             "ban_stairway"
>         ],
>         "locale": "ru",
>         "need_altitudes": true,
>         "output": "detailed",
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "stop"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "stop"
>             }
>         ],
>         "transport": "bicycle"
>     },
>     "result": [
>         {
>             "algorithm": "безопасный",
>             "altitudes_info": {
>                 "elevation_gain": 6750,
>                 "elevation_loss": 7020,
>                 "max_altitude": 18070,
>                 "max_road_angle": 7,
>                 "min_altitude": 15900
>             },
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.582732 55.775427)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "id": "17172905127689846368",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "2231515460490147030",
>                     "outcoming_path": {
>                         "distance": 6729,
>                         "duration": 1950,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, -1, -2, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0)",
>                                 "length": 324,
>                                 "selection": "LINESTRING(37.582732 55.775427 17300, 37.582792 55.775442 17300, 37.582634 55.775643 17280, 37.582525 55.775781 17280, 37.582362 55.775987 17290, 37.582308 55.776117 17290, 37.582292 55.776158 17290, 37.582270 55.776212 17290, 37.582021 55.776526 17220, 37.582011 55.776539 17210, 37.582001 55.776551 17210, 37.581796 55.776810 17220, 37.581812 55.776856 17220, 37.581834 55.776926 17220, 37.582132 55.777094 17190, 37.582338 55.777211 17200, 37.582482 55.777292 17200, 37.582620 55.777370 17190, 37.583213 55.777710 17330, 37.583226 55.777717 17330, 37.583315 55.777750 17320, 37.583416 55.777767 17320, 37.583500 55.777783 17320)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, -1, 0, 0, 1, 2, 1)",
>                                 "length": 103,
>                                 "selection": "LINESTRING(37.583500 55.777783 17320, 37.583719 55.777921 17360, 37.583772 55.777955 17360, 37.583803 55.777970 17360, 37.583846 55.777982 17350, 37.583892 55.777988 17350, 37.583930 55.777988 17350, 37.584460 55.777927 17480, 37.584869 55.777880 17650, 37.584977 55.777866 17680)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.584977 55.777866 17680, 37.585084 55.778054 17680, 37.585187 55.778046 17680)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 8,
>                                 "selection": "LINESTRING(37.585187 55.778046 17680, 37.585315 55.778032 17680)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 1, 0, -1, 0, 0, 0, -1, 0)",
>                                 "length": 148,
>                                 "selection": "LINESTRING(37.585315 55.778032 17680, 37.585434 55.778019 17690, 37.585478 55.778178 17690, 37.585754 55.778015 17720, 37.585936 55.777909 17750, 37.586054 55.777840 17760, 37.586125 55.777799 17750, 37.586223 55.777741 17740, 37.586328 55.777680 17750, 37.586711 55.777457 17790, 37.586778 55.777500 17780, 37.586843 55.777469 17780)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.586843 55.777469 17780, 37.586989 55.777398 17770)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, -1, 0, 0, 1, 0, 0)",
>                                 "length": 185,
>                                 "selection": "LINESTRING(37.586989 55.777398 17770, 37.587695 55.777860 17850, 37.587795 55.777926 17840, 37.587857 55.777896 17830, 37.588159 55.777750 17850, 37.588473 55.777598 17880, 37.588580 55.777546 17910, 37.588953 55.777365 17920, 37.589107 55.777290 17930)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 4,
>                                 "selection": "LINESTRING(37.589107 55.777290 17930, 37.589056 55.777257 17930)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1)",
>                                 "length": 875,
>                                 "selection": "LINESTRING(37.589056 55.777257 17930, 37.589629 55.776979 17930, 37.589712 55.776939 17950, 37.590526 55.776543 17940, 37.590827 55.776397 17940, 37.591127 55.776251 17940, 37.591153 55.776238 17940, 37.591160 55.776228 17940, 37.591160 55.776220 17940, 37.591155 55.776213 17940, 37.591229 55.776172 17950, 37.591285 55.776140 17950, 37.591302 55.776141 17950, 37.591325 55.776135 17950, 37.591780 55.775902 17970, 37.592081 55.775661 17990, 37.592393 55.775412 17970, 37.593003 55.774783 17950, 37.593140 55.774714 17960, 37.593188 55.774692 17960, 37.593247 55.774725 17960, 37.593407 55.774635 17960, 37.593491 55.774586 17960, 37.593856 55.774372 17970, 37.594049 55.774259 17990, 37.594318 55.774102 18000, 37.594686 55.773886 18030, 37.594774 55.773836 18040, 37.594863 55.773783 18030, 37.594953 55.773731 18030, 37.595721 55.773282 18030, 37.595961 55.773142 18010, 37.596416 55.772876 18000, 37.596750 55.772681 18000, 37.596834 55.772632 18010, 37.596908 55.772588 18000, 37.597141 55.772452 18020, 37.597349 55.772331 18030, 37.597721 55.772113 18050, 37.598051 55.771921 18070, 37.598556 55.771625 17960)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 5,
>                                 "selection": "LINESTRING(37.598556 55.771625 17960, 37.598483 55.771595 18000)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, -1, -2, 0, -1, 3)",
>                                 "length": 104,
>                                 "selection": "LINESTRING(37.598483 55.771595 18000, 37.598747 55.771442 17790, 37.598820 55.771471 17780, 37.598908 55.771498 17740, 37.599495 55.771674 17780, 37.599768 55.771756 17690, 37.599827 55.771694 17760)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 0, 0, -1, -1, -1, 1, 0, 0, 0, 1, 0, 1)",
>                                 "length": 332,
>                                 "selection": "LINESTRING(37.599827 55.771694 17760, 37.599888 55.771630 17750, 37.600245 55.771497 17720, 37.600371 55.771428 17740, 37.600408 55.771493 17730, 37.600446 55.771529 17730, 37.600495 55.771556 17730, 37.600562 55.771578 17720, 37.600629 55.771588 17700, 37.600698 55.771594 17690, 37.600854 55.771617 17710, 37.601888 55.771950 17610, 37.602735 55.772260 17630, 37.603227 55.772428 17600, 37.603544 55.772497 17650, 37.604013 55.772600 17650, 37.604313 55.772640 17700)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 7,
>                                 "selection": "LINESTRING(37.604313 55.772640 17700, 37.604431 55.772656 17680)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, -1, 0, -1, 1, -1, -1, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "length": 246,
>                                 "selection": "LINESTRING(37.604431 55.772656 17680, 37.604526 55.772674 17660, 37.604556 55.772687 17660, 37.604587 55.772701 17650, 37.604627 55.772735 17650, 37.604686 55.772757 17640, 37.604760 55.772779 17650, 37.604897 55.772808 17630, 37.604968 55.772836 17620, 37.605102 55.772899 17620, 37.605147 55.772914 17620, 37.605194 55.772921 17610, 37.605384 55.772937 17610, 37.605605 55.772991 17610, 37.605919 55.773020 17590, 37.606161 55.773029 17580, 37.606453 55.773065 17580, 37.606888 55.773107 17580, 37.607314 55.773151 17560, 37.608164 55.773236 17510)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.608164 55.773236 17510, 37.608196 55.773140 17500)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.608196 55.773140 17500, 37.608251 55.772986 17480)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, -2, -1, 0, -2, 0, -1, -2, -1, 0, 0, 0, 0, -1, 7, -8, -2, 2, 2, 1, 2, 0, -1, -1, -2, -1, -2, 0, 0, -8, 5, -1, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 1, 0, 0, 6, 1, 0, 4, 0, 0, 4, 0)",
>                                 "length": 1320,
>                                 "selection": "LINESTRING(37.608251 55.772986 17480, 37.608309 55.772843 17560, 37.608945 55.772923 17350, 37.609682 55.772135 17190, 37.609797 55.772011 17190, 37.609946 55.771852 17090, 37.610837 55.770897 17040, 37.611508 55.770179 16880, 37.611558 55.770126 16830, 37.611613 55.770074 16800, 37.611693 55.770000 16790, 37.612542 55.769096 16690, 37.612757 55.768871 16670, 37.612878 55.768734 16650, 37.612911 55.768685 16640, 37.613040 55.768716 16820, 37.613164 55.768746 16610, 37.613254 55.768639 16510, 37.613483 55.768365 16690, 37.613502 55.768351 16700, 37.613542 55.768344 16710, 37.613576 55.768343 16720, 37.614341 55.768326 16660, 37.614415 55.768321 16650, 37.614801 55.768292 16550, 37.615138 55.768266 16420, 37.615753 55.768220 16260, 37.616015 55.768192 16180, 37.616318 55.768158 16190, 37.617075 55.768044 16250, 37.617161 55.768031 16110, 37.617239 55.768019 16190, 37.617801 55.767934 16080, 37.619024 55.767750 16010, 37.620921 55.767463 15910, 37.621124 55.767447 15910, 37.621315 55.767431 15900, 37.621939 55.767337 15910, 37.622164 55.767303 15910, 37.622322 55.767272 15910, 37.622938 55.767179 16010, 37.623002 55.767169 16020, 37.623116 55.767152 16020, 37.623490 55.767096 16090, 37.623534 55.767096 16090, 37.623581 55.767106 16090, 37.623667 55.767092 16200, 37.623755 55.767077 16220, 37.623754 55.767071 16220, 37.623757 55.767063 16230, 37.623764 55.767058 16230, 37.623773 55.767055 16230, 37.623786 55.767052 16240, 37.623799 55.767049 16240)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 95,
>                                 "selection": "LINESTRING(37.623799 55.767049 16240, 37.625295 55.766870 16870)",
>                                 "style": "stairway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(4, 2, 2, 2, -7, 0, 2, -1, 1, 0, 0, 0, 0, 4, 0, -1, -1, 2, 0, 0, 0, 1, -2, -9, 0, 3, 0, 4, 0, -1, 0, 0, 2, 3, -3, -10, 0, 2, 1, -1, 0, 0, 1, -2)",
>                                 "length": 773,
>                                 "selection": "LINESTRING(37.625295 55.766870 16870, 37.625901 55.766797 17350, 37.626059 55.766774 17400, 37.626307 55.766735 17520, 37.626717 55.766683 17690, 37.626791 55.766679 17590, 37.627002 55.766669 17580, 37.627463 55.766660 17730, 37.627678 55.766667 17670, 37.628297 55.766684 17740, 37.628498 55.766689 17730, 37.629589 55.766719 17790, 37.629932 55.766750 17810, 37.630213 55.766782 17810, 37.630314 55.766793 17890, 37.630458 55.766806 17890, 37.630849 55.766842 17800, 37.631022 55.766858 17780, 37.631329 55.766895 17890, 37.631363 55.766918 17890, 37.631381 55.766941 17890, 37.631404 55.767027 17890, 37.631535 55.767016 17920, 37.631579 55.767012 17900, 37.631692 55.767003 17690, 37.631689 55.766992 17690, 37.631690 55.766983 17700, 37.631698 55.766977 17700, 37.631709 55.766974 17710, 37.631721 55.766972 17710, 37.632320 55.766914 17580, 37.633031 55.766845 17620, 37.634178 55.766734 17520, 37.634572 55.766700 17640, 37.634744 55.766703 17730, 37.634825 55.766685 17680, 37.634899 55.766667 17520, 37.635061 55.766627 17510, 37.635534 55.766498 17690, 37.636215 55.766338 17780, 37.636578 55.766412 17690, 37.636773 55.766451 17690, 37.636849 55.766411 17700, 37.636782 55.766377 17710, 37.636913 55.766306 17640)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-2, 0)",
>                                 "length": 14,
>                                 "selection": "LINESTRING(37.636913 55.766306 17640, 37.636994 55.766262 17590, 37.637078 55.766216 17580)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 0, -1, 0, -1, 0, 1, -1, 0, 1, 0, -1, -1, 1)",
>                                 "length": 774,
>                                 "selection": "LINESTRING(37.637078 55.766216 17580, 37.637222 55.766138 17580, 37.637280 55.766172 17580, 37.637307 55.766187 17580, 37.637429 55.766258 17580, 37.637552 55.766190 17580, 37.638500 55.765672 17500, 37.639018 55.765943 17500, 37.639381 55.766117 17510, 37.639576 55.766215 17470, 37.640942 55.766898 17570, 37.641083 55.766969 17590, 37.641282 55.767069 17580, 37.641519 55.767173 17570, 37.641816 55.767292 17510, 37.642186 55.767439 17480, 37.642806 55.767686 17380, 37.643259 55.767867 17360, 37.643362 55.767908 17380, 37.644244 55.768296 17180, 37.644437 55.768416 17200, 37.644666 55.768559 17260, 37.645101 55.768841 17260, 37.645933 55.769383 17110, 37.645740 55.769443 17050, 37.645819 55.769532 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.645819 55.769532 17090, 37.645978 55.769695 17070)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 1, 1, 1, 1, 0, 1, 0, -2, -5, -5, -1, -1, -1, -2, 1, -1, 1, 2, 2, 1, 1, 0, 1, -7, 1, 0, -1, 0, 0, 0, -2, 0, -1, -4, 0, 2)",
>                                 "length": 1041,
>                                 "selection": "LINESTRING(37.645978 55.769695 17070, 37.646065 55.769786 17070, 37.646278 55.769734 17080, 37.646453 55.769688 17110, 37.646860 55.769583 17140, 37.648035 55.769289 17350, 37.648118 55.769268 17370, 37.648259 55.769233 17410, 37.648549 55.769161 17470, 37.648974 55.769056 17470, 37.649386 55.768954 17520, 37.649612 55.768898 17520, 37.649694 55.768902 17490, 37.649743 55.768916 17440, 37.649783 55.768937 17390, 37.650192 55.769402 17280, 37.650588 55.769850 17150, 37.650786 55.770081 17020, 37.650843 55.770146 16980, 37.651120 55.770077 17010, 37.651305 55.770031 16980, 37.651243 55.769992 16990, 37.650810 55.769480 17360, 37.650791 55.769453 17380, 37.650599 55.769179 17460, 37.650369 55.768948 17540, 37.650292 55.768889 17550, 37.650234 55.768730 17620, 37.650268 55.768695 17520, 37.650364 55.768614 17540, 37.650400 55.768585 17540, 37.650708 55.768367 17400, 37.650706 55.768352 17400, 37.650695 55.768338 17400, 37.652150 55.767277 17220, 37.652525 55.767027 17020, 37.653523 55.766300 17100, 37.653572 55.766264 17090, 37.653644 55.766219 17000, 37.654418 55.765727 16940, 37.654498 55.765764 16980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.654498 55.765764 16980, 37.654645 55.765831 17010)",
>                                 "style": "archway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.654645 55.765831 17010, 37.654694 55.765853 17030)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 3, 0, 0, 2, 1, 0, 0, -1, 1, 0)",
>                                 "length": 270,
>                                 "selection": "LINESTRING(37.654694 55.765853 17030, 37.654808 55.765775 17110, 37.655060 55.765600 17080, 37.655206 55.765500 17070, 37.655929 55.765000 16980, 37.656064 55.764909 16960, 37.656554 55.764570 16890, 37.656591 55.764558 16890, 37.656635 55.764560 16880, 37.656674 55.764578 16880, 37.656728 55.764601 16890, 37.656741 55.764609 16890, 37.656749 55.764617 16900, 37.656755 55.764630 16900, 37.656755 55.764641 16900, 37.656749 55.764655 16910, 37.656538 55.764857 17020, 37.656510 55.764857 17020, 37.656485 55.764865 17020, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": [
>                             "Заставный переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "6.6 км прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "route_id": "moscow-bc-back.m1/bicyclerouting/1772715751.198700",
>             "total_distance": 6647,
>             "total_duration": 1961,
>             "type": "bicyclerouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.6"
>             },
>             "ui_total_duration": "32 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "projected_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "кратчайший",
>             "altitudes_info": {
>                 "elevation_gain": 7410,
>                 "elevation_loss": 7680,
>                 "max_altitude": 18210,
>                 "max_road_angle": 6,
>                 "min_altitude": 16060
>             },
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.582732 55.775427)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "id": "15836783539412988196",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "6280891770704913713",
>                     "outcoming_path": {
>                         "distance": 6775,
>                         "duration": 1992,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0)",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.582732 55.775427 17300, 37.582792 55.775442 17300, 37.582875 55.775336 17310, 37.582961 55.775228 17320, 37.583103 55.775269 17320, 37.583231 55.775307 17310)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.583231 55.775307 17310, 37.583387 55.775364 17320)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 1, 0, 0)",
>                                 "length": 62,
>                                 "selection": "LINESTRING(37.583387 55.775364 17320, 37.583474 55.775395 17310, 37.583511 55.775408 17310, 37.583625 55.775460 17320, 37.583896 55.775638 17370, 37.583954 55.775717 17370, 37.584009 55.775790 17380)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, -1, 0, 0, 1, 1, 1, 0, 0, 0, 0)",
>                                 "length": 135,
>                                 "selection": "LINESTRING(37.584009 55.775790 17380, 37.584084 55.775796 17390, 37.584061 55.775879 17370, 37.584050 55.775921 17370, 37.584049 55.775930 17370, 37.584056 55.775970 17380, 37.584093 55.776010 17390, 37.584146 55.776045 17400, 37.584629 55.776361 17450, 37.584239 55.776550 17420, 37.584031 55.776672 17440, 37.584011 55.776703 17440)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 13,
>                                 "selection": "LINESTRING(37.584011 55.776703 17440, 37.584150 55.776794 17450)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.584150 55.776794 17450, 37.584351 55.776915 17450)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 2, 0, 0, 0, -4, 0)",
>                                 "length": 124,
>                                 "selection": "LINESTRING(37.584351 55.776915 17450, 37.584461 55.776981 17460, 37.584519 55.777015 17470, 37.584540 55.777037 17470, 37.584536 55.777102 17460, 37.584605 55.777115 17480, 37.584698 55.777159 17480, 37.584809 55.776905 17480, 37.584819 55.776880 17490, 37.584828 55.776864 17490, 37.584834 55.776856 17490, 37.584840 55.776850 17490, 37.584852 55.776841 17490, 37.584876 55.776825 17490, 37.585176 55.776646 17500, 37.585205 55.776631 17500, 37.585241 55.776617 17510, 37.585283 55.776602 17510, 37.585313 55.776595 17510, 37.585339 55.776590 17520, 37.585369 55.776587 17520, 37.585380 55.776588 17520, 37.585389 55.776589 17520, 37.585400 55.776593 17510, 37.585460 55.776563 17510)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.585460 55.776563 17510, 37.585606 55.776492 17500)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 0, 0, 0, 3, 0, 0, 0, 0, 0, 0, -1, -1, 0, 3, -1, 0, 0, 0, -1, 2, -5, 2, -3, -2, 1, 1, -1, 0, 0, 1, 3, 1, 0, 1, 1, 2, 2, 1, -1, -1, 1, -1, 1, -1, 0, 0, -1, -1, 3, 1, -3, 1, 0, 0, -1, 1, -1, 4, -4, 4, -1, -2, -1, -2, 1, -1, 5, -1, 0, 0, 0, -3, -1, 2, -4, 0, 0, -1, 1, 0, 1, 1, 3, 1, -1, -1, 1, -6, -5, 0, -1, -1, 0, -1, 0, -3, 0, 0, 0, 0, -1, -1, -1, -1, -2, 0, 0, 0, 0, -1, -1, 0, 0, -2, 0, -1, -1, -1, 0, 0, 0, 0)",
>                                 "length": 2999,
>                                 "selection": "LINESTRING(37.585606 55.776492 17500, 37.585669 55.776455 17500, 37.585555 55.776380 17480, 37.585754 55.776275 17480, 37.587430 55.775293 17560, 37.588535 55.774645 17560, 37.588607 55.774597 17630, 37.590774 55.773328 17700, 37.590788 55.773326 17700, 37.590890 55.773267 17700, 37.590996 55.773223 17700, 37.592136 55.772557 17790, 37.592233 55.772500 17790, 37.592262 55.772470 17780, 37.592310 55.772431 17770, 37.594241 55.771299 17700, 37.594293 55.771270 17750, 37.594383 55.771218 17720, 37.594560 55.771114 17720, 37.594847 55.770946 17720, 37.595239 55.770716 17720, 37.595794 55.770391 17620, 37.595992 55.770277 17720, 37.595995 55.770264 17700, 37.596011 55.770251 17710, 37.596088 55.770201 17650, 37.596302 55.770061 17500, 37.596805 55.769701 17590, 37.596913 55.769622 17640, 37.597001 55.769574 17620, 37.597227 55.769449 17640, 37.598335 55.768841 17730, 37.599471 55.768221 17930, 37.599527 55.768190 17980, 37.599607 55.768146 18000, 37.600167 55.767839 18020, 37.600209 55.767818 18030, 37.600266 55.767795 18050, 37.600354 55.767758 18100, 37.600514 55.767669 18170, 37.600539 55.767652 18180, 37.600562 55.767630 18170, 37.600588 55.767609 18160, 37.600827 55.767459 18210, 37.601266 55.767715 18110, 37.601516 55.767861 18180, 37.601577 55.767897 18160, 37.602073 55.768139 18160, 37.602183 55.768187 18160, 37.602892 55.768528 18030, 37.603101 55.768615 18000, 37.603203 55.768648 18070, 37.603269 55.768668 18080, 37.603661 55.768785 17790, 37.603859 55.768843 17830, 37.604095 55.768894 17810, 37.604442 55.768942 17820, 37.604650 55.768964 17790, 37.604898 55.768990 17830, 37.605662 55.769071 17710, 37.605797 55.769086 17810, 37.605980 55.769105 17650, 37.606000 55.769051 17730, 37.606013 55.769013 17720, 37.606029 55.768966 17690, 37.606967 55.769066 17440, 37.607118 55.769082 17380, 37.607799 55.769154 17470, 37.609827 55.769365 16940, 37.609959 55.769384 17070, 37.610175 55.769428 17010, 37.610444 55.769502 17000, 37.610575 55.769550 17000, 37.610825 55.769678 17030, 37.610913 55.769723 16970, 37.611613 55.770074 16800, 37.611798 55.770129 16900, 37.611978 55.770182 16740, 37.612417 55.769712 16700, 37.612795 55.769307 16680, 37.612894 55.769201 16650, 37.613953 55.769495 16770, 37.614084 55.769517 16780, 37.614245 55.769524 16800, 37.614294 55.769524 16810, 37.614433 55.769523 16880, 37.614699 55.769515 16950, 37.615265 55.769497 16890, 37.615723 55.769480 16790, 37.616188 55.769463 16880, 37.616276 55.769460 16770, 37.616364 55.769456 16690, 37.616383 55.769456 16690, 37.616655 55.769445 16650, 37.617328 55.769420 16570, 37.617679 55.769407 16550, 37.617841 55.769400 16530, 37.617896 55.769398 16530, 37.617910 55.769393 16520, 37.617917 55.769386 16520, 37.617916 55.769369 16520, 37.617911 55.769310 16510, 37.617868 55.769147 16500, 37.618050 55.769143 16480, 37.618260 55.769139 16450, 37.618324 55.769145 16440, 37.618412 55.769153 16420, 37.618652 55.769174 16320, 37.618742 55.769182 16320, 37.619163 55.769218 16330, 37.619303 55.769227 16330, 37.619420 55.769227 16320, 37.619482 55.769227 16310, 37.619738 55.769214 16240, 37.620275 55.769216 16200, 37.620286 55.769214 16200, 37.620334 55.769207 16180, 37.620376 55.769200 16180, 37.620529 55.769173 16150, 37.620563 55.769165 16140, 37.620909 55.769130 16060, 37.620905 55.769583 16090, 37.620903 55.769792 16110, 37.620898 55.770205 16120, 37.621095 55.770206 16120)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0)",
>                                 "length": 66,
>                                 "selection": "LINESTRING(37.621095 55.770206 16120, 37.621364 55.770215 16120, 37.621524 55.770221 16120, 37.621676 55.770226 16120, 37.621833 55.770231 16120, 37.621983 55.770236 16120, 37.622160 55.770242 16130)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 1, 0, 2, 1, 1, 0, 0, 0, 0, 3, 0, 0, 1, 1, 1, 2, 1, 2, 2, 1, 1, 1, 0, 0, 2, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, -1, -5, 0, 0, -5, 1, 0, 0, -1, -1, -1, 0, 6, -1, 0, -1, 0, 0, 0, 0, 0, 0, 3, -1, -2, 0, -1, 1)",
>                                 "length": 1345,
>                                 "selection": "LINESTRING(37.622160 55.770242 16130, 37.622167 55.770209 16130, 37.622286 55.770217 16130, 37.622452 55.770228 16130, 37.623462 55.770294 16180, 37.624409 55.770356 16260, 37.624855 55.770385 16310, 37.625350 55.770418 16340, 37.625380 55.770420 16350, 37.625438 55.770416 16360, 37.625495 55.770410 16370, 37.625509 55.770427 16370, 37.625542 55.770435 16370, 37.625534 55.770488 16370, 37.625524 55.770555 16360, 37.625537 55.770549 16370, 37.625551 55.770546 16370, 37.625562 55.770543 16370, 37.626397 55.770583 16540, 37.626722 55.770596 16580, 37.627663 55.770639 16740, 37.628125 55.770660 16890, 37.628669 55.770685 16990, 37.628904 55.770696 17080, 37.629238 55.770711 17190, 37.629427 55.770719 17220, 37.630447 55.770766 17480, 37.630703 55.770778 17550, 37.631078 55.770792 17580, 37.631370 55.770805 17580, 37.631426 55.770805 17600, 37.631886 55.770803 17620, 37.632341 55.770801 17750, 37.632479 55.770803 17770, 37.632638 55.770805 17780, 37.632644 55.770698 17770, 37.632644 55.770695 17770, 37.633804 55.770586 17810, 37.634295 55.770540 17790, 37.635116 55.770460 17800, 37.635237 55.770447 17810, 37.635633 55.770409 17810, 37.636029 55.770370 17800, 37.636461 55.770328 17770, 37.636625 55.770317 17740, 37.636757 55.770309 17720, 37.636762 55.770303 17710, 37.636767 55.770300 17710, 37.636776 55.770297 17710, 37.636786 55.770295 17700, 37.637155 55.770226 17750, 37.637377 55.770184 17730, 37.637417 55.770177 17730, 37.637488 55.770163 17720, 37.637677 55.770118 17680, 37.637912 55.770047 17640, 37.638227 55.769951 17630, 37.638259 55.769941 17670, 37.638329 55.769920 17660, 37.638492 55.769871 17670, 37.639156 55.769669 17550, 37.639612 55.769531 17520, 37.640002 55.769413 17500, 37.640016 55.769410 17500, 37.640037 55.769410 17500, 37.640049 55.769413 17500, 37.640062 55.769420 17500, 37.640124 55.769383 17550, 37.640202 55.769335 17520, 37.640626 55.769097 17290, 37.641031 55.768870 17280, 37.641693 55.769254 17040, 37.641884 55.769149 17100)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(6)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.641884 55.769149 17100, 37.642005 55.769083 17310)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, 1, 2, -2, -2, -2, -1, 0, 1, 1, 1, 1, 0, 0, -1, -1, 1)",
>                                 "length": 356,
>                                 "selection": "LINESTRING(37.642005 55.769083 17310, 37.642186 55.768985 17140, 37.642258 55.769026 17160, 37.642716 55.768775 17430, 37.643044 55.768596 17230, 37.643114 55.768574 17200, 37.643197 55.768575 17170, 37.643285 55.768596 17150, 37.643954 55.768826 17130, 37.643991 55.768805 17140, 37.644051 55.768779 17160, 37.644574 55.768605 17250, 37.644644 55.768572 17260, 37.644666 55.768559 17260, 37.645101 55.768841 17260, 37.645933 55.769383 17110, 37.645740 55.769443 17050, 37.645819 55.769532 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.645819 55.769532 17090, 37.645978 55.769695 17070)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 1, 1, 1, -2, 1, 0, -1, -1, -1, 0, 0, 0, 0, 0, 0, 1, 0, -1, 1, -1)",
>                                 "length": 456,
>                                 "selection": "LINESTRING(37.645978 55.769695 17070, 37.646065 55.769786 17070, 37.646278 55.769734 17080, 37.646453 55.769688 17110, 37.646860 55.769583 17140, 37.648035 55.769289 17350, 37.648118 55.769268 17370, 37.648259 55.769233 17410, 37.648338 55.769334 17350, 37.648461 55.769546 17430, 37.648599 55.769721 17400, 37.648625 55.769777 17370, 37.649149 55.770438 17090, 37.649189 55.770472 17070, 37.649205 55.770479 17070, 37.649237 55.770495 17070, 37.649286 55.770506 17070, 37.649355 55.770509 17070, 37.649440 55.770501 17070, 37.649789 55.770413 17090, 37.650010 55.770357 17120, 37.650237 55.770299 17110, 37.650843 55.770146 16980, 37.651120 55.770077 17010, 37.651305 55.770031 16980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 4, 0, 1, 0, -1, -2, 1, 1, -1)",
>                                 "length": 139,
>                                 "selection": "LINESTRING(37.651305 55.770031 16980, 37.651334 55.769979 17010, 37.651471 55.769896 17170, 37.651679 55.769878 17190, 37.651826 55.769853 17210, 37.651924 55.769829 17220, 37.652103 55.769788 17170, 37.652183 55.769768 17140, 37.653080 55.769545 17300, 37.653144 55.769527 17320, 37.653188 55.769457 17290)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 4,
>                                 "selection": "LINESTRING(37.653188 55.769457 17290, 37.653214 55.769416 17270)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 1, 1, 1, 0, 4)",
>                                 "length": 104,
>                                 "selection": "LINESTRING(37.653214 55.769416 17270, 37.653232 55.769417 17270, 37.653790 55.769479 17190, 37.654167 55.769524 17240, 37.654676 55.769580 17310, 37.654741 55.769590 17320, 37.654801 55.769602 17320, 37.654849 55.769607 17360)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, 1)",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.654849 55.769607 17360, 37.655219 55.769635 17160, 37.655325 55.769637 17180)",
>                                 "style": "bridge",
>                                 "zlevel": "zlevel-positive"
>                             },
>                             {
>                                 "angles": "LINESTRING(-5, -1, 2, 2, 0, 1, 1, 0, 0, 1, 4, 2, -1, 0, -1, 0, 1, -3, 1, -1, -1, 0, 0, 0, 2, 1, 3, 0, 2)",
>                                 "length": 595,
>                                 "selection": "LINESTRING(37.655325 55.769637 17180, 37.655422 55.769639 17080, 37.655610 55.769643 17060, 37.655616 55.769587 17090, 37.655525 55.769489 17160, 37.655517 55.769476 17160, 37.655519 55.769449 17170, 37.655523 55.769413 17180, 37.655549 55.769370 17180, 37.656101 55.768540 17120, 37.656169 55.768443 17170, 37.656232 55.768363 17290, 37.656294 55.768283 17350, 37.656419 55.768265 17320, 37.656759 55.767897 17290, 37.657020 55.767543 17150, 37.657203 55.767243 17200, 37.657232 55.767196 17220, 37.657404 55.766915 16920, 37.657525 55.766716 16970, 37.657699 55.766413 16910, 37.657802 55.766281 16860, 37.658750 55.765071 16720, 37.658768 55.765047 16720, 37.658656 55.765016 16720, 37.658590 55.764999 16750, 37.658607 55.764972 16760, 37.658607 55.764960 16770, 37.658604 55.764951 16770, 37.658592 55.764938 16780)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0)",
>                                 "length": 35,
>                                 "selection": "LINESTRING(37.658592 55.764938 16780, 37.658568 55.764928 16780, 37.658230 55.764806 16790, 37.658111 55.764769 16800)",
>                                 "style": "pedestrian_bridge",
>                                 "zlevel": "zlevel-positive"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, -11)",
>                                 "length": 91,
>                                 "selection": "LINESTRING(37.658111 55.764769 16800, 37.657882 55.764710 16790, 37.657810 55.764694 16790, 37.657275 55.764502 16810, 37.656900 55.764367 16820, 37.656877 55.764389 16720)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(3)",
>                                 "length": 14,
>                                 "selection": "LINESTRING(37.656877 55.764389 16720, 37.656757 55.764501 16850)",
>                                 "style": "archway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.656757 55.764501 16850, 37.656674 55.764578 16880)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 3, 0, 0, 2, 1, 0, 0, -1, 1, 0)",
>                                 "length": 77,
>                                 "selection": "LINESTRING(37.656674 55.764578 16880, 37.656728 55.764601 16890, 37.656741 55.764609 16890, 37.656749 55.764617 16900, 37.656755 55.764630 16900, 37.656755 55.764641 16900, 37.656749 55.764655 16910, 37.656538 55.764857 17020, 37.656510 55.764857 17020, 37.656485 55.764865 17020, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "6.7 км прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "route_id": "moscow-bc-back.m1/bicyclerouting/1772715751.206904",
>             "total_distance": 6687,
>             "total_duration": 2003,
>             "type": "bicyclerouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.7"
>             },
>             "ui_total_duration": "33 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "projected_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## На самокате

При построении маршрута для проезда на самокате учитываются автомобильные дороги, велосипедные дорожки и тротуары. Вы можете настроить избегание автомобильных дорог и лестниц без пандусов, а также включить в ответ информацию о перепадах высот на маршруте.

Чтобы построить маршрут на самокате, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
    
-   `transport: scooter` — способ передвижения: на самокате.
    
-   `filters` — исключение определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги.
    -   `ferry` — паромные переправы.
    -   `highway` — магистральные дороги (магистральные улицы города, междугородние трассы и федеральные трассы).
    -   `ban_car_road` — автомобильные дороги.
    -   `ban_stairway` — лестницы без пандусов.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    
-   `need_altitudes: true` — информация о высотах на маршруте.
    

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "stop",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "stop",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "scooter",
    "filters": [
        "dirt_road",
        "ferry",
        "highway",
        "ban_car_road",
        "ban_stairway"
    ],
    "output": "detailed",
    "locale": "ru",
    "need_altitudes": true
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "ferry",
>             "highway",
>             "ban_car_road",
>             "ban_stairway"
>         ],
>         "locale": "ru",
>         "need_altitudes": true,
>         "output": "detailed",
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "stop"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "stop"
>             }
>         ],
>         "transport": "scooter"
>     },
>     "result": [
>         {
>             "algorithm": "безопасный",
>             "altitudes_info": {
>                 "elevation_gain": 6750,
>                 "elevation_loss": 7020,
>                 "max_altitude": 18070,
>                 "max_road_angle": 7,
>                 "min_altitude": 15900
>             },
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.582732 55.775427)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "id": "17172905127689846368",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "2231515460490147030",
>                     "outcoming_path": {
>                         "distance": 6729,
>                         "duration": 1950,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, -1, -2, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0)",
>                                 "length": 324,
>                                 "selection": "LINESTRING(37.582732 55.775427 17300, 37.582792 55.775442 17300, 37.582634 55.775643 17280, 37.582525 55.775781 17280, 37.582362 55.775987 17290, 37.582308 55.776117 17290, 37.582292 55.776158 17290, 37.582270 55.776212 17290, 37.582021 55.776526 17220, 37.582011 55.776539 17210, 37.582001 55.776551 17210, 37.581796 55.776810 17220, 37.581812 55.776856 17220, 37.581834 55.776926 17220, 37.582132 55.777094 17190, 37.582338 55.777211 17200, 37.582482 55.777292 17200, 37.582620 55.777370 17190, 37.583213 55.777710 17330, 37.583226 55.777717 17330, 37.583315 55.777750 17320, 37.583416 55.777767 17320, 37.583500 55.777783 17320)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, -1, 0, 0, 1, 2, 1)",
>                                 "length": 103,
>                                 "selection": "LINESTRING(37.583500 55.777783 17320, 37.583719 55.777921 17360, 37.583772 55.777955 17360, 37.583803 55.777970 17360, 37.583846 55.777982 17350, 37.583892 55.777988 17350, 37.583930 55.777988 17350, 37.584460 55.777927 17480, 37.584869 55.777880 17650, 37.584977 55.777866 17680)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.584977 55.777866 17680, 37.585084 55.778054 17680, 37.585187 55.778046 17680)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 8,
>                                 "selection": "LINESTRING(37.585187 55.778046 17680, 37.585315 55.778032 17680)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 1, 0, -1, 0, 0, 0, -1, 0)",
>                                 "length": 148,
>                                 "selection": "LINESTRING(37.585315 55.778032 17680, 37.585434 55.778019 17690, 37.585478 55.778178 17690, 37.585754 55.778015 17720, 37.585936 55.777909 17750, 37.586054 55.777840 17760, 37.586125 55.777799 17750, 37.586223 55.777741 17740, 37.586328 55.777680 17750, 37.586711 55.777457 17790, 37.586778 55.777500 17780, 37.586843 55.777469 17780)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.586843 55.777469 17780, 37.586989 55.777398 17770)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, -1, 0, 0, 1, 0, 0)",
>                                 "length": 185,
>                                 "selection": "LINESTRING(37.586989 55.777398 17770, 37.587695 55.777860 17850, 37.587795 55.777926 17840, 37.587857 55.777896 17830, 37.588159 55.777750 17850, 37.588473 55.777598 17880, 37.588580 55.777546 17910, 37.588953 55.777365 17920, 37.589107 55.777290 17930)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 4,
>                                 "selection": "LINESTRING(37.589107 55.777290 17930, 37.589056 55.777257 17930)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1)",
>                                 "length": 875,
>                                 "selection": "LINESTRING(37.589056 55.777257 17930, 37.589629 55.776979 17930, 37.589712 55.776939 17950, 37.590526 55.776543 17940, 37.590827 55.776397 17940, 37.591127 55.776251 17940, 37.591153 55.776238 17940, 37.591160 55.776228 17940, 37.591160 55.776220 17940, 37.591155 55.776213 17940, 37.591229 55.776172 17950, 37.591285 55.776140 17950, 37.591302 55.776141 17950, 37.591325 55.776135 17950, 37.591780 55.775902 17970, 37.592081 55.775661 17990, 37.592393 55.775412 17970, 37.593003 55.774783 17950, 37.593140 55.774714 17960, 37.593188 55.774692 17960, 37.593247 55.774725 17960, 37.593407 55.774635 17960, 37.593491 55.774586 17960, 37.593856 55.774372 17970, 37.594049 55.774259 17990, 37.594318 55.774102 18000, 37.594686 55.773886 18030, 37.594774 55.773836 18040, 37.594863 55.773783 18030, 37.594953 55.773731 18030, 37.595721 55.773282 18030, 37.595961 55.773142 18010, 37.596416 55.772876 18000, 37.596750 55.772681 18000, 37.596834 55.772632 18010, 37.596908 55.772588 18000, 37.597141 55.772452 18020, 37.597349 55.772331 18030, 37.597721 55.772113 18050, 37.598051 55.771921 18070, 37.598556 55.771625 17960)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 5,
>                                 "selection": "LINESTRING(37.598556 55.771625 17960, 37.598483 55.771595 18000)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, -1, -2, 0, -1, 3)",
>                                 "length": 104,
>                                 "selection": "LINESTRING(37.598483 55.771595 18000, 37.598747 55.771442 17790, 37.598820 55.771471 17780, 37.598908 55.771498 17740, 37.599495 55.771674 17780, 37.599768 55.771756 17690, 37.599827 55.771694 17760)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 0, 0, -1, -1, -1, 1, 0, 0, 0, 1, 0, 1)",
>                                 "length": 332,
>                                 "selection": "LINESTRING(37.599827 55.771694 17760, 37.599888 55.771630 17750, 37.600245 55.771497 17720, 37.600371 55.771428 17740, 37.600408 55.771493 17730, 37.600446 55.771529 17730, 37.600495 55.771556 17730, 37.600562 55.771578 17720, 37.600629 55.771588 17700, 37.600698 55.771594 17690, 37.600854 55.771617 17710, 37.601888 55.771950 17610, 37.602735 55.772260 17630, 37.603227 55.772428 17600, 37.603544 55.772497 17650, 37.604013 55.772600 17650, 37.604313 55.772640 17700)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 7,
>                                 "selection": "LINESTRING(37.604313 55.772640 17700, 37.604431 55.772656 17680)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, -1, 0, -1, 1, -1, -1, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "length": 246,
>                                 "selection": "LINESTRING(37.604431 55.772656 17680, 37.604526 55.772674 17660, 37.604556 55.772687 17660, 37.604587 55.772701 17650, 37.604627 55.772735 17650, 37.604686 55.772757 17640, 37.604760 55.772779 17650, 37.604897 55.772808 17630, 37.604968 55.772836 17620, 37.605102 55.772899 17620, 37.605147 55.772914 17620, 37.605194 55.772921 17610, 37.605384 55.772937 17610, 37.605605 55.772991 17610, 37.605919 55.773020 17590, 37.606161 55.773029 17580, 37.606453 55.773065 17580, 37.606888 55.773107 17580, 37.607314 55.773151 17560, 37.608164 55.773236 17510)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.608164 55.773236 17510, 37.608196 55.773140 17500)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.608196 55.773140 17500, 37.608251 55.772986 17480)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, -2, -1, 0, -2, 0, -1, -2, -1, 0, 0, 0, 0, -1, 7, -8, -2, 2, 2, 1, 2, 0, -1, -1, -2, -1, -2, 0, 0, -8, 5, -1, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 1, 0, 0, 6, 1, 0, 4, 0, 0, 4, 0)",
>                                 "length": 1320,
>                                 "selection": "LINESTRING(37.608251 55.772986 17480, 37.608309 55.772843 17560, 37.608945 55.772923 17350, 37.609682 55.772135 17190, 37.609797 55.772011 17190, 37.609946 55.771852 17090, 37.610837 55.770897 17040, 37.611508 55.770179 16880, 37.611558 55.770126 16830, 37.611613 55.770074 16800, 37.611693 55.770000 16790, 37.612542 55.769096 16690, 37.612757 55.768871 16670, 37.612878 55.768734 16650, 37.612911 55.768685 16640, 37.613040 55.768716 16820, 37.613164 55.768746 16610, 37.613254 55.768639 16510, 37.613483 55.768365 16690, 37.613502 55.768351 16700, 37.613542 55.768344 16710, 37.613576 55.768343 16720, 37.614341 55.768326 16660, 37.614415 55.768321 16650, 37.614801 55.768292 16550, 37.615138 55.768266 16420, 37.615753 55.768220 16260, 37.616015 55.768192 16180, 37.616318 55.768158 16190, 37.617075 55.768044 16250, 37.617161 55.768031 16110, 37.617239 55.768019 16190, 37.617801 55.767934 16080, 37.619024 55.767750 16010, 37.620921 55.767463 15910, 37.621124 55.767447 15910, 37.621315 55.767431 15900, 37.621939 55.767337 15910, 37.622164 55.767303 15910, 37.622322 55.767272 15910, 37.622938 55.767179 16010, 37.623002 55.767169 16020, 37.623116 55.767152 16020, 37.623490 55.767096 16090, 37.623534 55.767096 16090, 37.623581 55.767106 16090, 37.623667 55.767092 16200, 37.623755 55.767077 16220, 37.623754 55.767071 16220, 37.623757 55.767063 16230, 37.623764 55.767058 16230, 37.623773 55.767055 16230, 37.623786 55.767052 16240, 37.623799 55.767049 16240)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 95,
>                                 "selection": "LINESTRING(37.623799 55.767049 16240, 37.625295 55.766870 16870)",
>                                 "style": "stairway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(4, 2, 2, 2, -7, 0, 2, -1, 1, 0, 0, 0, 0, 4, 0, -1, -1, 2, 0, 0, 0, 1, -2, -9, 0, 3, 0, 4, 0, -1, 0, 0, 2, 3, -3, -10, 0, 2, 1, -1, 0, 0, 1, -2)",
>                                 "length": 773,
>                                 "selection": "LINESTRING(37.625295 55.766870 16870, 37.625901 55.766797 17350, 37.626059 55.766774 17400, 37.626307 55.766735 17520, 37.626717 55.766683 17690, 37.626791 55.766679 17590, 37.627002 55.766669 17580, 37.627463 55.766660 17730, 37.627678 55.766667 17670, 37.628297 55.766684 17740, 37.628498 55.766689 17730, 37.629589 55.766719 17790, 37.629932 55.766750 17810, 37.630213 55.766782 17810, 37.630314 55.766793 17890, 37.630458 55.766806 17890, 37.630849 55.766842 17800, 37.631022 55.766858 17780, 37.631329 55.766895 17890, 37.631363 55.766918 17890, 37.631381 55.766941 17890, 37.631404 55.767027 17890, 37.631535 55.767016 17920, 37.631579 55.767012 17900, 37.631692 55.767003 17690, 37.631689 55.766992 17690, 37.631690 55.766983 17700, 37.631698 55.766977 17700, 37.631709 55.766974 17710, 37.631721 55.766972 17710, 37.632320 55.766914 17580, 37.633031 55.766845 17620, 37.634178 55.766734 17520, 37.634572 55.766700 17640, 37.634744 55.766703 17730, 37.634825 55.766685 17680, 37.634899 55.766667 17520, 37.635061 55.766627 17510, 37.635534 55.766498 17690, 37.636215 55.766338 17780, 37.636578 55.766412 17690, 37.636773 55.766451 17690, 37.636849 55.766411 17700, 37.636782 55.766377 17710, 37.636913 55.766306 17640)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-2, 0)",
>                                 "length": 14,
>                                 "selection": "LINESTRING(37.636913 55.766306 17640, 37.636994 55.766262 17590, 37.637078 55.766216 17580)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 0, -1, 0, -1, 0, 1, -1, 0, 1, 0, -1, -1, 1)",
>                                 "length": 774,
>                                 "selection": "LINESTRING(37.637078 55.766216 17580, 37.637222 55.766138 17580, 37.637280 55.766172 17580, 37.637307 55.766187 17580, 37.637429 55.766258 17580, 37.637552 55.766190 17580, 37.638500 55.765672 17500, 37.639018 55.765943 17500, 37.639381 55.766117 17510, 37.639576 55.766215 17470, 37.640942 55.766898 17570, 37.641083 55.766969 17590, 37.641282 55.767069 17580, 37.641519 55.767173 17570, 37.641816 55.767292 17510, 37.642186 55.767439 17480, 37.642806 55.767686 17380, 37.643259 55.767867 17360, 37.643362 55.767908 17380, 37.644244 55.768296 17180, 37.644437 55.768416 17200, 37.644666 55.768559 17260, 37.645101 55.768841 17260, 37.645933 55.769383 17110, 37.645740 55.769443 17050, 37.645819 55.769532 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.645819 55.769532 17090, 37.645978 55.769695 17070)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 1, 1, 1, 1, 0, 1, 0, -2, -5, -5, -1, -1, -1, -2, 1, -1, 1, 2, 2, 1, 1, 0, 1, -7, 1, 0, -1, 0, 0, 0, -2, 0, -1, -4, 0, 2)",
>                                 "length": 1041,
>                                 "selection": "LINESTRING(37.645978 55.769695 17070, 37.646065 55.769786 17070, 37.646278 55.769734 17080, 37.646453 55.769688 17110, 37.646860 55.769583 17140, 37.648035 55.769289 17350, 37.648118 55.769268 17370, 37.648259 55.769233 17410, 37.648549 55.769161 17470, 37.648974 55.769056 17470, 37.649386 55.768954 17520, 37.649612 55.768898 17520, 37.649694 55.768902 17490, 37.649743 55.768916 17440, 37.649783 55.768937 17390, 37.650192 55.769402 17280, 37.650588 55.769850 17150, 37.650786 55.770081 17020, 37.650843 55.770146 16980, 37.651120 55.770077 17010, 37.651305 55.770031 16980, 37.651243 55.769992 16990, 37.650810 55.769480 17360, 37.650791 55.769453 17380, 37.650599 55.769179 17460, 37.650369 55.768948 17540, 37.650292 55.768889 17550, 37.650234 55.768730 17620, 37.650268 55.768695 17520, 37.650364 55.768614 17540, 37.650400 55.768585 17540, 37.650708 55.768367 17400, 37.650706 55.768352 17400, 37.650695 55.768338 17400, 37.652150 55.767277 17220, 37.652525 55.767027 17020, 37.653523 55.766300 17100, 37.653572 55.766264 17090, 37.653644 55.766219 17000, 37.654418 55.765727 16940, 37.654498 55.765764 16980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.654498 55.765764 16980, 37.654645 55.765831 17010)",
>                                 "style": "archway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.654645 55.765831 17010, 37.654694 55.765853 17030)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 3, 0, 0, 2, 1, 0, 0, -1, 1, 0)",
>                                 "length": 270,
>                                 "selection": "LINESTRING(37.654694 55.765853 17030, 37.654808 55.765775 17110, 37.655060 55.765600 17080, 37.655206 55.765500 17070, 37.655929 55.765000 16980, 37.656064 55.764909 16960, 37.656554 55.764570 16890, 37.656591 55.764558 16890, 37.656635 55.764560 16880, 37.656674 55.764578 16880, 37.656728 55.764601 16890, 37.656741 55.764609 16890, 37.656749 55.764617 16900, 37.656755 55.764630 16900, 37.656755 55.764641 16900, 37.656749 55.764655 16910, 37.656538 55.764857 17020, 37.656510 55.764857 17020, 37.656485 55.764865 17020, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": [
>                             "Заставный переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "6.6 км прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "route_id": "moscow-bc-back.m9/scooterrouting/1772716108.772814",
>             "total_distance": 6647,
>             "total_duration": 1961,
>             "type": "scooterrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.6"
>             },
>             "ui_total_duration": "32 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "projected_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "кратчайший",
>             "altitudes_info": {
>                 "elevation_gain": 7410,
>                 "elevation_loss": 7680,
>                 "max_altitude": 18210,
>                 "max_road_angle": 6,
>                 "min_altitude": 16060
>             },
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.582732 55.775427)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "id": "15836783539412988196",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "6280891770704913713",
>                     "outcoming_path": {
>                         "distance": 6775,
>                         "duration": 1992,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0)",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.582732 55.775427 17300, 37.582792 55.775442 17300, 37.582875 55.775336 17310, 37.582961 55.775228 17320, 37.583103 55.775269 17320, 37.583231 55.775307 17310)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.583231 55.775307 17310, 37.583387 55.775364 17320)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 1, 0, 0)",
>                                 "length": 62,
>                                 "selection": "LINESTRING(37.583387 55.775364 17320, 37.583474 55.775395 17310, 37.583511 55.775408 17310, 37.583625 55.775460 17320, 37.583896 55.775638 17370, 37.583954 55.775717 17370, 37.584009 55.775790 17380)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, -1, 0, 0, 1, 1, 1, 0, 0, 0, 0)",
>                                 "length": 135,
>                                 "selection": "LINESTRING(37.584009 55.775790 17380, 37.584084 55.775796 17390, 37.584061 55.775879 17370, 37.584050 55.775921 17370, 37.584049 55.775930 17370, 37.584056 55.775970 17380, 37.584093 55.776010 17390, 37.584146 55.776045 17400, 37.584629 55.776361 17450, 37.584239 55.776550 17420, 37.584031 55.776672 17440, 37.584011 55.776703 17440)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 13,
>                                 "selection": "LINESTRING(37.584011 55.776703 17440, 37.584150 55.776794 17450)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.584150 55.776794 17450, 37.584351 55.776915 17450)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 2, 0, 0, 0, -4, 0)",
>                                 "length": 124,
>                                 "selection": "LINESTRING(37.584351 55.776915 17450, 37.584461 55.776981 17460, 37.584519 55.777015 17470, 37.584540 55.777037 17470, 37.584536 55.777102 17460, 37.584605 55.777115 17480, 37.584698 55.777159 17480, 37.584809 55.776905 17480, 37.584819 55.776880 17490, 37.584828 55.776864 17490, 37.584834 55.776856 17490, 37.584840 55.776850 17490, 37.584852 55.776841 17490, 37.584876 55.776825 17490, 37.585176 55.776646 17500, 37.585205 55.776631 17500, 37.585241 55.776617 17510, 37.585283 55.776602 17510, 37.585313 55.776595 17510, 37.585339 55.776590 17520, 37.585369 55.776587 17520, 37.585380 55.776588 17520, 37.585389 55.776589 17520, 37.585400 55.776593 17510, 37.585460 55.776563 17510)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.585460 55.776563 17510, 37.585606 55.776492 17500)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 0, 0, 0, 3, 0, 0, 0, 0, 0, 0, -1, -1, 0, 3, -1, 0, 0, 0, -1, 2, -5, 2, -3, -2, 1, 1, -1, 0, 0, 1, 3, 1, 0, 1, 1, 2, 2, 1, -1, -1, 1, -1, 1, -1, 0, 0, -1, -1, 3, 1, -3, 1, 0, 0, -1, 1, -1, 4, -4, 4, -1, -2, -1, -2, 1, -1, 5, -1, 0, 0, 0, -3, -1, 2, -4, 0, 0, -1, 1, 0, 1, 1, 3, 1, -1, -1, 1, -6, -5, 0, -1, -1, 0, -1, 0, -3, 0, 0, 0, 0, -1, -1, -1, -1, -2, 0, 0, 0, 0, -1, -1, 0, 0, -2, 0, -1, -1, -1, 0, 0, 0, 0)",
>                                 "length": 2999,
>                                 "selection": "LINESTRING(37.585606 55.776492 17500, 37.585669 55.776455 17500, 37.585555 55.776380 17480, 37.585754 55.776275 17480, 37.587430 55.775293 17560, 37.588535 55.774645 17560, 37.588607 55.774597 17630, 37.590774 55.773328 17700, 37.590788 55.773326 17700, 37.590890 55.773267 17700, 37.590996 55.773223 17700, 37.592136 55.772557 17790, 37.592233 55.772500 17790, 37.592262 55.772470 17780, 37.592310 55.772431 17770, 37.594241 55.771299 17700, 37.594293 55.771270 17750, 37.594383 55.771218 17720, 37.594560 55.771114 17720, 37.594847 55.770946 17720, 37.595239 55.770716 17720, 37.595794 55.770391 17620, 37.595992 55.770277 17720, 37.595995 55.770264 17700, 37.596011 55.770251 17710, 37.596088 55.770201 17650, 37.596302 55.770061 17500, 37.596805 55.769701 17590, 37.596913 55.769622 17640, 37.597001 55.769574 17620, 37.597227 55.769449 17640, 37.598335 55.768841 17730, 37.599471 55.768221 17930, 37.599527 55.768190 17980, 37.599607 55.768146 18000, 37.600167 55.767839 18020, 37.600209 55.767818 18030, 37.600266 55.767795 18050, 37.600354 55.767758 18100, 37.600514 55.767669 18170, 37.600539 55.767652 18180, 37.600562 55.767630 18170, 37.600588 55.767609 18160, 37.600827 55.767459 18210, 37.601266 55.767715 18110, 37.601516 55.767861 18180, 37.601577 55.767897 18160, 37.602073 55.768139 18160, 37.602183 55.768187 18160, 37.602892 55.768528 18030, 37.603101 55.768615 18000, 37.603203 55.768648 18070, 37.603269 55.768668 18080, 37.603661 55.768785 17790, 37.603859 55.768843 17830, 37.604095 55.768894 17810, 37.604442 55.768942 17820, 37.604650 55.768964 17790, 37.604898 55.768990 17830, 37.605662 55.769071 17710, 37.605797 55.769086 17810, 37.605980 55.769105 17650, 37.606000 55.769051 17730, 37.606013 55.769013 17720, 37.606029 55.768966 17690, 37.606967 55.769066 17440, 37.607118 55.769082 17380, 37.607799 55.769154 17470, 37.609827 55.769365 16940, 37.609959 55.769384 17070, 37.610175 55.769428 17010, 37.610444 55.769502 17000, 37.610575 55.769550 17000, 37.610825 55.769678 17030, 37.610913 55.769723 16970, 37.611613 55.770074 16800, 37.611798 55.770129 16900, 37.611978 55.770182 16740, 37.612417 55.769712 16700, 37.612795 55.769307 16680, 37.612894 55.769201 16650, 37.613953 55.769495 16770, 37.614084 55.769517 16780, 37.614245 55.769524 16800, 37.614294 55.769524 16810, 37.614433 55.769523 16880, 37.614699 55.769515 16950, 37.615265 55.769497 16890, 37.615723 55.769480 16790, 37.616188 55.769463 16880, 37.616276 55.769460 16770, 37.616364 55.769456 16690, 37.616383 55.769456 16690, 37.616655 55.769445 16650, 37.617328 55.769420 16570, 37.617679 55.769407 16550, 37.617841 55.769400 16530, 37.617896 55.769398 16530, 37.617910 55.769393 16520, 37.617917 55.769386 16520, 37.617916 55.769369 16520, 37.617911 55.769310 16510, 37.617868 55.769147 16500, 37.618050 55.769143 16480, 37.618260 55.769139 16450, 37.618324 55.769145 16440, 37.618412 55.769153 16420, 37.618652 55.769174 16320, 37.618742 55.769182 16320, 37.619163 55.769218 16330, 37.619303 55.769227 16330, 37.619420 55.769227 16320, 37.619482 55.769227 16310, 37.619738 55.769214 16240, 37.620275 55.769216 16200, 37.620286 55.769214 16200, 37.620334 55.769207 16180, 37.620376 55.769200 16180, 37.620529 55.769173 16150, 37.620563 55.769165 16140, 37.620909 55.769130 16060, 37.620905 55.769583 16090, 37.620903 55.769792 16110, 37.620898 55.770205 16120, 37.621095 55.770206 16120)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0)",
>                                 "length": 66,
>                                 "selection": "LINESTRING(37.621095 55.770206 16120, 37.621364 55.770215 16120, 37.621524 55.770221 16120, 37.621676 55.770226 16120, 37.621833 55.770231 16120, 37.621983 55.770236 16120, 37.622160 55.770242 16130)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 1, 0, 2, 1, 1, 0, 0, 0, 0, 3, 0, 0, 1, 1, 1, 2, 1, 2, 2, 1, 1, 1, 0, 0, 2, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, -1, -5, 0, 0, -5, 1, 0, 0, -1, -1, -1, 0, 6, -1, 0, -1, 0, 0, 0, 0, 0, 0, 3, -1, -2, 0, -1, 1)",
>                                 "length": 1345,
>                                 "selection": "LINESTRING(37.622160 55.770242 16130, 37.622167 55.770209 16130, 37.622286 55.770217 16130, 37.622452 55.770228 16130, 37.623462 55.770294 16180, 37.624409 55.770356 16260, 37.624855 55.770385 16310, 37.625350 55.770418 16340, 37.625380 55.770420 16350, 37.625438 55.770416 16360, 37.625495 55.770410 16370, 37.625509 55.770427 16370, 37.625542 55.770435 16370, 37.625534 55.770488 16370, 37.625524 55.770555 16360, 37.625537 55.770549 16370, 37.625551 55.770546 16370, 37.625562 55.770543 16370, 37.626397 55.770583 16540, 37.626722 55.770596 16580, 37.627663 55.770639 16740, 37.628125 55.770660 16890, 37.628669 55.770685 16990, 37.628904 55.770696 17080, 37.629238 55.770711 17190, 37.629427 55.770719 17220, 37.630447 55.770766 17480, 37.630703 55.770778 17550, 37.631078 55.770792 17580, 37.631370 55.770805 17580, 37.631426 55.770805 17600, 37.631886 55.770803 17620, 37.632341 55.770801 17750, 37.632479 55.770803 17770, 37.632638 55.770805 17780, 37.632644 55.770698 17770, 37.632644 55.770695 17770, 37.633804 55.770586 17810, 37.634295 55.770540 17790, 37.635116 55.770460 17800, 37.635237 55.770447 17810, 37.635633 55.770409 17810, 37.636029 55.770370 17800, 37.636461 55.770328 17770, 37.636625 55.770317 17740, 37.636757 55.770309 17720, 37.636762 55.770303 17710, 37.636767 55.770300 17710, 37.636776 55.770297 17710, 37.636786 55.770295 17700, 37.637155 55.770226 17750, 37.637377 55.770184 17730, 37.637417 55.770177 17730, 37.637488 55.770163 17720, 37.637677 55.770118 17680, 37.637912 55.770047 17640, 37.638227 55.769951 17630, 37.638259 55.769941 17670, 37.638329 55.769920 17660, 37.638492 55.769871 17670, 37.639156 55.769669 17550, 37.639612 55.769531 17520, 37.640002 55.769413 17500, 37.640016 55.769410 17500, 37.640037 55.769410 17500, 37.640049 55.769413 17500, 37.640062 55.769420 17500, 37.640124 55.769383 17550, 37.640202 55.769335 17520, 37.640626 55.769097 17290, 37.641031 55.768870 17280, 37.641693 55.769254 17040, 37.641884 55.769149 17100)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(6)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.641884 55.769149 17100, 37.642005 55.769083 17310)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, 1, 2, -2, -2, -2, -1, 0, 1, 1, 1, 1, 0, 0, -1, -1, 1)",
>                                 "length": 356,
>                                 "selection": "LINESTRING(37.642005 55.769083 17310, 37.642186 55.768985 17140, 37.642258 55.769026 17160, 37.642716 55.768775 17430, 37.643044 55.768596 17230, 37.643114 55.768574 17200, 37.643197 55.768575 17170, 37.643285 55.768596 17150, 37.643954 55.768826 17130, 37.643991 55.768805 17140, 37.644051 55.768779 17160, 37.644574 55.768605 17250, 37.644644 55.768572 17260, 37.644666 55.768559 17260, 37.645101 55.768841 17260, 37.645933 55.769383 17110, 37.645740 55.769443 17050, 37.645819 55.769532 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.645819 55.769532 17090, 37.645978 55.769695 17070)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 1, 1, 1, -2, 1, 0, -1, -1, -1, 0, 0, 0, 0, 0, 0, 1, 0, -1, 1, -1)",
>                                 "length": 456,
>                                 "selection": "LINESTRING(37.645978 55.769695 17070, 37.646065 55.769786 17070, 37.646278 55.769734 17080, 37.646453 55.769688 17110, 37.646860 55.769583 17140, 37.648035 55.769289 17350, 37.648118 55.769268 17370, 37.648259 55.769233 17410, 37.648338 55.769334 17350, 37.648461 55.769546 17430, 37.648599 55.769721 17400, 37.648625 55.769777 17370, 37.649149 55.770438 17090, 37.649189 55.770472 17070, 37.649205 55.770479 17070, 37.649237 55.770495 17070, 37.649286 55.770506 17070, 37.649355 55.770509 17070, 37.649440 55.770501 17070, 37.649789 55.770413 17090, 37.650010 55.770357 17120, 37.650237 55.770299 17110, 37.650843 55.770146 16980, 37.651120 55.770077 17010, 37.651305 55.770031 16980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 4, 0, 1, 0, -1, -2, 1, 1, -1)",
>                                 "length": 139,
>                                 "selection": "LINESTRING(37.651305 55.770031 16980, 37.651334 55.769979 17010, 37.651471 55.769896 17170, 37.651679 55.769878 17190, 37.651826 55.769853 17210, 37.651924 55.769829 17220, 37.652103 55.769788 17170, 37.652183 55.769768 17140, 37.653080 55.769545 17300, 37.653144 55.769527 17320, 37.653188 55.769457 17290)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 4,
>                                 "selection": "LINESTRING(37.653188 55.769457 17290, 37.653214 55.769416 17270)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 1, 1, 1, 0, 4)",
>                                 "length": 104,
>                                 "selection": "LINESTRING(37.653214 55.769416 17270, 37.653232 55.769417 17270, 37.653790 55.769479 17190, 37.654167 55.769524 17240, 37.654676 55.769580 17310, 37.654741 55.769590 17320, 37.654801 55.769602 17320, 37.654849 55.769607 17360)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, 1)",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.654849 55.769607 17360, 37.655219 55.769635 17160, 37.655325 55.769637 17180)",
>                                 "style": "bridge",
>                                 "zlevel": "zlevel-positive"
>                             },
>                             {
>                                 "angles": "LINESTRING(-5, -1, 2, 2, 0, 1, 1, 0, 0, 1, 4, 2, -1, 0, -1, 0, 1, -3, 1, -1, -1, 0, 0, 0, 2, 1, 3, 0, 2)",
>                                 "length": 595,
>                                 "selection": "LINESTRING(37.655325 55.769637 17180, 37.655422 55.769639 17080, 37.655610 55.769643 17060, 37.655616 55.769587 17090, 37.655525 55.769489 17160, 37.655517 55.769476 17160, 37.655519 55.769449 17170, 37.655523 55.769413 17180, 37.655549 55.769370 17180, 37.656101 55.768540 17120, 37.656169 55.768443 17170, 37.656232 55.768363 17290, 37.656294 55.768283 17350, 37.656419 55.768265 17320, 37.656759 55.767897 17290, 37.657020 55.767543 17150, 37.657203 55.767243 17200, 37.657232 55.767196 17220, 37.657404 55.766915 16920, 37.657525 55.766716 16970, 37.657699 55.766413 16910, 37.657802 55.766281 16860, 37.658750 55.765071 16720, 37.658768 55.765047 16720, 37.658656 55.765016 16720, 37.658590 55.764999 16750, 37.658607 55.764972 16760, 37.658607 55.764960 16770, 37.658604 55.764951 16770, 37.658592 55.764938 16780)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0)",
>                                 "length": 35,
>                                 "selection": "LINESTRING(37.658592 55.764938 16780, 37.658568 55.764928 16780, 37.658230 55.764806 16790, 37.658111 55.764769 16800)",
>                                 "style": "pedestrian_bridge",
>                                 "zlevel": "zlevel-positive"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, -11)",
>                                 "length": 91,
>                                 "selection": "LINESTRING(37.658111 55.764769 16800, 37.657882 55.764710 16790, 37.657810 55.764694 16790, 37.657275 55.764502 16810, 37.656900 55.764367 16820, 37.656877 55.764389 16720)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(3)",
>                                 "length": 14,
>                                 "selection": "LINESTRING(37.656877 55.764389 16720, 37.656757 55.764501 16850)",
>                                 "style": "archway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.656757 55.764501 16850, 37.656674 55.764578 16880)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 3, 0, 0, 2, 1, 0, 0, -1, 1, 0)",
>                                 "length": 77,
>                                 "selection": "LINESTRING(37.656674 55.764578 16880, 37.656728 55.764601 16890, 37.656741 55.764609 16890, 37.656749 55.764617 16900, 37.656755 55.764630 16900, 37.656755 55.764641 16900, 37.656749 55.764655 16910, 37.656538 55.764857 17020, 37.656510 55.764857 17020, 37.656485 55.764865 17020, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "6.7 км прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_car_road",
>                 "ban_stairway"
>             ],
>             "route_id": "moscow-bc-back.m9/scooterrouting/1772716108.784048",
>             "total_distance": 6687,
>             "total_duration": 2003,
>             "type": "scooterrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.7"
>             },
>             "ui_total_duration": "33 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "projected_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## На мотоцикле

При построении маршрута для проезда на мотоцикле используются параметры обычного автомобильного маршрута, но учитывается, что в пробках мотоциклы обычно двигаются быстрее, чем автомобили.

Чтобы построить маршрут на мотоцикле, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
    
-   `transport: motorcycle` — способ передвижения: на мотоцикле.
    
-   `filters` — исключение определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги.
    -   `toll_road` — платные дороги.
    -   `ferry` — переправы.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "stop",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "stop",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "motorcycle",
    "filters": [
        "dirt_road",
        "toll_road",
        "ferry"
    ],
    "output": "detailed",
    "locale": "ru"
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "toll_road",
>             "ferry"
>         ],
>         "locale": "ru",
>         "output": "detailed",
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "stop"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "stop"
>             }
>         ],
>         "transport": "motorcycle"
>     },
>     "result": [
>         {
>             "algorithm": "",
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "2198279837059150883",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "6666915598750113981",
>                     "outcoming_path": {
>                         "distance": 509,
>                         "duration": 68,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.583086 55.775486, 37.583150 55.775405, 37.583231 55.775307, 37.583253 55.775281, 37.583307 55.775231)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 435,
>                                 "selection": "LINESTRING(37.583307 55.775231, 37.583444 55.775139, 37.583539 55.775074, 37.583571 55.775051, 37.583758 55.774941, 37.584051 55.774769, 37.584528 55.774490, 37.584715 55.774380, 37.584995 55.774215, 37.585056 55.774180, 37.585086 55.774162, 37.585701 55.773802, 37.586019 55.773616, 37.586202 55.773508, 37.586336 55.773430, 37.586461 55.773356, 37.586789 55.773163, 37.587075 55.772996, 37.587113 55.772973, 37.587238 55.772900, 37.587446 55.772778, 37.587668 55.772648, 37.587824 55.772557, 37.588158 55.772360, 37.588212 55.772329)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 44,
>                                 "selection": "LINESTRING(37.588212 55.772329, 37.588581 55.772112, 37.588708 55.772038)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "500 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Васильевская",
>                     "icon": "crossroad_left",
>                     "id": "17375633958388346113",
>                     "outcoming_path": {
>                         "distance": 406,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 91,
>                                 "selection": "LINESTRING(37.588708 55.772038, 37.588824 55.772103, 37.588938 55.772168, 37.589561 55.772519, 37.589644 55.772566, 37.589753 55.772628)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 139,
>                                 "selection": "LINESTRING(37.589753 55.772628, 37.590258 55.772912, 37.590321 55.772949, 37.590525 55.773064, 37.590635 55.773126, 37.590786 55.773209, 37.590890 55.773267, 37.591282 55.773479, 37.591366 55.773525)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 95,
>                                 "selection": "LINESTRING(37.591366 55.773525, 37.591436 55.773563, 37.591452 55.773572, 37.591751 55.773734, 37.592280 55.774022, 37.592386 55.774079, 37.592468 55.774124)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 55,
>                                 "selection": "LINESTRING(37.592468 55.774124, 37.593101 55.774468)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.593101 55.774468, 37.593299 55.774576)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.593299 55.774576, 37.593407 55.774635)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Васильевская"
>                         ]
>                     },
>                     "outcoming_path_comment": "400 м прямо",
>                     "turn_angle": -91,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 4-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "207640888709143176",
>                     "outcoming_path": {
>                         "distance": 488,
>                         "duration": 65,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 206,
>                                 "selection": "LINESTRING(37.593407 55.774635, 37.593491 55.774586, 37.593856 55.774372, 37.594049 55.774259, 37.594318 55.774102, 37.594686 55.773886, 37.594774 55.773836, 37.594863 55.773783, 37.594953 55.773731, 37.595721 55.773282)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 99,
>                                 "selection": "LINESTRING(37.595721 55.773282, 37.595961 55.773142, 37.596416 55.772876, 37.596750 55.772681, 37.596834 55.772632)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 183,
>                                 "selection": "LINESTRING(37.596834 55.772632, 37.596908 55.772588, 37.597141 55.772452, 37.597349 55.772331, 37.597721 55.772113, 37.598051 55.771921, 37.598556 55.771625, 37.598820 55.771471, 37.598908 55.771419)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "4-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "500 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Оружейный переулок",
>                     "icon": "crossroad_right",
>                     "id": "13164663007563927360",
>                     "outcoming_path": {
>                         "distance": 89,
>                         "duration": 12,
>                         "geometry": [
>                             {
>                                 "color": "slow-jams",
>                                 "length": 89,
>                                 "selection": "LINESTRING(37.598908 55.771419, 37.597742 55.770949)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Оружейный переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 98,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь левее",
>                     "icon": "crossroad_keep_left",
>                     "id": "3011911486791785633",
>                     "outcoming_path": {
>                         "distance": 112,
>                         "duration": 15,
>                         "geometry": [
>                             {
>                                 "color": "slow-jams",
>                                 "length": 32,
>                                 "selection": "LINESTRING(37.597742 55.770949, 37.597322 55.770779)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.597322 55.770779, 37.597245 55.770734, 37.597197 55.770689, 37.597175 55.770645, 37.597174 55.770599, 37.597186 55.770557, 37.597215 55.770514, 37.597261 55.770473, 37.597375 55.770397)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 31,
>                                 "selection": "LINESTRING(37.597375 55.770397, 37.597450 55.770347, 37.597491 55.770320, 37.597716 55.770172)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": -29,
>                     "turn_direction": "keep_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. Садовая-Триумфальная",
>                     "icon": "crossroad_left",
>                     "id": "8725456908141167916",
>                     "outcoming_path": {
>                         "distance": 4041,
>                         "duration": 433,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 19,
>                                 "selection": "LINESTRING(37.597716 55.770172, 37.597809 55.770140, 37.597831 55.770135, 37.597862 55.770132, 37.597883 55.770133, 37.597914 55.770137, 37.598008 55.770158)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow-jams",
>                                 "length": 252,
>                                 "selection": "LINESTRING(37.598008 55.770158, 37.598076 55.770192, 37.598210 55.770249, 37.599275 55.770728, 37.599882 55.770936, 37.600050 55.770989, 37.600407 55.771103, 37.600831 55.771230, 37.600914 55.771254, 37.600957 55.771272, 37.601329 55.771460)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 77,
>                                 "selection": "LINESTRING(37.601329 55.771460, 37.602336 55.771763, 37.602421 55.771789)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 128,
>                                 "selection": "LINESTRING(37.602421 55.771789, 37.602861 55.771922, 37.603929 55.772247, 37.604227 55.772338)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 832,
>                                 "selection": "LINESTRING(37.604227 55.772338, 37.604516 55.772426, 37.605210 55.772564, 37.605213 55.772565, 37.605268 55.772575, 37.605728 55.772651, 37.605822 55.772664, 37.607062 55.772839, 37.607333 55.772877, 37.607382 55.772884, 37.608251 55.772986, 37.608986 55.773080, 37.609121 55.773096, 37.609234 55.773109, 37.610156 55.773194, 37.610728 55.773247, 37.611026 55.773277, 37.611498 55.773310, 37.612248 55.773363, 37.612442 55.773370, 37.613457 55.773408, 37.615054 55.773470, 37.617345 55.773557)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 370,
>                                 "selection": "LINESTRING(37.617345 55.773557, 37.619000 55.773621, 37.619209 55.773628, 37.621035 55.773684, 37.621922 55.773690, 37.623161 55.773671, 37.623250 55.773668)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 250,
>                                 "selection": "LINESTRING(37.623250 55.773668, 37.624510 55.773622, 37.625672 55.773548, 37.625906 55.773531, 37.626549 55.773483, 37.627213 55.773398)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 212,
>                                 "selection": "LINESTRING(37.627213 55.773398, 37.627407 55.773378, 37.627898 55.773317, 37.628220 55.773274, 37.629057 55.773153, 37.630300 55.772978, 37.630537 55.772946)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 82,
>                                 "selection": "LINESTRING(37.630537 55.772946, 37.631810 55.772768)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.631810 55.772768, 37.631859 55.772761)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 42,
>                                 "selection": "LINESTRING(37.631859 55.772761, 37.632302 55.772699, 37.632528 55.772668)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 311,
>                                 "selection": "LINESTRING(37.632528 55.772668, 37.633038 55.772597, 37.633286 55.772569, 37.633809 55.772511, 37.635934 55.772276, 37.636482 55.772197, 37.636863 55.772130, 37.637246 55.772053, 37.637383 55.772024)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 580,
>                                 "selection": "LINESTRING(37.637383 55.772024, 37.637746 55.771946, 37.638398 55.771787, 37.638671 55.771709, 37.639223 55.771539, 37.639458 55.771467, 37.640138 55.771258, 37.641596 55.770815, 37.642386 55.770573, 37.642720 55.770474, 37.642942 55.770406, 37.643525 55.770234, 37.643708 55.770178, 37.643975 55.770092, 37.644348 55.769976, 37.644647 55.769882, 37.645657 55.769580)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 108,
>                                 "selection": "LINESTRING(37.645657 55.769580, 37.645818 55.769531, 37.646121 55.769442, 37.646389 55.769364, 37.647223 55.769158)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 578,
>                                 "selection": "LINESTRING(37.647223 55.769158, 37.647789 55.769017, 37.648564 55.768776, 37.649337 55.768557, 37.649691 55.768459, 37.649817 55.768424, 37.649886 55.768391, 37.650113 55.768283, 37.650280 55.768171, 37.651022 55.767635, 37.651497 55.767307, 37.651966 55.766988, 37.652654 55.766522, 37.653423 55.765990, 37.653591 55.765874, 37.653911 55.765652)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 197,
>                                 "selection": "LINESTRING(37.653911 55.765652, 37.654967 55.764923, 37.655597 55.764466, 37.655881 55.764258)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Триумфальная"
>                         ]
>                     },
>                     "outcoming_path_comment": "4 км прямо",
>                     "turn_angle": -91,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Садовая-Черногрязская",
>                     "icon": "turn_over_right_hand",
>                     "id": "8639463014786740641",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 9,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.655881 55.764258, 37.655917 55.764246, 37.655955 55.764239, 37.655993 55.764237, 37.656027 55.764240, 37.656049 55.764245, 37.656067 55.764253, 37.656086 55.764271, 37.656095 55.764288, 37.656094 55.764310, 37.656076 55.764339)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.656076 55.764339, 37.655591 55.764691)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "6267847912792757929",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691, 37.655782 55.764778, 37.655867 55.764818)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818, 37.656014 55.764887)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.656014 55.764887, 37.656064 55.764909)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "16020280429456939497",
>                     "outcoming_path": {
>                         "distance": 93,
>                         "duration": 26,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.656064 55.764909, 37.656554 55.764570, 37.656591 55.764558, 37.656635 55.764560, 37.656674 55.764578, 37.656728 55.764601, 37.656741 55.764609, 37.656749 55.764617, 37.656755 55.764630, 37.656755 55.764641, 37.656749 55.764655, 37.656538 55.764857)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "9389178125299775639",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.656538 55.764857, 37.656510 55.764857, 37.656485 55.764865, 37.656303 55.764992)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -46,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "4084873710890284181",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 5,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656303 55.764992, 37.656543 55.765075, 37.656553 55.765080)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-mc-back.m1/motorcyclerouting/1772716423.094997",
>             "total_distance": 5884,
>             "total_duration": 701,
>             "type": "motorcyclerouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "5.9"
>             },
>             "ui_total_duration": "11 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "",
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "16100288150574162988",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "16784513344584339327",
>                     "outcoming_path": {
>                         "distance": 30,
>                         "duration": 4,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.583086 55.775486, 37.583150 55.775405)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.583150 55.775405, 37.583231 55.775307, 37.583253 55.775281, 37.583307 55.775231)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "1133315402124378252",
>                     "outcoming_path": {
>                         "distance": 164,
>                         "duration": 22,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 59,
>                                 "selection": "LINESTRING(37.583307 55.775231, 37.583561 55.775318, 37.583628 55.775341, 37.583734 55.775385, 37.583827 55.775434, 37.584035 55.775570)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.584035 55.775570, 37.584217 55.775689)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 88,
>                                 "selection": "LINESTRING(37.584217 55.775689, 37.584347 55.775775, 37.584624 55.775956, 37.584979 55.776188, 37.585058 55.776240, 37.585154 55.776303)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -92,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "8518581080319189164",
>                     "outcoming_path": {
>                         "distance": 1256,
>                         "duration": 138,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.585154 55.776303, 37.585445 55.776157, 37.585492 55.776131)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 226,
>                                 "selection": "LINESTRING(37.585492 55.776131, 37.585658 55.776039, 37.586214 55.775714, 37.588010 55.774663)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 24,
>                                 "selection": "LINESTRING(37.588010 55.774663, 37.588280 55.774505)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 767,
>                                 "selection": "LINESTRING(37.588280 55.774505, 37.590369 55.773281, 37.590635 55.773126, 37.592026 55.772311, 37.592333 55.772132, 37.594081 55.771108, 37.594993 55.770574, 37.595598 55.770219, 37.595740 55.770136, 37.595903 55.770019, 37.596125 55.769859, 37.596682 55.769461, 37.596711 55.769445)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 54,
>                                 "selection": "LINESTRING(37.596711 55.769445, 37.597332 55.769104)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 157,
>                                 "selection": "LINESTRING(37.597332 55.769104, 37.598026 55.768722, 37.599143 55.768109)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "1-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "1.3 км прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Благовещенский переулок",
>                     "icon": "crossroad_right",
>                     "id": "717576621550877015",
>                     "outcoming_path": {
>                         "distance": 282,
>                         "duration": 37,
>                         "geometry": [
>                             {
>                                 "color": "normal",
>                                 "length": 282,
>                                 "selection": "LINESTRING(37.599143 55.768109, 37.598984 55.768020, 37.598729 55.767877, 37.598486 55.767739, 37.598367 55.767674, 37.598289 55.767630, 37.598123 55.767537, 37.598037 55.767479, 37.597972 55.767421, 37.597911 55.767336, 37.597851 55.767189, 37.597840 55.767160, 37.597813 55.767093, 37.597784 55.767047, 37.597727 55.767009, 37.597296 55.766836, 37.596096 55.766356, 37.595993 55.766315)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Благовещенский переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Ермолаевский переулок",
>                     "icon": "crossroad_right",
>                     "id": "12772248879753257051",
>                     "outcoming_path": {
>                         "distance": 165,
>                         "duration": 22,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 165,
>                                 "selection": "LINESTRING(37.595993 55.766315, 37.595925 55.766348, 37.595858 55.766362, 37.595846 55.766364, 37.595702 55.766372, 37.595123 55.766406, 37.595074 55.766409, 37.594998 55.766409, 37.594939 55.766408, 37.594813 55.766399, 37.594681 55.766371, 37.594660 55.766363, 37.593957 55.766079, 37.593699 55.765975, 37.593599 55.765935)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Ермолаевский переулок"
>                         ]
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 67,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. аллея Архитектора Шехтеля",
>                     "icon": "crossroad_right",
>                     "id": "6033333247788478838",
>                     "outcoming_path": {
>                         "distance": 130,
>                         "duration": 17,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 130,
>                                 "selection": "LINESTRING(37.593599 55.765935, 37.593518 55.765985, 37.592996 55.766304, 37.592626 55.766531, 37.592353 55.766698, 37.592175 55.766807)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "аллея Архитектора Шехтеля"
>                         ]
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 83,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Большая Садовая",
>                     "icon": "crossroad_right",
>                     "id": "14107344954216862260",
>                     "outcoming_path": {
>                         "distance": 4544,
>                         "duration": 496,
>                         "geometry": [
>                             {
>                                 "color": "slow",
>                                 "length": 319,
>                                 "selection": "LINESTRING(37.592175 55.766807, 37.592529 55.767054, 37.592988 55.767375, 37.593622 55.767817, 37.594008 55.768087, 37.594339 55.768318, 37.594632 55.768511, 37.594932 55.768694, 37.595214 55.768858, 37.595486 55.769004)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 196,
>                                 "selection": "LINESTRING(37.595486 55.769004, 37.596007 55.769269, 37.596454 55.769495, 37.596797 55.769669, 37.597193 55.769869, 37.597838 55.770195)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 259,
>                                 "selection": "LINESTRING(37.597838 55.770195, 37.598115 55.770332, 37.598389 55.770458, 37.598674 55.770579, 37.599125 55.770758, 37.599606 55.770937, 37.599820 55.771001, 37.600450 55.771189, 37.600775 55.771293, 37.601329 55.771460)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 77,
>                                 "selection": "LINESTRING(37.601329 55.771460, 37.602336 55.771763, 37.602421 55.771789)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 128,
>                                 "selection": "LINESTRING(37.602421 55.771789, 37.602861 55.771922, 37.603929 55.772247, 37.604227 55.772338)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 832,
>                                 "selection": "LINESTRING(37.604227 55.772338, 37.604516 55.772426, 37.605210 55.772564, 37.605213 55.772565, 37.605268 55.772575, 37.605728 55.772651, 37.605822 55.772664, 37.607062 55.772839, 37.607333 55.772877, 37.607382 55.772884, 37.608251 55.772986, 37.608986 55.773080, 37.609121 55.773096, 37.609234 55.773109, 37.610156 55.773194, 37.610728 55.773247, 37.611026 55.773277, 37.611498 55.773310, 37.612248 55.773363, 37.612442 55.773370, 37.613457 55.773408, 37.615054 55.773470, 37.617345 55.773557)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 370,
>                                 "selection": "LINESTRING(37.617345 55.773557, 37.619000 55.773621, 37.619209 55.773628, 37.621035 55.773684, 37.621922 55.773690, 37.623161 55.773671, 37.623250 55.773668)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 250,
>                                 "selection": "LINESTRING(37.623250 55.773668, 37.624510 55.773622, 37.625672 55.773548, 37.625906 55.773531, 37.626549 55.773483, 37.627213 55.773398)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 212,
>                                 "selection": "LINESTRING(37.627213 55.773398, 37.627407 55.773378, 37.627898 55.773317, 37.628220 55.773274, 37.629057 55.773153, 37.630300 55.772978, 37.630537 55.772946)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 82,
>                                 "selection": "LINESTRING(37.630537 55.772946, 37.631810 55.772768)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.631810 55.772768, 37.631859 55.772761)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 42,
>                                 "selection": "LINESTRING(37.631859 55.772761, 37.632302 55.772699, 37.632528 55.772668)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 311,
>                                 "selection": "LINESTRING(37.632528 55.772668, 37.633038 55.772597, 37.633286 55.772569, 37.633809 55.772511, 37.635934 55.772276, 37.636482 55.772197, 37.636863 55.772130, 37.637246 55.772053, 37.637383 55.772024)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 580,
>                                 "selection": "LINESTRING(37.637383 55.772024, 37.637746 55.771946, 37.638398 55.771787, 37.638671 55.771709, 37.639223 55.771539, 37.639458 55.771467, 37.640138 55.771258, 37.641596 55.770815, 37.642386 55.770573, 37.642720 55.770474, 37.642942 55.770406, 37.643525 55.770234, 37.643708 55.770178, 37.643975 55.770092, 37.644348 55.769976, 37.644647 55.769882, 37.645657 55.769580)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 108,
>                                 "selection": "LINESTRING(37.645657 55.769580, 37.645818 55.769531, 37.646121 55.769442, 37.646389 55.769364, 37.647223 55.769158)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 578,
>                                 "selection": "LINESTRING(37.647223 55.769158, 37.647789 55.769017, 37.648564 55.768776, 37.649337 55.768557, 37.649691 55.768459, 37.649817 55.768424, 37.649886 55.768391, 37.650113 55.768283, 37.650280 55.768171, 37.651022 55.767635, 37.651497 55.767307, 37.651966 55.766988, 37.652654 55.766522, 37.653423 55.765990, 37.653591 55.765874, 37.653911 55.765652)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 197,
>                                 "selection": "LINESTRING(37.653911 55.765652, 37.654967 55.764923, 37.655597 55.764466, 37.655881 55.764258)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Большая Садовая"
>                         ]
>                     },
>                     "outcoming_path_comment": "4.5 км прямо",
>                     "turn_angle": 82,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Садовая-Черногрязская",
>                     "icon": "turn_over_right_hand",
>                     "id": "12205428472203166904",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 9,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.655881 55.764258, 37.655917 55.764246, 37.655955 55.764239, 37.655993 55.764237, 37.656027 55.764240, 37.656049 55.764245, 37.656067 55.764253, 37.656086 55.764271, 37.656095 55.764288, 37.656094 55.764310, 37.656076 55.764339)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.656076 55.764339, 37.655591 55.764691)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "6264660133461381357",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691, 37.655782 55.764778, 37.655867 55.764818)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818, 37.656014 55.764887)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "color": "ignore",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.656014 55.764887, 37.656064 55.764909)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "5361710008403032725",
>                     "outcoming_path": {
>                         "distance": 93,
>                         "duration": 26,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 93,
>                                 "selection": "LINESTRING(37.656064 55.764909, 37.656554 55.764570, 37.656591 55.764558, 37.656635 55.764560, 37.656674 55.764578, 37.656728 55.764601, 37.656741 55.764609, 37.656749 55.764617, 37.656755 55.764630, 37.656755 55.764641, 37.656749 55.764655, 37.656538 55.764857)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "2502418789190439015",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.656538 55.764857, 37.656510 55.764857, 37.656485 55.764865, 37.656303 55.764992)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -46,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "10909719085966502620",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 5,
>                         "geometry": [
>                             {
>                                 "color": "ignore",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656303 55.764992, 37.656543 55.765075, 37.656553 55.765080)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-mc-back.m1/motorcyclerouting/1772716423.095901",
>             "total_distance": 6810,
>             "total_duration": 790,
>             "type": "motorcyclerouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.8"
>             },
>             "ui_total_duration": "13 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## На грузовом транспорте

При построении маршрута для проезда на грузовом транспорте учитываются параметры автомобильного маршрута и ограничения на передвижение грузовиков. Вы можете дополнительно указать габариты грузовика, тип перевозимого груза, а также наличие пропусков для въезда на определённые территории.

### Нужен пропуск

Для въезда в город или его части может потребоваться пропуск.

1.  Чтобы получить список всех действующих пропусков для грузового транспорта, отправьте GET-запрос на [/truck\_passes/1.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/truck_passes):
    
    **Пример запроса:**
    
    ```bash
    curl --request GET \
       --url 'https://routing.api.2gis.com/truck_passes/1.0.0/global?key=API_KEY' \
       --header 'Content-Type: application/json'
    ```
    
    **Пример ответа:**
    
    > [!NOTE]
    > 
    > **response.json**
    > 
    > ```json
    > [
    >    {
    >       "id": 4,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Санкт-Петербург (круглосуточный)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             5
    >       ]
    >    },
    >    {
    >       "id": 2,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Москва. МКАД (дневной)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             2
    >       ]
    >    },
    >    {
    >       "id": 3,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Москва. МКАД (ночной)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             2
    >       ]
    >    },
    >    {
    >       "id": 5,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Москва. ТТК (ночной)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             2,
    >             4
    >       ]
    >    },
    >    {
    >       "id": 6,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Москва. ТТК (дневной)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             2,
    >             4
    >       ]
    >    },
    >    {
    >       "id": 7,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Москва. СК (дневной)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             2,
    >             3,
    >             4
    >       ]
    >    },
    >    {
    >       "id": 8,
    >       "names": [
    >             {
    >                "localization": "Ru",
    >                "name": "Москва. СК (ночной)"
    >             }
    >       ],
    >       "pass_zone_ids": [
    >             2,
    >             3,
    >             4
    >       ]
    >    }
    > ]
    > ```
    
2.  Чтобы построить маршрут на грузовом транспорте, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:
    
    -   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
        
    -   `transport: truck` — способ передвижения: на грузовом транспорте.
        
    -   `filters` — исключение определённых типов дорог:
        
        -   `dirt_road` — грунтовые дороги;
        -   `toll_road` — платные дороги;
        -   `ferry` — переправы.
    -   `output` — формат выдачи результата:
        
        -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
        -   `detailed` — полная выдача с геометрией маршрута.
    -   `locale` — язык текстовых описаний элементов маршрута: русский.
        
    -   `need_altitudes: true` — информация о высотах на маршруте.
        
    -   `params` — дополнительные параметры:
        
        -   `truck` — параметры грузового транспорта:
            
            -   `max_perm_mass` — максимальная разрешённая масса (в тоннах);
            -   `mass` — фактическая масса (в тоннах);
            -   `axle_load` — нагрузка на ось (в тоннах);
            -   `height` — высота (в метрах);
            -   `width` — ширина (в метрах);
            -   `length` — длина (в метрах);
            -   `dangerous_cargo` — опасный груз;
            -   `explosive_cargo` — взрывчатый груз;
            -   `pass_zone_pass_ids` — идентификаторы пропусков.
    
    **Пример запроса:**
    
    ```bash
    curl --request POST \
       --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
       --header 'Content-Type: application/json' \
       --data '{
        "points": [
            {
                "lon": 37.582591,
                "lat": 55.775364,
                "type": "stop"
            },
            {
                "lon": 37.656625,
                "lat": 55.765036,
                "type": "stop"
            }
        ],
        "transport": "truck",
        "filters": [
            "dirt_road",
            "toll_road",
            "ferry"
        ],
        "output": "detailed",
        "locale": "ru",
        "need_altitudes": true,
        "params": {
            "truck": {
                "max_perm_mass": 5,
                "mass": 4,
                "axle_load": 1.5,
                "height": 2.57,
                "width": 2.5,
                "length": 5.44,
                "dangerous_cargo": true,
                "explosive_cargo": true,
                "pass_zone_pass_ids": [4, 3, 2]
            }
        }
    }'
    ```
    
    **Пример ответа:**
    
    > [!NOTE]
    > 
    > **response.json**
    > 
    > ```json
    > {
    >    "message": null,
    >    "query": {
    >       "filters": [
    >             "dirt_road",
    >             "toll_road",
    >             "ferry"
    >       ],
    >       "locale": "ru",
    >       "need_altitudes": true,
    >       "output": "detailed",
    >       "params": {
    >             "truck": {
    >                "axle_load": 1.5,
    >                "dangerous_cargo": true,
    >                "explosive_cargo": true,
    >                "height": 2.57,
    >                "length": 5.44,
    >                "mass": 4,
    >                "max_perm_mass": 5,
    >                "pass_zone_pass_ids": [
    >                   4,
    >                   3,
    >                   2
    >                ],
    >                "width": 2.5
    >             }
    >       },
    >       "points": [
    >             {
    >                "lat": 55.775364,
    >                "lon": 37.582591,
    >                "type": "stop"
    >             },
    >             {
    >                "lat": 55.765036,
    >                "lon": 37.656625,
    >                "type": "stop"
    >             }
    >       ],
    >       "transport": "truck"
    >    },
    >    "result": [
    >       {
    >             "algorithm": "с учётом пробок",
    >             "altitudes_info": {
    >                "elevation_gain": 3910,
    >                "elevation_loss": 4330,
    >                "max_altitude": 17770,
    >                "max_road_angle": 4,
    >                "min_altitude": 16180
    >             },
    >             "are_truck_pass_zones_ignored": true,
    >             "begin_pedestrian_path": {
    >                "geometry": {
    >                   "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
    >                }
    >             },
    >             "end_pedestrian_path": {
    >                "geometry": {
    >                   "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
    >                }
    >             },
    >             "features": {
    >                "truck": "full"
    >             },
    >             "filter_road_types": [
    >                "highway"
    >             ],
    >             "id": "6157325219231242068",
    >             "maneuvers": [
    >                {
    >                   "comment": "start",
    >                   "icon": "start",
    >                   "id": "14759432618979754271",
    >                   "outcoming_path": {
    >                         "distance": 30,
    >                         "duration": 13,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "normal",
    >                               "length": 9,
    >                               "selection": "LINESTRING(37.583086 55.775486 17310, 37.583150 55.775405 17310)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 21,
    >                               "selection": "LINESTRING(37.583150 55.775405 17310, 37.583231 55.775307 17310, 37.583253 55.775281 17310, 37.583307 55.775231 17310)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "площадь Тверская Застава"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "30 м прямо",
    >                   "type": "begin"
    >                },
    >                {
    >                   "comment": "Поворот налево",
    >                   "icon": "crossroad_left",
    >                   "id": "3048687904748653853",
    >                   "outcoming_path": {
    >                         "distance": 164,
    >                         "duration": 168,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 18,
    >                               "selection": "LINESTRING(37.583307 55.775231 17310, 37.583561 55.775318 17320)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1, 0, 0, 1, 0)",
    >                               "color": "slow-jams",
    >                               "length": 58,
    >                               "selection": "LINESTRING(37.583561 55.775318 17320, 37.583628 55.775341 17330, 37.583734 55.775385 17330, 37.583827 55.775434 17340, 37.584035 55.775570 17380, 37.584217 55.775689 17390)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 72,
    >                               "selection": "LINESTRING(37.584217 55.775689 17390, 37.584347 55.775775 17400, 37.584624 55.775956 17440, 37.584979 55.776188 17450)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0)",
    >                               "color": "fast",
    >                               "length": 16,
    >                               "selection": "LINESTRING(37.584979 55.776188 17450, 37.585058 55.776240 17450, 37.585154 55.776303 17450)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": []
    >                   },
    >                   "outcoming_path_comment": "150 м прямо",
    >                   "turn_angle": -92,
    >                   "turn_direction": "left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
    >                   "icon": "crossroad_right",
    >                   "id": "1488340554864996961",
    >                   "outcoming_path": {
    >                         "distance": 801,
    >                         "duration": 189,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 92,
    >                               "selection": "LINESTRING(37.585154 55.776303 17450, 37.585445 55.776157 17460, 37.585492 55.776131 17460, 37.585658 55.776039 17470, 37.586214 55.775714 17480)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 399,
    >                               "selection": "LINESTRING(37.586214 55.775714 17480, 37.588010 55.774663 17550, 37.588280 55.774505 17560, 37.590369 55.773281 17660, 37.590635 55.773126 17660)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0)",
    >                               "color": "normal",
    >                               "length": 152,
    >                               "selection": "LINESTRING(37.590635 55.773126 17660, 37.592026 55.772311 17720, 37.592333 55.772132 17710)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 158,
    >                               "selection": "LINESTRING(37.592333 55.772132 17710, 37.594081 55.771108 17700)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "1-я Тверская-Ямская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "800 м прямо",
    >                   "turn_angle": 91,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо на ул. Гашека",
    >                   "icon": "crossroad_right",
    >                   "id": "13919010847172017563",
    >                   "outcoming_path": {
    >                         "distance": 168,
    >                         "duration": 83,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(-1, -2, 0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 86,
    >                               "selection": "LINESTRING(37.594081 55.771108 17700, 37.593964 55.771045 17680, 37.593877 55.770999 17640, 37.593641 55.770872 17620, 37.593176 55.770623 17580, 37.593065 55.770563 17570)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-2)",
    >                               "color": "normal",
    >                               "length": 6,
    >                               "selection": "LINESTRING(37.593065 55.770563 17570, 37.592993 55.770525 17540)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, 1)",
    >                               "color": "fast",
    >                               "length": 76,
    >                               "selection": "LINESTRING(37.592993 55.770525 17540, 37.592199 55.770099 17400, 37.592101 55.770047 17420)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Гашека"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "150 м прямо",
    >                   "turn_angle": 90,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот налево на ул. 2-я Брестская",
    >                   "icon": "crossroad_left",
    >                   "id": "10501643945725220169",
    >                   "outcoming_path": {
    >                         "distance": 206,
    >                         "duration": 112,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 98,
    >                               "selection": "LINESTRING(37.592101 55.770047 17420, 37.592212 55.769983 17420, 37.592449 55.769843 17420, 37.592770 55.769654 17430, 37.593209 55.769397 17450)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 4, 0, 0, 1, -1)",
    >                               "color": "normal",
    >                               "length": 92,
    >                               "selection": "LINESTRING(37.593209 55.769397 17450, 37.593661 55.769131 17460, 37.593700 55.769108 17500, 37.593817 55.769040 17490, 37.593994 55.768937 17470, 37.594028 55.768916 17480, 37.594239 55.768793 17420)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1, 2)",
    >                               "color": "fast",
    >                               "length": 16,
    >                               "selection": "LINESTRING(37.594239 55.768793 17420, 37.594289 55.768763 17440, 37.594431 55.768680 17500)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "2-я Брестская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "200 м прямо",
    >                   "turn_angle": -90,
    >                   "turn_direction": "left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо на ул. Большая Садовая",
    >                   "icon": "crossroad_right",
    >                   "id": "9860995956050253824",
    >                   "outcoming_path": {
    >                         "distance": 1626,
    >                         "duration": 307,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(-1, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 384,
    >                               "selection": "LINESTRING(37.594431 55.768680 17500, 37.594346 55.768628 17480, 37.593543 55.768059 17420, 37.593308 55.767862 17340, 37.592814 55.767453 17310, 37.592717 55.767386 17310, 37.592365 55.767140 17310, 37.591674 55.766659 17320, 37.591448 55.766501 17310, 37.591024 55.766200 17310, 37.590734 55.765995 17300, 37.590646 55.765932 17300)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 799,
    >                               "selection": "LINESTRING(37.590646 55.765932 17300, 37.590323 55.765704 17300, 37.590212 55.765625 17300, 37.589852 55.765370 17290, 37.589556 55.765142 17280, 37.589238 55.764885 17260, 37.588929 55.764616 17240, 37.588592 55.764313 17230, 37.588277 55.764015 17220, 37.588007 55.763744 17210, 37.587735 55.763438 17200, 37.587531 55.763196 17200, 37.587417 55.763061 17200, 37.587347 55.762978 17200, 37.586968 55.762487 17190, 37.586911 55.762414 17180, 37.586792 55.762252 17180, 37.586305 55.761590 17180, 37.586265 55.761535 17180, 37.585827 55.760940 17120, 37.585436 55.760408 17110, 37.585400 55.760360 17110, 37.585361 55.760297 17110, 37.585229 55.760091 17110, 37.584994 55.759724 17090, 37.584986 55.759712 17090, 37.584873 55.759517 17060)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1, 0, -3)",
    >                               "color": "normal",
    >                               "length": 36,
    >                               "selection": "LINESTRING(37.584873 55.759517 17060, 37.584848 55.759474 17070, 37.584719 55.759224 17080, 37.584702 55.759192 17050)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 1)",
    >                               "color": "normal",
    >                               "length": 41,
    >                               "selection": "LINESTRING(37.584702 55.759192 17050, 37.584583 55.758920 17050, 37.584552 55.758831 17080)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, -1, 0, -1, -1, 0)",
    >                               "color": "normal",
    >                               "length": 244,
    >                               "selection": "LINESTRING(37.584552 55.758831 17080, 37.584540 55.758798 17080, 37.584481 55.758631 17060, 37.584447 55.758512 17050, 37.584395 55.758321 17030, 37.584344 55.758079 16970, 37.584186 55.757315 16960, 37.584176 55.757269 16940, 37.584125 55.757023 16880, 37.584043 55.756629 16940)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 122,
    >                               "selection": "LINESTRING(37.584043 55.756629 16940, 37.583822 55.755538 16820)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Большая Садовая"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "1.6 км прямо",
    >                   "turn_angle": 83,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Держитесь правее на ул. Новинский бульвар",
    >                   "icon": "crossroad_keep_right",
    >                   "id": "3807257804573979983",
    >                   "outcoming_path": {
    >                         "distance": 287,
    >                         "duration": 40,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(-2, 0, 0, 0, 0, 0, -3, 0, -1, -1)",
    >                               "color": "normal",
    >                               "length": 287,
    >                               "selection": "LINESTRING(37.583822 55.755538 16820, 37.583700 55.755320 16700, 37.583677 55.755270 16700, 37.583651 55.755185 16690, 37.583580 55.754874 16680, 37.583460 55.754497 16620, 37.583368 55.754261 16590, 37.583347 55.754147 16480, 37.583324 55.754018 16490, 37.583209 55.753360 16290, 37.583139 55.752970 16220)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Новинский бульвар"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "300 м прямо",
    >                   "turn_angle": 10,
    >                   "turn_direction": "keep_right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Разворот на ул. Новинский бульвар",
    >                   "icon": "turn_over_right_hand",
    >                   "id": "6693504345484359079",
    >                   "outcoming_path": {
    >                         "distance": 91,
    >                         "duration": 79,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(2, 0, 0, 1, 1, -1, -1, 0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 91,
    >                               "selection": "LINESTRING(37.583139 55.752970 16220, 37.583154 55.752938 16240, 37.583184 55.752911 16240, 37.583221 55.752892 16240, 37.583281 55.752879 16250, 37.583339 55.752872 16260, 37.583584 55.752866 16190, 37.583623 55.752870 16180, 37.583655 55.752880 16180, 37.583683 55.752898 16180, 37.583702 55.752933 16180, 37.583775 55.753348 16220)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Новинский бульвар"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "90 м прямо",
    >                   "turn_angle": -180,
    >                   "turn_direction": "uturn_left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Держитесь левее на ул. Новинский бульвар",
    >                   "icon": "crossroad_keep_left",
    >                   "id": "5883511774145267958",
    >                   "outcoming_path": {
    >                         "distance": 6154,
    >                         "duration": 1089,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "normal",
    >                               "length": 141,
    >                               "selection": "LINESTRING(37.583775 55.753348 16220, 37.584019 55.754613 16280)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "slow",
    >                               "length": 1788,
    >                               "selection": "LINESTRING(37.584019 55.754613, 37.584049 55.754877, 37.584040 55.754980, 37.584014 55.755103, 37.583987 55.755277, 37.583989 55.755285, 37.584368 55.757099, 37.584373 55.757134, 37.584393 55.757231, 37.584599 55.758224, 37.584616 55.758305, 37.584701 55.758610, 37.584799 55.758885, 37.584902 55.759123, 37.584918 55.759161, 37.584980 55.759280, 37.585062 55.759437, 37.585108 55.759517, 37.585197 55.759670, 37.585321 55.759863, 37.585480 55.760112, 37.585610 55.760316, 37.585641 55.760359, 37.585860 55.760655, 37.586396 55.761385, 37.586592 55.761651, 37.586717 55.761822, 37.586860 55.762016, 37.587004 55.762212, 37.587116 55.762364, 37.587445 55.762789, 37.587551 55.762927, 37.587782 55.763201, 37.587849 55.763280, 37.587936 55.763384, 37.588134 55.763606, 37.588203 55.763684, 37.588416 55.763898, 37.588471 55.763953, 37.588784 55.764248, 37.588984 55.764428, 37.589118 55.764549, 37.589422 55.764814, 37.589738 55.765068, 37.590030 55.765294, 37.590045 55.765304, 37.590722 55.765784, 37.590908 55.765916, 37.591349 55.766228, 37.591622 55.766422, 37.591802 55.766547, 37.591951 55.766651, 37.592175 55.766807, 37.592529 55.767054, 37.592988 55.767375, 37.593622 55.767817, 37.594008 55.768087, 37.594339 55.768318, 37.594632 55.768511, 37.594932 55.768694, 37.595214 55.768858, 37.595486 55.769004)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "slow",
    >                               "length": 81,
    >                               "selection": "LINESTRING(37.595486 55.769004, 37.596007 55.769269, 37.596454 55.769495)",
    >                               "style": "tunnel"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 115,
    >                               "selection": "LINESTRING(37.596454 55.769495, 37.596797 55.769669, 37.597193 55.769869, 37.597838 55.770195)",
    >                               "style": "tunnel"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 1296,
    >                               "selection": "LINESTRING(37.597838 55.770195, 37.598115 55.770332, 37.598389 55.770458, 37.598674 55.770579, 37.599125 55.770758, 37.599606 55.770937, 37.599820 55.771001, 37.600450 55.771189, 37.600775 55.771293, 37.601329 55.771460, 37.602336 55.771763, 37.602421 55.771789, 37.602861 55.771922, 37.603929 55.772247, 37.604227 55.772338, 37.604516 55.772426, 37.605210 55.772564, 37.605213 55.772565, 37.605268 55.772575, 37.605728 55.772651, 37.605822 55.772664, 37.607062 55.772839, 37.607333 55.772877, 37.607382 55.772884, 37.608251 55.772986, 37.608986 55.773080, 37.609121 55.773096, 37.609234 55.773109, 37.610156 55.773194, 37.610728 55.773247, 37.611026 55.773277, 37.611498 55.773310, 37.612248 55.773363, 37.612442 55.773370, 37.613457 55.773408, 37.615054 55.773470, 37.617345 55.773557)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 370,
    >                               "selection": "LINESTRING(37.617345 55.773557, 37.619000 55.773621, 37.619209 55.773628, 37.621035 55.773684, 37.621922 55.773690, 37.623161 55.773671, 37.623250 55.773668)",
    >                               "style": "bridge"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 900,
    >                               "selection": "LINESTRING(37.623250 55.773668, 37.624510 55.773622, 37.625672 55.773548, 37.625906 55.773531, 37.626549 55.773483, 37.627213 55.773398, 37.627407 55.773378, 37.627898 55.773317, 37.628220 55.773274, 37.629057 55.773153, 37.630300 55.772978, 37.630537 55.772946, 37.631810 55.772768, 37.631859 55.772761, 37.632302 55.772699, 37.632528 55.772668, 37.633038 55.772597, 37.633286 55.772569, 37.633809 55.772511, 37.635934 55.772276, 37.636482 55.772197, 37.636863 55.772130, 37.637246 55.772053, 37.637383 55.772024)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0, 0, -1, 0)",
    >                               "color": "fast",
    >                               "length": 350,
    >                               "selection": "LINESTRING(37.637383 55.772024 17750, 37.637746 55.771946 17740, 37.638398 55.771787 17710, 37.638671 55.771709 17700, 37.639223 55.771539 17670, 37.639458 55.771467 17650, 37.640138 55.771258 17610, 37.641596 55.770815 17350, 37.642386 55.770573 17350)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-2, 0)",
    >                               "color": "normal",
    >                               "length": 38,
    >                               "selection": "LINESTRING(37.642386 55.770573 17350, 37.642720 55.770474 17200, 37.642942 55.770406 17200)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, 1, -1, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 1, -4, -4, 0, 0, 0, 0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 755,
    >                               "selection": "LINESTRING(37.642942 55.770406 17200, 37.643525 55.770234 17100, 37.643708 55.770178 17140, 37.643975 55.770092 17100, 37.644348 55.769976 17070, 37.644647 55.769882 17070, 37.645657 55.769580 17100, 37.645818 55.769531 17090, 37.646121 55.769442 17120, 37.646389 55.769364 17130, 37.647223 55.769158 17160, 37.647789 55.769017 17200, 37.648564 55.768776 17500, 37.649337 55.768557 17550, 37.649691 55.768459 17600, 37.649817 55.768424 17490, 37.649886 55.768391 17420, 37.650113 55.768283 17440, 37.650280 55.768171 17460, 37.651022 55.767635 17500, 37.651497 55.767307 17470, 37.651966 55.766988 17420, 37.652654 55.766522 17330)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, -1)",
    >                               "color": "normal",
    >                               "length": 123,
    >                               "selection": "LINESTRING(37.652654 55.766522 17330, 37.653423 55.765990 17270, 37.653591 55.765874 17250, 37.653911 55.765652 17200)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 104,
    >                               "selection": "LINESTRING(37.653911 55.765652 17200, 37.654967 55.764923 17070)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0)",
    >                               "color": "normal",
    >                               "length": 93,
    >                               "selection": "LINESTRING(37.654967 55.764923 17070, 37.655597 55.764466 16990, 37.655881 55.764258 16960)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Новинский бульвар"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "6.2 км прямо",
    >                   "turn_angle": 0,
    >                   "turn_direction": "keep_left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Разворот на ул. Садовая-Черногрязская",
    >                   "icon": "turn_over_right_hand",
    >                   "id": "11702397643072093676",
    >                   "outcoming_path": {
    >                         "distance": 71,
    >                         "duration": 74,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(-1, 0, -1, -1, 0, -2, -1, 0, -1, -1)",
    >                               "color": "fast",
    >                               "length": 22,
    >                               "selection": "LINESTRING(37.655881 55.764258 16960, 37.655917 55.764246 16950, 37.655955 55.764239 16950, 37.655993 55.764237 16940, 37.656027 55.764240 16930, 37.656049 55.764245 16930, 37.656067 55.764253 16920, 37.656086 55.764271 16910, 37.656095 55.764288 16910, 37.656094 55.764310 16900, 37.656076 55.764339 16890)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "normal",
    >                               "length": 49,
    >                               "selection": "LINESTRING(37.656076 55.764339 16890, 37.655591 55.764691 16920)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Садовая-Черногрязская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "70 м прямо",
    >                   "turn_angle": -180,
    >                   "turn_direction": "uturn_left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо",
    >                   "icon": "crossroad_right",
    >                   "id": "9901290810764855006",
    >                   "outcoming_path": {
    >                         "distance": 71,
    >                         "duration": 44,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(1, -6)",
    >                               "color": "ignore",
    >                               "length": 21,
    >                               "selection": "LINESTRING(37.655591 55.764691 16920, 37.655782 55.764778 16950, 37.655867 55.764818 16820)",
    >                               "style": "living_zone"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(3)",
    >                               "color": "ignore",
    >                               "length": 12,
    >                               "selection": "LINESTRING(37.655867 55.764818 16820, 37.656014 55.764887 16940)",
    >                               "style": "archway"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(2, 0, -1, 1, 0)",
    >                               "color": "ignore",
    >                               "length": 38,
    >                               "selection": "LINESTRING(37.656014 55.764887 16940, 37.656064 55.764909 16960, 37.656228 55.764957 16970, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
    >                               "style": "living_zone"
    >                            }
    >                         ],
    >                         "names": []
    >                   },
    >                   "outcoming_path_comment": "70 м прямо",
    >                   "turn_angle": 89,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "finish",
    >                   "icon": "finish",
    >                   "id": "16377021944685554640",
    >                   "outcoming_path_comment": "Вы на месте!",
    >                   "type": "end"
    >                }
    >             ],
    >             "reliability": 1.0,
    >             "requested_filters": [
    >                "dirt_road",
    >                "toll_road",
    >                "ferry"
    >             ],
    >             "result_filters": [
    >                "dirt_road",
    >                "toll_road",
    >                "ferry"
    >             ],
    >             "route_id": "moscow-tr-back.m1/truckrouting/1772717048.560952",
    >             "total_distance": 9669,
    >             "total_duration": 2198,
    >             "type": "truckrouting",
    >             "ui_total_distance": {
    >                "unit": "км",
    >                "value": "9.7"
    >             },
    >             "ui_total_duration": "36 мин",
    >             "visited_pass_zone_ids": [
    >                3,
    >                4
    >             ],
    >             "waypoints": [
    >                {
    >                   "original_point": {
    >                         "lat": 55.77548691400483,
    >                         "lon": 37.58308675494588
    >                   },
    >                   "projected_point": {
    >                         "lat": 55.77548691400483,
    >                         "lon": 37.58308675494588
    >                   },
    >                   "transit": false
    >                },
    >                {
    >                   "original_point": {
    >                         "lat": 55.76508099601444,
    >                         "lon": 37.65655367382703
    >                   },
    >                   "projected_point": {
    >                         "lat": 55.76508099601444,
    >                         "lon": 37.65655367382703
    >                   },
    >                   "transit": false
    >                }
    >             ]
    >       },
    >       {
    >             "algorithm": "с учётом пробок",
    >             "altitudes_info": {
    >                "elevation_gain": 5470,
    >                "elevation_loss": 6210,
    >                "max_altitude": 17720,
    >                "max_road_angle": 9,
    >                "min_altitude": 14260
    >             },
    >             "are_truck_pass_zones_ignored": true,
    >             "begin_pedestrian_path": {
    >                "geometry": {
    >                   "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
    >                }
    >             },
    >             "end_pedestrian_path": {
    >                "geometry": {
    >                   "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
    >                }
    >             },
    >             "features": {
    >                "truck": "full"
    >             },
    >             "filter_road_types": [
    >                "highway"
    >             ],
    >             "id": "5297094841097611629",
    >             "maneuvers": [
    >                {
    >                   "comment": "start",
    >                   "icon": "start",
    >                   "id": "16004436306232190201",
    >                   "outcoming_path": {
    >                         "distance": 30,
    >                         "duration": 13,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "normal",
    >                               "length": 9,
    >                               "selection": "LINESTRING(37.583086 55.775486 17310, 37.583150 55.775405 17310)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 21,
    >                               "selection": "LINESTRING(37.583150 55.775405 17310, 37.583231 55.775307 17310, 37.583253 55.775281 17310, 37.583307 55.775231 17310)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "площадь Тверская Застава"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "30 м прямо",
    >                   "type": "begin"
    >                },
    >                {
    >                   "comment": "Поворот налево",
    >                   "icon": "crossroad_left",
    >                   "id": "606600101419425999",
    >                   "outcoming_path": {
    >                         "distance": 164,
    >                         "duration": 173,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 18,
    >                               "selection": "LINESTRING(37.583307 55.775231 17310, 37.583561 55.775318 17320)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1, 0, 0, 1, 0)",
    >                               "color": "slow-jams",
    >                               "length": 58,
    >                               "selection": "LINESTRING(37.583561 55.775318 17320, 37.583628 55.775341 17330, 37.583734 55.775385 17330, 37.583827 55.775434 17340, 37.584035 55.775570 17380, 37.584217 55.775689 17390)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 72,
    >                               "selection": "LINESTRING(37.584217 55.775689 17390, 37.584347 55.775775 17400, 37.584624 55.775956 17440, 37.584979 55.776188 17450)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0)",
    >                               "color": "fast",
    >                               "length": 16,
    >                               "selection": "LINESTRING(37.584979 55.776188 17450, 37.585058 55.776240 17450, 37.585154 55.776303 17450)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": []
    >                   },
    >                   "outcoming_path_comment": "150 м прямо",
    >                   "turn_angle": -92,
    >                   "turn_direction": "left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
    >                   "icon": "crossroad_right",
    >                   "id": "8490088667020584319",
    >                   "outcoming_path": {
    >                         "distance": 801,
    >                         "duration": 195,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 92,
    >                               "selection": "LINESTRING(37.585154 55.776303 17450, 37.585445 55.776157 17460, 37.585492 55.776131 17460, 37.585658 55.776039 17470, 37.586214 55.775714 17480)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 399,
    >                               "selection": "LINESTRING(37.586214 55.775714 17480, 37.588010 55.774663 17550, 37.588280 55.774505 17560, 37.590369 55.773281 17660, 37.590635 55.773126 17660)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0)",
    >                               "color": "normal",
    >                               "length": 152,
    >                               "selection": "LINESTRING(37.590635 55.773126 17660, 37.592026 55.772311 17720, 37.592333 55.772132 17710)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 158,
    >                               "selection": "LINESTRING(37.592333 55.772132 17710, 37.594081 55.771108 17700)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "1-я Тверская-Ямская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "800 м прямо",
    >                   "turn_angle": 91,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо на ул. Гашека",
    >                   "icon": "crossroad_right",
    >                   "id": "15272633436501825720",
    >                   "outcoming_path": {
    >                         "distance": 168,
    >                         "duration": 86,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(-1, -2, 0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 86,
    >                               "selection": "LINESTRING(37.594081 55.771108 17700, 37.593964 55.771045 17680, 37.593877 55.770999 17640, 37.593641 55.770872 17620, 37.593176 55.770623 17580, 37.593065 55.770563 17570)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-2)",
    >                               "color": "normal",
    >                               "length": 6,
    >                               "selection": "LINESTRING(37.593065 55.770563 17570, 37.592993 55.770525 17540)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, 1)",
    >                               "color": "fast",
    >                               "length": 76,
    >                               "selection": "LINESTRING(37.592993 55.770525 17540, 37.592199 55.770099 17400, 37.592101 55.770047 17420)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Гашека"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "150 м прямо",
    >                   "turn_angle": 90,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот налево на ул. 2-я Брестская",
    >                   "icon": "crossroad_left",
    >                   "id": "6393789147763173187",
    >                   "outcoming_path": {
    >                         "distance": 206,
    >                         "duration": 115,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 98,
    >                               "selection": "LINESTRING(37.592101 55.770047 17420, 37.592212 55.769983 17420, 37.592449 55.769843 17420, 37.592770 55.769654 17430, 37.593209 55.769397 17450)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 4, 0, 0, 1, -1)",
    >                               "color": "normal",
    >                               "length": 92,
    >                               "selection": "LINESTRING(37.593209 55.769397 17450, 37.593661 55.769131 17460, 37.593700 55.769108 17500, 37.593817 55.769040 17490, 37.593994 55.768937 17470, 37.594028 55.768916 17480, 37.594239 55.768793 17420)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1, 2)",
    >                               "color": "fast",
    >                               "length": 16,
    >                               "selection": "LINESTRING(37.594239 55.768793 17420, 37.594289 55.768763 17440, 37.594431 55.768680 17500)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "2-я Брестская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "200 м прямо",
    >                   "turn_angle": -90,
    >                   "turn_direction": "left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо на ул. Большая Садовая",
    >                   "icon": "crossroad_right",
    >                   "id": "13134458878040617569",
    >                   "outcoming_path": {
    >                         "distance": 5691,
    >                         "duration": 1024,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(-1, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 384,
    >                               "selection": "LINESTRING(37.594431 55.768680 17500, 37.594346 55.768628 17480, 37.593543 55.768059 17420, 37.593308 55.767862 17340, 37.592814 55.767453 17310, 37.592717 55.767386 17310, 37.592365 55.767140 17310, 37.591674 55.766659 17320, 37.591448 55.766501 17310, 37.591024 55.766200 17310, 37.590734 55.765995 17300, 37.590646 55.765932 17300)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 799,
    >                               "selection": "LINESTRING(37.590646 55.765932 17300, 37.590323 55.765704 17300, 37.590212 55.765625 17300, 37.589852 55.765370 17290, 37.589556 55.765142 17280, 37.589238 55.764885 17260, 37.588929 55.764616 17240, 37.588592 55.764313 17230, 37.588277 55.764015 17220, 37.588007 55.763744 17210, 37.587735 55.763438 17200, 37.587531 55.763196 17200, 37.587417 55.763061 17200, 37.587347 55.762978 17200, 37.586968 55.762487 17190, 37.586911 55.762414 17180, 37.586792 55.762252 17180, 37.586305 55.761590 17180, 37.586265 55.761535 17180, 37.585827 55.760940 17120, 37.585436 55.760408 17110, 37.585400 55.760360 17110, 37.585361 55.760297 17110, 37.585229 55.760091 17110, 37.584994 55.759724 17090, 37.584986 55.759712 17090, 37.584873 55.759517 17060)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1, 0, -3)",
    >                               "color": "normal",
    >                               "length": 36,
    >                               "selection": "LINESTRING(37.584873 55.759517 17060, 37.584848 55.759474 17070, 37.584719 55.759224 17080, 37.584702 55.759192 17050)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 1)",
    >                               "color": "normal",
    >                               "length": 41,
    >                               "selection": "LINESTRING(37.584702 55.759192 17050, 37.584583 55.758920 17050, 37.584552 55.758831 17080)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, -1, 0, -1, -1, 0)",
    >                               "color": "normal",
    >                               "length": 244,
    >                               "selection": "LINESTRING(37.584552 55.758831 17080, 37.584540 55.758798 17080, 37.584481 55.758631 17060, 37.584447 55.758512 17050, 37.584395 55.758321 17030, 37.584344 55.758079 16980, 37.584186 55.757315 16960, 37.584176 55.757269 16940, 37.584125 55.757023 16880, 37.584043 55.756629 16940)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 410,
    >                               "selection": "LINESTRING(37.584043 55.756629, 37.583822 55.755538, 37.583697 55.754923, 37.583668 55.754754, 37.583378 55.753109, 37.583351 55.752953)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 102,
    >                               "selection": "LINESTRING(37.583351 55.752953, 37.583190 55.752040)",
    >                               "style": "tunnel"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 310,
    >                               "selection": "LINESTRING(37.583190 55.752040, 37.582935 55.750703, 37.582862 55.750274, 37.582690 55.749260)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 1, 0, 0, 0, 0, 0, 2, 9, 0, 0, 0, 1, 0, 1, 1, 0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 423,
    >                               "selection": "LINESTRING(37.582690 55.749260 15840, 37.582649 55.748991 15880, 37.582642 55.748942 15890, 37.582622 55.748800 15890, 37.582594 55.748606 15910, 37.582550 55.748275 15890, 37.582542 55.748214 15900, 37.582511 55.747985 15910, 37.582505 55.747941 15940, 37.582504 55.747935 15960, 37.582466 55.747596 15950, 37.582424 55.747235 16010, 37.582416 55.747159 16020, 37.582404 55.747011 16050, 37.582412 55.746834 16060, 37.582431 55.746766 16090, 37.582452 55.746691 16110, 37.582506 55.746541 16130, 37.582703 55.746087 16200, 37.582831 55.745789 16210, 37.582982 55.745441 16200)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, -1)",
    >                               "color": "slow",
    >                               "length": 173,
    >                               "selection": "LINESTRING(37.582982 55.745441 16200, 37.583071 55.745234 16220, 37.583448 55.744362 16180, 37.583638 55.743918 16100)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-2)",
    >                               "color": "normal",
    >                               "length": 5,
    >                               "selection": "LINESTRING(37.583638 55.743918 16100, 37.583658 55.743874 16070)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, -1, 0, 0, 0, -1, -1, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 684,
    >                               "selection": "LINESTRING(37.583658 55.743874 16070, 37.583836 55.743413 16020, 37.584755 55.740962 15880, 37.584899 55.740612 15880, 37.584974 55.740442 15880, 37.584983 55.740421 15870, 37.585059 55.740260 15870, 37.585233 55.739936 15850, 37.585321 55.739771 15850, 37.585509 55.739421 15770, 37.585625 55.739204 15690, 37.585727 55.739026 15670, 37.585785 55.738935 15660, 37.585831 55.738862 15650, 37.585935 55.738740 15620, 37.585958 55.738712 15620, 37.586098 55.738602 15620, 37.586172 55.738556 15620, 37.586302 55.738476 15620, 37.586405 55.738420 15610, 37.586468 55.738385 15610, 37.586668 55.738287 15610, 37.586909 55.738185 15610, 37.587069 55.738121 15600)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0, -1, 3, 0, 0, 0, -1, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 648,
    >                               "selection": "LINESTRING(37.587069 55.738121 15600, 37.588335 55.737617 15570, 37.589157 55.737290 15520, 37.589396 55.737195 15510, 37.589816 55.737029 15520, 37.589948 55.736973 15530, 37.592338 55.736114 15230, 37.592369 55.736103 15250, 37.593290 55.735782 15210, 37.593451 55.735726 15200, 37.593509 55.735705 15200, 37.594339 55.735426 14920, 37.594543 55.735361 14920, 37.594568 55.735353 14920, 37.595795 55.734960 14920)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0, 0)",
    >                               "color": "slow",
    >                               "length": 573,
    >                               "selection": "LINESTRING(37.595795 55.734960 14920, 37.597160 55.734524 14870, 37.597617 55.734377 14860, 37.599113 55.733898 14820, 37.600723 55.733383 14760, 37.600872 55.733335 14760, 37.603754 55.732413 14470)",
    >                               "style": "bridge"
    >                            },
    >                            {
    >                               "color": "slow",
    >                               "length": 542,
    >                               "selection": "LINESTRING(37.603754 55.732413, 37.603945 55.732352, 37.604248 55.732255, 37.604513 55.732170, 37.605023 55.732006, 37.605492 55.731856, 37.605757 55.731771, 37.606070 55.731671, 37.606790 55.731441, 37.607310 55.731274, 37.608387 55.730929, 37.610132 55.730370, 37.610566 55.730256, 37.610913 55.730168, 37.611402 55.730044)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 203,
    >                               "selection": "LINESTRING(37.611402 55.730044, 37.611871 55.729947, 37.612422 55.729834, 37.612955 55.729759, 37.613472 55.729709, 37.614037 55.729666, 37.614539 55.729642)",
    >                               "style": "tunnel"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 114,
    >                               "selection": "LINESTRING(37.614539 55.729642, 37.614932 55.729631, 37.615526 55.729625, 37.616091 55.729630, 37.616365 55.729634)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Большая Садовая"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "5.7 км прямо",
    >                   "turn_angle": 83,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Держитесь правее на ул. Коровий Вал",
    >                   "icon": "crossroad_keep_right",
    >                   "id": "1973328342217469474",
    >                   "outcoming_path": {
    >                         "distance": 193,
    >                         "duration": 57,
    >                         "geometry": [
    >                            {
    >                               "color": "fast",
    >                               "length": 17,
    >                               "selection": "LINESTRING(37.616365 55.729634, 37.616454 55.729627, 37.616523 55.729614, 37.616598 55.729585, 37.616618 55.729576)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, -1, 0, -1, 0, 1, -2, 1, 1, 1)",
    >                               "color": "slow",
    >                               "length": 86,
    >                               "selection": "LINESTRING(37.616618 55.729576 15310, 37.616685 55.729544 15290, 37.616755 55.729499 15270, 37.616956 55.729364 15280, 37.617012 55.729327 15270, 37.617060 55.729301 15270, 37.617175 55.729238 15300, 37.617229 55.729215 15270, 37.617261 55.729201 15280, 37.617386 55.729156 15320, 37.617699 55.729094 15410)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 90,
    >                               "selection": "LINESTRING(37.617699 55.729094 15410, 37.618052 55.729115 15400, 37.618435 55.729139 15430, 37.618821 55.729163 15420, 37.619139 55.729182 15420)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Коровий Вал"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "200 м прямо",
    >                   "turn_angle": 23,
    >                   "turn_direction": "keep_right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Держитесь левее на ул. Крымский Вал",
    >                   "icon": "crossroad_keep_left",
    >                   "id": "3976783138564868776",
    >                   "outcoming_path": {
    >                         "distance": 2328,
    >                         "duration": 508,
    >                         "geometry": [
    >                            {
    >                               "color": "slow",
    >                               "length": 272,
    >                               "selection": "LINESTRING(37.619139 55.729182, 37.619310 55.729235, 37.619426 55.729268, 37.619580 55.729333, 37.619660 55.729382, 37.619695 55.729414, 37.619729 55.729445, 37.619812 55.729519, 37.619894 55.729570, 37.619989 55.729615, 37.620101 55.729647, 37.620322 55.729687, 37.623153 55.729726)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "slow",
    >                               "length": 186,
    >                               "selection": "LINESTRING(37.623153 55.729726, 37.623635 55.729736, 37.624086 55.729748, 37.624611 55.729767, 37.625130 55.729794, 37.625631 55.729825, 37.626116 55.729869)",
    >                               "style": "tunnel"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 161,
    >                               "selection": "LINESTRING(37.626116 55.729869, 37.628643 55.730142)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "slow",
    >                               "length": 123,
    >                               "selection": "LINESTRING(37.628643 55.730142, 37.630578 55.730351)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, -1, 0, 0, -1, 0, 0, -2, 1, 0, 0, 0, 0, -2, -1, 0, 0, 0, -1, -1, 0, 0)",
    >                               "color": "normal",
    >                               "length": 633,
    >                               "selection": "LINESTRING(37.630578 55.730351 14910, 37.631492 55.730450 14890, 37.633208 55.730635 14790, 37.633927 55.730713 14740, 37.634070 55.730728 14720, 37.634816 55.730799 14670, 37.635597 55.730876 14600, 37.635976 55.730914 14550, 37.636256 55.730945 14550, 37.636723 55.730997 14570, 37.637016 55.731052 14470, 37.637097 55.731069 14480, 37.637354 55.731134 14480, 37.637670 55.731218 14470, 37.637912 55.731284 14470, 37.638163 55.731361 14460, 37.638304 55.731410 14400, 37.638529 55.731488 14370, 37.638592 55.731515 14370, 37.638799 55.731601 14370, 37.638996 55.731697 14350, 37.639193 55.731802 14310, 37.639393 55.731913 14280, 37.639745 55.732134 14270, 37.639929 55.732250 14280)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, 0, 0, 0, 0)",
    >                               "color": "slow-jams",
    >                               "length": 147,
    >                               "selection": "LINESTRING(37.639929 55.732250 14280, 37.640032 55.732312 14260, 37.640235 55.732435 14270, 37.641072 55.732941 14360, 37.641218 55.733025 14360, 37.641561 55.733217 14360)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0)",
    >                               "color": "fast",
    >                               "length": 77,
    >                               "selection": "LINESTRING(37.641561 55.733217 14360, 37.642330 55.733640 14380, 37.642444 55.733704 14390)",
    >                               "style": "bridge"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 138,
    >                               "selection": "LINESTRING(37.642444 55.733704, 37.642894 55.733944, 37.643430 55.734229, 37.643845 55.734449, 37.644034 55.734579)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 478,
    >                               "selection": "LINESTRING(37.644034 55.734579, 37.645589 55.735650, 37.647026 55.736642, 37.648863 55.737908)",
    >                               "style": "bridge"
    >                            },
    >                            {
    >                               "color": "normal",
    >                               "length": 113,
    >                               "selection": "LINESTRING(37.648863 55.737908, 37.649803 55.738554, 37.650012 55.738698)",
    >                               "style": "bridge"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Крымский Вал"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "2.3 км прямо",
    >                   "turn_angle": -25,
    >                   "turn_direction": "keep_left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Держитесь левее на ул. Нижняя Краснохолмская",
    >                   "icon": "crossroad_keep_left",
    >                   "id": "2024132749423574879",
    >                   "outcoming_path": {
    >                         "distance": 2786,
    >                         "duration": 380,
    >                         "geometry": [
    >                            {
    >                               "color": "fast",
    >                               "length": 212,
    >                               "selection": "LINESTRING(37.650012 55.738698, 37.650378 55.738951, 37.650907 55.739316, 37.652159 55.740178)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 321,
    >                               "selection": "LINESTRING(37.652159 55.740178, 37.652727 55.740543, 37.653191 55.740889, 37.653580 55.741214, 37.653922 55.741543, 37.654206 55.741876, 37.654503 55.742282, 37.654715 55.742656)",
    >                               "style": "tunnel"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 187,
    >                               "selection": "LINESTRING(37.654715 55.742656, 37.654962 55.743244, 37.655088 55.743664, 37.655122 55.743776, 37.655229 55.744322)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "slow-jams",
    >                               "length": 125,
    >                               "selection": "LINESTRING(37.655229 55.744322, 37.655236 55.744357, 37.655385 55.745443)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "color": "fast",
    >                               "length": 225,
    >                               "selection": "LINESTRING(37.655385 55.745443, 37.655661 55.747466)",
    >                               "style": "bridge"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, -1, 4, 0, 7, -7)",
    >                               "color": "normal",
    >                               "length": 266,
    >                               "selection": "LINESTRING(37.655661 55.747466 14880, 37.655787 55.748389 14910, 37.655859 55.748912 14900, 37.655882 55.749084 14830, 37.655890 55.749148 14920, 37.655916 55.749428 14920, 37.655928 55.749578 15310, 37.655954 55.749874 14640)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, 2, 0)",
    >                               "color": "normal",
    >                               "length": 73,
    >                               "selection": "LINESTRING(37.655954 55.749874 14640, 37.655958 55.749916 14630, 37.656003 55.750343 14940, 37.656020 55.750534 14940)",
    >                               "style": "bridge"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 2, 2, 3, 2, 2, 2, 2, 0, 1, 1, -1, 1)",
    >                               "color": "normal",
    >                               "length": 518,
    >                               "selection": "LINESTRING(37.656020 55.750534 14940, 37.656044 55.750786 14950, 37.656066 55.751029 15110, 37.656143 55.751841 15550, 37.656172 55.752149 15840, 37.656191 55.752283 15910, 37.656227 55.752446 16000, 37.656264 55.752566 16080, 37.656357 55.752792 16240, 37.656503 55.753147 16270, 37.657051 55.754483 16580, 37.657073 55.754537 16600, 37.657178 55.754790 16550, 37.657298 55.755135 16640)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, -1, 0)",
    >                               "color": "normal",
    >                               "length": 61,
    >                               "selection": "LINESTRING(37.657298 55.755135 16640, 37.657338 55.755250 16650, 37.657407 55.755446 16600, 37.657476 55.755675 16560)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "fast",
    >                               "length": 31,
    >                               "selection": "LINESTRING(37.657476 55.755675 16560, 37.657556 55.755950 16550)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 268,
    >                               "selection": "LINESTRING(37.657556 55.755950 16550, 37.657630 55.756237 16590, 37.657665 55.756405 16590, 37.657732 55.756732 16610, 37.657794 55.757123 16640, 37.657807 55.757199 16640, 37.657846 55.757608 16610, 37.657850 55.757653 16610, 37.657858 55.757946 16590, 37.657860 55.758086 16580, 37.657857 55.758364 16580)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1)",
    >                               "color": "normal",
    >                               "length": 11,
    >                               "selection": "LINESTRING(37.657857 55.758364 16580, 37.657856 55.758469 16540)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "normal",
    >                               "length": 31,
    >                               "selection": "LINESTRING(37.657856 55.758469 16540, 37.657852 55.758756 16580)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "slow",
    >                               "length": 16,
    >                               "selection": "LINESTRING(37.657852 55.758756 16580, 37.657850 55.758906 16580)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 181,
    >                               "selection": "LINESTRING(37.657850 55.758906 16580, 37.657844 55.759340 16560, 37.657844 55.759350 16560, 37.657761 55.760218 16540, 37.657743 55.760402 16510, 37.657728 55.760547 16500)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(-1, -1)",
    >                               "color": "fast",
    >                               "length": 56,
    >                               "selection": "LINESTRING(37.657728 55.760547 16500, 37.657685 55.761006 16410, 37.657677 55.761053 16400)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(2)",
    >                               "color": "normal",
    >                               "length": 12,
    >                               "selection": "LINESTRING(37.657677 55.761053 16400, 37.657658 55.761167 16460)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0)",
    >                               "color": "normal",
    >                               "length": 29,
    >                               "selection": "LINESTRING(37.657658 55.761167 16460, 37.657615 55.761429 16460)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0)",
    >                               "color": "fast",
    >                               "length": 153,
    >                               "selection": "LINESTRING(37.657615 55.761429 16460, 37.657587 55.761595 16480, 37.657416 55.762042 16530, 37.657132 55.762782 16630)",
    >                               "style": "normal"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(1)",
    >                               "color": "fast",
    >                               "length": 10,
    >                               "selection": "LINESTRING(37.657132 55.762782 16630, 37.657088 55.762869 16650)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Нижняя Краснохолмская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "2.8 км прямо",
    >                   "turn_angle": 0,
    >                   "turn_direction": "keep_left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Плавный поворот налево на ул. Садовая-Черногрязская",
    >                   "icon": "crossroad_slightly_left",
    >                   "id": "3606881644382325616",
    >                   "outcoming_path": {
    >                         "distance": 223,
    >                         "duration": 56,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(0, 0, 0, 1, 0, 0, 1, 1, 1, 0, 0, 0)",
    >                               "color": "normal",
    >                               "length": 223,
    >                               "selection": "LINESTRING(37.657088 55.762869 16650, 37.656935 55.763169 16690, 37.656820 55.763397 16710, 37.656715 55.763603 16740, 37.656690 55.763648 16750, 37.656650 55.763718 16760, 37.656578 55.763834 16770, 37.656561 55.763862 16780, 37.656513 55.763937 16820, 37.656416 55.764092 16860, 37.656235 55.764223 16880, 37.656076 55.764339 16890, 37.655591 55.764691 16920)",
    >                               "style": "normal"
    >                            }
    >                         ],
    >                         "names": [
    >                            "Садовая-Черногрязская"
    >                         ]
    >                   },
    >                   "outcoming_path_comment": "200 м прямо",
    >                   "turn_angle": -22,
    >                   "turn_direction": "slightly_left",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "Поворот направо",
    >                   "icon": "crossroad_right",
    >                   "id": "1080276818393541784",
    >                   "outcoming_path": {
    >                         "distance": 71,
    >                         "duration": 46,
    >                         "geometry": [
    >                            {
    >                               "angles": "LINESTRING(1, -6)",
    >                               "color": "ignore",
    >                               "length": 21,
    >                               "selection": "LINESTRING(37.655591 55.764691 16920, 37.655782 55.764778 16950, 37.655867 55.764818 16820)",
    >                               "style": "living_zone"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(3)",
    >                               "color": "ignore",
    >                               "length": 12,
    >                               "selection": "LINESTRING(37.655867 55.764818 16820, 37.656014 55.764887 16940)",
    >                               "style": "archway"
    >                            },
    >                            {
    >                               "angles": "LINESTRING(2, 0, -1, 1, 0)",
    >                               "color": "ignore",
    >                               "length": 38,
    >                               "selection": "LINESTRING(37.656014 55.764887 16940, 37.656064 55.764909 16960, 37.656228 55.764957 16970, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
    >                               "style": "living_zone"
    >                            }
    >                         ],
    >                         "names": []
    >                   },
    >                   "outcoming_path_comment": "70 м прямо",
    >                   "turn_angle": 89,
    >                   "turn_direction": "right",
    >                   "type": "crossroad"
    >                },
    >                {
    >                   "comment": "finish",
    >                   "icon": "finish",
    >                   "id": "16377021944685554640",
    >                   "outcoming_path_comment": "Вы на месте!",
    >                   "type": "end"
    >                }
    >             ],
    >             "reliability": 1.0,
    >             "requested_filters": [
    >                "dirt_road",
    >                "toll_road",
    >                "ferry"
    >             ],
    >             "result_filters": [
    >                "dirt_road",
    >                "toll_road",
    >                "ferry"
    >             ],
    >             "route_id": "moscow-tr-back.m1/truckrouting/1772717048.566686",
    >             "total_distance": 12661,
    >             "total_duration": 2654,
    >             "type": "truckrouting",
    >             "ui_total_distance": {
    >                "unit": "км",
    >                "value": "13"
    >             },
    >             "ui_total_duration": "44 мин",
    >             "visited_pass_zone_ids": [
    >                3,
    >                4
    >             ],
    >             "waypoints": [
    >                {
    >                   "original_point": {
    >                         "lat": 55.77548691400483,
    >                         "lon": 37.58308675494588
    >                   },
    >                   "projected_point": {
    >                         "lat": 55.77548691400483,
    >                         "lon": 37.58308675494588
    >                   },
    >                   "transit": false
    >                },
    >                {
    >                   "original_point": {
    >                         "lat": 55.76508099601444,
    >                         "lon": 37.65655367382703
    >                   },
    >                   "projected_point": {
    >                         "lat": 55.76508099601444,
    >                         "lon": 37.65655367382703
    >                   },
    >                   "transit": false
    >                }
    >             ]
    >       }
    >    ],
    >    "status": "OK",
    >    "type": "result"
    > }
    > ```
    

### Не нужен пропуск

Чтобы построить маршрут на грузовом транспорте, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную.
    
-   `transport: truck` — способ передвижения: на грузовом транспорте.
    
-   `filters` — исключение определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги;
    -   `toll_road` — платные дороги;
    -   `ferry` — переправы.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    
-   `need_altitudes: true` — информация о высотах на маршруте.
    
-   `params` — дополнительные параметры:
    
    -   `truck` — параметры грузового транспорта:
        
        -   `max_perm_mass` — максимальная разрешённая масса (в тоннах);
        -   `mass` — фактическая масса (в тоннах);
        -   `axle_load` — нагрузка на ось (в тоннах);
        -   `height` — высота (в метрах);
        -   `width` — ширина (в метрах);
        -   `length` — длина (в метрах);
        -   `dangerous_cargo` — опасный груз;
        -   `explosive_cargo` — взрывчатый груз.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "stop",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "stop",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "truck",
    "filters": [
        "dirt_road",
        "toll_road",
        "ferry"
    ],
    "output": "detailed",
    "locale": "ru",
    "need_altitudes": true,
    "params": {
        "truck": {
            "max_perm_mass": 5,
            "mass": 4,
            "axle_load": 1.5,
            "height": 2.57,
            "width": 2.5,
            "length": 5.44,
            "dangerous_cargo": true,
            "explosive_cargo": true
        }
    }
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "toll_road",
>             "ferry"
>         ],
>         "locale": "ru",
>         "need_altitudes": true,
>         "output": "detailed",
>         "params": {
>             "truck": {
>                 "axle_load": 1.5,
>                 "dangerous_cargo": true,
>                 "explosive_cargo": true,
>                 "height": 2.57,
>                 "length": 5.44,
>                 "mass": 4,
>                 "max_perm_mass": 5,
>                 "width": 2.5
>             }
>         },
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "stop"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "stop"
>             }
>         ],
>         "transport": "truck"
>     },
>     "result": [
>         {
>             "algorithm": "с учётом пробок",
>             "altitudes_info": {
>                 "elevation_gain": 3910,
>                 "elevation_loss": 4330,
>                 "max_altitude": 17770,
>                 "max_road_angle": 4,
>                 "min_altitude": 16180
>             },
>             "are_truck_pass_zones_ignored": true,
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "features": {
>                 "truck": "full"
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "15813856057797894308",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "16305849839353711701",
>                     "outcoming_path": {
>                         "distance": 30,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0)",
>                                 "color": "slow-jams",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.583086 55.775486 17310, 37.583150 55.775405 17310, 37.583231 55.775307 17310, 37.583253 55.775281 17310, 37.583307 55.775231 17310)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "8592553828964112062",
>                     "outcoming_path": {
>                         "distance": 164,
>                         "duration": 114,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "fast",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.583307 55.775231 17310, 37.583561 55.775318 17320)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, 1, 0)",
>                                 "color": "slow-jams",
>                                 "length": 58,
>                                 "selection": "LINESTRING(37.583561 55.775318 17320, 37.583628 55.775341 17330, 37.583734 55.775385 17330, 37.583827 55.775434 17340, 37.584035 55.775570 17380, 37.584217 55.775689 17390)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0)",
>                                 "color": "slow-jams",
>                                 "length": 88,
>                                 "selection": "LINESTRING(37.584217 55.775689 17390, 37.584347 55.775775 17400, 37.584624 55.775956 17440, 37.584979 55.776188 17450, 37.585058 55.776240 17450, 37.585154 55.776303 17450)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -92,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "7833027893115066048",
>                     "outcoming_path": {
>                         "distance": 801,
>                         "duration": 175,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 616,
>                                 "selection": "LINESTRING(37.585154 55.776303 17450, 37.585445 55.776157 17460, 37.585492 55.776131 17460, 37.585658 55.776039 17470, 37.586214 55.775714 17480, 37.588010 55.774663 17550, 37.588280 55.774505 17560, 37.590369 55.773281 17660, 37.590635 55.773126 17660, 37.592026 55.772311 17720)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "slow",
>                                 "length": 27,
>                                 "selection": "LINESTRING(37.592026 55.772311 17720, 37.592333 55.772132 17710)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "normal",
>                                 "length": 158,
>                                 "selection": "LINESTRING(37.592333 55.772132 17710, 37.594081 55.771108 17700)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "1-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "800 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Гашека",
>                     "icon": "crossroad_right",
>                     "id": "10754322788102990459",
>                     "outcoming_path": {
>                         "distance": 168,
>                         "duration": 98,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -2, 0)",
>                                 "color": "fast",
>                                 "length": 37,
>                                 "selection": "LINESTRING(37.594081 55.771108 17700, 37.593964 55.771045 17680, 37.593877 55.770999 17640, 37.593641 55.770872 17620)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "normal",
>                                 "length": 40,
>                                 "selection": "LINESTRING(37.593641 55.770872 17620, 37.593176 55.770623 17580)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -2)",
>                                 "color": "slow",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.593176 55.770623 17580, 37.593065 55.770563 17570, 37.592993 55.770525 17540)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 1)",
>                                 "color": "fast",
>                                 "length": 76,
>                                 "selection": "LINESTRING(37.592993 55.770525 17540, 37.592199 55.770099 17400, 37.592101 55.770047 17420)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Гашека"
>                         ]
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. 2-я Брестская",
>                     "icon": "crossroad_left",
>                     "id": "903268489226632479",
>                     "outcoming_path": {
>                         "distance": 206,
>                         "duration": 103,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 4, 0, 0, 1, -1)",
>                                 "color": "normal",
>                                 "length": 190,
>                                 "selection": "LINESTRING(37.592101 55.770047 17420, 37.592212 55.769983 17420, 37.592449 55.769843 17420, 37.592770 55.769654 17430, 37.593209 55.769397 17450, 37.593661 55.769131 17460, 37.593700 55.769108 17500, 37.593817 55.769040 17490, 37.593994 55.768937 17470, 37.594028 55.768916 17480, 37.594239 55.768793 17420)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 2)",
>                                 "color": "fast",
>                                 "length": 16,
>                                 "selection": "LINESTRING(37.594239 55.768793 17420, 37.594289 55.768763 17440, 37.594431 55.768680 17500)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "2-я Брестская"
>                         ]
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Большая Садовая",
>                     "icon": "crossroad_right",
>                     "id": "15390092838856097931",
>                     "outcoming_path": {
>                         "distance": 1626,
>                         "duration": 309,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 427,
>                                 "selection": "LINESTRING(37.594431 55.768680 17500, 37.594346 55.768628 17480, 37.593543 55.768059 17420, 37.593308 55.767862 17340, 37.592814 55.767453 17310, 37.592717 55.767386 17310, 37.592365 55.767140 17310, 37.591674 55.766659 17320, 37.591448 55.766501 17310, 37.591024 55.766200 17310, 37.590734 55.765995 17300, 37.590646 55.765932 17300, 37.590323 55.765704 17300, 37.590212 55.765625 17300)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 517,
>                                 "selection": "LINESTRING(37.590212 55.765625 17300, 37.589852 55.765370 17290, 37.589556 55.765142 17280, 37.589238 55.764885 17260, 37.588929 55.764616 17240, 37.588592 55.764313 17230, 37.588277 55.764015 17220, 37.588007 55.763744 17210, 37.587735 55.763438 17200, 37.587531 55.763196 17200, 37.587417 55.763061 17200, 37.587347 55.762978 17200, 37.586968 55.762487 17190, 37.586911 55.762414 17180, 37.586792 55.762252 17180, 37.586305 55.761590 17180, 37.586265 55.761535 17180)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 1, 0, -3)",
>                                 "color": "normal",
>                                 "length": 275,
>                                 "selection": "LINESTRING(37.586265 55.761535 17180, 37.585827 55.760940 17120, 37.585436 55.760408 17110, 37.585400 55.760360 17110, 37.585361 55.760297 17110, 37.585229 55.760091 17110, 37.584994 55.759724 17090, 37.584986 55.759712 17090, 37.584873 55.759517 17060, 37.584848 55.759474 17070, 37.584719 55.759224 17080, 37.584702 55.759192 17050)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1)",
>                                 "color": "normal",
>                                 "length": 41,
>                                 "selection": "LINESTRING(37.584702 55.759192 17050, 37.584583 55.758920 17050, 37.584552 55.758831 17080)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, -1, 0, -1, -1, 0)",
>                                 "color": "normal",
>                                 "length": 244,
>                                 "selection": "LINESTRING(37.584552 55.758831 17080, 37.584540 55.758798 17080, 37.584481 55.758631 17060, 37.584447 55.758512 17050, 37.584395 55.758321 17030, 37.584344 55.758079 16970, 37.584186 55.757315 16960, 37.584176 55.757269 16940, 37.584125 55.757023 16880, 37.584043 55.756629 16940)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "fast",
>                                 "length": 122,
>                                 "selection": "LINESTRING(37.584043 55.756629 16940, 37.583822 55.755538 16820)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Большая Садовая"
>                         ]
>                     },
>                     "outcoming_path_comment": "1.6 км прямо",
>                     "turn_angle": 83,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь правее на ул. Новинский бульвар",
>                     "icon": "crossroad_keep_right",
>                     "id": "2738965390322182681",
>                     "outcoming_path": {
>                         "distance": 287,
>                         "duration": 40,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-2, 0, 0, 0, 0, 0, -3, 0, -1)",
>                                 "color": "normal",
>                                 "length": 244,
>                                 "selection": "LINESTRING(37.583822 55.755538 16820, 37.583700 55.755320 16700, 37.583677 55.755270 16700, 37.583651 55.755185 16690, 37.583580 55.754874 16680, 37.583460 55.754497 16620, 37.583368 55.754261 16590, 37.583347 55.754147 16480, 37.583324 55.754018 16490, 37.583209 55.753360 16290)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "color": "fast",
>                                 "length": 43,
>                                 "selection": "LINESTRING(37.583209 55.753360 16290, 37.583139 55.752970 16220)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новинский бульвар"
>                         ]
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 10,
>                     "turn_direction": "keep_right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Новинский бульвар",
>                     "icon": "turn_over_right_hand",
>                     "id": "716569224162170662",
>                     "outcoming_path": {
>                         "distance": 91,
>                         "duration": 77,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(2, 0, 0, 1, 1, -1, -1, 0, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 91,
>                                 "selection": "LINESTRING(37.583139 55.752970 16220, 37.583154 55.752938 16240, 37.583184 55.752911 16240, 37.583221 55.752892 16240, 37.583281 55.752879 16250, 37.583339 55.752872 16260, 37.583584 55.752866 16190, 37.583623 55.752870 16180, 37.583655 55.752880 16180, 37.583683 55.752898 16180, 37.583702 55.752933 16180, 37.583775 55.753348 16220)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новинский бульвар"
>                         ]
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь левее на ул. Новинский бульвар",
>                     "icon": "crossroad_keep_left",
>                     "id": "3445508900030699216",
>                     "outcoming_path": {
>                         "distance": 6154,
>                         "duration": 1038,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "fast",
>                                 "length": 141,
>                                 "selection": "LINESTRING(37.583775 55.753348 16220, 37.584019 55.754613 16280)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1, 1, 1)",
>                                 "color": "slow",
>                                 "length": 74,
>                                 "selection": "LINESTRING(37.584019 55.754613 16280, 37.584049 55.754877 16320, 37.584040 55.754980 16340, 37.584014 55.755103 16370, 37.583987 55.755277 16440)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 3, -1, 0, 1, 0, 0)",
>                                 "color": "normal",
>                                 "length": 402,
>                                 "selection": "LINESTRING(37.583987 55.755277 16440, 37.583989 55.755285 16440, 37.584368 55.757099 16680, 37.584373 55.757134 16720, 37.584393 55.757231 16690, 37.584599 55.758224 16720, 37.584616 55.758305 16760, 37.584701 55.758610 16790, 37.584799 55.758885 16790)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 1312,
>                                 "selection": "LINESTRING(37.584799 55.758885, 37.584902 55.759123, 37.584918 55.759161, 37.584980 55.759280, 37.585062 55.759437, 37.585108 55.759517, 37.585197 55.759670, 37.585321 55.759863, 37.585480 55.760112, 37.585610 55.760316, 37.585641 55.760359, 37.585860 55.760655, 37.586396 55.761385, 37.586592 55.761651, 37.586717 55.761822, 37.586860 55.762016, 37.587004 55.762212, 37.587116 55.762364, 37.587445 55.762789, 37.587551 55.762927, 37.587782 55.763201, 37.587849 55.763280, 37.587936 55.763384, 37.588134 55.763606, 37.588203 55.763684, 37.588416 55.763898, 37.588471 55.763953, 37.588784 55.764248, 37.588984 55.764428, 37.589118 55.764549, 37.589422 55.764814, 37.589738 55.765068, 37.590030 55.765294, 37.590045 55.765304, 37.590722 55.765784, 37.590908 55.765916, 37.591349 55.766228, 37.591622 55.766422, 37.591802 55.766547, 37.591951 55.766651, 37.592175 55.766807, 37.592529 55.767054, 37.592988 55.767375, 37.593622 55.767817, 37.594008 55.768087, 37.594339 55.768318, 37.594632 55.768511, 37.594932 55.768694, 37.595214 55.768858, 37.595486 55.769004)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 196,
>                                 "selection": "LINESTRING(37.595486 55.769004, 37.596007 55.769269, 37.596454 55.769495, 37.596797 55.769669, 37.597193 55.769869, 37.597838 55.770195)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 259,
>                                 "selection": "LINESTRING(37.597838 55.770195, 37.598115 55.770332, 37.598389 55.770458, 37.598674 55.770579, 37.599125 55.770758, 37.599606 55.770937, 37.599820 55.771001, 37.600450 55.771189, 37.600775 55.771293, 37.601329 55.771460)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 1037,
>                                 "selection": "LINESTRING(37.601329 55.771460, 37.602336 55.771763, 37.602421 55.771789, 37.602861 55.771922, 37.603929 55.772247, 37.604227 55.772338, 37.604516 55.772426, 37.605210 55.772564, 37.605213 55.772565, 37.605268 55.772575, 37.605728 55.772651, 37.605822 55.772664, 37.607062 55.772839, 37.607333 55.772877, 37.607382 55.772884, 37.608251 55.772986, 37.608986 55.773080, 37.609121 55.773096, 37.609234 55.773109, 37.610156 55.773194, 37.610728 55.773247, 37.611026 55.773277, 37.611498 55.773310, 37.612248 55.773363, 37.612442 55.773370, 37.613457 55.773408, 37.615054 55.773470, 37.617345 55.773557)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 370,
>                                 "selection": "LINESTRING(37.617345 55.773557, 37.619000 55.773621, 37.619209 55.773628, 37.621035 55.773684, 37.621922 55.773690, 37.623161 55.773671, 37.623250 55.773668)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 547,
>                                 "selection": "LINESTRING(37.623250 55.773668, 37.624510 55.773622, 37.625672 55.773548, 37.625906 55.773531, 37.626549 55.773483, 37.627213 55.773398, 37.627407 55.773378, 37.627898 55.773317, 37.628220 55.773274, 37.629057 55.773153, 37.630300 55.772978, 37.630537 55.772946, 37.631810 55.772768, 37.631859 55.772761)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "slow",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.631859 55.772761 17710, 37.632302 55.772699 17710)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0)",
>                                 "color": "normal",
>                                 "length": 675,
>                                 "selection": "LINESTRING(37.632302 55.772699 17710, 37.632528 55.772668 17720, 37.633038 55.772597 17720, 37.633286 55.772569 17720, 37.633809 55.772511 17720, 37.635934 55.772276 17720, 37.636482 55.772197 17730, 37.636863 55.772130 17760, 37.637246 55.772053 17750, 37.637383 55.772024 17750, 37.637746 55.771946 17740, 37.638398 55.771787 17710, 37.638671 55.771709 17700, 37.639223 55.771539 17670, 37.639458 55.771467 17650, 37.640138 55.771258 17610, 37.641596 55.770815 17350, 37.642386 55.770573 17350)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-2, 0, -1, 1, -1, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "fast",
>                                 "length": 376,
>                                 "selection": "LINESTRING(37.642386 55.770573 17350, 37.642720 55.770474 17200, 37.642942 55.770406 17200, 37.643525 55.770234 17100, 37.643708 55.770178 17140, 37.643975 55.770092 17100, 37.644348 55.769976 17070, 37.644647 55.769882 17070, 37.645657 55.769580 17100, 37.645818 55.769531 17090, 37.646121 55.769442 17120, 37.646389 55.769364 17130, 37.647223 55.769158 17160, 37.647789 55.769017 17200)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 0, 1, -4, -4, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 737,
>                                 "selection": "LINESTRING(37.647789 55.769017 17200, 37.648564 55.768776 17500, 37.649337 55.768557 17550, 37.649691 55.768459 17600, 37.649817 55.768424 17490, 37.649886 55.768391 17420, 37.650113 55.768283 17440, 37.650280 55.768171 17460, 37.651022 55.767635 17500, 37.651497 55.767307 17470, 37.651966 55.766988 17420, 37.652654 55.766522 17330, 37.653423 55.765990 17270, 37.653591 55.765874 17250, 37.653911 55.765652 17200, 37.654967 55.764923 17070, 37.655597 55.764466 16990, 37.655881 55.764258 16960)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Новинский бульвар"
>                         ]
>                     },
>                     "outcoming_path_comment": "6.2 км прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "keep_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Разворот на ул. Садовая-Черногрязская",
>                     "icon": "turn_over_right_hand",
>                     "id": "6543444576983493775",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 75,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, -1, -1, 0, -2, -1, 0, -1, -1)",
>                                 "color": "fast",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.655881 55.764258 16960, 37.655917 55.764246 16950, 37.655955 55.764239 16950, 37.655993 55.764237 16940, 37.656027 55.764240 16930, 37.656049 55.764245 16930, 37.656067 55.764253 16920, 37.656086 55.764271 16910, 37.656095 55.764288 16910, 37.656094 55.764310 16900, 37.656076 55.764339 16890)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "normal",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.656076 55.764339 16890, 37.655591 55.764691 16920)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": -180,
>                     "turn_direction": "uturn_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "10758060876305973420",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 45,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, -6)",
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691 16920, 37.655782 55.764778 16950, 37.655867 55.764818 16820)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "angles": "LINESTRING(3)",
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818 16820, 37.656014 55.764887 16940)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 0, -1, 1, 0)",
>                                 "color": "ignore",
>                                 "length": 38,
>                                 "selection": "LINESTRING(37.656014 55.764887 16940, 37.656064 55.764909 16960, 37.656228 55.764957 16970, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-tr-back.m1/truckrouting/1772717486.132054",
>             "total_distance": 9669,
>             "total_duration": 2083,
>             "type": "truckrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "9.7"
>             },
>             "ui_total_duration": "34 мин",
>             "visited_pass_zone_ids": [
>                 3,
>                 4
>             ],
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "с учётом пробок",
>             "altitudes_info": {
>                 "elevation_gain": 5470,
>                 "elevation_loss": 6210,
>                 "max_altitude": 17720,
>                 "max_road_angle": 9,
>                 "min_altitude": 14260
>             },
>             "are_truck_pass_zones_ignored": true,
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.583086 55.775486)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656553 55.765080, 37.656625 55.765036)"
>                 }
>             },
>             "features": {
>                 "truck": "full"
>             },
>             "filter_road_types": [
>                 "highway"
>             ],
>             "id": "16142392375740795954",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "7042112338062418286",
>                     "outcoming_path": {
>                         "distance": 30,
>                         "duration": 10,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0)",
>                                 "color": "slow-jams",
>                                 "length": 30,
>                                 "selection": "LINESTRING(37.583086 55.775486 17310, 37.583150 55.775405 17310, 37.583231 55.775307 17310, 37.583253 55.775281 17310, 37.583307 55.775231 17310)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "площадь Тверская Застава"
>                         ]
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "type": "begin"
>                 },
>                 {
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "3760774969096712072",
>                     "outcoming_path": {
>                         "distance": 164,
>                         "duration": 117,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "fast",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.583307 55.775231 17310, 37.583561 55.775318 17320)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, 1, 0)",
>                                 "color": "slow-jams",
>                                 "length": 58,
>                                 "selection": "LINESTRING(37.583561 55.775318 17320, 37.583628 55.775341 17330, 37.583734 55.775385 17330, 37.583827 55.775434 17340, 37.584035 55.775570 17380, 37.584217 55.775689 17390)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0)",
>                                 "color": "slow-jams",
>                                 "length": 88,
>                                 "selection": "LINESTRING(37.584217 55.775689 17390, 37.584347 55.775775 17400, 37.584624 55.775956 17440, 37.584979 55.776188 17450, 37.585058 55.776240 17450, 37.585154 55.776303 17450)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -92,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. 1-я Тверская-Ямская",
>                     "icon": "crossroad_right",
>                     "id": "9841988287104527432",
>                     "outcoming_path": {
>                         "distance": 801,
>                         "duration": 179,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 616,
>                                 "selection": "LINESTRING(37.585154 55.776303 17450, 37.585445 55.776157 17460, 37.585492 55.776131 17460, 37.585658 55.776039 17470, 37.586214 55.775714 17480, 37.588010 55.774663 17550, 37.588280 55.774505 17560, 37.590369 55.773281 17660, 37.590635 55.773126 17660, 37.592026 55.772311 17720)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "slow",
>                                 "length": 27,
>                                 "selection": "LINESTRING(37.592026 55.772311 17720, 37.592333 55.772132 17710)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "normal",
>                                 "length": 158,
>                                 "selection": "LINESTRING(37.592333 55.772132 17710, 37.594081 55.771108 17700)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "1-я Тверская-Ямская"
>                         ]
>                     },
>                     "outcoming_path_comment": "800 м прямо",
>                     "turn_angle": 91,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Гашека",
>                     "icon": "crossroad_right",
>                     "id": "5531450699287004634",
>                     "outcoming_path": {
>                         "distance": 168,
>                         "duration": 100,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -2, 0)",
>                                 "color": "fast",
>                                 "length": 37,
>                                 "selection": "LINESTRING(37.594081 55.771108 17700, 37.593964 55.771045 17680, 37.593877 55.770999 17640, 37.593641 55.770872 17620)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "normal",
>                                 "length": 40,
>                                 "selection": "LINESTRING(37.593641 55.770872 17620, 37.593176 55.770623 17580)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -2)",
>                                 "color": "slow",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.593176 55.770623 17580, 37.593065 55.770563 17570, 37.592993 55.770525 17540)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 1)",
>                                 "color": "fast",
>                                 "length": 76,
>                                 "selection": "LINESTRING(37.592993 55.770525 17540, 37.592199 55.770099 17400, 37.592101 55.770047 17420)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Гашека"
>                         ]
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот налево на ул. 2-я Брестская",
>                     "icon": "crossroad_left",
>                     "id": "15785450559760604102",
>                     "outcoming_path": {
>                         "distance": 206,
>                         "duration": 106,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 4, 0, 0, 1, -1)",
>                                 "color": "normal",
>                                 "length": 190,
>                                 "selection": "LINESTRING(37.592101 55.770047 17420, 37.592212 55.769983 17420, 37.592449 55.769843 17420, 37.592770 55.769654 17430, 37.593209 55.769397 17450, 37.593661 55.769131 17460, 37.593700 55.769108 17500, 37.593817 55.769040 17490, 37.593994 55.768937 17470, 37.594028 55.768916 17480, 37.594239 55.768793 17420)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 2)",
>                                 "color": "fast",
>                                 "length": 16,
>                                 "selection": "LINESTRING(37.594239 55.768793 17420, 37.594289 55.768763 17440, 37.594431 55.768680 17500)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "2-я Брестская"
>                         ]
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо на ул. Большая Садовая",
>                     "icon": "crossroad_right",
>                     "id": "6126950225940777648",
>                     "outcoming_path": {
>                         "distance": 5691,
>                         "duration": 1069,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 427,
>                                 "selection": "LINESTRING(37.594431 55.768680 17500, 37.594346 55.768628 17480, 37.593543 55.768059 17420, 37.593308 55.767862 17340, 37.592814 55.767453 17310, 37.592717 55.767386 17310, 37.592365 55.767140 17310, 37.591674 55.766659 17320, 37.591448 55.766501 17310, 37.591024 55.766200 17310, 37.590734 55.765995 17300, 37.590646 55.765932 17300, 37.590323 55.765704 17300, 37.590212 55.765625 17300)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 517,
>                                 "selection": "LINESTRING(37.590212 55.765625 17300, 37.589852 55.765370 17290, 37.589556 55.765142 17280, 37.589238 55.764885 17260, 37.588929 55.764616 17240, 37.588592 55.764313 17230, 37.588277 55.764015 17220, 37.588007 55.763744 17210, 37.587735 55.763438 17200, 37.587531 55.763196 17200, 37.587417 55.763061 17200, 37.587347 55.762978 17200, 37.586968 55.762487 17190, 37.586911 55.762414 17180, 37.586792 55.762252 17180, 37.586305 55.761590 17180, 37.586265 55.761535 17180)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 1, 0, -3)",
>                                 "color": "normal",
>                                 "length": 275,
>                                 "selection": "LINESTRING(37.586265 55.761535 17180, 37.585827 55.760940 17120, 37.585436 55.760408 17110, 37.585400 55.760360 17110, 37.585361 55.760297 17110, 37.585229 55.760091 17110, 37.584994 55.759724 17090, 37.584986 55.759712 17090, 37.584873 55.759517 17060, 37.584848 55.759474 17070, 37.584719 55.759224 17080, 37.584702 55.759192 17050)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 1)",
>                                 "color": "normal",
>                                 "length": 41,
>                                 "selection": "LINESTRING(37.584702 55.759192 17050, 37.584583 55.758920 17050, 37.584552 55.758831 17080)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, -1, 0, -1, -1, 0)",
>                                 "color": "normal",
>                                 "length": 244,
>                                 "selection": "LINESTRING(37.584552 55.758831 17080, 37.584540 55.758798 17080, 37.584481 55.758631 17060, 37.584447 55.758512 17050, 37.584395 55.758321 17030, 37.584344 55.758079 16980, 37.584186 55.757315 16960, 37.584176 55.757269 16940, 37.584125 55.757023 16880, 37.584043 55.756629 16940)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 410,
>                                 "selection": "LINESTRING(37.584043 55.756629, 37.583822 55.755538, 37.583697 55.754923, 37.583668 55.754754, 37.583378 55.753109, 37.583351 55.752953)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 102,
>                                 "selection": "LINESTRING(37.583351 55.752953, 37.583190 55.752040)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 453,
>                                 "selection": "LINESTRING(37.583190 55.752040, 37.582935 55.750703, 37.582862 55.750274, 37.582690 55.749260, 37.582649 55.748991, 37.582642 55.748942, 37.582622 55.748800, 37.582594 55.748606, 37.582550 55.748275, 37.582542 55.748214, 37.582511 55.747985, 37.582505 55.747941)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(9, 0, 0, 0, 1, 0)",
>                                 "color": "normal",
>                                 "length": 122,
>                                 "selection": "LINESTRING(37.582505 55.747941 15940, 37.582504 55.747935 15960, 37.582466 55.747596 15950, 37.582424 55.747235 16010, 37.582416 55.747159 16020, 37.582404 55.747011 16050, 37.582412 55.746834 16060)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 1, 0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 158,
>                                 "selection": "LINESTRING(37.582412 55.746834 16060, 37.582431 55.746766 16090, 37.582452 55.746691 16110, 37.582506 55.746541 16130, 37.582703 55.746087 16200, 37.582831 55.745789 16210, 37.582982 55.745441 16200)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, -1)",
>                                 "color": "normal",
>                                 "length": 173,
>                                 "selection": "LINESTRING(37.582982 55.745441 16200, 37.583071 55.745234 16220, 37.583448 55.744362 16180, 37.583638 55.743918 16100)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-2, 0, 0, 0, 0, -1, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 472,
>                                 "selection": "LINESTRING(37.583638 55.743918 16100, 37.583658 55.743874 16070, 37.583836 55.743413 16020, 37.584755 55.740962 15880, 37.584899 55.740612 15880, 37.584974 55.740442 15880, 37.584983 55.740421 15870, 37.585059 55.740260 15870, 37.585233 55.739936 15850, 37.585321 55.739771 15850)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "color": "normal",
>                                 "length": 40,
>                                 "selection": "LINESTRING(37.585321 55.739771 15850, 37.585509 55.739421 15770)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 0, -1)",
>                                 "color": "slow",
>                                 "length": 79,
>                                 "selection": "LINESTRING(37.585509 55.739421 15770, 37.585625 55.739204 15690, 37.585727 55.739026 15670, 37.585785 55.738935 15660, 37.585831 55.738862 15650, 37.585935 55.738740 15620)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "fast",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.585935 55.738740 15620, 37.585958 55.738712 15620)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "slow",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.585958 55.738712 15620, 37.586098 55.738602 15620, 37.586172 55.738556 15620)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "fast",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.586172 55.738556 15620, 37.586302 55.738476 15620, 37.586405 55.738420 15610)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, 0, 0, -1)",
>                                 "color": "normal",
>                                 "length": 451,
>                                 "selection": "LINESTRING(37.586405 55.738420 15610, 37.586468 55.738385 15610, 37.586668 55.738287 15610, 37.586909 55.738185 15610, 37.587069 55.738121 15600, 37.588335 55.737617 15570, 37.589157 55.737290 15520, 37.589396 55.737195 15510, 37.589816 55.737029 15520, 37.589948 55.736973 15530, 37.592338 55.736114 15230)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(3, 0, 0, 0, -1, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 250,
>                                 "selection": "LINESTRING(37.592338 55.736114 15230, 37.592369 55.736103 15250, 37.593290 55.735782 15210, 37.593451 55.735726 15200, 37.593509 55.735705 15200, 37.594339 55.735426 14920, 37.594543 55.735361 14920, 37.594568 55.735353 14920, 37.595795 55.734960 14920)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 573,
>                                 "selection": "LINESTRING(37.595795 55.734960 14920, 37.597160 55.734524 14870, 37.597617 55.734377 14860, 37.599113 55.733898 14820, 37.600723 55.733383 14760, 37.600872 55.733335 14760, 37.603754 55.732413 14470)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 542,
>                                 "selection": "LINESTRING(37.603754 55.732413, 37.603945 55.732352, 37.604248 55.732255, 37.604513 55.732170, 37.605023 55.732006, 37.605492 55.731856, 37.605757 55.731771, 37.606070 55.731671, 37.606790 55.731441, 37.607310 55.731274, 37.608387 55.730929, 37.610132 55.730370, 37.610566 55.730256, 37.610913 55.730168, 37.611402 55.730044)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 203,
>                                 "selection": "LINESTRING(37.611402 55.730044, 37.611871 55.729947, 37.612422 55.729834, 37.612955 55.729759, 37.613472 55.729709, 37.614037 55.729666, 37.614539 55.729642)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 114,
>                                 "selection": "LINESTRING(37.614539 55.729642, 37.614932 55.729631, 37.615526 55.729625, 37.616091 55.729630, 37.616365 55.729634)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Большая Садовая"
>                         ]
>                     },
>                     "outcoming_path_comment": "5.7 км прямо",
>                     "turn_angle": 83,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь правее на ул. Коровий Вал",
>                     "icon": "crossroad_keep_right",
>                     "id": "6274699621599238177",
>                     "outcoming_path": {
>                         "distance": 193,
>                         "duration": 42,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.616365 55.729634, 37.616454 55.729627, 37.616523 55.729614, 37.616598 55.729585, 37.616618 55.729576)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, -1, 0)",
>                                 "color": "normal",
>                                 "length": 31,
>                                 "selection": "LINESTRING(37.616618 55.729576 15310, 37.616685 55.729544 15290, 37.616755 55.729499 15270, 37.616956 55.729364 15280)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 1, -2, 1, 1, 1)",
>                                 "color": "slow",
>                                 "length": 55,
>                                 "selection": "LINESTRING(37.616956 55.729364 15280, 37.617012 55.729327 15270, 37.617060 55.729301 15270, 37.617175 55.729238 15300, 37.617229 55.729215 15270, 37.617261 55.729201 15280, 37.617386 55.729156 15320, 37.617699 55.729094 15410)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "slow-jams",
>                                 "length": 46,
>                                 "selection": "LINESTRING(37.617699 55.729094 15410, 37.618052 55.729115 15400, 37.618435 55.729139 15430)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "slow",
>                                 "length": 44,
>                                 "selection": "LINESTRING(37.618435 55.729139 15430, 37.618821 55.729163 15420, 37.619139 55.729182 15420)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Коровий Вал"
>                         ]
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 23,
>                     "turn_direction": "keep_right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь левее на ул. Крымский Вал",
>                     "icon": "crossroad_keep_left",
>                     "id": "15566988913128998398",
>                     "outcoming_path": {
>                         "distance": 2328,
>                         "duration": 532,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0)",
>                                 "color": "slow-jams",
>                                 "length": 95,
>                                 "selection": "LINESTRING(37.619139 55.729182 15420, 37.619310 55.729235 15400, 37.619426 55.729268 15390, 37.619580 55.729333 15380, 37.619660 55.729382 15380, 37.619695 55.729414 15380, 37.619729 55.729445 15380, 37.619812 55.729519 15370, 37.619894 55.729570 15360, 37.619989 55.729615 15350, 37.620101 55.729647 15320, 37.620322 55.729687 15300)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 177,
>                                 "selection": "LINESTRING(37.620322 55.729687, 37.623153 55.729726)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 186,
>                                 "selection": "LINESTRING(37.623153 55.729726, 37.623635 55.729736, 37.624086 55.729748, 37.624611 55.729767, 37.625130 55.729794, 37.625631 55.729825, 37.626116 55.729869)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "slow",
>                                 "length": 284,
>                                 "selection": "LINESTRING(37.626116 55.729869, 37.628643 55.730142, 37.630578 55.730351)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, -1, 0, 0)",
>                                 "color": "slow-jams",
>                                 "length": 317,
>                                 "selection": "LINESTRING(37.630578 55.730351 14910, 37.631492 55.730450 14890, 37.633208 55.730635 14790, 37.633927 55.730713 14740, 37.634070 55.730728 14720, 37.634816 55.730799 14670, 37.635597 55.730876 14600)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0)",
>                                 "color": "slow",
>                                 "length": 41,
>                                 "selection": "LINESTRING(37.635597 55.730876 14600, 37.635976 55.730914 14550, 37.636256 55.730945 14550)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -2)",
>                                 "color": "fast",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.636256 55.730945 14550, 37.636723 55.730997 14570, 37.637016 55.731052 14470)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, 0, 0, -2, -1, 0, 0, 0, -1, -1, 0)",
>                                 "color": "slow",
>                                 "length": 209,
>                                 "selection": "LINESTRING(37.637016 55.731052 14470, 37.637097 55.731069 14480, 37.637354 55.731134 14480, 37.637670 55.731218 14470, 37.637912 55.731284 14470, 37.638163 55.731361 14460, 37.638304 55.731410 14400, 37.638529 55.731488 14370, 37.638592 55.731515 14370, 37.638799 55.731601 14370, 37.638996 55.731697 14350, 37.639193 55.731802 14310, 37.639393 55.731913 14280, 37.639745 55.732134 14270)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "normal",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.639745 55.732134 14270, 37.639929 55.732250 14280)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 147,
>                                 "selection": "LINESTRING(37.639929 55.732250 14280, 37.640032 55.732312 14260, 37.640235 55.732435 14270, 37.641072 55.732941 14360, 37.641218 55.733025 14360, 37.641561 55.733217 14360)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "fast",
>                                 "length": 77,
>                                 "selection": "LINESTRING(37.641561 55.733217 14360, 37.642330 55.733640 14380, 37.642444 55.733704 14390)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "fast",
>                                 "length": 84,
>                                 "selection": "LINESTRING(37.642444 55.733704 14390, 37.642894 55.733944 14360, 37.643430 55.734229 14350)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "normal",
>                                 "length": 54,
>                                 "selection": "LINESTRING(37.643430 55.734229, 37.643845 55.734449, 37.644034 55.734579)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 591,
>                                 "selection": "LINESTRING(37.644034 55.734579, 37.645589 55.735650, 37.647026 55.736642, 37.648863 55.737908, 37.649803 55.738554, 37.650012 55.738698)",
>                                 "style": "bridge"
>                             }
>                         ],
>                         "names": [
>                             "Крымский Вал"
>                         ]
>                     },
>                     "outcoming_path_comment": "2.3 км прямо",
>                     "turn_angle": -25,
>                     "turn_direction": "keep_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Держитесь левее на ул. Нижняя Краснохолмская",
>                     "icon": "crossroad_keep_left",
>                     "id": "13825338605904843438",
>                     "outcoming_path": {
>                         "distance": 2786,
>                         "duration": 356,
>                         "geometry": [
>                             {
>                                 "color": "fast",
>                                 "length": 212,
>                                 "selection": "LINESTRING(37.650012 55.738698, 37.650378 55.738951, 37.650907 55.739316, 37.652159 55.740178)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 321,
>                                 "selection": "LINESTRING(37.652159 55.740178, 37.652727 55.740543, 37.653191 55.740889, 37.653580 55.741214, 37.653922 55.741543, 37.654206 55.741876, 37.654503 55.742282, 37.654715 55.742656)",
>                                 "style": "tunnel"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 312,
>                                 "selection": "LINESTRING(37.654715 55.742656, 37.654962 55.743244, 37.655088 55.743664, 37.655122 55.743776, 37.655229 55.744322, 37.655236 55.744357, 37.655385 55.745443)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "color": "fast",
>                                 "length": 225,
>                                 "selection": "LINESTRING(37.655385 55.745443, 37.655661 55.747466)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "fast",
>                                 "length": 161,
>                                 "selection": "LINESTRING(37.655661 55.747466 14880, 37.655787 55.748389 14910, 37.655859 55.748912 14900)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 4, 0, 7, -7)",
>                                 "color": "normal",
>                                 "length": 105,
>                                 "selection": "LINESTRING(37.655859 55.748912 14900, 37.655882 55.749084 14830, 37.655890 55.749148 14920, 37.655916 55.749428 14920, 37.655928 55.749578 15310, 37.655954 55.749874 14640)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 2, 0)",
>                                 "color": "normal",
>                                 "length": 73,
>                                 "selection": "LINESTRING(37.655954 55.749874 14640, 37.655958 55.749916 14630, 37.656003 55.750343 14940, 37.656020 55.750534 14940)",
>                                 "style": "bridge"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 2, 2, 3, 2, 2, 2, 2, 0, 1, 1, -1, 1)",
>                                 "color": "normal",
>                                 "length": 518,
>                                 "selection": "LINESTRING(37.656020 55.750534 14940, 37.656044 55.750786 14950, 37.656066 55.751029 15110, 37.656143 55.751841 15550, 37.656172 55.752149 15840, 37.656191 55.752283 15910, 37.656227 55.752446 16000, 37.656264 55.752566 16080, 37.656357 55.752792 16240, 37.656503 55.753147 16270, 37.657051 55.754483 16580, 37.657073 55.754537 16600, 37.657178 55.754790 16550, 37.657298 55.755135 16640)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 0, 0, 0, 0, 0, 0)",
>                                 "color": "normal",
>                                 "length": 223,
>                                 "selection": "LINESTRING(37.657298 55.755135 16640, 37.657338 55.755250 16650, 37.657407 55.755446 16600, 37.657476 55.755675 16560, 37.657556 55.755950 16550, 37.657630 55.756237 16590, 37.657665 55.756405 16590, 37.657732 55.756732 16610, 37.657794 55.757123 16640)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 137,
>                                 "selection": "LINESTRING(37.657794 55.757123 16640, 37.657807 55.757199 16640, 37.657846 55.757608 16610, 37.657850 55.757653 16610, 37.657858 55.757946 16590, 37.657860 55.758086 16580, 37.657857 55.758364 16580)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "color": "normal",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.657857 55.758364 16580, 37.657856 55.758469 16540)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, -1, -1)",
>                                 "color": "slow",
>                                 "length": 284,
>                                 "selection": "LINESTRING(37.657856 55.758469 16540, 37.657852 55.758756 16580, 37.657850 55.758906 16580, 37.657844 55.759340 16560, 37.657844 55.759350 16560, 37.657761 55.760218 16540, 37.657743 55.760402 16510, 37.657728 55.760547 16500, 37.657685 55.761006 16410, 37.657677 55.761053 16400)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "color": "slow",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.657677 55.761053 16400, 37.657658 55.761167 16460)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0)",
>                                 "color": "slow",
>                                 "length": 182,
>                                 "selection": "LINESTRING(37.657658 55.761167 16460, 37.657615 55.761429 16460, 37.657587 55.761595 16480, 37.657416 55.762042 16530, 37.657132 55.762782 16630)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "color": "slow",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.657132 55.762782 16630, 37.657088 55.762869 16650)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Нижняя Краснохолмская"
>                         ]
>                     },
>                     "outcoming_path_comment": "2.8 км прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "keep_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Плавный поворот налево на ул. Садовая-Черногрязская",
>                     "icon": "crossroad_slightly_left",
>                     "id": "9289088402978580738",
>                     "outcoming_path": {
>                         "distance": 223,
>                         "duration": 48,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 1, 0, 0, 1, 1)",
>                                 "color": "slow",
>                                 "length": 122,
>                                 "selection": "LINESTRING(37.657088 55.762869 16650, 37.656935 55.763169 16690, 37.656820 55.763397 16710, 37.656715 55.763603 16740, 37.656690 55.763648 16750, 37.656650 55.763718 16760, 37.656578 55.763834 16770, 37.656561 55.763862 16780, 37.656513 55.763937 16820)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "color": "fast",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656513 55.763937 16820, 37.656416 55.764092 16860)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "color": "slow",
>                                 "length": 18,
>                                 "selection": "LINESTRING(37.656416 55.764092 16860, 37.656235 55.764223 16880)",
>                                 "style": "normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "color": "normal",
>                                 "length": 65,
>                                 "selection": "LINESTRING(37.656235 55.764223 16880, 37.656076 55.764339 16890, 37.655591 55.764691 16920)",
>                                 "style": "normal"
>                             }
>                         ],
>                         "names": [
>                             "Садовая-Черногрязская"
>                         ]
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": -22,
>                     "turn_direction": "slightly_left",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "5031304339155409196",
>                     "outcoming_path": {
>                         "distance": 71,
>                         "duration": 46,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, -6)",
>                                 "color": "ignore",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.655591 55.764691 16920, 37.655782 55.764778 16950, 37.655867 55.764818 16820)",
>                                 "style": "living_zone"
>                             },
>                             {
>                                 "angles": "LINESTRING(3)",
>                                 "color": "ignore",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.655867 55.764818 16820, 37.656014 55.764887 16940)",
>                                 "style": "archway"
>                             },
>                             {
>                                 "angles": "LINESTRING(2, 0, -1, 1, 0)",
>                                 "color": "ignore",
>                                 "length": 38,
>                                 "selection": "LINESTRING(37.656014 55.764887 16940, 37.656064 55.764909 16960, 37.656228 55.764957 16970, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656553 55.765080 17010)",
>                                 "style": "living_zone"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "70 м прямо",
>                     "turn_angle": 89,
>                     "turn_direction": "right",
>                     "type": "crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16377021944685554640",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "toll_road",
>                 "ferry"
>             ],
>             "route_id": "moscow-tr-back.m1/truckrouting/1772717486.139243",
>             "total_distance": 12661,
>             "total_duration": 2604,
>             "type": "truckrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "13"
>             },
>             "ui_total_duration": "43 мин",
>             "visited_pass_zone_ids": [
>                 3,
>                 4
>             ],
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "projected_point": {
>                         "lat": 55.77548691400483,
>                         "lon": 37.58308675494588
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "projected_point": {
>                         "lat": 55.76508099601444,
>                         "lon": 37.65655367382703
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## Для экстренных служб

При построении маршрута для проезда экстренных служб учитываются параметры автомобильного маршрута, но игнорируются правила дорожного движения для наиболее быстрого проезда (допускается проезд по полосе встречного движения, манёвры при запрещающих знаках и т. д.).

> [!NOTE]
>
> **Доступность на территориях**
>
> Построение маршрутов для экстренных служб доступно по дополнительному запросу и только на определённых территориях. Чтобы начать строить маршруты для экстренных служб, обратитесь в [отдел продаж 2ГИС](https://dev.2gis.ru/api#form).

## Пешком

При построении пешеходного маршрута учитываются тротуары, пешеходные переходы (в том числе, подземные и наземные), пешеходные зоны и другое. Вы можете дополнительно настроить избегание лестниц без пандусов, грунтовых дорог, магистральных дорог и переправ, а также включить в ответ инструкции по навигации и информацию о перепадах высот на маршруте. Также вы можете построить [маршрут внутри здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/special#indoor-route).

Чтобы построить пешеходный маршрут, отправьте POST-запрос на [/routing/7.0.0/global](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/routing) со следующими параметрами:

-   `points` (обязательный параметр) — массив координат [точек маршрута](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/points#point-types). Укажите минимум две точки: начальную и конечную. Тип точек должен соответствовать пешеходному маршруту (`type : walking`).
    
-   `transport: walking` — способ передвижения: пешком.
    
-   `filters` — исключение определённых типов дорог:
    
    -   `dirt_road` — грунтовые дороги.
    -   `ferry` — переправы.
    -   `highway` — магистральные дороги.
    -   `ban_stairway` — лестницы без пандусов.
-   `output` — формат выдачи результата:
    
    -   `summary` — упрощённая выдача, в ответе только время и длина маршрута.
    -   `detailed` — полная выдача с геометрией маршрута.
-   `locale` — язык текстовых описаний элементов маршрута: русский.
    
-   `need_altitudes: true` — информация о высотах на маршруте.
    
-   `params` — дополнительные параметры:
    
    -   `pedestrian` — параметры пешеходного маршрута:
        
        -   `use_instructions: true` — выдача инструкций по навигации для пешеходных маршрутов.

**Пример запроса:**

```bash
curl --request POST \
   --url 'https://routing.api.2gis.com/routing/7.0.0/global?key=API_KEY' \
   --header 'Content-Type: application/json' \
   --data '{
    "points": [
        {
            "type": "walking",
            "lon": 37.582591,
            "lat": 55.775364
        },
        {
            "type": "walking",
            "lon": 37.656625,
            "lat": 55.765036
        }
    ],
    "transport": "walking",
    "filters": [
        "dirt_road",
        "ferry",
        "highway",
        "ban_stairway"
    ],
    "output": "detailed",
    "locale": "ru",
    "need_altitudes": true,
    "params": {
        "pedestrian": {
            "use_instructions": true
        }
    }
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "message": null,
>     "query": {
>         "filters": [
>             "dirt_road",
>             "ferry",
>             "highway",
>             "ban_stairway"
>         ],
>         "locale": "ru",
>         "need_altitudes": true,
>         "output": "detailed",
>         "params": {
>             "pedestrian": {
>                 "use_instructions": true
>             }
>         },
>         "points": [
>             {
>                 "lat": 55.775364,
>                 "lon": 37.582591,
>                 "type": "walking"
>             },
>             {
>                 "lat": 55.765036,
>                 "lon": 37.656625,
>                 "type": "walking"
>             }
>         ],
>         "transport": "walking"
>     },
>     "result": [
>         {
>             "algorithm": "кратчайший",
>             "altitudes_info": {
>                 "elevation_gain": 7240,
>                 "elevation_loss": 7520,
>                 "max_altitude": 18210,
>                 "max_road_angle": 8,
>                 "min_altitude": 16110
>             },
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.582732 55.775427)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656554 55.765081, 37.656625 55.765036)"
>                 }
>             },
>             "id": "3178631632760597293",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "13492504494827595367",
>                     "outcoming_path": {
>                         "distance": 4,
>                         "duration": 3,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 4,
>                                 "selection": "LINESTRING(37.582732 55.775427 17300, 37.582792 55.775442 17300)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "type": "pedestrian_begin"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "297573530173899099",
>                     "outcoming_path": {
>                         "distance": 170,
>                         "duration": 110,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, -1, -2, 0, 0, 0)",
>                                 "length": 170,
>                                 "selection": "LINESTRING(37.582792 55.775442 17300, 37.582634 55.775643 17280, 37.582525 55.775781 17280, 37.582362 55.775987 17290, 37.582308 55.776117 17290, 37.582292 55.776158 17290, 37.582270 55.776212 17290, 37.582021 55.776526 17220, 37.582011 55.776539 17210, 37.582001 55.776551 17210, 37.581796 55.776810 17220, 37.581812 55.776856 17220)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "16113298548310046516",
>                     "outcoming_path": {
>                         "distance": 150,
>                         "duration": 99,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 1, 0, 0, 0, 0)",
>                                 "length": 150,
>                                 "selection": "LINESTRING(37.581812 55.776856 17220, 37.581834 55.776926 17220, 37.582132 55.777094 17190, 37.582338 55.777211 17200, 37.582482 55.777292 17200, 37.582620 55.777370 17190, 37.583213 55.777710 17330, 37.583226 55.777717 17330, 37.583315 55.777750 17320, 37.583416 55.777767 17320, 37.583501 55.777783 17320)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 54,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "955913692931592312",
>                     "outcoming_path": {
>                         "distance": 79,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 1, 1)",
>                                 "length": 79,
>                                 "selection": "LINESTRING(37.583501 55.777783 17320, 37.583621 55.777771 17320, 37.583728 55.777751 17320, 37.584331 55.777475 17470, 37.584448 55.777454 17480, 37.584494 55.777458 17490, 37.584508 55.777409 17500)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle": 60,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "7347540264334238623",
>                     "outcoming_path": {
>                         "distance": 9,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-2, 0)",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.584508 55.777409 17500, 37.584486 55.777362 17460, 37.584536 55.777339 17460)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "6947456579064001375",
>                     "outcoming_path": {
>                         "distance": 116,
>                         "duration": 75,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 8,
>                                 "selection": "LINESTRING(37.584536 55.777339 17460, 37.584644 55.777290 17460)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 2, 0, 0, 0, -4, 0)",
>                                 "length": 108,
>                                 "selection": "LINESTRING(37.584644 55.777290 17460, 37.584784 55.777231 17490, 37.584698 55.777159 17480, 37.584809 55.776905 17480, 37.584819 55.776880 17490, 37.584828 55.776864 17490, 37.584834 55.776856 17490, 37.584840 55.776850 17490, 37.584852 55.776841 17490, 37.584876 55.776825 17490, 37.585176 55.776646 17500, 37.585205 55.776631 17500, 37.585241 55.776617 17510, 37.585283 55.776602 17510, 37.585313 55.776595 17510, 37.585339 55.776590 17520, 37.585369 55.776587 17520, 37.585380 55.776588 17520, 37.585389 55.776589 17520, 37.585400 55.776593 17510, 37.585460 55.776563 17510)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "on_traffic_light",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "9230863247138667369",
>                     "outcoming_path": {
>                         "distance": 297,
>                         "duration": 197,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.585460 55.776563 17510, 37.585606 55.776492 17500)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 0, 0, 0)",
>                                 "length": 285,
>                                 "selection": "LINESTRING(37.585606 55.776492 17500, 37.585669 55.776455 17500, 37.585555 55.776380 17480, 37.585754 55.776275 17480, 37.587430 55.775293 17560, 37.588535 55.774645 17560)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "15930174507315567111",
>                     "outcoming_path": {
>                         "distance": 212,
>                         "duration": 141,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(3, 0, 0, 0)",
>                                 "length": 212,
>                                 "selection": "LINESTRING(37.588535 55.774645 17560, 37.588607 55.774597 17630, 37.590774 55.773328 17700, 37.590788 55.773326 17700, 37.590890 55.773267 17700)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "14487919763805632860",
>                     "outcoming_path": {
>                         "distance": 123,
>                         "duration": 81,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, -1)",
>                                 "length": 123,
>                                 "selection": "LINESTRING(37.590890 55.773267 17700, 37.590996 55.773223 17700, 37.592136 55.772557 17790, 37.592233 55.772500 17790, 37.592262 55.772470 17780)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "12393117214478264634",
>                     "outcoming_path": {
>                         "distance": 184,
>                         "duration": 122,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 3)",
>                                 "length": 184,
>                                 "selection": "LINESTRING(37.592262 55.772470 17780, 37.592310 55.772431 17770, 37.594241 55.771299 17700, 37.594293 55.771270 17750)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "2645464721216299933",
>                     "outcoming_path": {
>                         "distance": 156,
>                         "duration": 103,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 0, -1, 2, -5, 2)",
>                                 "length": 156,
>                                 "selection": "LINESTRING(37.594293 55.771270 17750, 37.594383 55.771218 17720, 37.594560 55.771114 17720, 37.594847 55.770946 17720, 37.595239 55.770716 17720, 37.595794 55.770391 17620, 37.595992 55.770277 17720, 37.595995 55.770264 17700, 37.596011 55.770251 17710)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "7731639997555964546",
>                     "outcoming_path": {
>                         "distance": 89,
>                         "duration": 59,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-3, -2, 1, 1)",
>                                 "length": 89,
>                                 "selection": "LINESTRING(37.596011 55.770251 17710, 37.596088 55.770201 17650, 37.596302 55.770061 17500, 37.596805 55.769701 17590, 37.596913 55.769622 17640)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "5887365229034012198",
>                     "outcoming_path": {
>                         "distance": 228,
>                         "duration": 150,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 1, 3)",
>                                 "length": 228,
>                                 "selection": "LINESTRING(37.596913 55.769622 17640, 37.597001 55.769574 17620, 37.597227 55.769449 17640, 37.598335 55.768841 17730, 37.599471 55.768221 17930, 37.599527 55.768190 17980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "250 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "14492512023833456566",
>                     "outcoming_path": {
>                         "distance": 115,
>                         "duration": 75,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, 1, 1, 2, 2, 1, -1, -1, 1)",
>                                 "length": 115,
>                                 "selection": "LINESTRING(37.599527 55.768190 17980, 37.599607 55.768146 18000, 37.600167 55.767839 18020, 37.600209 55.767818 18030, 37.600266 55.767795 18050, 37.600354 55.767758 18100, 37.600514 55.767669 18170, 37.600539 55.767652 18180, 37.600562 55.767630 18170, 37.600588 55.767609 18160, 37.600827 55.767459 18210)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "6549662098709055914",
>                     "outcoming_path": {
>                         "distance": 199,
>                         "duration": 131,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 1, -1, 0, 0, -1, -1, 3)",
>                                 "length": 199,
>                                 "selection": "LINESTRING(37.600827 55.767459 18210, 37.601266 55.767715 18110, 37.601516 55.767861 18180, 37.601577 55.767897 18160, 37.602073 55.768139 18160, 37.602183 55.768187 18160, 37.602892 55.768528 18030, 37.603101 55.768615 18000, 37.603203 55.768648 18070)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": -96,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "8608097504695595176",
>                     "outcoming_path": {
>                         "distance": 170,
>                         "duration": 111,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, -3, 1, 0, 0, -1, 1, -1, 4)",
>                                 "length": 170,
>                                 "selection": "LINESTRING(37.603203 55.768648 18070, 37.603269 55.768668 18080, 37.603661 55.768785 17790, 37.603859 55.768843 17830, 37.604095 55.768894 17810, 37.604442 55.768942 17820, 37.604650 55.768964 17790, 37.604898 55.768990 17830, 37.605662 55.769071 17710, 37.605797 55.769086 17810)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "4293906128132379949",
>                     "outcoming_path": {
>                         "distance": 339,
>                         "duration": 223,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-4, 4, -1, 8, -3, 1, -3, 0, -1, -1, 1, 2, -8, -2, -2, -1, -1, -2)",
>                                 "length": 339,
>                                 "selection": "LINESTRING(37.605797 55.769086 17810, 37.605980 55.769105 17650, 37.606000 55.769051 17730, 37.606526 55.769107 17580, 37.606664 55.769122 17810, 37.607089 55.769166 17590, 37.607425 55.769202 17660, 37.607768 55.769238 17460, 37.608613 55.769328 17460, 37.609388 55.769411 17330, 37.609464 55.769419 17320, 37.609633 55.769446 17340, 37.609779 55.769469 17400, 37.609898 55.769486 17210, 37.610046 55.769516 17160, 37.610340 55.769598 17060, 37.610516 55.769668 17020, 37.610782 55.769807 16970, 37.610841 55.769764 16930)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "350 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "15452003619509833067",
>                     "outcoming_path": {
>                         "distance": 65,
>                         "duration": 43,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(2, -1)",
>                                 "length": 65,
>                                 "selection": "LINESTRING(37.610841 55.769764 16930, 37.610913 55.769723 16970, 37.611613 55.770074 16800)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "60 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "6235845463737724589",
>                     "outcoming_path": {
>                         "distance": 135,
>                         "duration": 90,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 5)",
>                                 "length": 135,
>                                 "selection": "LINESTRING(37.611613 55.770074 16800, 37.611693 55.770000 16790, 37.612542 55.769096 16690, 37.612712 55.769146 16860)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 102,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "7502382335956124524",
>                     "outcoming_path": {
>                         "distance": 232,
>                         "duration": 153,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-5, 1, 0, 1, 1, 3, 1, -1, -1, 1, -6)",
>                                 "length": 232,
>                                 "selection": "LINESTRING(37.612712 55.769146 16860, 37.612894 55.769201 16650, 37.613953 55.769495 16770, 37.614084 55.769517 16780, 37.614245 55.769524 16800, 37.614294 55.769524 16810, 37.614433 55.769523 16880, 37.614699 55.769515 16950, 37.615265 55.769497 16890, 37.615723 55.769480 16790, 37.616188 55.769463 16880, 37.616276 55.769460 16770)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "250 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "4176315903366430396",
>                     "outcoming_path": {
>                         "distance": 101,
>                         "duration": 66,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-5, 0, -1, -1, 0, -1, 0)",
>                                 "length": 101,
>                                 "selection": "LINESTRING(37.616276 55.769460 16770, 37.616364 55.769456 16690, 37.616383 55.769456 16690, 37.616655 55.769445 16650, 37.617328 55.769420 16570, 37.617679 55.769407 16550, 37.617841 55.769400 16530, 37.617896 55.769398 16530)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "17041574150998069266",
>                     "outcoming_path": {
>                         "distance": 28,
>                         "duration": 19,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-3, 0, 0, 0, 0)",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.617896 55.769398 16530, 37.617910 55.769393 16520, 37.617917 55.769386 16520, 37.617916 55.769369 16520, 37.617911 55.769310 16510, 37.617868 55.769147 16500)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "turn_angle": 66,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "16654524480290473945",
>                     "outcoming_path": {
>                         "distance": 81,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -1, -1, -1, -2, 0, 0)",
>                                 "length": 81,
>                                 "selection": "LINESTRING(37.617868 55.769147 16500, 37.618050 55.769143 16480, 37.618260 55.769139 16450, 37.618324 55.769145 16440, 37.618412 55.769153 16420, 37.618652 55.769174 16320, 37.618742 55.769182 16320, 37.619163 55.769218 16330)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle": -96,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "1739516918873203067",
>                     "outcoming_path": {
>                         "distance": 39,
>                         "duration": 26,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 39,
>                                 "selection": "LINESTRING(37.619163 55.769218 16330, 37.619143 55.769576 16360)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "1392837418994636246",
>                     "outcoming_path": {
>                         "distance": 89,
>                         "duration": 59,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, -2, -1, -2)",
>                                 "length": 89,
>                                 "selection": "LINESTRING(37.619143 55.769576 16360, 37.619511 55.769578 16370, 37.619638 55.769578 16310, 37.620493 55.769582 16160, 37.620577 55.769582 16120)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "9497177685182184752",
>                     "outcoming_path": {
>                         "distance": 22,
>                         "duration": 14,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, 0)",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.620577 55.769582 16120, 37.620576 55.769653 16140, 37.620575 55.769768 16150, 37.620586 55.769783 16150)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "3583833673036290091",
>                     "outcoming_path": {
>                         "distance": 20,
>                         "duration": 13,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-2, -1, 0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.620586 55.769783 16150, 37.620605 55.769791 16140, 37.620859 55.769792 16110, 37.620903 55.769792 16110)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "6323825410724835824",
>                     "outcoming_path": {
>                         "distance": 58,
>                         "duration": 39,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "length": 58,
>                                 "selection": "LINESTRING(37.620903 55.769792 16110, 37.620898 55.770205 16120, 37.621095 55.770206 16120)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "60 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "on_traffic_light",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "15033511101665848062",
>                     "outcoming_path": {
>                         "distance": 77,
>                         "duration": 50,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0)",
>                                 "length": 66,
>                                 "selection": "LINESTRING(37.621095 55.770206 16120, 37.621364 55.770215 16120, 37.621524 55.770221 16120, 37.621676 55.770226 16120, 37.621833 55.770231 16120, 37.621983 55.770236 16120, 37.622160 55.770242 16130)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "length": 11,
>                                 "selection": "LINESTRING(37.622160 55.770242 16130, 37.622167 55.770209 16130, 37.622286 55.770217 16130)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "923730343900189291",
>                     "outcoming_path": {
>                         "distance": 198,
>                         "duration": 131,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 1, 0, 2, 1)",
>                                 "length": 198,
>                                 "selection": "LINESTRING(37.622286 55.770217 16130, 37.622452 55.770228 16130, 37.623462 55.770294 16180, 37.624409 55.770356 16260, 37.624855 55.770385 16310, 37.625350 55.770418 16340, 37.625380 55.770420 16350, 37.625438 55.770416 16360)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "11983456793330795245",
>                     "outcoming_path": {
>                         "distance": 440,
>                         "duration": 287,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, 1, 1, 0, 4, 2, 1, 1, 1, 1, 2, 1, 0, 0, 0, 0, 0, 1, 1, 0)",
>                                 "length": 440,
>                                 "selection": "LINESTRING(37.625438 55.770416 16360, 37.625495 55.770410 16370, 37.625509 55.770427 16370, 37.625542 55.770435 16370, 37.625883 55.770451 16440, 37.626733 55.770489 16560, 37.627532 55.770525 16620, 37.627678 55.770532 16730, 37.627948 55.770544 16840, 37.628308 55.770561 16920, 37.628684 55.770578 17030, 37.628919 55.770588 17080, 37.629135 55.770599 17120, 37.629556 55.770617 17260, 37.630799 55.770674 17570, 37.630833 55.770685 17570, 37.630850 55.770689 17570, 37.630876 55.770691 17570, 37.631316 55.770711 17600, 37.631331 55.770711 17600, 37.631822 55.770709 17650, 37.632343 55.770707 17760, 37.632344 55.770750 17760)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "450 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "2607570775258639437",
>                     "outcoming_path": {
>                         "distance": 14,
>                         "duration": 9,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 1)",
>                                 "length": 14,
>                                 "selection": "LINESTRING(37.632344 55.770750 17760, 37.632341 55.770801 17750, 37.632479 55.770803 17770)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "turn_angle_first": -90,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "left",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "7730664118997390979",
>                     "outcoming_path": {
>                         "distance": 22,
>                         "duration": 14,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0)",
>                                 "length": 22,
>                                 "selection": "LINESTRING(37.632479 55.770803 17770, 37.632638 55.770805 17780, 37.632644 55.770698 17770, 37.632644 55.770695 17770)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "14337873128751077837",
>                     "outcoming_path": {
>                         "distance": 252,
>                         "duration": 167,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, 0, -1)",
>                                 "length": 252,
>                                 "selection": "LINESTRING(37.632644 55.770695 17770, 37.633804 55.770586 17810, 37.634295 55.770540 17790, 37.635116 55.770460 17800, 37.635237 55.770447 17810, 37.635633 55.770409 17810, 37.636029 55.770370 17800, 37.636461 55.770328 17770, 37.636625 55.770317 17740)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "250 м прямо",
>                     "turn_angle": -78,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "4655308140968122827",
>                     "outcoming_path": {
>                         "distance": 245,
>                         "duration": 159,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -5, 0, 0, -5, 1, 0, 0, -1, -1, -1, 0, 6, -1, 0, -1, 0, 0, 0, 0, 0, 0, 3)",
>                                 "length": 245,
>                                 "selection": "LINESTRING(37.636625 55.770317 17740, 37.636757 55.770309 17720, 37.636762 55.770303 17710, 37.636767 55.770300 17710, 37.636776 55.770297 17710, 37.636786 55.770295 17700, 37.637155 55.770226 17750, 37.637377 55.770184 17730, 37.637417 55.770177 17730, 37.637488 55.770163 17720, 37.637677 55.770118 17680, 37.637912 55.770047 17640, 37.638227 55.769951 17630, 37.638259 55.769941 17670, 37.638329 55.769920 17660, 37.638492 55.769871 17670, 37.639156 55.769669 17550, 37.639612 55.769531 17520, 37.640002 55.769413 17500, 37.640016 55.769410 17500, 37.640037 55.769410 17500, 37.640049 55.769413 17500, 37.640062 55.769420 17500, 37.640124 55.769383 17550)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "250 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "7517944033133943154",
>                     "outcoming_path": {
>                         "distance": 80,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -2, 0)",
>                                 "length": 80,
>                                 "selection": "LINESTRING(37.640124 55.769383 17550, 37.640202 55.769335 17520, 37.640626 55.769097 17290, 37.641031 55.768870 17280)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "12384739027808540091",
>                     "outcoming_path": {
>                         "distance": 76,
>                         "duration": 50,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 1)",
>                                 "length": 76,
>                                 "selection": "LINESTRING(37.641031 55.768870 17280, 37.641693 55.769254 17040, 37.641884 55.769149 17100)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle": -96,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "on_traffic_light",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "12556944747110150094",
>                     "outcoming_path": {
>                         "distance": 180,
>                         "duration": 118,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(6)",
>                                 "length": 10,
>                                 "selection": "LINESTRING(37.641884 55.769149 17100, 37.642005 55.769083 17310)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-3, 1, 0, 0, 0, -2, -1, -1, 0)",
>                                 "length": 170,
>                                 "selection": "LINESTRING(37.642005 55.769083 17310, 37.642186 55.768985 17140, 37.642258 55.769026 17160, 37.642335 55.769071 17170, 37.643266 55.769613 17170, 37.643364 55.769670 17170, 37.643520 55.769760 17100, 37.643773 55.769953 17030, 37.643836 55.770000 17010, 37.643863 55.770006 17010)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "16840882765869911168",
>                     "outcoming_path": {
>                         "distance": 144,
>                         "duration": 95,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, -1, 0, 1, 1)",
>                                 "length": 144,
>                                 "selection": "LINESTRING(37.643863 55.770006 17010, 37.643882 55.770004 17010, 37.644267 55.769892 16960, 37.645567 55.769496 17000, 37.645740 55.769443 17050, 37.645819 55.769532 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 78,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "17915681839960915548",
>                     "outcoming_path": {
>                         "distance": 46,
>                         "duration": 30,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.645819 55.769532 17090, 37.645978 55.769695 17070)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "length": 26,
>                                 "selection": "LINESTRING(37.645978 55.769695 17070, 37.646065 55.769786 17070, 37.646278 55.769734 17080)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "50 м прямо",
>                     "turn_angle_first": -90,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "left",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "1633516042896138645",
>                     "outcoming_path": {
>                         "distance": 126,
>                         "duration": 83,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, 1, 1)",
>                                 "length": 126,
>                                 "selection": "LINESTRING(37.646278 55.769734 17080, 37.646453 55.769688 17110, 37.646860 55.769583 17140, 37.648035 55.769289 17350, 37.648118 55.769268 17370)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "14384577922348420577",
>                     "outcoming_path": {
>                         "distance": 283,
>                         "duration": 186,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 1, 0, 1, 0, -2, -5, -5, -1, -1, -1, -2, 1)",
>                                 "length": 283,
>                                 "selection": "LINESTRING(37.648118 55.769268 17370, 37.648259 55.769233 17410, 37.648549 55.769161 17470, 37.648974 55.769056 17470, 37.649386 55.768954 17520, 37.649612 55.768898 17520, 37.649694 55.768902 17490, 37.649743 55.768916 17440, 37.649783 55.768937 17390, 37.650192 55.769402 17280, 37.650588 55.769850 17150, 37.650786 55.770081 17020, 37.650843 55.770146 16980, 37.651120 55.770077 17010)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "12580297544114701113",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 12,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.651120 55.770077 17010, 37.651305 55.770031 16980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 6,
>                                 "selection": "LINESTRING(37.651305 55.770031 16980, 37.651334 55.769979 17010)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Держитесь левее",
>                     "icon": "crossroad_keep_left",
>                     "id": "3563189374970100161",
>                     "outcoming_path": {
>                         "distance": 12,
>                         "duration": 8,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(4)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.651334 55.769979 17010, 37.651471 55.769896 17170)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "turn_angle": -24,
>                     "turn_direction": "keep_left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "3986744822557510970",
>                     "outcoming_path": {
>                         "distance": 94,
>                         "duration": 63,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -1, -1, 0, 1, 1, 1, 1)",
>                                 "length": 87,
>                                 "selection": "LINESTRING(37.651471 55.769896 17170, 37.651413 55.769874 17150, 37.651365 55.769844 17140, 37.651328 55.769765 17120, 37.651300 55.769667 17130, 37.651298 55.769557 17180, 37.651424 55.769241 17320, 37.651442 55.769197 17340, 37.651473 55.769154 17350)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "length": 7,
>                                 "selection": "LINESTRING(37.651473 55.769154 17350, 37.651517 55.769090 17370)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 72,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "3074426991296331652",
>                     "outcoming_path": {
>                         "distance": 101,
>                         "duration": 67,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-7, 1)",
>                                 "length": 101,
>                                 "selection": "LINESTRING(37.651517 55.769090 17370, 37.651590 55.768986 17110, 37.650268 55.768695 17520)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "317344325571583612",
>                     "outcoming_path": {
>                         "distance": 49,
>                         "duration": 32,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, -1, 0, 0)",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.650268 55.768695 17520, 37.650364 55.768614 17540, 37.650400 55.768585 17540, 37.650708 55.768367 17400, 37.650706 55.768352 17400, 37.650695 55.768338 17400)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "50 м прямо",
>                     "turn_angle": -108,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "17576060847157724814",
>                     "outcoming_path": {
>                         "distance": 292,
>                         "duration": 194,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, -2, 0, -1)",
>                                 "length": 292,
>                                 "selection": "LINESTRING(37.650695 55.768338 17400, 37.652150 55.767277 17220, 37.652525 55.767027 17020, 37.653523 55.766300 17100, 37.653572 55.766264 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": -54,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "2051106878854404102",
>                     "outcoming_path": {
>                         "distance": 28,
>                         "duration": 18,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-4, 3)",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.653572 55.766264 17090, 37.653644 55.766219 17000, 37.653957 55.766294 17230)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "13755480940167401403",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 14,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 1,
>                                 "selection": "LINESTRING(37.653957 55.766294 17230, 37.653975 55.766281 17230)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.653975 55.766281 17230, 37.654102 55.766194 17210)",
>                                 "style": "archway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, -1, -1)",
>                                 "length": 8,
>                                 "selection": "LINESTRING(37.654102 55.766194 17210, 37.654128 55.766176 17200, 37.654137 55.766173 17200, 37.654148 55.766171 17200, 37.654182 55.766173 17190, 37.654219 55.766182 17180)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 78,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "2646321240261148556",
>                     "outcoming_path": {
>                         "distance": 182,
>                         "duration": 121,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 2, 0, 0, 0, 0)",
>                                 "length": 182,
>                                 "selection": "LINESTRING(37.654219 55.766182 17180, 37.654694 55.765853 17030, 37.654808 55.765775 17110, 37.655060 55.765600 17080, 37.655206 55.765500 17070, 37.655929 55.765000 16980, 37.656064 55.764909 16960)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 66,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "17031989960397790172",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 24,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, -1, 1, 0)",
>                                 "length": 36,
>                                 "selection": "LINESTRING(37.656064 55.764909 16960, 37.656228 55.764957 16970, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656554 55.765081 17010)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16825497307322922222",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "pedestrian_end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_stairway"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_stairway"
>             ],
>             "route_id": "moscow-pd-back.m1/pedestrianrouting/1772717973.789772",
>             "total_distance": 6457,
>             "total_duration": 4304,
>             "type": "pedestrianrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.5"
>             },
>             "ui_total_duration": "1 час 11 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "projected_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508155193333,
>                         "lon": 37.6565548416369
>                     },
>                     "projected_point": {
>                         "lat": 55.76508155193333,
>                         "lon": 37.6565548416369
>                     },
>                     "transit": false
>                 }
>             ]
>         },
>         {
>             "algorithm": "по основным улицам",
>             "altitudes_info": {
>                 "elevation_gain": 8450,
>                 "elevation_loss": 8520,
>                 "max_altitude": 18250,
>                 "max_road_angle": 9,
>                 "min_altitude": 15780
>             },
>             "begin_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.582590 55.775363, 37.582732 55.775427)"
>                 }
>             },
>             "end_pedestrian_path": {
>                 "geometry": {
>                     "selection": "LINESTRING(37.656554 55.765081, 37.656625 55.765036)"
>                 }
>             },
>             "id": "1993910641567425329",
>             "maneuvers": [
>                 {
>                     "comment": "start",
>                     "icon": "start",
>                     "id": "13492504494827595367",
>                     "outcoming_path": {
>                         "distance": 4,
>                         "duration": 3,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 4,
>                                 "selection": "LINESTRING(37.582732 55.775427 17300, 37.582792 55.775442 17300)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "type": "pedestrian_begin"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "297573530173899099",
>                     "outcoming_path": {
>                         "distance": 170,
>                         "duration": 110,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, -1, -2, 0, 0, 0)",
>                                 "length": 170,
>                                 "selection": "LINESTRING(37.582792 55.775442 17300, 37.582634 55.775643 17280, 37.582525 55.775781 17280, 37.582362 55.775987 17290, 37.582308 55.776117 17290, 37.582292 55.776158 17290, 37.582270 55.776212 17290, 37.582021 55.776526 17220, 37.582011 55.776539 17210, 37.582001 55.776551 17210, 37.581796 55.776810 17220, 37.581812 55.776856 17220)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "16113298548310046516",
>                     "outcoming_path": {
>                         "distance": 150,
>                         "duration": 99,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 1, 0, 0, 0, 0)",
>                                 "length": 150,
>                                 "selection": "LINESTRING(37.581812 55.776856 17220, 37.581834 55.776926 17220, 37.582132 55.777094 17190, 37.582338 55.777211 17200, 37.582482 55.777292 17200, 37.582620 55.777370 17190, 37.583213 55.777710 17330, 37.583226 55.777717 17330, 37.583315 55.777750 17320, 37.583416 55.777767 17320, 37.583501 55.777783 17320)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 54,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "955913692931592312",
>                     "outcoming_path": {
>                         "distance": 79,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 1, 0, 1, 1)",
>                                 "length": 79,
>                                 "selection": "LINESTRING(37.583501 55.777783 17320, 37.583621 55.777771 17320, 37.583728 55.777751 17320, 37.584331 55.777475 17470, 37.584448 55.777454 17480, 37.584494 55.777458 17490, 37.584508 55.777409 17500)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle": 60,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "7347540264334238623",
>                     "outcoming_path": {
>                         "distance": 9,
>                         "duration": 6,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-2, 0)",
>                                 "length": 9,
>                                 "selection": "LINESTRING(37.584508 55.777409 17500, 37.584486 55.777362 17460, 37.584536 55.777339 17460)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "6947456579064001375",
>                     "outcoming_path": {
>                         "distance": 116,
>                         "duration": 75,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 8,
>                                 "selection": "LINESTRING(37.584536 55.777339 17460, 37.584644 55.777290 17460)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 2, 0, 0, 0, -4, 0)",
>                                 "length": 108,
>                                 "selection": "LINESTRING(37.584644 55.777290 17460, 37.584784 55.777231 17490, 37.584698 55.777159 17480, 37.584809 55.776905 17480, 37.584819 55.776880 17490, 37.584828 55.776864 17490, 37.584834 55.776856 17490, 37.584840 55.776850 17490, 37.584852 55.776841 17490, 37.584876 55.776825 17490, 37.585176 55.776646 17500, 37.585205 55.776631 17500, 37.585241 55.776617 17510, 37.585283 55.776602 17510, 37.585313 55.776595 17510, 37.585339 55.776590 17520, 37.585369 55.776587 17520, 37.585380 55.776588 17520, 37.585389 55.776589 17520, 37.585400 55.776593 17510, 37.585460 55.776563 17510)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "on_traffic_light",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "9230863247138667369",
>                     "outcoming_path": {
>                         "distance": 297,
>                         "duration": 197,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.585460 55.776563 17510, 37.585606 55.776492 17500)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, -1, 0, 0, 0)",
>                                 "length": 285,
>                                 "selection": "LINESTRING(37.585606 55.776492 17500, 37.585669 55.776455 17500, 37.585555 55.776380 17480, 37.585754 55.776275 17480, 37.587430 55.775293 17560, 37.588535 55.774645 17560)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 90,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "15930174507315567111",
>                     "outcoming_path": {
>                         "distance": 212,
>                         "duration": 141,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(3, 0, 0, 0)",
>                                 "length": 212,
>                                 "selection": "LINESTRING(37.588535 55.774645 17560, 37.588607 55.774597 17630, 37.590774 55.773328 17700, 37.590788 55.773326 17700, 37.590890 55.773267 17700)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "14487919763805632860",
>                     "outcoming_path": {
>                         "distance": 123,
>                         "duration": 81,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, -1)",
>                                 "length": 123,
>                                 "selection": "LINESTRING(37.590890 55.773267 17700, 37.590996 55.773223 17700, 37.592136 55.772557 17790, 37.592233 55.772500 17790, 37.592262 55.772470 17780)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "12393117214478264634",
>                     "outcoming_path": {
>                         "distance": 184,
>                         "duration": 122,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 3)",
>                                 "length": 184,
>                                 "selection": "LINESTRING(37.592262 55.772470 17780, 37.592310 55.772431 17770, 37.594241 55.771299 17700, 37.594293 55.771270 17750)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "2645464721216299933",
>                     "outcoming_path": {
>                         "distance": 156,
>                         "duration": 103,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 0, -1, 2, -5, 2)",
>                                 "length": 156,
>                                 "selection": "LINESTRING(37.594293 55.771270 17750, 37.594383 55.771218 17720, 37.594560 55.771114 17720, 37.594847 55.770946 17720, 37.595239 55.770716 17720, 37.595794 55.770391 17620, 37.595992 55.770277 17720, 37.595995 55.770264 17700, 37.596011 55.770251 17710)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "7731639997555964546",
>                     "outcoming_path": {
>                         "distance": 89,
>                         "duration": 59,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-3, -2, 1, 1)",
>                                 "length": 89,
>                                 "selection": "LINESTRING(37.596011 55.770251 17710, 37.596088 55.770201 17650, 37.596302 55.770061 17500, 37.596805 55.769701 17590, 37.596913 55.769622 17640)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "5887365229034012198",
>                     "outcoming_path": {
>                         "distance": 228,
>                         "duration": 150,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, 1, 3)",
>                                 "length": 228,
>                                 "selection": "LINESTRING(37.596913 55.769622 17640, 37.597001 55.769574 17620, 37.597227 55.769449 17640, 37.598335 55.768841 17730, 37.599471 55.768221 17930, 37.599527 55.768190 17980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "250 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "15841872269695638358",
>                     "outcoming_path": {
>                         "distance": 120,
>                         "duration": 79,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, 1, 1, 2, 2, 1, -1, -1, 1, -1)",
>                                 "length": 120,
>                                 "selection": "LINESTRING(37.599527 55.768190 17980, 37.599607 55.768146 18000, 37.600167 55.767839 18020, 37.600209 55.767818 18030, 37.600266 55.767795 18050, 37.600354 55.767758 18100, 37.600514 55.767669 18170, 37.600539 55.767652 18180, 37.600562 55.767630 18170, 37.600588 55.767609 18160, 37.600827 55.767459 18210, 37.600889 55.767426 18200)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "13620006973703907281",
>                     "outcoming_path": {
>                         "distance": 155,
>                         "duration": 103,
>                         "geometry": [
>                             {
>                                 "length": 155,
>                                 "selection": "LINESTRING(37.600889 55.767426, 37.600935 55.767398, 37.600962 55.767382, 37.601486 55.767094, 37.601850 55.766917, 37.602633 55.766487, 37.602686 55.766458)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "11129637022046215893",
>                     "outcoming_path": {
>                         "distance": 126,
>                         "duration": 82,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 2, -6, 3, -2)",
>                                 "length": 126,
>                                 "selection": "LINESTRING(37.602686 55.766458 17970, 37.602795 55.766399 17940, 37.603396 55.766071 18250, 37.603509 55.766009 18080, 37.603611 55.765952 18150, 37.604137 55.765664 17860)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "1166797660918439088",
>                     "outcoming_path": {
>                         "distance": 13,
>                         "duration": 9,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(3)",
>                                 "length": 13,
>                                 "selection": "LINESTRING(37.604137 55.765664 17860, 37.604285 55.765750 17980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "542666413667215001",
>                     "outcoming_path": {
>                         "distance": 23,
>                         "duration": 15,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-2)",
>                                 "length": 23,
>                                 "selection": "LINESTRING(37.604285 55.765750 17980, 37.604543 55.765602 17860)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 96,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "6464612463983448870",
>                     "outcoming_path": {
>                         "distance": 167,
>                         "duration": 111,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-2, -1, -2, 2)",
>                                 "length": 167,
>                                 "selection": "LINESTRING(37.604543 55.765602 17860, 37.604809 55.765719 17760, 37.606463 55.766449 17510, 37.606515 55.766472 17490, 37.606650 55.766531 17550)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "5970407802820512635",
>                     "outcoming_path": {
>                         "distance": 166,
>                         "duration": 108,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(2, -2, 0, 0, -1, 0, -2, -4, 1, -2)",
>                                 "length": 166,
>                                 "selection": "LINESTRING(37.606650 55.766531 17550, 37.606763 55.766553 17600, 37.607040 55.766621 17490, 37.607143 55.766657 17490, 37.607567 55.766800 17500, 37.607642 55.766824 17480, 37.608278 55.767043 17480, 37.608641 55.767162 17310, 37.608748 55.767197 17220, 37.608850 55.767231 17240, 37.608914 55.767169 17200)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "1303560656874649120",
>                     "outcoming_path": {
>                         "distance": 299,
>                         "duration": 198,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(5)",
>                                 "length": 7,
>                                 "selection": "LINESTRING(37.608914 55.767169 17200, 37.608974 55.767110 17310)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-7, 0, 0, -1, 0, -1, -1, -2, 1)",
>                                 "length": 292,
>                                 "selection": "LINESTRING(37.608974 55.767110 17310, 37.609228 55.767079 16980, 37.609291 55.767128 16980, 37.610092 55.767392 17020, 37.611102 55.767711 16880, 37.611954 55.767986 16950, 37.612392 55.768118 16900, 37.612498 55.768149 16880, 37.612819 55.768190 16770, 37.613089 55.768133 16820)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Держитесь правее",
>                     "icon": "crossroad_keep_right",
>                     "id": "17020996055302418170",
>                     "outcoming_path": {
>                         "distance": 33,
>                         "duration": 21,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 1)",
>                                 "length": 33,
>                                 "selection": "LINESTRING(37.613089 55.768133 16820, 37.613322 55.768084 16810, 37.613469 55.767950 16890)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "turn_angle": 18,
>                     "turn_direction": "keep_right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "11238183946676551772",
>                     "outcoming_path": {
>                         "distance": 19,
>                         "duration": 12,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-8, -4, 9)",
>                                 "length": 19,
>                                 "selection": "LINESTRING(37.613469 55.767950 16890, 37.613547 55.767895 16690, 37.613591 55.767879 16650, 37.613717 55.767915 16910)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "5020413747473025934",
>                     "outcoming_path": {
>                         "distance": 280,
>                         "duration": 184,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-7, 0, -2, -1, 0, -1, -1, -1, 0, 0, 0)",
>                                 "length": 280,
>                                 "selection": "LINESTRING(37.613717 55.767915 16910, 37.613829 55.767929 16760, 37.614695 55.767880 16780, 37.615626 55.767807 16450, 37.615801 55.767787 16420, 37.616180 55.767730 16430, 37.616582 55.767670 16330, 37.616764 55.767642 16280, 37.617857 55.767477 16070, 37.617923 55.767460 16070, 37.617973 55.767444 16070, 37.618088 55.767427 16060)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "15157195455790245932",
>                     "outcoming_path": {
>                         "distance": 219,
>                         "duration": 145,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, 0, 0, 0, -2)",
>                                 "length": 219,
>                                 "selection": "LINESTRING(37.618088 55.767427 16060, 37.618173 55.767408 16060, 37.618311 55.767383 16050, 37.618791 55.767311 16040, 37.620101 55.767114 15930, 37.620906 55.766993 15900, 37.621374 55.766914 15860, 37.621467 55.766896 15820)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "17057463247682401393",
>                     "outcoming_path": {
>                         "distance": 23,
>                         "duration": 15,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 2)",
>                                 "length": 23,
>                                 "selection": "LINESTRING(37.621467 55.766896 15820, 37.621645 55.766864 15780, 37.621819 55.766831 15840)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "6301794246179566435",
>                     "outcoming_path": {
>                         "distance": 127,
>                         "duration": 81,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 0, 2, -3, 3, 4, 2, 4, 7)",
>                                 "length": 127,
>                                 "selection": "LINESTRING(37.621819 55.766831 15840, 37.621909 55.766815 15820, 37.622755 55.766658 15880, 37.622919 55.766628 15950, 37.623083 55.766598 15840, 37.623355 55.766548 16020, 37.623491 55.766523 16130, 37.623584 55.766505 16170, 37.623680 55.766489 16250, 37.623751 55.766484 16350)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "664897464967174363",
>                     "outcoming_path": {
>                         "distance": 191,
>                         "duration": 127,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-5, 3, 1, 3, 4)",
>                                 "length": 191,
>                                 "selection": "LINESTRING(37.623751 55.766484 16350, 37.623859 55.766477 16240, 37.624863 55.766413 16780, 37.625616 55.766365 17000, 37.626724 55.766313 17570, 37.626794 55.766313 17620)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "13420019764379456289",
>                     "outcoming_path": {
>                         "distance": 291,
>                         "duration": 192,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(2, 0, -1, 1, 0, 1, 0, 1, 0, 0, 0, 5, 0, 0, 1, 1)",
>                                 "length": 291,
>                                 "selection": "LINESTRING(37.626794 55.766313 17620, 37.626894 55.766312 17660, 37.627683 55.766320 17610, 37.627974 55.766323 17570, 37.628521 55.766329 17640, 37.629634 55.766342 17730, 37.630210 55.766350 17840, 37.631134 55.766363 17890, 37.631206 55.766362 17910, 37.631215 55.766362 17910, 37.631226 55.766361 17910, 37.631236 55.766358 17910, 37.631242 55.766353 17920, 37.631243 55.766349 17920, 37.631239 55.766340 17920, 37.631219 55.766301 17930, 37.631321 55.766284 17960)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "17131661115168239383",
>                     "outcoming_path": {
>                         "distance": 80,
>                         "duration": 53,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 3,
>                                 "selection": "LINESTRING(37.631321 55.766284 17960, 37.631367 55.766277 17950)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-12, 8, 8, 9, 8, 1, 0, 2)",
>                                 "length": 77,
>                                 "selection": "LINESTRING(37.631367 55.766277 17950, 37.631462 55.766262 17720, 37.631482 55.766279 17780, 37.631498 55.766287 17810, 37.631515 55.766290 17840, 37.631539 55.766292 17880, 37.631831 55.766282 17960, 37.632415 55.766262 18010, 37.632581 55.766254 18090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "80 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -45,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "keep_left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "14387868979142579399",
>                     "outcoming_path": {
>                         "distance": 195,
>                         "duration": 128,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-14, 1, -1, 0, 0, 0, 0, 0, 2, 2, 2, 2, 1, 1, 0)",
>                                 "length": 195,
>                                 "selection": "LINESTRING(37.632581 55.766254 18090, 37.632675 55.766243 17820, 37.633106 55.766215 17910, 37.633622 55.766197 17800, 37.633837 55.766185 17800, 37.633959 55.766172 17800, 37.634502 55.766114 17810, 37.634593 55.766102 17810, 37.635036 55.766043 17770, 37.635111 55.766033 17800, 37.635233 55.766014 17850, 37.635324 55.765989 17880, 37.635372 55.765970 17900, 37.635411 55.765946 17910, 37.635445 55.765917 17920, 37.635571 55.765879 17910)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "13369512195745326069",
>                     "outcoming_path": {
>                         "distance": 29,
>                         "duration": 19,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-10, -2, 1)",
>                                 "length": 29,
>                                 "selection": "LINESTRING(37.635571 55.765879 17910, 37.635642 55.765857 17750, 37.635804 55.765788 17660, 37.635920 55.765874 17700)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "2605292740608384106",
>                     "outcoming_path": {
>                         "distance": 32,
>                         "duration": 20,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-6, -1)",
>                                 "length": 17,
>                                 "selection": "LINESTRING(37.635920 55.765874 17700, 37.635961 55.765909 17620, 37.636090 55.765994 17580)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, -3, 3)",
>                                 "length": 15,
>                                 "selection": "LINESTRING(37.636090 55.765994 17580, 37.636117 55.766012 17570, 37.636126 55.766020 17560, 37.636248 55.765937 17680)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "16852006073498246311",
>                     "outcoming_path": {
>                         "distance": 35,
>                         "duration": 23,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 35,
>                                 "selection": "LINESTRING(37.636248 55.765937 17680, 37.636710 55.765749 17660)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "220916382907940014",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 14,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 21,
>                                 "selection": "LINESTRING(37.636710 55.765749 17660, 37.636914 55.765904 17570)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -90,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "on_traffic_light",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "6270099343971473906",
>                     "outcoming_path": {
>                         "distance": 99,
>                         "duration": 65,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, -1, 0)",
>                                 "length": 99,
>                                 "selection": "LINESTRING(37.636914 55.765904 17570, 37.637042 55.765972 17560, 37.637898 55.765599 17540, 37.638133 55.765484 17460, 37.638141 55.765478 17460)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "7546055343041830373",
>                     "outcoming_path": {
>                         "distance": 655,
>                         "duration": 433,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, 0, 0, -1, 0, 1, 0, 0, -1, 0, -1, 0, 1, -1, 0, 1, 0, -1)",
>                                 "length": 655,
>                                 "selection": "LINESTRING(37.638141 55.765478 17460, 37.638500 55.765672 17480, 37.639018 55.765943 17500, 37.639381 55.766117 17510, 37.639576 55.766215 17470, 37.640942 55.766898 17570, 37.641083 55.766969 17590, 37.641282 55.767069 17580, 37.641519 55.767173 17570, 37.641816 55.767292 17510, 37.642186 55.767439 17480, 37.642806 55.767686 17380, 37.643259 55.767867 17360, 37.643362 55.767908 17380, 37.644244 55.768296 17180, 37.644437 55.768416 17200, 37.644666 55.768559 17260, 37.645101 55.768841 17260, 37.645933 55.769383 17110)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "600 м прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "2958702367767016587",
>                     "outcoming_path": {
>                         "distance": 24,
>                         "duration": 16,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 1)",
>                                 "length": 24,
>                                 "selection": "LINESTRING(37.645933 55.769383 17110, 37.645740 55.769443 17050, 37.645819 55.769532 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": -102,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "17915681839960915548",
>                     "outcoming_path": {
>                         "distance": 46,
>                         "duration": 30,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 20,
>                                 "selection": "LINESTRING(37.645819 55.769532 17090, 37.645978 55.769695 17070)",
>                                 "style": "crosswalk",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(0, 0)",
>                                 "length": 26,
>                                 "selection": "LINESTRING(37.645978 55.769695 17070, 37.646065 55.769786 17070, 37.646278 55.769734 17080)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "50 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "1633516042896138645",
>                     "outcoming_path": {
>                         "distance": 126,
>                         "duration": 83,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, 1, 1)",
>                                 "length": 126,
>                                 "selection": "LINESTRING(37.646278 55.769734 17080, 37.646453 55.769688 17110, 37.646860 55.769583 17140, 37.648035 55.769289 17350, 37.648118 55.769268 17370)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "150 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "14384577922348420577",
>                     "outcoming_path": {
>                         "distance": 283,
>                         "duration": 186,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 1, 0, 1, 0, -2, -5, -5, -1, -1, -1, -2, 1)",
>                                 "length": 283,
>                                 "selection": "LINESTRING(37.648118 55.769268 17370, 37.648259 55.769233 17410, 37.648549 55.769161 17470, 37.648974 55.769056 17470, 37.649386 55.768954 17520, 37.649612 55.768898 17520, 37.649694 55.768902 17490, 37.649743 55.768916 17440, 37.649783 55.768937 17390, 37.650192 55.769402 17280, 37.650588 55.769850 17150, 37.650786 55.770081 17020, 37.650843 55.770146 16980, 37.651120 55.770077 17010)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": 0,
>                     "turn_direction": "straight",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "12580297544114701113",
>                     "outcoming_path": {
>                         "distance": 18,
>                         "duration": 12,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.651120 55.770077 17010, 37.651305 55.770031 16980)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(2)",
>                                 "length": 6,
>                                 "selection": "LINESTRING(37.651305 55.770031 16980, 37.651334 55.769979 17010)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle_first": 90,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "right",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Держитесь левее",
>                     "icon": "crossroad_keep_left",
>                     "id": "3563189374970100161",
>                     "outcoming_path": {
>                         "distance": 12,
>                         "duration": 8,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(4)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.651334 55.769979 17010, 37.651471 55.769896 17170)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "10 м прямо",
>                     "turn_angle": -24,
>                     "turn_direction": "keep_left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "3986744822557510970",
>                     "outcoming_path": {
>                         "distance": 94,
>                         "duration": 63,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, -1, -1, 0, 1, 1, 1, 1)",
>                                 "length": 87,
>                                 "selection": "LINESTRING(37.651471 55.769896 17170, 37.651413 55.769874 17150, 37.651365 55.769844 17140, 37.651328 55.769765 17120, 37.651300 55.769667 17130, 37.651298 55.769557 17180, 37.651424 55.769241 17320, 37.651442 55.769197 17340, 37.651473 55.769154 17350)",
>                                 "style": "park_path",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(1)",
>                                 "length": 7,
>                                 "selection": "LINESTRING(37.651473 55.769154 17350, 37.651517 55.769090 17370)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "90 м прямо",
>                     "turn_angle": 72,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "3074426991296331652",
>                     "outcoming_path": {
>                         "distance": 101,
>                         "duration": 67,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-7, 1)",
>                                 "length": 101,
>                                 "selection": "LINESTRING(37.651517 55.769090 17370, 37.651590 55.768986 17110, 37.650268 55.768695 17520)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "100 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": 90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "right",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "317344325571583612",
>                     "outcoming_path": {
>                         "distance": 49,
>                         "duration": 32,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(1, 0, -1, 0, 0)",
>                                 "length": 49,
>                                 "selection": "LINESTRING(37.650268 55.768695 17520, 37.650364 55.768614 17540, 37.650400 55.768585 17540, 37.650708 55.768367 17400, 37.650706 55.768352 17400, 37.650695 55.768338 17400)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "50 м прямо",
>                     "turn_angle": -108,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "17576060847157724814",
>                     "outcoming_path": {
>                         "distance": 292,
>                         "duration": 194,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, -2, 0, -1)",
>                                 "length": 292,
>                                 "selection": "LINESTRING(37.650695 55.768338 17400, 37.652150 55.767277 17220, 37.652525 55.767027 17020, 37.653523 55.766300 17100, 37.653572 55.766264 17090)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "300 м прямо",
>                     "turn_angle": -54,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "onto_crosswalk",
>                     "comment": "Движение прямо",
>                     "icon": "crossroad_straight",
>                     "id": "2051106878854404102",
>                     "outcoming_path": {
>                         "distance": 28,
>                         "duration": 18,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-4, 3)",
>                                 "length": 28,
>                                 "selection": "LINESTRING(37.653572 55.766264 17090, 37.653644 55.766219 17000, 37.653957 55.766294 17230)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "30 м прямо",
>                     "turn_angle_first": 0,
>                     "turn_angle_second": -90,
>                     "turn_direction_first": "straight",
>                     "turn_direction_second": "left",
>                     "type": "pedestrian_road_crossing"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "13755480940167401403",
>                     "outcoming_path": {
>                         "distance": 21,
>                         "duration": 14,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0)",
>                                 "length": 1,
>                                 "selection": "LINESTRING(37.653957 55.766294 17230, 37.653975 55.766281 17230)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1)",
>                                 "length": 12,
>                                 "selection": "LINESTRING(37.653975 55.766281 17230, 37.654102 55.766194 17210)",
>                                 "style": "archway",
>                                 "zlevel": "zlevel-normal"
>                             },
>                             {
>                                 "angles": "LINESTRING(-1, 0, 0, -1, -1)",
>                                 "length": 8,
>                                 "selection": "LINESTRING(37.654102 55.766194 17210, 37.654128 55.766176 17200, 37.654137 55.766173 17200, 37.654148 55.766171 17200, 37.654182 55.766173 17190, 37.654219 55.766182 17180)",
>                                 "style": "normal",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "20 м прямо",
>                     "turn_angle": 78,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот направо",
>                     "icon": "crossroad_right",
>                     "id": "2646321240261148556",
>                     "outcoming_path": {
>                         "distance": 182,
>                         "duration": 121,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(-1, 2, 0, 0, 0, 0)",
>                                 "length": 182,
>                                 "selection": "LINESTRING(37.654219 55.766182 17180, 37.654694 55.765853 17030, 37.654808 55.765775 17110, 37.655060 55.765600 17080, 37.655206 55.765500 17070, 37.655929 55.765000 16980, 37.656064 55.764909 16960)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "200 м прямо",
>                     "turn_angle": 66,
>                     "turn_direction": "right",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "attribute": "empty",
>                     "comment": "Поворот налево",
>                     "icon": "crossroad_left",
>                     "id": "17031989960397790172",
>                     "outcoming_path": {
>                         "distance": 36,
>                         "duration": 24,
>                         "geometry": [
>                             {
>                                 "angles": "LINESTRING(0, -1, 1, 0)",
>                                 "length": 36,
>                                 "selection": "LINESTRING(37.656064 55.764909 16960, 37.656228 55.764957 16970, 37.656303 55.764992 16960, 37.656543 55.765075 17010, 37.656554 55.765081 17010)",
>                                 "style": "living_zone",
>                                 "zlevel": "zlevel-normal"
>                             }
>                         ],
>                         "names": []
>                     },
>                     "outcoming_path_comment": "40 м прямо",
>                     "turn_angle": -84,
>                     "turn_direction": "left",
>                     "type": "pedestrian_crossroad"
>                 },
>                 {
>                     "comment": "finish",
>                     "icon": "finish",
>                     "id": "16825497307322922222",
>                     "outcoming_path_comment": "Вы на месте!",
>                     "type": "pedestrian_end"
>                 }
>             ],
>             "reliability": 1.0,
>             "requested_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_stairway"
>             ],
>             "result_filters": [
>                 "dirt_road",
>                 "ferry",
>                 "highway",
>                 "ban_stairway"
>             ],
>             "route_id": "moscow-pd-back.m1/pedestrianrouting/1772717973.799271",
>             "total_distance": 6466,
>             "total_duration": 4310,
>             "type": "pedestrianrouting",
>             "ui_total_distance": {
>                 "unit": "км",
>                 "value": "6.5"
>             },
>             "ui_total_duration": "1 час 11 мин",
>             "waypoints": [
>                 {
>                     "original_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "projected_point": {
>                         "lat": 55.77542749703997,
>                         "lon": 37.58273299838699
>                     },
>                     "transit": false
>                 },
>                 {
>                     "original_point": {
>                         "lat": 55.76508155193333,
>                         "lon": 37.6565548416369
>                     },
>                     "projected_point": {
>                         "lat": 55.76508155193333,
>                         "lon": 37.6565548416369
>                     },
>                     "transit": false
>                 }
>             ]
>         }
>     ],
>     "status": "OK",
>     "type": "result"
> }
> ```

## На общественном транспорте

Вы можете строить маршруты для одного или нескольких видов общественного транспорта в одном запросе:

-   `metro` — метро;
-   `light_metro` — лёгкое метро;
-   `suburban_train` — пригородный поезд;
-   `aeroexpress` — аэроэкспресс;
-   `tram` — трамвай;
-   `bus` — автобус;
-   `trolleybus` — троллейбус;
-   `shuttle_bus` — маршрутное такси;
-   `monorail` — монорельс;
-   `funicular_railway` — фуникулёр;
-   `river_transport` — речной транспорт;
-   `cable_car` — канатная дорога;
-   `light_rail` — легкорельсовый транспорт;
-   `premetro` — подземный трамвай;
-   `mcc` — Московское центральное кольцо;
-   `mcd` — Московские центральные диаметры.

Если вы укажете в запросе несколько видов транспорта, маршруты могут содержать пересадки: между маршрутами одного вида транспорта или между разными видами (например, с метро на автобус).

Чтобы построить маршрут на разных видах общественного транспорта, отправьте POST-запрос на [/public\_transport/2.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/reference/public_transport) со следующими параметрами:

-   `source` (обязательный параметр) — координаты начальной точки (широта и долгота).
-   `target` (обязательный параметр) — координаты конечной точки (широта и долгота).
-   `transport` (обязательный параметр) — массив видов общественного транспорта. Например, `tram` — трамвай и `metro` — метро.
-   `locale` — язык текстовых описаний элементов маршрута: русский.

**Пример запроса:**

```bash
curl --request POST \
 --url 'https://routing.api.2gis.com/public_transport/2.0?key=API_KEY' \
 --header 'Content-Type: application/json' \
 --data '{
    "source":
    {
      "point":
      {
        "lat": 55.798227,
        "lon": 37.697461
      }
    },
    "target":
    {
      "point":
      {
        "lat": 55.821029,
        "lon": 37.641507
      }
    },
    "transport": ["tram", "metro"],
    "locale": "ru"
}'
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> [
>     {
>         "crossing_count": 2,
>         "id": "1",
>         "movements": [
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.697461 55.798227, 37.697219 55.798105)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697219 55.798105, 37.697600 55.797760, 37.697687 55.797682, 37.697740 55.797635, 37.697693 55.797614, 37.697671 55.797589, 37.697657 55.797556, 37.697681 55.797476, 37.697803 55.797366, 37.698029 55.797180, 37.698081 55.797127, 37.698640 55.796631, 37.698676 55.796592, 37.698690 55.796566, 37.698686 55.796541, 37.698678 55.796519, 37.698617 55.796470, 37.698844 55.796290)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698844 55.796290, 37.698888 55.796256)",
>                                 "z_first": 0,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698888 55.796256, 37.698982 55.796182)",
>                                 "z_first": -1,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698982 55.796182, 37.699025 55.796149)",
>                                 "z_first": -1,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.699025 55.796149, 37.699182 55.796025)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.699182 55.796025, 37.698839 55.795885, 37.698818 55.795866, 37.698820 55.795851, 37.698834 55.795833, 37.698981 55.795717, 37.698986 55.795701, 37.698979 55.795689, 37.698958 55.795673, 37.698667 55.795556)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698667 55.795556, 37.698585 55.795522)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698585 55.795522, 37.698510 55.795492)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698510 55.795492, 37.698444 55.795462)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698444 55.795462, 37.698654 55.795317, 37.698686 55.795223, 37.698696 55.795198, 37.698786 55.794971, 37.698826 55.794872, 37.698926 55.794618)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.698926 55.794618, 37.699009 55.794627, 37.699033 55.794567)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.699033 55.794567, 37.699064 55.794491)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.699064 55.794491, 37.699525 55.794549)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.699525 55.794549, 37.699518 55.794568)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 528,
>                 "id": "2",
>                 "moving_duration": 380,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 530 м",
>                     "name": "",
>                     "subtype": "start"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.699518 55.794568, 37.694828 55.793954, 37.692085 55.793544, 37.691745 55.793477, 37.691460 55.793399, 37.691205 55.793311, 37.690796 55.793155, 37.690796 55.793155, 37.687102 55.791737, 37.687102 55.791737, 37.686904 55.791661, 37.686904 55.791661, 37.682733 55.790060, 37.682733 55.790060, 37.682423 55.789939, 37.682423 55.789939, 37.681916 55.789744, 37.681720 55.789664, 37.681720 55.789664, 37.681095 55.789408, 37.680983 55.789358)"
>                             }
>                         ],
>                         "platforms": [
>                             {
>                                 "geometry": "POINT(37.699518 55.794568)",
>                                 "id": "9"
>                             },
>                             {
>                                 "geometry": "POINT(37.690796 55.793155)",
>                                 "id": "10"
>                             },
>                             {
>                                 "geometry": "POINT(37.686904 55.791661)",
>                                 "id": "11"
>                             },
>                             {
>                                 "geometry": "POINT(37.680983 55.789358)",
>                                 "id": "12"
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 1318,
>                 "id": "3",
>                 "moving_duration": 360,
>                 "platforms": {
>                     "names": [
>                         "Малая Остроумовская",
>                         "Клуб Русакова - Сцена Мельников"
>                     ]
>                 },
>                 "routes": [
>                     {
>                         "color": "#eb5a2b",
>                         "names": [
>                             "13",
>                             "Т1",
>                             "7"
>                         ],
>                         "subtype": "tram",
>                         "subtype_name": "трамвай"
>                     }
>                 ],
>                 "type": "passage",
>                 "waiting_duration": 28,
>                 "waypoint": {
>                     "combined": false,
>                     "comment": "",
>                     "name": "Трамвайное депо им. Русакова",
>                     "subtype": "tram"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "entrances": [
>                             {
>                                 "color": "#56c09c",
>                                 "exit": true,
>                                 "exit_comment": "ул. Стромынка, 2-й Полевой переулок, ул. Барболина, торговый центр «Престиж-М», центр госуслуг \"Мои документы района Сокольники\", клиническая больница им. братьев Бахрушиных, центр борьбы с туберкулёзом (клиника №2)",
>                                 "geometry": "POINT(37.680915 55.789655)",
>                                 "line_name": "Большая кольцевая линия",
>                                 "metro_logo": "metro_moscow_11",
>                                 "name": "Сокольники",
>                                 "number": "4",
>                                 "show_other_station": true
>                             }
>                         ],
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.680966 55.789367, 37.680773 55.789272)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.680773 55.789272, 37.680719 55.789313, 37.680667 55.789340)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.680667 55.789340, 37.680664 55.789347, 37.680601 55.789454, 37.680889 55.789507, 37.681036 55.789564)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.681036 55.789564, 37.681016 55.789598)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.681016 55.789598, 37.680976 55.789666, 37.680915 55.789654)",
>                                 "z_first": 0,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.680915 55.789654, 37.680697 55.789611)",
>                                 "z_first": -1,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.680697 55.789611, 37.680551 55.789584, 37.680224 55.789901, 37.680197 55.789908, 37.680168 55.789905, 37.679935 55.789829)",
>                                 "z_first": -1,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.679935 55.789829, 37.680086 55.789683, 37.679954 55.789640, 37.679911 55.789682, 37.679160 55.790415)",
>                                 "z_first": -1,
>                                 "z_last": -2
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 295,
>                 "id": "13",
>                 "moving_duration": 269,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "crossing",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 300 м",
>                     "name": "Метро Сокольники · 4C",
>                     "subtype": "pedestrian"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.679160 55.790415, 37.678544 55.791015, 37.676497 55.792584, 37.675917 55.792970, 37.675273 55.793344, 37.674479 55.793658, 37.673557 55.793959, 37.672613 55.794225, 37.671583 55.794406, 37.670553 55.794514, 37.669480 55.794563, 37.660403 55.794599, 37.659309 55.794623, 37.658279 55.794756, 37.654502 55.795286, 37.653408 55.795383, 37.652271 55.795407, 37.651241 55.795359, 37.650018 55.795190, 37.643945 55.793996, 37.642894 55.793851, 37.641950 55.793766, 37.641305 55.793735, 37.634533 55.793908)"
>                             }
>                         ],
>                         "platforms": [
>                             {
>                                 "geometry": "POINT(37.679160 55.790415)",
>                                 "id": "18"
>                             },
>                             {
>                                 "geometry": "POINT(37.634533 55.793908)",
>                                 "id": "19"
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 3033,
>                 "id": "14",
>                 "metro": {
>                     "boarding_parts_suggest": [
>                         2,
>                         3
>                     ],
>                     "boarding_parts_suggest_5_wagons": [
>                         3,
>                         4
>                     ],
>                     "color": "#56c09c",
>                     "exit_comment": "",
>                     "exit_entrance_number": "",
>                     "line_name": "Большая кольцевая линия",
>                     "ui_direction_suggest": "в сторону станции «Рижская»"
>                 },
>                 "moving_duration": 240,
>                 "platforms": {
>                     "penultimate_stop": ""
>                 },
>                 "routes": null,
>                 "type": "passage",
>                 "waiting_duration": 90,
>                 "waypoint": {
>                     "combined": false,
>                     "comment": "",
>                     "name": "Сокольники",
>                     "subtype": "metro"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.634533 55.793908, 37.635736 55.793877, 37.635926 55.793872, 37.635938 55.794025, 37.635912 55.794050, 37.635899 55.794101, 37.636225 55.794247, 37.636302 55.794193, 37.636668 55.794160, 37.636653 55.794107, 37.636509 55.793613)",
>                                 "z_first": -2,
>                                 "z_last": -1
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 250,
>                 "id": "20",
>                 "moving_duration": 195,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "crossing",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "переход",
>                     "name": "Рижская",
>                     "subtype": "pedestrian"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.636509 55.793613, 37.636698 55.794277, 37.638788 55.807856, 37.638915 55.808717, 37.638915 55.808717, 37.639231 55.810886, 37.639660 55.812547, 37.639864 55.813308, 37.640157 55.814045, 37.640576 55.814806, 37.641154 55.816676, 37.641341 55.817512, 37.641399 55.818401, 37.641390 55.820409, 37.641420 55.821135)"
>                             }
>                         ],
>                         "platforms": [
>                             {
>                                 "geometry": "POINT(37.636509 55.793613)",
>                                 "id": "26"
>                             },
>                             {
>                                 "geometry": "POINT(37.638915 55.808717)",
>                                 "id": "27"
>                             },
>                             {
>                                 "geometry": "POINT(37.641420 55.821135)",
>                                 "id": "28"
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 3084,
>                 "id": "21",
>                 "metro": {
>                     "boarding_parts_suggest": [
>                         3
>                     ],
>                     "boarding_parts_suggest_5_wagons": [
>                         4
>                     ],
>                     "color": "#fe7f01",
>                     "exit_comment": "ул. Космонавтов, проспект Мира, 146, Ярославская ул., Гостиница \"Космос\"",
>                     "exit_entrance_number": "4",
>                     "line_name": "Калужско-Рижская линия",
>                     "ui_direction_suggest": "в сторону станции «Медведково»",
>                     "ui_station_count": "1 станция"
>                 },
>                 "moving_duration": 240,
>                 "platforms": {
>                     "names": [
>                         "Алексеевская"
>                     ],
>                     "penultimate_stop": "Алексеевская"
>                 },
>                 "routes": null,
>                 "type": "passage",
>                 "waiting_duration": 90,
>                 "waypoint": {
>                     "combined": false,
>                     "comment": "",
>                     "name": "Рижская",
>                     "subtype": "metro"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "entrances": [
>                             {
>                                 "color": "#fe7f01",
>                                 "exit": true,
>                                 "exit_comment": "ул. Космонавтов, проспект Мира, 146, Ярославская ул., Гостиница \"Космос\"",
>                                 "geometry": "POINT(37.641114 55.819993)",
>                                 "metro_logo": "metro_moscow_6",
>                                 "name": "ВДНХ",
>                                 "number": "4",
>                                 "show_other_station": false
>                             }
>                         ],
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.641420 55.821134, 37.641395 55.820528, 37.641237 55.820530, 37.641055 55.820533, 37.641044 55.820532, 37.641033 55.820527, 37.640926 55.820423, 37.640647 55.819896, 37.640486 55.819744, 37.640444 55.819671, 37.640446 55.819662, 37.640460 55.819656, 37.640507 55.819640, 37.640718 55.819839)",
>                                 "z_first": -1,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.640718 55.819839, 37.640888 55.819781, 37.640926 55.819816)",
>                                 "z_first": -1,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.640926 55.819816, 37.641112 55.819991)",
>                                 "z_first": -1,
>                                 "z_last": -1
>                             },
>                             {
>                                 "selection": "LINESTRING(37.641112 55.819991, 37.641201 55.820075, 37.641292 55.820163, 37.641339 55.820208, 37.641494 55.820353, 37.641545 55.820400, 37.642069 55.820892, 37.641883 55.820954, 37.641737 55.821003, 37.641765 55.821037, 37.641777 55.821051, 37.641767 55.821066, 37.641753 55.821076, 37.641595 55.821125, 37.641504 55.821039)",
>                                 "z_first": -1,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.641504 55.821039, 37.641507 55.821029)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 431,
>                 "id": "29",
>                 "moving_duration": 436,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 440 м",
>                     "name": "ВДНХ",
>                     "subtype": "pedestrian"
>                 }
>             },
>             {
>                 "distance": 0,
>                 "id": "30",
>                 "moving_duration": 0,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "Вы на месте в 17:24.",
>                     "name": "",
>                     "subtype": "finish"
>                 }
>             }
>         ],
>         "pedestrian": false,
>         "route_id": "moscow-ctx-back.m9/ctxrouting/17727183120000.00000",
>         "schedules": [
>             {
>                 "origin_from": "eta",
>                 "precise_time": "16:52",
>                 "start_time": 60720,
>                 "start_time_utc": 1772718720,
>                 "type": "precise"
>             },
>             {
>                 "origin_from": "eta",
>                 "precise_time": "16:53",
>                 "start_time": 60780,
>                 "start_time_utc": 1772718780,
>                 "type": "precise"
>             },
>             {
>                 "origin_from": "eta",
>                 "precise_time": "16:58",
>                 "start_time": 61080,
>                 "start_time_utc": 1772719080,
>                 "type": "precise"
>             },
>             {
>                 "origin_from": "eta",
>                 "precise_time": "17:01",
>                 "start_time": 61260,
>                 "start_time_utc": 1772719260,
>                 "type": "precise"
>             }
>         ],
>         "total_distance": 8939,
>         "total_duration": 2328,
>         "total_walkway_distance": "пешком 20 мин",
>         "transfer_count": 2,
>         "transport": [
>             "pedestrian",
>             "bus",
>             "trolleybus",
>             "tram",
>             "shuttle_bus",
>             "metro",
>             "suburban_train",
>             "funicular_railway",
>             "monorail",
>             "river_transport",
>             "cable_car",
>             "light_rail",
>             "premetro",
>             "light_metro",
>             "aeroexpress",
>             "mcd",
>             "mcc"
>         ],
>         "waypoints": [
>             {
>                 "combined": false,
>                 "routes_names": [
>                     "13",
>                     "7",
>                     "Т1"
>                 ],
>                 "subtype": "tram"
>             },
>             {
>                 "combined": false,
>                 "routes_names": [
>                     "Большая кольцевая линия"
>                 ],
>                 "subtype": "metro"
>             },
>             {
>                 "combined": false,
>                 "routes_names": [
>                     "Калужско-Рижская линия"
>                 ],
>                 "subtype": "metro"
>             }
>         ]
>     },
>     {
>         "crossing_count": 0,
>         "id": "31",
>         "movements": [
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.697461 55.798227, 37.697219 55.798105)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697219 55.798105, 37.696846 55.798442, 37.696773 55.798416, 37.696651 55.798526, 37.696566 55.798495, 37.696479 55.798464, 37.696468 55.798491, 37.696255 55.798682, 37.696146 55.798780, 37.696077 55.798843, 37.695057 55.799763, 37.694602 55.800173, 37.694537 55.800239, 37.694243 55.800507, 37.694229 55.800526, 37.694197 55.800540, 37.694151 55.800542, 37.692213 55.800149, 37.692207 55.800147, 37.692178 55.800202, 37.692165 55.800246)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.692165 55.800246, 37.692111 55.800420)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.692111 55.800420, 37.691998 55.800791, 37.691872 55.801172)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.691872 55.801172, 37.691668 55.801667, 37.691519 55.802111, 37.691425 55.802391, 37.691121 55.802404, 37.691043 55.802426, 37.690760 55.802501)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.690760 55.802501, 37.690329 55.802565, 37.690284 55.802572, 37.689865 55.802584, 37.689708 55.802600, 37.689474 55.802625, 37.689262 55.802597, 37.689094 55.802576, 37.688655 55.802660)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.688655 55.802660, 37.688643 55.802662)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.688643 55.802662, 37.688763 55.802770)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.688763 55.802770, 37.688736 55.802779)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 943,
>                 "id": "32",
>                 "moving_duration": 678,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 950 м",
>                     "name": "",
>                     "subtype": "start"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.688736 55.802779, 37.691783 55.805522, 37.691783 55.805522, 37.691818 55.805554, 37.691845 55.805605, 37.691850 55.805654, 37.691833 55.805706, 37.691801 55.805749, 37.688260 55.808460, 37.688260 55.808460, 37.685191 55.810809, 37.685191 55.810809, 37.685033 55.810930, 37.684952 55.810992, 37.684916 55.811028, 37.684896 55.811062, 37.684892 55.811096, 37.684896 55.811129, 37.684909 55.811162, 37.686836 55.813675, 37.686944 55.813828, 37.686980 55.813929, 37.686960 55.814036, 37.686939 55.814092, 37.686932 55.814099, 37.686852 55.814155, 37.685514 55.815093, 37.685514 55.815093, 37.685416 55.815161, 37.685416 55.815161, 37.685287 55.815223, 37.685095 55.815285, 37.684827 55.815345, 37.683910 55.815484, 37.683910 55.815484, 37.683906 55.815485, 37.683505 55.815543, 37.683137 55.815632, 37.682842 55.815735, 37.679923 55.817113, 37.679697 55.817198, 37.679697 55.817198, 37.679452 55.817263, 37.679197 55.817316, 37.678881 55.817370, 37.678881 55.817370, 37.676014 55.817855, 37.675427 55.817966, 37.674852 55.818113, 37.670645 55.819328, 37.670645 55.819328, 37.670268 55.819436, 37.670268 55.819436, 37.670210 55.819453, 37.670210 55.819453, 37.668247 55.820018, 37.668247 55.820018, 37.667630 55.820196, 37.667630 55.820196, 37.667327 55.820283, 37.665856 55.820705, 37.665856 55.820705, 37.664176 55.821188, 37.662182 55.821803, 37.662182 55.821803, 37.658375 55.822966, 37.658375 55.822966, 37.657575 55.823211, 37.652794 55.824836, 37.652402 55.824974, 37.652402 55.824974, 37.652265 55.825022, 37.651428 55.825471, 37.651068 55.825617, 37.650897 55.825687, 37.650698 55.825761, 37.648796 55.826395)"
>                             }
>                         ],
>                         "platforms": [
>                             {
>                                 "geometry": "POINT(37.688736 55.802779)",
>                                 "id": "46"
>                             },
>                             {
>                                 "geometry": "POINT(37.691783 55.805522)",
>                                 "id": "47"
>                             },
>                             {
>                                 "geometry": "POINT(37.688260 55.808460)",
>                                 "id": "48"
>                             },
>                             {
>                                 "geometry": "POINT(37.685191 55.810809)",
>                                 "id": "49"
>                             },
>                             {
>                                 "geometry": "POINT(37.685514 55.815093)",
>                                 "id": "50"
>                             },
>                             {
>                                 "geometry": "POINT(37.678881 55.817370)",
>                                 "id": "51"
>                             },
>                             {
>                                 "geometry": "POINT(37.670645 55.819328)",
>                                 "id": "52"
>                             },
>                             {
>                                 "geometry": "POINT(37.662182 55.821803)",
>                                 "id": "53"
>                             },
>                             {
>                                 "geometry": "POINT(37.658375 55.822966)",
>                                 "id": "54"
>                             },
>                             {
>                                 "geometry": "POINT(37.652402 55.824974)",
>                                 "id": "55"
>                             },
>                             {
>                                 "geometry": "POINT(37.648796 55.826395)",
>                                 "id": "56"
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 4263,
>                 "id": "33",
>                 "moving_duration": 780,
>                 "platforms": {
>                     "names": [
>                         "Большая Оленья",
>                         "2-й Ширяевский пер.",
>                         "Большая Ширяевская",
>                         "Ростокинский проезд",
>                         "Институт иностранных языков",
>                         "Станция юных натуралистов",
>                         "пл. Академика Люльки",
>                         "Бориса Галушкина д.17",
>                         "Ярославская"
>                     ]
>                 },
>                 "routes": [
>                     {
>                         "color": "#eb5a2b",
>                         "names": [
>                             "25"
>                         ],
>                         "subtype": "tram",
>                         "subtype_name": "трамвай"
>                     }
>                 ],
>                 "type": "passage",
>                 "waiting_duration": 270,
>                 "waypoint": {
>                     "combined": false,
>                     "comment": "",
>                     "name": "Майский просек",
>                     "subtype": "tram"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.648796 55.826395, 37.648862 55.826459)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.648862 55.826459, 37.648624 55.826537, 37.648520 55.826563, 37.648211 55.826631, 37.648173 55.826650, 37.648163 55.826660, 37.648136 55.826652, 37.648073 55.826591)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.648073 55.826591, 37.647982 55.826506)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.647982 55.826506, 37.647935 55.826465, 37.647864 55.826404, 37.647828 55.826373, 37.646517 55.825081, 37.645719 55.824322, 37.645260 55.823904, 37.645026 55.823696, 37.644816 55.823497, 37.644672 55.823352, 37.644411 55.823145, 37.643613 55.822410, 37.643656 55.822397, 37.643382 55.822134, 37.643203 55.821964, 37.643018 55.821773, 37.642977 55.821735)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.642977 55.821735, 37.642882 55.821644)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.642882 55.821644, 37.642812 55.821579, 37.642669 55.821442, 37.642378 55.821171, 37.642309 55.821107, 37.642222 55.821021, 37.642069 55.820892, 37.641883 55.820954, 37.641737 55.821003, 37.641765 55.821037, 37.641777 55.821051, 37.641767 55.821066, 37.641753 55.821076, 37.641595 55.821125, 37.641504 55.821039)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.641504 55.821039, 37.641507 55.821029)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 848,
>                 "id": "57",
>                 "moving_duration": 640,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 850 м",
>                     "name": "Проспект Мира",
>                     "subtype": "pedestrian"
>                 }
>             },
>             {
>                 "distance": 0,
>                 "id": "58",
>                 "moving_duration": 0,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "Вы на месте в 17:24.",
>                     "name": "",
>                     "subtype": "finish"
>                 }
>             }
>         ],
>         "pedestrian": false,
>         "route_id": "moscow-ctx-back.m9/ctxrouting/17727183120000.00000",
>         "schedules": [
>             {
>                 "precise_time": "17:01",
>                 "start_time": 61260,
>                 "start_time_utc": 1772719260,
>                 "type": "precise"
>             },
>             {
>                 "precise_time": "17:11",
>                 "start_time": 61860,
>                 "start_time_utc": 1772719860,
>                 "type": "precise"
>             },
>             {
>                 "precise_time": "17:24",
>                 "start_time": 62640,
>                 "start_time_utc": 1772720640,
>                 "type": "precise"
>             },
>             {
>                 "precise_time": "17:36",
>                 "start_time": 63360,
>                 "start_time_utc": 1772721360,
>                 "type": "precise"
>             }
>         ],
>         "total_distance": 6054,
>         "total_duration": 2368,
>         "total_walkway_distance": "пешком 21 мин",
>         "transfer_count": 0,
>         "waypoints": [
>             {
>                 "combined": false,
>                 "routes_names": [
>                     "25"
>                 ],
>                 "subtype": "tram"
>             }
>         ]
>     },
>     {
>         "crossing_count": 0,
>         "id": "59",
>         "movements": [
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.697461 55.798227, 37.697219 55.798105)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697219 55.798105, 37.696846 55.798442, 37.696913 55.798465, 37.697097 55.798530, 37.697169 55.798555)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697169 55.798555, 37.697179 55.798578, 37.697239 55.798712, 37.697257 55.798766, 37.697271 55.798807, 37.697283 55.798855, 37.697316 55.798894, 37.697373 55.798924, 37.697344 55.799044, 37.697373 55.799165)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697373 55.799165, 37.697336 55.799173, 37.697319 55.799189, 37.697312 55.799205, 37.697312 55.799216, 37.697311 55.799245, 37.697306 55.799513, 37.697305 55.799548, 37.697340 55.799579, 37.697414 55.799597, 37.697602 55.799600, 37.697758 55.799602)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697758 55.799602, 37.697797 55.799705, 37.697797 55.799785, 37.697792 55.800052, 37.697707 55.800163, 37.697603 55.800241)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697603 55.800241, 37.697599 55.800487)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.697599 55.800487, 37.698127 55.800700, 37.698175 55.801181, 37.698172 55.801194, 37.698166 55.801209, 37.698148 55.801220, 37.698123 55.801228, 37.698093 55.801236, 37.698080 55.801276, 37.698069 55.801333, 37.698057 55.801363, 37.698121 55.801383, 37.698177 55.801414, 37.698228 55.801461, 37.698339 55.801460, 37.698442 55.801463, 37.698469 55.801445, 37.698502 55.801435, 37.698546 55.801430, 37.699031 55.801478, 37.699181 55.801497, 37.699362 55.801514, 37.699412 55.801519, 37.699633 55.801539, 37.699757 55.801565, 37.699887 55.801601, 37.700890 55.801933, 37.701170 55.802010, 37.702352 55.802286, 37.703161 55.802510, 37.703468 55.802629, 37.704171 55.802825, 37.704450 55.802867, 37.704570 55.802901, 37.705703 55.803212, 37.705873 55.803259, 37.706145 55.803334, 37.706603 55.803460, 37.706942 55.803561, 37.707241 55.803652, 37.707213 55.803686, 37.707186 55.804016, 37.707151 55.804106, 37.707204 55.804110, 37.707139 55.804288)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.707139 55.804288, 37.707220 55.804366)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.707220 55.804366, 37.707143 55.804574, 37.707098 55.804701, 37.707167 55.804708)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.707167 55.804708, 37.707292 55.804723)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.707292 55.804723, 37.707312 55.804669)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 1205,
>                 "id": "60",
>                 "moving_duration": 867,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 1,3 км",
>                     "name": "",
>                     "subtype": "start"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.707312 55.804669, 37.706638 55.806534, 37.706486 55.806866, 37.706486 55.806866, 37.706407 55.807038, 37.706084 55.807743, 37.706035 55.807876, 37.705796 55.808663, 37.705773 55.808723, 37.705744 55.808773, 37.705703 55.808819, 37.705699 55.808823, 37.703964 55.809913, 37.703964 55.809913, 37.703053 55.810485, 37.702896 55.810572, 37.702753 55.810643, 37.702591 55.810720, 37.701972 55.810999, 37.701730 55.811093, 37.701529 55.811163, 37.697667 55.812512, 37.697667 55.812512, 37.697577 55.812544, 37.697468 55.812589, 37.697389 55.812631, 37.697304 55.812685, 37.697201 55.812755, 37.695285 55.814300, 37.695285 55.814300, 37.695073 55.814471, 37.695005 55.814519, 37.694910 55.814576, 37.694437 55.814790, 37.694437 55.814790, 37.694374 55.814818, 37.694374 55.814818, 37.693834 55.815062, 37.692710 55.815512, 37.691279 55.816219, 37.691111 55.816299, 37.690935 55.816377, 37.690742 55.816451, 37.690543 55.816517, 37.689091 55.816899, 37.689091 55.816899, 37.688232 55.817120, 37.688133 55.817135, 37.688044 55.817144, 37.687983 55.817146, 37.687925 55.817140, 37.685300 55.816091, 37.685151 55.816005, 37.685146 55.816002, 37.685043 55.815903, 37.685039 55.815899, 37.684968 55.815746, 37.684968 55.815746, 37.684943 55.815685, 37.684943 55.815679, 37.684943 55.815679, 37.684915 55.815595, 37.684858 55.815490, 37.684811 55.815453, 37.684746 55.815427, 37.684666 55.815413, 37.684585 55.815409, 37.683910 55.815484, 37.683910 55.815484, 37.683906 55.815485, 37.683505 55.815543, 37.683137 55.815632, 37.682842 55.815735, 37.679923 55.817113, 37.679697 55.817198, 37.679697 55.817198, 37.679452 55.817263, 37.679197 55.817316, 37.678881 55.817370, 37.678881 55.817370, 37.676014 55.817855, 37.675427 55.817966, 37.674852 55.818113, 37.670645 55.819328, 37.670645 55.819328, 37.670268 55.819436, 37.670268 55.819436, 37.670210 55.819453, 37.670210 55.819453, 37.668247 55.820018, 37.668247 55.820018, 37.667630 55.820196, 37.667630 55.820196, 37.667327 55.820283, 37.665856 55.820705, 37.665856 55.820705, 37.664176 55.821188, 37.662182 55.821803, 37.662182 55.821803, 37.658375 55.822966, 37.658375 55.822966, 37.657575 55.823211, 37.652794 55.824836, 37.652402 55.824974, 37.652402 55.824974, 37.652265 55.825022, 37.651428 55.825471, 37.651068 55.825617, 37.650897 55.825687, 37.650698 55.825761, 37.648796 55.826395)"
>                             }
>                         ],
>                         "platforms": [
>                             {
>                                 "geometry": "POINT(37.707312 55.804669)",
>                                 "id": "76"
>                             },
>                             {
>                                 "geometry": "POINT(37.706486 55.806866)",
>                                 "id": "77"
>                             },
>                             {
>                                 "geometry": "POINT(37.703964 55.809913)",
>                                 "id": "78"
>                             },
>                             {
>                                 "geometry": "POINT(37.697667 55.812512)",
>                                 "id": "79"
>                             },
>                             {
>                                 "geometry": "POINT(37.694374 55.814818)",
>                                 "id": "80"
>                             },
>                             {
>                                 "geometry": "POINT(37.689091 55.816899)",
>                                 "id": "81"
>                             },
>                             {
>                                 "geometry": "POINT(37.684968 55.815746)",
>                                 "id": "82"
>                             },
>                             {
>                                 "geometry": "POINT(37.678881 55.817370)",
>                                 "id": "83"
>                             },
>                             {
>                                 "geometry": "POINT(37.670645 55.819328)",
>                                 "id": "84"
>                             },
>                             {
>                                 "geometry": "POINT(37.662182 55.821803)",
>                                 "id": "85"
>                             },
>                             {
>                                 "geometry": "POINT(37.658375 55.822966)",
>                                 "id": "86"
>                             },
>                             {
>                                 "geometry": "POINT(37.652402 55.824974)",
>                                 "id": "87"
>                             },
>                             {
>                                 "geometry": "POINT(37.648796 55.826395)",
>                                 "id": "88"
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 4809,
>                 "id": "61",
>                 "moving_duration": 840,
>                 "platforms": {
>                     "names": [
>                         "Телерадиокомпания МИР",
>                         "1-я Прогонная",
>                         "Инновационный университет",
>                         "Богородский храм",
>                         "Богатырский мост",
>                         "Ростокинский проезд",
>                         "Институт иностранных языков",
>                         "Станция юных натуралистов",
>                         "пл. Академика Люльки",
>                         "Бориса Галушкина д.17",
>                         "Ярославская"
>                     ]
>                 },
>                 "routes": [
>                     {
>                         "color": "#eb5a2b",
>                         "names": [
>                             "11"
>                         ],
>                         "subtype": "tram",
>                         "subtype_name": "трамвай"
>                     }
>                 ],
>                 "type": "passage",
>                 "waiting_duration": 1161,
>                 "waypoint": {
>                     "combined": false,
>                     "comment": "",
>                     "name": "Мосгорсуд",
>                     "subtype": "tram"
>                 }
>             },
>             {
>                 "alternatives": [
>                     {
>                         "geometry": [
>                             {
>                                 "selection": "LINESTRING(37.648796 55.826395, 37.648862 55.826459)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.648862 55.826459, 37.648624 55.826537, 37.648520 55.826563, 37.648211 55.826631, 37.648173 55.826650, 37.648163 55.826660, 37.648136 55.826652, 37.648073 55.826591)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.648073 55.826591, 37.647982 55.826506)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.647982 55.826506, 37.647935 55.826465, 37.647864 55.826404, 37.647828 55.826373, 37.646517 55.825081, 37.645719 55.824322, 37.645260 55.823904, 37.645026 55.823696, 37.644816 55.823497, 37.644672 55.823352, 37.644411 55.823145, 37.643613 55.822410, 37.643656 55.822397, 37.643382 55.822134, 37.643203 55.821964, 37.643018 55.821773, 37.642977 55.821735)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.642977 55.821735, 37.642882 55.821644)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.642882 55.821644, 37.642812 55.821579, 37.642669 55.821442, 37.642378 55.821171, 37.642309 55.821107, 37.642222 55.821021, 37.642069 55.820892, 37.641883 55.820954, 37.641737 55.821003, 37.641765 55.821037, 37.641777 55.821051, 37.641767 55.821066, 37.641753 55.821076, 37.641595 55.821125, 37.641504 55.821039)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             },
>                             {
>                                 "selection": "LINESTRING(37.641504 55.821039, 37.641507 55.821029)",
>                                 "z_first": 0,
>                                 "z_last": 0
>                             }
>                         ]
>                     }
>                 ],
>                 "distance": 848,
>                 "id": "89",
>                 "moving_duration": 640,
>                 "platforms": null,
>                 "routes": null,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "пешком 850 м",
>                     "name": "Проспект Мира",
>                     "subtype": "pedestrian"
>                 }
>             },
>             {
>                 "distance": 0,
>                 "id": "90",
>                 "moving_duration": 0,
>                 "type": "walkway",
>                 "waiting_duration": 0,
>                 "waypoint": {
>                     "comment": "Вы на месте в 17:43.",
>                     "name": "",
>                     "subtype": "finish"
>                 }
>             }
>         ],
>         "pedestrian": false,
>         "route_id": "moscow-ctx-back.m9/ctxrouting/17727183120000.00000",
>         "schedules": [
>             {
>                 "origin_from": "eta",
>                 "precise_time": "17:19",
>                 "start_time": 62340,
>                 "start_time_utc": 1772720340,
>                 "type": "precise"
>             }
>         ],
>         "total_distance": 6862,
>         "total_duration": 3508,
>         "total_walkway_distance": "пешком 24 мин",
>         "transfer_count": 0,
>         "waypoints": [
>             {
>                 "combined": false,
>                 "routes_names": [
>                     "11"
>                 ],
>                 "subtype": "tram"
>             }
>         ]
>     }
> ]
> ```

Если вы выберете вид транспорта, не представленный на территории между точками маршрута, Routing API попытается построить пешеходный маршрут. Подробнее см. в разделе [Транспорт и пересадки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/examples/options#route-transport).

Например, если для координат из примера выше вы укажете способ передвижения `"transport": ["cable_car"]` (канатная дорога), вернётся пустой ответ, т. к. расстояние между точками превышает 3,5 км.
