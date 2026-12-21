# glTF-плагин версии 1

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/gltf-plugin

glTF-плагин является альтернативным способом показать glTF-модели на карте, в дополнение к [основному](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/models), использующему редактор стилей и источник данных.

Использование плагина наиболее удобно в случаях, когда на карте нужно показать несколько моделей, не затрагивая при этом базовый картографический стиль.

С помощью плагина вы можете:

-   загружать glTF-модели на карту;
-   показывать и скрывать модели на карте;
-   показывать POI с информацией при наведении на ту или иную модель;
-   отображать этажные планы.

> [!NOTE]
>
> **Различия между версиями**
>
> В первой версии плагина используется библиотека Three.js версии 0.150.1. Чтобы работать с моделями только силами движка MapGL, используйте [вторую версию плагина](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/gltf2-plugin).

## Подключение плагина

Подключите плагин одним из следующих способов:

-   **Подключение как внешнего скрипта**
    
    Чтобы воспользоваться плагином, подключите его к себе на страницу:
    
    ```html
    <script src="https://unpkg.com/@2gis/mapgl-gltf@^1/dist/bundle.js"></script>
    ```
    
    Главный класс плагина будет доступен в пространстве имён `mapgl`:
    
    ```js
    const plugin = new mapgl.GltfPlugin(map);
    ```
    
-   **Установка через npm**
    
    ```text
    npm install @2gis/mapgl-gltf@^1
    ```
    

## Инициализация

По умолчанию плагин настроен таким образом, чтобы вы могли использовать его без дополнительных настроек. Чтобы инициализировать плагин, передайте существующий экземпляр карты в конструктор плагина:

```js
const plugin = new GltfPlugin(map);
```

## Дополнительные опции

Чтобы настроить дополнительные опции, передайте их вторым аргументом в конструктор плагина:

```js
const plugin = new GltfPlugin(map, {
    modelsLoadStrategy: 'waitAll',
    dracoScriptsUrl: 'libs/draco/',
    ambientLight: { color: '#ffffff', intencity: 2.5 },
});
```

### Отображение сжатых моделей (`dracoScriptsUrl`)

