# Модуль определения проекта 2ГИС

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/rasterjs/reference/dg-project-detector

Проект — это агломерация, включающая крупный город и ближайшие населённые пункты. Данный плагин позволяет получить информацию о просматриваемом в текущий момент времени проекте.

## Примеры использования

Подписка на событие projectchange:

```js
map.on('projectchange', function (e) {
    console.log(e);
});
```

Подписка на событие projectleave:

```js
map.on('projectleave', function (e) {
    console.log(e);
});
```

## События

| Событие | Данные | Описание |
| --- | --- | --- |
| projectchange | ProjectEvent | Возникает, когда пользователь переходит из одного проекта в другой. |
| projectleave | ProjectEvent | Возникает, когда пользователь выходит за пределы текущего проекта. |

## Методы

| Метод | Возвращает | Описание |
| --- | --- | --- |
| getProjectList | Object | Возвращает все доступные проекты. |
| getProject | Object | Возвращает текущий проект. |
