# Начало работы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start

## 1\. Получите ключ доступа

Чтобы подключиться к серверам 2ГИС, получать геоданные и включить возможности SDK, получите файл ключа доступа `dgissdk.key`:

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_android)
2.  Создайте ключ для доступа к необходимым API одним из способов:
    
    -   Создайте бесплатный [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key). Демо-ключ создаётся один раз, предоставляет доступ ко всем актуальным API 2ГИС и действует один месяц со дня создания. Для каждого сервиса действует лимит на количество запросов: см. раздел [Лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing#limits).
        
        В дальнейшем при покупке подписки вы сможете перевести демо-ключ в «боевой» режим без необходимости создавать новый ключ. См. инструкцию [Изменение режима ключа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/managing-keys#changing-key-mode).
        
    -   Купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к необходимым API. Набор API зависит от необходимых функциональностей и версии SDK, подробнее см. в разделе [API для работы SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/overview#api-list). Актуальную стоимость и лимиты см. в инструкции [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).
        
        Первый ключ в подписке создаётся автоматически. Убедитесь, что он настроен для использования с мобильным SDK: см. [инструкцию](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/managing-keys#sdk-key-configuration).
        
3.  Скачайте файл ключа `dgissdk.key`.
    

### Требования к работе с ключами

-   При работе с SDK версии 13.3.0 и выше указание App ID при создании ключа необязательно. Укажите App ID, только если вы используете SDK более низких версий или планируете работать с [офлайн-данными](#offline-mode).
-   Если в ключе указан App ID, вы можете использовать этот ключ только для одного приложения. Отдельные ключи требуются в следующих случаях:
    -   Если приложение доступно для разных операционных систем.
    -   Если у приложения есть несколько вариантов для одной ОС (например, приложение для водителя и приложение для пассажира).
    -   Если используются разные версии SDK (**Full** и **Map**).
-   Изменение файла ключа во время работы приложения не поддерживается.

## 2\. Установите SDK

1.  Укажите пользовательский репозиторий в вашем файле `settings.gradle.kts`:
    
    ```gradle
    dependencyResolutionManagement {
        repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
        repositories {
            google()
            mavenCentral()
            maven {
                url = URI("https://artifactory.2gis.dev/sdk-maven-release")
            }
        }
    }
    ```
    
2.  Добавьте зависимость:
    
    #### Для версии Full
    
    ```gradle
    dependencies {
        implementation 'ru.dgis.sdk:sdk-full:latest.release'
    }
    ```
    
    #### Для версии Map
    
    ```gradle
    dependencies {
        implementation 'ru.dgis.sdk:sdk-map:latest.release'
    }
    ```
    

## 3\. Инициализируйте SDK

1.  Добавьте [полученный файл ключа](#get-api-key) `dgissdk.key` в `assets` приложения.
    
2.  Вызовите метод `initialize()` объекта [DGis](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis), указав контекст приложения:
    
    ```kotlin
    class Application : Application() {
        lateinit var sdkContext: Context
    
        override fun onCreate() {
            super.onCreate()
    
            sdkContext = DGis.initialize(
                this
            )
        }
    }
    ```
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > `Context` может быть создан в единственном экземпляре.
    
3.  Дополнительно вы можете указать настройки журналирования ([LogOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.log-options)) и настройки HTTP-клиента ([HttpOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.http-options)), такие как кеширование. С помощью [LogOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.log-options) также можно [настроить отправку логов в Firebase Crashlytics](#sending-logs).
    
    ```kotlin
    // Настройки журналирования
    val logOptions = LogOptions(
        LogLevel.VERBOSE
    )
    
    // Настройки HTTP-клиента
    val httpOptions = HttpOptions(
        useCache = false
    )
    
    // Согласие на сбор и отправку персональных данных
    val dataCollectConsent = PersonalDataCollectionConsent.GRANTED
    
    sdkContext = DGis.initialize(
        appContext = this,
        dataCollectConsent = dataCollectConsent,
        logOptions = logOptions,
        httpOptions = httpOptions
    )
    ```
    

## Дополнительные настройки

### Отправка логов в Firebase Crashlytics

Объект класса [LogOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.log-options), кроме настройки уровня логирования, также позволяет использовать собственный приёмник логов с помощью параметра [customSink](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.log-options/val-custom-sink). [LogSink](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.platform.log-sink) – интерфейс с единственным методом `write()`, который необходимо реализовать.

Реализация для отправки сообщений лога в Firebase Crashlytics может выглядеть так:

```kotlin
class FirebaseLogSink : LogSink {
    override fun write(message: LogMessage) {
        FirebaseCrashlytics.getInstance().log(message.text)
    }
}
```

Передайте экземпляр этого класса в метод `initialize()` объекта [DGis](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis):

```kotlin
sdkContext = DGis.initialize(
            ...
            logOptions = LogOptions(
                ...
                customSink = FirebaseLogSink()
            )
            ...
        )
```

### Vendor Config

Для переопределения некоторых настроек работы SDK используется файл в формате [VendorConfig](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.vendor-config), который передается при инициализации SDK.

Существует несколько способов создать экземпляр класса `VendorConfig`:

-   [VendorConfigFromAsset](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.vendor-config-from-asset) – файл необходимо расположить в каталоге assets исходного кода приложения и указать имя файла в конструкторе.
-   [VendorConfigFromFile](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.vendor-config-from-file) – файл необходимо расположить на файловой системе устройства и указать абсолютный путь до него.
-   [VendorConfigFromString](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.vendor-config-from-string) – в конструктор необходимо передать строку с содержимым файла формата json.

Созданный экземпляр [VendorConfig](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.vendor-config) передается в метод [DGis.initialize()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.dgis) параметром `vendorConfig`.

### Работа с офлайн-данными

Мобильный SDK (версия **Full**) позволяет работать с данными карты, справочника и навигатора офлайн из предварительно загруженных пакетов. Это может быть полезно в условиях плохой связи или при её полном отсутствии.

Чтобы настроить работу в режиме офлайн:

1.  Обратитесь в [отдел продаж 2ГИС](https://dev.2gis.ru/api/mobile-sdk#form), чтобы получить права на работу с офлайн-данными. Вы можете запросить права на офлайн-данные всех компонентов (карта, справочник, построение маршрутов) или выбрать только необходимые.
    
2.  Скачайте файлы с данными для территорий, где необходима офлайн-работа приложения, через [TerritoryManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.update.territory-manager).
    
    См. [пример кода для загрузки территорий](https://github.com/2gis/mobile-sdk-android-demo/blob/master/app/src/main/java/ru/dgis/sdk/demo/DownloadTerritoriesActivity.kt).
    
3.  Настройте компоненты SDK для работы с предзагруженными данными:
    
    -   Карта: [создайте источник данных и укажите нужный режим работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/map#offline-mode).
    -   Справочник: используйте нужный [метод для создания справочника объектов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory#creating-a-search-engine).
    -   Построение маршрутов: по умолчанию настроен гибридный режим. Подробнее см. [документацию о маршрутах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/routing#offline-mode).

### Язык приложения

Чтобы установить язык приложения, передайте список локалей ([Locale](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.locale)) в методе `overrideLocales()` класса [LocaleManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/class#ru.dgis.sdk.platform.locale-manager).

> [!NOTE]
>
> **Язык навигатора**
>
> В зависимости от выбранной локали меняется язык [звуковых оповещений в навигаторе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/navigation#sound-notifications).

Пример установки англоязычной локали:

#### Для версии SDK 13.0.0 и выше

```kotlin
// Создание объекта Locale с указанием языка и региона
val locale = Locale(language = "en", region = "EN")

// Установка локали для приложения
LocaleManager.instance(sdkContext).overrideLocales(listOf(locale))
```

#### Для версии SDK 12.x

```kotlin
// Создание объекта Locale с указанием языка и региона
val locale = Locale(language = "en", region = "EN")

// Установка локали для приложения
getLocaleManager(sdkContext).overrideLocales(listOf(locale))
```

Доступные значения параметров `language` и `region`:

| `language` | `region` |
| --- | --- |
| `ru` (русский) | `RU` (Россия) |
| `en` (английский) | `RU` (Россия), `AE` (ОАЭ), `AM` (Армения) |
| `ar` (арабский) | `AE` (ОАЭ) |
| `az` (азербайджанский) | `AZ` (Азербайджан) |
| `hy` (армянский) | `AM` (Армения) |
| `kk` (казахский) | `KZ` (Казахстан) |
| `ky` (кыргызский) | `KG` (Кыргызстан) |
| `uz` (узбекский) | `UZ` (Узбекистан) |
| `ka` (грузинский) | `GE` (Грузия) |
| `tg` (таджикский) | `TJ` (Таджикистан) |

Полный список доступных комбинаций языков и регионов см. в описании параметра `locale` в [документации Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/reference/3.0/items).
