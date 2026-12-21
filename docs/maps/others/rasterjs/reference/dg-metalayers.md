# Слои с мета-информацией

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-metalayers

Позволяет создавать дополнительные слои с мета-информацией и добавлять их на карту.

## DG.Meta.layer

Наследует от [`DG.Layer`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Layer).

#### Создание

| Конструктор | Использование | Описание |
| --- | --- | --- |
| `DG.Meta.layer( <String> source, <`[`DG.Meta.layer options`](#опции)`> options? )` | `DG.Meta.layer(…)` | Создает дополнительный слой с метаинформацией. Принимает в качестве параметра source URL, по которому доступны тайлы допслоя. |

#### Опции

| Опция | Тип | Значение  <br>\>по умолчанию | Описание |
| --- | --- | --- | --- |
| `tileSize` | `Number` | `256` | Размер тайла (ширина и высота в пикселях, предполагается что тайл квадратный). |
| `minZoom` | `Number` | `0` | Минимальный уровень зума. |
| `maxZoom` | `Number` | `18` | Максимальный уровень зума. |
| `zoomOffset` | `Number` | `0` | Значение, на которое будет смещен уровень масштабирования в адресе тайла. |
| `eventBubbling` | `String` | `'transparent'\|\|'layer'` | Способ, которым мета-слой обрабатывает события. Принимает значения **layer** или **transparent** (по-умолчанию):<br><br>-   transparent — мета-слой принимает все события и прокидывает их на карту<br>-   layer — мета-слой принимает события и останавливает их после обработки<br><br> |

#### События

Вы можете подписаться на следующие события, используя [эти методы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--DG.Evented).

| Событие | Данные | Описание |
| --- | --- | --- |
| `mouseover` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при наведении курсором мыши на объект допслоя. |
| `mouseout` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при когда курсор мыши покидает границы объекта допслоя. |
| `mousemove` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при движении курсора мыши над объектом допслоя. |
| `click` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при клике мыши в допслой. |
| `dblclick` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при двойном клике мыши в допслой. |
| `mousedown` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при нажатии мыши, когда курсор находится над допслоем. |
| `contextmenu` | [`MetaEvent`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#nav-lvl1--%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9) | Вызывается при клике правой кнопкой мыши в допслой. |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `getOrigin()` | `Object` | Возвращает origin-инстанс допслоя. |

## DG.Meta.origin

Работает с метаданными слоя, наследует от [`DG.Class`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/base-classes#dgclass).

#### Создание

| Конструктор | Использование | Описание |
| --- | --- | --- |
| `DG.Meta.origin( <String> source, <DG.Meta.layer options> options? )` | `DG.Meta.origin(…)` | Создает инстанс для работы с данными метаслоя. Принимает в качестве параметра source URL, по которому доступны тайлы допслоя. |

#### Опции

| Опция | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `subdomains` | `String` или `String[]` | `'0123'` | Поддомены тайлового сервиса. Могут передаваться одной строкой (где каждая буква — имя поддомена) или массивом строк. |
| `dataFilter` | `Function` | `null` | Опциональный параметр, который принимает функцию для фильтрации или преобразования метаданных, полученных от сервера. |

#### Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| `getTileData( <Object> coord)` | `Object` | Возвращает метаданные метаслоя по заданному тайлу. |
| `setTileData( <String>/<Object> coord, <Object> data)` | `this` | Присваевает данные data для тайла с ключем coord. |
| `flush()` | `this` | Полностью очищает закешированные данные по всем тайлам. |
| `setURL( <String> url, <Boolean> flush?)` | `this` | Устанавливает url, по которому забираются метаданные. Если передан парметр flush=true, закешированные данные будут очищены. |
| `getTileKey( <Object> coord)` | `String` | Возвращает ключ тайла в виде строки. |
