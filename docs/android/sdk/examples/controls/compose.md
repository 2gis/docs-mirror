# Android Compose

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/controls/compose

[Android Compose (Jetpack Compose)](https://developer.android.com/compose) — это набор инструментов для создания пользовательского интерфейса в Android-приложениях на языке программирования Kotlin. Основное отличие фреймворка от Android View — декларативный подход к описанию интерфейса.

Вы можете использовать [модули для Android Compose](https://2gis.github.io/android-compose-docs/index.html) от 2ГИС, чтобы добавить в свой проект стандартные UI-элементы:

-   `compose-map` для управления картой. Модуль доступен для обеих (**Full** и **Map**) версий SDK.
-   `compose-navigation` для создания навигатора. Модуль доступен только для полной (**Full**) версии SDK.

Чтобы подключить модуль в своё приложение, добавьте следующие элементы в `app/build.gradle` и укажите номер и тип версии SDK (оба параметра обязательны):

```groovy
dependencies {

      def sdkVersion = "14.0.0" // Номер версии SDK

      implementation("ru.dgis.sdk:sdk-map:$sdkVersion") // Укажите sdk-map или sdk-full
      implementation("ru.dgis.sdk:compose-map:$sdkVersion") // Модуль для карты
      implementation("ru.dgis.sdk:compose-navigation:$sdkVersion") // Модуль для навигатора
}
```

Пример готового `app/build.gradle` см. в [демо-проекте на GitHub](https://github.com/2gis/mobile-sdk-android-demo/blob/master/app/build.gradle).

## Карта

Получите карту через [MapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map/-map-composable.html), чтобы в дальнейшем использовать её при добавлении UI-элементов. См. [пример подготовки карты](https://github.com/2gis/mobile-sdk-android-demo/blob/master/app/src/main/java/ru/dgis/sdk/demo/compose/screens/ControlsScreen.kt).

Стандартный набор элементов включает в себя:

1.  [IndoorComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.indoor/-indoor-composable.html) для переключения этажей.
    
2.  [TrafficComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.traffic/-traffic-composable.html) для показа текущего уровня пробок и для управления видимостью пробок на карте.
    
3.  [ZoomComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.zoom/-zoom-composable.html) для масштабирования (приближения и отдаления) карты.
    
4.  [CompassComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.compass/-compass-composable.html) для отображения текущего угла поворота карты относительно севера.
    
5.  [MyLocationComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.controls.mylocation/-my-location-composable.html) для перелёта к текущему местоположению пользователя. Этот UI-элемент отображает текущее состояние слежения камеры ([CameraFollowState](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/enumeration#ru.dgis.sdk.map.camera-follow-state)) и позволяет изменять его.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_map_controls_1.jpg)
6.  [MinimapComposable](https://2gis.github.io/android-compose-docs/compose-map/ru.dgis.sdk.compose.map.minimap/-minimap-composable.html) для отображения мини-карты во время навигации.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_minimap.png)

## Навигатор

Полная версия (**Full**) поставки SDK содержит набор UI-элементов для отображения и управления навигацией. Для удобства все элементы объединены в [NavigationControlsComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-navigation-controls-composable.html), который вы можете настраивать через [DefaultNavigationControlsContent](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-default-navigation-controls-content/index.html).

Стандартный набор элементов включает в себя:

1.  [TrafficLineComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.trafficline/-traffic-line-composable.html) для отображения уровня пробок на маршруте.
    
2.  [ManeuverComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.maneuver/-maneuver-composable.html) для отображения информации о следующем манёвре.
    
3.  [SpeedInfoComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.speedinfo/-speed-info-composable.html) для отображения текущей скорости и скоростного ограничения.
    
4.  [TrafficAndParkingComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.trafficandparking/-traffic-and-parking-composable.html) — контейнер для UI-элементов управления видимостью пробок ([NavigatorTrafficComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.navigatortraffic/-navigator-traffic-composable.html)) и парковок ([ParkingComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.parking/-parking-composable.html)) на карте.
    
5.  [NavigationZoomComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.mapcontrols.zoom/-navigation-zoom-composable.html) для масштабирования (приближения и отдаления) карты.
    
6.  [NavigationCompassComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.mapcontrols.compass/-navigation-compass-composable.html) для отображения текущего угла поворота карты относительно севера.
    
7.  [NavigationFollowComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.mapcontrols.follow/-navigation-follow-composable.html) для управления слежением за маркером местоположения.
    
8.  [NavigationDashboardComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.dashboard/-navigation-dashboard-composable.html) для отображения информации в режиме [ведения по маршруту](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#turn-by-turn-mode).
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_4.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_1.jpg)
    
9.  [NavigationDashboardComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.dashboard/-navigation-dashboard-composable.html) для отображения информации в режиме [свободной навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#free-drive-mode).
    
10.  [NavigationDashboardComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.dashboard/-navigation-dashboard-composable.html) для отображения информации в режиме [навигации внутри зданий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#indoor-navigation).
     
11.  [NavigationIndoorComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.indoor/-navigation-indoor-composable.html) для управления списком этажей при навигации внутри здания.
     
     ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_2.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_3.jpg) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_5.jpg)
     
12.  [BetterRoutePromptComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.betterrouteprompt/-better-route-prompt-composable.html) для отображения предложения о переходе на [«маршрут лучше»](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#better-route).
     
13.  [FinishRouteComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.finishroute/-finish-route-composable.html) для отображения информации о завершении маршрута.
     
14.  [RouteOverviewComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.routeoverview/-route-overview-composable.html) для отображения общей информации о маршруте во время навигации.
     
     ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_6.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_7.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_controls_8.png)
     

## Экран настроек навигатора

Модуль `compose-navigation` содержит экраны и макеты компонентов для интерфейса настроек навигатора. Вы можете использовать готовый экран настроек, который открывается из дашборда навигации, или встроить отдельные компоненты в собственный экран приложения.

Настройки навигатора хранятся в [NavigationSettingsRepository](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-repository/index.html). Приложение создаёт и хранит экземпляр репозитория, а мобильный SDK использует его и читает из него настройки для управления навигатором и при [построении маршрута](#route-search-options). Используйте один и тот же репозиторий и в интерфейсе настроек навигатора, и в коде построения маршрута. Тогда значения, которые пользователь выбирает в настройках, будут доступны при создании [RouteSearchOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-search-options), и приложение учтёт их перед построением маршрута.

Если репозиторий передан в [DefaultNavigationControlsState](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-default-navigation-controls-state/index.html), часть настроек применяется к активной сессии навигации автоматически.

### Готовый экран настроек

Создайте [NavigationSettingsRepository](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-repository/index.html) и передайте его в [DefaultNavigationControlsState](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-default-navigation-controls-state/index.html). В примере ниже `DefaultNavigationControlsState` также применяет поддерживаемые динамические настройки к `NavigationManager` и учитывает их изменения во время навигации.

#### Для версии SDK 14.0.0 и выше

```kotlin
@Composable
fun NavigationControls(
    context: Context,
    map: Map,
    navigationManager: NavigationManager,
) {
    val settingsRepository = remember(context) {
        NavigationSettingsRepository.default(context.applicationContext)
    }
    val controlsState = remember(map, navigationManager, settingsRepository) {
        DefaultNavigationControlsState(
            map = map,
            navigationManager = navigationManager,
            minimapOptions = MapControllerOptions(),
            settingsRepository = settingsRepository,
        )
    }

    DisposableEffect(controlsState) {
        onDispose { controlsState.onCleared() }
    }

    NavigationControlsComposable(state = controlsState)
}
```

#### Для версии SDK 13.x

```kotlin
@Composable
fun NavigationControls(
    context: Context,
    map: Map,
    navigationManager: NavigationManager,
    minimapState: MapComposableState,
) {
    val settingsRepository = remember(context) {
        NavigationSettingsRepository.default(context.applicationContext)
    }
    val controlsState = remember(map, navigationManager, minimapState, settingsRepository) {
        DefaultNavigationControlsState(
            map = map,
            navigationManager = navigationManager,
            minimapState = minimapState,
            settingsRepository = settingsRepository,
        )
    }

    DisposableEffect(controlsState) {
        onDispose { controlsState.onCleared() }
    }

    NavigationControlsComposable(state = controlsState)
}
```

Если репозиторий задан, [NavigationControlsComposable](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.controls.defaultcontrols.navigation/-navigation-controls-composable.html) автоматически покажет кнопку настроек в дашборде навигации и откроет встроенный экран настроек по нажатию.

![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_settings_controls_button.png)

### Пользовательский сценарий

Чтобы создать собственный экран настроек или диалоговое окно, передайте `onSettingsClick` в `NavigationControlsComposable`. В этом случае встроенный экран не откроется, и будет вызвана ваша функция обратного вызова.

```kotlin
NavigationControlsComposable(
    state = controlsState,
    onSettingsClick = { settingsVisible = true },
)
```

Передайте репозиторий в `DefaultNavigationControlsState`, чтобы SDK применял динамические настройки. Видимость кнопки обеспечивает `onSettingsClick`: если передана функция обратного вызова, дашборд покажет кнопку настроек и вызовет эту функцию по нажатию.

#### Готовые макеты

Для реализации собственного сценария вы можете использовать готовые макеты SDK:

-   [RouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-route-settings-layout.html) — основной экран настроек маршрута, звука, событий на карте и ссылок на настройки транспорта.
    
    -   [PedestrianRouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-pedestrian-route-settings-layout.html) — настройки пешеходных маршрутов.
    -   [BicycleRouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-bicycle-route-settings-layout.html) — настройки маршрутов для велосипеда.
    -   [ScooterRouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-scooter-route-settings-layout.html) — настройки маршрутов для самоката.
    -   [MotorcycleRouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-motorcycle-route-settings-layout.html) — настройки маршрутов для мотоцикла.
    -   [PublicTransportRouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-public-transport-route-settings-layout.html) — настройки маршрутов для общественного транспорта.
    -   [TruckRouteSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-truck-route-settings-layout.html) — настройки параметров грузовика и ограничений маршрута для грузового транспорта.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_settings_controls_main.png) ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_settings_controls_transport.png)
    
-   [SoundSettingsLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-sound-settings-layout.html) — настройки звука и предупреждений.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_settings_controls_sound.png)
-   [VoicesLayout](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-voices-layout.html) — выбор, загрузка и удаление голосов.
    
    ![](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/mobile-sdk/android_navi_settings_controls_voices.png)

В примере ниже добавлена собственная навигация между экранами, а их содержимое построено на основе готовых макетов:

```kotlin
@Composable
fun CustomSettingsScreen(
    settingsRepository: NavigationSettingsRepository,
    onClose: () -> Unit,
) {
    var screen by remember { mutableStateOf(SettingsScreen.Root) }
    val soundViewModel = remember(settingsRepository) {
        DefaultSoundSettingsViewModel(settingsRepository)
    }
    val voicesViewModel = remember(settingsRepository) {
        DefaultVoicesScreenViewModel(settingsRepository)
    }

    DisposableEffect(soundViewModel, voicesViewModel) {
        onDispose {
            soundViewModel.onCleared()
            voicesViewModel.onCleared()
        }
    }

    Column {
        Button(onClick = onClose) {
            Text(text = "Close")
        }

        when (screen) {
            SettingsScreen.Root -> RouteSettingsLayout(
                settingsRepository = settingsRepository,
                onNavigateToSoundSettings = { screen = SettingsScreen.Sound },
                onNavigateToBicycle = { screen = SettingsScreen.Bicycle },
                onNavigateToVoicesSettings = { screen = SettingsScreen.Voices },
            )
            SettingsScreen.Sound -> SoundSettingsLayout(
                viewModel = soundViewModel,
                onNavigateToVoices = { screen = SettingsScreen.Voices },
            )
            SettingsScreen.Voices -> VoicesLayout(state = voicesViewModel)
            SettingsScreen.Bicycle -> BicycleRouteSettingsLayout(
                settingsRepository = settingsRepository,
            )
        }
    }
}
```

Если вы создаёте [DefaultSoundSettingsViewModel](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-default-sound-settings-view-model/index.html) или [DefaultVoicesScreenViewModel](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-default-voices-screen-view-model/index.html) самостоятельно, вызовите `onCleared()` при уничтожении экрана. При использовании готового экрана настроек через `DefaultNavigationControlsState` это делается автоматически.

### Настройки поиска маршрута

Настройки поиска маршрута не применяются автоматически к созданному [RouteSearchOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.routing.route-search-options). Перед построением маршрута приложение должно прочитать нужные значения из того же [NavigationSettingsRepository](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-repository/index.html), который использовался в интерфейсе настроек.

Пример для автомобильного маршрута:

```kotlin
fun createRouteSearchOptions(
    settingsRepository: NavigationSettingsRepository,
): RouteSearchOptions = RouteSearchOptions(
    CarRouteSearchOptions(
        avoidTollRoads = settingsRepository[Keys.CAR_AVOID_TOLL_ROADS],
        avoidUnpavedRoads = settingsRepository[Keys.CAR_AVOID_UNPAVED_ROADS],
        avoidFerries = settingsRepository[Keys.CAR_AVOID_FERRIES],
        avoidLockedRoads = settingsRepository[Keys.CAR_AVOID_LOCKED_ROADS],
        routeSearchType = settingsRepository[Keys.CAR_ROUTE_SEARCH_TYPE],
    )
)
```

Аналогично можно читать ключи для пешеходных, велосипедных, грузовых и других маршрутов из [Keys](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-keys/index.html?query=object%20Keys).

### Скрытие секций

Чтобы скрыть части готового экрана настроек, `RouteSettingsLayout` или `SoundSettingsLayout`, используйте [SectionVisibilityConfig](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-section-visibility-config/index.html).

```kotlin
val visibilityConfig = remember {
    SectionVisibilityConfig(
        hiddenSections = setOf(
            SectionVisibilityConfig.SECTION_TRUCK,
            SectionVisibilityConfig.SECTION_PUBLIC_TRANSPORT,
            SectionVisibilityConfig.SECTION_OTHER_SOUNDS,
        )
    )
}

NavigationControlsComposable(
    state = controlsState,
    settingsSectionVisibility = visibilityConfig,
)
```

Доступные идентификаторы секций:

| Идентификатор | Скрываемая секция |
| --- | --- |
| `SECTION_GENERAL_ROUTE` | Общие настройки маршрута |
| `SECTION_CAR_ROUTE` | Настройки автомобильного маршрута |
| `SECTION_CALLOUT_VISUALIZATION` | Визуализация подсказок |
| `SECTION_MAP_EVENTS` | События на карте |
| `SECTION_PASSED_ROUTE` | Пройденный маршрут |
| `SECTION_NAVIGATION_LINKS` | Ссылки на вложенные экраны из основного экрана |
| `SECTION_PEDESTRIAN` | Секция настроек пешеходного маршрута или ссылка на них |
| `SECTION_BICYCLE` | Секция настроек маршрута для велосипеда или ссылка на них |
| `SECTION_SCOOTER` | Секция настроек маршрута для самоката или ссылка на них |
| `SECTION_MOTORCYCLE` | Секция настроек маршрута для мотоцикла или ссылка на них |
| `SECTION_PUBLIC_TRANSPORT` | Секция настроек маршрута для общественного транспорта или ссылка на них |
| `SECTION_TRUCK` | Секция настроек маршрута для грузового транспорта или ссылка на них |
| `SECTION_SOUND_MASTER` | Главный переключатель звукового режима |
| `SECTION_EVENT_WARNINGS` | Предупреждения о событиях |
| `SECTION_VOICES` | Выбор голосов озвучки |
| `SECTION_OTHER_SOUNDS` | Остальные звуковые события |

### Тема

Вы можете использовать тему по умолчанию из [NavigationSettingsTheme](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-theme/index.html) или переопределить отдельные параметры темы:

-   [NavigationSettingsColors](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-colors/index.html) — цвета,
-   [NavigationSettingsTypography](https://2gis.github.io/android-compose-docs/compose-navigation/ru.dgis.sdk.compose.navigation.settings/-navigation-settings-typography/index.html) — типографика.

```kotlin
val theme = NavigationSettingsTheme.defaults(
    colors = NavigationSettingsColors.colors().copy(
        primary = Color(0xFF0A84FF),
    )
)

RouteSettingsLayout(
    settingsRepository = settingsRepository,
    theme = theme,
)
```
