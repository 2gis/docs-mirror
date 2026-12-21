# Линейка

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-ruler

Отображает на карте линейку, позволяющую измерять расстояния между географическими точками.

## DG.Ruler

### Пример использования

Создание и отображение линейки на карте:

```js
var latLngs = [
    [51.7314, 36.1938],
    [51.7307, 36.1894],
    [51.7297, 36.1926],
    [51.7299, 36.1968],
    [51.7307, 36.1968],
];
const ruler = DG.ruler().addTo(map);
ruler.setLatLngs(latLngs);
```

### Создание

| Конструктор | Использование | Описание |
| --- | --- | --- |
| `DG.Ruler( <`[`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`[]> latlngs, <`[`Ruler options`](#dgruler-options)`> options? )` | `DG.ruler(…)` | Создает объект линейки по переданному массиву географических точек и необязательному объекту опций. |

### Опции

| Опция | Тип | Значение  <br>\>по умолчанию | Описание |
| --- | --- | --- | --- |
| `editable` | `Boolean` | `'true'` | Возможно ли изменять промежуточные точки линейки. |

### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `addTo( <`[`Map`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/map#dgmap)`> map )` | `this` | Добавляет линейку на карту. |
| `getTotalDistance()` | `Number` | Возвращает расстояние (в метрах) между начальной и конечной точками. |
| `addLatLng( <`[`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`> latlng )` | `this` | Добавляет точку в линейку. |
| `setLatLngs( <`[`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`[]> latlngs )` | `this` | Заменяет все точки линейки массивом переданных географических точек. |
| `getLatLngs()` | [`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`[]` | Возвращает массив точек линейки. |
| `spliceLatLngs( <Number> index, <Number> pointsToRemove, <`[`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`> latlng?, … )` | [`LatLng`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/basic-types#dglatlng)`[]` | Позволяет добавлять, удалять или заменять точки в линейке. Синтаксис аналогичен [Array#splice](https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Array/splice). Возвращает массив удаленных точек. |
