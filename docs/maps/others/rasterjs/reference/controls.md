# Элементы управления

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/controls

Элементы управления — это компоненты интерфейса, с помощью которых пользователь может взаимодействовать с картой.

## DG.Control.Zoom

Базовый элемент управления масштабом с двумя кнопками (приблизить и отдалить). Добавляется на карту по умолчанию, если не передана [опция `zoomControl`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#map-zoomcontrol) со значением `false`. Расширяет [`DG.Control`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control).

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.zoom( <`[`DG.Control.Zoom options`](#control-zoom-option)`> options )` | Создает элемент управления масштабом. |

#### Опции

| Опция | Тип | Значение  <br>\>по умолчанию | Описание |
| --- | --- | --- | --- |
| `zoomInText` | `String` | `'+'` | Текст кнопки 'приблизить'. |
| `zoomInTitle` | `String` | `'Zoom in'` | Значение атрибута title для конпки 'приблизить'. |
| `zoomOutText` | `String` | `'-'` | Текст кнопки 'Отдалить'. |
| `zoomOutTitle` | `String` | `'Zoom out'` | Значение атрибута title для конпки 'отдалить'. |

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

## DG.Control.Attribution

Позволяет показать информацию об авторстве в небольшом текстовом контейнере на карте. Добавляется на карту по умолчанию, если значение опции [`attributionControl`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#map-attributioncontrol) не выставлено в `false`. Компонует итоговый текст из слоев, вызывая их метод [`getAttribution`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#layer-getattribution). Расширяет [`DG.Control`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control).

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.attribution( <`[`DG.Control.Attribution options`](#control-attribution-option)`> options )` | Создает элемент с информацией об авторстве. |

#### Опции

| Опция | Тип | Значение  <br>\>по умолчанию | Описание |
| --- | --- | --- | --- |
| `prefix` | `String` | `'Leaflet'` | Текст в формате HTML, который будет отображен перед информацией об авторстве. Для отключения необходимо передать `false`. |

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `setPrefix( <String> prefix )` | `this` | Добавляет текст перед информацией об авторстве. |
| `addAttribution( <String> text )` | `this` | Добавляет информацию об авторстве (например, `'Картографические данные 2ГИС'`). |
| `removeAttribution( <String> text )` | `this` | Удаляет информацию об авторстве. |

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

## DG.Control.Scale

Показывает масштаб карты в метрической (метры, километры) и английской (мили, футы) системах измерений. Расширяет [`DG.Control`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control).

```js
DG.control.scale().addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.scale( <`[`DG.Control.Scale options`](#control-scale-option)`> options? )` | Создает индикатор масштаба. |

#### Опции

| Опция | Тип | Значение  <br>\>по умолчанию | Описание |
| --- | --- | --- | --- |
| `maxWidth` | `Number` | `100` | Максимальная ширина элемента в пикселях. |
| `metric` | `Boolean` | `True` | Включает или отключает метрическую систему измерений (метры, километры). |
| `imperial` | `Boolean` | `True` | Включает или отключает английскую систему измерений (мили, футы). |
| `updateWhenIdle` | `Boolean` | `false` | При значении `true`, элемент будет обновляться только при возникновении события [`moveend`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#map-moveend), в противном случае, при каждом событии [`move`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#map-move). |

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

## DG.Control.Ruler

Кнопка включения отображения линейки для измерения расстояний на карте. Расширяет [`DG.Control`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control).

```js
DG.control.ruler().addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.ruler( <`[`DG.Control.Ruler options`](#control-ruler-option)`> options? )` | Создает кнопку включения отображения линейки. |

#### Опции

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

## DG.Control.Traffic

Кнопка включения отображения слоя пробок на карте. Расширяет [`DG.Control`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control).

```js
DG.control.traffic().addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.traffic( <`[`DG.Control.Traffic options`](#control-traffic-option)`> options? )` | Создает элемент управления слоем пробок. |

#### Опции

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

## DG.Control.Fullscreen

Кнопка включения полноэкранного отображения карты, повторный клик в кнопку восстанавливает исходный размер карты. Добавляется на карту по умолчанию, если не передана опция `fullscreenControl` со значением `false`. Расширяет [`DG.Control`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control).

```js
DG.control.fullscreen().addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.fullscreen( <`[`DG.Control.Fullscreen options`](#control-fullscreen-option)`> options? )` | Создает элемент управления полноэкранным режимом. |

#### Опции

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

## DG.Control.LocationControl

Элемент управление (кнопка), при клике на которую определяется и отображается текущее месторасположение пользователя. Если API геолокации не поддерживается устройством, тогда элемент управления не выводится.

```js
DG.control.location().addTo(map);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.control.location( <`[`DG.Control.LocationControl options`](#control-location-option)`> options? )` | Создает элемент управления геопозиционированием. |

#### Опции

| Опция | Тип | Значение  <br>\>по умолчанию | Описание |
| --- | --- | --- | --- |
| `drawCircle` | `Boolean` | `true` | Будет ли отображаться круг, показывающий точность определения месторасположения. |
| `follow` | `Boolean` | `false` | Динамическое обновление месторасположения пользователя, работает, если `watch` и `setView` выставлены в `true`. |
| `stopFollowingOnDrag` | `Boolean` | `false` | Включает или отключает обновление месторасположения пользователя при перетаскивании карты. |
| `metric` | `Boolean` | `true` | Использовать метрические или английские единицы измерения. |
| `locateOptions` | `Object` |  | См. [geo-location options](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#nav-lvl1--%D0%9E%D0%BF%D1%86%D0%B8%D0%B8_%D0%BE%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F_%D0%BC%D0%B5%D1%81%D1%82%D0%BE%D0%BF%D0%BE%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F). |

Опции, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)

#### Методы

Методы, унаследованные от [Control](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Control)
