# Подпись линии

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/map-style/examples/linecaption

С помощью [источника данных GeoJSON](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/geodata/geojson) и [Редактора стилей](https://styles.2gis.com/) вы можете добавить собственную подпись к линии на карте.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MapGL JS API</title>
  <meta name="description" content="Подпись линии" />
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
          zoom: 13.5,
          key: 'Your API access key',
          // Ссылка для копирования стиля: https://styles.2gis.com/preview/20183afe-746f-4034-8838-79a1054d402d?allowCopy=522130642
          style: '20183afe-746f-4034-8838-79a1054d402d'
      });

      const data = {
          type: 'Feature',
          properties: {
              foo: 'bar',
              text: 'Текст над линией'
          },
          geometry: {
              type: 'LineString',
              coordinates: [
                  [37.598234, 55.758432],
                  [37.631876, 55.778654]
              ]
          }
      }

      const source = new mapgl.GeoJsonSource(map, {
          data,
      });
  </script>
</body>

</html>
```

Чтобы добавить подпись, подключите источник данных и создайте стилевой слой c типом **Подпись линии**:

1.  Подключите источник данных с помощью класса [GeoJsonSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/class#geo-json-source). В качестве `geometry` в данных укажите объект типа `LineString` с координатами линии:
    
    ```js
    const data = {
        type: 'Feature',
        properties: {
            foo: 'bar',
            text: 'Текст над линией',
        },
        geometry: {
            type: 'LineString',
            coordinates: [
                [37.598234, 55.758432],
                [37.631876, 55.778654]
            ],
        },
    };
    
    const source = new mapgl.GeoJsonSource(map, {
        data,
    });
    ```
    
    Укажите параметры:
    
    -   `foo` — уникальное свойство линии. Используйте для связи источника данных GeoJSON со стилевым слоем в Редакторе стилей, в котором будут задаваться настройки подписи.
    -   `text` — текст подписи над линией.
    -   `coordinates` — координаты линии.
2.  Откройте [Редактор стилей](https://styles.2gis.com/).
    
3.  В блоке **Мои стили** откройте стиль, который используется для карты.
    
4.  В разделе **Слои** нажмите значок ![Добавить слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/styles/add-layer-icon.svg).
    
5.  Выберите тип слоя **Подпись линии**.
    
6.  Укажите нужные настройки подписи линии: шрифт, цвет текста и другие.
    
7.  Свяжите созданный источник данных GeoJSON со слоем. Для этого откройте блок **Данные**, нажмите **JSON — добавить вручную** и укажите уникальное свойство линии `foo`, которое вы указали в данных для линии:
    
    ```json
    [
        "==",
        [
            "get",
            "foo"
        ],
        "bar"
    ]
    ```
    
      
    ![Блок Данные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/linecaption/data.png)
8.  Свяжите атрибут `text` из источника данных GeoJSON со слоем. Для этого откройте блок **Стиль** и в поле **Текст** укажите:
    
    -   **Тип**: Get-выражение.
    -   **Атрибут, содержащий текстовую подпись**: `text`.
    
    ![Поле Текст](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/linecaption/text.png)
9.  Чтобы подписи карты не перекрывали подпись линии, добавьте её в отдельную группу лейблинга:
    
    1.  Нажмите **Настройки** в верхнем меню и нажмите **Открыть группы лейблинга**.
        
    2.  Создайте новую группу, например `line`. Добавьте эту группу и группу по умолчанию (`default`) в поле **Создание перекрытия групп лейблинга**:
        
        ![Группы лейблинга](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/linecaption/label-groups.png)
    3.  Перейдите в настройки слоя. Откройте блок **Стиль** и в поле **Группа лейблинга** выберите созданную группу лейблинга:
        
        ![Выбор группы лейблинга](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mapgl/linecaption/select-group.png)

  

> [!NOTE]
>
> **Проверка отображения подписей**
>
> Данные, которые вы добавляете на карту через GeoJSON, не отображаются в Редакторе стилей. Чтобы проверить отображение подписи на карте, после создания и настройки слоя с линией [опубликуйте стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#publishing-style-changes) и посмотрите изменения в онлайн-редакторе, например CodePen.
