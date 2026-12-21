# Обзор

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview

Isochrone API позволяет строить на карте изохроны (зоны доступности):

-   Области, до границ которых можно добраться от заданной точки за указанное время. Например, определить зону доставки ресторана для курьеров на автомобиле.
-   Области, от границ которых можно добраться до заданной точки за указанное время. Например, построить область, в рамках которой можно добраться пешком до станции метро за 10 минут.

## Основные возможности

При построении зон доступности вы можете указать:

-   Время в пути. По умолчанию можно задать до 5 промежутков времени, каждый из которых не превышает 3600 секунд. Чтобы увеличить длительность промежутков сверх лимита в 3600 секунд, напишите в [отдел продаж 2ГИС](https://dev.2gis.ru/api/routing#form).
-   Координаты точки.
-   Направление движения: от заданной точки к границам области или от границ к точке.
-   Способ передвижения:
    -   Пешком.
    -   На автомобиле.
    -   На велосипеде.
    -   На общественном транспорте: метро, трамвае, автобусе, троллейбусе, речном транспорте и т. д.
-   Время начала движения (время отправления). Укажите, чтобы для расчёта использовалась информация о статистических пробках, а не текущих.
-   Уровень детализации полигонов на карте.
-   Детализацию статусов построения.

Для каждой зоны доступности рассчитывается полная геометрия в текстовом формате WKT (Well-Known Text).

Больше информации о параметрах см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/reference/isochrone_200).

## Пример работы

