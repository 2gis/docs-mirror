# Обновление сервиса сбора статистики

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/statreceiver

Если у вас установлен компонент Stat API как часть сервиса сбора статистики, обновите его вместе с компонентом Stat Receiver.

1.  Получите новые артефакты для установки.
    
    1.  Укажите в конфигурационном файле 2GIS CLI:
        
        -   Новую версию компонента `api-platform` (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)).
        -   Версию компонента `core`, которая требуется для установки новой версии API-платформы (см. подраздел **Зависимости** в описании релизов API-платформы).
    2.  [Выполните команду загрузки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts).
        
        Дополнительные настройки см. в [справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/help).
        
2.  Ознакомьтесь со [списком критических изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform). Если необходимо, обновите настройки в конфигурационных файлах `values-stat-receiver.yaml` и `values-stat-api.yaml`. Подробнее см. в [руководстве по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat-services).
    
3.  Обновите сервисы по отдельности с помощью команд:
    
    -   Stat Receiver:
        
        ```bash
        helm upgrade --version=VERSION --atomic --values ./values-stat-receiver.yaml stat-receiver 2gis-on-premise/stat-receiver
        ```
        
    -   Stat API:
        
        ```bash
        helm upgrade --version=VERSION --atomic --values ./values-stat-api.yaml stat-api 2gis-on-premise/stat-api
        ```
        
    
    В параметр `--version` подставьте новую версию компонента `api-platform`, которую вы указывали в конфигурационном файле 2GIS CLI.
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
