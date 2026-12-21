# Начало работы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/start

## 1\. Получите ключ доступа

Чтобы подключиться к серверам 2ГИС, получать геоданные и включить возможности SDK, получите файл ключа доступа `dgissdk.key`:

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=sdk_ios)
2.  Создайте ключ для доступа к необходимым API одним из способов:
    
    -   Создайте бесплатный [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key). Демо-ключ создаётся один раз, предоставляет доступ ко всем актуальным API 2ГИС и действует один месяц со дня создания. Для каждого сервиса действует лимит на количество запросов: см. раздел [Лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing#limits).
        
        В дальнейшем при покупке подписки вы сможете перевести демо-ключ в «боевой» режим без необходимости создавать новый ключ. См. инструкцию [Изменение режима ключа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/managing-keys#changing-key-mode).
        
    -   Купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase) для доступа к необходимым API. Набор API зависит от необходимых функциональностей и версии SDK, подробнее см. в разделе [API для работы SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/overview#api-list). Актуальную стоимость и лимиты см. в инструкции [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).
        
        Первый ключ в подписке создаётся автоматически. Убедитесь, что он настроен для использования с мобильным SDK: см. [инструкцию](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/managing-keys#sdk-key-configuration).
        
3.  Скачайте файл ключа `dgissdk.key`.
    

### Требования к работе с ключами

-   При работе с SDK версии 13.3.0 и выше указание App ID при создании ключа необязательно. Укажите App ID, только если вы используете SDK более низких версий или планируете работать с [офлайн-данными](#offline-mode).
-   Если в ключе указан App ID, вы можете использовать этот ключ только для одного приложения. Отдельные ключи требуются в следующих случаях:
    -   Если приложение доступно для разных операционных систем.
    -   Если у приложения есть несколько вариантов для одной ОС (например, приложение для водителя и приложение для пассажира).
    -   Если используются разные версии SDK (**Full** и **Map**).
-   Изменение файла ключа во время работы приложения не поддерживается. Так как выбор файла ключа происходит при инициализации SDK, вы можете задать им разные названия (по умолчанию используется `dgissdk.key`): для этого передайте ключ с другим названием через параметр `keySource` в `DGis.Container`.

## 2\. Установите SDK

### Swift Package Manager

Чтобы установить iOS SDK через Swift Package Manager, добавьте в проект пакетную зависимость. См. инструкции по установке Swift-пакетов в [документации Apple](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app).

Для подключения SDK укажите URL в зависимости от версии:

-   `https://github.com/2gis/mobile-sdk-full-swift-package` — для версии SDK **Full**.
-   `https://github.com/2gis/mobile-sdk-map-swift-package` — для версии SDK **Map**.

### CocoaPods

Чтобы установить iOS SDK через CocoaPods, добавьте зависимость `DGisMobileSDK`.

Используйте версионирование из Swift Package Manager, при этом добавьте постфикс `-full` или `-map` в зависимости от необходимой версии SDK.

Спецификацию пода вы можете посмотреть по одному из следующих URL:

-   `https://github.com/2gis/mobile-sdk-full-swift-package/blob/master/DGisMobileSDK.podspec` — для версии SDK **Full**.
-   `https://github.com/2gis/mobile-sdk-map-swift-package/blob/master/DGisMobileSDK.podspec` — для версии SDK **Map**.

### Бинарный артефакт

Вы можете загрузить фреймворки напрямую, не используя пакетные менеджеры. Для этого обратитесь к репозиторию, содержащему спецификацию пакетов для CocoaPods или Swift Package Manager:

-   `https://github.com/2gis/mobile-sdk-full-swift-package` — для версии SDK **Full**.
-   `https://github.com/2gis/mobile-sdk-map-swift-package` — для версии SDK **Map**.

В файле `Package.swift` будет указан URL, ведущий на загрузку архива с SDK по прямой ссылке. Для навигации по версиям используйте теги git.

## 3\. Инициализируйте SDK

1.  Создайте специальный объект [Container](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container), который будет хранить все сущности, связанные с картой. При создании объекта укажите путь до [полученного файла ключа](#get-api-key) `dgissdk.key` одним из способов:
    
    -   Из `Bundle.main` приложения с помощью метода [fromAsset()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#key-source) (способ по умолчанию). Ключ должен быть прикреплён к корню приложения:
        
        ```swift
        // Получение файла ключа
        let key = KeySource.fromAsset(KeyFromAsset(path: "dgissdk.key"))
        
        // Создание контейнера
        let sdk = DGis.Container(keySource: key)
        ```
        
    -   C указанием абсолютного пути до файла ключа с помощью метода [fromFile()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#key-source):
        
        ```swift
        // Получение файла ключа
        let key = Bundle.main.path(forResource: "dgissdk", ofType: "key").map {
              KeySource.fromFile(KeyFromFile(path: $0))
            }
        
        // Создание контейнера
        let sdk = DGis.Container(keySource: key)
        ```
        
    -   С указанием строки для получения файла ключа с помощью метода [fromString()](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/enumeration#key-source):
        
        ```swift
        // Получение файла ключа
        let key = KeySource.fromString(KeyFromString(contents: "some content"))
        
        // Создание контейнера
        let sdk = DGis.Container(keySource: key)
        ```
        
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > `DGis.Container` может быть создан в единственном экземпляре. Вы можете его пересоздать, чтобы освободить неиспользуемые ресурсы (например, кеш после первого создания карты).
    
2.  Дополнительно вы можете указать настройки журналирования ([LogOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#log-options)) и настройки HTTP-клиента ([HTTPOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#http-options)), такие как время ожидания ответа и кеширование.
    
    ```swift
    // Настройки журналирования
    let logOptions = LogOptions(systemLevel: .info)
    
    // Настройки HTTP-клиента
    let httpOptions = HttpOptions.init()
    
    // Настройки сбора анонимной статистики использования
    let personalDataCollectionOptions = PersonalDataCollectionOptions(personalDataCollectionConsent: .granted)
    
    // Создание контейнера
    let sdk = DGis.Container(
        keySource: key,
        logOptions: logOptions,
        httpOptions: httpOptions,
        personalDataCollectionOptions: personalDataCollectionOptions
    )
    ```
    

## Дополнительные настройки

### Vendor Config

Для переопределения некоторых настроек работы SDK используется файл в формате `VendorConfig`, который передается при инициализации контейнера SDK.

1.  Добавьте файл в формате `VendorConfig` в бандл при сборке приложения и создайте экземпляр класса [File](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#file).
    
    Для файла, добавленного в корень бандла и имеющего имя `vendor-config.json`, код будет выглядеть так:
    
    ```swift
    let vendorConfigFile = Bundle.main.path(forResource: "vendor-config", ofType: "jsonx").map {
        VendorConfig.fromFile(VendorConfigFromFile(path: $0))
    }
    ```
    
2.  Передайте созданную переменную в качестве значения параметра `vendorConfigFile` при инициализации [Container](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#container):
    
    ```swift
    let sdk = DGis.Container(
        keySource: key,
        logOptions: logOptions,
        httpOptions: httpOptions,
        vendorConfigFile: vendorConfigFile ?? .none
    )
    ```
    

### Работа с офлайн-данными

Мобильный SDK (версия **Full**) позволяет работать с данными карты, справочника и навигатора офлайн из предварительно загруженных пакетов. Это может быть полезно в условиях плохой связи или при её полном отсутствии.

Чтобы настроить работу в режиме офлайн:

1.  Обратитесь в [отдел продаж 2ГИС](https://dev.2gis.ru/api/mobile-sdk#form), чтобы получить права на работу с офлайн-данными. Вы можете запросить права на офлайн-данные всех компонентов (карта, справочник, построение маршрутов) или выбрать только необходимые.
    
2.  Скачайте файлы с данными для территорий, где необходима офлайн-работа приложения, через [TerritoryManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#territory-manager).
    
    См. пример кода для загрузки территории:
    
    -   [для версии SDK 13.0.0 и выше](https://github.com/2gis/mobile-sdk-ios-demo/tree/develop/app/Views/DemoPages/TerritoryManager/SwiftUI),
    -   [для версии SDK 12.x и ниже](https://github.com/2gis/mobile-sdk-ios-demo/tree/master/app/Views/DemoPages/PackageManager/SwiftUI).
3.  Настройте компоненты SDK для работы с предзагруженными данными:
    
    -   Карта: [создайте источник данных и укажите нужный режим работы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/map#offline-mode).
    -   Справочник: используйте нужный [метод для создания справочника объектов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/directory#creating-a-search-engine).
    -   Построение маршрутов: по умолчанию настроен гибридный режим. Подробнее см. [документацию о маршрутах](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/routing#offline-mode).

### Язык приложения

Чтобы установить язык приложения, передайте список локалей ([Locale](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/struct#locale)) в методе `overrideLocales()` класса [LocaleManager](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/reference/stable/class#locale-manager).

> [!NOTE]
>
> **Язык навигатора**
>
> В зависимости от выбранной локали меняется язык [звуковых оповещений в навигаторе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/examples/navigation#sound-notifications).

Пример установки англоязычной локали:

#### Для версии SDK 13.0.0 и выше

```swift
// Создание объекта Locale с указанием языка и региона
let locale = Locale(language: "en", region: "EN")

// Установка локали для приложения
LocaleManager.instance(context: sdkContext).overrideLocales(locales: [locale])
```

#### Для версии SDK 12.x

```swift
// Создание объекта Locale с указанием языка и региона
let locale = Locale(language: "en", region: "EN")

// Установка локали для приложения
getLocaleManager(context: sdkContext).overrideLocales(locales: [locale])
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
