# Внешние модули

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-external-modules

Кроме возможности подключить один из [пакетов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ru/maps/others/rasterjs/reference/dg-loading#nav-lvl1--%D0%9E%D0%BF%D1%86%D0%B8%D0%B8_%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F) модулей 2ГИС, вы можете загружать модули других разработчиков со сторонних серверов. API карт совместим с большинством модулей библиотеки Leaflet. Также вы можете разработать и подключить [собственный модуль](https://github.com/2gis/maps-api-2.0/blob/master/CONTRIBUTING.md#%D0%9A%D0%B0%D0%BA-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D1%82%D1%8C-%D1%81%D0%BE%D0%B1%D1%81%D1%82%D0%B2%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8C).

## Подключение

Для подключения внешних модулей используется функция `DG.plugin`. Ниже мы рассмотрим несколько примеров ее использования.

Использование функции `DG.plugin` в случае, когда модуль должен быть загружен до начала инициализации карты:

```js
// загрузка кода API карт
DG.then(function () {
    // загрузка кода модуля
    return DG.plugin('https://raw.github.com/mlevans/leaflet-hash/master/leaflet-hash.js');
}).then(function () {
    // инициализация карты
    var map = DG.map('map', {
        center: [54.98, 82.89],
        zoom: 13,
    });
    // инициализация модуля
    L.hash(map);
});
```

Если модуль не нужен на начальном этапе работы с картой, тогда можно использовать его отложенную загрузку и инициализацию (например, при клике на кнопку):

```js
// загрузка кода API карт
DG.then(function () {
    // инициализация карты
    map = DG.map('map', {
        center: [54.98, 82.89],
        zoom: 13,
    });
});

// код, который может быть вызван по требованию
DG.then(function () {
    // загрузка кода модуля
    return DG.plugin('https://raw.github.com/mlevans/leaflet-hash/master/leaflet-hash.js');
}).then(function () {
    // инициализация модуля
    L.hash(map);
});
```

## DG.plugin

Отвечает за загрузку внешних модулей. Параметры функции:

| Вызов | Возвращает | Описание |
| --- | --- | --- |
| `DG.plugin( <String> url \| <Array> [<String> url, <String> url, ...] )` | `Promise` | Загружает модули. В качестве параметров должны быть указкны прямые ссылки на js и css файлы. |