```html
<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Isochrone API</title>
<meta name="description" content="Построение зон доступности с помощью Isochrone API" />
<style>
  html,
  body,
  #container {
    margin: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }

  .start-banner {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 300px;
    background: #F2F2F2;
    padding: 12px 16px;
    border-radius: 6px;
    font-family: 'Arial';
    font-size: 16px;
    color: #262626;
    text-align: center;
    z-index: 1000;
  }

  .controls {
    position: absolute;
    top: 10px;
    left: 10px;
    width: 240px;
    border-color: #D7D7D7;
    background: #FFFFFF;
    border-radius: 6px;
    padding: 8px 8px;
    z-index: 10;
  }

  .select-group {
    margin-top: 2px;
    margin-bottom: 12px;
  }

  .select-group label {
    font-family: 'Arial';
    font-size: 14px;
    color: #626262;
    padding: 0px 24px 8px 0px;
  }

  .select-group select {
    margin-top: 4px;
    border-color: #D7D7D7;
    border-radius: 6px;
    font-family: 'Arial';
    font-size: 16px;
    display: block;
    width: 100%;
    -webkit-appearance: none;
    appearance: none;
    padding: 8px 24px 8px 8px;
    background:
      url("/img/drop-down.svg") no-repeat right 12px center,
      #F2F2F2;
    background-size: 14px 14px;
    box-sizing: border-box;
  }

  .select:active {
    background-color: #F2F2F2;
    color: #262626;
  }

  .select:hover {
    background-color: #F2F2F2;
    color: #0041C3;
  }

  .select:disabled {
    background-color: #F2F2F2;
    color: #929292;
    cursor: not-allowed;
  }

</style>
</head>

<body>
<div id="container"></div>
<div class="controls">
  <div class="select-group">
    <label for="reverseSelect">Направление</label>
    <select id="reverseSelect" name="reverse">
      <option value="from" selected>От точки</option>
      <option value="to">К точке</option>
    </select>
  </div>
  <div class="select-group">
    <label for="transportSelect">Транспорт</label>
    <select id="transportSelect" name="transport">
      <option value="driving" selected>Автомобиль</option>
      <option value="walking">Пешком</option>
      <option value="bicycle">Велосипед</option>
      <option value="motorcycle">Мотоцикл</option>
      <option value="public_transport">Общественный транспорт</option>
    </select>
  </div>
  <div class="select-group" id="publicTransportGroup" style="display: none;">
    <label for="publicTransportTypesSelect">Вид общественного транспорта</label>
    <select id="publicTransportTypesSelect" name="publicTransportTypes">
      <option value="bus" selected>Автобус</option>
      <option value="metro">Метро</option>
      <option value="tram">Трамвай</option>
      <option value="trolleybus">Троллейбус</option>
    </select>
  </div>
  <div class="select-group">
    <label for="durationSelect">Время</label>
    <select id="durationSelect" name="duration">
      <option value="300">5 минут</option>
      <option value="600" selected>10 минут</option>
      <option value="900">15 минут</option>
      <option value="1200">20 минут</option>
    </select>
  </div>
</div>
<div id="startBanner" class="start-banner">
  Переставляйте точку на карте
</div>
<script src="https://mapgl.2gis.com/api/js/v1"></script>
<script>
  const reqUrl = "https://routing.api.2gis.com/isochrone/2.0.0?key=Your directions API access key";
  let start = {
    lat: 55.762590,
    lon: 37.668598,
  };

  const map = new mapgl.Map('container', {
    center: [start.lon, start.lat],
    zoom: 11.5,
    key: 'Your API access key',
  });

  const startBanner = document.getElementById('startBanner');
  map.on('click', () => {
    if (startBanner) {
      startBanner.style.display = 'none';
    }
  });

  const reverseSelectEl = document.getElementById('reverseSelect');
  const transportSelectEl = document.getElementById('transportSelect');
  const durationSelectEl = document.getElementById('durationSelect');
  const publicTransportGroupEl = document.getElementById('publicTransportGroup');
  const publicTransportTypesSelectEl = document.getElementById('publicTransportTypesSelect');

  let startMarker = new mapgl.Marker(map, {
    coordinates: [start.lon, start.lat],
    zIndex: 1000,
  });

  let polygonsOnMap = [];

  function renderGeometries(geometry, transport) {
    for (let polygon of polygonsOnMap) {
      polygon.destroy();
    }
    polygonsOnMap = [];

    if (transport === "public_transport") {
      let polygon_groups = [];

      const wkt_polygon_groups = geometry.replace("MULTIPOLYGON(((", "((").replace(")))", "))").split(")), ");
      for (let wkt_polygon_group_str of wkt_polygon_groups) {
        wkt_polygon_group_str = wkt_polygon_group_str.indexOf("))") == -1 ? wkt_polygon_group_str + "))" : wkt_polygon_group_str;
        const wkt_polygon_group = wkt_polygon_group_str.replace("((", "(").replace("))", ")").split("), ");

        let polygon_group = [];
        for (let wkt_polygon_str of wkt_polygon_group) {
          wkt_polygon_str = wkt_polygon_str.indexOf(")") == -1 ? wkt_polygon_str + ")" : wkt_polygon_str;
          let polygon = wkt_polygon_str.replace("(", "").replace(")", "").split(",").map((point) => point.trim().split(" ").map(Number));

          polygon_group.push(polygon);
        }

        polygon_groups.push(polygon_group);
      }

      for (let polygon_group of polygon_groups) {
        polygon = new mapgl.Polygon(map, {
          coordinates: polygon_group,
          strokeWidth: 3,
          strokeColor: '#B20709',
          color: 'rgba(28, 169, 30, 0.25)'
        });

        polygonsOnMap.push(polygon);
      }
    } else {
      const coordinates = geometry
        .replace("MULTIPOLYGON(((", "")
        .replace(")))", "")
        .split(",")
        .map((point) => point.trim().split(" ").map(Number));

      const polygon = new mapgl.Polygon(map, {
        coordinates: [coordinates],
        strokeWidth: 3,
        strokeColor: '#B20709',
        color: 'rgba(28, 169, 30, 0.25)'
      });
      polygonsOnMap.push(polygon);
    }
  }

  window.addEventListener("change", (evt) => {
    if (
      evt.target.name === "reverse" ||
      evt.target.name === "transport" ||
      evt.target.name === "duration" ||
      evt.target.name === "publicTransportTypes"
    ) {
      updateGeometries();
    }
  });

  transportSelectEl.addEventListener("change", () => {
    if (transportSelectEl.value === "public_transport") {
      publicTransportGroupEl.style.display = "block";
      reverseSelectEl.disabled = true;
    } else {
      publicTransportGroupEl.style.display = "none";
      reverseSelectEl.disabled = false;
    }
  });

  map.on('click', (event) => {
    if (!event?.lngLat) return;
    const [lon, lat] = event.lngLat;
    start = { lat, lon };
    startMarker.setCoordinates([lon, lat]);
    updateGeometries();

    if (startBanner) {
      startBanner.style.display = 'none';
    }

  });

  updateGeometries();

  function updateGeometries() {
    for (let polygon of polygonsOnMap) {
      polygon.destroy();
    }
    polygonsOnMap = [];

    const transport = transportSelectEl.value;
    const duration = Number(durationSelectEl.value);
    const body = {
      start,
      durations: [duration],
      transport,
      format: "wkt",
      start_time: new Date().toISOString()
    };

    if (transport === "public_transport") {
      body.public_transport_types = [publicTransportTypesSelectEl.value];
      delete body.reverse;
    } else {
      body.reverse = reverseSelectEl.value === "to";
    }

    fetch(reqUrl, {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(body)
    })
      .then((res) => {
        if (!res.ok) {
          throw new Error('HTTP error! Status: ' + res.status);
        }
        return res.json();
      })
      .then((parsed) => {
        if (parsed.isochrones && parsed.isochrones.length > 0) {
          renderGeometries(parsed.isochrones[0].geometry, transport);
        } else {
          console.error("No isochrones found in response");
        }
      })
      .catch((err) => console.error("Error fetching isochrone data:", err));
  }
</script>
</body>

</html>
```

