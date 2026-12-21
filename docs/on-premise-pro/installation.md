# Установка 2ГИС Про

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/installation

> [!NOTE]
>
> **Пароли и ключи приведены для примера**
>
> При реальной установке используйте более сложные и надёжные пароли.

## 1\. Подготовьтесь к установке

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
    | Версии компонентов поставки | `core: <core-version>`  <br>`api-platform: <api-platform-version>` | Блок `components` в файле `dgctl-config.yaml`: см. [Конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/config). |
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
| `manifest unknown` или `not found` при выполнении `helm pull` | В параметре `--version` указана версия, которой нет в реестре. Сверьте значение с блоком `components` в файле `dgctl-config.yaml` и с номерами версий компонентов в разделах релизов: см. [Конфигурационный файл 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/config). |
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

Этот хост будет обслуживать утилиту [2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/overview). Хост должен быть доступен в публичной сети: см. [Подготовка сетевой инфраструктуры](#prepare-network-infrastructure).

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
> Для загрузки артефактов установки используется [утилита 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/overview). Перед запуском утилиты убедитесь, что у вашего пользователя есть права на запуск Docker без использования `sudo`. В обратном случае возникнут ошибки загрузки.

#### Использование одного хоста

1.  Зайдите по SSH на хост `example.com`.
    
2.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/config).
    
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
    
3.  Загрузите артефакты установки в файловую систему с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/overview):
    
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
    > Подробнее см. в [Справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/help).
    

#### Использование двух хостов с разными доступами

При использовании двух хостов загрузите артефакты установки с серверов обновления 2ГИС и перенесите их в S3-совместимое хранилище. Для этого вы можете использовать утилиту 2GIS CLI (рекомендуется) или другой клиент для работы с S3.

1.  Зайдите по SSH на хост `example-external.com`.
    
2.  Создайте директорию для скачивания артефактов установки. Вы можете сохранить путь к ней в переменной окружения `COPY_DIR`. Например:
    
    ```bash
    COPY_DIR=/mnt/dgctl-source
    ```
    
3.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/config).
    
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
    
4.  Загрузите артефакты установки в файловую систему с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/overview):
    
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
    > Если вы используете утилиту 2GIS CLI версии 2, дополнительно укажите параметр `--version` с нужной версией программного комплекса On-Premise. Подробнее см. в [Справке по командам и аргументам 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/help).
    
5.  Перенесите директорию `COPY_DIR` с `example-external.com` на `example-internal.com`.
    
6.  Зайдите по SSH на хост `example-internal.com`.
    
7.  Создайте конфигурационный файл `dgctl-config.yaml`. В блоке `components` укажите версии всех компонентов, которые входят в вашу поставку. Подробное описание доступных параметров см. в описании [конфигурационного файла 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/config).
    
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
    
8.  Загрузите артефакты установки в реестр Docker и S3-совместимое хранилище с помощью [утилиты 2GIS CLI](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/2gis-cli/overview):
    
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

## 2\. Выполните предварительные шаги

1.  Ознакомьтесь с:
    
    -   [архитектурой сервисов 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/architecture/pro-architecture);
    -   [архитектурой программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/architecture/solution-architecture);
    -   [системными требованиями](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/requirements).
2.  Установите сервисы API-платформы:
    
    1.  [Сервис лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license).
        
        После установки получите лицензию, проверьте её статус и сохраните endpoint сервиса лицензий.
        
    2.  [Сервис API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys).
        
        После установки получите:
        
        -   cервисные токены для сервисов Tiles API, Catalog APIs, Isochrone API и 2ГИС Про;
            
        -   API-ключ c доступом к сервисам MapGL JS API, Catalog APIs, Search API и Isochrone API.
            
            | Сервис | Что получить | Где используется |
            | --- | --- | --- |
            | Tiles API | Сервисный токен | Конфигурация Tiles API. |
            | MapGL JS API | API-ключ | Параметр `ui.mapgl.key` в Pro UI. |
            | Catalog APIs | Сервисный токен и API-ключ | Конфигурация Catalog APIs и параметр `catalog.key` в Pro API. |
            | Isochrone API | Сервисный токен и API-ключ | Параметр `navi.key` в Pro API |
            | 2ГИС Про | Сервисный токен | Конфигурация Pro API. |
            
    3.  [API карт](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps).
        
        Установите обязательные компоненты:
        
        -   Tiles API — при установке задайте `types[0].kind: web` и укажите сервисный токен Map Tiles API для доступа к векторным данным, полученный на предыдущем шаге.
        -   MapGL JS API — после установки сохраните endpoint сервиса и API-ключ для настройки Pro UI.
    4.  [API поиска](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search).
        
        Установите обязательные компоненты:
        
        -   Search API — после установки сохраните endpoint сервиса настройки Pro API.
        -   Catalog APIs — укажите сервисный токен, полученный на предыдущем шаге. После установки сохраните endpoint сервиса и ключ Catalog APIs для настройки Pro API.
    5.  [API навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi).
        
        -   Убедитесь, что в [файле правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file) `rules.yaml` есть правило для Isochrone API. В параметре `queries` укажите тип запроса `get_hull`, а в `routing` — типы транспорта, для которых нужно рассчитывать зоны доступности. Можно добавить эти значения в подходящее существующее правило или создать отдельное:
            
            ```yaml
            - name: isochrone
              queries: ["get_hull"]
              routing: ["driving", "pedestrian"]
            ```
            
        -   Установите обязательные компоненты:
            
            -   Navi-Castle;
            -   Navi-Back;
            -   Navi-Router — в параметре `keys.apis.isochrone-api` укажите сервисный токен Isochrone API;
            -   Navi-Front.
        -   После установки сохраните:
            
            -   endpoint сервиса Navi-Front;
            -   API-ключ для Isochrone API для настройки Pro API.
