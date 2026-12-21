# Базовые типы данных

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types

В данном разделе описаны классы базовых типов данных, которые часто встречаются на страницах руководства API карт и которые необходимы для работы с многими объектами карты.

## DG.LatLng

Географическая точка с определенной широтой и долготой.

```js
var latlng = DG.latLng(54.98, 82.89);
```

Все методы, которые принимают объекты LatLng, также принимают широту и долготу в виде простого массива или объекта (если не указано иное), то есть данные записи эквивалентны:

```js
map.panTo([54.98, 82.89]);
map.panTo({ lon: 82.89, lat: 54.98 });
map.panTo({ lat: 54.98, lng: 82.89 });
map.panTo(DG.latLng(54.98, 82.89));
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.latLng( <Number> latitude, <Number> longitude, <Number> altitude? )` | Создает объект, представляющий географическую точку с определенной широтой и долготой (и опционально высотой). |
| `DG.latLng( <Array> coords )` | Ожидает массив вида `[Number, Number]` или `[Number, Number, Number]` в качестве аргумента. |
| `DG.latLng( <Object> coords )` | Ожидает объект вида `{lat: Number, lng: Number}` или `{lat: Number, lng: Number, alt: Number}` в качестве аргумента. |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `equals( <`[`LatLng`](#nav-lvl1--DG.LatLng)`> otherLatLng, <Number> maxMargin? )` | `Boolean` | Возвращает `true`, если переданная широта и долгота находится в той же позиции (с небольшой погрешностью). Погрешность, используемую по умолчанию, можно изменить передав аргумент `maxMargin`. |
| `toString()` | `String` | Возвращает строковое представление позиции (удобно при отладке). |
| `distanceTo( <`[`LatLng`](#nav-lvl1--DG.LatLng)`> otherLatLng )` | `Number` | Возвращает расстояние (в метрах) до переданной широты и долготы, рассчитанное по [формуле Haversine](http://en.wikipedia.org/wiki/Haversine_formula). |
| `wrap()` | [`LatLng`](#nav-lvl1--DG.LatLng) | <br><br>Возвращает новый объект [`LatLng`](#nav-lvl1--DG.LatLng), в котором долгота нормализуется в диапазон от -180 до 180 градусов.<br><br> |
| `toBounds( <Number> sizeInMeters )` | [`LatLngBounds`](#nav-lvl1--DG.LatLngBounds) | <br><br>Возвращает новый объект, [`LatLngBounds`](#nav-lvl1--DG.LatLngBounds) в котором каждая из границ отстоит от указанной точки на `sizeInMeters` метров.<br><br> |

#### Свойства

| Свойство | Тип | Описание |
| --- | --- | --- |
| `lat` | `Number` | Широта в градусах. |
| `lng` | `Number` | Долгота в градусах. |
| `alt` | `Number` | Высота в метрах (опционально). |

## DG.LatLngBounds

Описывает прямоугольную географическую область на карте.

```js
var southWest = DG.latLng(54.9801, 82.8974),
    northEast = DG.latLng(54.9901, 82.9074),
    bounds = DG.latLngBounds(southWest, northEast);
```

Все методы, которые принимают объекты LatLngBounds также принимают их в виде простого массива (если не указано иное), то есть границы могут быть указаны, как в этом примере:

```js
map.fitBounds([
    [54.9801, 82.8974],
    [54.9901, 82.9074],
]);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.latLngBounds( <`[`LatLng`](#nav-lvl1--DG.LatLng)`> southWest, <`[`LatLng`](#nav-lvl1--DG.LatLng)`> northEast )` | Создает объект [`LatLngBounds`](#nav-lvl1--DG.LatLngBounds), определяя юго-западный и северо-восточный углы прямоугольника. |
| `DG.latLngBounds( <LatLng[]> latlngs)` | Создает объект [`LatLngBounds`](#nav-lvl1--DG.LatLngBounds) на основе географических точек, которые находятся внутри описываемой области. Удобно использовать, если необходимо подстроить центр и масштаб карты с помощью метода [fitBounds](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#nav-lvl2--%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D1%8B_%D0%BC%D0%BE%D0%B4%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D0%B8_%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D1%8F_%D0%BA%D0%B0%D1%80%D1%82%D1%8B). |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `extend( <`[`LatLng`](#nav-lvl1--DG.LatLng)`> latlng )` | `this` | Расширяет область таким образом, чтобы в них входила переданная точка. |
| `extend( <`[`LatLngBounds`](#nav-lvl1--DG.LatLngBounds)`> otherBounds )` | `this` | Расширяет область таким образом, чтобы в них входили переданные границы другой области. |
| `pad( <Number> bufferRatio )` | [`LatLngBounds`](#nav-lvl1--DG.LatLngBounds) | Возвращает бо́льшую область, увеличенную на заданный процент в каждом из направлений. |
| `getCenter()` | [`LatLng`](#nav-lvl1--DG.LatLng) | Возвращает центральную точку области. |
| `getSouthWest()` | [`LatLng`](#nav-lvl1--DG.LatLng) | Возвращает крайнюю юго-западную точку области. |
| `getNorthEast()` | [`LatLng`](#nav-lvl1--DG.LatLng) | Возвращает крайнюю северо-восточную точку области. |
| `getNorthWest()` | [`LatLng`](#nav-lvl1--DG.LatLng) | Возвращает крайнюю северо-западную точку области. |
| `getSouthEast()` | [`LatLng`](#nav-lvl1--DG.LatLng) | Возвращает крайнюю юго-восточную точку области. |
| `getWest()` | `Number` | Возвращает западную границу (долготу) области. |
| `getSouth()` | `Number` | Возвращает южную границу (широту) области. |
| `getEast()` | `Number` | Возвращает восточную границу (долготу) области. |
| `getNorth()` | `Number` | Возвращает северную границу (широту) области. |
| `contains( <`[`LatLngBounds`](#nav-lvl1--DG.LatLngBounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если область содержит переданные границы. |
| `contains( <`[`LatLng`](#nav-lvl1--DG.LatLng)`> latlng )` | `Boolean` | Возвращает `true`, если область содержит переданную точку. |
| `intersects( <`[`LatLngBounds`](#nav-lvl1--DG.LatLngBounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если границы области пересекают переданные границы хотя бы в одной точке. |
| `overlaps( <`[`Bounds`](#nav-lvl1--DG.Bounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если границы области перекрывают переданные границы в некотором пространстве. |
| `toBBoxString()` | `String` | Возвращает строку с координатами границ в формате `'southwest_lng,southwest_lat,northeast_lng,northeast_lat'`. Удобно использовать для отправки запросов к веб-сервисам, возвращающим геоданные. |
| `equals( <`[`LatLngBounds`](#nav-lvl1--DG.LatLngBounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если координаты текущей прямоугольной области эквивалентны переданным (с небольшой погрешностью). |
| `isValid()` | `Boolean` | Возвращает `true`, если свойства объекта (данные границ) инициализированы должным образом. |

## DG.Point

Точка с пиксельными координатами x и y.

```js
var point = DG.point(200, 300);
```

Все методы, которые принимают объекты [`Point`](#nav-lvl1--DG.Point), также принимают координаты в виде простого массива (если не указано иное), то есть данные записи эквивалентны:

```js
map.panBy([200, 300]);
map.panBy(DG.point(200, 300));
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.point( <Number> x, <Number> y, <Boolean> round? )` | Создает объект Point с заданными координатами `x` и `y`, при необходимости округляя значения (если `round` установлен в `true`). |
| `DG.point( <Number[]> coords)` | Ожидает массив вида `[x, y]`. |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `clone()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает копию оригинального объекта. |
| `add( <`[`Point`](#nav-lvl1--DG.Point)`> otherPoint )` | [`Point`](#nav-lvl1--DG.Point) | Возвращает результат сложения координат заданной точки и текущей. |
| `subtract( <`[`Point`](#nav-lvl1--DG.Point)`> otherPoint )` | [`Point`](#nav-lvl1--DG.Point) | Возвращает результат вычитания координат заданной точки из текущей. |
| `divideBy( <Number> num )` | [`Point`](#nav-lvl1--DG.Point) | Возвращает результат деления координат текущей точки на произвольное число. |
| `multiplyBy( <Number> num )` | [`Point`](#nav-lvl1--DG.Point) | Возвращает результат умножения координат текущей точки на произвольное число. |
| `scaleBy( <`[`Point`](#nav-lvl1--DG.Point)`> scale )` | [`Point`](#nav-lvl1--DG.Point) | Возвращает новую точку, каждая координата которой получена умножением на соответствующую координату `scale`. В терминах линейной алгебры, данная операция производит умножение на [матрицу масштабирования](https://en.wikipedia.org/wiki/Scaling_%28geometry%29#Matrix_representation), заданную `scale`. |
| `unscaleBy( <`[`Point`](#nav-lvl1--DG.Point)`> scale )` | [`Point`](#nav-lvl1--DG.Point) | Обратная операция, относительно `scaleBy`. |
| `round()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает копию оригинального объекта с округленными координатами. |
| `floor()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает копию оригинального объекта с координатами, округленными вниз. |
| `ceil()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает копию оригинального объекта с координатами, округленными вверх. |
| `distanceTo( <`[`Point`](#nav-lvl1--DG.Point)`> otherPoint )` | `Number` | Возвращает декартово расстояние между текущй и заданной точками. |
| `equals( <`[`Point`](#nav-lvl1--DG.Point)`> otherPoint )` | `Boolean` | Возвращает `true`, если заданная точка имеет аналогичные координаты. |
| `contains( <`[`Point`](#nav-lvl1--DG.Point)`> otherPoint )` | `Boolean` | Возвращает `true`, если обе координаты заданной точки меньше (в абсолютных величинах) координат текущей точки. |
| `toString()` | `String` | Возвращает строковое представление точки (удобно для отладки). |

#### Свойства

| Свойство | Тип | Описание |
| --- | --- | --- |
| `x` | `Number` | Координата x. |
| `y` | `Number` | Координата y. |

## DG.Bounds

Описывает прямоугольную область на карте в пиксельных координатах.

```js
var p1 = DG.point(10, 10),
    p2 = DG.point(40, 60),
    bounds = DG.bounds(p1, p2);
```

Все методы, которые принимают объекты [`Point`](#nav-lvl1--DG.Point) также принимают их в виде простого массива (если не указано иное), то есть границы могут быть указаны, как в этом примере:

```js
otherBounds.intersects([
    [10, 10],
    [40, 60],
]);
```

#### Создание

| Конструктор | Описание |
| --- | --- |
| `DG.bounds( <`[`Point`](#nav-lvl1--DG.Point)`> topLeft, <`[`Point`](#nav-lvl1--DG.Point)`> bottomRight )` | Создает объект Bounds на основе переданных координат (обычно, координат левого-верхнего и правого-нижнего углов). |
| `DG.bounds( <Point[]> points )` | Создает объект Bounds на основе массива координат переданных точек. |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `extend( <`[`Point`](#nav-lvl1--DG.Point)`> point )` | `this` | Расширяет область таким образом, чтобы в нее входила переданная точка. |
| `getCenter( <Boolean> round? )` | [`Point`](#nav-lvl1--DG.Point) | Возвращает центральную точку области. |
| `getBottomLeft()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает координаты левого-нижнего угла области. |
| `getTopRight()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает координаты правого-верхнего угла области. |
| `getSize()` | [`Point`](#nav-lvl1--DG.Point) | Возвращает размер области. |
| `contains( <`[`Bounds`](#nav-lvl1--DG.Bounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если область содержит переданные границы. |
| `contains( <`[`Point`](#nav-lvl1--DG.Point)`> point )` | `Boolean` | Возвращает `true`, если область содержит переданную точку. |
| `intersects( <`[`Bounds`](#nav-lvl1--DG.Bounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если границы области пересекают переданные границы хотя бы в одной точке. |
| `overlaps( <`[`Bounds`](#nav-lvl1--DG.Bounds)`> otherBounds )` | `Boolean` | Возвращает `true`, если границы области перекрывают переданные границы в некотором пространстве. |

#### Свойства

| Свойство | Тип | Описание |
| --- | --- | --- |
| `min` | [`Point`](#nav-lvl1--DG.Point) | Левый верхний угол прямоугольной области. |
| `max` | [`Point`](#nav-lvl1--DG.Point) | Правый нижний угол прямоугольной области. |
