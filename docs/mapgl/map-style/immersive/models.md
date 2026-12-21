# 3D-модели

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/models

Карта поддерживает отображение трёхмерных моделей в формате [glTF/GLB](https://www.khronos.org/gltf/). Такие модели позволяют улучшить эстетический вид карты, сделать акценты на нужных объектах и увеличить степень детализации.

Чтобы добавить модель на карту:

1.  Ознакомьтесь с [требованиями и рекомендациями для моделей](#requirements).
2.  [Настройте стилевой слой](#configuring-style-layer) в Редакторе стилей.
3.  [Укажите данные модели](#configuring-model-data).

Также вы можете настроить отображение 3D-моделей в зависимости от [графического режима](#configuring-graphics-presets).

Пример ниже описывает, как стилизовать здание на карте, заменив его на уникальную модель.

![3D-модели на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/models/models-intro.png)

## Требования и рекомендации для моделей

Для оптимальной производительности карты и корректного отображения трёхмерных моделей на карте следуйте требованиям и рекомендациям.

Обязательные требования:

-   **Формат**: glTF/GLB (файлы `.gltf`, `.glb`).
    
-   **Меш**: желательно, чтобы модель содержала один [меш](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#meshes) (геометрический объект на сцене). Использование моделей с несколькими мешами незначительно снижает производительность карты.
    
-   **Текстура**:
    
    -   Меш может иметь [текстуру](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#textures) или одноцветную заливку.
    -   Разрешение текстуры должно быть кратно степени двойки (2, 4, 8, 16, 32, 64, 128 и 256).
    -   Поддерживаются форматы изображений `.png`, `.jpg` и `.bmp`.
    -   Не поддерживается сжатие текстур и [свойства текстур](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#reference-material) `emissiveTexture` и `normalTexture`.
-   **Инстанцирование**: расширения для [инстанцирования](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#instantiation) не поддерживаются.
    

  

Рекомендации по использованию и производительности:

-   **Размер**: оптимальный размер уникальных моделей — не более 20 000 вершин; типовых моделей (например, деревьев) — от 200 до 2000 вершин.
-   **Текстура**: оптимальный размер текстур для уникальных моделей — 256×256; для типовых моделей — 64×64.
-   **Цвета**: если вы не настраиваете собственные стили карты, а просто загружаете модели, рекомендуется, чтобы цвета текстуры моделей сочетались с цветами карты 2ГИС.
-   **Матричные анимации**: поддерживаются, но использование незначительно снижает производительность карты.
-   **Модель освещения PBR**: поддерживается, но использование незначительно снижает производительность карты.
-   **Локальные трансформации**: локальные [трансформации](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#transformations) (перемещения, вращения и масштабирования) поддерживаются, но незначительно снижают производительность карты. Рекомендуется использовать их в редких случаях: для оптимальной производительности модели должны быть без локальных трансформаций.

## Настройка стилевого слоя

1.  Откройте [Редактор стилей](https://styles.2gis.com/).
    
2.  Откройте нужный стиль.
    
3.  [Добавьте новый слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/create#adding-a-layer) с типом **3D-модель**.
    
4.  Перейдите на вкладку **Данные** и в конце списка нажмите **JSON — добавить вручную**:
    
    ![Данные 3D-модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/models/models-json.png)
5.  Скопируйте и вставьте следующий код:
    
    ```json
    ["match", ["get", "layerType"], ["SightModels"], true, false]
    ```
    
6.  URL и настройки позиционирования модели задаются в [данных модели](#configuring-model-data), поэтому в стилевом слое необходимо связать настройки модели с её атрибутами при помощи `GET`\-выражений. Для этого перейдите на вкладку **Стиль** и настройте следующие параметры с помощью JSON (нажимайте **Редактировать JSON** в нужных полях):
    
    | Параметр | Значение |
    | --- | --- |
    | **Источник модели** | `["get", "url"]` |
    | **Размер** | `["get", "scale"]` |
    | **Поворот** | `["get", "rotation"]` |
    | **Смещение** | `["get", "translate"]` |
    
7.  Разместите стилевой слой в списке после слоёв с POI (иконками, обозначающими объекты на карте) и до слоёв с 3D-зданиями: так модель не будет перекрывать подписи и иконки:
    
    ![Порядок стилевых слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/models/layer-order.png)

## Настройка данных модели

1.  Добавьте данные модели в формате GeoJSON:
    
    ```json
    {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "properties": {
                    "url": "https://disk.2gis.com/digital-twin/models_s3/docs/spherecafe.glb",
                    "layerType": "SightModels",
                    "scale": [1, 1, 1],
                    "rotation": [0, 0, 0],
                    "translate": [0, 0, 0]
                },
                "geometry": {
                    "type": "Point",
                    "coordinates": [82.926685835, 55.02533639]
                }
            }
        ]
    }
    ```
    
    Укажите следующие параметры:
    
    -   `"type": "Feature"` — стандартный объект GeoJSON типа `Feature`.
        
    -   `properties`:
        
        -   `url` — URL для загрузки модели.
        -   `"layerType": "SightModels"` — позволяет карте сопоставить объект из данных с созданным стилевым слоем.
        -   `scale` — начальная настройка размера объекта.
        -   `rotation` — начальная настройка поворота объекта.
        -   `translate` — начальная настройка смещения объекта.
        
        Вы можете скорректировать настройки позиционирования позже, после оценки положения модели на карте.
        
    -   `geometry`:
        
        -   `"type": "Point"` — объект точечного типа.
        -   `coordinates` — координаты центра объекта. В этом примере объект будет отображен в точке `82.926685835, 55.02533639`.
2.  После подготовки данных и стилевого слоя проверьте промежуточный результат:
    

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="3D-модели" />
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
              center: [82.9267347, 55.0253716],
              zoom: 19,
              rotation: -131,
              pitch: 45,
              key: 'Your API access key',
              style: '18d586c4-4c36-4455-a60f-a4366f1fb17f'
          });

          map.on('click', function (ev) {
              console.log(ev);
          });

          const modelSource = new mapgl.GeoJsonSource(map, {
              data: {
                  "type": "FeatureCollection",
                  "features": [
                      {
                          "type": "Feature",
                          "properties": {
                              "scale": [1, 1, 1],
                              "rotation": [0, 0, 0],
                              "translate": [0, 0, 0],
                              "layerType": "SightModels",
                              "url": "https://disk.2gis.com/digital-twin/models_s3/docs/spherecafe.glb",
                              "idsToHide": []
                          },
                          "geometry": {
                              "type": "Point",
                              "coordinates": [82.926685835, 55.02533639]
                          }
                      }
                  ]
              }
          })
          </script>
  </body>
</html>
```

Модель отображается на карте, однако показывается некорректно. Чтобы исправить отображение:

1.  [Настройте позиционирование модели](#positioning): размер, поворот и смещение.
2.  [Скройте на карте 3D-здание](#hiding-objects), которое располагается на месте модели.

### Настройка позиционирования модели

Скорректируйте значения в свойствах объекта `scale`, `rotation` и `translate`. Для правильного отображения модели из примера подойдут следующие значения:

```js
...

"scale": [0.96, 0.96, 0.96],
"rotation": [0, 0, 203],
"translate": [-2.7, 13, 0]

...
```

Укажите следующие параметры:

-   `scale` — размер модели. Задаётся в относительных единицах от изначального размера модели. Рекомендуется изменять размер модели сразу в трёх осях, в противном случае модель будет растягиваться и искажаться.
-   `rotation` — поворот модели. Задаётся в градусах. Рекомендуется задавать вращение модели вокруг оси Z. Поворот вокруг других осей может привести к искривлению модели.
-   `translate` — смещение модели. Задаётся в метрах относительно изначального положения. Рекомендуется задавать смещение только в осях X и Y, чтобы модель не «висела в воздухе».

> [!TIP]
>
> **подсказка**
>
> Чтобы не подбирать настройки позиционирования модели вручную, используйте [инструмент для позиционирования моделей на карте](https://2gis.github.io/mapgl-examples/gltf-models-placement/). Вы можете спозиционировать модель и скопировать значения настроек: см. подробнее в разделе [Размещение моделей на карте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/objects/gltf2-plugin#models-placement).

3D-модели поддерживают трансформацию в трёхмерном пространстве, заданном осями X, Y и Z. Трансформация размера выполняется в локальной системе координат (`Local` на схеме). Остальные трансформации выполняются в мировой системе координат (`World`), в которой ось X указывает на восток, ось Y — на север, ось Z направлена вверх:

![Система координат](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/models/axes.png)

### Скрытие других объектов

Чтобы скрыть объект на карте, который пересекается с моделью:

1.  Получите идентификатор объекта:
    
    1.  Чтобы подписаться на событие `click` в карте и выводить событие в консоль, добавьте в исходный код приложения следующий фрагмент:
        
        ```js
        map.on('click', function (ev) {
            console.log(ev);
        });
        ```
        
    2.  Откройте Инструменты разработчика браузера (клавиша F12) и нажмите на объект, который необходимо скрыть. Скопируйте идентификатор из поля `target.id` события клика, например:
        
        ![События клика в консоли](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/models/models_ids.png)
        
2.  Передайте полученный идентификатор объекта в данные GeoJSON в поле `idsToHide`:
    
    ```json
    {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "properties": {
                    "idsToHide": ["141373143542097"],
                    ...
                },
                ...
            }
        ]
    }
    ```
    
3.  В Редакторе стилей перейдите на вкладку **Стиль** в стилевом слое и настройте следующий параметр с помощью JSON (нажмите **Редактировать JSON** в поле **ID связанных объектов**):
    
    | Настройка | Значение |
    | --- | --- |
    | **ID связанных объектов** | `["get", "idsToHide"]` |
    

  

Пример результата после корректирования настроек позиционирования:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>MapGL JS API</title>
      <meta name="description" content="3D-модели" />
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
              center: [82.9267347, 55.0253716],
              zoom: 19,
              rotation: -131,
              pitch: 45,
              key: 'Your API access key',
              style: '18d586c4-4c36-4455-a60f-a4366f1fb17f'
          });

          map.on('click', function (ev) {
              console.log(ev);
          });

          const modelSource = new mapgl.GeoJsonSource(map, {
              data: {
                  "type": "FeatureCollection",
                  "features": [
                      {
                          "type": "Feature",
                          "properties": {
                              "scale": [0.96, 0.96, 0.96],
                              "rotation": [0, 0, 203],
                              "translate": [-2.7, 13, 0],
                              "layerType": "SightModels",
                              "url": "https://disk.2gis.com/digital-twin/models_s3/docs/spherecafe.glb",
                              "idsToHide": ["141373143542097"],
                          },
                          "geometry": {
                              "type": "Point",
                              "coordinates": [82.926685835, 55.02533639]
                          }
                      }
                  ]
              }
          })
          </script>
  </body>
</html>
```

При необходимости вы можете посмотреть настройки стилевого слоя в [готовом стиле](https://styles.2gis.com/preview/18d586c4-4c36-4455-a60f-a4366f1fb17f?allowCopy=335026787). Для доступа к настройкам авторизуйтесь в Редакторе стилей и нажмите **Создать копию**.

## Настройка графических режимов

По умолчанию отображение 3D-моделей включено во всех [графических режимах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/configuration/graphics-presets). С помощью графических режимов вы можете управлять отображением встроенных и собственных 3D-моделей, если они настроены в стилевых слоях с типами [3D-модель](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/layers/types/mapgl#3d-model) (например, слоями с [деревьями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/immersive/trees)) и [3D-модель здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/layers/types/mapgl#building-model).

Управлять отображением встроенных зданий на карте с помощью графических режимов нельзя, т.к. по умолчанию их отображение задаётся с помощью слоёв с типом **Полигон с высотой**.

Чтобы настроить отображение 3D-моделей в разных графических режимах:

1.  Откройте [Редактор стилей](https://styles.2gis.com/).
    
2.  Откройте нужный стиль.
    
3.  Настройте отображение 3D-моделей в зависимости от графического режима:
    
    1.  На вкладке **Другое** выберите пункт **Графические режимы**:
        
        ![Настройки графического режима](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/models/presets.png)
        
    2.  Настройте переключатели **3D-модели** в нужных графических режимах.
        

  

Подробнее о том, как установить для карты графический режим и менять активный режим во время работы с картой, см. в инструкции [Включение и переключение режима](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map/configuration/graphics-presets#turning-on-preset).

Помимо графических режимов вы можете задать отображение 3D-моделей с помощью создания [глобальной стилевой переменной](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/global-style-variables).