3.  Соберите данные, заданные или полученные на предыдущих шагах:
    
    | Объект | Пример значения | Как получить значение |
    | --- | --- | --- |
    | Endpoint реестра Docker для хранения образов сервисов | `docker.registry.example.com` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Endpoint S3-совместимого хранилища артефактов установки | `artifacts.example.com` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Имя бакета для хранения артефактов | `onpremise-artifacts` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Идентификатор ключа для доступа к артефактам установки | `AKIAIOSFODNN7EXAMPLE` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Секрет ключа для доступа к артефактам установки | `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY` | См. [Получение артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#artifacts) |
    | Endpoint сервиса лицензий | `https://license` | См. [Установка сервиса лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-license) |
    | Endpoint MapGL JS API | `http://mapgl-js-api` | См. [Установка API для работы с картами](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-maps) |
    | Endpoint Catalog APIs | `http://catalog-api` | См. [Установка API для работы с поиском](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search) |
    | Endpoint Search API | `http://search-api` | См. [Установка API для работы с поиском](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-search) |
    | Endpoint API навигации | `http://navi-front` | См. [Установка API для работы с навигацией](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi) |
    | API-ключи | `MAPGL_KEY`  <br>`CATALOG_KEY`  <br>`NAVI_KEY` | См. [Установка сервиса API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-keys) |
    
4.  Убедитесь, что удовлетворены требования к ресурсам, приведённые в Helm-чартах:
    
    -   [Pro API](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/pro-api/values.yaml),
    -   [Pro UI](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/pro-ui/values.yaml).
    
    Подробнее о том, как это сделать, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/requirements).
    
    > [!NOTE]
    > 
    > **Используйте чарты, соответствующие версии 2ГИС Про**
    > 
    > Содержание Helm-чартов, описанное в данном разделе, актуально для последней версии 2ГИС Про (см. [Релизы 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases)). Чтобы изучить параметры для предыдущих версий, откройте нужный [values.yaml в GitHub](https://github.com/2gis/on-premise-helm-charts/blob/master/charts) и в списке тегов слева выберите тег `Pro-<версия>`.
    
5.  Определите доменные имена для сервиса 2ГИС Про. Например:
    
    -   Доменное имя для API-бэкенда: `pro-api.example.com`
    -   Доменное имя для Permissions UI: `pro-permissions-api.example.com`
    -   Доменное имя для фронтенда: `pro-ui.example.com`

## 3\. Подготовьте инфраструктуру

> [!NOTE]
>
> **Настройка аналогов из реестра Минцифры**
>
> Если вместо PostgreSQL и Apache Kafka вы используете аналоги из реестра Минцифры, для инструкций по их настройке обратитесь к официальной документации этих сервисов.

### Настройте PostgreSQL

1.  Разместите кластер PostgreSQL с доменным именем `pro-postgresql.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `5432`.
    
2.  Подключитесь к кластеру от имени суперпользователя (обычно это `postgres`).
    
3.  Создайте пользователя баз данных и установите пароль для него:
    
    ```sql
    create user dbuser_pro password '';
    ```
    
4.  Создайте базы данных, принадлежащие этому пользователю:
    
    ```sql
    create database onpremise_pro owner dbuser_pro;
    create database onpremise_pro_tasks owner dbuser_pro;
    ```
    

### Настройте S3-хранилище

1.  Разместите S3-совместимое хранилище с доменным именем `pro-s3.storage.example.local` в приватной сети. Предполагается, что хранилище работает на стандартном порту `80`.
    
2.  Создайте ключи для подключения к сервису. Запомните реквизиты.
    
    **Пример:**
    
    -   Ключ доступа: `AKIAIOSFODNN7EXAMPLE`.
    -   Секретный ключ: `wJalrXUtnFEMIK7MDENGbPxRfiCYEXAMPLEKEY`.
3.  Определите названия бакетов, которые будут использоваться для сервиса.
    
    **Пример:**
    
    -   Бакет с наборами данных, агрегатами и фильтрами (`assetsDataBucket`): `assets`.
    -   Бакет с наборами данных, агрегатами и фильтрами, созданными пользователем (`userAssetsDataBucket`): `user_assets`.
    -   Бакет с подготовленными данными слоя (`layerDataBucket`): `layer_data`.
    -   Бакет для хранения снапшотов (`snapshotBucket`): `snapshots`.
    -   Бакет для хранения статичных ресурсов (`resourcesBucket`): `resources`.

### Настройте Elasticsearch

1.  Разместите кластер Elasticsearch с доменным именем `pro-elastic.storage.example.local` в приватной сети. Предполагается, что кластер работает на порту `9200`.
    
2.  Создайте пользователя для подключения к сервису. Запомните его реквизиты.
    
    **Пример:**
    
    -   Имя пользователя: `elasticsearch`.
    -   Пароль: `elasticsearch_password`.

### Настройте Apache Kafka

1.  Разместите кластер Apache Kafka с доменным именем `pro-kafka.storage.example.local` в приватной сети. Предполагается, что кластер работает на стандартном порту `9092`.
    
2.  Создайте пользователя для подключения к сервису. Запомните его реквизиты.
    
    **Пример:**
    
    -   Имя пользователя: `kafka`.
    -   Пароль: `kafka_password`.
3.  (Рекомендуется) Настройте топики Apache Kafka следующим образом:
    
    | Имя топика | Передаваемые данные | Рекомендуемые настройки |
    | --- | --- | --- |
    | `kafka.importTasksTopic.name` | Задачи на импорт пользовательских наборов данных | <br><br>-   Максимальный размер сообщения — 5 Мб (`max.message.bytes: 5242880`).<br>-   Период хранения файла лога — 3 дня (`retention.ms: 259200000`). См. подробные рекомендации по выбору значения ниже.<br>-   Формат сжатия — Gzip (`compression.type: gzip`).<br><br> |
    | `kafka.assetDataTopic.name` | Объекты пользовательских наборов данных | <br><br>-   Максимальный размер сообщения — 5 Мб (`max.message.bytes: 5242880`).<br>-   Период хранения файла лога — 5 дней (`retention.ms: 432000000`). См. подробные рекомендации по выбору значения ниже.<br>-   Формат сжатия — Gzip (`compression.type: gzip`).<br><br> |
    | `kafka.permissionsTopic.name` | Сообщения об изменении прав доступа | <br><br>-   Максимальный размер сообщения — 5 Мб (`max.message.bytes: 5242880`).<br>-   Период хранения файла лога — 1 день (`retention.ms: 86400000`). См. подробные рекомендации по выбору значения ниже.<br>-   Формат сжатия — Gzip (`compression.type: gzip`).<br><br> |
    | `kafka.eventsTopic.name` | Различные события | <br><br>-   Максимальный размер сообщения — 20 Мб (`max.message.bytes: 20000000`).<br>-   Период хранения файла лога — 1 день (`retention.ms: 86400000`). См. подробные рекомендации по выбору значения ниже.<br>-   Максимальный размер данных для хранения — 500 Мб (`retention.bytes: 524288000`).<br>-   Формат сжатия — Gzip (`compression.type: gzip`).<br><br> |
    
    Параметр `retention.ms` определяет гарантированное время хранения сообщений в Apache Kafka и используется как буфер на случай деградации или недоступности потребителей (consumers) и соответствующих сервисов. Значение параметра следует выбирать исходя из скорости обработки очереди и допустимого времени восстановления системы. Более высокое значение снижает риск потери данных при инцидентах, но избыточное увеличение не даёт дополнительной надёжности, при этом увеличивает расход дискового пространства и время восстановления кластера.
    
    Указанные значения параметра `retention.ms` — рекомендуемые, так как помогают сохранить баланс между надёжностью хранения данных и эксплуатационными затратами. Вы можете изменять значения, если это обосновано нагрузкой, архитектурными особенностями или требованиями к времени восстановления.
    
    Полное описание настроек см. в [документации Apache Kafka](https://kafka.apache.org/documentation/).
    

## 4\. Установите 2ГИС Про

### Установите Pro API

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/pro-api/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-pro-api.yaml**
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
    >   manifest: manifests/pro/1640661259.json
    >   region: ''
    >   disablePayloadSigning: false
    > 
    > api:
    >   ingress:
    >     enabled: true
    >     className: nginx
    >     annotations:
    >       nginx.ingress.kubernetes.io/proxy-body-size: 100m
    >       nginx.ingress.kubernetes.io/proxy-connect-timeout: '120'
    >       nginx.ingress.kubernetes.io/proxy-read-timeout: '120'
    >       nginx.ingress.kubernetes.io/proxy-send-timeout: '120'
    >       nginx.ingress.kubernetes.io/enable-cors: 'true'
    >       nginx.ingress.kubernetes.io/cors-allow-credentials: 'true'
    >       nginx.ingress.kubernetes.io/cors-allow-origin: 'https://pro-ui.example.com'
    >       nginx.ingress.kubernetes.io/cors-allow-methods: 'GET, PUT, POST, DELETE, PATCH, OPTIONS'
    >       nginx.ingress.kubernetes.io/cors-allow-headers: 'DNT,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization,x-share-token,x-auth-token,x-brand,pragma'
    >       nginx.ingress.kubernetes.io/proxy-buffer-size: 256k
    >       nginx.ingress.kubernetes.io/proxy-buffering: 'on'
    >       nginx.ingress.kubernetes.io/proxy-buffers-number: '4'
    >     hosts:
    >       - host: pro-api.example.com
    >         paths:
    >           - path: /
    >             pathType: Prefix
    >     tls: []
    >     # - hosts:
    >     #   - pro-api.example.com
    >     #   secretName: secret.tls
    > 
    >   pod:
    >     imagePullSecrets: [onpremise-registry-creds]
    >     resources:
    >       requests:
    >         cpu: 400m
    >         memory: 256M
    >       limits:
    >         cpu: 1
    >         memory: 1024M
    >   settings:
    >     licenseKey: ''
    >     corsOrigins: ''
    >     auth:
    >       url: https://keycloak.example.com
    >       apiKey: ''
    >       type: openid10
    >       userInfoEndpoint: realms/Pro/protocol/openid-connect/userinfo
    >       autoRegisterUsers: true
    > 
    > permissions:
    >   ingress:
    >     className: nginx
    >     enabled: true
    >     hosts:
    >     - host: pro-permissions-api.example.com
    >       paths:
    >       - path: /
    >         pathType: Prefix
    >     tls:
    >     # - hosts:
    >     #   - pro-permissions-api.example.com
    >     #   secretName: secret.tls
    >   settings:
    >     auth:
    >       enabled: true
    >       apiKey: ''
    >       uiRequiredRoles:
    >       - permAdmin
    >     # Только для новых пользователей
    >     defaultPermissions:
    >       openProUi: true
    >       assets: ['*']
    >       territories: ['*']
    >       addUserAssets:
    >         allow: true
    >         quantity: 1000
    >         fileSize: 100
    >       isochrones: 1000
    > 
    > authProvider:
    >   enabled: true
    >   schema: Basic
    >   host: https://pro-permissions-api.example.com
    >   allowedHosts:
    >   - ['*']
    >   # Если в параметре authProvider.schema указано значение Basic
    >   basic:
    >     users:
    >     - username: 'admin'
    >       password: 'password'
    >       roles:
    >       - 'permAdmin'
    >   # Если в параметре authProvider.schema указано значение Oidc
    >   oidc:
    >     authority: ''
    >     clientId: ''
    >     clientSecret: ''
    >     nameClaim: ''
    >     roleClaim: ''
    > 
    > license:
    >   url: 'https://license.svc'
    > 
    > s3:
    >   assetsDataBucket: 'pro-assets'
    >   userAssetsDataBucket: 'pro-userassets'
    >   layerDataBucket: 'pro-layers'
    >   snapshotBucket: 'pro-snapshot'
    >   resourcesBucket: 'pro-resources'
    > 
    > postgres:
    >   api:
    >     rw:
    >       host: 'pro-postgresql.storage.example.local'
    >       port: 5432
    >       name: 'onpremise_pro'
    >       username: 'dbuser_pro'
    >       password: ''
    >     ro: {}
    >   tasks:
    >     rw:
    >       host: 'pro-postgresql.storage.example.local'
    >       port: 5432
    >       name: 'onpremise_pro_tasks'
    >       username: 'dbuser_pro'
    >       password: ''
    >     ro: {}
    >   permissions:
    >     rw:
    >       host: 'pro-postgresql.storage.example.local'
    >       port: 5432
    >       name: 'onpremise_pro'
    >       username: 'dbuser_pro'
    >       password: ''
    >     ro: {}
    > 
    > kafka:
    >   bootstrapServers: 'kafka:9092'
    >   securityProtocol: SaslPlaintext
    >   createTopics: true
    >   sasl:
    >     mechanism: Plain
    >     username: kafka-user
    >     password: kafka-password
    >   assetTopicsReaderGroupId: pro.asset.gr
    >   importTasksTopic:
    >     name: pro.tasks
    >     readerGroupId: pro.import.gr
    >   assetDataTopic:
    >     name: pro.assetdata
    >   permissionsTopic:
    >     name: pro.permissions
    >     readerGroupId: pro.permissions.gr
    >   eventsTopic:
    >     name: pro.events
    >     readerGroupId: pro.events.gr
    >   refreshAssetsIntervalMinutes: 60
    > 
    > elastic:
    >   username: ''
    >   password: ''
    >   secure: false
    >   nodes:
    >     - port: 9200
    >       host: pro-elastic.storage.example.local
    > 
    > redis:
    >   host: 'redis.svc'
    >   port: '6379'
    > 
    > catalog:
    >   url: 'http://catalog-api.svc'
    >   key: ''
    > 
    > navi:
    >   url: 'http://navi-front.svc'
    >   key: ''
    > 
    > search:
    >   url: 'http://search-api.svc'
    > 
    > assetImporter:
    >   appName: asset-importer
    >   repository: 2gis-on-premise/pro-importer
    >   schedule: 0 18 * * *
    >   backoffLimit: 2
    >   successfulJobsHistoryLimit: 3
    >   failedJobsHistoryLimit: 3
    >   nodeSelector: {}
    >   settings:
    >     maxParallelJobs: 4
    >   startOnDeploy: true
    > ```
    
    Где:
    
    -   `dgctlDockerRegistry`: endpoint вашего реестра Docker, в котором находятся образы сервисов программного комплекса 2ГИС в формате `HOST:PORT`.
        
    -   `dgctlStorage`: настройки доступа к хранилищу артефактов установки.
        
        -   `host`: endpoint S3-совместимого хранилища артефактов установки в формате `HOST:PORT`.
        -   `secure`: использовать ли HTTPS для работы с S3-совместимым хранилищем. Значение по умолчанию: `false`.
        -   `bucket`: имя бакета S3.
        -   `accessKey`: идентификатор ключа для доступа к бакету S3.
        -   `secretKey`: секретный ключ для доступа к бакету S3.
        -   `manifest`: путь до файла с манифестом в формате `manifests/pro/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
        -   `disablePayloadSigning`: отключить ли проверку целостности данных. Если S3-совместимое хранилище не поддерживает AWS Signature Version 4 streaming, значение должно быть `true`. Значение по умолчанию: `false`.
    -   `api`: переменные окружения.
        
        -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведённую конфигурацию для используемого вами Ingress. **URL, указанный в параметре `api.ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
            
            -   `annotations`: [аннотации Kubernetes](https://github.com/kubernetes/ingress-nginx/blob/main/docs/user-guide/nginx-configuration/annotations.md), предназначенные для настройки поведения nginx Ingress-контроллера.
                
                Если CORS обрабатывается Ingress-контроллером, настройте его независимо от `settings.corsOrigins`. Для этого укажите для `nginx.ingress.kubernetes.io/cors-allow-credentials` значение `true`, а в `nginx.ingress.kubernetes.io/cors-allow-origin` укажите источник запроса.
                
        -   `pod.imagePullSecrets`: [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) для доступа к реестру Docker, в котором находятся образы сервисов программного комплекса 2ГИС.
            
        -   `pod.resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/requirements#resources).
            
        -   `settings.licenseKey`: лицензионный ключ 2ГИС Про. Чтобы получить ключ, обратитесь к менеджеру 2ГИС или вашему поставщику.
            
        -   `settings.corsOrigins`: политика CORS. Если значение пустое, любому источнику разрешается выполнять запросы к сервису Pro API. Значение `*` не поддерживается. Если CORS настраивается в Ingress или прокси, настройте разрешённые источники там: см. блок настроек `api.ingress.annotations`.
            
        -   `settings.auth`: настройки сервиса аутентификации.
            
            -   `url`: URL сервиса аутентификации.
            -   `apiKey`: API-ключ для доступа к сервису аутентификации.
            -   `type`: тип аутентификации. Возможные значения: `openid10` для протокола [OpenID 1.0/OAuth 2.0](https://openid.net/specs/openid-connect-core-1_0.html); `urbi` для внутреннего протокола Urbi.
            -   `userInfoEndpoint`: путь к endpoint-у [Userinfo](https://openid.net/specs/openid-connect-core-1_0.html#UserInfo).
            -   `autoRegisterUsers`: регистрировать ли новых пользователей автоматически при первом входе.
    -   `permissions`: настройки Permissions API.
        
        -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) для Permissions API. Адаптируйте приведённую конфигурацию для используемого вами Ingress. **URL, указанный в параметре `permissions.ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes.**
            
            -   `enabled`: включить ли Ingress для сервиса.
            -   `className`: имя класса Ingress-контроллера.
            -   `hosts[0].host`: доменное имя для Ingress.
            -   `hosts[0].paths[0].path`: путь для Ingress.
            -   `hosts[0].paths[0].pathType`: тип пути для Ingress.
            -   `tls`: конфигурация TLS.
        -   `settings.auth.enabled`: включить ли аутентификацию. Значение параметра должно быть согласовано со значением `authProvider.enabled`: либо оба со значением `true`, либо оба со значением `false`.
            
        -   `settings.auth.apiKey`: ключ доступа к Permissions API для выполнения авторизованных действий. Обязателен, если у параметра `permissions.settings.auth.enabled` значение `true`.
            
        -   `settings.auth.uiRequiredRoles`: роли пользователей, необходимые для доступа к Permissions UI. Значения должны совпадать с ролями, определёнными в конфигурации `authProvider`. Обязателен, если у параметра `permissions.settings.auth.enabled` значение `true`.
            
        -   `settings.defaultPermissions`: настройки доступа по умолчанию для новых пользователей.
            
            -   `openProUi`: доступ к Pro UI. Значение по умолчанию: `true`.
            -   `assets`: список идентификаторов системных наборов данных, к которым предоставляется доступ. Значение `['*']` предоставляет доступ ко всем наборам данных.
            -   `territories`: список идентификаторов территорий, к которым предоставляется доступ. Значение `['*']` предоставляет доступ ко всем территориям.
            -   `addUserAssets`: блок настроек, который управляет возможностью добавления пользовательских наборов данных новыми пользователями.
            -   `isochrones`: максимальное количество зон доступности, которые может создать пользователь.
    -   `authProvider`: настройки поставщика аутентификации для Permissions UI.
        
        -   `enabled`: использовать ли поставщика аутентификации. Значение параметра должно быть согласовано со значением `permissions.settings.auth.enabled`: либо оба со значением `true`, либо оба со значением `false`.
            
        -   `host`: адрес хоста поставщика аутентификации. Должен указывать на URL Permissions Ingress. Обязателен, если у параметра `authProvider.enabled` значение `true`.
            
        -   `schema`: схема аутентификации. Поддерживаемые значения: `Basic`, `Oidc`. Подробнее о настройке OIDC-поставщика см. в разделе [Настройка внешнего поставщика аутентификации](#authentication). Обязателен, если у параметра `authProvider.enabled` значение `true`.
            
        -   `allowedHosts`: список разрешённых хостов. Значение `['*']` предоставляет доступ со всех хостов.
            
        -   `basic`: настройки базовой аутентификации. Используется, если в параметре `authProvider.schema` указано `Basic`.
            
            -   `users[0].username`: имя пользователя.
            -   `users[0].password`: пароль пользователя.
            -   `users[0].roles`: роли, назначаемые пользователю. Могут быть любыми. Параметры `permissions.settings.auth.uiRequiredRoles` и `tasks.settings.auth.adminRequiredRoles` должны ссылаться на роли, определённые здесь.
        -   `oidc`: настройки аутентификации по протоколу OIDC. Используется, если в параметре `authProvider.schema` указано `Oidc`.
            
            -   `authority`: URL OIDC-поставщика.
            -   `clientId`: идентификатор клиента, зарегистрированного у OIDC-поставщика.
            -   `clientSecret`: секрет клиента OIDC-поставщика.
            -   `nameClaim`: название утверждения (claim), содержащего имя пользователя. Точное название зависит от конфигурации OIDC-поставщика.
            -   `roleClaim`: название утверждения (claim), содержащего роли пользователя. Точное название зависит от конфигурации OIDC-поставщика.
    -   `license.url`: URL сервиса лицензий.
        
    -   `s3`: настройки доступа к S3-совместимому хранилищу.
        
        -   `assetsDataBucket`: имя бакета S3 с подготовленными наборами данных, агрегатами и фильтрами.
        -   `userAssetsDataBucket`: имя бакета S3 с наборами данных, агрегатами и фильтрами, созданными пользователем.
        -   `layerDataBucket`: имя бакета S3 с подготовленными данными слоя.
        -   `snapshotBucket`: имя бакета S3 для хранения снапшотов пошагового обновления данных.
        -   `resourcesBucket`: имя бакета S3 для хранения статичных ресурсов.
    -   `postgres`: настройки PostgreSQL.
        
        -   `api`: настройки доступа к базе данных `onpremise_pro` для чтения и записи (`postgres.api.rw`) или только для чтения (`postgres.api.ro`).
            
            -   `host`: имя или IP-адрес хоста.
            -   `port`: номер порта.
            -   `name`: имя базы данных.
            -   `username`: имя пользователя базы данных.
            -   `password`: пароль пользователя базы данных.
        -   `tasks`: настройки доступа к базе данных `onpremise_pro_tasks` микросервиса для управления фоновыми задачами для чтения и записи (`postgres.tasks.rw`) или только для чтения (`postgres.tasks.ro`). Набор параметров аналогичен группе `postgres.api`, но используется отдельная база данных.
            
        -   `permissions`: настройки доступа к базе данных `onpremise_pro` микросервиса для управления правами доступа (Permissions API) для чтения и записи (`postgres.permissions.rw`) или только для чтения (`postgres.permissions.ro`). Набор параметров аналогичен группе `postgres.api`, и используется та же база данных.
            
    -   `kafka`: настройки Apache Kafka.
        
        -   `bootstrapServers`: endpoints брокера Kafka. Пример: `HOST1:PORT1,HOST2:PORT2`.
            
        -   `securityProtocol`: протокол безопасности Kafka. Доступные значения: `Plaintext`, `SaslPlaintext`.
            
        -   `createTopics`: включить автоматическое создание топиков или нет.
            
        -   `sasl`: настройки [SASL](https://kafka.apache.org/documentation/#security_sasl_config).
            
            -   `mechanism`: механизм SASL. Доступные значения: `Plain`, `ScramSha256`, `ScramSha512`.
            -   `username`: имя пользователя SASL.
            -   `password`: пароль пользователя SASL.
        -   `assetTopicsReaderGroupId`: ID потребительской группы Kafka для чтения данных из стриминговых наборов данных.
            
        -   `importTasksTopic`: настройки топика Kafka для задач импорта пользовательских наборов данных.
            
            -   `name`: название топика.
            -   `readerGroupId`: ID потребительской группы Kafka для чтения задач импорта.
        -   `assetDataTopic`: настройки топика Kafka для объектов в пользовательских наборах данных.
            
            -   `name`: название топика.
        -   `permissionsTopic`: настройки топика Kafka для чтения событий, связанных с изменениями прав доступа.
            
            -   `name`: название топика.
            -   `readerGroupId`: ID потребительской группы Kafka для чтения данных о правах доступа.
        -   `eventsTopic`: настройки топика Kafka для событий.
            
            -   `name`: название топика.
            -   `readerGroupId`: ID потребительской группы Kafka для чтения событий.
        -   `refreshAssetsIntervalMinutes`: интервал обновления настроек для стриминговых наборов данных в минутах.
            
    -   `elastic`: настройки Elasticsearch.
        
        -   `username`: имя пользователя Elasticsearch.
        -   `password`: пароль пользователя Elasticsearch.
        -   `secure`: использовать ли HTTPS для работы с Elasticsearch. Значение по умолчанию: `false`.
        -   `nodes[0].host`: адрес хоста Elasticsearch.
        -   `nodes[0].port`: номер порта Elasticsearch.
    -   `redis`: настройки Redis.
        
        -   `host`: адрес хоста Redis. Пример: `HTTP(S)://HOST`.
        -   `port`: номер порта.
    -   `catalog`: настройки доступа к [Catalog APIs](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search).
        
        -   `url`: URL-адрес [Catalog APIs](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search). Пример: `HTTP(S)://HOST`.
        -   `key`: ключ доступа к [Catalog APIs](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search).
    -   `navi`: настройки доступа к [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview).
        
        -   `url`: URL-адрес [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview). Пример: `HTTP(S)://HOST`.
        -   `key`: ключ доступа к [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview).
    -   `search`: настройки доступа к [Search API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search).
        
        -   `url`: URL-адрес [Search API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/search). Пример: `HTTP(S)://HOST`.
    -   `assetImporter`: настройки cron-задания для импорта данных.
        
        -   `appName`: имя cron-задания для импорта данных.
        -   `repository`: адрес репозитория с Docker-образом.
        -   `schedule`: расписание выполнения задания в [cron-формате](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#schedule). Например: `*/10 * * * *`.
        -   `backoffLimit`: количество [повторных попыток](https://kubernetes.io/docs/concepts/workloads/controllers/job/#pod-backoff-failure-policy), после которых задание будет считаться неуспешным.
        -   `successfulJobsHistoryLimit`: ограничение на размер истории выполненных заданий.
        -   `failedJobsHistoryLimit`: ограничение на размер истории невыполненных заданий.
        -   `nodeSelector`: [селектор узлов](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodeselector) Kubernetes.
        -   `settings.maxParallelJobs`: количество заданий импорта, которые могут быть запущены одновременно.
        -   `startOnDeploy`: импорт данных должен начинаться при установке или обновлении сервиса.
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-pro-api.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --wait --timeout 3600s --values ./values-pro-api.yaml pro-api 2gis-on-premise/pro-api
    ```
    
    В параметре `--version` укажите нужную версию 2ГИС Про. Список версий см. в разделе [Релизы 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

### Установите Pro UI

1.  Создайте конфигурационный файл для Helm. Подробное описание доступных параметров см. [здесь](https://github.com/2gis/on-premise-helm-charts/blob/master/charts/pro-ui/README.md).
    
    Пример файла уже заполнен всеми необходимыми данными, собранными на предыдущих этапах.
    
    > [!NOTE]
    > 
    > **values-pro-ui.yaml**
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
    >   manifest: manifests/pro/1640661259.json
    >   region: ''
    >   disablePayloadSigning: false
    > 
    > ui:
    >   auth:
    >     sso: true
    >     secure: true
    >   appTheme: 2gis
    >   appLocale: ru_RU
    >   whiteLabel:
    >     configUrl: "/static/theme/pro.json"
    >   appInitialMapCenter: '[37.64, 55.74]'
    >   publicS3Url: https://artifacts.example.com/
    >   styles:
    >     s3Bucket: 'pro-ui-styles'
    >     configUrl: 'https://artifacts.example.com/pro-ui-styles/config/production/styleConfig.json'
    >   api:
    >     url: 'https://pro-api.example.com/'
    >   mapgl:
    >     host: 'mapgl-js-api.example.com'
    >     key: ''
    >     styleUrl: 'https://artifacts.example.com/pro-ui-styles/styles/default/'
    >     stylePreview: ''
    > 
    > resources:
    >   requests:
    >     cpu: 300m
    >     memory: 256Mi
    >   limits:
    >     cpu: 1
    >     memory: 384Mi
    > 
    > ingress:
    >   enabled: true
    >   className: nginx
    >   hosts:
    >   - host: pro-ui.example.com
    >     paths:
    >     - path: /
    >       pathType: Prefix
    >   tls: []
    >   # - hosts:
    >   #   - pro-ui.example.com
    >   #   secretName: secret.tls
    > 
    > stylesImporter:
    >   startOnDeploy: true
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
        -   `manifest`: путь до файла с манифестом в формате `manifests/pro/1640661259.json`. Этот файл содержит в себе описания фрагментов данных, которые требуются сервисам для работы. См. [Жизненный цикл артефактов установки](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/overview/lifecycle).
        -   `region`: регион S3-совместимого хранилища.
        -   `disablePayloadSigning`: отключить ли проверку целостности данных. Если S3-совместимое хранилище не поддерживает AWS Signature Version 4 streaming, значение должно быть `true`. Значение по умолчанию: `false`.
    -   `ui`: настройки приложения.
        
        -   `auth`: настройки аутентификации.
            
            -   `sso`: включить ли аутентификацию по технологии единого входа (SSO). Значение по умолчанию: `true`.
            -   `secure`: использовать ли HTTPS для работы с аутентификацией. Значение по умолчанию: `true`.
        -   `appTheme`: брендирование внутри приложения.
            
        -   `appLocale`: язык приложения по умолчанию.
            
        -   `whiteLabel.configUrl`: URL конфигурационного файла для настройки пользовательского логотипа, фавиконки и других. Пример: `/static/theme/pro.json`.
            
        -   `appInitialMapCenter`: координаты карты по умолчанию в формате `[lng, lat]`. Пример: `[37.64, 55.74]` для Москвы.
            
        -   `publicS3Url`: URL публичного S3-совместимого хранилища, в котором будут размещены стили.
            
        -   `styles`: настройки стилей карты.
            
            -   `s3Bucket`: имя бакета S3 для стилей. Бакет должен быть публичным и иметь настроенный [CORS](https://developer.mozilla.org/ru/docs/Web/HTTP/CORS).
            -   `configUrl`: URL конфигурационного файла для стилей. Пример: `https://artifacts.example.com/pro-ui-styles/config/production/styleConfig.json`.
        -   `api.url`: базовый URL для Pro API со слэшем в конце. Пример: `HTTP(S)://HOST/`.
            
        -   `mapgl`: настройки сервиса [MapGL JS API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/maps).
            
            -   `host`: хост сервиса MapGL JS API без протокола и без слэша в конце.
            -   `key`: ключ доступа для сервиса MapGL JS API.
            -   `styleUrl`: путь к директории с конфигурационным файлом (`styles.json`) для управления стилями карты. Пример: `https://artifacts.example.com/pro-ui-styles/styles/default/`.
            -   `stylePreview`: URL для миниатюры изображения, которая будет отображаться в менеджере стилей карты для стиля по умолчанию.
    -   `resources`: настройки вычислительных ресурсов для сервиса. Чтобы узнать рекомендуемые значения ресурсов, см. [Вычислительные ресурсы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/requirements#resources).
        
    -   `ingress`: конфигурация ресурса [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/). Адаптируйте приведённую конфигурацию для используемого вами Ingress. **URL, указанный в параметре `ingress.hosts.host`, должен быть доступен извне вашего кластера Kubernetes, чтобы пользователи из приватного сегмента сети могли получить доступ к ресурсам по этому URL.**
        
    -   `stylesImporter.startOnDeploy`: включить ли импорт собственных стилей для Про при установке или обновлении сервиса.
        
2.  Установите сервис с помощью Helm, используя подготовленный конфигурационный файл `values-pro-ui.yaml`:
    
    ```bash
    helm upgrade --install --version=VERSION --atomic --values ./values-pro-ui.yaml pro-ui 2gis-on-premise/pro-ui
    ```
    
    В параметре `--version` укажите нужную версию 2ГИС Про. Список версий см. в разделе [Релизы 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/releases).
    
    > [!WARNING]
    > 
    > **предупреждение**
    > 
    > Версии сервисов внутри компонента должны быть одинаковыми и совпадать с версией компонента.
    

## 5\. Проверьте работоспособность установленных сервисов

Выполните запрос с использованием cURL или аналогичного инструмента:

```bash
curl -X 'GET' \
  'https://PRO-API/items/1,14,164' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer TOKEN' # Или см. settings.auth.apiKey
```

Для авторизации используйте Bearer-токен или см. установленное значение параметра `settings.auth.apiKey` в [конфигурационном файле Pro API](#install-pro-api).

Ответ должен иметь код состояния `HTTP 200` и содержать список элементов в формате JSON.

## 6\. Настройте аутентификацию пользователей

Чтобы работать с продуктом 2ГИС Про, конечные пользователи должны проходить аутентификацию. Программный комплекс 2ГИС не предоставляет готовый сервис аутентификации для установки в закрытом контуре. Поэтому вам нужно использовать собственного поставщика OpenID Connect (OIDC) для авторизации пользователей по технологии единого входа (SSO).

Аутентифицироваться и авторизоваться в 2ГИС Про могут пользователи, зарегистрированные в базе внешнего поставщика OIDC. Управление пользователями также осуществляется на стороне этого поставщика.

Настройте поставщика OIDC, выполнив следующие условия:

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
        -   Logout URL: `https://{application_host}/api/auth/after_sign_out_openid`.
    3.  Настройте работу клиента с заданными на предыдущем шаге scopes.
        
4.  Настройте передачу ролей для авторизации.
    
    Сервисы, использующие поставщика OIDC (`authProvider.schema: Oidc`), проверяют права доступа на основе ролей, переданных в `id_token`. Если `id_token` не содержит утверждение (claim) с ролями, пользователь не сможет получить доступ к таким сервисам даже после авторизации.
    
    Чтобы авторизация работала корректно, настройте вашего поставщика OIDC:
    
    1.  Назначьте пользователям нужные роли.
    2.  Настройте маппинг ролей в отдельный claim токена (например, `roles`).
    3.  Убедитесь, что claim размещён на верхнем уровне JSON (не во вложенной структуре).
    4.  Укажите тип значения claim — массив строк.
    5.  Убедитесь, что claim включён в `id_token`.
    
    Пример `id_token`:
    
    ```json
    {
      "sub": "123456",
      "name": "Иван Иванов",
      "roles": ["admin", "editor"],
      "iss": "https://idp.example.com",
      "aud": "client_id",
      "exp": 1710000000
    }
    ```
    
    Если поставщик по умолчанию формирует вложенные claims, настройте преобразование в плоский claim.
    

## 7\. После установки

После установки 2ГИС Про в вашем контуре и настройки доступов конечные пользователи могут начать работу с продуктом. Подробные инструкции см. в [Руководстве пользователя](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/overview).

> [!NOTE]
>
> **Доступность наборов данных**
>
> Некоторые системные наборы данных могут быть доступны только в облачной версии 2ГИС Про. Подробнее см. в описании [Системных данных](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/pro/data/overview).

## Что дальше?

-   Узнайте, как [обновить 2ГИС Про](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/update).
    
-   Установите другие продукты программного комплекса 2ГИС:
    
    -   [2ГИС Ситискан](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-citylens/install/installation),
    -   [мобильный SDK](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-msdk),
    -   [прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy),
    -   [Менеджер Платформы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-pm).
-   Изучите рекомендации по [обслуживанию системы](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/administering).
