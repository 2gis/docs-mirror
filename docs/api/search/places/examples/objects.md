# Поиск объектов

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/objects

Вы можете искать объекты (организации, здания, достопримечательности, остановки транспорта, парковки и т. д.):

-   [по текстовому запросу](#text),
-   [по типу объекта](#type),
-   [по ID объекта](#id),
-   [по ID категории](#rubric-id),
-   [по ID организации](#org-id),
-   [по ID бренда](#brand-id).

Для поиска организаций по стандартным параметрам (названию, адресу, категориям и другим) укажите параметр `type=branch` в запросе к endpoint-у [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items). Также вы можете использовать endpoint-ы для поиска организаций по уникальным атрибутам. Доступ к ним (кроме `/3.0/items/byservicing`) предоставляется по запросу и за дополнительную плату. Чтобы приобрести доступ, свяжитесь с [отделом продаж 2ГИС](https://dev.2gis.ru/api#form):

-   [/3.0/items/byservicing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byservicing) — поиск организаций, обслуживающих здание, [по ID здания](#byservicing);
-   [/3.0/items/bysite](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/bysite) — поиск организаций [по сайту](#bysite);
-   [/3.0/items/byphone](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byphone) — поиск организаций [по номеру телефона](#byphone);
-   [/3.0/items/byitin](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byitin) — поиск организаций [по ИНН](#byitin);
-   [/3.0/items/bytradelicense](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/bytradelicense) — поиск организаций [по торговой лицензии](#bytradelicense);
-   [/3.0/items/byfias](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byfias) — поиск организаций [по коду ФИАС](#byfias).

## По текстовому запросу

Вы можете указать в параметре `q` текстовый запрос для поиска: объект, который нужно найти, например «метро», «кафе», «аптека» и другие. Можно уточнить запрос, указав:

-   определённое место (`Большой театр`) или название организации (`кафе «Шоколадница»`);
-   категорию (`магазины музыкальных инструментов`);
-   критерий (`рестораны с итальянской кухней`);
-   другие параметры.

В параметре `q` можно одновременно указать и объект, и геоограничение, например `кафе в Тверском районе Москвы`. В запросе можно указать только один параметр `q`. Если вы не укажете геоограничение в параметре `q`, для повышения точности поиска передайте его другими способами, например, с помощью параметров `location`, `city_id`, `region_id` и других. Полный список см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).

Чтобы найти объект, отправьте GET-запрос к [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items) со следующими параметрами:

-   `q` — текстовый запрос, например «новая третьяковка».
-   `city_id` — ID города, например `city_id=4504222397630173` для Москвы. Подробнее о получении ID см. в разделе [ID города](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/obtaining#city-id). Вы можете указать геоограничение другим способом: подробнее см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items?q=новая третьяковка&city_id=4504222397630173&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "meta": {
>         "api_version": "3.0.20949",
>         "code": 200,
>         "issue_date": "20260716"
>     },
>     "result": {
>         "items": [
>             {
>                 "address_name": "улица Крымский Вал, 10",
>                 "building_name": "Государственная Третьяковская галерея",
>                 "full_name": "Москва, Государственная Третьяковская галерея",
>                 "id": "4504127908465347",
>                 "name": "Новая Третьяковка",
>                 "purpose_name": "Музей",
>                 "type": "branch"
>             },
>             {
>                 "address_name": "1-й Голутвинский переулок, 16 ст1",
>                 "id": "70000001110841368",
>                 "name": "Новая Третьяковка",
>                 "type": "branch"
>             },
>             {
>                 "address_name": "переулок Васнецова, 13 ст1",
>                 "id": "70000001115180780",
>                 "name": "Новая Третьяковка",
>                 "type": "branch"
>             }
>         ],
>         "total": 3
>     }
> }
> ```

## По типу объекта

С помощью параметра `type` вы можете искать объекты определённого типа: организации, здания, улицы, парковки, остановки, станции метро, достопримечательности и другие.

Параметр `type` можно указать для endpoint-ов:

-   [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items),
-   [/3.0/items/byfias](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byfias).

Полный список типов объектов см. в справочнике API.

Чтобы найти объекты определённого типа, отправьте GET-запрос к [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items) со следующими параметрами:

-   `q` — [текстовый запрос](#text), например «метро».
-   `point` — координаты центра точки поиска в формате `долгота,широта`, например `point=37.630866,55.752256`.
-   `radius` — радиус поиска в метрах, например `radius=1000`. Вы можете указать геоограничение другим способом: подробнее см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).
-   `type` — тип объекта, например `type=station.metro` для поиска станций метро.

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items?q=метро&point=37.630866,55.752256&radius=1000&type=station.metro&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "meta": {
>         "api_version": "3.0.20926",
>         "code": 200,
>         "issue_date": "20260702"
>     },
>     "result": {
>         "items": [
>             {
>                 "color": "#EA6A00",
>                 "full_name": "Москва, Китай-город",
>                 "id": "4504385606385733",
>                 "name": "Китай-город",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#E94282",
>                 "full_name": "Москва, Курская",
>                 "id": "4504385606390385",
>                 "name": "Курская",
>                 "route_type": "mcd",
>                 "subtype": "railway",
>                 "type": "station"
>             },
>             {
>                 "color": "#E90101",
>                 "full_name": "Москва, Чистые пруды",
>                 "id": "4504385606385678",
>                 "name": "Чистые пруды",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#3EA332",
>                 "full_name": "Москва, Павелецкая",
>                 "id": "4504385606385806",
>                 "name": "Павелецкая",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#E90101",
>                 "full_name": "Москва, Охотный Ряд",
>                 "id": "4504385606385704",
>                 "name": "Охотный Ряд",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#0064AF",
>                 "full_name": "Москва, Арбатская",
>                 "id": "4504385606391042",
>                 "name": "Арбатская",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#912900",
>                 "full_name": "Москва, Таганская",
>                 "id": "4504385606391048",
>                 "name": "Таганская",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#3EA332",
>                 "full_name": "Москва, Новокузнецкая",
>                 "id": "4504385606385767",
>                 "name": "Новокузнецкая",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#758190",
>                 "full_name": "Москва, Цветной бульвар",
>                 "id": "4504385606385980",
>                 "name": "Цветной бульвар",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             },
>             {
>                 "color": "#E90101",
>                 "full_name": "Москва, Лубянка",
>                 "id": "4504385606388242",
>                 "name": "Лубянка",
>                 "route_type": "metro",
>                 "subtype": "metro",
>                 "type": "station"
>             }
>         ],
>         "total": 38
>     }
> }
> ```

## По ID объекта

Вы можете искать объекты по их уникальному идентификатору (ID).

Чтобы найти объект по его ID, отправьте GET-запрос к [/3.0/items/byid](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byid) с параметром `id` — ID объекта, например `id=70000001080081802`. Подробнее о получении ID см. в инструкции [Получение ID объектов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/obtaining).

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/byid?id=70000001080081802&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "meta": {
>         "api_version": "3.0.20949",
>         "code": 200,
>         "issue_date": "20260703"
>     },
>     "result": {
>         "items": [
>             {
>                 "address_name": "Театральная площадь, 2",
>                 "id": "70000001080081802",
>                 "name": "Большой театр России, касса",
>                 "type": "branch"
>             }
>         ],
>         "total": 1
>     }
> }
> ```

## По ID категории

С помощью параметра `rubric_id` вы можете получить список организаций определённой категории, например, только кафе или только продуктовые магазины.

Чтобы отфильтровать результаты поиска по ID категории организации, отправьте GET-запрос к [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items) со следующими параметрами:

-   `q` — [текстовый запрос](#text), например «кофе».
-   `location` — [координаты точки поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction#location) в формате `долгота,широта`, например `location=37.630866,55.752256`. Вы можете указать геоограничение другим способом: подробнее см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).
-   `rubric_id` — ID категории, например `rubric_id=161` для получения организаций в категории «кафе». Подробнее о получении ID см. в разделе [ID категории](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/obtaining#rubric-id).

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items?q=кофе&location=37.630866,55.752256&rubric_id=161&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>    "meta": {
>       "api_version": "3.0.20926",
>       "code": 200,
>       "issue_date": "20260630"
>    },
>    "result": {
>       "items": [
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Большой Спасоглинищевский переулок, 9/1 ст16",
>                "id": "70000001026155685",
>                "name": "Шоколадница, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "-1 этаж",
>                "address_name": "площадь Революции, 2/3",
>                "id": "70000001027072965",
>                "name": "Шоколадница, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "3 этаж",
>                "address_name": "Театральный проезд, 5 ст1",
>                "id": "70000001030845543",
>                "name": "Шоколадница, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "вход со стороны бульвара Чистопрудный",
>                "address_name": "улица Макаренко, 2/21 ст3",
>                "id": "70000001094793829",
>                "name": "Рябчик, кафе",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Мясницкая улица, 13 ст24",
>                "id": "70000001059803455",
>                "name": "YourCoffeePlace, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1, мансардный этаж",
>                "address_name": "улица Кузнецкий Мост, 11 ст1",
>                "id": "4504128908695546",
>                "name": "Шоколадница, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Серебрянический переулок, 6",
>                "id": "70000001087559992",
>                "name": "Флокс, кафе",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Чистопрудный бульвар, 1а",
>                "id": "4504128908438896",
>                "name": "Шоколадница, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "-3 этаж; нижний уровень",
>                "address_name": "Манежная площадь, 1 ст2",
>                "id": "4504127908369683",
>                "name": "Кофе хауз, кофейня",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Калашный переулок, 4",
>                "id": "70000001105238772",
>                "name": "Зацепи кофе, кофейня",
>                "type": "branch"
>             }
>       ],
>       "total": 100
>    }
> }
> ```

## По ID организации

С помощью параметра `org_id` вы можете получить список всех филиалов одной организации, например, только филиалы Почты России. ID организации различаются в зависимости от региона.

Чтобы отфильтровать результаты поиска по ID организации, отправьте GET-запрос к [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items) со следующими параметрами:

-   `org_id` — ID организации, например `org_id=70000001087490185`. Подробнее о получении ID см. в разделе [ID организации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/obtaining#org-id).
-   `location` — [координаты точки поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction#location) в формате `долгота,широта`, например `location=37.630866,55.752256`. Вы можете указать геоограничение другим способом: подробнее см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items?org_id=70000001087490185&location=37.630866,55.752256&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>    "meta": {
>       "api_version": "3.0.20926",
>       "code": 200,
>       "issue_date": "20260630"
>    },
>    "result": {
>       "items": [
>             {
>                "address_comment": "1 этаж; получение посылок со двора",
>                "address_name": "Никольская улица, 7-9 ст4",
>                "id": "4504127910758626",
>                "name": "Почта России, Отделение №109012",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Кадашёвская набережная, 36 ст1",
>                "id": "4504127908559993",
>                "name": "Почта России, отделение №115035",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Котельническая набережная, 1/15 к В",
>                "id": "4504127908550456",
>                "name": "Почта России, отделение №109240",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Мясницкая улица, 26а ст1",
>                "id": "4504127908535215",
>                "name": "Почта России, отделение №101000",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Варсонофьевский переулок, 4 ст1",
>                "id": "4504127908535893",
>                "name": "Почта России, отделение №107031",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Мясницкая улица, 26а ст1",
>                "id": "70000001077144940",
>                "name": "Почта России, отдел доставки",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Озерковский переулок, 13/19 ст1",
>                "id": "4504127908560137",
>                "name": "Почта России, отделение №115184",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "улица Большая Полянка, 3/9",
>                "id": "4504127908575819",
>                "name": "Почта России, отделение №119180",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "Тверская улица, 9 ст5",
>                "id": "4504127908593866",
>                "name": "Почта России, отделение №125009",
>                "type": "branch"
>             },
>             {
>                "address_comment": "1 этаж",
>                "address_name": "улица Большая Ордынка, 34-38",
>                "id": "4504127908575710",
>                "name": "Почта России, отделение №119017",
>                "type": "branch"
>             }
>       ],
>       "total": 104
>    }
> }
> ```

## По ID бренда

С помощью параметра `brand_id` вы можете получить список всех филиалов одной организации, принадлежащих к определённому бренду, например, филиалы сети кинотеатров.

Чтобы отфильтровать результаты поиска по ID бренда организации, отправьте GET-запрос к [/3.0/items](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items) со следующими параметрами:

-   `brand_id` — ID бренда, например `brand_id=70000001103777439`. Подробнее о получении ID см. в разделе [ID бренда](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/obtaining#brand-id).
-   `location` — [координаты точки поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction#location) в формате `долгота,широта`, например `location=37.630866,55.752256`. Вы можете указать геоограничение другим способом: подробнее см. в инструкции [Геоограничение поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/georestriction).

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items?brand_id=70000001103777439&location=37.630866,55.752256&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>    "meta": {
>       "api_version": "3.0.20949",
>       "code": 200,
>       "issue_date": "20260716"
>    },
>    "result": {
>       "items": [
>             {
>                "address_name": "улица Новый Арбат, 24",
>                "building_name": "Октябрь, кинотеатр",
>                "full_name": "Москва, Октябрь, кинотеатр",
>                "id": "4504127908582010",
>                "name": "Каро 11 Октябрь, кинотеатр",
>                "purpose_name": "Культурно-развлекательный комплекс",
>                "type": "branch"
>             },
>             {
>                "address_comment": "4 этаж",
>                "address_name": "улица Земляной Вал, 33",
>                "id": "70000001007350119",
>                "name": "Каро 7, кинотеатр",
>                "type": "branch"
>             },
>             {
>                "address_comment": "4 этаж",
>                "address_name": "Ходынский бульвар, 4",
>                "id": "70000001006919822",
>                "name": "Каро Sky 17, кинотеатр",
>                "type": "branch"
>             },
>             {
>                "address_comment": "3 этаж",
>                "address_name": "улица Юных Ленинцев, 52",
>                "id": "70000001059093722",
>                "name": "Каро 4 Высота, кинотеатр",
>                "type": "branch"
>             },
>             {
>                "address_comment": "4 этаж",
>                "address_name": "Сиреневый бульвар, 31",
>                "id": "70000001059093655",
>                "name": "Каро 10 София, кинотеатр",
>                "type": "branch"
>             },
>             {
>                "address_comment": "4 этаж",
>                "address_name": "Зелёный проспект, 81",
>                "id": "4504127908988906",
>                "name": "Каро, кинотеатр",
>                "type": "branch"
>             },
>             {
>                "address_comment": "6 этаж",
>                "address_name": "Щукинская улица, 42",
>                "id": "4504127908988914",
>                "name": "Каро 6, кинотеатр",
>                "type": "branch"
>             }
>       ],
>       "total": 7
>    }
> }
> ```

## Поиск организаций

### По ID здания

Вы можете получить список организаций, обслуживающих здание:

-   Городских обслуживающих организаций: почта, поликлиника, ЖКХ.
-   Интернет-провайдеров.

Чтобы получить список организаций, обслуживающих здание, отправьте GET-запрос к [/3.0/items/byservicing](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byservicing) со следующими параметрами:

-   `building_id` — ID здания, например `building_id=4504235282736775`. Подробнее о получении ID см. в разделе [ID здания](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/obtaining#building-id).
-   `servicing_group` — тип обслуживающей организации, например `servicing_group=internet` для поиска интернет-провайдеров. Полный список типов обслуживающих организаций см. в [Справочнике API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byservicing).

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/byservicing?building_id=4504235282736775&servicing_group=internet&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>     "meta": {
>         "api_version": "3.0.21070",
>         "code": 200,
>         "issue_date": "20260730"
>     },
>     "result": {
>         "items": [
>             {
>                 "address_name": "Кудринская площадь, 1",
>                 "full_name": "Москва, МТС",
>                 "id": "70000001062946245",
>                 "locale": "ru_RU",
>                 "name": "МТС",
>                 "name_ex": {
>                     "primary": "МТС"
>                 },
>                 "org": {
>                     "branch_count": 1872,
>                     "id": "4504233727207446",
>                     "name": "МТС"
>                 },
>                 "point": {
>                     "lat": 55.758325,
>                     "lon": 37.582394
>                 },
>                 "rubrics": [
>                     {
>                         "id": "164",
>                         "kind": "primary",
>                         "name": "Интернет-провайдер"
>                     }
>                 ],
>                 "type": "branch"
>             },
>             {
>                 "address_name": "Кудринская площадь, 1",
>                 "full_name": "Москва, Первые сети",
>                 "id": "70000001072640517",
>                 "locale": "ru_RU",
>                 "name": "Первые сети",
>                 "name_ex": {
>                     "primary": "Первые сети"
>                 },
>                 "org": {
>                     "branch_count": 1,
>                     "id": "4504233727209134",
>                     "name": "Первые сети"
>                 },
>                 "point": {
>                     "lat": 55.758325,
>                     "lon": 37.582394
>                 },
>                 "rubrics": [
>                     {
>                         "id": "164",
>                         "kind": "primary",
>                         "name": "Интернет-провайдер"
>                     }
>                 ],
>                 "type": "branch"
>             },
>             {
>                 "address_name": "Кудринская площадь, 1",
>                 "full_name": "Москва, Гиганет Телеком",
>                 "id": "70000001053388243",
>                 "locale": "ru_RU",
>                 "name": "Гиганет Телеком",
>                 "name_ex": {
>                     "primary": "Гиганет Телеком"
>                 },
>                 "org": {
>                     "branch_count": 1,
>                     "id": "4504233727201837",
>                     "name": "Гиганет Телеком"
>                 },
>                 "point": {
>                     "lat": 55.758325,
>                     "lon": 37.582394
>                 },
>                 "rubrics": [
>                     {
>                         "id": "164",
>                         "kind": "primary",
>                         "name": "Интернет-провайдер"
>                     }
>                 ],
>                 "type": "branch"
>             },
>             {
>                 "address_name": "Кудринская площадь, 1",
>                 "full_name": "Москва, Билайн",
>                 "id": "4504136498294633",
>                 "locale": "ru_RU",
>                 "name": "Билайн",
>                 "name_ex": {
>                     "primary": "Билайн"
>                 },
>                 "org": {
>                     "branch_count": 543,
>                     "id": "4504233727198765",
>                     "name": "Билайн"
>                 },
>                 "point": {
>                     "lat": 55.758325,
>                     "lon": 37.582394
>                 },
>                 "rubrics": [
>                     {
>                         "id": "164",
>                         "kind": "primary",
>                         "name": "Интернет-провайдер"
>                     }
>                 ],
>                 "type": "branch"
>             }
>         ],
>         "total": 4
>     }
> }
> ```

### По сайту

Чтобы найти организацию по адресу сайта, отправьте GET-запрос к [/3.0/items/bysite](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/bysite) с параметром `site` — адрес сайта организации, например `site=2gis.ru`. Протокол `http(s)://` и поддомен `www.` можно не указывать.

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/bysite?site=2gis.ru&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>   "meta": {
>     "api_version": "3.0",
>     "code": 200,
>     "issue_date": "20260703"
>   },
>   "result": {
>     "total": 1,
>     "items": [
>       {
>         "id": "70000001019528326",
>         "type": "branch",
>         "name_ex": {
>           "primary": "2ГИС",
>           "extension": "картографическая компания"
>         },
>         "org": {
>           "id": "70000001019528320",
>           "name": "2ГИС",
>           "branch_count": 42
>         },
>         "locale": "ru_RU",
>         "rubrics": [
>           {
>             "id": "4503",
>             "name": "Информационные технологии",
>             "kind": "primary"
>           },
>           {
>             "id": "4510",
>             "name": "Картография",
>             "kind": "additional"
>           }
>         ],
>         "address_name": "Карла Маркса, 7",
>         "full_address_name": "Новосибирск, Карла Маркса, 7",
>         "point": {
>           "lon": 82.920430,
>           "lat": 55.028784
>         }
>       }
>     ]
>   }
> }
> ```

> [!TIP]
>
> **Получение сайта организации**
>
> С помощью параметра `fields=contact_groups` вы можете получить контакты организации в ответе. Подробнее см. в инструкции [Дополнительная информация об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional).

### По номеру телефона

Чтобы найти организацию по номеру телефона, отправьте GET-запрос к [/3.0/items/byphone](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byphone) с параметром `phone` — номер телефона организации, например `phone=+74951234567`.

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/byphone?phone=+74951234567&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>   "meta": {
>     "api_version": "3.0",
>     "code": 200,
>     "issue_date": "20260703"
>   },
>   "result": {
>     "total": 2,
>     "items": [
>       {
>         "id": "70000001062498741",
>         "type": "branch",
>         "name_ex": {
>           "primary": "Альфа-Банк",
>           "extension": "банкомат"
>         },
>         "org": {
>           "id": "70000001062498740",
>           "name": "Альфа-Банк",
>           "branch_count": 1523
>         },
>         "locale": "ru_RU",
>         "rubrics": [
>           {
>             "id": "2780",
>             "name": "Банки",
>             "kind": "primary"
>           },
>           {
>             "id": "2784",
>             "name": "Банкоматы",
>             "kind": "additional"
>           }
>         ],
>         "address_name": "Тверская, 12",
>         "full_address_name": "Москва, Тверская, 12",
>         "point": {
>           "lon": 37.604152,
>           "lat": 55.764013
>         }
>       },
>       ...
>     ]
>   }
> }
> ```

> [!TIP]
>
> **Получение номера телефона организации**
>
> С помощью параметра `fields=contact_groups` вы можете получить контакты организации в ответе. Подробнее см. в инструкции [Дополнительная информация об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional).

### По ИНН

Чтобы найти организацию по индивидуальному налоговому номеру (ИНН), отправьте GET-запрос к [/3.0/items/byitin](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byitin) с параметром `itin` — ИНН организации, например `itin=123456789100`.

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/byitin?itin=123456789100&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>   "meta": {
>     "api_version": "3.0",
>     "code": 200,
>     "issue_date": "20260703"
>   },
>   "result": {
>     "total": 1,
>     "items": [
>       {
>         "id": "70000001041253891",
>         "type": "branch",
>         "name_ex": {
>           "primary": "Ромашка",
>           "extension": "продуктовый магазин",
>           "legal_name": "ООО Ромашка"
>         },
>         "org": {
>           "id": "70000001019528320",
>           "name": "Ромашка",
>           "branch_count": 5
>         },
>         "locale": "ru_RU",
>         "rubrics": [
>           {
>             "id": "2436",
>             "name": "Продуктовые магазины",
>             "kind": "primary"
>           }
>         ],
>         "address_name": "Арбат, 36/2с1",
>         "full_address_name": "Москва, Арбат, 36/2с1",
>         "point": {
>           "lon": 37.589531,
>           "lat": 55.749204
>         },
>         "itin": "123456789100"
>       }
>     ]
>   }
> }
> ```

> [!TIP]
>
> **Получение ИНН организации**
>
> С помощью параметра `fields=items.itin` вы можете получить ИНН организации в ответе. Подробнее см. в инструкции [Дополнительная информация об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional).

### По торговой лицензии

Чтобы найти организацию по номеру торговой лицензии, отправьте GET-запрос к [/3.0/items/bytradelicense](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/bytradelicense) с параметром `trade_license` — номер торговой лицензии организации, например `trade_license=CN-1234567`.

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/bytradelicense?trade_license=CN-1234567&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>   "meta": {
>     "api_version": "3.0",
>     "code": 200,
>     "issue_date": "20260703"
>   },
>   "result": {
>     "total": 1,
>     "items": [
>       {
>         "id": "70000001058764219",
>         "type": "branch",
>         "name_ex": {
>           "primary": "Golden Palm Trading",
>           "extension": "trading company",
>           "legal_name": "Golden Palm Trading LLC"
>         },
>         "org": {
>           "id": "70000001058764200",
>           "name": "Golden Palm Trading",
>           "branch_count": 3
>         },
>         "locale": "en_AE",
>         "rubrics": [
>           {
>             "id": "5120",
>             "name": "Trading companies",
>             "kind": "primary"
>           },
>           {
>             "id": "5135",
>             "name": "Import and export",
>             "kind": "additional"
>           }
>         ],
>         "trade_license": {
>           "license": "CN-1234567",
>           "type": "Commercial",
>           "type_description": "Active",
>           "legal_form": "Limited Liability Company",
>           "director_name": "Ahmed Al Maktoum",
>           "start_date": "2022-03-15",
>           "end_date": "2027-03-14"
>         },
>         "address_name": "Sheikh Zayed Road, 45",
>         "full_address_name": "Dubai, Sheikh Zayed Road, 45",
>         "point": {
>           "lon": 55.274288,
>           "lat": 25.197197
>         }
>       }
>     ]
>   }
> }
> ```

> [!TIP]
>
> **Получение номера торговой лицензии организации**
>
> С помощью параметра `fields=items.trade_license` вы можете получить номер торговой лицензии организации в ответе. Подробнее см. в инструкции [Дополнительная информация об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional).

### По коду ФИАС

Чтобы найти организацию по коду в Федеральной информационной адресной системе (ФИАС), отправьте GET-запрос к [/3.0/items/byfias](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items/byfias) с параметром `fias_code` — код ФИАС объекта, например `fias_code=a7f3b2c1-4d5e-6f78-9a0b-1c2d3e4f5a6b`.

**Пример запроса:**

```bash
https://catalog.api.2gis.com/3.0/items/byfias?fias_code=a7f3b2c1-4d5e-6f78-9a0b-1c2d3e4f5a6b&key=API_KEY
```

**Пример ответа:**

> [!NOTE]
>
> **response.json**
>
> ```json
> {
>   "meta": {
>     "api_version": "3.0",
>     "code": 200,
>     "issue_date": "20260703"
>   },
>   "result": {
>     "total": 1,
>     "items": [
>       {
>         "id": "141265769342587",
>         "type": "building",
>         "caption": "ул. Тверская, 18к1",
>         "purpose_name": "Офисное здание",
>         "address_name": "Тверская, 18к1",
>         "full_address_name": "Москва, Тверская, 18к1",
>         "building_name": "Бизнес-центр Тверской",
>         "full_name": "Тверская, 18к1",
>         "locale": "ru_RU",
>         "point": {
>           "lon": 37.603856,
>           "lat": 55.763410
>         },
>         "address": {
>           "building_id": "141265769342587",
>           "postcode": "125009",
>           "components": [
>             {
>               "type": "street_number",
>               "street_id": "141265769336100",
>               "street": "Тверская",
>               "number": "18к1",
>               "fias_code": "b4e7c8d2-9f1a-4e3b-8d5c-6a2f7b9e0d1c"
>             }
>           ]
>         },
>         "geometry": {
>           "centroid": "POINT(37.603856 55.763410)"
>         }
>       }
>     ]
>   }
> }
> ```

> [!TIP]
>
> **Получение кода ФИАС организации**
>
> С помощью параметров `fields=items.fias_code` и `fields=items.address.components.fias_code` вы можете получить код ФИАС организации в ответе. Подробнее см. в инструкции [Дополнительная информация об объектах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/examples/additional).