Чтобы отредактировать код примера, нажмите **Source code** и далее **Codepen**.

## Начало работы

> [!TIP]
>
> **MCP-сервер**
>
> Используйте [MCP-сервер 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/ai/mcp-server/overview) для доступа к геоданным при работе с AI-агентами.

### 1\. Получите ключ доступа

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=api_isochrone)
2.  Создайте [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) или купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к API. Подробнее о стоимости сервиса см. в разделе [Тарифы](#tariffs).
    

### 2\. Отправьте запрос

Чтобы получить данные о зоне доступности, отправьте POST-запрос на endpoint `/isochrone/2.0.0`:

1.  В строке запроса укажите значение API-ключа в параметре `key`:
    
    ```bash
    https://routing.api.2gis.com/isochrone/2.0.0?key=API_KEY
    ```
    
2.  В теле запроса передайте JSON с необходимыми параметрами. Например, чтобы получить области карты, до границ которых можно добраться от заданной точки пешком за 10 и 20 минут, отправьте следующий запрос:
    
    ```bash
    {
        "start": {
            "lat": 55.76259,
            "lon": 37.668598
        },
        "durations": [600, 1200],
        "reverse": false,
        "transport": "walking"
    }
    ```
    

Более подробную информацию о параметрах см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/reference/isochrone_200).

#### Пример запроса

```bash
curl --request POST \
 --url 'https://routing.api.2gis.com/isochrone/2.0.0?key=API_KEY' \
 --header 'Content-Type: application/json' \
 --data '{
    "start": {
        "lat": 55.76259,
        "lon": 37.668598
    },
    "durations": [600, 1200],
    "reverse": false,
    "transport": "walking"
}'
```

Где:

-   `start` — координаты точки (широта и долгота), от которой будут построены зоны доступности.
-   `durations` — массив промежутков времени в пути в секундах: 600 секунд (10 минут) и 1200 секунд (20 минут). Для каждого значения времени строится отдельная зона доступности.
-   `reverse: false` — направление движения: от заданной точки.
-   `transport` — способ передвижения: пешком.

Дополнительно вы можете изменить направление движения (движение _к_ заданной точке, а не _от_), указать время начала движения и другие параметры: подробнее см. в [примерах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/examples).

#### Пример ответа

Запрос вернёт массив `isochrones`, который описывает две области карты, достижимые за заданные промежутки времени.

