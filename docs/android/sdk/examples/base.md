# Общие принципы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/base

## Отложенные результаты

Некоторые методы SDK (например, методы, которые обращаются к удалённому серверу) возвращают отложенные результаты ([Future](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.future)). Для работы с ними создайте обработчик получения данных и обработчик ошибок.

Пример получения объекта из справочника:

#### Для версии SDK 14.0.0 и выше

```kotlin
// Создать объект для поиска по справочнику
val searchManager = SearchManager.createOnlineManager(sdkContext)

// Получить объект из справочника по идентификатору
val future = searchManager.searchByDirectoryObjectIds(listOf(objectId))

// Обработать результат
future.onResult { directoryObjects ->
    val directoryObject = directoryObjects.firstOrNull() ?: return@onResult
    Log.d("APP", "Название объекта: ${directoryObject.title}")
}

// Обработать ошибку
future.onError { error ->
    Log.d("APP", "Ошибка получения информации об объекте.")
}
```

#### Для версии SDK 13.x

```kotlin
// Создать объект для поиска по справочнику
val searchManager = SearchManager.createOnlineManager(sdkContext)

// Получить объект из справочника по идентификатору
val future = searchManager.searchByDirectoryObjectId(objectId)

// Обработать результат
future.onResult { directoryObject ->
    directoryObject ?: return@onResult
    Log.d("APP", "Название объекта: ${directoryObject.title}")
}

// Обработать ошибку
future.onError { error ->
    Log.d("APP", "Ошибка получения информации об объекте.")
}
```

По умолчанию результаты обрабатываются в UI-потоке. Чтобы это изменить, для функций `onResult` и `onError` укажите [Executor](https://developer.android.com/reference/java/util/concurrent/Executor.html).

Подробнее о работе со справочником объектов см. в разделе [Справочник](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/examples/directory).

## Потоки значений

Некоторые объекты SDK предоставляют потоки значений, которые можно обработать. На поток значений можно подписаться, указав функцию-обработчик данных. От потока можно отписаться, когда обработка данных больше не требуется. Для работы с потоками значений используется интерфейс [Channel](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/reference/stable/interface#ru.dgis.sdk.channel).

Пример подписки на изменение видимой области карты (поток новых прямоугольных областей):

#### Для версии SDK 13.0.0 и выше

```kotlin
// Подписаться и обрабатывать результаты в главной очереди
// Значения будут присылаться при любом изменении видимой области до момента отписки
// Важно сохранить соединение с каналом, иначе подписка будет уничтожена
val connection = map.camera
    .statefulChanges(CameraChangeReason.STATE) { map.camera.visibleRect }
    .connect { geoRect ->
        Log.d("APP", "Юго-западная точка: ${geoRect.southWestPoint.latitude.value}")
    }
```

#### Для версии SDK 12.x

```kotlin
// Выбрать канал (прямоугольники видимой области карты)
val visibleRectChannel = map.camera.visibleRectChannel

// Подписаться и обрабатывать результаты в главной очереди
// Значения будут присылаться при любом изменении видимой области до момента отписки
// Важно сохранить соединение с каналом, иначе подписка будет уничтожена
val connection = visibleRectChannel.connect { geoRect ->
    Log.d("APP", "${geoRect.southWestPoint.latitude.value}")
}
```

Чтобы избежать утечки памяти, после окончания работы с каналом отпишитесь от него:

```kotlin
connection.close()
```
