# Обновление 2ГИС Про

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update

## Обновление Pro UI

1.  Получите новые артефакты для установки.
    
    1.  Укажите в конфигурационном файле 2GIS CLI:
        
        -   Новую версию компонента `pro` (см. [Релизы 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases)).
        -   Версии компонентов `core` и `api-platform`, которые требуются для установки новой версии 2ГИС Про (см. подраздел **Зависимости** в описании релизов 2ГИС Про).
    2.  [Выполните команду загрузки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts).
        
        Дополнительные настройки см. в [справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/help).
        
2.  Скопируйте путь к новому файлу манифеста из консольного вывода команды и подставьте его в параметр `dgctlStorage.manifest` в конфигурационном файле `values-pro-ui.yaml`. Подробнее см. в [руководстве по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-ui).
    
    > [!NOTE]
    > 
    > **Выбор манифеста**
    > 
    > Если при очередном обновлении сервиса Pro UI вы не хотите импортировать новые данные, **используйте тот же манифест, что и в предыдущем импорте**. В остальных случаях рекомендуется использовать новый манифест.
    
3.  Ознакомьтесь сo [списком критических изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases). Если необходимо, обновите другие настройки в конфигурационном файле `values-pro-ui.yaml`.
    
4.  Выполните команду для обновления сервиса:
    
    ```bash
    helm upgrade --version=VERSION --atomic --values ./values-pro-ui.yaml pro-ui 2gis-on-premise/pro-ui
    ```
    
    В параметр `--version` подставьте новую версию компонента `pro`, которую вы указывали в конфигурационном файле 2GIS CLI.
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
5.  [Проверьте работоспособность сервиса](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#test).
    

## Обновление Pro API

1.  (Рекомендуется) Выполните резервное копирование наборов данных, которые загружали пользователи.
    
2.  Получите новые артефакты для установки.
    
    1.  Укажите в конфигурационном файле 2GIS CLI:
        
        -   Новую версию компонента `pro` (см. [Релизы 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases)).
        -   Версии компонентов `core` и `api-platform`, которые требуются для установки новой версии 2ГИС Про (см. подраздел **Зависимости** в описании релизов 2ГИС Про).
    2.  [Выполните команду загрузки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts). Дополнительно вы можете указать следующие флаги:
        
        -   Чтобы обновить только образ сервиса, добавьте флаг `--only-apps` после команды `pull`.
        -   Чтобы обновить только данные, добавьте флаг `--only-data` после команды `pull`.
        -   Чтобы обновить и сервис, и данные, выполните команду без добавления флагов выше.
        
        Дополнительные настройки см. в [справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/help).
        
3.  Скопируйте путь к новому файлу манифеста из консольного вывода команды и подставьте его в параметр `dgctlStorage.manifest` в конфигурационном файле `values-pro-api.yaml`. Подробнее см. в [руководстве по установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#install-pro-api).
    
    > [!NOTE]
    > 
    > **Выбор манифеста**
    > 
    > Если при очередном обновлении сервиса Pro API вы не хотите импортировать новые данные, **используйте тот же манифест, что и в предыдущем импорте**. В остальных случаях рекомендуется использовать новый манифест.
    
4.  Ознакомьтесь сo [списком критических изменений](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases). Если необходимо, обновите другие настройки в конфигурационном файле `values-pro-api.yaml`.
    
5.  Выполните команду для обновления сервиса:
    
    ```bash
    helm upgrade --version=VERSION --atomic --values ./values-pro-api.yaml pro-api 2gis-on-premise/pro-api
    ```
    
    В параметр `--version` подставьте версию компонента `pro`:
    
    -   Чтобы обновить только сервис или сервис и данные, используйте новую версию, которую вы указывали в конфигурационном файле 2GIS CLI.
    -   Чтобы обновить только данные, подставьте текущую установленную версию.
6.  [Проверьте работоспособность сервиса](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation#test).