```json
{
    "isochrones": [
        {
            "duration": 1200,
            "geometry": "MULTIPOLYGON(((37.665254 55.751835, 37.666065 55.753546, 37.666963 55.752636, 37.670556 55.752863, 37.673251 55.752033, 37.672033 55.755423, 37.672955 55.7566, 37.674796 55.754775, 37.678641 55.754603, 37.683143 55.755922, 37.682855 55.757794, 37.681302 55.758455, 37.684031 55.75974, 37.686726 55.758849, 37.688167 55.759466, 37.687468 55.760565, 37.688937 55.760477, 37.689421 55.759274, 37.692501 55.759755, 37.691586 55.762201, 37.690023 55.762499, 37.691487 55.762853, 37.691112 55.764461, 37.688523 55.764471, 37.687624 55.76287, 37.686426 55.765026, 37.688138 55.766542, 37.686414 55.768058, 37.688616 55.768058, 37.687938 55.769751, 37.677743 55.774936, 37.67215 55.775246, 37.667861 55.772505, 37.668164 55.774797, 37.666065 55.775124, 37.664268 55.773989, 37.66337 55.774871, 37.656939 55.772181, 37.654349 55.772627, 37.653646 55.771002, 37.649783 55.770648, 37.647275 55.768564, 37.650169 55.767047, 37.64705 55.765531, 37.647739 55.75977, 37.649895 55.759178, 37.653354 55.753831, 37.656183 55.752292, 37.65798 55.752842, 37.661573 55.751622, 37.665254 55.751835)))",
            "start_point": {
                "lon": 37.66859801566192,
                "lat": 55.762589995531236
            },
            "attract_points": [
                {
                    "lon": 37.66859397324314,
                    "lat": 55.76279352485273
                }
            ]
        },
        {
            "duration": 600,
            "geometry": "MULTIPOLYGON(((37.661787 55.758335, 37.66769 55.760068, 37.668369 55.759247, 37.674587 55.759466, 37.674045 55.762558, 37.677784 55.76197, 37.680503 55.763004, 37.675793 55.764434, 37.677106 55.765026, 37.677114 55.767199, 37.66876 55.769283, 37.659777 55.76685, 37.657015 55.762499, 37.658878 55.76182, 37.660094 55.762499, 37.661787 55.758335)))",
            "start_point": {
                "lon": 37.66859801566192,
                "lat": 55.762589995531236
            },
            "attract_points": [
                {
                    "lon": 37.66859397324314,
                    "lat": 55.76279352485273
                }
            ]
        }
    ],
    "format": "wkt",
    "transport": "walking",
    "status": "OK",
    "generation_time": 0
}
```

Где:

-   `isochrones` — массив с данными о зонах доступности:
    -   `duration` — промежуток времени в пути в секундах, для которого рассчитана зона доступности.
    -   `geometry` — геометрия зоны доступности (мультиполигон) в формате `WKT`.
    -   `start_point` — координаты точки (широта и долгота), заданной в запросе.
    -   `attract_points` — координаты точки притяжки, использованной для построения зоны. Могут незначительно отличаться от координат заданной точки (`start_point`).
-   `format` — формат геометрии в ответе: WKT (Well-Known Text).
-   `transport` – способ передвижения, для которого построены зоны доступности.
-   `status` — статус обработки запроса.
-   `generation_time` — время генерации ответа в секундах.

Подробнее о каждом параметре см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/reference/isochrone_200).

## Тарифы и лимиты

-   Стоимость сервиса рассчитывается исходя из количества успешных запросов в месяц.
-   Для демо-ключей и ключей, созданных в рамках подписки, действуют лимиты на использование сервиса.
-   Актуальную стоимость и лимиты см. в инструкции [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).

## Варианты размещения

-   **Облако**: все актуальные методы Isochrone API доступны через публичные endpoint-ы 2ГИС.
-   **On-Premise**: все актуальные методы Isochrone API доступны при установке API-платформы 2ГИС в закрытом контуре. Подробнее см. в разделе [API-платформа для сервера](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary).

Методы, отмеченные как `deprecated`, устарели и не поддерживаются в обоих вариантах размещения.

## Помощь

-   Если у вас возникли вопросы при работе с API, задайте их AI-ассистенту (в правом нижнем углу сайта), воспользуйтесь поиском по документации или отправьте электронное письмо на [api@2gis.ru](mailto:api@2gis.ru).
    
-   Если вы хотите обсудить возможности API или его интеграцию с вашим продуктом, обратитесь к менеджеру.
    
    [Получить консультацию](https://dev.2gis.ru/api/routing)
