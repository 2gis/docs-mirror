# Продвинутая установка API карт

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/maps-advanced

## Создание и подключение пространства ключей Cassandra

Для хранения данных о тайлах сервис использует пространства ключей ([keyspace](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html)) в Cassandra.

Если настройки безопасности Cassandra разрешают автоматическое создание пространств ключей, то пространство ключей для хранения данных о тайлах будет автоматически создаваться при установке и пересоздаваться при обновлении сервиса карт.

Название пространства ключей генерируется на основе:

-   типа данных (`web`, `raster` или `native`);
-   значения параметра `cassandra.environment` — не более 13 символов;
-   [Unix-времени](https://ru.wikipedia.org/wiki/Unix-%D0%B2%D1%80%D0%B5%D0%BC%D1%8F) в момент генерации манифеста.

Пример названия: `ts_web_test_1779269805`.

Если настройки безопасности Cassandra не разрешают автоматическое создание пространств ключей, то выполните следующие действия.

### При первоначальной установке сервиса карт

1.  [Создайте пространство ключей вручную](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html#create-keyspace-statement).
    
2.  Укажите имя пространства в параметре `types[0].keyspace` конфигурационного файла `values-tiles.yaml`:
    
    ```yaml
    types:
      - kind: web
      - kind: raster
        keyspace: TILES-KEYSPACE-NAME
    ```
    

### При последующих обновлениях сервиса карт

Отключите автоматический импорт и очистку данных о тайлах, добавив параметр `types[0].importAndCleanerDisabled: true` в конфигурационный файл `values-tiles.yaml`:

```yaml
types:
  - kind: web
  - kind: raster
    keyspace: TILES-KEYSPACE-NAME
    importAndCleanerDisabled: true
```
