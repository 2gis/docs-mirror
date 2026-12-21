# Релизы утилиты 2GIS CLI

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/releases

## 3.8.0

-   Добавлена поддержка бессрочных лицензий.

## 3.6.7

-   Исправлена ошибка, из-за которой при указании адреса в параметре `docker.registry.server-address` протокол `http` автоматически заменялся на `https`.

## 3.6

-   При использовании аргумента `--apps-to-registry` в режимах `pull` и `restore` больше не требуется передавать сокет Docker (`-v /var/run/docker.sock:/var/run/docker.sock`) в контейнер утилиты.
    
    > [!NOTE]
    > 
    > **Использование предыдущих версий утилиты**
    > 
    > Если вы используете утилиту 2GIS CLI версии ниже 3.6, при работе с аргументом `--apps-to-registry` по-прежнему добавляйте `-v /var/run/docker.sock:/var/run/docker.sock`.
    

## 3

Изменился процесс работы с артефактами установки:

-   Все сервисы, доступные для установки в On-Premise, объединены в компоненты: см. [обновлённый конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/config).
    
-   Обновлён список параметров для работы с утилитой:
    
    -   Добавлены новые параметры `--component` и `--components` для разных режимов работы утилиты.
    -   Изменено поведение параметра `--version`.
    
    См. [Справку по командам и аргументам](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/help).
    
-   Обновлён процесс очистки данных: см. раздел [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/lifecycle#data-cleanup).
    
-   Обновлены команды для установки сервисов через Helm-чарты.
    

> [!NOTE]
>
> **Требования к версии 2GIS CLI**
>
> С сентября 2025 г. новые версии всех сервисов внутри On-Premise могут быть установлены только с помощью утилиты 2GIS CLI версии 3.x и при выполнении шагов ниже. Чтобы установить версии On-Premise 1.43.0 и ниже, вы можете использовать утилиту версии 2.

Чтобы перейти на новый процесс установки и обновления сервисов, выполните следующие шаги:

1.  Установите последнюю версию утилиты 2GIS CLI.
2.  В конфигурационном файле утилиты укажите необходимые компоненты для загрузки артефактов: см. [обновлённое описание структуры файла](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/config).
3.  Следуйте обновлённым инструкциям по [загрузке артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/installation#fetch-artifacts) и установке отдельных сервисов.

## 2.21.0

-   Обновлена работа режимов `license`, `save` и `restore`: теперь при использовании этих режимов в On-Premise версии 1.16.0 и ниже необходимо добавлять аргумент `--with-license-v1` для корректного выполнения команд. См. [Справку по командам](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/help).

## 2.19.1

-   При выполнении `dgctl pull` в лог записывается размер выгрузки (образов сервисов, данных и т.д.). См. [описание режима `pull`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/usage#pull-mode).

## 2.17.0

-   Добавлен обязательный параметр `--user` для вызова `dgctl`. См. [Справку по командам](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/help).

## 2.14.0

-   Добавлен новый параметр `secure: bool` в [конфигурационный файл `dgctl-config.yaml`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/overview/2gis-cli/config), позволяющий работать с S3-совместимым хранилищем по HTTPS.

## 2.9.0

-   При выполнении `dgctl restore`, восстанавливается два манифест файла: `latest.json` и манифест с временной меткой `{timestamp}.json`, как при выполнении `dgctl pull`.
-   Оптимизирована работа утилиты, при загрузке артефактов большого размера.

## 2.8.5

-   Представлена команда `dgctl license` с необязательным флагом `--from-file`.
