# Примеры

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/markers/examples

## Поиск компаний

### Поиск по текстовому параметру

```http
https://catalog.api.2gis.com/3.0/markers?q=Москва кафе&type=branch&key=YOUR_KEY
```

Для более точного поиска без геоограничения в тексте запроса следует указывать город (посёлок, район, область), где выполняется поиск.

* * *

### Поиск в радиусе

```http
https://catalog.api.2gis.com/3.0/markers?q=кафе&type=branch&point=37.416469%2C55.619325&radius=1000&key=YOUR_KEY
```

* * *

### Поиск в радиусе с сортировкой по удалённости

```http
https://catalog.api.2gis.com/3.0/markers?q=кафе&point=37.545423%2C55.740693&radius=1000&location=37.545423%2C55.740693&sort=distance&key=YOUR_KEY
```

* * *

### Поиск с указанием точки поиска

```http
https://catalog.api.2gis.com/3.0/markers?q=кафе&location=37.545423%2C55.740693&key=YOUR_KEY
```

Первыми будут выведены наиболее близкие к точке объекты. Город в тексте запроса можно не указывать.

* * *

### Поиск в прямоугольной области

```http
https://catalog.api.2gis.com/3.0/markers?q=кафе&&point1=37.602631%2C55.764592&point2=37.648702%2C55.743089&key=YOUR_KEY
```

* * *

### Поиск в произвольной области

```http
https://catalog.api.2gis.com/3.0/markers?q=кафе&polygon=POLYGON((37.5930 55.7667,37.6494 55.7667,37.6494 55.7405,37.5930 55.7405,37.5930 55.7667))&key=YOUR_KEY
```

Область поиска задается в формате [WKT](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry).

* * *

### Поиск в определённом городе

1.  Определите ID города, в котором выполняется поиск, одним из способов:
    
    -   Поиск города по точке:
        
        ```http
        https://catalog.api.2gis.com/3.0/markers?lon=37.62143&lat=55.752966&type=adm_div.city&key=YOUR_KEY
        ```
        
    -   Поиск города по названию:
        
        ```http
        https://catalog.api.2gis.com/3.0/markers?q=Москва&key=YOUR_KEY
        ```
        
2.  В ответе найдите объект с подтипом `adm_div.city`, скопируйте его идентификатор (значение из поля `id`) и передайте в поле `city_id`:
    
    ```http
    https://catalog.api.2gis.com/3.0/markers?q=кафе&city_id=4504222397630173&key=YOUR_KEY
    ```
    

* * *

### Поиск в определённом городе с сортировкой по рейтингу

```http
https://catalog.api.2gis.com/3.0/markers?q=красота&city_id=4504222397630173&sort=rating&key=YOUR_KEY
```

* * *

### Поиск рядом со станцией метро

Вы можете выполнить поиск двумя способами:

-   Поиск с названием станции в запросе:
    
    ```http
    https://catalog.api.2gis.com/3.0/markers?q=метро косино красота&city_id=4504222397630173&key=YOUR_KEY
    ```
    
-   Поиск с фильтром по станции метро:
    
    1.  Определите ID метро:
        
        ```http
        https://catalog.api.2gis.com/3.0/markers?type=station.metro&q=косино&location=37.617135%2C55.757705&key=YOUR_KEY
        ```
        
    2.  Скопируйте значение из поля `id` (часть до знака «\_») и передайте в поле `subway`:
        
        ```http
        https://catalog.api.2gis.com/3.0/markers?q=красота&subway=70030076180130124&location=37.617135%2C55.757705&key=YOUR_KEY
        ```
        

* * *

### Поиск в здании

1.  Определите ID здания:
    
    ```http
    https://catalog.api.2gis.com/3.0/markers?q=Москва Доватора, 6/6 к8&type=building&key=YOUR_KEY
    ```
    
2.  Скопируйте значение из поля `id` (часть до знака «\_») и передайте в поле `building_id`, а также укажите тип поиска `search_type=indoor`:
    
    ```http
    https://catalog.api.2gis.com/3.0/markers?q=пункт выдачи&search_type=indoor&building_id=4504235282582289&key=YOUR_KEY
    ```
    

* * *

### Поиск с фильтрацией по времени работы и по наличию сайта

```http
https://catalog.api.2gis.com/3.0/markers?q=красота&city_id=4504222397630173&work_time=thu,09:00&has_site=true&key=YOUR_KEY
```

* * *

### Поиск с фильтрацией по дополнительным атрибутам

```http
https://catalog.api.2gis.com/3.0/markers?q=поесть&city_id=4504222397630173&attr[food_service_business_lunch]=true&attr[food_service_capacity]=10,30&key=YOUR_KEY
```

* * *

## Поиск мест

### Поиск парковок в радиусе

```http
https://catalog.api.2gis.com/3.0/markers?q=парковки&type=parking&point=37.592004%2C55.737264&radius=1000&key=YOUR_KEY
```

* * *

### Поиск здания

```http
https://catalog.api.2gis.com/3.0/markers?q=Москва Доватора, 9&key=YOUR_KEY
```

* * *

### Поиск остановки

Поиск станции метро в Москве:

```http
https://catalog.api.2gis.com/3.0/markers?q=Арбатская&type=station&city_id=4504222397630173&key=YOUR_KEY
```

Поиск автобусной остановки в Москве:

```http
https://catalog.api.2gis.com/3.0/markers?q=Красная площадь&type=station&city_id=4504222397630173&key=YOUR_KEY
```
