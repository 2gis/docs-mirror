# Подготовка к установке

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/preparation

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
    | Версии компонентов поставки | `core: <core-version>`  <br>`api-platform: <api-platform-version>` | Блок `components` в файле `dgctl-config.yaml`: см. [Конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/config). |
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
| `manifest unknown` или `not found` при выполнении `helm pull` | В параметре `--version` указана версия, которой нет в реестре. Сверьте значение с блоком `components` в файле `dgctl-config.yaml` и с номерами версий компонентов в разделах релизов: см. [Конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/config). |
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

Этот хост будет обслуживать утилиту [2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/overview). Хост должен быть доступен в публичной сети: см. [Подготовка сетевой инфраструктуры](#prepare-network-infrastructure).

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
> Для загрузки артефактов установки используется [утилита 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/overview). Перед запуском утилиты убедитесь, что у вашего пользователя есть права на запуск Docker без использования `sudo`. В обратном случае возникнут ошибки загрузки.

#### Использование одного хоста

1.  Зайдите по SSH на хост `example.com`.
    
2.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/config).
    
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
    
3.  Загрузите артефакты установки в файловую систему с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/overview):
    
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
    > Подробнее см. в [Справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/help).
    

#### Использование двух хостов с разными доступами

При использовании двух хостов загрузите артефакты установки с серверов обновления 2ГИС и перенесите их в S3-совместимое хранилище. Для этого вы можете использовать утилиту 2GIS CLI (рекомендуется) или другой клиент для работы с S3.

1.  Зайдите по SSH на хост `example-external.com`.
    
2.  Создайте директорию для скачивания артефактов установки. Вы можете сохранить путь к ней в переменной окружения `COPY_DIR`. Например:
    
    ```bash
    COPY_DIR=/mnt/dgctl-source
    ```
    
3.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/config).
    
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
    
4.  Загрузите артефакты установки в файловую систему с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/overview):
    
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
    > Если вы используете утилиту 2GIS CLI версии 2, дополнительно укажите параметр `--version` с нужной версией программного комплекса On-Premise. Подробнее см. в [Справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/help).
    
5.  Перенесите директорию `COPY_DIR` с `example-external.com` на `example-internal.com`.
    
6.  Зайдите по SSH на хост `example-internal.com`.
    
7.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/config).
    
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
    
8.  Загрузите артефакты установки в реестр Docker и S3-совместимое хранилище с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/overview/2gis-cli/overview):
    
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