Чтобы отобразить glTF-модели, сжатые алгоритмом [Draco](https://google.github.io/draco/), необходимо использовать декодер. Дополнительных настроек плагина по умолчанию не требуется.

Если вы установили плагин как npm-пакет, рекомендуется использовать декодеры, которые поставляются вместе с плагином, чтобы избежать запросов на сервер `unpkg`. Чтобы начать использовать декодеры:

1.  Скопируйте декодеры в свой проект.
    
    Чтобы правильно настроить копирование файлов декодера в вашем проекте, обратитесь к документации используемого JavaScript-бандлера.
    
2.  При инициализации плагина добавьте опцию `dracoScriptsUrl`. В этой опции укажите путь до директории с декодерами Draco, по которому они будут доступны вашим пользователям.
    
    Пример использования опции:
    
    ```js
    const plugin = new GltfPlugin(map, {
        dracoScriptsUrl: 'libs/draco/',
    });
    ```
    

После установки пакета плагина с помощью npm декодеры будут находиться в директории `node_modules/@2gis/mapgl-gltf/dist/libs/draco`.

### Дополнительные настройки освещения (`ambientLight`)

Можно указать дополнительные настройки освещения, если нужно сделать модель темнее или светлее. В плагине используется модель амбиентного освещения, с помощью которой задается равномерное освещение со всех сторон модели:

```js
const plugin = new GltfPlugin(map, {
    ambientLight: { color: '#ffffff', intencity: 2.5 },
});
```

Параметры:

-   `color` — цвет амбиентного освещения, по умолчанию белый (`#ffffff`).
-   `intencity` — интенсивность освещения, по умолчанию `1`.

### Стратегия загрузки моделей (`modelsLoadStrategy`)

Можно настроить стратегию загрузки моделей:

-   `waitAll` — для ожидания загрузки всех моделей перед их отображением на карте.
-   `dontWaitAll` — модели будут появляться на карте по мере их загрузки.

Пример:

```js
const plugin = new GltfPlugin(map, {
    modelsLoadStrategy: 'waitAll',
});
```

### Базовый URL-адрес для загрузки моделей (`modelsBaseUrl`)

Если URL модели задан без `http://` или `https://` и доменного имени, модели будут загружаться относительно `modelsBaseUrl`. По умолчанию базовый URL-адрес равен пустой строке, то есть модели будут загружаться относительно хоста веб-приложения (например, `https://example.com/<model>`).

Пример использования опции:

```js
const plugin = new GltfPlugin(map, {
    modelsBaseUrl: 'https://example.com/s3_storage/gltf_models',
});
```

В данном примере модели будут загружаться по адресу `https://example.com/s3_storage/gltf_models/<model>`.

  

## Добавление glTF-моделей

Добавить glTF-модели на карту можно с помощью следующих методов:

-   `addModels()`: чтобы добавить на карту несколько моделей одновременно.
-   `addModelsPartially()`: чтобы добавить несколько моделей из общего массива сразу на карту, а остальные — в кеш, чтобы позже быстрее отобразить их на карте.
-   `addModel()`: чтобы добавить на карту одну модель.

### Добавление нескольких моделей

Чтобы добавить на карту несколько моделей одновременно, используйте метод `addModels()`:

```js
plugin.addModels([
    {
        modelId: '347da1',
        coordinates: [82.886554, 54.980988],
        modelUrl: 'http://example.com/models/model1.glb',
        rotateX: 90,
        scale: 1000,
        linkedIds: ['141373143530065', '70030076379181421'],
    },
    {
        modelId: 'f932d2',
        coordinates: [82.886578, 54.981007],
        modelUrl: 'http://example.com/models/model2.glb',
        rotateX: 50,
        scale: 100,
    },
]);
```

Метод принимает массив [опций моделей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#model-options). Идентификаторы отображаемых моделей должны быть уникальны.

#### Пример добавления моделей на карту

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MapGL JS API</title>
  <meta name="description" content="Добавление моделей на карту с помощью glTF-плагина версии 1" />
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
  <script src="https://mapgl.2gis.com/api/js/v1"></script>
  <script src="https://unpkg.com/@2gis/mapgl-gltf@^1/dist/bundle.js"></script>

  <div id="container"></div>
  <script>
      const map = new mapgl.Map('container', {
          center: [47.245286302641034, 56.134743473834099],
          zoom: 18.0,
          key: 'Your API access key',
          pitch: 45,
          rotation: 310,
          enableTrackResize: true,
      });

      const plugin = new mapgl.GltfPlugin(map, {
          modelsLoadStrategy: 'dontWaitAll',
          ambientLight: { color: '#ffffff', intencity: 3 },
          modelsBaseUrl: 'https://disk.2gis.com/digital-twin/models_s3/realty_ads/zgktechnology/',
      });

      plugin
          .addModels([
              {
                  modelId: '03a234cb',
                  coordinates: [47.245286302641034, 56.134743473834099],
                  modelUrl: 'zgktechnology1.glb',
                  rotateX: 90,
                  rotateY: -15.1240072739039,
                  scale: 191.637678,
                  linkedIds: ['70030076555823021'],
              },
              {
                  modelId: '1ba234cb',
                  coordinates: [47.245286302641034, 56.134743473834099],
                  modelUrl: 'zgktechnology2.glb',
                  rotateX: 90,
                  rotateY: -15.1240072739039,
                  scale: 191.637678,
                  linkedIds: ['70030076555821177'],
              }
          ]);
  </script>
</body>

</html>
```

### Добавление glTF-моделей по частям

Используйте метод `addModelsPartially()` для добавления некоторых моделей из общего массива моделей на карту, при этом оставшиеся модели из массива попадут в кеш, чтобы их последующее добавление на карту с помощью метода `addModel()` происходило быстрее. Этот метод может быть полезен для сценариев переключения 3D-моделей без пауз.

Передайте модели, которые нужно загрузить из сети, первым аргументом в виде массива [опций моделей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#model-options). Список моделей, который нужно сразу же добавить на карту, передайте вторым аргументом в виде массива идентификаторов моделей. В примере ниже первой на карту будет загружена модель с идентификатором `347da1`:

```js
plugin.addModelsPartially(
    [
        {
            modelId: '347da1',
            coordinates: [82.88651, 54.98092],
            modelUrl: 'http://example.com/models/model1.glb',
            rotateX: 90,
            rotateY: 14,
            scale: 3000,
        },
        {
            modelId: 'f932d2',
            coordinates: [82.88659, 54.98101],
            modelUrl: 'http://example.com/models/model2.glb',
            rotateX: 90,
            rotateY: 51,
            scale: 3000,
        },
    ],
    ['347da1'],
);
```

### Добавление одной glTF-модели

Чтобы добавить одну модель на карту, используйте метод `addModel()`. Если модель была загружена ранее, то повторное добавление модели на карту происходит из кеша без отправки запросов на сервер. В качестве аргумента метод принимает объект [опций модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#model-options):

```js
plugin.addModel({
    modelId: 'ea234f1',
    coordinates: [82.8865, 54.9809],
    modelUrl: 'http://example.com/models/model1.glb',
    rotateX: 90,
    scale: 3000,
    linkedIds: ['141373143530065', '70030076379181421'],
    userData: {
        data: 'Some user data',
    },
});
```

### Скрыть здания под моделью

Когда новая модель добавляется на карту, она может перекрывать существующие здания, что может повлиять на итоговый вид модели на карте. Чтобы убрать с карты здания, которые перекрывает модель, передайте методам добавления моделей (`addModel()`, `addModels()`, `addModelsPartially()`) опцию `linkedIds` со списком идентификаторов зданий, которые нужно скрыть.

Чтобы получить идентификаторы нужных зданий:

1.  Настройте логирование идентификаторов зданий по клику с помощью следующего кода:
    
    ```js
    map.on('click', (e) => {
        console.log(e);
    });
    ```
    
2.  Добавьте модель на карту.
    
3.  Откройте инструменты разработчика браузера (DevTools) и кликните по зданиям, которые необходимо скрыть.
    
    Идентификатор будет находится в поле `target` залогированного события (клика). Пример события:
    
    ```js
    {
        "originalEvent": {
            "isTrusted": true
        },
        "lngLat": [82.89980568100268, 54.97787890875184],
        "point": [420, 231],
        "target": {
            "id": "141373143533390"
        },
        "targetData": {
            "type": "default",
            "id": "141373143533390"
        }
    }
    ```
    
4.  Передайте список индентификаторов зданий, которые необходимо скрыть, в опции `linkedIds`. Пример:
    
    ```js
    plugin.addModel({
        modelId: 'ea234f1',
        coordinates: [82.8865, 54.9809],
        modelUrl: 'http://example.com/models/model1.glb',
        rotateX: 90,
        scale: 3000,
        linkedIds: ['141373143533390'],
        userData: {
            data: 'Some user data',
        },
    });
    ```
    

### Удаление модели с карты и из кеша

Чтобы удалить модель с карты и из кеша, используйте метод `removeModel()`. В качестве аргумента он принимает идентификатор модели, которую следует удалить:

```js
plugin.removeModel('ea234f1');
```

Чтобы удалить модель только с карты, оставив ее в кеше, передайте вторым параметром значение `true`. Это может быть полезно для сценариев переключения разных 3D-моделей без пауз.

```js
plugin.removeModel('ea234f1', true);
```

Чтобы удалить несколько моделей, используйте метод `removeModels()`, который принимает массив идентификаторов моделей в качестве аргумента:

```js
plugin.removeModels(['ea234f1', 'abc354', ..., 'def123']);
```

Чтобы удалить модели только с карты, оставив их в кеше, передайте вторым аргументом значение `true`:

```js
plugin.removeModels(['ea234f1', 'abc354', ..., 'def123'], true);
```

## Настройка POI

Используйте POI (point of interest) для отображения дополнительной информации об объекте рядом с моделью. POI может содержать любую текстовую информацию (например, площадь стадиона, квартиры, высоту небоскреба), а также ссылки.

### Добавление группы POI

Чтобы добавить группу POI на карту, используйте метод `addPoiGroup()`. В качестве параметра метод принимает объект [группы POI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#poi-group-options) с общими настройками для всех POI: высоту POI в метрах, минимальный масштаб, при котором POI становятся видимы, тип POI (`primary` с белой подложкой или `secondary` без подложки).

Текст отдельной POI, её позиция, опциональная высота в метрах и другие данные, которые необходимо привязать к POI, указываются в виде объекта [опций POI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#poi-options). Все компоненты POI должны находиться в массиве в свойстве `data`:

```js
plugin.addPoiGroup({
    id: '722ea9',
    type: 'secondary',
    minZoom: 17,
    elevation: 30,
    data: [
        {
            coordinates: [82.886554, 54.980988],
            label: '10 м²',
            userData: {
                url: 'https://a101.ru/kvartiry/360810/',
            },
        },
    ],
});
```

### Удаление группы POI

Чтобы удалить группу POI c карты, используйте метод `removePoiGroup()`. В качестве аргумента метод принимает идентификатор группы POI, которую нужно удалить:

```js
plugin.removePoiGroup('722ea9');
```

## Добавление интерактивной сцены

Интерактивная сцена недвижимости позволяет представить здание с этажными планами и дополнительной информацией в POI, с которыми можно взаимодействовать на карте (например, переключать этажи и изучать информацию об отдельных помещениях на этаже).

Чтобы добавить интерактивную сцену недвижимости, используйте метод `addRealtyScene()`. Метод автоматически настраивает все необходимые обработчики событий для корректной работы сцены.

В качестве первого аргумента метод принимает массив [конфигураций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#building-options) фасадов зданий и привязанных к ним этажей. В качестве второго аргумента метод принимает [состояние сцены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#building-state), с помощью которого определяется, какой фасад и какой этаж следует выбрать автоматически после инициализации плагина.

Конфигурация сцены представляет собой иерархию объектов, которые будут добавлены на карту:

1.  На самом верхнем уровне иерархии находятся фасады зданий (модель вида здания снаружи).
2.  Каждый фасад зданий может содержать поэтажные планы (модели здания в разрезе с планировкой этажа) в поле `floors`.
3.  Каждый поэтажный план может содержать несколько групп POI `poiGroups`.
4.  В каждой группе POI должны находиться настройки индивидуальных POI в поле `data`.

Для настройки поворота, наклона, масштабирования и изменения позиции карты при выборе этажа или фасада используйте набор опций `mapOptions`.

Для добавления нескольких этажей в рамках одного здания используйте опцию `floors`. Все добавляемые конфигурации этажей переиспользуют опции трансформации моделей своего родительского здания. То есть, вам не нужно повторно определять поворот, масштабирование и смещение моделей для этажей, которые принадлежат одному и тому же зданию.

Этажи должны располагаться в массиве в порядке от первого этажа к последнему.

```js
plugin.addRealtyScene(
    [
        {
            modelId: '03a234cb',
            coordinates: [47.245286302641034, 56.134743473834099],
            modelUrl: 'zgktechnology1.glb',
            rotateX: 90,
            rotateY: -15.1240072739039,
            scale: 191.637678,
            linkedIds: ['70030076555821177'],
            mapOptions: {
                center: [47.24547737708662, 56.134591508663135],
                pitch: 40,
                zoom: 19,
                rotation: -41.4,
            },
            popupOptions: {
                coordinates: [47.24511721603574, 56.13451456056651],
                title: 'Корпус 1. 11 этажей',
                description: 'Срок сдачи: IV кв. 2024 г. <br />15 мин. пешком до ст. м. Московская',
            },
            floors: [
                {
                    id: '235034',
                    text: '1-10',
                    modelUrl: 'zgktechnology1_floor2.glb',
                    mapOptions: {
                        center: [47.24524342863023, 56.13449524271827],
                        pitch: 40,
                        zoom: 20,
                        rotation: -57.5,
                    },
                    poiGroups: [
                        {
                            id: 1111,
                            type: 'primary',
                            minZoom: 19.5,
                            elevation: 5,
                            fontSize: 12,
                            fontColor: '#3a3a3a',
                            data: [
                                {
                                    coordinates: [47.245048150280994, 56.134470449142164],
                                    label: '3к\\n78.4 м²',
                                    userData: {
                                        url: 'https://2gis.ru/',
                                    },
                                },
                                {
                                    coordinates: [47.24520807647288, 56.13443854463778],
                                    label: '2к\\n67 м²',
                                    userData: {
                                        url: 'https://2gis.ru/',
                                    },
                                },
                            ],
                        },
                    ],
                },
            ],
        },
    ],
    { modelId: '03a234cb', floorId: '235034' },
);
```

### Пример добавления интерактивной сцены на карту

После загрузки моделей вы можете наводить на них курсор и кликать для отображения поэтажных планов.

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MapGL JS API</title>
  <meta name="description" content="Добавление интерактивной сцены на карту с использованием glTF-плагина версии 1" />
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
  <script src="https://mapgl.2gis.com/api/js/v1"></script>
  <script src="https://unpkg.com/@2gis/mapgl-gltf@^1/dist/bundle.js"></script>

  <div id="container"></div>
  <script>
      const map = new mapgl.Map('container', {
          center: [47.245286302641034, 56.134743473834099],
          zoom: 17.9,
          key: 'Your API access key',
          pitch: 45,
          rotation: 330,
          enableTrackResize: true,
      });

      const plugin = new mapgl.GltfPlugin(map, {
          modelsLoadStrategy: 'waitAll',
          ambientLight: { color: '#ffffff', intencity: 3 },
          modelsBaseUrl: 'https://disk.2gis.com/digital-twin/models_s3/realty_ads/zgktechnology/',
          poiConfig: {
              primary: {
                  fontSize: 14,
              },
              secondary: {
                  fontSize: 14,
              },
          },
          hoverHighlight: {
              intencity: 0.1,
          },
      });

      const realtyScene = [
          {
              modelId: '03a234cb',
              coordinates: [47.245286302641034, 56.134743473834099],
              modelUrl: 'zgktechnology1.glb',
              rotateX: 90,
              rotateY: -15.1240072739039,
              scale: 191.637678,
              linkedIds: ['70030076555823021'],
              mapOptions: {
                  center: [47.24547737708662, 56.134591508663135],
                  pitch: 40,
                  zoom: 19,
                  rotation: -41.4,
              },
              popupOptions: {
                  coordinates: [47.24511721603574, 56.13451456056651],
                  title: 'Корпус 1. 11 этажей',
                  description: 'Срок сдачи: IV кв. 2024 г. <br />15 мин. пешком до ст. м. Московская',
              },
              floors: [
                  {
                      id: '235034',
                      text: '1-10',
                      modelUrl: 'zgktechnology1_floor2.glb',
                      mapOptions: {
                          center: [47.24524342863023, 56.13449524271827],
                          pitch: 40,
                          zoom: 20,
                          rotation: -57.5,
                      },
                      poiGroups: [
                          {
                              id: 1111,
                              type: 'primary',
                              minZoom: 19.5,
                              elevation: 5,
                              fontSize: 12,
                              fontColor: '#3a3a3a',
                              data: [
                                  {
                                      coordinates: [47.245048150280994, 56.134470449142164],
                                      label: '3к\n78.4 м²',
                                      userData: {
                                          url: 'https://2gis.ru/',
                                      },
                                  },
                                  {
                                      coordinates: [47.24520807647288, 56.13443854463778],
                                      label: '2к\n67 м²',
                                      userData: {
                                          url: 'https://2gis.ru/',
                                      },
                                  },
                                  {
                                      coordinates: [47.245350349632965, 56.134414208205776],
                                      label: '1к\n40 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24542896512635, 56.13448965532694],
                                      label: '3к\n90 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24510451854659, 56.134541185948585],
                                      label: '3к\n77.2 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                              ],
                          },
                      ],
                  },
                  {
                      id: '000034',
                      text: '11',
                      modelUrl: 'zgktechnology1_floor11.glb',
                      mapOptions: {
                          center: [47.24556663327373, 56.13456998211929],
                          pitch: 40,
                          zoom: 19.5,
                          rotation: -62.6,
                      },
                      poiGroups: [
                          {
                              id: 1111,
                              type: 'primary',
                              minZoom: 19,
                              elevation: 35,
                              fontSize: 12,
                              fontColor: '#3a3a3a',
                              data: [
                                  {
                                      coordinates: [47.245048150280994, 56.134470449142164],
                                      label: '3к\n78.4 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24520807647288, 56.13443854463778],
                                      label: '2к\n67 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.245350349632965, 56.134414208205776],
                                      label: '1к\n40 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24542896512635, 56.13448965532694],
                                      label: '3к\n90 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24510451854659, 56.134541185948585],
                                      label: '3к\n77.2 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                              ],
                          },
                      ],
                  },
              ],
          },
          {
              modelId: '1ba234cb',
              coordinates: [47.245286302641034, 56.134743473834099],
              modelUrl: 'zgktechnology2.glb',
              rotateX: 90,
              rotateY: -15.1240072739039,
              scale: 191.637678,
              linkedIds: ['70030076555821177'],
              mapOptions: {
                  center: [47.245008950283065, 56.1344698491912],
                  pitch: 45,
                  zoom: 18.7,
                  rotation: -129,
              },
              popupOptions: {
                  coordinates: [47.24448882381944, 56.13468481517748],
                  title: 'Корпус 1. 16 этажей',
                  description: 'Срок сдачи: IV кв. 2024 г. <br /> 15 мин. пешком до ст. м. Московская',
              },
              floors: [
                  {
                      id: 'aaa777',
                      text: '2-15',
                      modelUrl: 'zgktechnology2_floor2.glb',
                      mapOptions: {
                          center: [47.24463456947374, 56.134675042798094],
                          pitch: 35,
                          zoom: 20,
                          rotation: -130,
                      },
                      poiGroups: [
                          {
                              id: 1111,
                              type: 'primary',
                              minZoom: 19.7,
                              elevation: 7,
                              fontSize: 12,
                              fontColor: '#3a3a3a',
                              data: [
                                  {
                                      coordinates: [47.24452417991248, 56.13469284843933],
                                      label: '1к\n27 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24457199258783, 56.13477179423035],
                                      label: '2к\n54.4 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.244491707517696, 56.13463324895681],
                                      label: '1к\n27 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.244467722972786, 56.13455859493207],
                                      label: '3к\n67 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24459718584492, 56.13483803780593],
                                      label: '1к\n30 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24474865936005, 56.13481340001352],
                                      label: '2к\n45 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.244714550432995, 56.13474141463477],
                                      label: '3к\n54.4 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24464159162246, 56.134578465378226],
                                      label: '1к\n33 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24461054223749, 56.13451937931448],
                                      label: '2к\n45 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                              ],
                          },
                      ],
                  },
                  {
                      id: 'bbb555',
                      text: '16',
                      modelUrl: 'zgktechnology2_floor16.glb',
                      mapOptions: {
                          center: [47.24498428988907, 56.134514900849325],
                          pitch: 35,
                          zoom: 19.2,
                          rotation: -130,
                      },
                      poiGroups: [
                          {
                              id: 1111,
                              type: 'primary',
                              minZoom: 18.9,
                              elevation: 53,
                              fontSize: 12,
                              fontColor: '#3a3a3a',
                              data: [
                                  {
                                      coordinates: [47.24452417991248, 56.13469284843933],
                                      label: '1к\n27 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24457199258783, 56.13477179423035],
                                      label: '2к\n54.4 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.244491707517696, 56.13463324895681],
                                      label: '1к\n27 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.244467722972786, 56.13455859493207],
                                      label: '3к\n67 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24459718584492, 56.13483803780593],
                                      label: '1к\n30 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24474865936005, 56.13481340001352],
                                      label: '2к\n45 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.244714550432995, 56.13474141463477],
                                      label: '3к\n54.4 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24464159162246, 56.134578465378226],
                                      label: '1к\n33 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                                  {
                                      coordinates: [47.24461054223749, 56.13451937931448],
                                      label: '2к\n45 м²',
                                      userData: {
                                          url: 'https://2gis.ru/'
                                      },
                                  },
                              ],
                          },
                      ],
                  },
              ],
          },
          {
              modelId: 'eda234cb',
              coordinates: [47.245286302641034, 56.134743473834099],
              modelUrl: 'zgktechnology_construction.glb',
              rotateX: 90,
              rotateY: -15.1240072739039,
              scale: 191.637678,
              linkedIds: ['70030076561388553'],
              interactive: false,
          },
      ];

      plugin.addRealtyScene(realtyScene);
  </script>
</body>

</html>
```

### Отображение подземных этажей

Чтобы отобразить подземные этажи, задайте значение `true` опции `isUnderground` в [опциях этажного плана](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#building-floor-options).

При отображении такого этажного плана:

-   появится подложка, перекрывающая остальные объекты на карте;
-   другие объекты интерактивной сцены недвижимости будут скрыты;
-   объекты на карте (например, другие здания) не будут перекрывать отображенный подземный этажный план.

Цвет подложки по умолчанию — `#F8F8EBCC`. Вы можете задать новый цвет в [опциях плагина](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/plugins/gltf/reference/interface#plugin-options) в свойстве `groundCoveringColor` или воспользоваться методом `setOptions()` плагина. Использование метода позволяет изменять цвет на лету, что может быть полезным при изменении стиля карты.

## Удаление интерактивной сцены

Чтобы удалить интерактивную сцену недвижимости, используйте метод `removeRealtyScene()`. Для сохранения удаляемых с карты моделей в кеше необходимо в качестве аргумента передать значение `true`.
