# Маркеры

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/markers

## DG.Marker

Маркер представляет собой маленькую картинку, которая связана с определенным местом на карте.

```js
DG.marker([54.98, 82.89]).addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.Marker( <`[`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`> latlng, <`[`Marker options`](#опции)`> options? )` | Создает объект маркера с переданными географическими координатами и необязательными опциями. |

#### Опции

| Опция | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `icon` | [`Icon`](#nav-lvl1--DG.Icon) | `*` | Иконка, используемая для отображения маркера. Смотрите [документацию по иконкам](#nav-lvl1--DG.Icon), для информации о настройке внешнего вида маркеров. Новые маркеры по умолчанию принимают стиль `DG.Icon.Default()`. |
| `interactive` | `Boolean` | `true` | Если значение `false`, тогда обработчик клика по маркеру не вызывается. Маркер ведет себя как часть нижележащего слоя карты. |
| `draggable` | `Boolean` | `false` | Можно ли перетаскивать маркер или нет. |
| `keyboard` | `Boolean` | `true` | Можно ли переходить к маркеру по нажатию на кнопку `Tab` и имитировать клик при нажатиии `Enter`. |
| `title` | `String` | `''` | Текст подсказки при наведении курсора на маркер (по умолчанию не отображается). |
| `alt` | `String` | `''` | Текст для `alt` атрибута иконки (полезно для accessibility). |
| `zIndexOffset` | `Number` | `0` | По умолчанию, свойство z-index изображения маркера устанавливается автоматически, в зависимости от его географического положения (широты). Используйте эту опцию, если необходимо разместить маркер поверх (или под) другим элементом, указав большее, например `1000`, (или меньшее) значение. |
| `opacity` | `Number` | `1.0` | Прозрачность маркера. |
| `riseOnHover` | `Boolean` | `false` | Если значение `true`, тогда маркер отобразится поверх остальных при наведении на него мышью. |
| `riseOffset` | `Number` | `250` | Позволяет задать шаг z-index при использовании `riseOnHover`. |
| `pane` | `String` | `'markerPane'` | Панель карты, на которую будет добавлен маркер. |

#### События

| Событие | Данные | Описание |
| --- | --- | --- |
| `click` | [`MouseEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при клике (или тапу) по маркеру. |
| `dblclick` | [`MouseEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при двойном клике (или двойному тапу) по маркеру. |
| `mousedown` | [`MouseEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при нажатии кнопки мыши над маркером. |
| `mouseover` | [`MouseEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при наведении курсора мыши на маркер. |
| `mouseout` | [`MouseEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда курсор мыши покидает область маркера. |
| `contextmenu` | [`MouseEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при нажатии правой кнопки мыши над маркером. |
| `move` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда маркер перемещается с помощью метода [`setLatLng`](#marker-setlatlng) или обычным [перетаскиванием](#marker-dragging). Старые и новые координаты попадают в аргументы события как `oldLatLng` и [`latlng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng). |

##### События перетаскивания

| Событие | Данные | Описание |
| --- | --- | --- |
| `dragstart` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда пользователь начинает перетаскивать маркер. |
| `movestart` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда маркер фактически начинает перемещаться во время перетаскивания. |
| `drag` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается периодически, во время перетаскивания маркера. |
| `dragend` | [`DragEndEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда пользователь прекращает перетаскивание маркера. |
| `moveend` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда маркер фактически прекращает перемещаться во время перетаскивания. |

События, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-events)

| Событие | Данные | Описание |
| --- | --- | --- |
| `add` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда слой (маркер) добавляется на карту |
| `remove` | [`Event`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается, когда слой (маркер) удаляется с карты |

События попапа, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-popup-events)

| Событие | Данные | Описание |
| --- | --- | --- |
| `popupopen` | `PopupEvent` | Вызывается, когда открывается попап, привязанный к данному слою (маркеру). |
| `popupclose` | `PopupEvent` | Вызывается, когда закрываетс попап, привязанный к данному слою (маркеру). |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `getLatLng()` | [`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng) | Возвращает текущую географическую позицию маркера. |
| `setLatLng( <`[`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`> latlng)` | `this` | Устанавилвает позицию маркера по переданным географическим координатам. |
| `setZIndexOffset( <Number> offset)` | `this` | Изменяет [смещение zIndex](#marker-zindexoffset) маркера. |
| `setIcon( <`[`Icon`](#nav-lvl1--DG.Icon)`> icon)` | `this` | Устанавливает иконку маркера |
| `setOpacity( <Number> opacity)` | `this` | Изменяет уровень прозрачности маркера. |
| `bindLabel(<String> content, <`[`Label options`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-label#nav-lvl2--%D0%9E%D0%BF%D1%86%D0%B8%D0%B8)`> options?)` | `this` | Добавляет всплывающую подсказку для маркера или обновляет содержимое уже созданной. |
| `unbindLabel()` | `this` | Отвязывает всплывающую подсказку от маркера. |
| `showLabel()` | `this` | Показывает всплывающую подсказку (в случае использования опции [`static`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-label#label-static)). |
| `hideLabel()` | `this` | Скрывает всплывающую подсказку (в случае использования опции `static`). |

Методы попапа, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-popup-methods)

Методы, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-methods)

Методы, унаследованные от [Evented](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dgevented-methods)

#### Обработчики взаимодействия

Свойства маркера включают в себя обработчики взаимодействия, которые позволяют контролировать интерактивное поведение маркера, а также подключение и отключение определенных возможностей, таких как перетаскивание (см. методы Handler). Например:

```js
marker.dragging.disable();
```

| Свойство | Тип | Описание |
| --- | --- | --- |
| `dragging` | [`Handler`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Handler) | Обработчик перетаскивания маркера (мышью и тачем). |

## DG.Icon

Иконка, которую можно использовать при создании маркера. Например:

```js
var myIcon = DG.icon({
    iconUrl: 'my-icon.png',
    iconRetinaUrl: 'my-icon@2x.png',
    iconSize: [38, 95],
    iconAnchor: [22, 94],
    popupAnchor: [-3, -76],
    shadowUrl: 'my-icon-shadow.png',
    shadowRetinaUrl: 'my-icon-shadow@2x.png',
    shadowSize: [68, 95],
    shadowAnchor: [22, 94],
});

DG.marker([50.505, 30.57], { icon: myIcon }).addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.icon( <`[`Icon options`](#icon-options)`> options)` | Создает объект иконки, на основании переданных опций. |

#### Опции

| Опция | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `iconUrl` | `String` | `null` | Обязательный URL к изображению иконки (абсолютный или относительный). |
| `iconRetinaUrl` | `String` | `null` | URL к изображению иконки для устройств с Retina экраном (абсолютный или относительный). |
| `iconSize` | [`Point`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#nav-lvl1--DG.Point) | `null` | Размер изображения иконки в пикселях. |
| `iconAnchor` | [`Point`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#nav-lvl1--DG.Point) | `null` | Координаты "ножки" иконки (относительно ее левого верхнего угла). Иконка будет установлена так, чтобы эта точка соответствовала географическому положению маркера. По умолчанию "ножка" располагается по центру иконки; дополнительно положение может быть настроено через отрицательные значения CSS-свойства margin. |
| `popupAnchor` | `Point` | `null` | Координаты точки, из которой будет открываться попап (относительно `iconAnchor`). |
| `shadowUrl` | `String` | `null` | URL к изображению тени иконки. Если не указан, тогда тени не будет. |
| `shadowRetinaUrl` | `String` | `null` | URL к изображению тени иконки для устройств с Retina экраном. Если не указан, тогда тени не будет. |
| `shadowSize` | `Point` | `null` | Размер изображения тени в пикселях. |
| `shadowAnchor` | `Point` | `null` | Координаты "ножки" тени (относительно ее левого верхнего угла). Значение по умолчанию такое же, как у `iconAnchor`. |
| `className` | `String` | `''` | Значение класса, которое будет присвоено изображениям иконки и тени. По умолчанию пустое. |

Опции, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-options)

#### События

События, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-events)

События попапа, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-popup-events)

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `createIcon(<HTMLElement> oldIcon?)` | `HTMLElement` | Вызывается внутри библиотеки, когда должна быть показана иконка, возвращает HTML-элемент `<img>` со стилями, соответсвующими переданным опциям. |
| `createShadow(<HTMLElement> oldIcon?)` | `HTMLElement` | Тоже что и `createIcon`, но с тенью за иконкой. |

Методы попапа, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-popup-methods)

Методы, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-methods)

Методы, унаследованные от [Evented](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dgevented-methods)

## DG.DivIcon

Иконка для маркеров, которые используют простой элемент `<div>` вместо изображения. Наследуется от [`Icon`](#nav-lvl1--DG.Icon), но игнорирует опции теней и `iconUrl`.

```js
// вы можете установить стиль класса .my-div-icon в CSS
var myIcon = DG.divIcon({ className: 'my-div-icon' });

DG.marker([50.505, 30.57], { icon: myIcon }).addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.DivIcon( <`[`DivIcon options`](#divicon-options)`> options )` | Создает объект `DG.DivIcon`, на основании переданных опций. |

#### Опции

| Опция | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `html` | `String` | `''` | HTML код, который будет установлен как содержимое иконки. По умолчанию пустой. |
| `bgPos` | `Point` | `[0, 0]` | Опциональное относительное позиционирование фона в пикселях |

Опции, унаследованные от [Icon](#dgicon-options)

Опции, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-options)

#### События

События, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-events)

События попапа, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-popup-events)

#### Методы

Методы, унаследованные от [Icon](#dgicon-methods)

Методы попапа, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-popup-methods)

Методы, унаследованные от [Layer](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dglayer-methods)

Методы, унаследованные от [Evented](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dgevented-methods)
