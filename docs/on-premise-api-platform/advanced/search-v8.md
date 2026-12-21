# Установка API для работы с поиском (с Search API v8)

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/search-v8

> [!WARNING]
>
> **предупреждение**
>
> Search API v8 — это обновлённая версия Search API, которая находится в стадии бета-тестирования. Не устанавливайте этот сервис одновременно с [Search API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search), так как Catalog APIs могут работать только с одним из этих сервисов.

> [!NOTE]
>
> **Пароли и ключи приведены для примера**
>
> При реальной установке используйте более сложные и надёжные пароли.

## 1\. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией сервисов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/preparation).
    2.  [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license).
    3.  [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys).
    4.  [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Название бакета с артефактами установки | `onpremise-artifacts` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Путь к файлу манифеста  <br>Search API v8 | `manifests/search-api-v8/1640661259.json` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Путь к файлу манифеста  <br>Catalog APIs | `manifests/catalog-api/1640661259.json` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Endpoint S3-совместимого хранилища для индексирования | `indexing-storage.example.com` | Собственная инфраструктура |
    | Название бакета для индексирования | `search-indexing` | Собственная инфраструктура |
    | Идентификатор ключа для хранилища индексирования | `AKIAIOSFODNN7EXAMPLE` | Собственная инфраструктура |
    | Секрет ключа для хранилища индексирования | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | Собственная инфраструктура |
    | Endpoint сервиса лицензий | `https://license` | См. [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license) |
    | Endpoint сервиса API-ключей | `http://keys-service-api` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    | Endpoint сервиса сбора статистики | `http://stat-receiver` | См. [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat) |
    | Сервисный токен | `CATALOG_APIS_TOKEN` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в Helm-чартах:
    
    -   [Search API v8](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/search-api-v8/values.yaml),
    -   [Catalog APIs](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/catalog-api/values.yaml).
    
    Подробнее о том, как это сделать, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
    
    > [!NOTE]
    > 
    > **Используйте чарты, соответствующие версии API-платформы**
    > 
    > Содержание Helm-чартов, описанное в данном разделе, актуально для последней версии API-платформы (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)). Чтобы изучить параметры для предыдущих версий, откройте нужный [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts) и в списке тегов слева выберите тег `Platform-<версия>`.
    
5.  Определите доменные имена для сервисов поиска.
    
    **Пример:**
    
    -   Доменное имя для Search API v8: `search-api-v8.example.com`.
    -   Доменное имя для Catalog APIs: `catalog-api.example.com`.

## 2\. Подготовьте инфраструктуру

### Настройте PostgreSQL

> [!NOTE]
>
> **Настройка аналога из реестра Минцифры**
>
> Если вместо PostgreSQL вы используете аналог из реестра Минцифры, для инструкции по его настройке обратитесь к официальной документации этого сервиса.

1.  Разместите кластер PostgreSQL с доменным именем `catalog-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
    
2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
    
3.  Создайте пользователя базы данных и установите пароль для него:
    
    ```sql
    create user dbuser_catalog password '650D7AmZjSR1dkNa';
    ```
    
4.  Создайте базу данных, принадлежащую этому пользователю:
    
    ```sql
    create database onpremise_catalog owner dbuser_catalog;
    ```
    
5.  Установите необходимое внешнее расширение [PostGIS](https://postgis.net/documentation/getting_started/#installing-postgis) для PostgreSQL.
    
    Вы можете получить расширение из репозитория, в котором оно доступно в виде готовых пакетов. Например, для дистрибутивов на базе Debian/Ubuntu установка выполняется командами:
    
    ```bash
    sudo apt install postgresql-15-postgis-3
    sudo apt install postgis
    ```
    
6.  Включите требуемое расширение для базы данных:
    
    ```sql
    \c onpremise_catalog
    
    create schema extensions;
    grant usage on schema extensions to public;
    grant execute on all functions in schema extensions to public;
    alter default privileges in schema extensions grant execute on functions to public;
    alter default privileges in schema extensions grant usage on types to public;
    create extension if not exists plpgsql with schema pg_catalog;
    create extension if not exists postgis with schema extensions;
    ```
    

### Создайте API-ключ

Наличие ключа проверяется перед установкой Catalog APIs. При первой установке сервиса API-ключей создаётся партнёр по умолчанию, безлимитная подписка и API-ключ. См. подробнее в разделе [Создайте API-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#create-api-key).

В список доступных сервисов для ключа должны быть включены API поиска: см. инструкцию [Настройка сервисов в ключе](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#managing-services).

## 3\. Установите сервисы поиска

### Миграция с предыдущей версии Search API

Если у вас установлены API поиска и вы хотите перейти на Search API v8:

1.  [Установите Search API v8](#install-search-api-v8).
    
2.  Обновите конфигурацию Catalog API: в файле `values-catalog.yaml` для параметра `search.url` укажите значение `http://search-api-v8`:
    
    ```yaml
    search:
      url: http://search-api-v8
    ```
    
