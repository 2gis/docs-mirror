# Ключи и токены

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/api-keys

В программном комплексе 2ГИС используется несколько типов ключей и токенов.

## Лицензия на программный комплекс 2ГИС

[Сервис лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license) использует лицензию на программный комплекс 2ГИС для контроля доступа к сервисам, а [утилита 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview) — для получения артефактов установки.

Лицензия выдаётся при покупке программного комплекса 2ГИС и привязана к определённому набору сервисов.

![Типы ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/keys-types-1.png)

## API-ключи

![API-ключи](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/keys-types-2.png)

Администратор [сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys) создаёт API-ключи с помощью интерфейса администратора. Конечные приложения затем используют эти ключи для доступа к развёрнутым сервисам программного комплекса 2ГИС.

## Сервисные токены

Сервисы программного комплекса 2ГИС используют сервисные токены для связи с [сервисом API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys) для валидации API-ключей и других операций.

Сервисные токены формируются после установки сервиса API-ключей и уникальны для каждого инстанса сервиса. Администратор сервиса API-ключей не может генерировать сервисные токены, но может получить их для настройки сервисов, работающих с API-ключами.
