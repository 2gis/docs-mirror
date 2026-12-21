# Карта

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/operator/map

На вкладке **Карта** мобильного приложения отображается карта со [сменами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/shifts), [геозонами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/geofences), [объектами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/objects) и [агентами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/agents): мобильными сотрудниками, транспортом и т. д.

Вы можете:

-   просматривать информацию о [сменах](#viewing-shift-information), [геозонах](#viewing-geofence-information), [объектах](#viewing-object-information) и [агентах](#viewing-agent-information),
-   [выбирать тему карты](#map-theme).

![Вкладка Карта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-map-744.png)

## Просмотр информации о смене

Чтобы посмотреть информацию о смене, нажмите на её название в верхней части экрана. В карточке смены отображается:

-   Общие данные о смене: название, время начала и окончания, а также время, оставшееся до окончания смены.
    
-   Список агентов, добавленных в смену. Для каждого агента отображается:
    
    -   Идентификатор агента.
        
    -   Статус агента. Статус зависит от наличия данных о местоположении агента, которые обновляются раз в минуту:
        
        -   `Онлайн`: агенты с доступными данными о текущем местоположении. Отображаются на карте в виде цветной иконки. Цвет иконки зависит от [шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates).
        -   `Офлайн`: агенты с недоступными данными о текущем местоположении (например, трекер или мобильное приложение отключены или не передают информацию о местоположении). Отображаются на карте в виде серой иконки.

![Агенты смены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-agents-698.png)

## Просмотр информации о геозонах

1.  Чтобы выбрать геослои (группы геозон), которые отображаются на карте, откройте смену, нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) в правом верхнем углу и выберите типы:
    
    ![Выбор слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-layers-769.png)
2.  Чтобы открыть карточку геозоны, нажмите на неё на карте.
    
    В карточке геозоны отображаются:
    
    -   Название геозоны.
    -   **Местоположение**: координаты или адрес геозоны.
    
    ![Данные геозоны](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-geofence-data.png)

## Просмотр информации об объектах

1.  Чтобы выбрать типы объектов, которые отображаются на карте, откройте смену, нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) в правом верхнем углу и выберите типы:
    
    ![Выбор слоёв](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-layers-769.png)
2.  Чтобы открыть карточку объекта, нажмите на его иконку на карте.
    
    В карточке объекта отображаются:
    
    -   Название объекта.
        
    -   **Местоположение**:
        
        -   **Координаты**: координаты объекта.
        -   **Адрес**: адрес объекта.
    -   **Дополнительно**: здесь могут отображаться другие атрибуты, если они были указаны в [шаблоне объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates#creating-object-template). Например, если администратор прикрепил к объекту файлы, вы можете посмотреть их в разделе **Файлы** (может иметь другое название).
        
    
    ![Данные объекта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-object-data-744.png)

## Просмотр информации об агентах

1.  Чтобы выбрать типы агентов, которые отображаются на карте и в списке, откройте смену, нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) в правом верхнем углу и выберите типы:
    
    ![Выбор типов агентов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-agent-types-698.png)
2.  Чтобы открыть карточку агента, нажмите на агента в списке или на его иконку на карте.
    
    В карточке агента отображаются:
    
    -   **Перемещения**: история перемещений агента в течение смены. Вы можете посмотреть маршрут агента на карте.
        
        ![Перемещения агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-movements-698.png)
    -   **Данные агента**:
        
        -   **Основные данные**: данные, которые были указаны при создании или редактировании агента. Зависят от [шаблона агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/monitoring/administrator/managing/templates).
            
        -   **Источник локации**: источники, с помощью которых собираются данные о местоположении агента (мобильное приложение или трекер).
            
            -   **Приложение**: имя пользователя, который использует мобильное приложение и привязан к агенту.
            -   **EGTS-трекер**: название и уникальный идентификатор устройства (трекера).
        
        ![Данные агента](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-agent-data-698.png)

## Выбор темы карты

1.  Нажмите значок ![Слои](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/pro/layers-icon.svg) в правом верхнем углу.
    
2.  Выберите тему:
    
    -   **Авто** (по умолчанию): тема карты будет меняться в зависимости от темы устройства.
    -   **Дневная**.
    -   **Ночная**.

![Выбор темы карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/monitoring/operator-themes-744.png)
