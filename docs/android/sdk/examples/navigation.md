# Навигация

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation

С помощью SDK вы можете работать со следующими сценариями навигации:

-   Запустить навигатор в разных режимах ([свободная навигация](#free-drive-mode), [ведение по маршруту](#turn-by-turn-mode) и [симуляция ведения](#simulation)), в том числе [внутри зданий](#indoor-navigation).
-   Предлагать пользователю [альтернативные маршруты](#alternative-routes) по пути.
-   Получать [динамические данные маршрута](#dynamic-route-data) в ходе навигации.
-   Настраивать [звуковые оповещения](#sound-notifications) в навигаторе.

  

Чтобы создать навигатор, используйте готовые элементы интерфейса и класс [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager). Вы можете получать данные о текущем местоположении устройства одним из способов:

-   Использовать стандартный источник данных и при необходимости включить определение местоположения через [Radar API](#radar-api).
-   Настроить навигатор для работы с [собственным источником геопозиции](#custom-location-source).

Дополнительно вы можете изменить [маркер геопозиции](#custom-location-marker) в навигаторе на пользовательскую 3D-модель.

## Начало работы

Добавьте на экран карту, [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-view) и [DefaultNavigationControls](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.default-navigation-controls).

#### Для версии SDK 14.0.0 и выше

В SDK 14.0.0 карта создаётся программно, поэтому в макете достаточно контейнера для карты и навигационного слоя:

```xml
<FrameLayout
    android:id="@+id/mapContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >
    <ru.dgis.sdk.navigation.NavigationView
        android:id="@+id/navigationView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        >
        <ru.dgis.sdk.navigation.DefaultNavigationControls
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>
    </ru.dgis.sdk.navigation.NavigationView>
</FrameLayout>
```

#### Для версии SDK 13.x

```xml
<ru.dgis.sdk.map.MapView
    android:id="@+id/mapView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >
    <ru.dgis.sdk.navigation.NavigationView
        android:id="@+id/navigationView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        >
        <ru.dgis.sdk.navigation.DefaultNavigationControls
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>
    </ru.dgis.sdk.navigation.NavigationView>
</ru.dgis.sdk.map.MapView>
```

Чтобы у SDK был доступ к данным о текущем местоположении устройства, используйте стандартный источник данных [DefaultLocationSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.default-location-source) или создайте [собственный источник геопозиции](#custom-location-source). Зарегистрируйте источник данных в SDK: вызовите метод [registerPlatformLocationSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.positioning.register-platform-location-source-context-source-) и передайте в него контекст SDK и источник.

Добавьте на карту маркер с текущей геопозицией устройства с помощью источника данных [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object-source) и передайте его в метод карты [addSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.map/add-source).

Создайте объект [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager).

#### Для версии SDK 14.0.0 и выше

```kotlin
private lateinit var mapViewModel: DefaultMapControllerViewModel
private lateinit var mapView: MapView

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    sdkContext = DGis.initialize(applicationContext, apiKeys)

    // Создать и зарегистрировать в SDK источник данных о текущей геопозиции
    locationProvider = DefaultLocationSource(applicationContext)
    registerPlatformLocationSource(sdkContext, locationProvider)

    setContentView(R.layout.activity_navigation)

    // Создать объект NavigationManager
    navigationManager = NavigationManager(sdkContext)

    mapViewModel = DefaultMapControllerViewModel(
        sdkContext,
        MapControllerOptions()
    )
    mapView = MapView(this).also { view ->
        view.setMapControllerViewModel(mapViewModel)
    }
    findViewById<FrameLayout>(R.id.mapContainer).addView(
        mapView,
        0,
        FrameLayout.LayoutParams(
            FrameLayout.LayoutParams.MATCH_PARENT,
            FrameLayout.LayoutParams.MATCH_PARENT
        )
    )

    lifecycleScope.launch {
        val map = mapViewModel.awaitMap()
        navigationManager.mapManager.addMap(map)

        // Добавить маркер с текущей геопозицией на карту
        map.addSource(
            MyLocationMapObjectSource(sdkContext)
        )

        // Запустить навигатор в режиме свободной навигации
        navigationManager.start()
    }

    findViewById<NavigationView>(R.id.navigationView).apply {
        // Привязать созданный объект NavigationManager к NavigationView
        navigationManager = this@NavigationActivity.navigationManager
    }
}

override fun onDestroy() {
    mapViewModel.close()
    super.onDestroy()
}
```

#### Для версии SDK 13.x

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    sdkContext = DGis.initialize(applicationContext, apiKeys)

    // Создать и зарегистрировать в SDK источник данных о текущей геопозиции
    locationProvider = DefaultLocationSource(applicationContext)
    registerPlatformLocationSource(sdkContext, locationProvider)

    setContentView(R.layout.activity_navigation)

    // Создать объект NavigationManager
    navigationManager = NavigationManager(sdkContext)

    findViewById<MapView>(R.id.mapView).apply { mapView ->
        lifecycle.addObserver(mapView)

        mapView.getMapAsync { map ->
            navigationManager.mapManager.addMap(map)

            // Добавить маркер с текущей геопозицией на карту
            map.addSource(
                MyLocationMapObjectSource(sdkContext)
            )
        }
    }

    findViewById<NavigationView>(R.id.navigationView).apply {
        // Привязать созданный объект NavigationManager к NavigationView
        navigationManager = this@NavigationActivity.navigationManager
    }

    // Запустить навигатор в режиме свободной навигации
    navigationManager.start()
}
```

Навигатор может работать в трёх режимах: свободная навигация, ведение по маршруту и симуляция ведения.

Настройки навигатора можно изменить через свойства объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager).

## Использование Radar API

Вместе со стандартным источником данных о местоположении устройства [DefaultLocationSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.default-location-source) вы можете использовать [Radar API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/radar/overview). Radar API вычисляет местоположение устройства по сотовым вышкам и ближайшим точкам доступа Wi-Fi.

Если включено использование Radar API, то постоянно сравнивается точность геопозиции, полученная из GPS и через Radar API. По умолчанию приоритетной является геопозиция, вычисленная с помощью GPS. Геопозиция, вычисленная через Radar API, используется в следующих случаях:

-   Потеря сигнала GPS.
-   Ухудшение точности GPS до значения параметра `minimalAcceptableGpsAccuracyM`, который передаётся при инициализации `DefaultLocationSource`. При этом точность геопозиции из Radar API должна быть выше, чем у GPS.

### Разрешения для приложения

Для правильной работы Radar API приложение должно получить разрешения:

-   [ACCESS\_FINE\_LOCATION](https://developer.android.com/reference/android/Manifest.permission#ACCESS_FINE_LOCATION);
-   [ACCESS\_WIFI\_STATE](https://developer.android.com/reference/android/Manifest.permission#ACCESS_WIFI_STATE);
-   [CHANGE\_WIFI\_STATE](https://developer.android.com/reference/android/Manifest.permission#CHANGE_WIFI_STATE);
-   [NEARBY\_WIFI\_DEVICES](https://developer.android.com/reference/android/Manifest.permission#NEARBY_WIFI_DEVICES) (опционально) — используется для расчёта расстояния до точки доступа Wi-Fi. Разрешение является чувствительным, поэтому приложение запрашивает и получает его самостоятельно. Сервис может работать без этого разрешения, но в некоторых случаях оно увеличивает точность геопозиции.

### Включение Radar API

Чтобы использовать Radar API:

1.  Купите доступ к Radar API и убедитесь, что доступ к нему включён в вашем ключе для работы с SDK. Подробнее о получении ключа для работы с SDK см. в разделе [Начало работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start).
    
2.  Передайте параметр [RadarApiSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.radar.radar-api-settings) при создании [DefaultLocationSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.default-location-source):
    
    ```kotlin
    import ru.dgis.sdk.positioning.DefaultLocationSource
    import ru.dgis.sdk.positioning.radar.RadarApiSettings
    
    val source = DefaultLocationSource(this, RadarApiSettings.ON(apiKey = "your-api-key"))
    ```
    
3.  При создании объекта `RadarApiSettings.ON` вы можете дополнительно настроить поведение работы сервиса. Пример с полным набором параметров:
    
    ```kotlin
    data class ON(
        val apiKey: String,
        val baseUrl: String = "https://radar.api.2gis.com",
        val appId: String? = null,
        val httpClient: RadarApiHttpClient = DefaultHttpClient(),
        val idlePollTimeoutMs: Int = 15_000,
        val activePollTimeoutMs: Int = 1_000,
        val minimalAcceptableGpsAccuracyM: Int = 99,
    ) : RadarApiSettings()
    ```
    
    Здесь:
    
    -   `apiKey` — ключ доступа к Radar API.
    -   `baseUrl` — базовый URL API. По умолчанию используется `https://radar.api.2gis.com`.
    -   `appId` — `appId` приложения, на который распространяются ограничения ключа доступа. По умолчанию используется значение `applicationId` для текущего приложения. Если в ключе используется Wildcard и он не совпадает с текущим `applicationId`, или если выставлены ограничения на другой `appId`, укажите этот `appId`.
    -   `httpClient` — HTTP-клиент для выполнения запросов. По умолчанию используется стандартный [DefaultHttpClient](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.positioning.radar.default-http-client).
    -   `idlePollTimeoutMs` — таймаут между запросами в неактивном состоянии в миллисекундах. Применяется, когда Radar API не является основным источником геопозиции (например, когда точность GPS выше). Для поддержания актуальности данных запросы геопозиции осуществляются не чаще этого периода.
    -   `activePollTimeoutMs` — таймаут между запросами в активном состоянии в миллисекундах. Применяется, когда система решает, что предпочтительнее геопозиция, полученная из Radar API. Сервис переходит в активный режим и отправляет запросы Radar API не чаще этого периода. При этом запросы могут отправляться ещё реже, если не меняются данные, полученные с датчиков устройства (например, устройство находится на месте).
    -   `minimalAcceptableGpsAccuracyM` — минимально допустимая точность GPS в метрах. Если точность GPS выше или равна этому значению, то источник данных GPS считается предпочтительным, даже если точность геопозиции из Radar API выше.

### Отключение Radar API

Чтобы отключить Radar API для вычисления геопозиции, вы можете использовать один из способов:

-   Создайте `DefaultLocationSource`, передав только контекст приложения:
    
    ```kotlin
    val source = DefaultLocationSource(this)
    ```
    
-   Передайте в `DefaultLocationSource` объект `RadarApiSettings.OFF`:
    
    ```kotlin
    val source = DefaultLocationSource(this, RadarApiSettings.OFF)
    ```
    

## Настройки геопозиции

### Изменение источника геопозиции

В качестве источника данных о текущем местоположении вы можете использовать собственный источник геопозиции. Для этого реализуйте интерфейс [LocationSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.positioning.location-source) и зарегистрируйте созданный источник в SDK с помощью метода [registerPlatformLocationSource()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.positioning.register-platform-location-source-context-source-).

```kotlin
// Создать источник данных о текущем местоположении
val customSource = CustomLocationSource()

// Зарегистрировать источник данных в SDK
registerPlatformLocationSource(sdkContext, customSource)
```

Когда для SDK требуется геопозиция, в функцию `activate()` передаётся объект [LocationChangeListener](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.positioning.location-change-listener).

```kotlin
public class CustomLocationSource: LocationSource {
    // Включить источник геопозиции
    override fun activate(listener: LocationChangeListener?) {
    }
    ...
}
```

После этого, чтобы сообщить текущую геопозицию, передайте в `LocationChangeListener` массив объектов [Location](https://developer.android.com/reference/kotlin/android/location/Location) (от более старой геопозиции к более новой) с помощью метода [onLocationChanged()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.positioning.location-change-listener/on-location-changed).

```kotlin
val location = Location(...)
val newLocations = arrayOf(location)
listener.onLocationChanged(newLocations)
```

Чтобы сообщить об изменении доступности источника, используйте метод [onAvailabilityChanged()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.positioning.location-change-listener/on-availability-changed).

Дополнительно вы можете менять логику определения геопозиции в зависимости от требуемой точности и передавать её в метод `setDesiredAccuracy()` в виде объекта [DesiredAccuracy](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.positioning.desired-accuracy).

Когда источник геопозиции больше не требуется, будет вызвана функция `deactivate()`.

```kotlin
public class CustomLocationSource: LocationSource {
    // Включить источник геопозиции
    override fun activate(listener: LocationChangeListener?) {
    }

    // Выключить источник геопозиции
    override fun deactivate() {
    }

    // Изменить требуемый уровень точности
    override fun setDesiredAccuracy(accuracy: DesiredAccuracy?) {
    }
}
```

### Изменение маркера геопозиции

Вы можете заменить стандартный маркер геопозиции в навигаторе на пользовательскую 3D-модель. См. требования к загружаемым моделям в разделе [3D-модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#3d-models).

Установите пользовательский маркер геопозиции одним из способов:

#### Через API

1.  Преобразуйте подготовленную 3D-модель в объект [ModelData](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.model-data) с помощью метода [modelDataFromAsset()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/method#ru.dgis.sdk.map.model-data-from-asset-context-asset-name-):
    
    ```kotlin
    val modelData = modelDataFromAsset(sdkContext, "model.glb")
    ```
    
2.  Получите провайдер источника маркера геопозиции через свойство `myLocationMapObjectSourceProvider` объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager):
    
    ```kotlin
    val sourceProvider = navigationManager.myLocationMapObjectSourceProvider
    ```
    
3.  Получите источник данных маркера геопозиции через свойство `myLocationMapObjectSource` объекта [MyLocationMapObjectSourceProvider](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.my-location-map-object-source-provider):
    
    ```kotlin
    val source = sourceProvider.myLocationMapObjectSource
    ```
    
4.  Получите объект маркера геопозиции через свойство `item` объекта [MyLocationMapObjectSource](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object-source):
    
    ```kotlin
    val myLocationObject = source.item
    ```
    
5.  Установите 3D-модель с помощью метода [setModelData()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.map.my-location-map-object/set-model-data):
    
    ```kotlin
    myLocationObject.setModelData(modelData)
    ```
    

#### В Редакторе стилей

1.  Откройте [Редактор стилей](https://styles.2gis.com/).
    
2.  Откройте стиль или [создайте новый](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/create).
    
3.  Загрузите подготовленную 3D-модель:
    
    1.  В верхнем меню откройте вкладку **Модели** и выберите **Загрузить модели**.
        
        ![Загрузка моделей на вкладке Модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_load_model.png)
    2.  Нажмите **Выбрать файлы** и загрузите один или несколько файлов с моделями.
        
    3.  Дождитесь загрузки файлов и нажмите **ОК**.
        
        ![Модели загружены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_model_loaded.png)
        
        Теперь ваши модели будут доступны для работы в Редакторе стилей.
        
4.  В списке готовых слоёв выберите слой в папке **Dynamic objects**:
    
    -   **Vehicle GPS marker** — стиль маркера геопозиции при навигации. По умолчанию — маркер в виде цветного курсора.
    -   **Vehicle GPS marker degraded** — стиль маркера геопозиции при навигации в условиях низкой точности геопозиции. По умолчанию — маркер в виде серого курсора.
    
      
    ![Слои динамических объектов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_dynamic_object_layers.png)
5.  Перейдите на вкладку **Стиль** и в выпадающем списке **Источник модели** выберите загруженную модель.
    
    ![Выбор источника модели](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/editor_custom_model_source.png)
6.  Если необходимо, повторите шаги 4–5, чтобы установить модели для других слоёв.
    
7.  [Экспортируйте и подключите стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/styles/connect#android-sdk).
    

## Свободная навигация

В этом режиме маршрут следования отсутствует, но навигатор будет информировать о превышениях скорости, дорожных камерах, авариях и ремонтных работах.

Чтобы запустить навигатор в этом режиме, нужно вызвать метод `start()` без параметров.

```kotlin
navigationManager.start()
```

## Ведение по маршруту

В этом режиме на карте будет построен маршрут от текущего местоположения до указанной точки назначения, и пользователь будет получать инструкции по мере движения.

Чтобы запустить навигатор в этом режиме, нужно вызвать метод `start()` и указать объект [RouteBuildOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.route-build-options): координаты точки назначения и настройки маршрута.

```kotlin
val routeBuildOptions = RouteBuildOptions(
    finishPoint = RouteSearchPoint(
        coordinates = GeoPoint(latitude = 55.752425, longitude = 37.613983)
    ),
    routeSearchOptions = CarRouteSearchOptions(
        avoidTollRoads = true,
        avoidUnpavedRoads = false,
        avoidFerry = false,
        routeSearchType = RouteSearchType.JAM
    )
)

navigationManager.start(routeBuildOptions)
```

Дополнительно при вызове метода `start()` можно указать объект [TrafficRoute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-route) — готовый маршрут для навигации (см. детали в разделе [Маршруты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing)). В таком случае навигатор не будет пытаться построить маршрут от текущего местоположения, а начнёт ведение по указанному маршруту.

```kotlin
navigationManager.start(routeBuildOptions, trafficRoute)
```

## Симуляция ведения по маршруту

В этом режиме навигатор не будет отслеживать реальное местоположение устройства, а запустит симулированное движение по указанному маршруту. Режим удобно использовать для отладки.

Чтобы запустить навигатор в режиме симуляции, нужно вызвать метод `startSimulation()`, указав готовый маршрут ([TrafficRoute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.traffic-route)) и его настройки ([RouteBuildOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.route-build-options)).

Скорость движения можно изменить с помощью свойства [SimulationSettings.speed](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.simulation-settings) (метры в секунду).

```kotlin
navigationManager.simulationSettings.speed = 30 / 3.6
navigationManager.startSimulation(routeBuildOptions, trafficRoute)
```

Остановить симуляцию можно с помощью метода `stop()`.

```kotlin
navigationManager.stop()
```

## Навигация внутри зданий

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/first_indoor_ru.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/secoond_indoor_ru.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/third_indoor_ru.png)

SDK предоставляет возможность строить маршруты внутри некоторых зданий, для которых существуют этажные планы. Например, можно проложить маршрут до конкретного магазина в торговом центре, составить сложный маршрут между несколькими точками и т. д.

Этот тип навигации включен в набор стандартной поставки Full SDK, однако имеет ряд ограничений:

-   Может быть активирован только в режиме пешеходной навигации
    
-   Из-за особенностей работы современных систем позиционирования, возможности определения позиции внутри зданий сильно ограничены. Когда система определит, что устройство попало в пределы здания, слежение за геопозицией и её отображение отключится, оставив построенный маршрут и рекомендации по проходу.
    
    Мы работаем над преодолением этих трудностей и надеемся предоставить надежный способ определения местоположения внутри зданий в будущем.
    

### Создание маршрута

Создание маршрута происходит по принципам, описанным в разделе [Ведение по маршруту](#turn-by-turn-mode) с несколькими важными дополнениями. При создании конечной точки маршрута [RouteSearchPoint](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-search-point) обязательно указывать параметры [objectId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis-object-id) и [levelId](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.level-id).

```kotlin
// Создать объект RouteBuildOptions
val routeBuildOptions = RouteBuildOptions(
    finishPoint = RouteSearchPoint(
        coordinates = GeoPoint(latitude = 55.752425, longitude = 37.613983),
        objectId = ..., // можно получить из DgisMapObject
        levelId = ..., // можно получить из DirectoryObject или RenderedObjectInfo
    ),
    // routeSearchOptions должен иметь тип PedestrianRouteSearchOptions
    routeSearchOptions = PedestrianRouteSearchOptions()
)
```

### Отображение маршрута

Если вы используете стандартный набор из [NavigationView](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-view) и [DefaultNavigationControls](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.default-navigation-controls), как рекомендуется в начале раздела [Ведение по маршруту](#turn-by-turn-mode), эта возможность уже доступна и не требует предварительной конфигурации.

Если вы используете собственные UI-элементы, для определения вхождения в режим навигации внутри здания можно пользоваться стандартными возможностями SDK, а именно подпиской на канал [indoorChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.indoor-detector). Этот канал можно получить из [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager/val-indoor-detector).

## Альтернативные маршруты

Во время движения по автомобильному маршруту навигатор периодически ищет другие способы доехать до финишной точки. При поиске альтернативных маршрутов учитываются все заданные параметры маршрута и промежуточные точки (кроме тех, которые пользователь уже посетил). Интервал поиска составляет 1 минуту и не может быть изменён.

Альтернативный маршрут отображается на карте, когда развилка для съезда на него приближается по ходу движения, но при этом у пользователя остается достаточно времени на принятие решения.

Альтернативный маршрут показывается на карте в виде линии с бабликом, на котором показана разница во времени движения: сколько времени сэкономит или потеряет пользователь, если перейдёт на альтернативный маршрут. Для перехода на этот маршрут пользователь может нажать на линию маршрута на экране или просто свернуть на развилке на альтернативный маршрут. Если на развилке пользователь продолжает движение по основному маршруту, альтернативный маршрут исчезает с карты.

Чтобы начать ведение по альтернативному маршруту, используйте [AlternativeRouteSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.alternative-route-selector):

```kotlin
navigationManager.alternativeRouteSelector.selectAlternativeRoute(route)
```

### «Маршрут лучше»

Среди альтернативных маршрутов может быть выделен особый тип «маршрут лучше», если маршрут соответствует следующим критериям:

-   Ожидаемая длительность движения по «маршруту лучше» должна быть существенно меньше, чем по оставшейся части основного маршрута. Разница по умолчанию — 5 минут.
-   «Маршрут лучше» должен существенно отличаться от основного маршрута по геометрии (по дорогам, через которые он проходит). По умолчанию разница в длине отличающихся рёбер маршрута — 500 метров.

Если среди обнаруженных альтернативных маршрутов находится «маршрут лучше», на карте дополнительно отображается отдельный UI-элемент, при нажатии на который пользователь может перейти на движение по «маршруту лучше» или явно отказаться от него. Этот элемент исчезает с экрана через определённое время (по умолчанию 30 секунд), но линия маршрута продолжает отображаться на карте до проезда развилки.

В один и тот же момент времени только один маршрут может быть предложен пользователю как «маршрут лучше». Поиск нового «маршрута лучше» начинается либо после явного отказа пользователя от предыдущего (при нажатии на UI-элемент), либо после проезда развилки с ним.

### Настройки поиска альтернативных маршрутов

Чтобы изменить параметры поиска альтернативных маршрутов, используйте свойство [AlternativeRoutesProviderSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.alternative-routes-provider-settings) объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager).

Например, чтобы отключить поиск альтернативных маршрутов и «маршрута лучше», используйте параметры `alternativeRoutesEnabled` и `betterRouteEnabled` соответственно:

```kotlin
// Отключить поиск альтернативных маршрутов
navigationManager.alternativeRoutesProviderSettings.alternativeRoutesEnabled = false

// Отключить поиск «маршрута лучше»
navigationManager.alternativeRoutesProviderSettings.betterRouteEnabled = false
```

Поиск «маршрута лучше» не может быть включён самостоятельно, если не включён поиск альтернативных маршрутов в целом.

## Динамическая информация о маршруте

В процессе навигации вы можете получать динамическую информацию о маршруте через свойство `uiModel` в [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager) и отображать её в UI навигатора. В классе [Model](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model) представлены следующие параметры:

-   состояние навигатора (`state` и `stateChannel`);
-   текущая геопозиция, с которой работает навигатор (`location` и `locationChannel`);
-   флаг использования текущей геопозиции для навигации (`locationAvailable` и `locationAvailableChannel`);
-   информация о маршруте с манёврами (`route` и `routeChannel`);
-   дорожные события и пробочные данные на маршруте (`dynamicRouteInfo` и `dynamicRouteInfoChannel`);
-   текущая позиция пользователя на маршруте (`routePosition` и `routePositionChannel`);
-   флаг превышения скорости (`exceedingMaxSpeedLimit` и `exceedingMaxSpeedLimitChannel`);
-   флаг нахождения «маршрута лучше» (`betterRoute` и `betterRouteChannel`);
-   время до конца маршрута (`duration`);
-   флаг режима свободной навигации (`isFreeRoam`).

Информация о маршруте в [Model](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model) изменяется динамически относительно текущей позиции пользователя на маршруте. Чтобы получать актуальную позицию, подпишитесь на канал [routePositionChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model/val-route-position-channel) и затем используйте это значение для получения других данных о маршруте. Подробнее о работе с каналами см. в разделе [Потоки значений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/base#data-channels).

Например, получите следующую информацию:

-   Время ([duration](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model/val-duration)) от текущей точки до конца маршрута:
    
    ```kotlin
    // Канал для получения позиции на маршруте
    val positionChannel = navigationManager.uiModel.routePositionChannel
    
    val positionSubscription = positionChannel.connect {
        // Время до конца маршрута в секундах
        val duration = navigationManager.uiModel.duration
        ...
    }
    ```
    
-   Дорожные события и данные о пробках ([dynamicRouteInfo](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model/val-dynamic-route-info)). Данные о дорожных событиях хранятся в контейнере [RoadEventRouteAttribute](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.road-event-route-attribute), откуда элемент можно получить по позиции на маршруте.
    
    Например, чтобы получить следующее ближайшее дорожное событие на маршруте:
    
    ```kotlin
    // Канал для получения позиции на маршруте
    val positionChannel = navigationManager.uiModel.routePositionChannel
    
    val positionSubscription = positionChannel.connect { routePosition ->
        // Получить ближайшее дорожное событие относительно текущей позиции
        val dynamicInfo = navigationManager.uiModel.dynamicRouteInfo
        val nearestEvent = routePosition?.let { dynamicInfo.roadEvents.findNearForward(it) }
        ...
    }
    ```
    
-   Текущее состояние навигатора. Вы можете получать его через подписку на канал [stateChannel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model/val-state-channel) или отдельно ([state](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.model/val-state)):
    
    ```kotlin
    // Получить состояние навигатора вне канала
    val currentState = navigationManager.uiModel.state
    ```
    
    ```kotlin
    // Канал для получения состояния навигатора
    val stateChannel = navigationManager.uiModel.stateChannel
    
    val stateSubscription = stateChannel.connect {
        ...
    }
    ```
    
    Навигатор может находиться в одном из следующих состояний:
    
    -   `DISABLED` — неактивен (начальное состояние);
    -   `NAVIGATION` — в режиме ведения по маршруту;
    -   `ROUTE_SEARCH` — в поиске нового маршрута;
    -   `FINISHED` — завершил ведение по маршруту (конечная точка достигнута).

## Звуковые оповещения

Вы можете настроить звуковые оповещения в навигаторе:

-   Установить уровень громкости через параметр `notificationVolume` класса [SoundNotificationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.sound-notification-settings). Передаётся в свойстве `soundNotificationSettings` объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager):
    
    ```kotlin
    navigationManager.soundNotificationSettings.notificationVolume = 10 // значение от 0 до 100
    ```
    
-   Отключить звук через параметр `mute` класса [SoundNotificationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.sound-notification-settings). Передаётся в свойстве `soundNotificationSettings` объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager):
    
    ```kotlin
    navigationManager.soundNotificationSettings.mute = true // звук отключен
    ```
    
-   Указать категории звуковых оповещений через параметр `enabledSoundCategories` класса [SoundNotificationSettings](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.sound-notification-settings). Передаётся в свойстве `soundNotificationSettings` объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager).
    
    Примеры категорий событий: дорожные работы (`ROAD_WORKS`), платные дороги (`TOLLS`), препятствия (`OBSTACLES`) и другие (см. полный список в [SoundCategory](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.navigation.sound-category)).
    
    По умолчанию все категории оповещений включены. Чтобы включить оповещения только для определённых событий, укажите их:
    
    ```kotlin
    navigationManager.soundNotificationSettings.enabledSoundCategories = EnumSet.of(
          SoundCategory.CROSSROAD_CAMERAS,     // камеры контроля перекрёстка
          SoundCategory.AVERAGE_SPEED_CAMERAS, // камеры контроля средней скорости
          SoundCategory.ROAD_WORKS,            // дорожные работы
          SoundCategory.TOLLS,                 // платные дороги
          SoundCategory.OBSTACLES              // препятствия
    )
    ```
    
-   По умолчанию язык озвучки навигатора зависит от [языка приложения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#application-language). Вы можете установить язык звуковых оповещений только для навигатора. Выберите голосовой пакет навигатора [Voice](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.voice) с нужным языком, установите его и передайте объект [NavigationVoice](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-voice) в класс [VoiceSelector](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.voice-selector). Передаётся в свойстве `voiceSelector` объекта [NavigationManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.navigation.navigation-manager).
    
    Пример установки звуковых оповещений на английском языке:
    
    #### Для версии SDK 13.0.0 и выше
    
    ```kotlin
    // Получить список голосов из VoiceManager
    val voices = VoiceManager.instance(sdkContext).voices
    
    // Выбрать голос с нужным языком
    val voice = voices.firstOrNull{it.language == "en"}
    
    // Установить голосовой пакет
    voice.install()
    val navigationVoice = voice?.navigationVoice
    
    // Передать NavigationVoice в NavigationManager
    navigationManager.voiceSelector.voice = navigationVoice
    ```
    
    #### Для версии SDK 12.x
    
    ```kotlin
    // Получить список голосов из VoiceManager
    val voices = getVoiceManager(sdkContext).voices
    
    // Выбрать голос с нужным языком
    val voice = voices.firstOrNull{it.language == "en"}
    
    // Установить голосовой пакет
    voice.install()
    val navigationVoice = voice?.navigationVoice
    
    // Передать NavigationVoice в NavigationManager
    navigationManager.voiceSelector.voice = navigationVoice
    ```
    
    Список доступных языков (значений параметра `language`), см. в разделе [Язык приложения](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#application-language).
