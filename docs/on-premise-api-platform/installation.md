# Установка API-платформы

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation

Чтобы установить API-платформу:

1.  [Подготовьтесь к установке](#preparation).
2.  [Установите сервис лицензий](#install-license).
3.  [Установите сервис API-ключей](#install-keys).
4.  [Установите Менеджер Платформы](#install-pm).
5.  [Установите Styles API](#install-styles).
6.  [Установите Platform ID](#install-platform-id).
7.  [Установите сервис сбора статистики](#install-stat).
8.  [Установите прокси для API пробок](#install-traffic-proxy).
9.  [Установите API карт](#install-maps).
10.  [Установите API поиска](#install-search).
11.  [Установите API навигации](#install-navi).
12.  [Установите мобильный SDK](#install-msdk).

> [!NOTE]
>
> **Пароли и ключи приведены для примера**
>
> При реальной установке используйте более сложные и надёжные пароли.

## 1\. Подготовка к установке

### 1.1. Подготовьте сетевую инфраструктуру

Рекомендуемая инфраструктура для работы сервисов программного комплекса 2ГИС состоит из публичной и приватной сетей. В таблице ниже описан пример такой инфраструктуры с доменами `example.com` и `example.local`. Все компоненты должны быть развёрнуты в одном кластере Kubernetes, управляемом с хоста `example.com`.

| Компонент инфраструктуры | Кто должен иметь доступ | Тип сети | Домены, используемые в документации |
| --- | --- | --- | --- |
| Инфраструктура доставки артефактов | Администратор инфраструктуры | Публичная | `example.com`  <br>`example-external.com`  <br>`example-internal.com` |
| Реестр Docker для хранения образов сервисов | Утилита 2GIS CLI с хоста `example.com` | Публичная | `docker.registry.example.com` |
| Хранилище артефактов установки | Утилита 2GIS CLI с хоста `example.com` | Публичная | `artifacts.example.com` |
| Фронтенды сервисов | Приложения и конечные пользователи в приватной сети | Приватная | `*.example.com` |
| Бэкенды сервисов | Другие сервисы и хранилища из всех подов кластера Kubernetes | Приватная | `*.example.local` |
| Хранилища данных | Другие сервисы и хранилища из всех подов кластера Kubernetes | Приватная | `*.storage.example.local` |

![deployment-guide-networks](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/deployment-guide-networks.png)

> [!NOTE]
>
> **Настройка доступа к реестру Docker**
>
> Если для развёртывания продукта используется Managed Kubernetes (Kubernetes as a Service), убедитесь, что доступ к реестру Docker настроен с использованием протокола HTTPS и сертификата, подписанного доверенным центром сертификации (например, Let’s Encrypt).

### 1.2. Добавьте Helm-репозиторий

Для установки каждого продукта 2ГИС используется Helm-чарт из [репозитория программного комплекса 2ГИС](https://github.com/2gis/on-premise-helm-charts/).

#### В контуре с доступом к интернету

Добавьте репозиторий программного комплекса 2ГИС на хосте, с которого будут устанавливаться продукты. В примере выше это хост `example.com`.

1.  Установите в кластер менеджер пакетов Helm. Для этого используйте [официальные инструкции по установке](https://helm.sh/docs/intro/install/).
    
2.  Добавьте репозиторий с Helm-чартами 2ГИС:
    
    ```bash
    helm repo add 2gis-on-premise https://2gis.github.io/on-premise-helm-charts
    helm repo update
    ```
    
3.  Проверьте, что Helm и репозиторий установлены верно:
    
    ```bash
    helm search repo 2gis-on-premise
    ```
    
    Если вывод команды содержит непустой список чартов, то всё настроено корректно.
    

#### В контуре без доступа к интернету

Если вы устанавливаете сервисы в закрытом контуре без доступа к интернету, предварительно скачайте Helm-чарты 2ГИС на хосте с доступом в интернет и перенесите их на хост, с которого будут устанавливаться продукты.

Скачанные чарты можно использовать одним из способов:

-   устанавливать сервисы напрямую из tgz-архивов чартов;
-   загрузить чарты в ваш реестр Docker и устанавливать сервисы из него.

Примеры команд ниже приведены для оболочки `bash`.

1.  Подготовьте данные:
    
    | Данные | Пример значения | Где получить |
    | --- | --- | --- |
    | Версии компонентов поставки | `core: <core-version>`  <br>`api-platform: <api-platform-version>` | Блок `components` в файле `dgctl-config.yaml`: см. [Конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config). |
    | Список Helm-чартов поставки | `license`, `keys`, `catalog-api` и т. д. | Определяется набором приобретённых сервисов. |
    | Адрес вашего реестра Docker (только для установки из реестра) | `docker.registry.example.com` | См. [Подготовка сетевой инфраструктуры](#prepare-network-infrastructure). |
    | Имя пользователя и пароль для доступа к реестру Docker (только для установки из реестра) | `registry` / `DOCKERregistryP@ssW0rd` | См. [настройку хоста реестра Docker](#configure-host-registry). |
    
2.  Убедитесь, что на хосте с доступом в интернет и на хосте, с которого будут устанавливаться продукты, установлен Helm версии 3.8 или выше. Поддержка OCI-реестров, из которых скачиваются чарты, появилась в этой версии.
    
3.  На хосте с доступом в интернет скачайте Helm-чарты:
    
    1.  Задайте версии компонентов и списки чартов. Каждый список соответствует одному компоненту поставки, поэтому версия компонента применяется ко всем его чартам:
        
        ```bash
        # Версия компонента core. Должна совпадать со значением core.version в блоке components файла dgctl-config.yaml
        export CORE_VERSION="<core-version>"
        # Версия компонента api-platform. Должна совпадать со значением api-platform.version в блоке components
        export PLATFORM_VERSION="<api-platform-version>"
        # Версия компонента pro (2ГИС Про). Должна совпадать со значением pro.version в блоке components
        export PRO_VERSION="<pro-version>"
        # Версия компонента citylens (2ГИС Ситискан). Должна совпадать со значением citylens.version в блоке components
        export CITYLENS_VERSION="<citylens-version>"
        
        # Чарты компонента core: сервисы лицензий и API-ключей
        export CORE_CHARTS="license keys"
        # Чарты компонента api-platform: перечислите только те, что входят в вашу поставку
        export PLATFORM_CHARTS="catalog-api mapgl-js-api navi-back search-api tiles-api ..."
        # Чарты компонента pro
        export PRO_CHARTS="pro-api pro-ui"
        # Чарты компонента citylens
        export CITYLENS_CHARTS="citylens citylens-routes-ui"
        ```
        
        Если компонент не входит в вашу поставку, оставьте для него пустой список чартов.
        
    2.  Скачайте чарты из публичного реестра `ghcr.io`. Чарты 2ГИС доступны для чтения без авторизации, поэтому входить в реестр не требуется. Параметр `--version` фиксирует версию чарта: если его не указать, будет скачана последняя доступная версия.
        
        ```bash
        for chart in $CORE_CHARTS; do
          helm pull "oci://ghcr.io/2gis/charts/$chart" \
            --version "$CORE_VERSION"
        done
        
        for chart in $PLATFORM_CHARTS; do
          helm pull "oci://ghcr.io/2gis/charts/$chart" \
            --version "$PLATFORM_VERSION"
        done
        
        for chart in $PRO_CHARTS; do
          helm pull "oci://ghcr.io/2gis/charts/$chart" \
            --version "$PRO_VERSION"
        done
        
        for chart in $CITYLENS_CHARTS; do
          helm pull "oci://ghcr.io/2gis/charts/$chart" \
            --version "$CITYLENS_VERSION"
        done
        ```
        
        В текущей директории появятся архивы `<chart>-<version>.tgz`.
        
    3.  Проверьте, что количество архивов совпадает с количеством чартов в списках:
        
        ```bash
        ls *.tgz | wc -l
        ```
        
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии чартов должны совпадать с версиями компонентов в файле `dgctl-config.yaml`. При установке сервисов не изменяйте параметр `image.tag` в файлах `values.yaml`.
    
4.  Перенесите полученные tgz-архивы на хост без доступа к интернету, с которого будут устанавливаться продукты.
    
5.  Подготовьте чарты к установке сервисов одним из способов:
    
    #### Из tgz-архивов
    
    При установке сервисов по инструкциям 2ГИС в командах `helm upgrade --install` вместо имени чарта из репозитория (например, `2gis-on-premise/keys`) укажите путь до tgz-архива. Параметр `--version` в этом случае не требуется: версия чарта определяется архивом.
    
    **Пример** для сервиса API-ключей:
    
    ```bash
    helm upgrade --install --atomic --wait-for-jobs \
       --values ./values-keys.yaml \
       keys ./keys-<core-version>.tgz
    ```
    
    Здесь `<core-version>` — версия, с которой был скачан архив `keys-<core-version>.tgz`.
    
    #### Из вашего реестра Docker
    
    Helm может работать с реестром Docker, который соответствует [спецификации OCI](https://helm.sh/docs/topics/registries/).
    
    1.  На хосте, с которого будут устанавливаться продукты, задайте те же переменные с версиями компонентов и списками чартов, что и при скачивании чартов (см. шаг 3), а также параметры реестра:
        
        ```bash
        # Адрес реестра Docker в формате HOST или HOST:PORT, без схемы oci:// или https://
        export REGISTRY_HOST="docker.registry.example.com"
        # Пользователь с правами на чтение и запись в реестр: права на запись нужны для загрузки чартов
        export REGISTRY_USER="registry"
        # Пароль этого пользователя
        export REGISTRY_PASSWORD="DOCKERregistryP@ssW0rd"
        # Флаг для реестра, работающего по HTTP (--plain-http) или с самоподписанным сертификатом (--insecure-skip-tls-verify).
        # Если реестр работает по HTTPS с доверенным сертификатом, оставьте значение пустым
        export REGISTRY_INSECURE=""
        ```
        
        Значение `REGISTRY_INSECURE` подставляется в команды как отдельный флаг. Пустое значение не влияет на выполнение команд.
        
    2.  Авторизуйтесь в реестре:
        
        ```bash
        helm registry login "$REGISTRY_HOST" \
           --username "$REGISTRY_USER" \
           --password "$REGISTRY_PASSWORD"
        ```
        
    3.  Загрузите чарты в реестр:
        
        ```bash
        for chart in $CORE_CHARTS; do
        helm push "$chart-$CORE_VERSION.tgz" \
           "oci://$REGISTRY_HOST/charts" \
           $REGISTRY_INSECURE
        done
        
        for chart in $PLATFORM_CHARTS; do
           helm push "$chart-$PLATFORM_VERSION.tgz" \
              "oci://$REGISTRY_HOST/charts" \
              $REGISTRY_INSECURE
        done
        
        for chart in $PRO_CHARTS; do
           helm push "$chart-$PRO_VERSION.tgz" \
              "oci://$REGISTRY_HOST/charts" \
              $REGISTRY_INSECURE
        done
        
        for chart in $CITYLENS_CHARTS; do
           helm push "$chart-$CITYLENS_VERSION.tgz" \
              "oci://$REGISTRY_HOST/charts" \
              $REGISTRY_INSECURE
        done
        ```
        
    4.  Проверьте, что чарты доступны в реестре. Например, для чарта сервиса API-ключей:
        
        ```bash
        helm show chart "oci://$REGISTRY_HOST/charts/keys" \
           --version "$CORE_VERSION" \
           $REGISTRY_INSECURE
        ```
        
    5.  При установке сервисов по инструкциям 2ГИС в командах `helm upgrade --install` вместо имени чарта из репозитория (например, `2gis-on-premise/keys`) укажите адрес чарта в реестре с префиксом `oci://`.
        
        **Пример** для сервиса API-ключей:
        
        ```bash
        helm upgrade --install --atomic --wait-for-jobs \
           --values ./values-keys.yaml \
           keys "oci://$REGISTRY_HOST/charts/keys" \
           --version "$CORE_VERSION" \
           $REGISTRY_INSECURE
        ```
        

##### Возможные ошибки

| Ошибка | Причина и решение |
| --- | --- |
| `manifest unknown` или `not found` при выполнении `helm pull` | В параметре `--version` указана версия, которой нет в реестре. Сверьте значение с блоком `components` в файле `dgctl-config.yaml` и с номерами версий компонентов в разделах релизов: см. [Конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config). |
| `x509: certificate signed by unknown authority` | Реестр использует самоподписанный сертификат. Добавьте сертификат центра сертификации (CA) в доверенные или укажите флаг `--insecure-skip-tls-verify`. |
| `http: server gave HTTP response to HTTPS client` | Реестр работает по HTTP. Укажите флаг `--plain-http`. |
| Под не запускается, в событиях пода указан статус `ImagePullBackOff` | Не создан секрет Kubernetes `onpremise-registry-creds`. См. [Создайте секрет Kubernetes для доступа к реестру Docker](#create-secret). |

### 1.3. Получите артефакты установки

#### Настройте хосты

Пример архитектуры хостов On-Premise:

![Архитектура хостов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/hosts-architecture-ru.svg)

##### docker.registry.example.com

Этот хост будет обслуживать реестр Docker. Хост должен быть доступен в публичной сети: см. [Подготовка сетевой инфраструктуры](#prepare-network-infrastructure).

Чтобы настроить хост:

1.  Установите операционную систему.
    
2.  Установите реестр Docker.
    
    Реестр должен быть доступен по адресу `https://docker.registry.example.com/`.
    
    Кластер Kubernetes должен доверять этому реестру и иметь возможность скачивать образы из него. Для этого реестр должен быть настроен с корректным HTTPS-сертификатом.
    
3.  Настройте аутентификацию в реестре по имени пользователя и паролю.
    
    **Пример:**
    
    -   Имя пользователя: `registry`.
    -   Пароль: `DOCKERregistryP@ssW0rd`.

##### artifacts.example.com

Этот хост будет обслуживать S3-совместимое хранилище артефактов установки. Хост должен быть доступен в публичной сети: см. [Подготовка сетевой инфраструктуры](#prepare-network-infrastructure).

Чтобы настроить хост:

1.  Установите операционную систему.
    
2.  Установите подходящее для ваших задач S3-совместимое хранилище. Рекомендуется использовать Ceph.
    
    Хранилище должно быть доступно по адресу `https://artifacts.example.com/`.
    
3.  В установленном хранилище создайте бакет `onpremise-artifacts` нужного размера.
    
4.  Назначьте бакету сервисный аккаунт с правами на чтение и запись.
    
    Для этого сервисного аккаунта сгенерируйте ключ, с помощью которого можно получить доступ к бакету.
    
    **Пример:**
    
    -   Идентификатор ключа: `AKIAIOSFODNN7EXAMPLE`.
    -   Секрет ключа: `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY`.

##### example.com

Этот хост будет обслуживать утилиту [2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview). Хост должен быть доступен в публичной сети: см. [Подготовка сетевой инфраструктуры](#prepare-network-infrastructure).

Чтобы настроить хост:

1.  Установите операционную систему.
    
2.  Установите Docker Engine.
    
3.  Убедитесь, что хост может подключаться к ранее настроенным сервисам:
    
    -   `https://docker.registry.example.com/`
    -   `https://artifacts.example.com/`

Теперь вы можете [загрузить артефакты установки](#fetch-artifacts).

Если один хост не может обеспечить одновременный доступ к публичной сети, реестру Docker и S3-совместимому хранилищу, настройте два хоста:

-   `example-external.com` — с доступом в публичную сеть;
-   `example-internal.com` — с доступом к `https://docker.registry.example.com/` и `https://artifacts.example.com/`.

После этого вы можете [загрузить артефакты установки с использованием двух хостов](#fetch-artifacts).

#### Загрузите артефакты установки

Процесс может быть запущен как на одном хосте с доступом к реестру Docker, S3-совместимому хранилищу и публичной сети, так и на двух отдельных хостах с разными доступами. Выполните следующие действия в зависимости от выбранной конфигурации хостов.

> [!WARNING]
>
> **предупреждение**
>
> Для загрузки артефактов установки используется [утилита 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview). Перед запуском утилиты убедитесь, что у вашего пользователя есть права на запуск Docker без использования `sudo`. В обратном случае возникнут ошибки загрузки.

#### Использование одного хоста

1.  Зайдите по SSH на хост `example.com`.
    
2.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config).
    
    > [!NOTE]
    > 
    > **dgctl-config.yaml**
    > 
    > ```yaml
    > key: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > log-format: json
    > 
    > storage:
    >   type: s3
    >   host: artifacts.example.com
    >   bucket: onpremise-artifacts
    >   access-key: AKIAIOSFODNN7EXAMPLE
    >   secret-key: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    > 
    > docker:
    >   registry:
    >     username: registry
    >     password: DOCKERregistryP@ssW0rd
    >     server-address: https://docker.registry.example.com
    >     image-prefix: /
    > 
    > # Для утилиты версии 3
    > components:
    >   core:
    >     version: <core-version>
    >   api-platform:
    >     version: <api-platform-version>
    > ```
    
3.  Загрузите артефакты установки в файловую систему с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview):
    
    ```bash
    docker run --rm \
       -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
       -v /var/run/docker.sock:/var/run/docker.sock \
       -v $(pwd)/values:/values \
       --user $(id -u):$(id -g) \
       2gis/dgctl:3 \
       pull --config=/dgctl-config.yaml --apps-to-registry --generate-values
    ```
    
    Загрузка артефактов может занять длительное время. Когда процесс завершится, в консольном выводе команды будет указан путь к файлам манифестов для всех компонентов. Пример: `manifests/<компонент>/1640661259.json`.
    
    При использовании флага `--generate-values` файл с параметрами конфигурации `general.yaml` будет сгенерирован и размещён в локальной директории, которая указана в аргументе `-v <путь>:/values/<компонент>/` (в примере: `-v $(pwd)/values:/values`). Если не указать путь, файл удалится после запуска утилиты.
    
    > [!NOTE]
    > 
    > **Особенности версий 2GIS CLI**
    > 
    > Если вы используете:
    > 
    > -   утилиту 2GIS CLI версии 2 — дополнительно укажите параметр `--version` с нужной версией программного комплекса On-Premise;
    > -   утилиту 2GIS CLI версии 3.6 и выше — использовать аргумент `-v /var/run/docker.sock:/var/run/docker.sock` не требуется.
    > 
    > Подробнее см. в [Справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/help).
    

#### Использование двух хостов с разными доступами

При использовании двух хостов загрузите артефакты установки с серверов обновления 2ГИС и перенесите их в S3-совместимое хранилище. Для этого вы можете использовать утилиту 2GIS CLI (рекомендуется) или другой клиент для работы с S3.

1.  Зайдите по SSH на хост `example-external.com`.
    
2.  Создайте директорию для скачивания артефактов установки. Вы можете сохранить путь к ней в переменной окружения `COPY_DIR`. Например:
    
    ```bash
    COPY_DIR=/mnt/dgctl-source
    ```
    
3.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config).
    
    > [!NOTE]
    > 
    > **dgctl-config.yaml**
    > 
    > ```yaml
    > key: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > log-format: json
    > 
    > storage:
    >   type: fs
    >   directory: /data
    > 
    > # Для утилиты версии 3
    > components:
    >   core:
    >     version: <core-version>
    >   api-platform:
    >     version: <api-platform-version>
    > ```
    
4.  Загрузите артефакты установки в файловую систему с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview):
    
    ```bash
    docker run --rm \
       -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
       -v $COPY_DIR:/data \
       -v $(pwd)/values:/values \
       --user $(id -u):$(id -g) \
       2gis/dgctl:3 \
       pull --config=/dgctl-config.yaml --generate-values
    ```
    
    Загрузка артефактов может занять длительное время. Когда процесс завершится, в консольном выводе команды будет указан путь к файлам манифестов для всех компонентов. Пример: `manifests/<компонент>/1640661259.json`.
    
    При использовании флага `--generate-values` файлы с параметрами конфигурации `general.yaml` будут сгенерированы для каждого компонента и размещены в локальной директории, которая указана в аргументе `-v <путь>:/values/<компонент>/` (в примере: `-v $(pwd)/values:/values`). Если не указать путь, файлы удалятся после запуска утилиты.
    
    > [!NOTE]
    > 
    > **Использование 2GIS CLI версии 2**
    > 
    > Если вы используете утилиту 2GIS CLI версии 2, дополнительно укажите параметр `--version` с нужной версией программного комплекса On-Premise. Подробнее см. в [Справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/help).
    
5.  Перенесите директорию `COPY_DIR` с `example-external.com` на `example-internal.com`.
    
6.  Зайдите по SSH на хост `example-internal.com`.
    
7.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config).
    
    > [!NOTE]
    > 
    > **dgctl-config.yaml**
    > 
    > ```yaml
    > key: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > log-format: json
    > 
    > storage:
    >   type: s3
    >   host: artifacts.example.com
    >   bucket: onpremise-artifacts
    >   access-key: AKIAIOSFODNN7EXAMPLE
    >   secret-key: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    > 
    > docker:
    >   registry:
    >     username: registry
    >     password: DOCKERregistryP@ssW0rd
    >     server-address: https://docker.registry.example.com
    >     image-prefix: /
    > 
    > # Для утилиты версии 3
    > components:
    >   core:
    >     version: <core-version>
    >   api-platform:
    >     version: <api-platform-version>
    > ```
    
8.  Загрузите артефакты установки в реестр Docker и S3-совместимое хранилище с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview):
    
    ```bash
    docker run --rm \
       -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
       -v $COPY_DIR:/dgctl-source \
       -v /var/run/docker.sock:/var/run/docker.sock \
       --user $(id -u):$(id -g) \
       2gis/dgctl:3 \
       restore --config=/dgctl-config.yaml --from-dir=/dgctl-source --apps-to-registry
    ```
    
    > [!NOTE]
    > 
    > **Использование утилиты версии 3.6 и выше**
    > 
    > Если вы используете утилиту 2GIS CLI версии 3.6 и выше, использовать аргумент `-v /var/run/docker.sock:/var/run/docker.sock` не требуется.
    

#### Создайте секрет Kubernetes для доступа к реестру Docker

Этот секрет нужен, чтобы Helm, с помощью которого устанавливаются сервисы программного комплекса 2ГИС, мог получить доступ к Docker-образам, которые находятся в реестре. Без такого секрета любая операция, связанная с реестром, завершится неудачей.

**Пример:**

```bash
kubectl create secret docker-registry onpremise-registry-creds \
    --docker-server=docker.registry.example.com \
    --docker-username=registry \
    --docker-password=DOCKERregistryP@ssW0rd
```

## 2\. Установка сервиса лицензий

### 2.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture);
    -   [системными требованиями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements) к программному обеспечению и вычислительным ресурсам.
2.  Убедитесь, что выполнены [подготовительные шаги](#preparation).
    
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Значение | Как получить значение |
    | --- | --- | --- |
    | Ключ лицензии на программный комплекс 2ГИС | `DEMO-KEY-DGCTL-AAAAAA-BBBBBB` | См. [Подготовка к установке](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/preparation) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Инфраструктура доставки артефактов | `example.com`  <br>`example-external.com`  <br>`example-internal.com` | См. [Получение артефактов установки](#configure-host-dgctl) |
    | Имя бакета для хранения артефактов | `onpremise-artifacts` | См. [Получение артефактов установки](#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Имя пользователя для реестра Docker | `registry` | См. [Получение артефактов установки](#artifacts) |
    | Пароль для реестра Docker | `DOCKERregistryP@ssW0rd` | См. [Получение артефактов установки](#artifacts) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в [Helm-чарте](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/license/values.yaml). Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    

> [!NOTE]
>
> **Используйте подходящий чарт**
>
> Содержание Helm-чарта, описанное в этом разделе, актуально для последней версии базовых сервисов (см. [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core)). Чтобы изучить параметры для предыдущих версий, откройте [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/license/values.yaml) и в списке тегов слева выберите тег `Core-<версия>`.

### 2.2. Установите сервис лицензий

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/license/README.md). Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-license.yaml**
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
    >   region: ''
    > 
    > license:
    >   type: ''
    >   retryPeriod: 30s
    >   softBlockPeriod: 2w
    > 
    >   internet:
    >     apiKey: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    >     endpoint: https://datagateway.api.2gis.com
    >     updatePeriod: 15m
    >     timeout: 30s
    > 
    > persistence:
    >   host: artifacts.example.com
    >   secure: true
    >   region: ''
    >   bucket: onpremise-artifacts
    >   root: 'license_state'
    >   accessKey: AKIAIOSFODNN7EXAMPLE
    >   secretKey: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    > 
    > tpm:
    >   mountTPMDevice: false
    >   pvcBind:
    >     enable: false
    >     storageClassName: ''
    > 
    > customCAs:
    >   bundle: ''
    >   # bundle: |
    >   #   -----BEGIN CERTIFICATE-----
    >   #   ...
    >   #   -----END CERTIFICATE-----
    >   certsPath: ''
    > 
    > affinity: {}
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
        -   `region`: регион S3-совместимого хранилища.
    -   `license`: настройки сервиса лицензий.
        
        -   `type`: тип лицензии (не версия). Скопируйте цифровое значение из файла `values/general.yaml`, который генерируется автоматически на этапе [загрузки артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts). Не изменяйте это значение вручную.
            
        -   `retryPeriod`: через какой период времени повторить проверку лицензии, если предыдущая проверка не удалась.
            
        -   `softBlockPeriod`: за какой период времени появляется уведомление об истечении срока лицензии. Поддерживаются дополнительные единицы измерения времени: `d` для дней и `w` для недель.
            
        -   `internet`: настройки для [онлайн-лицензирования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced#online). **Только для типа лицензии `4`** (`license.type: 4`). Тип лицензии — это цифровое значение из файла `values/general.yaml`, который генерируется автоматически на этапе [загрузки артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts).
            
            -   `apiKey`: API-ключ для доступа к серверу лицензий 2ГИС.
            -   `endpoint`: endpoint сервера лицензий 2ГИС.
            -   `updatePeriod`: интервал, с которым сервис лицензий запрашивает лицензию. Значение по умолчанию: `15m`.
            -   `timeout`: таймаут запроса к серверу лицензий. Значение по умолчанию: `30s`.
    -   `persistence`: настройки доступа к хранилищу для состояний сервиса лицензий.
        
        -   `host`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
            
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
            
        -   `region`: регион S3-совместимого хранилища.
            
        -   `bucket`: имя бакета S3.
            
        -   `root`: корневая директория бакета S3, в которой будут храниться файлы состояния.
            
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
            
        -   `secretKey`: секретный ключ для доступа к бакету S3.
            
            > [!WARNING]
            > 
            > **предупреждение**
            > 
            > Для базовых сервисов версии 2.13.0 и выше лицензия привязана к данным в этом хранилище. При потере указанных данных текущая лицензия перестанет работать. Для получения новой лицензии см. [Продвинутые способы получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced#persistence-lost).
            
    -   `tpm`: настройки для доступа к [Trusted Platform Module (TPM)](https://ru.wikipedia.org/wiki/TPM_\(%D1%81%D0%BF%D0%B5%D1%86%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F\)). **Только для типа лицензии `2`** (`license.type: 2`). Тип лицензии — это цифровое значение из файла `values/general.yaml`, который генерируется автоматически на этапе [загрузки артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts).
        
        -   `mountTPMDevice`: способ предоставления доступа к TPM:
            
            -   `true`: монтировать TPM внутрь пода Kubernetes. **Включается привилегированный доступ к основному контейнеру.**
                
            -   `false`: использовать плагин для автоматического монтирования TPM-устройства внутрь пода Kubernetes. Вы можете использовать готовый [плагин от 2ГИС](https://github.com/2gis/tpm-device-plugin) или собрать и установить свой плагин в кластере Kubernetes.
                
        -   `pvcBind`: создать [Persistent Volume Claim (PVC)](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), чтобы привязать под сервиса лицензий к узлу кластера.
            
            -   `enable`: использовать ли PVC. Значение по умолчанию: `false`.
            -   `storageClassName`: имя класса хранения (StorageClass) в Kubernetes.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
    -   `affinity`: настройки [affinity-правил](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity) для привязки подов сервиса лицензий к конкретным узлам кластера.
        
    
    > [!NOTE]
    > 
    > **Примеры настройки affinity-правил:**
    > 
    > -   Для всех типов лицензий, кроме `1` (тип лицензии — это цифровое значение из файла `values/general.yaml`, который генерируется автоматически на этапе [загрузки артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#fetch-artifacts)), рекомендуется располагать поды сервиса лицензий на разных узлах кластера:
    >     
    >     ```yaml
    >     affinity:
    >       podAntiAffinity:
    >         requiredDuringSchedulingIgnoredDuringExecution:
    >           - topologyKey: kubernetes.io/hostname
    >             labelSelector:
    >               matchExpressions:
    >                 - key: app.kubernetes.io/name
    >                   operator: In
    >                   values:
    >                     - '' # значение этого параметра зависит от настроек вашего окружения
    >     ```
    >     
    > -   Для типа лицензии `2` рекомендуется ограничить набор узлов кластера, к которым получает доступ сервис лицензий:
    >     
    >     ```yaml
    >     affinity:
    >       nodeAffinity:
    >         requiredDuringSchedulingIgnoredDuringExecution:
    >           nodeSelectorTerms:
    >             - matchExpressions:
    >                 - key: kubernetes.io/hostname
    >                   operator: In
    >                   values:
    >                     - node-1 # название узла кластера
    >                     - node-2 # название узла кластера
    >     ```
    >     
    > 
    > Подробное описание параметров affinity-правил см. в [документации Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity).
    
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-license.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-license.yaml license 2gis-on-premise/license
    ```
    
    В параметре `--version` укажите нужную версию базовых сервисов. Список версий см. в разделе [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
    При первом запуске команда вернёт ошибку, что под сервиса лицензий не может быть запущен. Это ожидаемое поведение, переходите к следующим шагам. При [онлайн-лицензировании](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced#online) ошибки не будет: сервис сам получит лицензию.
    

### 2.3. Получите лицензию

> [!NOTE]
>
> **Ниже описан стандартный способ получения лицензии**
>
> В частных случаях — при обновлении сертификата сервера Kubernetes API или смене кластера, смене ключа или типа лицензирования, утрате данных хранилища состояний — см. [Продвинутые способы получения лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/license-advanced).
>
> При онлайн-лицензировании этот шаг не нужен.

Для операций с лицензиями используется конфигурационный файл утилиты [2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview). Подробнее о процессе получения лицензии см. в [описании режима утилиты `license`](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/overview#license-mode).

Для базовых сервисов версии 2.13.0 и выше используйте 2GIS CLI версии 3.8.0 и выше. Если вы обновили базовые сервисы до версии 2.13.0 или выше, см. раздел [Получение лицензии после обновления базовых сервисов до версии 2.13.0](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/license#update-from-2-12).

Процесс может быть запущен как на одном хосте с доступом к S3-совместимому хранилищу и интернету, так и на двух отдельных хостах с разными доступами. Выполните следующие действия в зависимости от выбранной конфигурации хостов.

#### Использование одного хоста

1.  Зайдите по SSH на хост `example.com` и создайте конфигурационный файл `dgctl-config.yaml`. Подробнее о доступных параметрах см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config).
    
    > [!NOTE]
    > 
    > **dgctl-config.yaml**
    > 
    > ```yaml
    > key: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > log-format: json
    > 
    > storage:
    >   type: s3
    >   host: artifacts.example.com
    >   bucket: onpremise-artifacts
    >   access-key: AKIAIOSFODNN7EXAMPLE
    >   secret-key: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    > 
    > docker:
    >   registry:
    >     username: registry
    >     password: DOCKERregistryP@ssW0rd
    >     server-address: https://docker.registry.example.com
    >     image-prefix: /
    > 
    > # Для утилиты версии 3
    > components:
    >   core:
    >     version: <core-version>
    >   api-platform:
    >     version: <api-platform-version>
    > ```
    
2.  Запросите лицензию:
    
    ```bash
    docker run --rm \
      -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
      --user $(id -u):$(id -g) \
      2gis/dgctl:3 \
      license --config=/dgctl-config.yaml
    ```
    
    Если вы используете On-Premise версии 1.16.0 и ниже, добавьте аргумент `--with-license-v1` в конец команды.
    
    1.  Если вы получили ошибку `failed to get license type file: not found`, заново загрузите файлы лицензии:
        
        ```bash
        docker run --rm \
          -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
          --user $(id -u):$(id -g) \
          2gis/dgctl:3 \
          pull --only-license --config=/dgctl-config.yaml
        ```
        
        После этого снова запросите лицензию.
        
3.  Снова установите сервис с помощью Helm:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-license.yaml license 2gis-on-premise/license
    ```
    
    В параметре `--version` укажите ту же версию базовых сервисов, что и при прошлом выполнении команды.
    

#### Использование двух хостов с разными доступами

Перед началом работы убедитесь, что у вас настроены два хоста:

-   `example-external.com` с доступом в публичную сеть или только к следующим адресам:
    -   `datagateway.api.2gis.com` — для получения файла лицензии и файла манифеста;
    -   `origin-disk.2gis.com` — для получения файлов приложений и данных.
-   `example-internal.com` с доступом к реестру Docker и S3-совместимому хранилищу.

Подробнее см. в разделе [Настройка хостов](#configure-host-dgctl).

При использовании двух хостов скопируйте файлы из S3-совместимого хранилища и в него. Для этого можно использовать утилиту 2GIS CLI (рекомендуется) или другой клиент для работы с S3.

1.  На обоих хостах создайте директорию для переноса файлов. Вы можете сохранить путь к директории в переменной окружения `COPY_DIR`. Например:
    
    ```bash
    COPY_DIR=/mnt/dgctl-source
    ```
    
2.  Зайдите по SSH на хост `example-internal.com` и создайте конфигурационный файл `dgctl-config.yaml`. Подробнее о доступных параметрах см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config).
    
    > [!NOTE]
    > 
    > **dgctl-config.yaml**
    > 
    > ```yaml
    > key: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > log-format: json
    > 
    > storage:
    >   type: s3
    >   host: artifacts.example.com
    >   bucket: onpremise-artifacts
    >   access-key: AKIAIOSFODNN7EXAMPLE
    >   secret-key: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    > 
    > docker:
    >   registry:
    >     username: registry
    >     password: DOCKERregistryP@ssW0rd
    >     server-address: https://docker.registry.example.com
    >     image-prefix: /
    > 
    > # Для утилиты версии 3
    > components:
    >   core:
    >     version: <core-version>
    >   api-platform:
    >     version: <api-platform-version>
    > ```
    
3.  Сформируйте файлы для запроса лицензии на хосте `example-internal.com`:
    
    1.  Проверьте наличие всех необходимых файлов для запроса лицензии (если используете утилиту 2GIS CLI):
        
        ```bash
        docker run --rm \
          -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
          --user $(id -u):$(id -g) \
          2gis/dgctl:3 \
          license --config=/dgctl-config.yaml --dry-run
        ```
        
        Если вы используете On-Premise версии 1.16.0 и ниже, добавьте аргумент `--with-license-v1` в конец команды.
        
    2.  Скопируйте файлы для запроса лицензии из S3-совместимого хранилища в `COPY_DIR`:
        
        -   Если вы используете утилиту 2GIS CLI, выполните следующую команду:
            
            ```bash
            docker run --rm \
               -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
               -v $COPY_DIR:/data \
               --user $(id -u):$(id -g) \
               2gis/dgctl:3 \
               save --config=/dgctl-config.yaml --to-dir /data --only-license
            ```
            
            Если вы используете On-Premise версии 1.16.0 и ниже, добавьте аргумент `--with-license-v1` в конец команды.
            
        -   Если вы используете сторонний клиент S3, скопируйте всё содержимое директории `license-dir` из S3 в `COPY_DIR`.
            
4.  Скопируйте содержимое директории `COPY_DIR` с `example-internal.com` на `example-external.com`.
    
5.  Зайдите по SSH на хост `example-external.com` и создайте конфигурационный файл `dgctl-config-fs.yaml`. Подробнее о доступных параметрах см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/2gis-cli/config).
    
    > [!NOTE]
    > 
    > **dgctl-config-fs.yaml**
    > 
    > ```yaml
    > key: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > log-format: json
    > 
    > storage:
    >   type: fs
    >   directory: /data
    > 
    > # Для утилиты версии 3
    > components:
    >   core:
    >     version: <core-version>
    >   api-platform:
    >     version: <api-platform-version>
    > ```
    
6.  Запросите лицензию на `example-external.com`:
    
    ```bash
    docker run --rm \
      -v $(pwd)/dgctl-config-fs.yaml:/dgctl-config.yaml \
      -v $COPY_DIR:/data \
      --user $(id -u):$(id -g) \
      2gis/dgctl:3 \
      license --config=/dgctl-config.yaml
    ```
    
    Если вы используете On-Premise версии 1.16.0 и ниже, добавьте аргумент `--with-license-v1` в конец команды.
    
7.  Скопируйте содержимое директории `COPY_DIR` с `example-external.com` на `example-internal.com`.
    
8.  На хосте `example-internal.com` используйте конфигурационный файл `dgctl-config.yaml` из шага 2 или создайте такой же.
    
9.  Скопируйте файл с лицензией из `COPY_DIR` в S3-совместимое хранилище:
    
    -   Если вы используете утилиту 2GIS CLI, выполните команду:
        
        ```bash
        docker run --rm \
           -v $(pwd)/dgctl-config.yaml:/dgctl-config.yaml \
           -v $COPY_DIR:/data \
           --user $(id -u):$(id -g) \
           2gis/dgctl:3 \
           restore --config=/dgctl-config.yaml --from-dir /data --only-license
        ```
        
        Если вы используете On-Premise версии 1.16.0 и ниже, добавьте аргумент `--with-license-v1` в конец команды.
        
    -   Если вы используете сторонний клиент S3, скопируйте всё содержимое директории `license-dir` из `COPY_DIR` в S3-совместимое хранилище.
        
10.  Снова установите сервис с помощью Helm:
     
     ```bash
     helm upgrade --install --version=VERSION --atomic --values ./values-license.yaml license 2gis-on-premise/license
     ```
     
     В параметре `--version` укажите ту же версию базовых сервисов, что и при прошлом выполнении команды.
     

### 2.4. Проверьте статус лицензии

1.  Пробросьте порт сервиса с помощью `kubectl`:
    
    ```bash
    kubectl port-forward <namespace> license.svc 8080:80
    ```
    
2.  Выполните запрос к endpoint-у `/status`:
    
    ```curl
    curl -v 'http://localhost:8080/status' -H "Accept: application/json" | jq
    ```
    
3.  Проверьте ответ:
    
    -   Если лицензия действительна, ответ содержит HTTP-код `200` и информацию о статусе лицензии и сроке её действия в формате JSON.
        
        > [!NOTE]
        > 
        > **Пример ответа**
        > 
        > ```curl
        > curl -s 'http://localhost:8080/status' -H "Accept: application/json" | jq
        > {
        >    "status": 200,
        >    "issued-at": "2025-08-21T13:49:26Z",
        >    "soft-block-at": "2026-01-17T21:00:00Z",
        >    "hard-block-at": "2026-01-31T21:00:00Z",
        >    "services": {
        >    "pro": {
        >          "status": 200,
        >          "soft-block-at": "2026-01-17T21:00:00Z",
        >          "hard-block-at": "2026-01-31T21:00:00Z"
        >    }
        >    }
        > }
        > ```
        
    -   Если лицензия бессрочная, ответ содержит HTTP-код `200` и признак `"infinite": true`. В полях `soft-block-at` и `hard-block-at` указаны технические даты в 9999 году: они не означают реальный срок действия лицензии.
        
        > [!NOTE]
        > 
        > **Пример ответа**
        > 
        > ```curl
        > curl -s 'http://localhost:8080/status' -H "Accept: application/json" | jq
        > {
        >    "status": 200,
        >    "soft-block-at": "9999-12-17T23:59:59Z",
        >    "hard-block-at": "9999-12-31T23:59:59Z",
        >    "infinite": true
        > }
        > ```
        
    -   Если лицензия скоро истечёт или уже истекла, в ответе указан код `402` (предупреждение) или `403` (блокировка).
        
        > [!NOTE]
        > 
        > **Пример ответа**
        > 
        > ```curl
        > curl -s 'http://localhost:8080/status' -H "Accept: application/json" | jq
        > {
        >    "status": 402,
        >    "issued-at": "2025-10-16T05:50:46Z",
        >    "soft-block-at": "2026-01-17T21:00:00Z",
        >    "hard-block-at": "2026-01-31T21:00:00Z",
        >    "services": {
        >    "pro": {
        >          "status": 402,
        >          "soft-block-at": "2026-01-17T21:00:00Z",
        >          "hard-block-at": "2026-01-31T21:00:00Z"
        >    }
        >    }
        > }
        > ```
        

## 3\. Установка сервиса API-ключей

### 3.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture);
    -   [системными требованиями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements) к программному обеспечению и вычислительным ресурсам.
2.  Убедитесь, что выполнены [подготовительные шаги](#preparation).
    
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Значение | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Название бакета с артефактами установки | `onpremise-artifacts` | См. [Получение артефактов установки](#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](#artifacts) |
    | Путь к файлу манифеста | `manifests/core/1640661259.json` | См. [Получение артефактов установки](#artifacts) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в [Helm-чарте](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/keys/values.yaml). Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    Требования к хранилищу могут меняться в зависимости от настроенного временного периода для хранения статистики. Чем больше период, тем больший объём хранилища требуется.
    
    > [!NOTE]
    > 
    > **Используйте подходящий чарт**
    > 
    > Содержание Helm-чарта, описанное в этом разделе, актуально для последней версии базовых сервисов (см. [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core)). Чтобы изучить параметры для предыдущих версий, откройте [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/keys/values.yaml) и в списке тегов слева выберите тег `Core-<версия>`.
    
5.  Определите доменное имя для API backend, например: `keys-api.example.com`.
    

### 3.2. Подготовьте инфраструктуру

> [!NOTE]
>
> **Настройка аналогов из реестра Минцифры**
>
> Если вместо PostgreSQL, Apache Kafka и Redis вы используете [аналоги из реестра Минцифры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements), для инструкции по их настройке обратитесь к официальной документации этих сервисов.

#### Настройте PostgreSQL

1.  Разместите кластер PostgreSQL с доменным именем `keys-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
    
2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
    
3.  Создайте двух пользователей базы данных и установите пароли для них:
    
    ```sql
    create user keys_superuser_rw password 'KEYS_Db_Owner_Password_1234';
    create user keys_user_ro password 'KEYS_Db_RO_User_Password_5678';
    ```
    
4.  Создайте базу данных, принадлежащую одному из пользователей:
    
    ```sql
    create database onpremise_keys owner keys_superuser_rw;
    ```
    
5.  Добавьте ограниченные права к этой базе данных другому пользователю:
    
    ```sql
    \c onpremise_keys
    
    ALTER DEFAULT PRIVILEGES FOR ROLE keys_superuser_rw IN SCHEMA public GRANT SELECT ON TABLES TO keys_user_ro;
    ALTER DEFAULT PRIVILEGES FOR ROLE keys_superuser_rw IN SCHEMA public GRANT SELECT ON SEQUENCES TO keys_user_ro;
    ```
    

#### Настройте Apache Kafka

> [!NOTE]
>
> **примечание**
>
> Если вы не планируете использовать [сервис сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver), пропустите этот шаг.

1.  Разместите кластер Apache Kafka с доменным именем `keys-kafka.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `9092`.
    
2.  Создайте пользователя для подключения к сервису. Запомните его реквизиты.
    
    **Пример:**
    
    -   Имя пользователя: `kafka`.
    -   Пароль: `kafka_password`.

#### Настройте Redis

> [!NOTE]
>
> **примечание**
>
> Если вы не планируете использовать [сервис сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver), пропустите этот шаг.

1.  Разместите Redis в приватной сети.
    
2.  Создайте пользователя для подключения к сервису. Запомните его реквизиты.
    
    **Пример:**
    
    -   Имя пользователя: `redisuser`.
    -   Пароль: `Redis_Password_6379`.

### 3.3. Установите сервис API-ключей

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/keys/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-keys.yaml**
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
    >   manifest: manifests/core/1640661259.json
    >   region: ''
    >   verifySsl: true
    > 
    > redis:
    >   enabled: false
    >   host: redis.cache.example.local
    >   port: 6379
    >   db: 1
    >   password: Redis_Password_6379
    > 
    > postgres:
    >   ro:
    >     host: keys-postgresql.storage.example.local
    >     port: '5432'
    >     name: onpremise_keys
    >     username: keys_user_ro
    >     password: KEYS_Db_RO_User_Password_5678
    >   rw:
    >     host: keys-postgresql.storage.example.local
    >     port: '5432'
    >     name: onpremise_keys
    >     username: keys_superuser_rw
    >     password: KEYS_Db_Owner_Password_1234
    > 
    > kafka:
    >   bootstrapServers: 'keys-kafka.storage.example.local:9092'
    >   username: kafka
    >   password: kafka_password
    >   securityProtocol: SASL_PLAINTEXT
    >   saslMechanism: SCRAM-SHA-512
    >   stats:
    >     topic: 'stat_master_type.401'
    >     groupId: 'keys-counter'
    >     clientId: 'keys-counter'
    > 
    > counter:
    >   enabled: false
    >   preloader:
    >     refreshTick: 10s
    > 
    > statApi:
    >   enabled: false
    >   url: ''
    >   timeout: 30s
    >   retryCount: 3
    > 
    > tasker:
    >   resources:
    >     requests:
    >       cpu: 10m
    >       memory: 32Mi
    >     limits:
    >       cpu: 100m
    >       memory: 64Mi
    > 
    >   delay: 30s
    > 
    > api:
    >   oidc:
    >     enabled: true
    >     enableSinglePartnerMode: true
    >     enableExternalProvider: true
    >     url: https://platform-id.example.com/realms/Platform
    >     defaultPartner:
    >       id: 1
    >       name: 'Partner'
    >       role: admin
    > 
    >   ingress:
    >     enabled: true
    >     className: nginx
    >     hosts:
    >     - host:  keys-api.example.com
    >       paths:
    >       - path: /
    >         pathType: Prefix
    >     tls: []
    >     # - hosts:
    >     #   - keys-api.example.com
    >     #   secretName: secret.tls
    > 
    > bootstrap:
    >   enabled: true
    >   logLevel: info
    >   ttlSecondsAfterFinished: 86400
    > 
    > admin:
    >   enabled: false
    > 
    > customCAs:
    >     bundle: ''
    >     # bundle: |
    >     #   -----BEGIN CERTIFICATE-----
    >     #   ...
    >     #   -----END CERTIFICATE-----
    >     certsPath: ''
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `dgctlStorage`: настройки доступа к хранилищу артефактов установки.
        
        -   `host`: endpoint S3-совместимого хранилища артефактов установки в формате `HOST:PORT`.
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
        -   `bucket`: имя бакета S3.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `manifest`: путь до файла с манифестом в формате `manifests/core/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
        -   `verifySsl`: включить ли проверку SSL-сертификатов при подключении к `dgctlStorage.host` по HTTPS. Значение по умолчанию: `true`.
    -   `redis`: настройки доступа к серверу Redis.
        
        -   `enabled`: включить ли использование Redis. Значение по умолчанию: `false`.
        -   `host`: имя хоста или IP-адрес сервера.
        -   `port`: порт, на котором слушает сервер.
        -   `db`: номер базы данных Redis.
        -   `password`: пароль пользователя Redis. Если аутентификация не требуется, оставьте поле пустым.
    -   `postgres`: настройки доступа к серверу PostgreSQL.
        
        Сервис API-ключей работает с данными в двух режимах: только чтение (`ro`) и чтение-запись (`rw`). В обоих режимах сервис работает с одной базой, но от имени пользователей с разными правами (см. подробности в шаге 1).
        
        -   Настройки, общие для обоих режимов:
            
            -   `host`: имя хоста или IP-адрес сервера. Вы можете добавить несколько хостов или IP-адресов, разделив их запятыми.
            -   `port`: порт, на котором слушает сервер. Вы можете добавить несколько портов, разделив их запятыми.
            -   `name`: имя базы данных.
        -   Реквизиты для доступа к базе пользователя с правами только на чтение (секция `ro`).
            
        -   Реквизиты для доступа к базе пользователя с правами на чтение и запись (секция `rw`).
            
        
        Для хранения настроек `password` в группах `ro` и `rw` Helm-чарт использует [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/).
        
    -   `kafka`: настройки доступа к Apache Kafka.
        
        -   `bootstrapServers`: адреса и порты брокеров Apache Kafka через запятую. Пример: `HOST1:PORT1,HOST2:PORT2`.
            
        -   `username`: имя пользователя для аутентификации через SASL.
            
        -   `password`: пароль пользователя для аутентификации через SASL.
            
        -   `securityProtocol`: протокол безопасности для подключения.
            
        -   `saslMechanism`: механизм SASL-аутентификации.
            
        -   `stats`: настройки для сбора статистики использования API-ключей.
            
            -   `topic`: имя топика Kafka, из которого сервис API-ключей будет считывать данные о статистике использования ключей.
            -   `groupId`: идентификатор группы потребителей Kafka.
            -   `clientId`: идентификатор клиента Kafka.
    -   `counter`: настройки сервиса подсчёта использования API-ключей.
        
        -   `enabled`: включить ли сервис. Значение по умолчанию: `false`.
        -   `preloader.refreshTick`: период (в секундах), с которым сервис будет обновлять кеш с информацией о лимитах.
    -   `statApi`: настройки доступа к сервису Stat API.
        
        -   `enabled`: включён ли сервис. Значение по умолчанию: `false`.
        -   `url`: ссылка на сервис. Обязательное значение, если для параметра `statApi.enabled` задано значение `true`.
        -   `timeout`: таймаут запросов к сервису. Значение может быть числом с единицей времени и, при необходимости, дробной частью. Допустимые единицы: `ns`, `us` (или `µs`), `ms`, `s`, `m`, `h`. Например: `100ms`, `2.3h`, `4h35m`.
        -   `retryCount`: максимальное количество повторных попыток запроса к сервису.
    -   `tasker`: настройки сервиса Tasker, который выполняет административные задачи, связанные с API-ключами.
        
        -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        -   `delay`: период (в секундах). Эта настройка определяет, с каким периодом проверять задачи, которые связаны с настроенными отложенными действиями (например, блокировкой API-ключа).
    -   `api`: настройки API сервиса.
        
        -   `oidc`: настройки внешнего поставщика OpenID Connect (OIDC). Необходимы для работы с API-ключами, пользователями и статистикой по API-ключам в Менеджере Платформы. В примере конфигурационного файла указаны значения для [Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform-id). Если вы используете собственного поставщика OIDC, укажите его значения.
            
            -   `enabled`: включить ли аутентификацию через OIDC.
            -   `enableSinglePartnerMode`: включить режим одного партнёра — все пользователи привязываются к сконфигурированному партнёру (компании). Статистика по API-ключам будет отображаться только для компании, указанной в параметре `defaultPartner`.
            -   `enableExternalProvider`: использовать ли внешнего поставщика OIDC. При включении управление пользователями осуществляется на стороне внешнего поставщика.
            -   `url`: URL OIDC-поставщика.
            -   `defaultPartner`: параметры партнёра.
        -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
            
    -   `admin.enabled`: включён ли веб-сервис администратора (предоставляет доступ к веб-интерфейсу для администрирования сервиса). Веб-интерфейс администратора устарел: для управления ключами доступа установите значение `false` и используйте Менеджер Платформы.
        
    -   `bootstrap`: настройки задания, которое при первом развёртывании создаёт данные для начала работы с сервисом: партнёра по умолчанию, безлимитную подписку и API-ключ.
        
        -   `enabled`: включить ли задание.
        -   `logLevel`: уровень логирования для задания `bootstrap`. Установите значение `info` или ниже, чтобы увидеть созданный API-ключ.
        -   `ttlSecondsAfterFinished`: количество секунд, в течение которых сохраняется завершённое задание, после чего автоматически удаляется. Значение по умолчанию `86400`.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-keys.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait-for-jobs --values ./values-keys.yaml keys 2gis-on-premise/keys
    ```
    
    В параметре `--version` укажите нужную версию базовых сервисов. Список версий см. в разделе [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### 3.4. Получите сервисные токены

Каждый сервис, который интегрируется с сервисом API-ключей, обязан отправлять информацию об использовании ключей конечными пользователями на бэкенд сервиса API-ключей. Чтобы сервис мог взаимодействовать с этим бэкендом, во время его конфигурации задайте сервисный токен.

Чтобы получить список доступных сервисных токенов, выполните следующую команду из любого пода `keys-api`:

```bash
keysctl services
```

### 3.5. Проверьте работоспособность сервиса API-ключей

Выполните запрос к адресу, указанному в параметре `ingress.hosts[0].host` в конфигурационном файле `values-keys.yaml`:

```bash
curl http://keys-api.example.com/healthcheck
```

Вы должны получить ответ, который выглядит следующим образом:

```json
{
  "status": "ok",
  "checks": {
    "postgres.ro": {
      "status": "ok",
      "required": false
    },
    "postgres.rw": {
      "status": "ok",
      "required": false
    },
    "redis": {
      "status": "ok",
      "required": false
    }
  }
}
```

### 3.6. Создайте API-ключ

Для работы с сервисами нужно создать партнёра, оформить для него подписку и выпустить API-ключ. Без корректного API-ключа Catalog APIs не пройдёт проверку работоспособности, а другие сервисы не будут возвращать ответы.

При первой установке сервиса API-ключей задание `bootstrap` создаёт партнёра по умолчанию, безлимитную подписку и API-ключ (если таблица ключей пуста). Чтобы увидеть созданный API-ключ, убедитесь, что для параметра `bootstrap.logLevel` установлено значение `info` или ниже и выполните команду:

```bash
kubectl logs job/<bootstrap-job>
```

Можно использовать один API-ключ для нескольких сервисов. Для этого убедитесь, что эти сервисы включены в [настройках ключа](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#managing-services).

## 4\. Установка Менеджера Платформы

### 4.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией Менеджера Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture);
    -   [системными требованиями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса API-ключей](#install-keys).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в [Helm-чартe](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/values.yaml).
    
    Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте подходящий чарт**
    > 
    > Содержание Helm-чарта, описанное в данном разделе, актуально для последней версии базовых сервисов (см. [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core)). Чтобы изучить параметры для предыдущих версий, откройте [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/values.yaml) и в списке тегов слева выберите тег `Core-<версия>`.
    
5.  Определите доменное имя для сервиса Менеджер Платформы. Например, `platform.example.com`.
    

### 4.2. Установите Менеджер Платформы

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/README.md).
    
    Пример файла содержит минимальные обязательные настройки и уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-platform.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > ui:
    >  brand: 2gis
    >  pages: "profile,signup,users,keys,license"
    > 
    >  oauth:
    >    wellknownUrl: https://platform-id.example.com/realms/Platform/.well-known/openid-configuration
    >    clientId: platform-client
    >    clientSecret: secret
    >    scope: ''
    >    codeUrl: https://platform.example.com/api/auth/code
    >    safeHosts: '.*'
    >    secure: true
    > 
    >  platform:
    >    api:
    >      url: 'https://keys-api.example.com'
    > 
    >  license:
    >    url: 'http://license'
    > 
    >  resources:
    >    requests:
    >      cpu: 300m
    >      memory: 384Mi
    >    limits:
    >      cpu: 1100m
    >      memory: 512Mi
    > 
    >  ingress:
    >    enabled: true
    >    className: nginx
    >    hosts:
    >      - host: platform.example.com
    >        paths:
    >          - path: /
    >            pathType: Prefix
    >    tls: []
    >    # - hosts:
    >    #   - platform.example.com
    >    #   secretName: secret.tls
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `ui`: базовые настройки приложения.
        
        -   `brand`: брендирование внутри приложения. Возможные значения: `2gis`, `urbi`.
            
        -   `pages`: список доступных страниц в приложении. Значения записываются одной строкой через запятую и без пробелов, например, `'status,playground'`. Первое значение в списке — страница по умолчанию. Полный список возможных значений см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/README.md).
            
        -   `oauth`: настройки интеграции с поставщиком OpenID Connect (OIDC). Требуется для аутентификации пользователей и работы со статистикой по API-ключам. В примере конфигурационного файла указаны значения для [Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform-id). Если вы используете собственного поставщика OIDC, укажите его значения.
            
            -   `wellknownUrl`: URL до конфигурации OIDC.
            -   `clientId`: идентификатор клиента OIDC.
            -   `clientSecret`: секрет клиента OIDC для обмена кода авторизации на токен.
            -   `scope`: области видимости (scopes) OIDC.
            -   `codeUrl`: URL для обмена кода авторизации на токен. Формируется на основе фактического хоста приложения: `https://<host>/api/auth/code`.
            -   `safeHosts`: регулярное выражение для валидации хоста, на который выполняется перенаправление после обмена токена.
            -   `secure`: используется ли HTTPS для токенов аутентификации.
        -   `platform`: настройки доступа к [сервису API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys):
            
            -   `api.url`: хост сервиса в формате `HTTP(S)://HOST`.
        -   `license`: настройки доступа к [сервису лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license):
            
            -   `url`: хост сервиса в формате `HTTP://HOST`.
        -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
            
        -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
            
2.  (Опционально) Укажите дополнительные настройки — они позволят использовать вкладки Менеджера Платформы: [Песочницы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#working-with-playgrounds), [Стили карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#managing-map-styles), [Статистика](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#viewing-statistics) и [Мониторинг](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#monitoring-services-status).
    
    В зависимости от конфигурации для настройки понадобятся следующие данные:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint MapGL JS API | `http://mapgl-js-api` | См. [Установка API для работы с картами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps) |
    | Endpoint Catalog APIs | `http://catalog-api` | См. [Установка API для работы с поиском](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search) |
    | Endpoint API навигации | `http://navi-front` | См. [Установка API для работы с навигацией](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi) |
    | API-ключи | `MAPGL_KEY`  <br>`CATALOG_KEY`  <br>`NAVI_KEY`  <br>`STATIC_KEY` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    
    > [!NOTE]
    > 
    > **примечание**
    > 
    > Если у вас нет этих данных, перейдите к следующему шагу. После установки сервисов API-платформы соберите значения из таблицы и вернитесь к настройке. Добавьте указанные опциональные параметры в конфигурационный файл `values-platform.yaml` и заново установите Менеджер Платформы с помощью Helm.
    
    #### Настройка песочниц
    
    Дополнительно укажите настройки из примера ниже, чтобы работать с песочницами в Менеджере Платформы. Подробнее о песочницах см. в разделе [Работа с песочницами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#working-with-playgrounds).
    
    > [!NOTE]
    > 
    > **values-platform.yaml**
    > 
    > ```yaml
    > ...
    >   ui:
    >     playgrounds: mapgl,geocoder,directions,static
    >     pages: "profile,signup,users,keys,license,playground"
    >   
    >     mapgl:
    >       url: 'https://mapgl-js-api.example.com'
    >       key: 'MAPGL_KEY'
    >       initCenter: ''
    >     
    >     catalog:
    >       url: 'https://catalog.example.com'
    >       key: 'CATALOG_KEY'
    >     
    >     navi:
    >       url: 'https://navi.example.com'
    >       key: 'NAVI_KEY'
    >     
    >     static:
    >       url: 'https://staticmaps.example.com'
    >       key: 'STATIC_KEY'
    >   ...
    > ```
    
    Где:
    
    -   `ui`: базовые настройки приложения.
        
        -   `playgrounds`: список доступных песочниц в приложении. Возможные значения: `mapgl` (дополнительно укажите параметр `ui.mapgl.url`), `geocoder` (дополнительно укажите параметр `ui.catalog.url`), `directions` (дополнительно укажите параметр `ui.navi.url`), `static` (дополнительно укажите параметр `ui.static.url`). Значения записываются одной строкой через запятую и без пробелов, например, `'mapgl,geocoder'`.
            
        -   `pages`: список доступных страниц в приложении. Значения записываются одной строкой через запятую и без пробелов. Первое значение в списке — страница по умолчанию. Полный список возможных значений см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/README.md).
            
        -   `mapgl`: настройки доступа к сервису [MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps):
            
            -   `url`: хост сервиса в формате `HTTP(S)://HOST`.
            -   `key`: API-ключ для сервиса.
            -   `initCenter`: координаты карты по умолчанию. Состоят из двух чисел в массиве: `[lng, lat]`. Например, `[37.64, 55.74]` для Москвы.
        -   `catalog`: настройки доступа к сервису [Catalog APIs](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search):
            
            -   `url`: хост сервиса в формате `HTTP(S)://HOST`.
            -   `key`: API-ключ для сервиса.
        -   `navi`: настройки доступа к сервису [API навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation):
            
            -   `url`: хост сервиса в формате `HTTP(S)://HOST`.
            -   `key`: API-ключ для сервиса.
        -   `static`: настройки доступа к сервису [Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps):
            
            -   `url`: хост сервиса в формате `HTTP(S)://HOST`.
            -   `key`: API-ключ для сервиса.
    
    #### Настройка стилей
    
    Дополнительно укажите настройки из примера ниже, чтобы управлять стилями карты в Менеджере Платформы. Подробнее об управлении стилями см. в разделе [Управление стилями карты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#managing-map-styles).
    
    > [!NOTE]
    > 
    > **values-platform.yaml**
    > 
    > ```yaml
    > ...
    >   ui:
    >     playgrounds: mapgl
    >     pages: "profile,signup,users,keys,license,playground,map_styles"
    >   
    >     mapgl:
    >       url: 'https://mapgl-js-api.example.com'
    >       key: 'MAPGL_KEY'
    >       initCenter: ''
    >     
    >     mapStyles:
    >       url: 'https://styles.example.com'
    >       key: 'STYLES_KEY'
    > ...
    > ```
    
    Где:
    
    -   `ui`: базовые настройки приложения.
        
        -   `playgrounds`: список доступных песочниц в приложении.
            
        -   `pages`: список доступных страниц в приложении. Значения записываются одной строкой через запятую и без пробелов. Первое значение в списке — страница по умолчанию. Полный список возможных значений см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/README.md).
            
        -   `mapgl`: настройки доступа к сервису [MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps):
            
            -   `url`: хост сервиса в формате `HTTP(S)://HOST`.
            -   `key`: API-ключ для сервиса.
            -   `initCenter`: координаты карты по умолчанию. Состоят из двух чисел в массиве: `[lng, lat]`. Например: `[55.27, 25.2]` для Дубая, `[37.64, 55.74]` для Москвы.
        -   `mapStyles`: настройки доступа к сервису [Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api):
            
            -   `url`: хост сервиса в формате `HTTP(S)://HOST`.
            -   `key`: API-ключ для доступа к импорту стилей карт.
    
    #### Настройка мониторинга
    
    Дополнительно укажите настройки из примера ниже, чтобы проверять статус работы сервисов на вкладке **Мониторинг** в Менеджере Платформы. Подробнее о вкладке см. в разделе [Мониторинг состояния сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#monitoring-services-status).
    
    > [!NOTE]
    > 
    > **values-platform.yaml**
    > 
    > ```yaml
    > ...
    >   ui:
    >     pages: "profile,signup,users,keys,license,status"
    >   
    >     status:
    >       mapgl: "MapGL JS=http://mapgl-js-api,Tiles API=http://tiles-api/healthcheck"
    >       search: "Catalog API=http://catalog-api,Search API=http://search-api/v2/status"
    >       navi: "Castle=http://navi-castle/cities.conf,Back=http://navi-back-directions-car/about,Routing=http://navi-front/healthcheck"
    >       pro: "PRO UI=http://pro-ui:3000/api/healthcheck/app,PRO API=http://pro-api/health/live,PRO Permissions API=http://pro-api-permissions"
    >       keys: "Keys UI=http://keys-admin,Keys Service API=http://keys-service-api/healthcheck,Keys API=http://keys-api/healthcheck"
    >       mapStyles: "http://styles-api/healthcheck"
    > ...
    > ```
    
    Где:
    
    -   `ui`: базовые настройки приложения.
        
        -   `pages`: список доступных страниц в приложении. Значения записываются одной строкой через запятую и без пробелов. Первое значение в списке — страница по умолчанию. Полный список возможных значений см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/README.md).
            
        -   `status`: перечень статусов для сервисов On-Premise.
            
            Значение — строка, содержащая пары из названия сервиса и URL до его healthcheck. Пары записываются через запятую. Значения внутри пары соединяются символом "`=`". Например, `mapgl: 'MapGL JS=https://example.com/healthcheck'`. URL должен быть абсолютным. Можно указать только URL, например, `mapgl: 'https://example.com/healthcheck'`.
            
            -   `mapgl`: статус сервиса [MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps).
            -   `search`: статус сервисов [Поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search).
            -   `navi`: статус сервисов [Навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation).
            -   `pro`: статус сервисов [2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/architecture/pro-architecture).
            -   `keys`: статус [Сервиса ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys).
            -   `mapStyles`: статус [Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api).
    
    #### Настройка статистики
    
    Дополнительно укажите настройки из примера ниже, чтобы отслеживать статистику использования API-ключей на вкладке **Статистика** в Менеджере Платформы. Подробнее о вкладке см. в разделе [Просмотр статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#viewing-statistics).
    
    > [!NOTE]
    > 
    > **values-platform.yaml**
    > 
    > ```yaml
    > ...
    >   ui:
    >     pages: "profile,signup,users,keys,license,statistics"
    > ...
    > ```
    
    Где:
    
    -   `ui.pages`: список доступных страниц в приложении. Значения записываются одной строкой через запятую и без пробелов. Первое значение в списке — страница по умолчанию. Полный список возможных значений см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform/README.md).
3.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-platform.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-platform.yaml platform 2gis-on-premise/platform
    ```
    
    В параметре `--version` укажите нужную версию базовых сервисов. Список версий см. в разделе [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### 4.3. Проверьте работоспособность Менеджера Платформы

Перейдите по адресу `https://platform.example.com` в браузере. Должен открыться веб-интерфейс.

В Менеджере Платформы вы можете проверить статус работы установленных сервисов, загрузить пользовательские стили и протестировать работу ключевых API: подробнее см. в инструкции [Работа с Менеджером Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager).

### 4.4. Настройте аутентификацию пользователей

Чтобы работать с Менеджером Платформы, конечные пользователи должны проходить аутентификацию. Программный комплекс 2ГИС предоставляет готовый сервис аутентификации для установки в закрытом контуре — Platform ID.

Вместо Platform ID вы можете использовать собственного поставщика OpenID Connect (OIDC) для авторизации пользователей по технологии единого входа (SSO). Аутентифицироваться и авторизоваться в Менеджере Платформы могут пользователи, зарегистрированные в базе внешнего поставщика OIDC. Управление пользователями также осуществляется на стороне этого поставщика.

Настройте поставщика OIDC:

1.  Определите обязательные утверждения (claims) о данных пользователя. Следующие данные гарантированно должны быть заполнены в ответе `user-info`:
    
    -   `sub` — идентификатор пользователя.
    -   `email` — email пользователя.
    -   `email_verified` — флаг, указывающий на то, был ли email подтверждён пользователем.
    -   `name` — полное имя пользователя.
    -   `phone_number` — номер телефона пользователя.
2.  Настройте области видимости (scopes), по которым можно получать заданные утверждения (claims). Стандартно используются следующие scopes:
    
    -   `openid` — обязательный параметр, указывающий на использование OpenID Connect для аутентификации пользователя.
    -   `email` — email пользователя.
    -   `profile` — ссылка на профиль пользователя.
    -   `phone` — номер телефона пользователя.
3.  Создайте клиента в вашем поставщике OIDC:
    
    1.  Настройте идентификатор (`client_id`) и cекрет (`client_secret`) клиента.
        
    2.  Укажите Callback URL и Logout URL для сервиса:
        
        -   Callback URL: `https://{application_host}/api/auth/code`;
        -   Logout URL: `https://{application_host}/api/auth/post_sign_out`.
    3.  Настройте работу клиента с заданными на предыдущем шаге scopes.
        

## 5\. Установка Styles API

Styles API — опциональный сервис для подключения пользовательских стилей карты. Если его не установить, к карте применится стиль по умолчанию.

### 5.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией Styles API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/styles-api);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса лицензий](#install-license).
    3.  [Установка сервиса API-ключей](#install-keys).
    4.  [Установка Менеджера Платформы](#install-pm).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Название бакета с артефактами установки | `onpremise-artifacts` | См. [Получение артефактов установки](#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](#artifacts) |
    | Путь к файлу манифеста | `manifests/core/1640661259.json` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint сервиса API-ключей | `http://keys-service-api` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в Helm-чарте: [Styles API](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/styles-api/values.yaml).
    
    Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте чарты, соответствующие версии базовых сервисов**
    > 
    > Содержание Helm-чартов, описанное в данном разделе, актуально для последней версии базовых сервисов (см. [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core)). Чтобы изучить параметры для предыдущих версий, откройте нужный [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts) и в списке тегов слева выберите тег `Core-<версия>`.
    
5.  Определите доменное имя для Styles API, например: `styles.example.com`.
    

### 5.2. Подготовьте инфраструктуру

> [!NOTE]
>
> **Настройка аналогов из реестра Минцифры**
>
> Если вместо PostgreSQL вы используете аналог из реестра Минцифры, для инструкций по его настройке обратитесь к официальной документации этого сервиса.

Перед установкой Styles API:

1.  Настройте доступ к S3-совместимому хранилищу:
    
    1.  Разместите S3-совместимое хранилище с доменным именем `s3.storage.example.local` в приватной сети. Предполагается, что хранилище работает на стандартном порту `80`.
        
    2.  Создайте ключи для подключения к сервису. Запомните реквизиты.
        
        **Пример:**
        
        -   Ключ доступа: `PHEI4AHTHEETHAHXEEGE`.
        -   Секретный ключ: `aiw6ahlaeshahngaiJaebie6aeth0aiV2pucuey1`.
    3.  Определите название бакета, который будет использоваться для сервиса.
        
        **Пример:** `styles`.
        
        Бакет должен быть публичным и иметь настроенный [CORS](https://developer.mozilla.org/ru/docs/Web/HTTP/CORS), чтобы файлы из него были доступны для загрузки из браузера с произвольного хоста.
        
2.  Настройте PostgreSQL:
    
    1.  Разместите кластер PostgreSQL с доменным именем `styles-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
        
    2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
        
    3.  Создайте пользователя базы данных и установите пароль для него:
        
        ```sql
        create user dbuser_styles password 'wNgJamrIym8UAcdX';
        ```
        
    4.  Создайте базу данных, принадлежащую этому пользователю:
        
        ```sql
        create database onpremise_styles owner dbuser_styles;
        ```
        

### 5.3. Установите сервис Styles API

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/styles-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-styles.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > log:
    >   level: info
    > 
    > postgres:
    >   host: 'styles-postgresql.storage.example.local'
    >   name: 'onpremise_styles'
    >   username: dbuser_styles
    >   password: wNgJamrIym8UAcdX
    > 
    > s3:
    >   host: 's3.storage.example.local:80'
    >   secure: false
    >   bucket: 'styles'
    >   accessKey: PHEI4AHTHEETHAHXEEGE
    >   secretKey: aiw6ahlaeshahngaiJaebie6aeth0aiV2pucuey1
    >   publicDomain: ''
    >   region: ''
    >   verifySsl: false
    > 
    > api:
    >   resources:
    >     requests:
    >       cpu: 50m
    >       memory: 128Mi
    >     limits:
    >       cpu: 1
    >       memory: 256Mi
    > 
    >   ingress:
    >     enabled: true
    >     className: nginx
    >     hosts:
    >     - host: styles.example.com
    >       paths:
    >       - path: /
    >         pathType: Prefix
    >     tls: []
    >     # - hosts:
    >     #   - styles-api.example.com
    >     #   secretName: secret.tls
    > 
    > keys:
    >   enabled: true
    >   url: http://keys-service-api
    >   token: STYLES_API_TOKEN
    > 
    > dgctlStorage:
    >   host: artifacts.example.com
    >   secure: true
    >   bucket: onpremise-artifacts
    >   accessKey: AKIAIOSFODNN7EXAMPLE
    >   secretKey: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    >   region: ''
    >   manifest: manifests/core/1640661259.json
    > 
    > stylesImport:
    >   startOnDeploy: true
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `log.level`: уровень логирования.
        
    -   `postgres`: настройки доступа к серверу PostgreSQL.
        
        -   `host`: имя или IP-адрес хоста PostgreSQL.
        -   `name`: имя базы данных.
        -   `username`: имя пользователя базы данных PostgreSQL.
        -   `password`: пароль для подключения к базе данных PostgreSQL.
    -   `s3`: настройки доступа к S3-совместимому хранилищу.
        
        -   `host`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
        -   `bucket`: имя бакета S3 для хранения и публикации стилей.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `publicDomain`: домен для публичного доступа к S3-совместимому хранилищу по протоколу HTTPS.
        -   `region`: регион S3-совместимого хранилища.
        -   `verifySsl`: включить ли проверку SSL-сертификатов при подключении. Значение по умолчанию: `false`.
    -   `api.resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `api.ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
    -   `keys`: настройки проверки ключей доступа для импорта стилей карт.
        
        -   `enabled`: включить ли проверку ключей доступа для импорта стилей карт.
        -   `url`: URL сервиса API-ключей. Обязателен, если для параметра `keys.enabled` задано значение `true`.
        -   `token`: сервисный токен для аутентификации в сервисе API-ключей. Обязателен, если для параметра `keys.enabled` задано значение `true`.
    -   `dgctlStorage`: настройки доступа к хранилищу артефактов установки, из которого задание импорта стилей скачивает данные со стилями карты по умолчанию. Обязателен, если для параметра `stylesImport.startOnDeploy` задано значение `true`.
        
        -   `host`: endpoint S3-совместимого хранилища артефактов установки в формате `HOST:PORT`.
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
        -   `bucket`: имя бакета S3.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `region`: регион S3-совместимого хранилища.
        -   `manifest`: путь до файла с манифестом в формате `manifests/core/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, в том числе стилей карты по умолчанию, которые требуются сервису для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
    -   `stylesImport.startOnDeploy`: включить ли автоматический запуск задания импорта стилей карты по умолчанию при установке или обновлении сервиса.
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-styles.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-styles.yaml styles-api 2gis-on-premise/styles-api
    ```
    
    В параметре `--version` укажите нужную версию базовых сервисов. Список версий см. в разделе [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### 5.4. Проверьте работоспособность Styles API

Подключите пользовательский стиль карты — для этого [загрузите и примените стиль](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#adding-map-style) в Менеджере Платформы.

## 6\. Установка Platform ID

### 6.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией Platform ID](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/platform-id);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture);
    -   [системными требованиями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements) к программному обеспечению и вычислительным ресурсам.
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка Менеджера Платформы](#install-pm).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в [Helm-чарте](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform-id/values.yaml). Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте подходящий чарт**
    > 
    > Содержание Helm-чарта, описанное в этом разделе, актуально для последней версии базовых сервисов (см. [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core)). Чтобы изучить параметры для предыдущих версий, откройте [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform-id/values.yaml) и в списке тегов слева выберите тег `Core-<версия>`.
    
5.  Определите доменное имя для Platform ID. Например, `platform-id.example.com`.
    

### 6.2. Подготовьте инфраструктуру

> [!NOTE]
>
> **Настройка аналогов из реестра Минцифры**
>
> Если вместо PostgreSQL вы используете [аналог из реестра Минцифры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements), для инструкции по его настройке обратитесь к официальной документации этого сервиса.

#### Настройте PostgreSQL

Platform ID хранит пользователей, сессии и конфигурацию realm-ов в PostgreSQL.

1.  Разместите кластер PostgreSQL с доменным именем `postgres.example.com` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
    
2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
    
3.  Создайте пользователя базы данных и установите пароль для него:
    
    ```sql
    CREATE USER platform_id PASSWORD 'DB_PASSWORD';
    ```
    
4.  Создайте базу данных, принадлежащую этому пользователю:
    
    ```sql
    CREATE DATABASE platform_id OWNER platform_id;
    ```
    
    Используйте стандартную схему `public` (значение по умолчанию для параметра `externalDatabase.schema`). Создавать её отдельно не нужно.
    

Укажите реквизиты пользователя и название базы данных в [конфигурации сервиса](#install-platform-id-service): параметры `externalDatabase.user`, `externalDatabase.password` и `externalDatabase.database`.

> [!NOTE]
>
> **примечание**
>
> При использовании типовой установки эти команды выполняет installer в initdb-скриптах своего PostgreSQL (`platform_id.sql`).

### 6.3. Установите Platform ID

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/platform-id/values.yaml).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-platform-id.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > auth:
    >   adminUser: admin
    >   adminPassword: ADMIN_PASSWORD
    >   # existingSecret: my-secret
    > 
    > production: true
    > 
    > httpEnabled: true
    > 
    > ingress:
    >   enabled: true
    >   ingressClassName: nginx
    >   hostname: platform-id.example.com
    >   # annotations:
    >   #   nginx.ingress.kubernetes.io/proxy-buffer-size: "128k"
    >   #   nginx.ingress.kubernetes.io/affinity: "cookie"
    >   #   nginx.ingress.kubernetes.io/session-cookie-name: "platform-id-cookie"
    >   #   nginx.ingress.kubernetes.io/session-cookie-expires: "86400"
    >   #   nginx.ingress.kubernetes.io/session-cookie-max-age: "86400"
    >   # extraTls:
    >   # - hosts:
    >   #     - platform-id.example.com
    >   #   secretName: secret.tls
    > 
    > externalDatabase:
    >   host: postgres.example.com
    >   port: 5432
    >   user: platform_id
    >   password: DB_PASSWORD
    >   database: platform_id
    >   schema: public
    > 
    > realmImport:
    >   enabled: true
    > 
    > replicaCount: 1
    > 
    > logging:
    >   output: default
    >   level: INFO
    > 
    > resources:
    >   requests:
    >     cpu: 100m
    >     memory: 2Gi
    >   limits:
    >     cpu: 2
    >     memory: 4Gi
    > 
    > # Опционально:
    > # defaultUser:
    > #   enabled: true
    > #   name: admin-user
    > #   email: admin@example.com
    > #   firstName: Admin
    > #   lastName: User
    > #   password: USER_PASSWORD
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `auth`: учётные данные администратора (realm `master`).
        
        -   `adminUser`: имя администратора.
        -   `adminPassword`: пароль администратора.
        -   `existingSecret`: имя существующего секрета Kubernetes с учётными данными администратора. Этот параметр можно использовать вместо `adminPassword`.
    -   `production`: запускать ли Keycloak в production-режиме.
        
    -   `httpEnabled`: включить ли принудительно HTTP-endpoint пода (порт `8080`). Укажите `true`, если Ingress терминирует TLS и обращается к поду по HTTP (параметр `ingress.servicePort: http`).
        
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведённую конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hostname`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
        -   `enabled`: включить ли Ingress.
        -   `ingressClassName`: класс Ingress-контроллера.
        -   `hostname`: доменное имя Platform ID.
        -   `annotations`: аннотации Ingress. Если вы запускаете несколько реплик (`replicaCount` больше `1`), настройте sticky-сессии, как показано в примере.
        -   `extraTls`: настройки TLS для Ingress. Укажите список доменных имён (`hosts`) и имя секрета Kubernetes с сертификатом (`secretName`).
    -   `externalDatabase`: настройки доступа к внешнему серверу PostgreSQL.
        
        -   `host`: имя хоста или IP-адрес сервера.
        -   `port`: порт, на котором слушает сервер.
        -   `user`: имя пользователя базы данных (не суперпользователя), от имени которого Keycloak подключается к базе.
        -   `password`: пароль пользователя базы данных.
        -   `database`: имя базы данных Keycloak.
        -   `schema`: схема базы данных Keycloak.
    -   `realmImport.enabled`: включить ли импорт realm-ов при запуске сервиса (`--import-realm`).
        
    -   `replicaCount`: количество реплик сервиса. Распределённый кеш между репликами включён в Helm-чарте по умолчанию (параметр `cache.enabled`, стек `jdbc-ping`).
        
    -   `logging`: настройки логирования.
        
        -   `output`: формат вывода логов. Возможные значения: `default`, `json`.
        -   `level`: уровень логирования. Например, `INFO`.
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `defaultUser`: (опционально) настройки стартового пользователя, который создаётся в realm-ах Helm-чарта (например, в realm `Platform`).
        
        -   `enabled`: создавать ли пользователя.
        -   `name`: имя пользователя.
        -   `email`: email пользователя.
        -   `firstName`: имя.
        -   `lastName`: фамилия.
        -   `password`: пароль пользователя.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-platform-id.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-platform-id.yaml platform-id 2gis-on-premise/platform-id
    ```
    
    Чтобы обновить ранее установленный сервис, выполните команду:
    
    ```bash
    helm upgrade --version=VERSION --atomic --values ./values-platform-id.yaml platform-id 2gis-on-premise/platform-id
    ```
    
    В параметре `--version` укажите нужную версию базовых сервисов. Список версий см. в разделе [Релизы базовых сервисов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/core).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### 6.4. Проверьте работоспособность Platform ID

1.  Убедитесь, что доступна публичная OIDC-конфигурация:
    
    ```bash
    curl -sk https://platform-id.example.com/realms/Platform/.well-known/openid-configuration
    ```
    
    В ответ вы должны получить JSON с полями `issuer`, `authorization_endpoint` и `token_endpoint`.
    
2.  Откройте в браузере форму входа:
    
    ```text
    https://platform-id.example.com/realms/Platform/account
    ```
    
    Должна открыться страница входа с темой 2ГИС (вход по email).
    
3.  Откройте в браузере консоль администратора:
    
    ```text
    https://platform-id.example.com
    ```
    
    Перейдите в **Administrative Console** и войдите с учётными данными, указанными в параметрах `auth.adminUser` и `auth.adminPassword` (realm `master`).
    
4.  Проверьте вход в Менеджер Платформы: откройте `https://platform.example.com`. Вы должны быть перенаправлены на форму входа Platform ID. После входа вы должны попасть в Менеджер Платформы.
    

## 7\. Установка сервиса сбора статистики

Установка сервиса сбора статистики необязательна, если вы не планируете собирать и анализировать статистические данные по использованию API-ключей для работы с сервисами API-платформы.

### 7.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/statreceiver);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса лицензий](#install-license).
    3.  [Установка сервиса API-ключей](#install-keys).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в [Helm-чарте](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/stat-receiver/values.yaml). Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте подходящий чарт**
    > 
    > Содержание Helm-чарта, описанное в этом разделе, актуально для последней версии API-платформы (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)). Чтобы изучить параметры для предыдущих версий, откройте [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/stat-receiver/values.yaml) и в списке тегов слева выберите тег `Platform-<версия>`.
    
5.  Определите доменное имя:
    
    -   для сервиса Stat Receiver — например, `stat-receiver.example.com`;
    -   для сервиса Stat API (если вы планируете его устанавливать) — например, `stat-api.example.com`.

### 7.2. Установите сервис сбора статистики

#### Установите сервис Stat Receiver

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/stat-receiver/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-stat-receiver.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > kafka:
    >   servers: 'keys-kafka.storage.example.local:9092'
    >   securityProtocol: PLAINTEXT
    >   truststore:
    >     enabled: false
    >   keystore:
    >     enabled: false
    >   sasl:
    >     enabled: true
    >     secretName: 'stat-receiver-kafka-creds'
    >     jaasLoginModule: 'org.apache.kafka.common.security.scram.ScramLoginModule'
    >     username: ''
    >     password: ''
    > 
    > initializeTopics:
    >   enabled: true
    > topicsPrefix: 'stat_master_'
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `kafka`: настройки Apache Kafka.
        
        -   `servers`: адрес и порт кластера Apache Kafka, который был настроен на этапе [Установки сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#configure-kafka).
            
        -   `securityProtocol`: протокол безопасности для подключения к брокеру.
            
        -   `truststore.enabled`: включите, чтобы использовать TLS для подключения к Kafka.
            
        -   `keystore.enabled`: включите, чтобы использовать клиентскую аутентификацию TLS для подключения к Kafka.
            
        -   `sasl`: настройка SASL для подключения к Kafka.
            
            -   `enabled`: включите, если в сервисе API-ключей также включена аутентификация в Kafka.
            -   `secretName`: имя секрета Kubernetes, в котором хранятся учётные данные для подключения к Kafka. Имя должно быть уникальным в пространстве имён кластера, который используется для установки.
            -   `jaasLoginModule`: строка конфигурации JAAS для SASL-подключения.
            -   `username`: имя пользователя для подключения к Kafka. Требуется, если в поле `secretName` пустое значение.
            -   `password`: пароль для подключения к Kafka. Требуется, если в поле `secretName` пустое значение.
    -   `initializeTopics.enabled`: включите, чтобы сервис сбора статистики создал необходимые топики в Kafka при первом запуске.
        
    -   `topicsPrefix`: префикс для имен топиков, которые будут созданы в Kafka. См. имя топика, которое вы задали в параметре `kafka.stats.topic` в [конфигурационном файле сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys): префикс — начальная часть имени топика до `type.401` (фиксированная часть имени).
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-stat-receiver.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait --timeout 7200s --values ./values-stat-receiver.yaml stat-receiver 2gis-on-premise/stat-receiver
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис Stat API (опционально)

Сервис Stat API нужен для отображения статистики распределения запросов в личном кабинете.

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/stat-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-stat-api.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > migrate:
    >   kafkaTableEngine:
    >     brokers: broker1:9092,broker2:9092
    >     topic: type.401
    >     group: ''
    > 
    >   clickhouse:
    >     clientName: stat-api-migrate
    > 
    > clickhouse:
    >   servers: host1:port1,host2:port2
    >   cluster: ''
    >   database: ''
    >   username: clickhouse-user
    >   password: password
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `migrate`: настройки для модуля миграции данных из Apache Kafka в ClickHouse.
        
        -   `kafkaTableEngine`: параметры подключения к Apache Kafka для чтения данных в процессе миграции.
            
            -   `brokers`: список адресов Kafka-брокеров, разделённых запятой.
            -   `topic`: имя топика Apache Kafka, в котором находятся данные от сервиса Stat Receiver.
            -   `group`: имя потребительской группы.
        -   `clickhouse.clientName`: имя клиента, которое будет использоваться при подключении к ClickHouse.
            
    -   `clickhouse`: параметры подключения к ClickHouse.
        
        -   `servers`: список адресов серверов ClickHouse, разделённых запятой.
        -   `cluster`: имя кластера ClickHouse при выполнении распределённых запросов и миграций.
        -   `database`: имя базы данных ClickHouse для подключения.
        -   `username`: имя пользователя для аутентификации в ClickHouse.
        -   `password`: пароль пользователя для аутентификации в ClickHouse.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-stat-api.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait --timeout 7200s --values ./values-stat-api.yaml stat-api 2gis-on-premise/stat-api
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### 7.3. Проверьте работоспособность сервиса сбора статистики

После установки сервисов API-платформы вы сможете просматривать статистику их использования в [Менеджере Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#viewing-statistics).

## 8\. Установка прокси для API пробок

Установка прокси для API пробок необязательна, если вы не собираетесь получать данные о пробках и дорожных перекрытиях в реальном времени. Для этого сервиса также нужен постоянный доступ в интернет.

### 8.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса лицензий](#install-license).
    3.  [Установка сервиса API-ключей](#install-keys).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    | Ключ лицензии на программный комплекс 2ГИС | `DEMO-KEY-DGCTL-AAAAAA-BBBBBB` | См. [Получение лицензии на программный комплекс 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#get-license) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в [Helm-чарте](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/traffic-proxy/values.yaml). Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте подходящий чарт**
    > 
    > Содержание Helm-чарта, описанное в данном разделе, актуально для последней версии API-платформы (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)). Чтобы изучить параметры для предыдущих версий, откройте [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/traffic-proxy/values.yaml) и в списке тегов слева выберите тег `Platform-<версия>`.
    

### 8.2. Установите прокси для API пробок

#### Для использования сервисами навигации

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/traffic-proxy/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-traffic-proxy-navi.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > replicaCount: 1
    > 
    > proxy:
    >   host: https://datagateway.api.2gis.com
    >   locationDG: true
    >   licenseKey: DEMO-KEY-DGCTL-AAAAAA-BBBBBB
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
    -   `replicaCount`: число реплик сервиса nginx.
    -   `proxy`: настройки прокси-сервера.
        -   `host`: доменное имя, IP-адрес или URL публичного сервера обновлений для пробок 2ГИС. Список доступных серверов приведен в разделе [Архитектура](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy#architecture).
        -   `locationDG`: включает дополнительные контексты для работы с `datagateway.api.2gis.com`.
        -   `licenseKey`: ключ лицензии на программный комплекс 2ГИС. Требуется, если `locationDG` имеет значение `true`.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-traffic-proxy-navi.yaml`:
    
    ```bash
    helm upgrade --install --atomic --wait-for-jobs --values ./values-traffic-proxy-navi.yaml traffic-proxy-navi 2gis-on-premise/traffic-proxy
    ```
    

#### Для использования сервисами карт

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/traffic-proxy/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-traffic-proxy-map.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > replicaCount: 1
    > 
    > proxy:
    >   host: https://jam.api.2gis.com
    >   locationDG: false
    > 
    > ingress:
    >   enabled: true
    >   className: nginx
    >   hosts:
    >     - host: traffic-proxy-map.example.com
    >       paths:
    >         - path: /
    >           pathType: Prefix
    >   tls: []
    >   # - hosts:
    >   #   - traffic-proxy-map.example.com
    >   #   secretName: secret.tls
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
    -   `replicaCount`: число реплик сервиса nginx.
    -   `proxy`: настройки прокси-сервера.
        -   `host`: доменное имя, IP-адрес или URL публичного сервера обновлений для пробок 2ГИС. Список доступных серверов приведен в разделе [Архитектура](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy#architecture).
        -   `locationDG`: включает дополнительные контексты для работы с `datagateway.api.2gis.com`.
        -   `licenseKey`: ключ лицензии на программный комплекс 2ГИС. Требуется, если `locationDG` имеет значение `true`.
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведённую конфигурацию для соответствия используемому вами Ingress. Обратите внимание, что путь для хоста должен указывать на `/`.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-traffic-proxy-map.yaml`:
    
    ```bash
    helm upgrade --install --atomic --wait-for-jobs --values ./values-traffic-proxy-map.yaml traffic-proxy-map 2gis-on-premise/traffic-proxy
    ```
    

### 8.3. Проверьте работоспособность прокси для API пробок

#### Для использования сервисами навигации

##### 1\. Проверьте работу прокси для API пробок

Выполните следующие запросы к адресу, указанному в параметре `ingress.hosts[0].host` [конфигурационного файла для установки прокси API пробок для сервисов навигации](#install-for-navigation-services):

```bash
curl -X GET 'https://traffic-proxy-navi.example.com/eca/traffic/moses/speeds5.json'
curl -X GET 'https://traffic-proxy-navi.example.com/forecast/index.json'
curl -X GET 'https://traffic-proxy-navi.example.com/long-forecast/index.json'
curl -X GET 'https://traffic-proxy-navi.example.com/eta/eta-predictions/index.json'
curl -X GET 'https://traffic-proxy-navi.example.com/navi-castle/restrictions_index.json.zip' --output restrictions_index.json.zip
curl -X GET 'https://traffic-proxy-navi.example.com/navi-castle/restricted_transport.json.zip' --output restricted_transport.json.zip
```

В ответе вы должны получить JSON-объекты и валидные архивы.

##### 2\. Проверьте получение данных пробок сервисом навигации

Чтобы проверить, что сервис Navi-Back получает данные пробок через прокси:

1.  Выполните любой из подготовительных шагов:
    
    -   Убедитесь, что в [конфигурационном файле для установки сервиса Navi-Back](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-back) задан параметр `ingress.enabled: "true"`. В следующих шагах используйте адрес, который указан в параметре `ingress.hosts[0].host` конфигурационного файла Navi-Back (например, `https://navi-back-ingress.example.com`).
    -   Пробросьте HTTP-порт контейнера Navi-Back на уровень хост-сети для обращения к сервисным endpoint-ам. В следующих шагах используйте IP-адрес и порт хоста.
2.  Проверьте время последнего получения данных о пробках одним из способов:
    
    -   Получите значения метрик Navi-Back в формате Prometheus через endpoint `/metrics`. Добавьте к адресу из подготовительного шага путь `/metrics` и отправьте GET-запрос. Пример:
        
        ```bash
        curl -X GET 'https://navi-back-ingress.example.com/metrics'
        ```
        
        Ответ должен содержать метрики `mosesd_jams` (временную метку последнего получения данных пробок в формате `UNIX timestamp`) и `mosesd_jams_delay` (время, прошедшее с последнего момента получения данных). Если эти метрики отсутствуют, сервис не смог получить данные о пробках через прокси.
        
    -   В браузере перейдите по адресу из подготовительного шага и добавьте к нему путь `/city`. Например, `navi-back-ingress.example.com/city?type=json`.
        
        Вы должны получить HTML-страницу со столбцом `пробки` и временем последнего получения данных.
        
    -   Отправьте GET-запрос по адресу из подготовительного шага и добавьте к нему путь `/city`. Например:
        
        ```bash
        curl -X GET 'https://navi-back-ingress.example.com/city?type=json'
        ```
        
        В ответе вы должны получить JSON-объект с полем `пробки` и временем последнего получения данных.
        

#### Для использования сервисами карт

##### 1\. Проверьте работу прокси для API пробок

Выполните один из шагов:

-   В браузере перейдите по адресу, который указан в параметре `ingress.hosts[0].host` [конфигурационного файла для установки прокси API пробок для сервисов карт](#install-for-map-services), и укажите путь `/meta?reg=65536,108&time&score`. Например, `traffic-proxy-map.example.com/meta?reg=65536,108&time&score`.
    
-   Выполните GET-запрос к аналогичному адресу:
    
    ```bash
    curl -X GET 'https://traffic-proxy-map.example.com/meta?reg=65536,108&time&score'
    ```
    
    Запрос должен выполниться успешно и вернуть результат в виде списка.
    

##### 2\. Проверьте получение данных пробок сервисом MapGL JS API

Чтобы проверить, что сервис MapGL JS API получает данные о пробках через прокси:

1.  Выполните любой из подготовительных шагов:
    
    -   Убедитесь, что в [конфигурационном файле для установки сервиса MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-mapgl-js-api) задан параметр `ingress.enabled: "true"`. В следующих шагах используйте адрес, который указан в параметре `ingress.hosts[0].host` конфигурационного файла MapGL JS API (например, `https://mapgl-js-api.example.com`).
    -   Пробросьте HTTP-порт контейнера MapGL JS API на уровень хост-сети для обращения к сервисным endpoint-ам. В следующих шагах используйте IP-адрес и порт хоста.
2.  Нажмите на иконку пробок в верхнем правом углу карты. На карте отобразятся пробки, а на кнопке будет указан текущий уровень пробок и соответствующий цвет.
    

## 9\. Установка API карт

### 9.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией сервисов карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса лицензий](#install-license).
    3.  [Установка сервиса API-ключей](#install-keys).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Название бакета с артефактами установки | `onpremise-artifacts` | См. [Получение артефактов установки](#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](#artifacts) |
    | Путь к файлу манифеста | `manifests/api-platform/1640661259.json` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint сервиса лицензий | `https://license` | См. [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license) |
    | Endpoint сервиса API-ключей | `http://keys-service-api` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    | Endpoint сервиса сбора статистики | `http://stat-receiver` | См. [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat) |
    | Endpoint прокси для API пробок | `http://traffic-proxy` | См. [Установка прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy) |
    | Сервисные токены | `TILES_VECTOR_TOKEN`, `TILES_RASTER_TOKEN` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в Helm-чартах:
    
    -   [MapGL JS API](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/mapgl-js-api/values.yaml),
    -   [Tiles API](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/tiles-api/values.yaml).
    
    Подробнее о том, как это сделать, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте чарты, соответствующие версии API-платформы**
    > 
    > Содержание Helm-чартов, описанное в данном разделе, актуально для последней версии API-платформы (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)). Чтобы изучить параметры для предыдущих версий, откройте нужный [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts) и в списке тегов слева выберите тег `Platform-<версия>`.
    
5.  Определите доменные имена для сервисов карт.
    
    **Пример:**
    
    -   Доменное имя для MapGL JS API: `mapgl-js-api.example.com`.
    -   Доменное имя для Tiles API: `tiles-api.example.com`.

### 9.2. Подготовьте инфраструктуру

> [!NOTE]
>
> **Настройка аналогов из реестра Минцифры**
>
> Если вместо Apache Cassandra вы используете аналог из реестра Минцифры, для инструкций по его настройке обратитесь к официальной документации этого сервиса.

Разместите один или несколько инстансов хранилища Apache Cassandra в приватной сети.

Рекомендуется настроить автоматическое удаление снимков (snapshots) Apache Cassandra, чтобы удалённые данные о тайлах не занимали место на диске (см. [Автоматическое удаление старых данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/maps#data-cleanup)).

Если настройки безопасности не разрешают автоматическое создание пространств ключей ([keyspace](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html)), то для хранения данных о тайлах [создайте пространство ключей вручную](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/maps-advanced#keyspace).

**Пример:**

-   Хосты:
    -   `tiles-cassandra-1.storage.example.local`.
    -   `tiles-cassandra-2.storage.example.local`.
    -   `tiles-cassandra-3.storage.example.local`.
-   Имя пользователя: `cassandrauser`.
-   Пароль: `CASSANDRAPASSWORD-DWTYB05URKZJEDDN`.

### 9.3. Установите сервисы карт

#### Установите сервис Tiles API

1.  Выберите вариант Tiles API, который нужно установить: для векторных или растровых тайлов.
    
2.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/tiles-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-tiles.yaml**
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
    >   manifest: manifests/api-platform/1640661259.json
    >   region : ''
    > 
    > warningText: License expiring in %d days.\nPlease contact your account manager.\n%s
    > errorText: License expired.\nPlease contact your account manager.\n%s
    > emailManager: on-premise@2gis.com
    > 
    > types:
    >     - kind: web
    >     - kind: web
    >       subtype: immersive
    >     - kind: web
    >       subtype: relief
    > 
    > cassandra:
    >   environment: prod
    >   hosts:
    >       - tiles-cassandra-1.storage.example.local
    >       - tiles-cassandra-2.storage.example.local
    >       - tiles-cassandra-3.storage.example.local
    >   replicaFactor: 3
    >   consistencyLevelRead: LOCAL_ONE
    >   consistencyLevelWrite: LOCAL_QUORUM
    >   credentials:
    >     user: cassandrauser
    >     password: CASSANDRAPASSWORD-DWTYB05URKZJEDDN
    > 
    >   tls:
    >     enabled: false
    >     enableHostVerification: false
    >     deploySecret: false
    >     ca: ''
    >     # ca: |
    >       # -----BEGIN CERTIFICATE-----
    >       # ...
    >       # -----END CERTIFICATE-----
    >     cert: ''
    >     # cert: |
    >       # -----BEGIN CERTIFICATE-----
    >       # ...
    >       # -----END CERTIFICATE-----
    >     key: ''
    >     # key: |
    >       # -----BEGIN PRIVATE KEY-----
    >       # ...
    >       # -----END PRIVATE KEY-----
    > 
    > importer:
    >   enabled: true
    >   workerNum: 4
    >   writerNum: 8
    >   workerResources:
    >     requests:
    >       cpu: 256m
    >       memory: 512Mi
    >     limits:
    >       cpu: 2
    >       memory: 2048Mi
    >   cleaner:
    >     enabled: true
    >     limit: 3
    > 
    > api:
    >   imagePullSecrets: [onpremise-registry-creds]
    >   pdb:
    >     enabled: false
    >   ingress:
    >     enabled: true
    >     className: nginx
    >     hosts:
    >       - host: tiles-api.example.com
    >         paths:
    >           - path: /
    >             pathType: Prefix
    >     tls: []
    >     # - hosts:
    >     #   - tiles-api.example.com
    >     #   secretName: secret.tls
    > 
    > proxy:
    >   access:
    >     enabled: true
    >     url: http://keys-service-api
    >     vector:
    >       token: 'TILES_VECTOR_TOKEN'
    >     raster:
    >       token: 'TILES_RASTER_TOKEN'
    >     stat:
    >       enabled: false
    >       url: 'http://stat-receiver/bss/3'
    > 
    > license:
    >   url: 'https://license'
    >   retryPeriod: 30s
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
        -   `manifest`: путь до файла с манифестом в формате `manifests/api-platform/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
    -   `warningText`: предупреждающее сообщение о скорой блокировке при работе с растровыми тайлами. Должно содержать: `%d` — плейсхолдер для количества дней до полной блокировки, `%s` — плейсхолдер для контакта менеджера аккаунта.
        
    -   `errorText`: сообщение о полной блокировке при работе с растровыми тайлами. Должно содержать `%s` — плейсхолдер для контакта менеджера аккаунта.
        
    -   `emailManager`: контакт менеджера аккаунта, который используется в сообщениях при работе с растровыми тайлами.
        
    -   `types`: массив из одного и более типов тайлов, которые будет предоставлять сервис.
        
        -   `types[0].kind`: задаёт тип возвращаемых тайлов. Возможные значения:
            -   `web`: векторные тайлы для MapGL JS API.
                -   `subtype`: подтип векторных тайлов. Возможные значения: `immersive` для отображения 3D-моделей или `relief` для отображения трёхмерного рельефа местности и 3D-моделей.
            -   `raster`: растровые тайлы.
            -   `native`: векторные тайлы для версий Mobile SDK 12.10.0 и ниже.
            -   `native-v4`: векторные тайлы для версий Mobile SDK выше 12.10.0.
            -   `mapbox`: векторные тайлы в формате MVT для использования в сторонних ГИС-системах. Подробнее см. в разделе [Подключение векторных тайлов в формате MVT](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/user-guide/vector-tiles).
    -   `cassandra`: настройки хранилища данных Apache Cassandra.
        
        -   `environment`: имя окружения, не более 7 символов.
        -   `hosts`: массив из одного и более IP-адресов или имён хоста инсталляции Apache Cassandra.
        -   `replicaFactor`: фактор репликации. Задайте подходящее значение для этой настройки в соответствии с вашей инсталляцией Apache Cassandra.
        -   При необходимости [задайте подходящее значение](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) для настроек консистентности данных в соответствии с вашей инсталляцией Apache Cassandra.
        -   `credentials`: учётные данные для аутентификации. Значения `user` и `password` обязательны. Значение по умолчанию каждого из параметров — `cassandra`.
        -   `tls`: конфигурация TLS для доступа к Apache Cassandra.
            -   `enabled`: включите, если Apache Cassandra использует TLS для клиентских подключений. Значение по умолчанию: `false` (выключено).
            -   `enableHostVerification`: включите для проверки имени хоста во время TLS-соединения. Значение по умолчанию: `true` (включено).
            -   `deploySecret`: включите для создания секрета Kubernetes, в котором будут храниться сертификаты TLS для подключения к Apache Cassandra. Значение по умолчанию: `false` (выключено).
            -   `ca`: корневой сертификат.
            -   `cert`: клиентский сертификат.
            -   `key`: приватный клиентский ключ для установления защищённого соединения.
    -   `importer`: настройки воркеров процесса импорта (Kubernetes Importer job).
        
        -   `enabled`: включить ли процесс импорта данных.
            
        -   `workerNum`: число воркеров (параллельных процессов импорта).
            
        -   `writerNum`: число процессов-писателей на один воркер.
            
            > [!NOTE]
            > 
            > **Рекомендуемые настройки**
            > 
            > При установке Tiles API с поддержкой растровых тайлов рекомендуется уменьшить значения настроек `workerNum` (по умолчанию: `20`) и `writerNum` (по умолчанию: `8`)
            > 
            > Импорт данных для растровых тайлов может занять длительное время. Использование относительно высоких значений по умолчанию может привести к преждевременному завершению задания из-за истечения таймаута.
            
        -   `workerResources`: настройки вычислительных ресурсов для воркера. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
            
        -   `cleaner`: настройки автоматического удаления старых данных. Подробнее см. в разделе [Автоматическое удаление старых данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/maps#data-cleanup).
            
        
        См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle) для получения дополнительной информации о работе процесса импорта.
        
    -   `api`: Настройки бэкенд-сервиса API.
        
        -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        -   `pdb.enabled`: включена ли защита сервиса с использованием [Pod Disruption Budget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/).
        -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `api.ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
    -   `proxy`: настройки [сервиса ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys). Используйте эти настройки, если вы хотите ограничить доступ к сервису Tiles API для конечных пользователей.
        
        -   `access.enabled`: флаг, определяющий, проверять ли действие ограничений для ключей доступа.
            
        -   `access.url`: URL API-endpoint сервиса ключей. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
            
        -   `access.vector.token`: отдельный сервисный токен для доступа к векторным данным Tiles API. Этот ключ можно получить с помощью утилиты `keysctl`.
            
        -   `access.raster.token`: отдельный сервисный токен для доступа к растровым данным Tiles Raster API. Этот ключ можно получить с помощью утилиты `keysctl`.
            
        -   `stat`: настройки взаимодействия с сервисом сбора статистики.
            
            -   `enabled`: включите, чтобы отправлять статистику использования ключей.
            -   `url`: URL сервиса сбора статистики.
    -   `license`: настройки [сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license).
        
        -   `url`: URL-адрес сервиса лицензий. Пример: `https://license`.
        -   `retryPeriod`: как часто Tiles API должен пытаться обновить статус лицензии, если ему не удается его получить.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
3.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-tiles.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait --timeout 7200s --values ./values-tiles.yaml tiles-api 2gis-on-premise/tiles-api
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
    Процесс импорта (Kubernetes Importer job) получит все необходимые данные из хранилища артефактов установки и далее импортирует эти данные в Apache Cassandra. Затем Helm выполнит установку самого сервиса.
    

#### Установите сервис MapGL JS API

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/mapgl-js-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-mapgl.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > env:
    >   MAPGL_DEMO_KEY: ''
    >   MAPGL_HOST: https://mapgl-api.ingress.host
    >   MAPGL_TILES_API: https://tiles-api.ingress.host
    >   MAPGL_TILESET: web
    >   MAPGL_IMMERSIVE_TILESET: web_immersive
    >   MAPGL_TRAFFICSERVER: https://traffic-proxy.ingress.host
    >   MAPGL_STYLESERVER: https://styles.ingress.host
    >   MAPGL_ICONS_URL: https://s3.ingress.host/styles/icons
    >   MAPGL_MODELS_URL: https://s3.ingress.host/styles/models
    >   MAPGL_KEYSERVER: https://keys-api.example.com/public/v1/keys/{keyID}/services/mapgl-js-api
    >   MAPGL_RTLPLUGIN: https://mapgl-api.ingress.host/api/js/plugins/rtl-v1.0.0.js
    >   MAPGL_INVALID_KEY_MESSAGE: Your MapGL key is invalid.
    > 
    > resources:
    >   requests:
    >     cpu: 30m
    >     memory: 32Mi
    >   limits:
    >     cpu: 100m
    >     memory: 96Mi
    > 
    > ingress:
    >   enabled: true
    >   className: nginx
    >   hosts:
    >     - host: mapgl-js-api.example.com
    >       paths:
    >         - path: /
    >           pathType: Prefix
    >   tls: []
    >   # - hosts:
    >   #   - mapgl-js-api.example.com
    >   #   secretName: secret.tls
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `env`: переменные окружения.
        
        -   `MAPGL_DEMO_KEY`: API-ключ для доступа к сервису. Должен быть сгенерирован с помощью [сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys).
        -   `MAPGL_HOST`: URL сервиса, который ваши приложения должны использовать для коммуникаций с сервисами карт.
        -   `MAPGL_TILES_API`: URL [сервиса Tiles API](#install-tiles-api).
        -   `MAPGL_TILESET`: подложка сервиса Tiles API с векторными тайлами.
        -   `MAPGL_IMMERSIVE_TILESET`: подложка сервиса Tiles API с тайлами для отображения 3D-моделей.
        -   `MAPGL_TRAFFICSERVER`: URL [сервиса прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy).
        -   `MAPGL_STYLESERVER`: URL [сервиса Styles API](#install-styles-api).
        -   `MAPGL_ICONS_URL`: URL директории с иконками для стилей. URL должен быть публично доступен.
        -   `MAPGL_MODELS_URL`: URL директории с моделями для стилей. URL должен быть публично доступен.
        -   `MAPGL_KEYSERVER`: URL [сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys).
        -   `MAPGL_RTLPLUGIN`: URL плагина для поддержки языков с направлением письма справа налево (RTL).
        -   `MAPGL_INVALID_KEY_MESSAGE`: текст сообщения об ошибке при использовании невалидного ключа для MapGL JS API.
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. Обратите внимание, что для использования TLS необходимо создать секрет, содержащий сертификат и приватный ключ.
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-mapgl.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-mapgl.yaml mapgl-js-api 2gis-on-premise/mapgl-js-api
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис RasterJS API

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/develop/charts/raster-js-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-raster-js-api.yaml**
    > 
    > ```yaml
    >  dgctlDockerRegistry: docker.registry.example.com
    > 
    >  imagePullSecrets: [onpremise-registry-creds]
    > 
    >  api:
    >    publicHost: raster-js-api.example.com
    >    protocol: https
    >    tileServerUrl: https://tiles-api.example.com
    >    catalogApiServerUrl: https://catalog-api.example.com
    >    catalogApiKey: CATALOG_KEY
    >    key: TILES_RASTER_KEY
    >    keyServerUrl: keys-api.example.com
    > 
    >  ingress:
    >    enabled: true
    >    className: nginx
    >    hosts:
    >      - host: raster-js-api.example.com
    >        paths:
    >          - path: /
    >            pathType: Prefix
    >    tls: []
    >    # - hosts:
    >    #   - raster-js-api.example.com
    >    #   secretName: secret.tls
    > 
    >  customCAs:
    >    bundle: ''
    >    # bundle: |
    >      # -----BEGIN CERTIFICATE-----
    >      # ...
    >      # -----END CERTIFICATE-----
    >    certsPath: ''
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `api`: настройки сервиса RasterJS API.
        
        -   `publicHost`: хост, на котором будет доступен сервис.
        -   `protocol`: протокол для обращения к сервисам, используемым RasterJS API. Возможные значения: `http`, `https`.
        -   `tileServerUrl`: URL сервиса Tiles API.
        -   `catalogApiServerUrl`: URL сервиса Catalog API.
        -   `catalogApiKey`: API-ключ для доступа к сервису Catalog API. Хранится в [Kubernetes Secret](https://kubernetes.io/docs/concepts/configuration/secret/) и монтируется в контейнер через `secretKeyRef`.
        -   `key`: необязательный API-ключ, который будет добавляться к запросам тайлов. Хранится в [Kubernetes Secret](https://kubernetes.io/docs/concepts/configuration/secret/) и монтируется в контейнер через `secretKeyRef`.
        -   `keyServerUrl`: URL сервиса API-ключей.
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведённую конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts[0].host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
        -   `enabled`: включить ли Ingress для сервиса.
        -   `className`: имя класса Ingress-контроллера.
        -   `hosts[0].host`: доменное имя для Ingress.
        -   `hosts[0].paths[0].path`: путь для Ingress.
        -   `hosts[0].paths[0].pathType`: тип пути для Ingress.
        -   `tls`: конфигурация TLS.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера. Если параметр не задан, используется значение по умолчанию `/usr/local/share/ca-certificates`.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-raster-js-api.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-raster-js-api.yaml raster-js-api 2gis-on-premise/raster-js-api
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис Static API (опционально)

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/staticmaps/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-staticmaps.yaml**
    > 
    > ```yaml
    > app:
    >   access:
    >     enabled: true
    >     stat:
    >       enabled: true
    >       url: http://stat-receiver-api/bss/3
    >   log:
    >     format: json
    >     level: info 
    > 
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > ingress:
    >   className: nginx
    >   enabled: true
    >   hosts:
    >   - host: staticmaps.example.com
    >     paths:
    >     - path: /
    >       pathType: Prefix
    >   tls: []
    >   # - hosts:
    >   #   - staticmaps.example.com
    >   #   secretName: secret.tls
    > 
    > keys:
    >   token: STATIC_API_TOKEN 
    >   url: http://keys-service-api
    > 
    > license:
    >   url: https://license
    > 
    > tiles:
    >   key: TILES_KEY
    >   url: http://tiles-api-raster
    > ```
    
    Где:
    
    -   `app.access`: настройки доступа к сервису API-ключей.
        
        -   `enabled`: включить ли доступ к сервису API-ключей.
            
        -   `stat`: настройки взаимодействия с сервисом сбора статистики.
            
            -   `enabled`: отправлять ли статистику использования ключей.
            -   `url`: URL сервиса сбора статистики.
    -   `app.log`: настройки логирования.
        
        -   `format`: формат логов.
        -   `level`: уровень логирования.
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `api.ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
    -   `keys`: настройки доступа к сервису API-ключей.
        
        -   `token`: сервисный токен (см. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys)). Обязательный параметр, если для параметра `app.access.enabled` указано значение `true`.
        -   `url`: URL сервиса ключей. Этот URL должен быть доступен из всех подов вашего кластера Kubernetes. Обязательный параметр, если для параметра `app.access.enabled` указано значение `true`.
    -   `license.url`: URL [сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license).
        
    -   `tiles`: настройки доступа к сервису Tiles API.
        
        -   `key`: ключ доступа к Tiles API.
        -   `url`: URL сервиса Tiles API. Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-staticmaps.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-staticmaps.yaml staticmaps 2gis-on-premise/staticmaps
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### 9.4. Проверьте работоспособность сервисов карт

#### Проверьте сервис Tiles API

Чтобы проверить работу сервиса Tiles API:

-   Для растровых тайлов: перейдите в браузере по адресу (приведён пример для Москвы):
    
    ```text
    http://tiles-api.example.com/tiles?x=1237&y=640&z=11&v=1
    ```
    
    Должен отобразиться демонстрационный растровый тайл.
    
-   Для векторных тайлов в формате MVT: см. инструкцию в разделе [Подключение векторных тайлов в формате MVT](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/user-guide/vector-tiles).
    
-   Для других векторных тайлов: см. раздел [Тестирование MapGL JS API](#test-mapgl-js-api).
    

#### Проверьте сервис MapGL JS API

Чтобы проверить работу сервиса MapGL JS API, используйте один из способов:

-   Перейдите в браузере по доменному имени или IP-адресу сервиса:
    
    ```text
    http://mapgl-js-api.example.com
    ```
    
-   Чтобы поменять настройки инициализации карты, создайте файл `test.html` со следующим содержимым и запустите его в браузере:
    
    ```html
    <html>
        <head>
            <title>MapGL JS API. On-Premise</title>
            <style>
                #map {
                    width: 100%;
                    height: 100%;
                }
            </style>
        </head>
    
        <body>
            <div id="map"></div>
            <script src="//mapgl-js-api.example.com/api.js"></script>
            <script>
                const map = new mapgl.Map('map', {
                    center: [37.62, 55.76],
                    zoom: 13,
                    useRtlTextPlugin: 'always-on', // отображение текстов на арабском языке справа налево
                });
            </script>
        </body>
    </html>
    ```
    
    Должна отобразиться демонстрационная векторная карта, которая использует векторные тайлы, получаемые от сервиса Tiles API.
    
    В этом случае опции [style](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#map-options/style) и [styleOptions](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/mapgl/reference/interface#style-options) не указываются, и их значения будут разрешены по умолчанию относительно [MAPGL\_HOST](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/mapgl-js-api/README.md#environment-variables). Если вы планируете использовать собственные стили, см. [проверку Styles API](#test-styles-api).
    

#### Проверьте сервис RasterJS API

Чтобы проверить работу сервиса RasterJS API, используйте один из способов:

-   Перейдите в браузере по доменному имени или IP-адресу сервиса:
    
    ```text
    http://raster-js-api.example.com
    ```
    
-   Чтобы поменять настройки инициализации карты, создайте файл `test.html` со следующим содержимым и запустите его в браузере:
    
    ```html
    <html>
      <head>
          <title>RasterJS API. On-Premise</title>
      </head>
      <body>
          <div id="map" style="width:500px; height:400px"></div>
          <script src="//raster-js-api.example.com/api.js"></script>
          <script type="text/javascript">
              var map;
    
              DG.then(function () {
                  map = DG.map('map', {
                      center: [55.76, 37.62],
                      zoom: 13,
                  });
              });
          </script>
      </body>
    </html>
    ```
    
    Должна отобразиться демонстрационная растровая карта.
    

#### Проверьте сервис Static API

1.  Выберите произвольные координаты (широта, долгота) на доступной территории.
    
2.  Сформируйте ссылку:
    
    ```text
    https://staticmaps.example.com/static/2.0?s=640x400&pt={lat,lon}&z=13&key=YOUR_KEY
    ```
    
    Где:
    
    -   `s` — размер изображения в пикселях.
    -   `pt` — координаты маркера (широта, долгота).
    -   `z` — уровень масштабирования (от 1 до 18). Чем больше число, тем подробнее карта.
    -   `key` — API-ключ для доступа к сервису (если для параметра `app.access.enabled` указано значение `true`).
3.  Откройте сформированную ссылку в браузере. При успешном ответе вы получите изображение карты в формате PNG.
    

## 10\. Установка API поиска

В этом разделе описана установка сервиса Search API. Инструкцию по установке обновлённой версии сервиса (Search API v8) см. в разделе [Установка обновлённой версии API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/advanced/search-v8).

### 10.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией сервисов поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса лицензий](#install-license).
    3.  [Установка сервиса API-ключей](#install-keys).
    4.  [Установка сервиса сбора статистики](#install-stat).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Название бакета с артефактами установки | `onpremise-artifacts` | См. [Получение артефактов установки](#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](#artifacts) |
    | Путь к файлу манифеста | `manifests/api-platform/1640661259.json` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint сервиса лицензий | `https://license` | См. [Установка сервиса лицензий](#install-license) |
    | Endpoint сервиса API-ключей | `http://keys-service-api` | См. [Установка сервиса API-ключей](#install-keys) |
    | Endpoint сервиса сбора статистики | `http://stat-receiver` | См. [Установка сервиса сбора статистики](#install-stat) |
    | Сервисный токен | `CATALOG_APIS_TOKEN` | См. [Установка сервиса API-ключей](#install-keys) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в Helm-чартах:
    
    -   [Search API](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/search-api/values.yaml),
    -   [Catalog APIs](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/catalog-api/values.yaml).
    
    Подробнее о том, как это сделать, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
    
    > [!NOTE]
    > 
    > **Используйте чарты, соответствующие версии API-платформы**
    > 
    > Содержание Helm-чартов, описанное в данном разделе, актуально для последней версии API-платформы (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)). Чтобы изучить параметры для предыдущих версий, откройте нужный [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts) и в списке тегов слева выберите тег `Platform-<версия>`.
    
5.  Определите доменные имена для сервисов поиска.
    
    **Пример:**
    
    -   Доменное имя для Search API: `search-api.example.com`.
    -   Доменное имя для Catalog APIs: `catalog-api.example.com`.

### 10.2. Подготовьте инфраструктуру

#### Настройте PostgreSQL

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
    
    База данных должна быть создана с кодировкой `UTF-8`.
    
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
    

#### Создайте API-ключ

Наличие ключа проверяется перед установкой Catalog APIs.

Добавьте первого партнёра и создайте для него API-ключ. В список доступных сервисов для ключа должны быть включены API поиска. См. инструкцию [Управление API-ключами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#managing-keys).

### 10.3. Установите сервисы поиска

#### Установите сервис Search API

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/search-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-search.yaml**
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
    >   manifest: manifests/api-platform/1640661259.json
    >   region: ''
    > 
    > api:
    >   resources:
    >     limits:
    >       cpu: 1
    >       memory: 3Gi
    >     requests:
    >       cpu: 100m
    >       memory: 1Gi
    > nginx:
    >   resources:
    >     limits:
    >       cpu: 1
    >       memory: 1Gi
    >     requests:
    >       cpu: 100m
    >       memory: 200Mi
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
        -   `manifest`: путь до файла с манифестом в формате `manifests/api-platform/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
    -   `api.resources`: настройки вычислительных ресурсов для бэкенд-сервиса API. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `nginx.resources`: настройки вычислительных ресурсов для бэкенд-сервиса nginx. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-search.yaml search-api 2gis-on-premise/search-api
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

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
    >   manifest: manifests/api-platform/1640661259.json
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
    >   url: http://search-api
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
        -   `manifest`: путь до файла с манифестом в формате `manifests/api-platform/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
        -   `verifySsl`: включить ли проверку SSL-сертификатов при подключении к `dgctlStorage.host` по HTTPS. Значение по умолчанию: `true`.
    -   `api.postgres`: настройки доступа к серверу PostgreSQL.
        
        -   `host`: имя хоста или IP-адрес сервера.
        -   `port`: порт, на котором слушает сервер.
        -   `name`: имя базы данных.
        -   `username`: имя пользователя.
        -   `password`: пароль пользователя.
    -   `api.ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
    -   `search`: настройки доступа к сервису Search API.
        
        -   `url`: URL сервиса. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
    -   `keys`: настройки сервиса ключей.
        
        -   `url`: URL сервиса. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
        -   `token`: сервисный токен для сохранения статистики использования (см. [Установка сервиса API-ключей](#install-keys)).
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
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
    Если в конфигурационном файле были указаны настройки `importer`, то при установке сервиса проверяется наличие данных в базе и при необходимости происходит импорт этих данных в PostgreSQL. Затем Helm выполняет установку самого сервиса.
    

### 10.4. Проверьте работоспособность сервисов поиска

С хоста в приватной сети `example.com` выполните GET-запрос:

```bash
curl 'catalog-api.example.com/3.0/items/geocode?key=API_KEY&q=City'
```

Где:

-   `API_KEY` — значение созданного ключа.
-   `City` — имя города, о котором вы хотите найти информацию.

При успешной установке сервис вернёт список результатов поиска в формате JSON.

## 11\. Установка API навигации

### 11.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [документацией сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture).
2.  Убедитесь, что выполнены предварительные шаги:
    
    1.  [Подготовка к установке](#preparation).
    2.  [Установка сервиса лицензий](#install-license).
    3.  [Установка сервиса API-ключей](#install-keys).
    4.  [Установка сервиса сбора статистики](#install-stat).
    5.  (Опционально) [Установка прокси для API пробок](#install-traffic-proxy).
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Секрет Kubernetes для доступа к реестру Docker | `onpremise-registry-creds` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](#artifacts) |
    | Название бакета с артефактами установки | `onpremise-artifacts` | См. [Получение артефактов установки](#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](#artifacts) |
    | Путь к файлу манифеста | `manifests/api-platform/1640661259.json` | См. [Получение артефактов установки](#artifacts) |
    | Endpoint сервиса лицензий | `https://license` | См. [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license) |
    | Endpoint сервиса API-ключей | `http://keys-service-api` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    | Endpoint сервиса сбора статистики | `http://stat-receiver` | См. [Установка сервиса сбора статистики](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-stat) |
    | Endpoint прокси для API пробок | `http://traffic-proxy` | См. [Установка прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy) |
    | Сервисные токены\* | `PUBLIC_TRANSPORT_TOKEN`  <br>`DISTANCE_MATRIX_TOKEN`  <br>`ISOCHRONE_TOKEN`  <br>`MAP_MATCHING_TOKEN`  <br>`TSP_TOKEN`  <br>`DIRECTIONS_TOKEN`  <br>`TRUCK_DIRECTIONS_TOKEN`  <br>`PAIRS_DIRECTIONS_TOKEN`  <br>`ROUTES_PLANNER_TOKEN` (для работы с 2ГИС Ситискан) | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    
    \* В иллюстративных целях предполагается, что сервисные токены доступны для всех продуктов навигации. Токены `DIRECTIONS_TOKEN`, `TRUCK_DIRECTIONS_TOKEN` и `PAIRS_DIRECTIONS_TOKEN` нужны для служебных Directions API, Truck Directions API и Pairs Directions API.
    
4.  Определите, какие API вам необходимо установить:
    
    -   Базовые API навигации: Routing API, Directions API, Distance Matrix API, Map Matching API и Isochrone API. Подробнее о сервисах см. в [обзоре](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/summary#navigation).
    -   Distance Matrix Async API для расчёта матрицы расстояний для большого количества точек. Может быть установлен отдельно или в сочетании с другими API. Подробнее о сервисе см. на [странице архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api).
    -   TSP API для решения задачи коммивояжёра (построить кратчайший маршрут обхода точек). Подробнее о сервисе см. на [странице архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#tsp-api).
    -   Restrictions API для управления собственной информацией о дорожных перекрытиях. Устанавливается в сочетании с другими API. Подробнее о сервисе см. на [странице архитектуры](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#restrictions-api).
5.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в Helm-чартах:
    
    | Сервис | Для работы каких API необходим |
    | --- | --- |
    | [Navi-Castle](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-castle/values.yaml) | Все |
    | [Navi-Attractor](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-attractor/values.yaml) | Все |
    | [Navi-Back](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-back/values.yaml) | Все |
    | [Navi-Router](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-router/values.yaml) | Базовые API |
    | [Navi-Front](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-front/values.yaml) | Базовые API |
    | [Navi-Restrictions](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-restrictions/values.yaml) | Restrictions API |
    | [Navi-Splitter](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-splitter/values.yaml) | Distance Matrix API (часть базовых API) |
    | [Distance Matrix Async API](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-async-matrix/values.yaml) | Distance Matrix Async API, TSP API |
    | [Navi Async gRPC proxy](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-async-grpc-proxy/values.yaml) | Distance Matrix Async API, если запросы к сервису будут отправляться в формате gRPC |
    | [VRP Task Manager](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-task-manager/values.yaml) | TSP API |
    | [VRP Solver](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-solver/values.yaml) | TSP API |
    
    Подробнее о том, как проверить требования к ресурсам, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).
    
    > [!NOTE]
    > 
    > **Используйте чарты, соответствующие версии API-платформы**
    > 
    > Содержание Helm-чартов, описанное в данном разделе, актуально для последней версии API-платформы (см. [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform)). Чтобы изучить параметры для предыдущих версий, откройте нужный [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts) и в списке тегов слева выберите тег `Platform-<версия>`.
    
6.  Определите доменные имена для сервисов навигации.
    
    **Пример:**
    
    -   Доменное имя для Navi-Front: `navi-front.example.com`.
    -   Доменное имя для Distance Matrix Async API: `navi-async-matrix.example.com`.
    -   Доменное имя для Restrictions API: `navi-restrictions.example.com`.

### 11.2. Подготовьте инфраструктуру

> [!NOTE]
>
> **Настройка аналогов из реестра Минцифры**
>
> Если вместо PostgreSQL и Apache Kafka вы используете аналоги из реестра Минцифры, для инструкций по их настройке обратитесь к официальной документации этих сервисов.

#### Для установки Distance Matrix Async API

Если вы планируете устанавливать Distance Matrix Async API, выполните дополнительные шаги:

1.  Настройте PostgreSQL:
    
    1.  Разместите кластер PostgreSQL с доменным именем `navi-async-matrix-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
        
    2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
        
    3.  Создайте пользователя базы данных и установите пароль для него:
        
        ```sql
        create user dbuser_navi_async_matrix password 'wNgJamrIym8UAcdX';
        ```
        
    4.  Создайте базу данных, принадлежащую этому пользователю:
        
        ```sql
        create database onpremise_navi_async_matrix owner dbuser_navi_async_matrix;
        ```
        
2.  Настройте доступ к S3-совместимому хранилищу:
    
    1.  Разместите S3-совместимое хранилище с доменным именем `navi-async-matrix-s3.storage.example.local` в приватной сети. Предполагается, что хранилище работает на стандартном порту `80`.
        
    2.  Создайте ключи для подключения к сервису. Запомните реквизиты.
        
        **Пример:**
        
        -   Ключ доступа: `TRVR4ESNMDDSIXLB3ISV`.
        -   Секретный ключ: `6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK`.
    3.  Определите название бакета, который будет использоваться для сервиса.
        
        **Пример:** `navi-async-matrix-bucket`.
        
        > [!WARNING]
        > 
        > **предупреждение**
        > 
        > По умолчанию Distance Matrix Async API удаляет все файлы старше 14 дней в бакете.
        
3.  Настройте брокер сообщений Apache Kafka.
    
    1.  Разместите кластер Apache Kafka с доменным именем `kafka.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `9092`.
        
    2.  Создайте пользователя для подключения к сервису. Запомните его реквизиты.
        
        **Пример:**
        
        -   Имя пользователя: `kafka-async-matrix`.
        -   Пароль: `1Y2u3gGvi6VjNHUt`.

#### Для установки TSP API

Если вы планируете устанавливать TSP API, выполните дополнительные шаги:

1.  Настройте PostgreSQL:
    
    1.  Разместите кластер PostgreSQL с доменным именем `navi-vrp-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
        
    2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
        
    3.  Создайте пользователя базы данных и установите пароль для него:
        
        ```sql
        create user dbuser_navi_vrp password 'wNgJamrIym8UAcdX';
        ```
        
    4.  Создайте базу данных, принадлежащую этому пользователю:
        
        ```sql
        create database onpremise_navi_vrp owner dbuser_navi_vrp;
        ```
        
2.  Настройте доступ к S3-совместимому хранилищу:
    
    Определите название бакета, который будет использоваться для сервиса в S3-совместимом хранилище с доменным именем `navi-async-matrix-s3.storage.example.local`.
    
    **Пример:** `navi-vrp-bucket`.
    
3.  Настройте брокер сообщений Apache Kafka:
    
    1.  Разместите кластер Apache Kafka с доменным именем `kafka.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `9092`.
        
    2.  Создайте пользователя для подключения к сервису. Запомните его реквизиты.
        
        **Пример:**
        
        -   Имя пользователя: `kafka-vrp`.
        -   Пароль: `1Y2u3gGvi6VjNHUt`.

#### Для установки Restrictions API

Если вы планируете устанавливать Restrictions API, дополнительно настройте PostgreSQL:

1.  Разместите кластер PostgreSQL с доменным именем `navi-restrictions-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
    
2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
    
3.  Создайте пользователя базы данных и установите пароль для него:
    
    ```sql
    create user dbuser_restrictions password 'jwbK65iFrCCcNrkg';
    ```
    
4.  Создайте базу данных, принадлежащую этому пользователю:
    
    ```sql
    create database onpremise_restrictions owner dbuser_restrictions;
    ```
    

### 11.3. Создайте файл правил

Navi-Back использует файл правил, чтобы указать, какие типы запросов он может обрабатывать. Это позволяет инстансу Navi-Back запрашивать и хранить минимальный набор данных от Navi-Castle, достаточный для обработки указанных типов запросов.

Navi-Router использует файл правил, чтобы определить, какой из инстансов Navi-Back может обработать запрос.

Создайте файл `rules.yaml` с необходимым набором правил для вашей установки. Вы можете скопировать необходимые блоки из [примера](#rules-example) ниже.

#### Структура правила

Одно правило содержит:

-   `name` — произвольное имя правила;
-   `queries` — список типов запросов, которые может обрабатывать инстанс;
-   `routing` — список типов транспорта, маршруты для которых поддерживаются в рамках этого правила.

| Тип запросов (`queries`) | Назначение | Каким сервисом используется |
| --- | --- | --- |
| `free_roam`, `ctx` | Свободная навигация без маршрута. | Mobile SDK |
| `routing` | Маршруты для транспорта, кроме общественного. | [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview), [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/overview) |
| `public_transport` | Маршруты для общественного транспорта. | [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) |
| `get_pairs` | Построение нескольких маршрутов одновременно, кроме маршрутов для общественного транспорта. | [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) |
| `get_hull` | Построение зон доступности. | [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview) |
| `map_matching` | Восстановление маршрута по точкам. | [Map Matching API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/map-matching/overview) |
| `get_dist_matrix` | Синхронная и асинхронная матрица расстояний. | [Distance Matrix API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/distance-matrix/start) |
| `route_planner`, `area_clustering` | Маршруты для Планировщика задач 2ГИС Ситискан. | CityLens Routes API |

| Тип транспорта (`routing`) | Значение |
| --- | --- |
| `driving` | Автомобили. |
| `truck` | Грузовики. |
| `pedestrian` | Пешеходы. |
| `bicycle` | Велосипеды. |
| `scooter` | Самокаты. |
| `motorcycle` | Мотоциклы. |
| `taxi` | Такси. |
| `public_transport`, `ctx` | Общественный транспорт. |
| `emergency` | Экстренные службы. |

Рекомендуется объединять правила по типу транспорта, чтобы запросы, связанные с определённым типом транспорта, обрабатывались одним экземпляром Navi-Back. Например:

```yml
- name: all-truck
  queries: ["routing", "get_dist_matrix"]
  routing: ["truck"]
```

Чтобы запросы обслуживались разными экземплярами Navi-Back (например, для приоритетного обслуживания определённых типов запросов или распределения нагрузки), разбейте агрегированное правило на отдельные. Например:

```yml
- name: directions-truck
  queries: ["routing"]
  routing: ["truck"]

- name: distance-matrix-truck
  queries: ["get_dist_matrix"]
  routing: ["truck"]
```

#### Пример файла правил

Скопируйте из примера только те блоки, которые понадобятся для вашей установки:

```yml
rules:
    - name: freeroam
      queries: ["free_roam"]
      routing: []

    - name: all-car
      queries: ["routing", "get_hull", "map_matching", "route_planner", "area_clustering", "get_pairs", "get_dist_matrix"]
      routing: ["driving"]

    - name: all-truck
      queries: ["routing", "get_dist_matrix"]
      routing: ["truck"]

    - name: all-pedestrian
      queries: ["routing", "get_hull", "get_pairs", "get_dist_matrix"]
      routing: ["pedestrian"]

    - name: all-bicycle
      queries: ["routing", "get_hull", "get_pairs", "get_dist_matrix"]
      routing: ["bicycle", "scooter"]

    - name: all-taxi
      queries: ["routing", "get_pairs", "get_dist_matrix"]
      routing: ["taxi"]

    - name: all-motorcycle
      queries: ["routing", "get_hull", "get_dist_matrix"]
      routing: ["motorcycle"]

    - name: all-ctx
      queries: ["public_transport", "get_dist_matrix", "get_hull", "ctx"]
      routing: ["public_transport", "ctx"]

    - name: emergency
      queries: ["routing"]
      routing: ["emergency"]

    - name: async-car
      queries: ["get_dist_matrix"]
      routing: ["driving"]

    - name: async-truck
      queries: ["get_dist_matrix"]
      routing: ["truck"]

    - name: async-bicycle
      queries: ["get_dist_matrix"]
      routing: ["bicycle", "scooter"]

    - name: async-pedestrian
      queries: ["get_dist_matrix"]
      routing: ["pedestrian"]
    
    - name: async-ctx
      queries: ["get_dist_matrix"]
      routing: ["ctx"]

    - name: route-planner
      queries: ["route_planner", "area_clustering"]
      routing: ["driving"]
```

### 11.4. Установите сервисы навигации

#### Установите сервис Navi-Castle

Установка Navi-Castle обязательна для работы любых API навигации.

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-castle/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-castle.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > dgctlStorage:
    >   host: artifacts.example.com
    >   secure: true
    >   bucket: onpremise-artifacts
    >   accessKey: AKIAIOSFODNN7EXAMPLE
    >   secretKey: wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY
    >   manifest: manifests/api-platform/latest.json
    >   region: ''
    > 
    > resources:
    >   limits:
    >     cpu: 1000m
    >     memory: 512Mi
    >   requests:
    >     cpu: 500m
    >     memory: 128Mi
    > 
    > cron:
    >   enabled:
    >     import: true
    >     restriction: false
    >     restrictionImport: true
    >   schedule:
    >     import: '*/10 * * * *'
    >     restriction: "*/5 * * * *"
    >     restrictionImport: "*/5 * * * *"
    >   concurrencyPolicy: Forbid
    >   successfulJobsHistoryLimit: 3
    >   failedJobsHistoryLimit: 3
    > 
    > init:
    >   enabled:
    >     import: true
    >     restriction: false
    >     restrictionImport: false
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
        -   `manifest`: путь до файла с манифестом в формате `manifests/api-platform/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `cron`: настройки cron-заданий ([Kubernetes CronJob](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)) для импорта данных. Cron-задание получает актуальные данные из хранилища артефактов установки и затем обновляет их на реплике Navi-Castle. Эти настройки одинаковы для всех реплик сервиса Navi-Castle.
        
        -   `enabled.import`: флаг, определяющий, включены ли задания для импорта данных. Если задания выключены, то ни одна из реплик Navi-Castle не будет получать обновления данных.
        -   `enabled.restriction`, `enabled.restrictionImport`: флаги, определяющие, включены ли задания для импорта данных о дорожных перекрытиях из сервиса Restrictions API или поставляемых данных 2ГИС, соответственно. Флаги не могут быть включены одновременно.
        -   `schedule.import`, `schedule.restriction`, `schedule.restrictionImport`: расписания выполнения заданий в [cron-формате](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#schedule).
        -   `concurrencyPolicy`: политика одновременного выполнения ([concurrency policy](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#concurrency-policy)) для задания.
        -   `successfulJobsHistoryLimit`: ограничение на размер истории выполненных заданий.
        -   `failedJobsHistoryLimit`: ограничение на размер истории невыполненных заданий.
    -   `init`: настройки импорта данных при старте сервиса.
        
        -   `enabled.import`: флаг, определяющий, включен ли импорт данных. **Если флаг `persistentVolume.enabled` отключен, то старые данные будут утеряны при новом импорте**.
        -   `enabled.restriction`, `enabled.restrictionImport`: флаги, определяющие, включен ли сервис Restrictions API или импорт поставляемых данных 2ГИС о дорожных перекрытиях, соответственно. Флаги не могут быть включены одновременно.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-castle.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-castle.yaml navi-castle 2gis-on-premise/navi-castle
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
    При первом запуске реплика Navi-Castle получит данные из хранилища артефактов установки. В дальнейшем, эти данные будут обновляться cron-заданием по расписанию.
    
3.  Проверьте работоспособность Navi-Castle по [инструкции](#test-navi-castle) сейчас (рекомендуется) или в конце процедуры установки.
    

#### Установите сервис Navi-Attractor

Установка Navi-Attractor обязательна для работы любых API навигации.

Выполните шаги ниже для каждого устанавливаемого типа навигации:

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-attractor/README.md). Присвойте файлу имя по схеме `values-attractor-<transport>.yaml` (например, `values-attractor-car.yaml`).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-attractor-TRANSPORT.yaml**
    > 
    > ```yaml
    >  dgctlDockerRegistry: docker.registry.example.com
    > 
    >  imagePullSecrets: [onpremise-registry-creds]
    > 
    >  navigroup: async
    > 
    >  # Если эта сущность Navi-Attractor работает с Distance Matrix Async API
    >  kafka:
    >    enabled: true
    >    groupId: navi-async
    >    properties:
    >      bootstrap.servers: kafka.example.local:9092
    >      security.protocol: SASL_PLAINTEXT
    >      sasl.mechanism: SCRAM-SHA-512
    >      sasl.username: kafka-async-matrix
    >      sasl.password: 1Y2u3gGvi6VjNHUt
    >    distanceMatrix:
    >      taskTopic: navi.attract.task.topic
    >      cancelTopic: navi.cancel.topic
    >      statusTopic: navi.attract.status.topic
    > 
    >  # Если эта сущность Navi-Attractor работает с Distance Matrix Async API
    >  s3:
    >    enabled: true
    >    host: navi-async-matrix-s3.storage.example.local:80
    >    bucket: navi-async-matrix-bucket
    >    accessKey: TRVR4ESNMDDSIXLB3ISV
    >    secretKey: 6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK
    > 
    >  attractor:
    >    appRule: async-car
    >    castleUrl: http://navi-castle
    >    # Если эта сущность Navi-Attractor работает с прокси для API пробок (используются онлайн-данные)
    >    castleUrlProxy: http://traffic-proxy/navi-castle
    >    restrictions:
    >      enabled: true
    > 
    >  resources:
    >    requests:
    >      cpu: 100m
    >      memory: 1024Mi
    >    limits:
    >      cpu: 2
    >      memory: 4000Mi
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `navigroup`: идентификатор группы для построения маршрутов. Все компоненты, которые взаимодействуют друг с другом в рамках одного процесса построения маршрутов, должны иметь одинаковое значение этого параметра. Обычно можно использовать две стандартные группы: `sync` для синхронных сервисов и `async` для асинхронных сервисов (например, Distance Matrix Async API).
        
    -   `kafka`: настройки доступа к брокеру Apache Kafka для взаимодействия с Distance Matrix Async API. Укажите, только если сущность Navi-Attractor используется для работы с Distance Matrix Async API.
        
        -   `groupId`: идентификатор группы, которой принадлежит сервис Navi-Attractor.
            
        -   `properties`: параметры для доступа к серверу Kafka:
            
            > [!NOTE]
            > 
            > **Варианты подключения к серверу Kafka**
            > 
            > В этом примере конфигурационного файла описан способ подключения к серверу Kafka по логину и паролю. Вы также можете настроить аутентификацию по SSL или подключение без аутентификации: см. пояснения к блоку параметров `kafka.properties` на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-attractor/values.yaml).
            
            -   `bootstrap.servers`: URL сервера Kafka.
            -   `sasl.username`: имя пользователя Kafka.
            -   `sasl.password`: пароль для пользователя Kafka.
        -   `distanceMatrix`: названия топиков для взаимодействия с сервисом Distance Matrix Async API. Подробную схему взаимодействия см. в разделе [Архитектура сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api).
            
            -   `taskTopic`: название топика для обмена информацией о задачах. Distance Matrix Async API записывает данные, а Navi-Attractor считывает их.
            -   `cancelTopic`: название топика для отмены или завершения задач. Этот топик общий для Navi-Back и Navi-Attractor.
            -   `statusTopic`: название топика для обмена информацией о статусах задач. Navi-Attractor записывает данные, а Distance Matrix Async API считывает их.
    -   `s3`: настройки доступа к S3-совместимому хранилищу для взаимодействия с Distance Matrix Async API. Укажите, только если сущность Navi-Attractor используется для работы с Distance Matrix Async API.
        
        -   `host`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
        -   `bucket`: имя бакета S3 для хранения данных запросов.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
    -   `attractor`: настройки сервиса Navi-Attractor.
        
        -   `appRule`: имя правила из списка `rules` для устанавливаемого типа навигации.
        -   `castleUrl`: URL сервиса Navi-Castle. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
        -   `castleUrlProxy`: URL прокси для получения дорожных перекрытий. Имеет больший приоритет, чем `castleUrl`.
        -   `restrictions.enabled`: включать ли получение информации о дорожных перекрытиях.
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-attractor-<transport>.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./rules.yaml --values ./values-attractor-<transport>.yaml --values ./rules.yaml navi-attractor-<transport> 2gis-on-premise/navi-attractor
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
3.  Повторите шаги выше для следующего типа транспорта, если необходимо.
    

#### Установите сервис Navi-Back

Установка Navi-Back обязательна для работы любых API навигации.

Для каждого типа навигации необходимо установить **отдельную сущность Navi-Back**. Выполните шаги ниже для каждого устанавливаемого типа навигации:

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-back/README.md). Присвойте файлу имя по схеме `values-back-<service>.yaml` (например, `values-back-directions-car.yaml`).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-back-SERVICE.yaml**
    > 
    > ```yaml
    >  dgctlDockerRegistry: docker.registry.example.com
    > 
    >  imagePullSecrets: [onpremise-registry-creds]
    > 
    >  # Названия групп навигации должны различаться для синхронных и асинхронных сущностей Navi-Back
    >  navigroup: async
    > 
    >  naviback:
    >    appRule: directions-car
    >    castleUrl: http://navi-castle
    >    handlersNumber: 1
    > 
    >    # Если эта сущность Navi-Back работает с прокси для API пробок (используются онлайн-данные)
    >    ecaUrl: http://traffic-proxy-navi/eca
    >    castleUrlProxy: http://traffic-proxy-navi/navi-castle
    >    forecastUrl: http://traffic-proxy-navi/forecast
    >    longForecastUrl: http://traffic-proxy-navi/long-forecast
    >    restrictions:
    >      enabled: true
    >      indexName: restrictions_index
    > 
    >    indices:
    >      etaCorrectionCores:
    >        enabled: true
    >        proxy: true
    >      forecastedLongSpeeds:
    >        enabled: true
    >      forecastedLongSpeedsIndex:
    >        enabled: true
    >      forecastedSpeeds:
    >        enabled: true
    >      forecastedSpeedsIndex:
    >        enabled: true
    >      onlineSpeeds:
    >        enabled: true
    >      speedIndex:
    >        enabled: true
    > 
    >    simpleNetwork:
    >      emergency: false
    > 
    >    # Если эта сущность Navi-Back работает с Distance Matrix API
    >    behindSplitter: true
    > 
    >    stat:
    >      enabled: false
    >      url: 'http://stat-receiver/bss/3'
    > 
    >  # Если эта сущность Navi-Back не работает с Distance Matrix Async API
    >  # (исключение — матрицы расстояний для общественного транспорта)
    >  remoteAttractor:
    >      enabled: true
    >      host: navi-attractor
    > 
    >  # Если эта сущность Navi-Back не работает с Distance Matrix Async API
    >  envoy:
    >    resources:
    >      requests:
    >        cpu: 0.1
    >        memory: 128Mi
    >      limits:
    >        cpu: 0.1
    >        memory: 128Mi
    > 
    >  replicaCount: 1
    > 
    >  resources:
    >    limits:
    >      cpu: 2000m
    >      memory: 16000Mi
    >    requests:
    >      cpu: 1000m
    >      memory: 1024Mi
    > 
    >  license:
    >    url: 'https://license'
    > 
    >  # Если эта сущность Navi-Back работает с Distance Matrix Async API
    >  kafka:
    >    enabled: true
    >    groupId: navi-back
    >    handlersNumber: 2
    >    properties:
    >      bootstrap.servers: kafka.example.local:9092
    >      security.protocol: SASL_PLAINTEXT
    >      sasl.mechanism: SCRAM-SHA-512
    >      sasl.username: kafka-async-matrix
    >      sasl.password: 1Y2u3gGvi6VjNHUt
    >    distanceMatrix:
    >      taskTopic: navi.<navigationType>.task.topic
    >      cancelTopic: navi.cancel.topic
    >      statusTopic: navi.one.to.many.topic
    > 
    >  # Если эта сущность Navi-Back работает с Distance Matrix Async API
    >  s3:
    >    enabled: true
    >    host: navi-async-matrix-s3.storage.example.local:80
    >    bucket: navi-async-matrix-bucket
    >    accessKey: TRVR4ESNMDDSIXLB3ISV
    >    secretKey: 6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK
    > 
    >  customCAs:
    >    bundle: ''
    >    # bundle: |
    >    #   -----BEGIN CERTIFICATE-----
    >    #   ...
    >    #   -----END CERTIFICATE-----
    >    certsPath: ''
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `navigroup`: идентификатор группы для построения маршрутов. Все компоненты, которые взаимодействуют друг с другом в рамках одного процесса построения маршрутов, должны иметь одинаковое значение этого параметра. Обычно можно использовать две стандартные группы: `sync` для синхронных сервисов и `async` для асинхронных сервисов (например, Distance Matrix Async API).
        
    -   `naviback`: настройки сервиса Navi-Back.
        
        -   `appRule`: имя правила из списка `rules` для устанавливаемого типа навигации. Для построения маршрутов и для вычисления матриц расстояний используются разные правила.
            
        -   `castleUrl`: URL сервиса Navi-Castle. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
            
        -   `handlersNumber`: количество параллельных потоков расчётов. Если обрабатывается много небольших задач (коротких маршрутов), рекомендуется установить значение ниже, чем указано в параметре `kafka.handlersNumber`. Если обрабатывается немного крупных задач, рекомендуется указывать значение, равное значению `kafka.handlersNumber`.
            
        -   `ecaUrl`: URL прокси для получения скоростей.
            
        -   `castleUrlProxy`: URL прокси для получения дорожных перекрытий. Имеет больший приоритет, чем `castleUrl`.
            
        -   `forecastUrl`: URL прокси для получения краткосрочных прогнозов скоростей.
            
        -   `longForecastUrl`: URL прокси для получения долгосрочных прогнозов скоростей.
            
        -   `restrictions`: настройки для получения информации о дорожных перекрытиях.
            
            -   `enabled`: включать ли получение информации о дорожных перекрытиях.
                
            -   `indexName`: выбор индекса перекрытий. Возможные значения: `restrictions_index` (по умолчанию) — получение информации о перекрытиях от 2ГИС; `default` — получение только собственной информации о перекрытиях из сервиса Restrictions API.
                
        -   `indices`: подключение данных для скачивания файлов. Если вы получаете данные через [прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy), параметры ниже обязательны и должны иметь значение `true`:
            
            -   `etaCorrectionCores`: коэффициенты коррекции времени в пути.
                
                -   `enabled`: включать ли получение данных о коэффициентах коррекции времени в пути.
                    
                -   `proxy`: использовать URL прокси `naviback.castleUrlProxy` вместо `naviback.castleUrl` или `naviback.castleHost`.
                    
            -   `forecastedLongSpeeds.enabled`: долгосрочный прогноз скоростей (от часа до суток).
                
            -   `forecastedLongSpeedsIndex.enabled`: получение индекса долгосрочных прогнозов скоростей.
                
            -   `forecastedSpeeds.enabled`: краткосрочный прогноз скоростей (до 1 часа).
                
            -   `forecastedSpeedsIndex.enabled`: получение индекса краткосрочных прогнозов скоростей.
                
            -   `onlineSpeeds.enabled`: текущие скорости, могут обновляться раз в минуту.
                
            -   `speedIndex.enabled`: получение индекса текущих скоростей.
                
        -   `simpleNetwork.emergency`: включить поддержку построения [маршрутов для экстренных служб](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/examples#%D0%BC%D0%B0%D1%80%D1%88%D1%80%D1%83%D1%82-%D0%B4%D0%BB%D1%8F-%D1%8D%D0%BA%D1%81%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D1%85-%D1%81%D0%BB%D1%83%D0%B6%D0%B1).
            
            Обратите внимание, что для построения таких маршрутов необходимо также добавить тип маршрутизации `emergency` в один из проектов в вашем [файле правил](#rules-file).
            
        -   `behindSplitter`: взаимодействует ли Navi-Back с сервисом Navi-Splitter. Укажите значение `true`, только если сущность Navi-Back используется для работы Distance Matrix API (в синхронном режиме).
            
        -   `stat`: настройки взаимодействия с сервисом сбора статистики.
            
            -   `enabled`: включите, чтобы отправлять статистику использования ключей.
            -   `url`: URL сервиса сбора статистики.
    -   `remoteAttractor`: настройки взаимодействия Navi-Attractor. Укажите, только если сущность Navi-Back не используется для работы с Distance Matrix Async API (исключение — асинхронное вычисление матриц расстояний для общественного транспорта, для которого требуется взаимодействие с Navi-Attractor).
        
        -   `enabled`: требуется ли взаимодействие с Navi-Attractor.
        -   `host`: URL сервиса Navi-Attractor.
    -   `envoy`: настройки балансировщика. Укажите, только если сущность Navi-Back не используется для работы с Distance Matrix Async API.
        
    -   `replicaCount`: число реплик сервиса Navi-Back.
        
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `license`: настройки [сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/license).
        
        -   `url`: URL-адрес сервиса лицензий. Пример: `https://license`.
    -   `kafka`: настройки доступа к брокеру Apache Kafka для взаимодействия с Distance Matrix Async API.
        
        -   `groupId`: идентификатор группы, которой принадлежит сервис Navi-Back.
            
        -   `handlersNumber`: количество задач, которые одновременно читаются из Apache Kafka. Если обрабатывается много небольших задач (коротких маршрутов), рекомендуется установить значение выше, чем указано в параметре `naviback.handlersNumber`. Если обрабатывается немного крупных задач, рекомендуется указывать значение, равное значению `naviback.handlersNumber`.
            
        -   `properties`: параметры для доступа к серверу Kafka:
            
            > [!NOTE]
            > 
            > **Варианты подключения к серверу Kafka**
            > 
            > В этом примере конфигурационного файла описан способ подключения к серверу Kafka по логину и паролю. Вы также можете настроить аутентификацию по SSL или подключение без аутентификации: см. пояснения к блоку параметров `kafka.properties` на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-back/values.yaml).
            
            -   `bootstrap.servers`: URL сервера Kafka.
            -   `sasl.username`: имя пользователя Kafka.
            -   `sasl.password`: пароль для пользователя Kafka.
        -   `distanceMatrix`: названия топиков для взаимодействия с сервисом Distance Matrix Async API. Подробную схему взаимодействия см. в разделе [Архитектура сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api).
            
            -   `taskTopic`: название топика для обмена информацией о задачах. Distance Matrix Async API записывает данные о новых задачах, а Navi-Back считывает их. Придумайте и укажите `navigationType` в зависимости от типа навигации: например, `bicycle` или `pedestrian`. При использовании нескольких сущностей Navi-Back укажите уникальный `taskTopic` для каждой сущности.
                
                Для асинхронных матриц расстояний для общественного транспорта нужно настроить две сущности Navi-Back, которые будут использовать разные топики Apache Kafka:
                
                -   Для сущности `navi-back-distance-matrix-ctx` (вычисление матриц) укажите `navi.ctx.task.topic` в параметре `taskTopic`.
                -   Для сущности `navi-back-find-platform` (поиск остановочных платформ) укажите `navi.find.platform.task.topic` в параметре `taskTopic`.
            -   `cancelTopic`: название топика для отмены или завершения задач. Этот топик общий для Navi-Back и Navi-Attractor.
                
            -   `statusTopic`: название топика для обмена информацией о статусах задач. Navi-Back записывает данные о статусах, а Distance Matrix Async API считывает их.
                
                Для асинхронных матриц расстояний для общественного транспорта нужно настроить две сущности Navi-Back, которые будут использовать разные топики Apache Kafka:
                
                -   Для сущности `navi-back-distance-matrix-ctx` (вычисление матриц) укажите `navi.one.to.many.topic` в параметре `statusTopic`.
                -   Для сущности `navi-back-find-platform` (поиск остановочных платформ) укажите `navi.find.platform.status.topic` в параметре `statusTopic`.
    -   `s3`: настройки доступа к S3-совместимому хранилищу для взаимодействия с Distance Matrix Async API.
        
        -   `host`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
        -   `bucket`: имя бакета S3 для хранения данных запросов.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-back-<service>.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./rules.yaml --values ./values-back-<service>.yaml navi-back-<service> 2gis-on-premise/navi-back
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
    Пример команды для установки Directions API для автомобильных маршрутов:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./rules.yaml --values ./values-back-directions-car.yaml navi-back-directions-car 2gis-on-premise/navi-back
    ```
    
3.  Проверьте работоспособность Navi-Back по [инструкции](#test-navi-back) сейчас (рекомендуется) или в конце процедуры установки.
    
4.  Повторите шаги выше для следующего типа навигации.
    

#### Установите сервис Navi-Splitter (опционально)

Установка Navi-Splitter обязательна, если вы планируете использовать Distance Matrix API (в синхронном режиме).

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-splitter/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-splitter.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > splitter:
    >   appRule:
    > 
    >   # Если планируется работа с Distance Matrix API для общественного транспорта
    >   ctxUrl: http://navi-back-distance-matrix-ctx.svc/ctx/2.0/?source=distance_matrix
    >   ctxBaseUrl: http://navi-back-distance-matrix-ctx.svc/ctx/2.0
    >   findPlatformUrl: http://navi-back-distance-matrix-ctx/find_platforms
    > 
    > attractor:
    >   enabled: true
    >   host: navi-attractor.svc
    > 
    > oneToMany:
    >   enabled: true
    >   host: navi-back-headless.svc
    > 
    > passThrough:
    >   enabled: true
    >   host: navi-back.svc
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `splitter`: настройки сервиса Navi-Splitter.
        
        -   `appRule`: имя правила из списка `rules` для устанавливаемого типа навигации.
        -   `ctxUrl`: полный URL хоста Navi-Back для работы с Distance Matrix API для общественного транспорта. Укажите, если планируете работать с таким типом матриц.
        -   `ctxBaseUrl`: базовый URL хоста Navi-Back для работы с Distance Matrix API для общественного транспорта. Укажите, если планируете работать с таким типом матриц.
        -   `findPlatformUrl`: полный URL хоста для поиска остановочных платформ при построении маршрутов общественного транспорта в формате `http(s)://HOST:PORT/find_platforms`.
    -   `attractor`: настройка сервиса Navi-Attractor.
        
        -   `enabled`: включена ли интеграция с Navi-Attractor.
        -   `host`: имя хоста сервиса Navi-Attractor.
    -   `oneToMany`: настройка поддержки маршрута от одной точки к нескольким.
        
        -   `enabled`: включена ли поддержка маршрута от одной точки к нескольким через Navi-Back. Укажите значение `true`, если планируете работать с Distance Matrix API.
        -   `host`: имя хоста Navi-Back.
    -   `passThrough`: настройка проксирования запросов напрямую в другой сервис.
        
        -   `enabled`: включено ли проксирование напрямую в Navi-Back. Укажите значение `true`, если вы планируете работать с другими базовыми API кроме Distance Matrix API.
        -   `host`: имя хоста Navi-Back, куда проксируются запросы.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-splitter.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-splitter.yaml navi-splitter 2gis-on-premise/navi-splitter
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
3.  Проверьте работоспособность Navi-Splitter по [инструкции](#test-navi-splitter) сейчас (рекомендуется) или в конце процедуры установки.
    

#### Установите сервис Navi-Router

Установка Navi-Router обязательна, если вы планируете использовать базовые API навигации.

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-router/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-router.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > navigroup: sync
    > 
    > router:
    >   logLevel: Warning
    >   castleUrl: http://navi-castle.svc
    > 
    > keys:
    >   enabled: true
    >   url: http://keys-service-api/service/v1/keys
    >   refreshIntervalSec: 30
    >   downloadTimeoutSec: 30
    >   apis:
    >     comboroutes-api: ''
    >     directions-api: ''
    >     distance-matrix-api: ''
    >     freeroam-api: ''
    >     isochrone-api: ''
    >     map-matching-api: ''
    >     pairs-directions-api: ''
    >     ppnot-api: ''
    >     public-transport-api: ''
    >     truck-directions-api: ''
    >     truck-distance-matrix-api: ''
    >     routing-api: ''
    >     route-planner-api: '' # для работы с 2ГИС Ситискан
    > 
    > replicaCount: 2
    > 
    > resources:
    >   limits:
    >     cpu: 2000m
    >     memory: 1024Mi
    >   requests:
    >     cpu: 500m
    >     memory: 128Mi
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `navigroup`: идентификатор группы для построения маршрутов. Все компоненты, которые взаимодействуют друг с другом в рамках одного процесса построения маршрутов, должны иметь одинаковое значение этого параметра. Обычно можно использовать две стандартные группы: `sync` для синхронных сервисов и `async` для асинхронных сервисов (например, Distance Matrix Async API).
        
    -   `router`: настройки сервиса Navi-Router.
        
        -   `logLevel`: уровень логирования, по умолчанию `Warning`. Доступные уровни: `Verbose`, `Info`, `Warning`, `Error`, `Fatal`.
        -   `castleUrl`: URL сервиса Navi-Castle. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
    -   `keys`: настройки сервиса ключей. Если не задавать эти настройки, то проверка API-ключа для запроса будет пропущена.
        
        -   `enabled`: включено ли использование сервиса ключей.
        -   `url`: URL API-endpoint сервиса ключей. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
        -   `refreshIntervalSec`: интервал обновления ключей в секундах.
        -   `downloadTimeoutSec`: таймаут загрузки ключей в секундах.
        -   `apis`: сервисные токены для сохранения статистики использования (см. [Сервис ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys)).
    -   `replicaCount`: число реплик сервиса Navi-Router.
        
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-router.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./rules.yaml --values ./values-router.yaml navi-router 2gis-on-premise/navi-router
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
3.  Проверьте работоспособность Navi-Router по [инструкции](#test-navi-router) сейчас (рекомендуется) или в конце процедуры установки.
    

#### Установите сервис Navi-Front

Установка Navi-Front обязательна, если вы планируете использовать базовые API навигации.

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-front/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-front.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > navigroup: sync
    > 
    > replicaCount: 2
    > 
    > resources:
    >   limits:
    >     cpu: 100m
    >     memory: 128Mi
    >   requests:
    >     cpu: 100m
    >     memory: 128Mi
    > 
    > ingress:
    >   enabled: true
    >   className: nginx
    >   hosts:
    >     - host: navi-front.example.com
    >       paths:
    >         - path: /
    >           pathType: Prefix
    >   tls: []
    >   # - hosts:
    >   #   - navi-front.example.com
    >   #   secretName: secret.tls
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
    -   `navigroup`: идентификатор группы для построения маршрутов. Все компоненты, которые взаимодействуют друг с другом в рамках одного процесса построения маршрутов, должны иметь одинаковое значение этого параметра. Обычно можно использовать две стандартные группы: `sync` для синхронных сервисов и `async` для асинхронных сервисов (например, Distance Matrix Async API).
    -   `replicaCount`: число реплик сервиса Navi-Front.
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-front.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-front.yaml navi-front 2gis-on-premise/navi-front
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
3.  Проверьте работоспособность Navi-Front по [инструкции](#test-navi-front) сейчас (рекомендуется) или в конце процедуры установки.
    

#### Установите сервис Distance Matrix Async API (опционально)

Установка Distance Matrix Async API обязательна, если вы планируете использовать Distance Matrix Async API или TSP API.

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-async-matrix/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-navi-async-matrix.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > resources:
    >   requests:
    >     cpu: 100m
    >     memory: 100Mi
    >   limits:
    >     cpu: 1
    >     memory: 1Gi
    > 
    > dm:
    >   citiesUrl: http://navi-castle/cities.conf
    >   merger:
    >     resources:
    >       requests:
    >         cpu: 100m
    >         memory: 100Mi
    >       limits:
    >         cpu: 1
    >         memory: 1Gi
    > 
    > serviceAccount:
    >   create: true
    > 
    > s3:
    >   host: http://navi-async-matrix-s3.storage.example.local:80
    >   bucket: navi-async-matrix-bucket
    >   accessKey: TRVR4ESNMDDSIXLB3ISV
    >   secretKey: 6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK
    >   region: ''
    > 
    > db:
    >   host: navi-async-matrix-postgresql.storage.example.local
    >   port: 5432
    >   name: onpremise_navi_async_matrix
    >   user: dbuser_navi_async_matrix
    >   password: wNgJamrIym8UAcdX
    >   schema: public
    >   tls:
    >     enabled: false
    >     rootCert: ''
    >     cert: ''
    >     key: ''
    >     mode: verify-full
    > 
    > kafka:
    >   groupId: navi_async
    >   properties:
    >     bootstrap.servers: kafka.example.local:9092
    >     security.protocol: SASL_PLAINTEXT
    >     sasl.mechanism: SCRAM-SHA-512
    >     sasl.plain.username: kafka-async-matrix
    >   sensitiveProperties:
    >     sasl.plain.password: 1Y2u3gGvi6VjNHUt
    >   cancelTopic: navi.cancel.topic
    >   mergerGroupId: navi_async_matrix_merger
    >   mergerStatusTopic: navi.merger.status.topic
    >   mergerTaskTopic: navi.merger.task.topic
    >   attractTopic: navi.attract.status.topic
    >   oneToManyTopic: navi.one.to.many.topic
    >   vrpStatusTopic: navi.tsp.message.bus.topic
    >   findPlatformTopic: navi.find.platform.status.topic # для маршрутов на общественном транспорте
    >   maxMessageSizeBytes: 1048576
    >   taskTopicRules:
    >   - topic: navi.task.topic
    >     default: true
    >     type: car
    >   - topic: navi.ctx.task.topic # для маршрутов на общественном транспорте
    >     type: public-transport
    >     default: true
    >   attractTopicRules:
    >   - topic: navi.attract.task.topic
    >     default: true
    >     type: car
    >   # Для маршрутов на общественном транспорте
    >   findPlatformTopicRules:
    >   - topic: navi.find.platform.task.topic
    >     default: true
    >     type: public-transport
    > 
    > keys:
    >   url: http://keys-service-api/service/v1/keys
    >   token: DISTANCE_MATRIX_TOKEN
    > 
    > ingress:
    >   enabled: true
    >   className: nginx
    >   hosts:
    >     - host: navi-async-matrix.example.com
    >       paths:
    >         - path: /
    >           pathType: Prefix
    >   tls: []
    >   # - hosts:
    >   #   - navi-async-matrix.example.com
    >   #   secretName: secret.tls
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
        
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `dm`: настройки сервиса Distance Matrix Async API.
        
        -   `citiesUrl`: URL информации о городах, предоставляемой сервисом Navi-Castle.
        -   `merger`: настройки сервиса Distance Matrix Async Merger.
    -   `serviceAccount.create`: создать ли сервисный аккаунт.
        
    -   `s3`: настройки доступа к S3-совместимому хранилищу.
        
        -   `host`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
        -   `bucket`: имя бакета S3 для хранения данных запросов. По умолчанию Distance Matrix Async API удаляет все файлы старше 14 дней в бакете.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `region`: регион S3-совместимого хранилища.
    -   `db`: настройки доступа к серверу PostgreSQL.
        
        -   `host`: имя хоста или IP-адрес сервера.
            
        -   `port`: порт, на котором слушает сервер.
            
        -   `name`: имя базы данных.
            
        -   `user` и `password`: реквизиты для доступа к базе данных, указанной в параметре `name`. Пользователь должен быть либо владельцем этой базы данных, либо суперпользователем.
            
        -   `schema`: используемая схема PostgreSQL. Значение по умолчанию - `public`.
            
        -   `tls`: настройки mTLS-соединения с базой данных.
            
            -   `enabled`: включено ли mTLS-соединение с сервером PostgreSQL.
                
            -   `rootCert`: файл корневого сертификата.
                
            -   `cert`: сертификат сервера PostgreSQL.
                
            -   `key`: ключ сервера PostgreSQL.
                
            -   `mode`: уровень защиты, один из следующих:
                
                -   `verify-full` (рекомендуется): обеспечивается защита от прослушивания и атаки посредника.
                -   `verify-ca`: обеспечивается защита от прослушивания, защита от атаки посредника зависит от политики центра сертификации.
                -   `require`: обеспечивается защита от прослушивания.
                -   `prefer`: возможна защита от прослушивания, если это поддерживает сервер.
                -   `allow`: возможна защита от прослушивания, если этого требует сервер.
                -   `disable`: защита не обеспечивается.
    -   `kafka`: настройки доступа к брокеру Apache Kafka. Подробную схему взаимодействия сервисов через Apache Kafka см. в разделе [Архитектура сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#async-distance-matrix-api).
        
        -   `groupId`: идентификатор группы, которой принадлежит сервис Distance Matrix Async API.
            
        -   `properties`: параметры для доступа к серверу Kafka:
            
            > [!NOTE]
            > 
            > **Варианты подключения к серверу Kafka**
            > 
            > В этом примере конфигурационного файла описан способ подключения к серверу Kafka по логину и паролю. Вы также можете настроить аутентификацию по SSL или подключение без аутентификации: см. пояснения к блоку параметров `kafka.properties` на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-async-matrix/values.yaml).
            
            -   `bootstrap.servers`: URL сервера Kafka.
            -   `sasl.plain.username`: имя пользователя Kafka.
        -   `sensitiveProperties.sasl.plain.password`: пароль для пользователя Kafka.
            
        -   `cancelTopic`: название топика для отмены задач или получения информации об их завершении. Этот топик общий для Navi-Back и Navi-Attractor.
            
        -   `mergerGroupId`: идентификатор группы, которой принадлежит сервис Distance Matrix Async Merger.
            
        -   `mergerStatusTopic`: название топика для получения информации о статусе задач Distance Matrix Async Merger. Distance Matrix Async Merger записывает данные, а Distance Matrix Async API считывает их.
            
        -   `mergerTaskTopic`: название топика для получения задач Distance Matrix Async Merger. Distance Matrix Async API записывает данные, а Distance Matrix Async Merger считывает их.
            
        -   `attractTopic`: название топика для получения результатов задач от Navi-Attractor. Navi-Attractor записывает данные, а Distance Matrix Async API считывает их.
            
        -   `oneToManyTopic`: название топика для обмена информацией о статусах задач. Navi-Back записывает данные, а Distance Matrix Async API считывает их.
            
        -   `vrpStatusTopic`: название топика для обмена сообщениями с сервисом VRP Task Manager.
            
        -   `findPlatformTopic`: название топика для данных об остановочных платформах общественного транспорта.
            
        -   `maxMessageSizeBytes`: максимальный размер сообщений в байтах, которые можно передавать через Apache Kafka. Стандартное значение — 1 Мб. Если сообщение превышает этот порог, оно сохраняется и передаётся через S3-совместимое хранилище. При настройке параметра учитывайте время хранения данных в Apache Kafka (`retention_time`), размер очереди и политику очистки базы данных.
            
        -   `taskTopicRules`: информация о топиках, в которые сервис будет направлять запросы. Задаётся как список, в каждом элементе которого должны присутствовать два параметра:
            
            -   `topic`: название топика Navi-Back. Distance Matrix Async API записывает данные, а Navi-Back считывает их.
                
            -   `projects` или `default`: параметры, определяющие, какие запросы направлять в этот топик.
                
                Distance Matrix Async API распределяет запросы по топикам в зависимости от проекта, к которому они относятся. Для всех топиков, кроме топика по умолчанию, должна быть указана настройка `projects`, содержащая список проектов (см. [файл правил](#rules-file)). Для топика по умолчанию должна быть указана настройка `default: true`. В топик по умолчанию будут направляться запросы, относящиеся к проектам, не упомянутым в `projects` для других топиков.
                
                В конфигурации должен быть задан один и только один топик с настройкой `default: true`.
                
            -   `type`: тип транспорта для построения маршрутов.
                
        -   `attractTopicRules`: правила для соотнесения типов запросов с топиками.
            
            -   `topic`: название топика Navi-Attractor. Distance Matrix Async API записывает данные, а Navi-Attractor считывает их.
                
            -   `projects` или `default`: параметры, определяющие, какие запросы направлять в этот топик.
                
                Distance Matrix Async API распределяет запросы по топикам в зависимости от проекта, к которому они относятся. Для всех топиков, кроме топика по умолчанию, должна быть указана настройка `projects`, содержащая список проектов (см. [файл правил](#rules-file)). Для топика по умолчанию должна быть указана настройка `default: true`. В топик по умолчанию будут направляться запросы, относящиеся к проектам, не упомянутым в `projects` для других топиков.
                
                В конфигурации должен быть задан один и только один топик с настройкой `default: true`.
                
            -   `type`: тип транспорта для построения маршрутов.
                
        -   `findPlatformTopicRules`: правила для соотнесения типов запросов с топиками.
            
            -   `topic`: название топика для данных об остановочных платформах общественного транспорта.
                
            -   `projects` или `default`: параметры, определяющие, какие запросы направлять в этот топик.
                
                Distance Matrix Async API распределяет запросы по топикам в зависимости от проекта, к которому они относятся. Для всех топиков, кроме топика по умолчанию, должна быть указана настройка `projects`, содержащая список проектов (см. [файл правил](#rules-file)). Для топика по умолчанию должна быть указана настройка `default: true`. В топик по умолчанию будут направляться запросы, относящиеся к проектам, не упомянутым в `projects` для других топиков.
                
                В конфигурации должен быть задан только один топик с настройкой `default: true`.
                
            -   `type`: тип транспорта для построения маршрутов.
                
    -   `keys`: настройки сервиса ключей.
        
        -   `url`: URL сервиса ключей. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
        -   `token`: сервисный токен (см. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys)).
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-navi-async-matrix.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-navi-async-matrix.yaml navi-async-matrix 2gis-on-premise/navi-async-matrix
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис Navi Async gRPC proxy (опционально)

Установка Navi Async gRPC proxy обязательна, если запросы к Distance Matrix Async API будут приходить в формате gRPC.

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-async-grpc-proxy/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-navi-async-grpc-proxy.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > dm:
    >   url: http://navi-async-matrix.host
    >   port: 80
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `dm`: настройки доступа к сервису Distance Matrix Async API.
        
        -   `url`: URL хоста.
        -   `port`: порт, на котором слушает сервер.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-navi-async-grpc-proxy.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-navi-async-grpc-proxy.yaml navi-async-grpc-proxy 2gis-on-premise/navi-async-grpc-proxy
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис VRP Solver (опционально)

Установка VRP Solver обязательна, если вы планируете использовать TSP API.

1.  Создайте конфигурационный файл для установки VRP Solver с помощью Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-solver/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-vrp-solver.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > resources:
    >   limits:
    >     cpu: 1000m
    >     memory: 2Gi
    >   requests:
    >     cpu: 3000m
    >     memory: 8Gi
    > 
    > kafka:
    >   groupId: navi_vrp_solver
    >   properties:
    >     bootstrap.servers: kafka.example.local:9092
    >     security.protocol: SASL_PLAINTEXT
    >     sasl.mechanism: SCRAM-SHA-512
    >     sasl.plain.username: kafka-async-matrix
    >   sensitiveProperties:
    >     sasl.plain.password: 1Y2u3gGvi6VjNHUt
    >   taskTopic: navi.tsp.task.topic
    >   statusTopic: navi.tsp.status.topic
    > 
    > s3:
    >   url: http://navi-async-matrix-s3.storage.example.local:80
    >   dm:
    >     bucket: navi-async-matrix-bucket
    >     accessKey: TRVR4ESNMDDSIXLB3ISV
    >     secretKey: 6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK
    >   vrp:
    >     bucket: navi-vrp-bucket
    >     accessKey: TRVR4ESNMDDSIXLB3ISV
    >     secretKey: 6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK
    > 
    > # Для автомобильных и грузовых маршрутов
    > naviFront:
    >   url: http://navi-front/carrouting/6.0.1/global
    >   key: key
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `kafka`: настройки доступа к брокеру Apache Kafka.
        
        -   `groupId`: идентификатор группы, которой принадлежит сервис VRP Solver.
            
        -   `properties`: параметры для доступа к серверу Kafka:
            
            > [!NOTE]
            > 
            > **Варианты подключения к серверу Kafka**
            > 
            > В этом примере конфигурационного файла описан способ подключения к серверу Kafka по логину и паролю. Вы также можете настроить аутентификацию по SSL или подключение без аутентификации: см. пояснения к блоку параметров `kafka.properties` на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-solver/values.yaml).
            
            -   `bootstrap.servers`: URL сервера Kafka.
            -   `sasl.plain.username`: имя пользователя Kafka.
        -   `sensitiveProperties.sasl.plain.password`: пароль для пользователя Kafka.
            
        -   `taskTopic`: название топика для получения задач от VRP Task Manager.
            
        -   `statusTopic`: название топика для отправки запросов к VRP Task Manager.
            
    -   `s3`: настройки доступа к S3-совместимому хранилищу.
        
        -   `url`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
            
        -   `dm`: настройки доступа для хранения результатов расчётов матриц расстояний.
            
            -   `bucket`: имя бакета S3 для сервиса Distance Matrix Async API.
            -   `accessKey`: идентификатор ключа для доступа к бакету S3.
            -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `vrp`: настройки доступа для хранения результатов расчётов VRP.
            
            -   `bucket`: имя бакета S3.
            -   `accessKey`: идентификатор ключа для доступа к бакету S3.
            -   `secretKey`: секретный ключ для доступа к бакету S3.
    -   `naviFront`: настройки доступа к сервису Navi-Front для автомобильных и грузовых маршрутов.
        
        -   `url`: URL сервиса Navi-Front.
        -   `key`: API-ключ для доступа к сервису Navi-Front.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-vrp-solver.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-vrp-solver.yaml navi-vrp-solver 2gis-on-premise/navi-vrp-solver
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис VRP Task Manager (опционально)

Установка VRP Task Manager обязательна, если вы планируете использовать TSP API.

1.  Создайте конфигурационный файл для установки VRP Task Manager с помощью Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-task-manager/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-vrp-task-manager.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > 
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > resources:
    >   limits:
    >     cpu: 1000m
    >     memory: 2Gi
    >   requests:
    >     cpu: 3000m
    >     memory: 8Gi
    > 
    > kafka:
    >   solver:
    >     groupId: navi_vrp_task_manager
    >     properties:
    >       bootstrap.servers: kafka.example.local:9092
    >       security.protocol: SASL_PLAINTEXT
    >       sasl.mechanism: SCRAM-SHA-512
    >       sasl.plain.username: kafka-async-matrix
    >     sensitiveProperties:
    >       sasl.plain.password: 1Y2u3gGvi6VjNHUt
    >   dm:
    >     groupId: navi_vrp_task_manager
    >     properties:
    >       bootstrap.servers: kafka.example.local:9092
    >       security.protocol: SASL_PLAINTEXT
    >       sasl.mechanism: SCRAM-SHA-512
    >       sasl.plain.username: kafka-async-matrix
    >     sensitiveProperties:
    >       sasl.plain.password: 1Y2u3gGvi6VjNHUt
    >   taskTopic: navi.tsp.task.topic
    >   statusTopic: navi.tsp.status.topic
    >   messageBusTopic: navi.tsp.message.bus.topic
    > 
    > s3:
    >   url: http://navi-async-matrix-s3.storage.example.local:80
    >   publicUrl: http://navi-async-matrix-s3.storage.example.local:80
    >     vrp:
    >       bucket: navi-vrp-bucket
    >       accessKey: TRVR4ESNMDDSIXLB3ISV
    >       secretKey: 6gejRs5fyRGKIFjwkiBDaowadGLtmWs2XjEH18YK
    > 
    > db:
    >   host: navi-vrp-postgresql.storage.example.local
    >   port: 5432
    >   name: onpremise_navi_vrp
    >   user: dbuser_navi_vrp
    >   password: wNgJamrIym8UAcdX
    > 
    > keys:
    >   url: http://keys-service-api/service/v1/keys
    >   token: TSP_TOKEN
    > 
    > dm:
    >   url: http://navi-async-matrix.host
    >   key: key
    > 
    > cities:
    >   linkToCitiesFile: http://castle.svc/cities.conf
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
        
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements#resources).
        
    -   `kafka`: настройки доступа к брокеру Apache Kafka.
        
        -   `solver`: настройки для сервиса VRP Task Manager.
            
            -   `groupId`: идентификатор группы, которой принадлежит сервис VRP Task Manager.
                
            -   `properties`: параметры для доступа к серверу Kafka:
                
                > [!NOTE]
                > 
                > **Варианты подключения к серверу Kafka**
                > 
                > В этом примере конфигурационного файла описан способ подключения к серверу Kafka по логину и паролю. Вы также можете настроить аутентификацию по SSL или подключение без аутентификации: см. пояснения к блоку параметров `kafka.properties` на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-task-manager/values.yaml).
                
                -   `bootstrap.servers`: URL сервера Kafka.
                -   `sasl.plain.username`: имя пользователя Kafka.
            -   `sensitiveProperties.sasl.plain.password`: пароль пользователя Kafka.
                
        -   `dm`: настройки для сервиса Distance Matrix Async API.
            
            -   `groupId`: идентификатор группы, которой принадлежит сервис VRP Task Manager.
                
            -   `properties`: параметры для доступа к серверу Kafka:
                
                > [!NOTE]
                > 
                > **Варианты подключения к серверу Kafka**
                > 
                > В этом примере конфигурационного файла описан способ подключения к серверу Kafka по логину и паролю. Вы также можете настроить аутентификацию по SSL или подключение без аутентификации: см. пояснения к блоку параметров `kafka.properties` на [GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-vrp-task-manager/values.yaml).
                
                -   `bootstrap.servers`: URL сервера Kafka.
                -   `sasl.plain.username`: имя пользователя Kafka.
            -   `sensitiveProperties.sasl.plain.password`: пароль пользователя Kafka.
                
        -   `taskTopic`: название топика для отправки задач сервису VRP Solver.
            
        -   `statusTopic`: название топика для получения результатов решения задач от VRP Solver.
            
        -   `messageBusTopic`: название топика для обмена сообщениями с сервисом Distance Matrix Async API.
            
    -   `s3`: настройки доступа к S3-совместимому хранилищу.
        
        -   `url`: endpoint S3-совместимого хранилища в формате `HOST:PORT`.
            
        -   `publicUrl`: проксируемый адрес для доступа к S3-совместимому хранилищу.
            
        -   `vrp`: настройки доступа для хранения результатов расчётов VRP.
            
            -   `bucket`: имя бакета S3.
            -   `accessKey`: идентификатор ключа для доступа к бакету S3.
            -   `secretKey`: секретный ключ для доступа к бакету S3.
    -   `db`: настройки доступа к серверу PostgreSQL.
        
        -   `host`: имя хоста или IP-адрес сервера.
        -   `port`: порт, на котором слушает сервер.
        -   `name`: имя базы данных.
        -   `user` и `password`: реквизиты для доступа к базе данных, указанной в параметре `name`. Пользователь должен быть либо владельцем этой базы данных, либо суперпользователем.
    -   `keys`: настройки доступа к сервису API-ключей.
        
        -   `url`: URL сервиса ключей. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
        -   `token`: сервисный токен (см. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys)).
    -   `dm`: настройки доступа к Distance Matrix Async API.
        
        -   `url`: URL сервиса Distance Matrix Async API.
        -   `key`: API-ключ для доступа к сервису. См. инструкцию [Управление API-ключами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#managing-keys).
    -   `cities.linkToCitiesFile`: URL файла `cities.conf` c информацией о городах, доступных для VRP Task Manager.
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-vrp-task-manager.yaml`.
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-vrp-task-manager.yaml navi-vrp-task-manager 2gis-on-premise/navi-vrp-task-manager
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

#### Установите сервис Restrictions API (опционально)

Установка Restrictions API обязательна, если вы планируете использовать только собственную информацию о дорожных перекрытиях. Одновременное использование Restrictions API и поставляемых данных 2ГИС приведёт к некорректной работе: подробнее см. в разделе [Работа с дорожными перекрытиями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation#restrictions-api).

1.  Создайте конфигурационный файл для установки Restrictions API с помощью Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/navi-restrictions/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-restrictions.yaml**
    > 
    > ```yaml
    > dgctlDockerRegistry: docker.registry.example.com
    > imagePullSecrets: [onpremise-registry-creds]
    > 
    > naviBackHost: 'navi-back-directions-car'
    > naviCastleHost: 'navi-castle'
    > 
    > postgres:
    >   host: navi-restrictions-postgresql.storage.example.local
    >   port: 5432
    >   name: onpremise_restrictions
    >   user: dbuser_restrictions
    >   password: jwbK65iFrCCcNrkg
    > 
    > api:
    >   key: ''
    > 
    >   ingress:
    >     enabled: true
    >     className: nginx
    >     hosts:
    >       - host: navi-restrictions.example.com
    >         paths:
    >           - path: /
    >             pathType: Prefix
    >     tls: []
    >     # - hosts:
    >     #   - navi-restrictions.example.com
    >     #   secretName: secret.tls
    > 
    > cron:
    >   enabled: true
    >   schedule: '1 * * * *'
    >   concurrencyPolicy: Forbid
    >   successfulJobsHistoryLimit: 3
    >   failedJobsHistoryLimit: 3
    >   projects:
    >     - moscow
    >   maxAttributesFetcherRps: 25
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
        
    -   `naviBackHost`: имя хоста любого установленного сервиса Navi-Back.
        
    -   `naviCastleHost`: имя хоста Navi-Castle.
        
    -   `postgres`: настройки доступа к серверу PostgreSQL.
        
        -   `host`: имя хоста или IP-адрес сервера.
        -   `port`: порт, на котором слушает сервер.
        -   `name`: имя базы данных.
        -   `user` and `password`: реквизиты для доступа к базе данных, указанной в параметре `name`. Пользователь должен быть либо владельцем этой базы данных, либо суперпользователем.
    -   `api`: настройки API сервиса.
        
        -   `key`: API-ключ для взаимодействия с сервисами навигации. Должен совпадать с настройкой `restrictions.key` сервиса Navi-Castle.
        -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведенную конфигурацию для соответствия используемому вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
    -   `cron`: настройки cron-заданий ([Kubernetes CronJob](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)) для получения информации от сервисов навигации.
        
        -   `enabled`: флаг, определяющий, включено ли задание.
        -   `schedule`: расписание выполнения заданий в [cron-формате](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#schedule).
        -   `concurrencyPolicy`: политика одновременного выполнения ([concurrency policy](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#concurrency-policy)) для задания.
        -   `successfulJobsHistoryLimit`: ограничение на размер истории выполненных заданий.
        -   `failedJobsHistoryLimit`: ограничение на размер истории невыполненных заданий.
        -   `projects`: список проектов Navi-Back (см. [Файл правил](#rules-file)).
        -   `maxAttributesFetcherRps`: максимальное количество запросов к `edgeAttributesUrlTemplate` в секунду.
    -   `customCAs`: настройки пользовательских сертификатов.
        
        -   `bundle`: текстовое представление сертификата в формате [X.509 PEM public-key](https://www.rfc-editor.org/rfc/rfc7468#section-5.1).
        -   `certsPath`: директория для монтирования сертификата внутри контейнера.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-restrictions.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait-for-jobs --values ./values-restrictions.yaml navi-restrictions 2gis-on-premise/navi-restrictions
    ```
    
    В параметре `--version` укажите нужную версию API-платформы. Список версий см. в разделе [Релизы API-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/releases/api-platform).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    
3.  В конфигурационном файле Navi-Castle отредактируйте настройки `castle.restrictions` и `cron` следующим образом:
    
    ```yaml
    castle:
      restrictions:
        key: secret
        url: http://navi-restrictions.example.local
    
    cron:
      enabled:
        import: true
        restriction: true
      schedule:
        import: '*/10 * * * *'
        restriction: '*/10 * * * *'
      concurrencyPolicy: Forbid
      successfulJobsHistoryLimit: 3
      failedJobsHistoryLimit: 3
    ```
    
    Где:
    
    -   `castle`: настройки Navi-Castle.
        
        -   `restrictions.key`: ключ для взаимодействия с сервисом Restrictions API. Любая строка.
        -   `restrictions.url`: URL сервиса Restrictions API. **Этот URL должен быть доступен из всех подов вашего кластера Kubernetes.**
    -   `cron`: настройки cron-заданий ([Kubernetes CronJob](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)) для импорта данных. Cron-задание получает актуальные данные из хранилища артефактов установки и затем обновляет их на реплике Navi-Castle. Эти настройки одинаковы для всех реплик сервиса Navi-Castle.
        
        -   `enabled.import`, `enabled.restriction`: флаги, определяющие, включены ли задания для импорта данных о дорожных перекрытиях из сервиса Restrictions API. Если задания выключены, то ни одна из реплик Navi-Castle не будет получать обновления данных.
        -   `schedule.import`, `schedule.restriction`: расписания выполнения заданий в [cron-формате](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#schedule).
4.  Обновите сервис Navi-Castle, используя отредактированный конфигурационный файл `values-castle.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-castle.yaml navi-castle 2gis-on-premise/navi-castle
    ```
    
    В параметре `--version` укажите ту же версию API-платформы, что и при прошлом выполнении команды.
    

### 11.5. Проверьте работоспособность сервисов навигации

#### Проверьте сервис Navi-Castle

Чтобы проверить работу сервиса Navi-Castle:

1.  Пробросьте порт сервиса с помощью `kubectl`:
    
    ```bash
    kubectl port-forward navi-castle-0 7777:8080
    ```
    
2.  Отправьте GET-запрос на корневой endpoint (`/`) с использованием cURL или аналогичного инструмента:
    
    ```bash
    curl -Lv 'http://127.0.0.1:7777/'
    ```
    
    Вы должны получить в ответ HTML-страницу со списком всех файлов и папок, подобную этой:
    
    ```html
    <html>
        <head>
            <title>Index of /</title>
        </head>
        <body>
            <h1>Index of /</h1>
            <hr />
            <pre>
                <a href="../">../</a>
                <a href="lost%2Bfound/">lost+found/</a>          09-Mar-2022 13:33        -
                <a href="packages/">packages/</a>                09-Mar-2022 13:33        -
                <a href="index.json">index.json</a>              09-Mar-2022 13:33      634
                <a href="index.json.zip">index.json.zip</a>      09-Mar-2022 13:33      357
            </pre>
            <hr />
        </body>
    </html>
    ```
    

#### Проверьте сервис Navi-Back

Чтобы проверить работу инстанса Navi-Back:

1.  Пробросьте порт сервиса с помощью `kubectl`:
    
    ```bash
    kubectl port-forward service/navi-back-<service> 7777:8080
    ```
    
    Где `navi-back-<service>` — имя инстанса, который вы указывали на этапе [установки Navi-Back](#install-navi-back) (например, `navi-back-directions-car`).
    
2.  Создайте файл `data.json` с телом запроса к API навигации. Примеры запросов вы можете найти в документации сервисов навигации:
    
    -   [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview): маршруты для общественного транспорта, автомобилей, такси, велосипедов, самокатов, мотоциклов, экстренных служб, грузового транспорта и пешеходов.
    -   [Directions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/directions/examples): маршруты для автомобилей, такси, велосипедов, самокатов, мотоциклов, экстренных служб и пешеходов (для использования мобильным SDK).
    -   [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview): достижимые области на автомобиле.
    -   [Distance Matrix API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/distance-matrix/overview): матрицы расстояний.
    
    Проверку сервиса Distance Matrix Async API см. [ниже](#test-distance-matrix-async-api).
    
    Пример ниже содержит тело запроса к Directions API для построения автомобильного маршрута (приведён пример для Москвы):
    
    `data.json`
    
    ```json
    {
        "alternative": 1,
        "locale": "en",
        "point_a_name": "start",
        "point_b_name": "finish",
        "type": "jam",
        "points": [
            {
                "start": true,
                "type": "walking",
                "x": 37.616489,
                "y": 55.751225
            },
            {
                "start": false,
                "type": "walking",
                "x": 37.418451,
                "y": 55.68355
            }
        ]
    }
    ```
    
3.  Отправьте запрос с использованием cURL или аналогичного инструмента (пример для Directions API):
    
    ```bash
    curl -Lv 'http://127.0.0.1:7777/carrouting/6.0.0/global' -d @data.json
    ```
    
    Вы должны получить ответ со следующей структурой (пример для Directions API):
    
    ```json
    {
      "query": {..},
      "result": [{..}, {..}]
      "type": "result"
    }
    ```
    
    Примеры ответов для других сервисов навигации вы можете найти в их документации.
    

#### Проверьте сервис Navi-Splitter

Чтобы проверить работу сервиса Navi-Splitter:

1.  Создайте файл `data.json` с телом запроса к Distance Matrix API. Пример:
    
    ```json
    {
        "points": [
            {
                "lon": 37.5833,
                "lat": 55.7404
            },
            {
                "lon": 37.5803,
                "lat": 55.7696
            },
            {
                "lon": 37.6539,
                "lat": 55.7692
            },
            {
                "lon": 37.6546,
                "lat": 55.7415
            }
        ],
        "sources": [0, 1],
        "targets": [2, 3]
    }
    ```
    
2.  Отправьте запрос с использованием cURL или аналогичного инструмента:
    
    ```bash
    curl -Lv 'http://127.0.0.1:7777/get_dist_matrix' -d @data.json
    ```
    
    Вы должны получить ответ со следующей структурой:
    
    ```json
    {
        "generation_time": 1111,
        "routes":  [{..}, {..}]
    }
    ```
    

#### Проверьте сервис Navi-Router

Чтобы проверить работу сервиса Navi-Router:

1.  Сгенерируйте API-ключ в сервисе API-ключей. Подробнее см. в разделе [Ключи и токены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/api-keys).
    
2.  Пробросьте порт сервиса с помощью `kubectl`:
    
    ```bash
    kubectl port-forward navi-router-6864944c7-vrpns 7777:8080
    ```
    
3.  Создайте файл `data.json` с телом запроса к сервису навигации, идентичный файлу из раздела [Проверка работоспособности Navi-Back](#test-navi-back).
    
4.  Отправьте запрос с использованием cURL или аналогичного инструмента (пример для Directions API):
    
    ```bash
    curl -Lv 'http://127.0.0.1:7777/carrouting/6.0.0/global?key=API_KEY' -d @data.json
    ```
    
    Где `API_KEY` — API-ключ для доступа к сервисам навигации.
    
    Вы должны получить ответ, содержащий имя правила, например:
    
    ```text
    directions-car
    ```
    

#### Проверьте сервис Navi-Front

Чтобы проверить работу сервиса Navi-Front:

1.  Сгенерируйте API-ключ в сервисе API-ключей. Подробнее см. в разделе [Ключи и токены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/api-keys).
    
2.  Создайте файл `data.json` с телом запроса к сервису навигации, идентичный файлу из раздела [Проверка работоспособности Navi-Back](#test-navi-back).
    
3.  Отправьте запрос с использованием cURL или аналогичного инструмента (пример для Directions API):
    
    ```bash
    curl -Lv 'http://navi-front.example.com/carrouting/6.0.0/global?key=API_KEY' -d @data.json
    ```
    
    Где `API_KEY` — API-ключ для доступа к сервисам навигации.
    
    Вы должны получить ответ со следующей структурой:
    
    ```json
    {
      "query": {..},
      "result": [{..}, {..}]
      "type": "result"
    }
    ```
    

#### Проверьте сервис Distance Matrix Async API

Чтобы проверить работу сервиса Distance Matrix Async API:

1.  Сгенерируйте API-ключ в сервисе API-ключей. Подробнее см. в разделе [Ключи и токены](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/overview/api-keys).
    
2.  Создайте файл `data.json` с телом запроса (приведён пример для Москвы):
    
    ```json
    {
        "points": [
            {
                "lon": 37.573289,
                "lat": 55.699926
            },
            {
                "lon": 37.614402,
                "lat": 55.706847
            },
            {
                "lon": 37.552182,
                "lat": 55.675928
            },
            {
                "lon": 37.620315,
                "lat": 55.669625
            }
        ],
        "sources": [0, 1],
        "targets": [2, 3]
    }
    ```
    
3.  Отправьте запрос с использованием cURL или аналогичного инструмента:
    
    ```bash
    curl -Lv 'https://navi-async-matrix.example.com/create_task/get_dist_matrix?key=API_KEY' --header 'Content-Type: application/json' -d @data.json
    ```
    
    Где `API_KEY` — API-ключ для доступа к сервисам навигации.
    
    Вы должны получить ответ со следующей структурой:
    
    ```json
    {
        "task_id": "{TASK_ID}",
        "message": "success add task",
        "status ": "success"
    }
    ```
    
4.  Выполните запрос статуса задачи, подставив в URL параметр `TASK_ID`, полученный в ответе на предыдущем шаге:
    
    ```bash
    curl -Lv 'https://navi-async-matrix.example.com/result/get_dist_matrix/{TASK_ID}'
    ```
    
    При необходимости выполните запрос несколько раз, пока задача будет выполняться. Спустя какое-то время в ответ на очередной запрос вы должны получить ответ со следующей структурой:
    
    ```json
    {
        "task_id": "{TASK_ID}",
        "status": "TASK_DONE",
        "code": 200,
        "message": "1670066296399691644\ncalc_time_ms=485\nattract_time=21\nbuild_time=58\npoints_count=4\nsource_count=2\ntarget_count=2",
        "result_link": "http://artifacts.example.com/navi-async-matrix/{TASK_ID}.response.json"
    }
    ```
    
5.  Скачайте результат вычислений по URL, полученному в поле `result_link` на предыдущем шаге. Убедитесь, что результат представляет собой валидный JSON-файл. Пример:
    
    ```json
    {
        "generation_time": 94.0,
        "routes": [
        {
        "status": "OK",
        "source_id": 0,
        "target_id": 2,
        "distance": 7996,
        "duration": 728,
        "reliability": 1.0
        },
        ...
        ],
        "attract_time": 21.0,
        "build_matrix_time": 58.0
    }
    ```
    

#### Проверьте сервис Restrictions API

Чтобы проверить работу сервиса Restrictions API:

1.  Создайте файл `data.json` с телом запроса (приведён пример для Москвы):
    
    ```json
    {
        "start_time": "2022-07-03T20:30:00.000Z",
        "end_time": "2029-08-28T23:59:00.000Z",
        "lat": 55.75291,
        "lon": 37.6113,
        "is_whole_road": false
    }
    ```
    
2.  Отправьте запрос с использованием cURL или аналогичного инструмента:
    
    ```bash
    curl -Lv 'http://navi-restrictions:7777/points/' --header 'Content-Type: application/json' -d @data.json
    ```
    
    Вы должны получить ответ со следующей структурой:
    
    ```json
    [
        {
            "edge_geometry": "LINESTRING(37.610827 55.752269, 37.610958 55.752424, 37.611215 55.752690, 37.611287 55.752790, 37.611356
            55.752894, 37.611798 55.753816)",
            "restriction_id": "{RESTRICTION_ID}",
            "start_time": "2022-07-05T14:13:35.936000+00:00",
            "end_time": "2029-08-28T23:59:00+00:00",
            "is_2gis": false
        }
    ]
    ```
    
3.  Проверьте, что перекрытие появилось в системе:
    
    ```bash
    curl -Lv 'http://navi-restrictions:7777/restrictions/'
    ```
    
4.  Удалите перекрытие:
    
    ```bash
    curl --request DELETE 'http://navi-restrictions:7777/restrictions/{RESTRICTION_ID}'
    ```
    
    Где `{RESTRICTION_ID}` — значение поля `restriction_id` в ответе на запрос в шаге 2.
    

## 12\. Установка мобильного SDK

### 12.1. Перед установкой

1.  Ознакомьтесь с:
    
    -   [архитектурой мобильного SDK в комплексе On-Premise](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/mobilesdk);
    -   [документацией Android Mobile SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/overview);
    -   [документацией iOS Mobile SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/overview);
    -   [документацией Flutter Mobile SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/flutter/sdk/overview).
2.  Обратитесь в службу поддержки On-Premise, чтобы получить:
    
    -   Файл ключа для использования SDK. При обращении в поддержку уточните:
        
        -   Ключ должен быть настроен на использование в режиме **On-Premise**.
        -   App ID ключа должен соответствовать `applicationId`/`bundleId` приложения, в котором подключается мобильный SDK.
        
        Также вы можете запросить включение Wildcard в ключе для использования каскадного App ID. Например, если в ключе включен Wildcard и установлено значение `com.geo.app` для App ID, то с этим ключом мобильный SDK можно использовать в приложениях с `applicationId`/`bundleId` типа `com.geo.app.testing`, `com.geo.app.staging`, `com.geo.app.dev` и другими.
        
    -   Конфигурационный файл `vendor-config.jsonx` с настроенными сервисами On-Premise.
        
        В этом файле помимо URL сервисов указан идентификатор ключа из [Сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) в поле `dgis/native-sdk/keys/user_web_api_key_for_on_premise`. Этот идентификатор пользователь сервиса может задавать самостоятельно на основе ключей из [Сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys).
        

### 12.2. Установите мобильный SDK

1.  Установите мобильный SDK, следуя инструкциям:
    
    -   для [Android-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/overview),
    -   для [iOS-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/overview).
2.  При инициализации SDK в своём приложении подключите `vendor-config.jsonx`, следуя инструкциям:
    
    -   для [Android-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/android/sdk/start#vendor-config),
    -   для [iOS-платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/ios/sdk/start#vendor-config).
