# Релизы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/releases

## Декабрь 2026 г.

-   Теперь в заголовке вкладки браузера отображается название открытого дашборда и сцены.
-   Теперь в списке слоёв отображается предупреждающий значок, если слой содержит данные, которые не отображаются на карте из-за настроек визуализации.
-   Изменены атрибуты, которые отображаются по умолчанию в [тултипах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview#configuring-tooltip) для слоёв, созданных из системных наборов данных.
-   Добавлено предупреждение о прекращении действия текущего тарифа при подключении тарифа «Базовый».
-   Удалён параметр **Тип агрегации цвета** для слоёв, созданных при агрегации данных в виде [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Ускорена работа с визуализациями при отображении тултипов и клике на карту.
-   Исправлено отображение полигонов и линий.
-   Исправлена ошибка отображения тултипов, которая возникала при наложении слоёв.
-   Ускорена загрузка данных.

## Ноябрь 2026 г.

-   Добавлена возможность настраивать подписи для слоёв со способом визуализации [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon).
-   Добавлена возможность изменять [параметры агрегации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/aggregation#parameters) для слоёв с агрегированными данными и переименовывать их.
-   Изменён интерфейс карточки слоя: доступные операции объединены в панель со значками и всплывающими подсказками.
-   Теперь, если у пользователя исчерпан лимит на создание слоёв, при попытке создать новый слой отображается диалоговое окно для создания новой сцены или уведомление о смене тарифа.
-   Ускорена загрузка данных и уменьшено потребление памяти.
-   Исправлено отображение данных при наклоне карты.
-   Исправлено отображение предпросмотра виджета.

## Октябрь 2026 г.

-   Добавлена возможность [запускать сценарии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/assistant#launching-scenario) в Умном ассистенте.
    
-   Добавлен готовый сценарий аналитики [Потенциал локации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview#location).
    
-   Добавлена возможность управлять видимостью слоёв через виджет [Легенда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/legend#layer-visibility).
    
-   Обновлены условия демо-тарифа:
    
    -   пользователям доступны все системные наборы данных, кроме **Активность аудитории** и **Туристический потенциал**;
    -   данные доступны только для Василеостровского района г. Санкт-Петербурга.
-   Добавлены ссылки на примеры дашбордов для готовых [сценариев аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
    
-   Добавлены ссылки на примеры сцен, созданных на основе [системных наборов данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview), а также ссылки на документацию.
    
-   Теперь при удалении слоя в диалоговом окне отображается список слоёв, в которых он используется для [агрегации данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/aggregation).
    
-   Теперь пользователям с демо-тарифом при выборе геофильтров отображается предупреждение о доступных территориях (Василеостровский район г. Санкт-Петербурга).
    
-   Обновлена библиотека для отрисовки элементов визуализации данных.
    
-   Увеличена скорость и улучшена стабильность заливки зданий на карте при использовании способа визуализации **Здания**.
    
-   Исправлена ошибка, возникавшая при создании первого дашборда из готового сценария аналитики.
    
-   Исправлена ошибка, при которой не сохранялось описание пользовательского набора данных.
    
-   Исправлена ошибка, возникавшая при фильтрации доступных категорий данных во время создания слоя.
    
-   Исправлено обновление данных в карточке объекта при фильтрации данных.
    
-   Снижено потребление памяти при визуализации данных из наборов [Пешеходный трафик](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/pedestrians), [Автомобильный трафик (обобщённый)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/cars) и [Автомобильный трафик (детальный)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/cars-detailed).
    

## Сентябрь 2026 г.

-   Добавлена возможность скрывать границы и названия территорий в настройках виджета [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison#groups).
-   Добавлена возможность [управлять историей чатов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/assistant#managing-chats) в Умном ассистенте.
-   Исправлена ошибка, возникавшая при выборе чекбокса **Все значения** для атрибутов в виджетах.
-   Снижено потребление памяти при использовании способа визуализации **Кластер**.

## Август 2026 г.

-   Добавлена возможность предпросмотра виджета при [экспорте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/manage#exporting-widget).
-   Добавлена обработка ошибок при [экспорте дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#exporting-dashboard).

## Июль 2026 г.

-   Добавлена возможность создавать отчёт с [анализом локации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/location).
-   Добавлена возможность [экспортировать виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/manage#exporting-widget) в файл в формате CSV.
-   Добавлена возможность [переименовывать сцены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/manage#renaming-scene) двойным нажатием.
-   Добавлена возможность выбирать все доступные значения атрибутов при создании или редактировании виджетов.
-   Добавлен индикатор применённых фильтров в виджете [Фильтр-срез](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#via-slices).
-   Улучшены стили заголовков в чате с Умным ассистентом.
-   Теперь для данных в виде [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3) отображаются ячейки с самым высоким доступным уровнем детализации, если выбран любой способ визуализации, кроме H3.
-   Исправлена ошибка расчёта диапазонов для числовых атрибутов в виджетах.
-   Исправлена ошибка отображения малых значений в виджете **Легенда**.
-   Исправлено центрирование карты при работе с данными в виде [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
-   Исправлен расчёт размера иконок для точек в способе визуализации **Точка**.
-   Исправлено поведение виджета **Фильтр-срез** при добавлении и удалении фильтров со сквозными атрибутами.

## Июнь 2026 г.

-   Добавлена возможность выбирать координаты с помощью клика по карте при [создании или редактировании точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#adding-objects).
-   Добавлена возможность [создавать слои с точками](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create#creating-points-layer) на карте, не загружая набор данных. Слой с точками доступен только в рамках дашборда, в котором он создан.
-   Добавлена возможность выбирать в виджетах даты после текущего дня.
-   Добавлен [глоссарий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/glossary) с терминами, используемыми в документации и интерфейсе 2ГИС Про.
-   Добавлена возможность скопировать текст ответа Умного ассистента.
-   Добавлена возможность создать сцену и использовать поиск по дашбордам при [создании слоя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create).
-   Добавлено предупреждение об отсутствии данных пешеходного трафика для некоторых городов в форме настройки тарифа «Базовый». Полный список доступных территорий см. в инструкции [Пешеходный трафик](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/pedestrians#available-territories).
-   Теперь при отсутствии данных для слоя с визуализацией **Контур** отображается тултип с пояснением.
-   Исправлена ошибка, возникавшая при редактировании атрибутов в пользовательских наборах данных с точками.
-   Исправлена проблема со скоростью получения легенды и оптимизировано расположение виджетов при экспорте дашборда.

## Май 2026 г.

-   Добавлена возможность [экспортировать все сцены дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#exporting-dashboard) в один файл в формате PDF.

## Апрель 2026 г.

-   Добавлена возможность рассчитывать удельные значения атрибутов на единицу площади в виджете [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison).
-   Добавлен набор данных [Привлекательность локаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/attractiveness).
-   Обновлён набор данных [Пешеходный трафик](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/pedestrians): добавлены новые фильтры, а трафик теперь рассчитывается за сутки и типовые часы.
-   Добавлена возможность самостоятельно подключить [тариф «Базовый»](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/prices) с расширенными возможностями работы и доступом к данным.
-   Добавлен тип виджета [Произвольный виджет](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/custom-widget) для встраивания внешних ресурсов или произвольных элементов на сцены дашборда.
-   Добавлена возможность указывать группу с целевыми значениями в виджете [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison) и отображать разницу между ними и значениями в других группах.
-   Добавлена возможность [исключать виджеты из фильтрации на сцене](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#excluding-from-filtering).

## Март 2026 г.

-   Добавлена возможность [редактировать точки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#editing-points) в загруженных вручную наборах данных.

## Февраль 2026 г.

-   Добавлена возможность указывать единицы измерения для удельных показателей при [агрегации данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/aggregation#parameters).
-   Добавлена возможность использовать сквозные атрибуты из разных наборов данных при фильтрации данных на сцене [через срезы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#via-slices).
-   Добавлена поддержка форматирования значений в легенде в виджетах [Линейчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart), [Столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart), [Гистограмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram) и [Круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart).
-   Добавлена возможность переименовывать группы для сравнения на вкладке **На карте** в виджете [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison).

## Январь 2026 г.

-   Добавлены возможности [публикации дашборда по ссылке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#publishing-dashboard). Теперь владельцы дашборда могут:
    
    -   ограничить территории, которые будут доступны по ссылке;
    -   отменить публикацию ссылки;
    -   выбрать дату, до которой будет действовать ссылка.
-   Добавлена возможность настраивать цвета для диапазонов данных в легенде во всех [способах визуализации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
    

## Декабрь 2025 г.

-   Добавлен набор данных [Благосостояние населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/welfare).
-   Добавлена возможность использовать сквозные атрибуты из разных наборов данных при фильтрации данных на сцене [через виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#via-widgets).
-   Добавлена возможность рассчитывать удельные показатели (отношение двух значений атрибутов) при [агрегации данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/aggregation).
-   Добавлена возможность использовать [Умный ассистент](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/assistant) — инструмент для работы с 2ГИС Про на основе искусственного интеллекта.

## Ноябрь 2025 г.

-   Добавлена возможность настраивать тултипы для способа визуализации [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour). Теперь вы можете настроить список атрибутов данных и выбирать тип агрегации числовых атрибутов.
-   Добавлена возможность [фильтровать данные на сцене с помощью срезов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#via-slices) и применять фильтры сразу для нескольких слоёв или атрибутов в одном виджете.
-   Добавлена возможность настраивать тултипы для способов визуализации [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid), [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin), [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster) и [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3). Теперь вы можете настроить список атрибутов данных и выбирать тип агрегации числовых атрибутов.

## Октябрь 2025 г.

-   Добавлена возможность выбирать период до текущей даты (режим **Последние**) для группировки значений в виджете [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison).
-   Добавлена возможность [загружать данные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) в виде ячеек H3.
-   Добавлена возможность группировать значения по атрибутам с типом `Дата` для просмотра изменения данных с течением времени в виджете [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison).
-   Добавлена возможность настраивать ширину линий на основе числового атрибута данных для способа визуализации [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line).
-   Добавлена возможность настраивать цвета столбцов и секторов для отдельных значений в виджетах [Линейчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart), [Столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart), [Гистограмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram) и [Круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart).
-   Добавлена возможность группировать значения по атрибутам с типом `Дата` для просмотра изменения данных с течением времени в виджетах [Линейчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart), [Столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart), [Гистограмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram), [Линейный график](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/line-graph), [Круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart) и [График с областями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/area-chart).
-   Добавлена возможность настраивать прозрачность заливки и обводки полигонов для способа визуализации [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon).
-   Добавлена возможность настраивать радиус точки на основе числового атрибута данных для способа визуализации [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point).
-   Добавлена возможность форматировать значения числовых атрибутов данных во всех [виджетах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview), кроме текстового.
-   Добавлена возможность [обновлять загруженный набор данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#updating-dataset).
-   Добавлен формат даты и времени для [загрузки и работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload#dates-and-time) с собственными геоданными: `YYYY-MM-DDTHH:MM:SS.sss±HH:MM`.
-   Добавлена возможность создавать [сценарии аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview) (готовые сцены со слоями и виджетами): **Конкуренты и спрос**, **Инфраструктура города**, **Демографический портрет населения**, **Центры притяжения коммерции**, **Транспортная доступность**.

## Сентябрь 2025 г.

-   Добавлен набор данных [Территориальное деление](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/territorial).
-   Добавлена возможность [копировать слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage#copying-a-layer) из одной сцены дашборда в другую.
-   Добавлены типы агрегации цвета (параметр **Тип агрегации цвета**):
    -   По медиане, минимуму и максимуму для способов визуализации [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid), [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin), [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings) и [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
    -   По минимуму и максимуму для способов визуализации [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour) и [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster).
-   Добавлены типы агрегации высоты (параметр **Тип агрегации высоты**):
    -   По медиане, минимуму и максимуму для способов визуализации [Сетка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/grid), [Соты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/hexbin) и [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
    -   По минимуму и максимуму для способа визуализации [Контур](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/contour).

## Август 2025 г.

-   Добавлена возможность [экспортировать сцены дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/manage) в файл в формате PDF.
-   Добавлена возможность экспортировать данные из пользовательских наборов: [загруженных как файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#exporting-data) и [загруженных по API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#exporting-data-api).
-   Добавлена возможность использовать единый цвет столбцов для [линейчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart#parameters) и [столбчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart#parameters) при выборе текстового атрибута группировки: см. параметр **Однотонный график**.
-   Добавлена возможность строить на карте полигоны и использовать их в качестве [геофильтров](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters).
-   Добавлен набор данных [Динамика организаций](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/dynamics).
-   Добавлена возможность вручную [обновлять содержимое дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#updating-dashboard), к которому выдан доступ на просмотр.

## Июль 2025 г.

-   Добавлена возможность показывать в виджете [Индикатор](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/counter) целевое значение и разницу между текущим и целевым значениями.
-   Добавлена возможность группировать значения в виджете [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison) по элементам визуализации на карте. Для этого кликните на элемент визуализации с типом H3, Контур или Полигон.
-   Добавлена возможность строить [зоны доступности](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/proximity) для общественного транспорта.
-   Добавлена возможность выдавать совместный доступ другим пользователям к наборам данных, [загруженным как файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#access-management) и [загруженным по API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#access-management-api).
-   Теперь, если на сцене дашборда отсутствуют данные из выборки из-за [применённых фильтров](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering), в списке слоёв рядом с соответствующим слоем появляется предупреждающий значок.
-   Теперь пользователи с [доступом на просмотр дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#granting-access-to-dashboard) могут скрывать виджеты или включать отображение, если виджеты ранее были скрыты. Настройки сохраняются до тех пор, пока владелец дашборда не отредактирует виджеты (например, добавит или удалит их).
-   Теперь при построении [зон доступности](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/proximity) вы можете отключать вырезание внутренних зон из внешних. При отключении опции создаются зоны с накоплением: каждая следующая зона включает данные из предыдущих зон.
-   Описаны [системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/overview#system-requirements) для использования 2ГИС Про.
-   Добавлена возможность [скрывать тип агрегации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/statistics#parameters) в виджете **Статистика**.
-   Добавлена возможность выбирать логический агрегирующий атрибут в виджетах [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison), [Статистика](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/statistics) и [Индикатор](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/counter).
-   Добавлена возможность указывать тип распределения для [линейчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart#parameters), [столбчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart#parameters), [гистограммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram#parameters) и [линейного графика](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/line-graph#parameters).
-   Теперь у пользователей с [доступом на просмотр дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#granting-access-to-dashboard) сохраняется настроенное положение виджетов на сценах дашборда после обновления страницы.
-   Добавлен тип виджета [Индикатор](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/counter) для отслеживания значения атрибута данных из слоя.
-   Добавлен тип виджета [Сравнение](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/comparison) для сравнения значений данных из разных групп в виде таблицы.
-   Добавлен тип виджета [Статистика](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/statistics) для просмотра краткой статистики по данным.
-   Добавлены функции для совместной работы над дашбордами:
    -   Возможность [выдавать совместный доступ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#granting-access-to-dashboard) на просмотр или редактирование дашборда другим пользователям.
    -   Возможность [отправлять копию дашборда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#sending-dashboard-copy).

## Июнь 2025 г.

-   Добавлена возможность использовать [линейчатые диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart) и [столбчатые диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart) с накоплением: объединять столбцы из одной группы в один столбец из нескольких сегментов.
-   Добавлена возможность использовать автоматическую [тему карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/management): тема карты будет меняться в зависимости от темы в браузере. Теперь используется как тема по умолчанию.
-   Добавлена возможность указывать собственные названия для осей для [линейчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart#parameters), [столбчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart#parameters), [гистограммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram#parameters), [линейного графика](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/line-graph#parameters) и [графика с областями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/area-chart#parameters).

## Май 2025 г.

-   Добавлена возможность использовать второй атрибут группировки для [линейчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart) и [столбчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart), чтобы сравнивать значения сразу по двум параметрам.
-   Добавлен график распределения населения по полу и возрасту в виде пирамиды в результатах фильтрации для набора данных [Половозрастной состав населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/sex-age-composition).
-   Добавлена возможность выбирать на карте с помощью клика стандартные территории и использовать их в качестве [геофильтров](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters).
-   Добавлена возможность показывать и скрывать сразу все слои сцены: см. инструкцию [Операции со слоями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage).
-   Добавлен тип виджета [График с областями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/area-chart): аналог линейного графика с заливкой области между линией и осями.
-   Добавлен тип виджета [Текстовый виджет](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/text) для отображения блоков с текстом.
-   Добавлены функции для работы с данными, [загруженными как файл](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload):
    -   Теперь появляется предупреждение при попытке загрузить файл, если он содержит два столбца с одинаковыми названиями.
    -   Добавлена возможность редактировать выборку (например, добавлять объекты в виде точек), если из выборки удалены все объекты.
-   Добавлена поддержка отображения только даты (без времени) для поля с типом `date` в тултипе и карточке объекта.

## Апрель 2025 г.

-   Добавлена поддержка тёмной темы в интерфейсе 2ГИС Про. Чтобы переключиться на тёмную тему, нажмите значок ![Тёмная тема](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/dark-theme-icon.svg) в левом нижнем углу интерфейса.
-   Добавлена возможность настраивать порядок слоёв в виджете [Легенда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/legend).
-   Добавлены функции для всех способов [визуализации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview) данных (кроме способа **Тепловая карта**):
    -   Возможность использовать экспоненциальный тип шкалы для отображения элементов на карте и в легенде.
    -   Возможность настраивать диапазоны данных в легенде вручную.
-   Добавлены функции [круговой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart#parameters):
    -   Возможность разделять секторы круга промежутками.
    -   Возможность указывать внутренний радиус круга.
-   Добавлена возможность использовать типы агрегации по медиане, 80-му, 95-му и 99-му процентилю для [линейчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart#parameters), [столбчатой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart#parameters), [линейного графика](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/line-graph#parameters) и [круговой диаграммы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart#parameters).
-   Добавлена возможность [открывать виджеты на весь экран](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/manage#full-screen-mode).
-   Добавлены функции [временной шкалы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/timeline):
    -   Возможность строить график с распределением количества объектов в зависимости от периода времени.
    -   Возможность указывать размер шага в месяцах и годах.
-   Добавлена возможность [фильтровать данные на сцене с помощью нажатия на виджет](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#via-widgets).
-   Добавлен набор данных [Туристический потенциал](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/tourists).

## Март 2025 г.

-   Добавлена возможность [создавать сцены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/create) для работы с разными сценариями аналитики данных в одном дашборде.
-   Теперь вы можете для каждой сцены дашборда добавлять уникальные слои и виджеты, указывать геофильтры, а также настраивать [стили карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/management) и [настройки положения камеры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/scenes/manage#configuring-camera-position).
-   Теперь при [создании нового слоя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/create) необходимо выбрать сцену, в которую он будет добавлен.
-   Добавлена возможность выбирать конкретные значения текстовых атрибутов группировки для отображения в виджетах помимо топ-5 и топ-10 значений: см. инструкции [Линейчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart#parameters), [Столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart#parameters), [Гистограмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/histogram#parameters), [Линейный график](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/line-graph#parameters) и [Круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart#parameters).
-   Добавлена возможность использовать в качестве [геофильтров](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#geofilters) зоны доступности и окружности.
-   Добавлен набор данных [Остановки общественного транспорта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/stops).

## Февраль 2025 г.

-   Добавлен набор данных [Активность аудитории](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/audience).
-   Добавлены форматы `.xlsx` и `.gpkg` для [загрузки и работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) с собственными геоданными.
-   Добавлена возможность группировать данные в виджете и агрегировать значения в каждой группе с помощью функции агрегации: см. инструкции [Линейчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/bar-chart), [Столбчатая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/column-chart), [Линейный график](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/line-graph) и [Круговая диаграмма](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/pie-chart).

## Январь 2025 г.

-   Выпущен сервис аутентификации 2ГИС: Platform ID. Если вы уже пользуетесь 2ГИС Про, вам не нужно регистрироваться повторно или обновлять свои данные.

## Декабрь 2024 г.

-   Добавлен набор данных [Автомобильный трафик (детальный)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/cars-detailed).
-   Добавлен набор данных [Половозрастной состав населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/sex-age-composition).
-   Добавлен тип виджета [Временная шкала](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/timeline) для просмотра изменения данных в динамике.
-   Добавлена возможность [фильтровать данные по территориям](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#getting-started) в отдельном окне **Настройки геофильтров** и добавлять до 50 геофильтров.
-   Добавлена возможность отображать на сцене данные слоя только для определённых территорий без изменения выборки: см. инструкцию [Фильтрация по территориям на сцене](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/filtering#via-geofilters).
-   Добавлена возможность открывать бессрочный доступ на просмотр дашборда по ссылке, а также открывать доступ незарегистрированным пользователям: см. инструкцию [Поделиться дашбордом](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/manage#publishing-dashboard).
-   Добавлена возможность настраивать список атрибутов данных в тултипе (краткой справке), который появляется при наведении курсора на элемент на карте. Вы можете [настроить тултип для всех слоёв, созданных из набора данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview#configuring-tooltip) или для отдельного слоя: см. инструкции [Точка](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/point), [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/buildings), [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line) и [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon).

## Ноябрь 2024 г.

-   Добавлены форматы даты и времени для [загрузки и работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload#dates-and-time) с собственными геоданными.

## Октябрь 2024 г.

-   Добавлены наборы данных [Жилая недвижимость](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/residential) и [Коммерческая недвижимость](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/commercial).
-   Добавлена возможность [создавать дашборды](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/dashboards/create) вместо групп слоёв.
-   Теперь вы можете [управлять слоями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage) только в рамках дашборда.
-   Добавлена возможность создавать [виджеты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/widgets/overview) на дашбордах с различными типами диаграмм для визуализации выборок данных.
-   Обновлена структура основных вкладок в меню слева: удалена вкладка **Слои** и добавлена вкладка **Дашборды**.
-   Теперь вы можете [изменять выборку данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/modify) и [добавлять точки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#adding-points) на вкладке **Дашборды**.

## Сентябрь 2024 г.

-   Добавлен набор данных [Пешеходный трафик](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/pedestrians).
-   Добавлена возможность до создания слоя [просматривать данные в виде их реальных геометрий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview#getting-started): линий и полигонов для загруженных данных, а также линий для системного набора данных **Пешеходный трафик**.
-   Добавлена возможность [создавать фильтры по территориям](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload#create-territory-filter) из загруженных данных.

## Август 2024 г.

-   Добавлены форматы `.kml`, `.kmz` и `.shp` для [загрузки и работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) с собственными геоданными.
-   Добавлена возможность [отправлять данные в Про по API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/api-upload/dynamic-upload).
-   Добавлен тип загружаемых данных **Дата**. См. обновлённые типы атрибутов и фильтров в [инструкции по загрузке данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload).

## Июнь 2024 г.

-   Добавлена возможность [подключать карты из внешних источников](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/external) в формате TMS.
-   Добавлены встроенные карты из внешних источников со спутниковыми снимками. См. раздел [Управление стилем карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/management).
-   Добавлен набор данных [Автомобильный трафик](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/cars).

## Май 2024 г.

-   Обновлён процесс [подключения карт из внешних источников](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/external): теперь вы можете подключать подложки от Mapbox и выбирать слои карт для отображения.
-   Добавлена возможность измерять расстояния на карте при помощи [встроенной линейки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/ruler).

## Апрель 2024 г.

-   Обновлена структура основных вкладок: теперь вкладки **Главная**, **Слои** и **Данные** доступны из меню слева.
-   Добавлен фильтр для набора данных [Здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/buildings#filters): общая площадь здания по всем этажам.

## Март 2024 г.

-   Добавлена возможность [подключать карты из внешних источников](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/external).
-   Добавлено описание алгоритма, по которому 2ГИС Про вычисляет [количество жилого населения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/population#data-collection).

## Февраль 2024 г.

-   Добавлена возможность [изменять стиль карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/styles/management). На данный момент доступны четыре темы: **Дневная**, **Ночная**, **Приглушённые цвета** и **Оттенки серого**.
-   Добавлены наборы данных: [Терминалы и банкоматы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/terminals) и [Городская среда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/urban).
-   Добавлен набор данных [Парковки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/built-in/parkings).

## Декабрь 2023 г.

-   Добавлена возможность [построения зон пешей и транспортной доступности](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/proximity) — областей в виде полигонов для нескольких объектов одновременно.
-   Добавлена возможность [агрегировать данные](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/geospatial/aggregation) для зон доступности и слоёв со способом визуализации Полигон.

## Ноябрь 2023 г.

-   Добавлена [библиотека данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets), которая позволяет удобным образом просматривать и группировать наборы данных, а также управлять ими.
-   Добавлена возможность [добавлять точки в загруженные данные вручную](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/datasets#adding-points).
-   Убран тип атрибута `ID` из формы заполнения атрибутов при загрузке данных.

## Август 2023 г.

-   Добавлена возможность [изменять выборку данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/manage/modify).

## Июль 2023 г.

-   Добавлена возможность [поделиться группой слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage).
-   Добавлена возможность [дублировать группу слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage) или [отдельный слой](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage).
-   Добавлены способы визуализации [Линия](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/line) и [Полигон](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/polygon).

## Июнь 2023 г.

-   Добавлены форматы `.shp.zip`, `.geojson` и `.geojson.gz` для [загрузки и работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) с собственными геоданными.

## Май 2023 г.

-   Добавлена возможность [загружать и работать](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/files-upload) с собственными геоданными.

## Апрель 2023 г.

-   Первая версия 2ГИС Про с полной поддержкой следующих возможностей:
    
    -   [Категории данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview).
    -   [Управление слоями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/dashboards/layers/manage).
    -   [Визуализация данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/overview).
    -   [Сценарии аналитики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/presets/overview).
-   Добавлены способы визуализации [Кластер](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/cluster) и [H3](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/visualization/h3).