3.  [Проверьте работоспособность сервисов](#test).
    
4.  Если сервисы работают корректно, удалите Search API предыдущей версии:
    
    ```bash
    helm uninstall search-api
    ```
    

### Первичная установка API поиска

#### Установите сервис Search API v8

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/search-api-v8/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-search-api-v8.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > dgctlStorage:
    >   host: artifacts.example.com
    >   secure: true
    >   bucket: onpremise-artifacts
    >   accessKey: AKIAIOSFODNN7EXAMPLE
    >   secretKey: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    >   manifest: manifests/search-api-v8/1640661259.json
    >   region: ''
    > 
    > unisearcher:
    >   resources:
    >     requests:
    >       cpu: 1400m
    >       memory: 5500Mi
    >     limits:
    >       cpu: 6000m
    >       memory: 7500Mi
    > 
    > head:
    >   head:
    >     resources:
    >       requests:
    >         cpu: 900m
    >         memory: 4600Mi
    >       limits:
    >         cpu: 2000m
    >         memory: 8Gi
    >   envoy:
    >     resources:
    >       requests:
    >         cpu: 200m
    >         memory: 128Mi
    >       limits:
    >         cpu: 800m
    >         memory: 512Mi
    > 
    > ingressRouter:
    >   enabled: true
    >   resources:
    >     requests:
    >       cpu: 1
    >       memory: 400Mi
    >     limits:
    >       cpu: 2
    >       memory: 2Gi
    > 
    > segmentDetector:
    >   enabled: true
    >   resources:
    >     requests:
    >       cpu: 1
    >       memory: 4000Mi
    >     limits:
    >       cpu: 2
    >       memory: 6Gi
    > 
    > indexer:
    >   resources:
    >     requests:
    >       cpu: 500m
    >       memory: 2Gi
    >     limits:
    >       cpu: 4000m
    >       memory: 16Gi
    > 
    > controller:
    >   resources:
    >     requests:
    >       cpu: 100m
    >       memory: 50Mi
    >     limits:
    >       cpu: 200m
    >       memory: 1Gi
    > 
    > filesStorage:
    >   resources:
    >     requests:
    >       cpu: 500m
    >       memory: 2Gi
    >     limits:
    >       cpu: 8000m
    >       memory: 4Gi
    > 
    > dataAdapter:
    >   resources:
    >     requests:
    >       cpu: 100m
    >       memory: 500Mi
    >     limits:
    >       cpu: 200m
    >       memory: 1Gi
    > 
    > ingress:
    >   enabled: true
    >   className: nginx
    >   hosts:
    >     - host: search-api-v8.example.com
    >       paths:
    >         - path: /
    >           pathType: Prefix
    > 
    > customCAs:
    >   bundle: ''
    >   # bundle: |
    >   #   -----BEGIN CERTIFICATE-----
    >   #   ...
    >   #   -----END CERTIFICATE-----
    >   certsPath: ''
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `dgctlStorage`: настройки доступа к хранилищу артефактов установки.
        
        -   `host`: endpoint S3-совместимого хранилища артефактов установки в формате `HOST:PORT`.
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
        -   `bucket`: имя бакета S3.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `manifest`: путь до файла с манифестом в формате `manifests/search-api-v8/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
    -   `unisearcher.resources`: настройки вычислительных ресурсов для сервиса Unisearcher. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `head.head.resources`: настройки вычислительных ресурсов для основного контейнера сервиса Head. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `head.envoy.resources`: настройки вычислительных ресурсов для Envoy в поде Head. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `ingressRouter.enabled`: включить компонент IngressRouter — точку входа для внешних запросов.
        
    -   `ingressRouter.resources`: настройки вычислительных ресурсов для сервиса IngressRouter. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `segmentDetector.enabled`: включить компонент SegmentDetector — сервис определения местоположения.
        
    -   `segmentDetector.resources`: настройки вычислительных ресурсов для сервиса SegmentDetector. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `indexer.resources`: настройки вычислительных ресурсов для сервиса Indexer. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `controller.resources`: настройки вычислительных ресурсов для сервиса Controller. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `filesStorage.resources`: настройки вычислительных ресурсов для сервиса FilesStorage. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `dataAdapter.resources`: настройки вычислительных ресурсов для сервиса DataAdapter. Чтобы узнать рекомендуемые значения, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). **URL, указанный в параметре `ingress.hosts[0].host`, должен быть доступен извне вашего кластера Kubernetes.**
        
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait --timeout 7200s --values ./values-search-api-v8.yaml search-api-v8 2gis-on-premise/search-api-v8
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    

#### Установите сервис Catalog APIs

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/catalog-api/README.md).
    
    > [!NOTE]
    > 
    > **Настройка импорта данных**
    > 
    > Вы можете настроить процесс [импорта новых данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle#importing-data) для Catalog APIs. За это отвечают настройки группы `importer` конфигурационного файла (см. ниже).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-catalog.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > dgctlStorage:
    >   host: artifacts.example.com
    >   secure: true
    >   bucket: onpremise-artifacts
    >   accessKey: AKIAIOSFODNN7EXAMPLE
    >   secretKey: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    >   manifest: manifests/catalog-api/1640661259.json
    >   region: ''
    >   verifySsl: true
    > 
    > api:
    >   postgres:
    >     host: catalog-postgresql.storage.example.local
    >     port: 5432
    >     name: onpremise_catalog
    >     username: dbuser_catalog
    >     password: 650D7AmZjSR1dkNa
    >   ingress:
    >     enabled: true
    >     className: nginx
    >     hosts:
    >       - host: catalog-api.example.com
    >         paths:
    >           - path: /
    >             pathType: Prefix
    >     tls: []
    >     # - hosts:
    >     #   - catalog-api.example.com
    >     #   secretName: secret.tls
    > 
    > search:
    >   url: http://search-api-v8-ingress-router:9092
    > 
    > keys:
    >   url: http://keys-service-api
    >   token: CATALOG_APIS_TOKEN
    > 
    > stat:
    >   url: 'http://stat-receiver'
    >   enabled: false
    >   request:
    >     enabled: false
    >   search:
    >     enabled: false
    > 
    > importer:
    >   postgres:
    >     host: catalog-postgresql.storage.example.local
    >     port: 5432
    >     name: onpremise_catalog
    >     username: dbuser_catalog
    >     password: 650D7AmZjSR1dkNa
    >     schemaSwitchEnabled: true
    >   cleaner:
    >     enabled: true
    >     versionLimit: 2
    > 
    > license:
    >   url: 'https://license'
    >   requestTimeout: 1s
    > 
    > customCAs:
    >   bundle: ''
    >   # bundle: |
    >   #   -----BEGIN CERTIFICATE-----
    >   #   ...
    >   #   -----END CERTIFICATE-----
    >   certsPath: ''
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `dgctlStorage`: настройки доступа к хранилищу артефактов установки.
        
        -   `host`: endpoint S3-совместимого хранилища артефактов установки в формате `HOST:PORT`.
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
        -   `bucket`: имя бакета S3.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `manifest`: путь до файла с манифестом в формате `manifests/catalog-api/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
        -   `verifySsl`: включить ли проверку SSL-сертификатов при подключении к `dgctlStorage.host` по HTTPS. Значение по умолчанию: `true`.
    -   `api.postgres`: настройки доступа к серверу PostgreSQL.
        
        -   `host`: имя хоста или IP-адрес сервера.
        -   `port`: порт, на котором слушает сервер.
        -   `name`: имя базы данных.
        -   `username`: имя пользователя.
        -   `password`: пароль пользователя.
    -   `api.ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
    -   `search`: настройки доступа к сервису Search API v8.
        
        -   `url`: URL сервиса. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
    -   `keys`: настройки сервиса ключей.
        
        -   `url`: URL сервиса. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
        -   `token`: сервисный токен для сохранения статистики использования (см. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys)).
    -   `stat`: настройки взаимодействия с сервисом сбора статистики.
        
        -   `url`: URL сервиса сбора статистики.
        -   `enabled`: включите, чтобы отправлять статистику использования ключей.
        -   `request.enabled`: включите, чтобы отправлять статистику по запросам к API.
        -   `search.enabled`: включите, чтобы отправлять данные по поисковым запросам.
    -   `importer`: настройки процесса [импорта](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle#importing-data) (Kubernetes Importer job). Импорт новых наборов данных происходит, только если для указанного манифеста не происходил импорт ранее.
        
        -   `postgres`: настройки доступа к серверу PostgreSQL для импорта новых данных об объектах.
            
            -   `host`: имя хоста или IP-адрес сервера.
            -   `port`: порт, на котором слушает сервер.
            -   `name`: имя базы данных.
            -   `username`: имя пользователя.
            -   `password`: пароль пользователя.
            -   `schemaSwitchEnabled`: разрешить ли работу со схемами.
                -   `true`: каждый импорт данных происходит в новую схему, возможно переключение на старые схемы и их очистка.
                -   `false`: создание новых схем и очистка базы производятся администратором вручную.
            
            Подробнее см. в разделе [Обновление сервиса Catalog APIs](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/search#update-catalog-apis).
            
        -   `cleaner`: настройки автоматического удаления старых наборов данных.
            
            -   `enabled`: включено ли автоматическое удаление старых наборов данных. Подробнее см. в разделе [Обновление сервиса Catalog APIs](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/search#update-catalog-apis).
            -   `versionLimit`: количество старых наборов данных, которые нужно хранить.
            
            См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle) для получения дополнительной информации о работе процесса импорта.
            
    -   `license`: настройки [сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license).
        
        -   `url`: URL-адрес сервиса лицензий. Пример: `https://license`.
        -   `requestTimeout`: таймаут запросов к сервису лицензий.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait --timeout 7200s --values ./values-catalog.yaml catalog-api 2gis-on-premise/catalog-api
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    Если в конфигурационном файле были указаны настройки `importer`, то при установке сервиса проверяется наличие данных в базе и при необходимости происходит импорт этих данных в PostgreSQL. Затем Helm выполняет установку самого сервиса.
    

## 4\. Проверьте работоспособность установленных сервисов

Чтобы проверить работу установленных сервисов:

1.  Дождитесь, пока все поды перейдут в статус `Ready`:
    
    ```bash
    kubectl get pod -n <namespace>
    ```
    
2.  Отправьте тестовый поисковый запрос:
    
    ```bash
    curl 'catalog-api.example.com/3.0/items/geocode?key=API_KEY&q=City'
    ```
    
    Где:
    
    -   `API_KEY` — значение созданного ключа.
    -   `City` — имя города, о котором вы хотите найти информацию.

При успешной установке сервис вернёт список результатов поиска в формате JSON.

## Что дальше?

-   Ознакомьтесь с документацией API для работы с поиском:
    
    -   [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview),
    -   [Geocoder API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/overview),
    -   [Suggest API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/suggest/overview),
    -   [Categories API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/categories/overview),
    -   [Regions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/regions/overview).
-   Узнайте, как [обновить API для работы с поиском](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/search).
    
-   Установите другие продукты программного комплекса 2ГИС:
    
    -   [API для работы с картами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps),
    -   [API для работы с навигацией](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi),
    -   [2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation),
    -   [2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation),
    -   [мобильный SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-msdk),
    -   [прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy),
    -   [Менеджер Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm).
-   Изучите рекомендации по [обслуживанию системы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/administering).
