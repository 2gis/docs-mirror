# API навигации

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/navigation

Сервисы навигации позволяют строить маршруты и получать информацию о расстоянии и времени в пути между точками на карте с учётом пробок или без (в зависимости от конфигурации).

В этой статье описывается, как установить и настроить сервисы навигации в вашем окружении. Чтобы узнать, как использовать RESTful API, предоставляемые сервисами навигации, обратитесь к документации соответствующих API (можно найти в основном меню сверху на вкладке «Навигация»).

## Архитектура

![Архитектура сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/navi-full-architecture.svg)

Основные сервисы навигации включают в себя:

-   **Navi-Castle** — импортирует данные из S3-совместимого хранилища и предоставляет их сервису Navi-Back в требуемом формате.
-   **Navi-Front** — получает входящие запросы от приложений и направляет их к Navi-Router и Navi-Back.
-   **Navi-Router** — проверяет с помощью сервиса ключей, можно ли выполнить запрос. Затем с помощью [системы регионов и правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file) выполняет маршрутизацию: определяет подходящий сервис Navi-Back, который будет обрабатывать этот запрос.
-   **Navi-Back** — обрабатывает запрос.
-   **Navi-Splitter** — разделяет сложный запрос на части и позволяет выполнять их параллельно на разных инстансах Navi-Back. Используется только для работы с Distance Matrix API в синхронном режиме.
-   **Navi-Attractor** — притягивает точки к дорожному графу.

Дополнительные сервисы навигации:

-   **Distance Matrix Async API** — рассчитывает матрицы расстояний для большого количества точек в асинхронном режиме. Подробную схему взаимодействия сервисов в этом сценарии см. в разделе [Обработка асинхронных запросов к Distance Matrix API](#async-distance-matrix-api).
-   **TSP API** — строит кратчайший маршрут обхода точек. Подробную схему взаимодействия сервисов в этом сценарии см. в разделе [Решение задачи коммивояжёра](#tsp-api).
-   **Restrictions API** — позволяет добавлять собственную информацию о дорожных перекрытиях. Подробнее см. в разделе [Работа с дорожными перекрытиями](#restrictions-api).
-   **Прокси для API пробок** — предоставляет данные о пробках и дорожных перекрытиях в реальном времени с серверов 2ГИС. Navi-Back использует эту информацию для построения маршрутов с учётом трафика. Подробнее см. в инструкции [Установка прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-traffic-proxy).

  

Сервисы навигации используют масштабируемую архитектуру, что позволяет с легкостью распределять обработку входящих запросов между несколькими инстансами Navi-Back:

-   Navi-Front автоматически обнаруживает установленные инстансы Navi-Router и Navi-Back, проверяя наличие особых меток (labels) для сервисов, установленных в том же пространстве имен (namespace) Kubernetes, что и сам Navi-Front.
    
-   Может существовать несколько инстансов Navi-Back, каждый из которых обрабатывает свою часть запросов. Каждый инстанс запрашивает у Navi-Castle не все доступные данные, а только часть, необходимую для его работы.
    
    Каждый инстанс Navi-Back имеет назначенное для него «правило»: группу из одного или нескольких регионов карты, в рамках которой будет происходить обработка запросов. Правила настраиваются с помощью [файла правил](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#rules-file). Таким образом, появляется возможность распределять нагрузку и планировать вычислительные ресурсы инстансов Navi-Back в соответствии с этим файлом. Например, один инстанс Navi-Back с малой производительностью может обрабатывать умеренное количество запросов для некоторого небольшого региона, а другой, более производительный инстанс, может обрабатывать большое количество запросов для большего по размерам региона.
    

  

Когда Navi-Front получает входящий запрос:

1.  Он передает этот запрос сервису Navi-Router.
    
2.  Navi-Router использует тот же файл правил, что и Navi-Back, и получает все данные от Navi-Castle. Пользуясь этим файлом и имеющимися данными, Navi-Router выполняет маршрутизацию: находит правило, под которое попадает запрос. Другими словами, Navi-Router определяет, существует ли инстанс Navi-Back, который может обработать этот запрос.
    
    Если запрос проходит проверку в [сервисе API-ключей](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/keys) и существует подходящее для его обработки правило, Navi-Router отправляет название правила для сопоставления upstream-а сервиса инстанса Navi-Back для Navi-Front.
    
3.  Navi-Front находит подходящий инстанс Navi-Back, который настроен на работу с правилом, название которого вернул Navi-Router, и передает запрос этому инстансу.
    
4.  Инстанс Navi-Back обрабатывает запрос и возвращает ответ Navi-Front.
    
5.  Navi-Front отсылает ответ инициатору запроса.
    

* * *

Сервисы навигации могут быть установлены в разных конфигурациях:

-   Все сервисы. Это рекомендуемый метод установки, обеспечивающий безопасность, масштабируемость и надёжность.
    
-   Все сервисы, кроме Distance Matrix Async API. Эта конфигурация рекомендуется, если вам не требуется поддержка расчёта большого количества точек в Distance Matrix API.
    
-   Только сервисы Navi-Castle и Navi-Back. В этом случае все входящие запросы обрабатываются сервисом Navi-Back. Этапы проверки и маршрутизации запроса пропускаются. Рекомендуется использовать такую конфигурацию только для тестирования.
    
    Navi-Back без Navi-Router может обрабатывать только те запросы, которые соответствуют одному заранее настроенному для него правилу. При распределённых установках для работы сервисов навигации необходимы сервисы Navi-Front и Navi-Router.
    
-   В зависимости от ваших требований, вы можете не устанавливать сервисы TSP API, Restrictions API и прокси для API пробок.
    

## Обработка асинхронных запросов к Distance Matrix API

Для [расчёта большого количества точек](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/distance-matrix/start#asynchronous-mode) с помощью Distance Matrix API нужно установить его асинхронную версию: Distance Matrix Async API. Этот сервис является фронтендом к группе сервисов Navi-Back, которая определяется параметром `naviGroup`. Взаимодействие с ней ведётся с помощью S3-совместимого хранилища и событий в Apache Kafka. Чтобы определить, какой именно инстанс Navi-Back сможет обработать запрос, сервис использует данные, загруженные с сервиса Navi-Castle.

Запросы пользователей выполняются асинхронно. После отправки запроса к сервису пользователь должен периодически отправлять дополнительные запросы для получения информации о статусе его выполнения. Информация о состоянии запросов хранится в PostgreSQL.

#### Для автомобильных и грузовых маршрутов

![Архитектура сервисов по обработке асинхронных запросов для автомобильных и грузовых маршрутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/navi-async-architecture-470.svg)

Порядок обработки запроса:

1.  Пользователь отправляет запрос к Distance Matrix Async API в формате REST или gRPC. Если используются gRPC-запросы, сервис Navi Async gRPC proxy преобразует их в формат REST.
    
2.  Сервис Distance Matrix Async API разделяет запрос на подзапросы и сохраняет данные в S3-совместимое хранилище (на схеме — **Object storage**).
    
3.  Сервис Distance Matrix Async API создаёт событие в Apache Kafka (на схеме — **Broker**). Чтобы определить, в какой именно топик Apache Kafka нужно направить событие, сервис использует данные, заранее загруженные с сервиса Navi-Castle, а также правила, указанные в настройке `topicRules`.
    
    Если пользователь запросит статус выполнения запроса в этот момент, он получит информацию о том, что запрос ещё выполняется.
    
4.  Один из инстансов Navi-Attractor читает событие из Apache Kafka, загружает данные запроса из S3-совместимого хранилища и «притягивает» точки запроса к графу. После успешного или неуспешного завершения работы Navi-Attractor создаёт новое событие в топике, записав результаты вычислений в S3-совместимое хранилище.
    
5.  Сервис Distance Matrix Async API читает событие о «притяжке», получает результаты вычислений из S3-совместимого хранилища, создаёт задание для Navi-Back, отправляет оповещение о задании в Apache Kafka.
    
6.  Один из инстансов Navi-Back читает событие из Apache Kafka, загружает данные запроса из S3-совместимого хранилища и производит необходимые вычисления. После успешного или неуспешного завершения работы он создаёт новое событие в топике, указанном в настройке `consumerCancelTopic`, при необходимости записав результаты вычислений в S3-совместимое хранилище.
    
7.  Сервис Distance Matrix Async Merger соединяет ответы всех подзапросов в один ответ и сохраняет результат в S3-совместимое хранилище.
    
8.  Сервис Distance Matrix Async API читает событие из Apache Kafka и при необходимости загружает данные ответа из S3-совместимого хранилища.
    
    Если пользователь запросит статус выполнения запроса в этот момент, он получит информацию о том, что запрос выполнен, а также результат его выполнения.
    

В некоторых случаях сервис может прервать выполнение запроса, уже отправленного в Navi-Back. Для этого он создаёт события в топиках, указанных в настройках `consumerTaskTopic` и `consumerCancelTopic`.

  

Для коммуникации с другими сервисами Distance Matrix Async API использует топики Apache Kafka (на схеме — **Broker**) следующим образом:

![Структура топиков Apache Kafka для обмена данными между сервисами при построении автомобильных и грузовых маршрутов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/navi-async-kafka-topics-470.svg)

-   Обмен данными с сервисом Navi-Back:
    
    -   Distance Matrix Async API отправляет задачи в Navi-Back через `taskTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.taskTopicRules.topic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.taskTopic` в конфигурационном файле Navi-Back.
    -   Navi-Back отправляет статусы задач в Distance Matrix Async API через `statusTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.oneToManyTopic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.statusTopic` в конфигурационном файле Navi-Back.
-   Обмен данными с сервисом Navi-Attractor:
    
    -   Distance Matrix Async API отправляет задачи в Navi-Attractor через `taskTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.attractTopicRules.topic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.taskTopic` в конфигурационном файле Navi-Attractor.
    -   Navi-Attractor отправляет статусы задач в Distance Matrix Async API через `statusTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.attractTopic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.statusTopic` в конфигурационном файле Navi-Attractor.
-   Отмена задач Navi-Back и Navi-Attractor:
    
    Distance Matrix Async API может отменять задачи Navi-Back и Navi-Attractor через `cancelTopic` (общий топик для обоих сервисов). Имя топика указывается в следующих параметрах:
    
    -   `kafka.cancelTopic` в конфигурационном файле Distance Matrix Async API;
    -   `kafka.distanceMatrix.cancelTopic` в конфигурационном файле Navi-Back;
    -   `kafka.distanceMatrix.cancelTopic` в конфигурационном файле Navi-Attractor.
-   Обмен данными с сервисом Distance Matrix Async Merger:
    
    -   Distance Matrix Async API отправляет задачи в Distance Matrix Async Merger через `mergerTaskTopic`. Имя топика указывается в параметре `kafka.mergerTaskTopic` в конфигурационном файле Distance Matrix Async API.
    -   Distance Matrix Async Merger отправляет статусы задач в Distance Matrix Async API через `mergerStatusTopic`. Имя топика указывается в параметре `kafka.mergerStatusTopic` в конфигурационном файле Distance Matrix Async API.

#### Для маршрутов на общественном транспорте

![Архитектура сервисов по обработке асинхронных запросов для маршрутов на общественном транспорте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/navi-async-public-transport-architecture-470.svg)

Порядок обработки запроса:

1.  Пользователь отправляет запрос к Distance Matrix Async API в формате REST или gRPC. Если используются gRPC-запросы, сервис Navi Async gRPC proxy преобразует их в формат REST.
    
2.  Сервис Distance Matrix Async API разделяет запрос на подзапросы и сохраняет данные в S3-совместимое хранилище (на схеме — **Object storage**).
    
3.  Сервис Distance Matrix Async API создаёт событие в Apache Kafka (на схеме — **Broker**). Чтобы определить, в какой именно топик Apache Kafka нужно направить событие, сервис использует правила, указанные в настройке `topicRules`.
    
    Если пользователь запросит статус выполнения запроса в этот момент, он получит информацию о том, что запрос ещё выполняется.
    
4.  Инстансы Navi-Back (один для поиска остановочных платформ и один для вычисления матриц расстояний) читают событие из Apache Kafka, загружают данные запроса из S3-совместимого хранилища, загружают данные дорожной ситуации (обновления дорожного графа, перекрытий и другое) из Navi-Castle и отправляют запросы к Navi-Attractor.
    
5.  Один из инстансов Navi-Attractor «притягивает» точки запроса к графу. После успешного или неуспешного завершения работы Navi-Attractor возвращает результаты вычислений в Navi-Back.
    
6.  Инстансы Navi-Back производят необходимые вычисления. После успешного или неуспешного завершения работы они создают новые события в топике, указанном в настройке `consumerCancelTopic`, при необходимости записав результаты вычислений в S3-совместимое хранилище.
    
7.  Сервис Distance Matrix Async Merger соединяет ответы всех подзапросов в один ответ и сохраняет результат в S3-совместимое хранилище.
    
8.  Сервис Distance Matrix Async API читает событие из Apache Kafka и при необходимости загружает данные ответа из S3-совместимого хранилища.
    
    Если пользователь запросит статус выполнения запроса в этот момент, он получит информацию о том, что запрос выполнен, а также результат его выполнения.
    

В некоторых случаях сервис может прервать выполнение запроса, уже отправленного в Navi-Back. Для этого он создаёт события в топиках, указанных в настройках `consumerTaskTopic` и `consumerCancelTopic`.

  

Для коммуникации с другими сервисами Distance Matrix Async API использует топики Apache Kafka (на схеме — **Broker**) следующим образом:

![Структура топиков Apache Kafka для обмена данными между сервисами при построении маршрутов на общественном транспорте](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/navi-async-public-transport-kafka-topics-470.svg)

-   Обмен данными с инстансом Navi-Back для вычисления матриц расстояний (`navi-back-async-ctx`):
    
    -   Distance Matrix Async API отправляет задачи в Navi-Back через `taskTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.taskTopicRules.topic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.taskTopic` в конфигурационном файле инстанса Navi-Back для вычисления матриц расстояний.
    -   Navi-Back отправляет статусы задач в Distance Matrix Async API через `statusTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.oneToManyTopic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.statusTopic` в конфигурационном файле инстанса Navi-Back для вычисления матриц расстояний.
-   Обмен данными с инстансом Navi-Back для поиска остановочных платформ (`navi-back-find-platform`):
    
    -   Distance Matrix Async API отправляет задачи в Navi-Back через `taskTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.findPlatformTopicRules.topic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.taskTopic` в конфигурационном файле инстанса Navi-Back для поиска остановочных платформ.
    -   Navi-Back отправляет статусы задач в Distance Matrix Async API через `statusTopic`. Имя топика указывается в следующих параметрах:
        
        -   `kafka.findPlatformTopic` в конфигурационном файле Distance Matrix Async API;
        -   `kafka.distanceMatrix.statusTopic` в конфигурационном файле инстанса Navi-Back для поиска остановочных платформ.
-   Отмена задач Navi-Back:
    
    Distance Matrix Async API может отменять задачи Navi-Back через `cancelTopic` (общий топик для обоих инстансов). Имя топика указывается в следующих параметрах:
    
    -   `kafka.cancelTopic` в конфигурационном файле Distance Matrix Async API;
    -   `kafka.distanceMatrix.cancelTopic` в конфигурационном файле инстансов Navi-Back.
-   Обмен данными с сервисом Distance Matrix Async Merger:
    
    -   Distance Matrix Async API отправляет задачи в Distance Matrix Async Merger через `mergerTaskTopic`. Имя топика указывается в параметре `kafka.mergerTaskTopic` в конфигурационном файле Distance Matrix Async API.
    -   Distance Matrix Async Merger отправляет статусы задач в Distance Matrix Async API через `mergerStatusTopic`. Имя топика указывается в параметре `kafka.mergerStatusTopic` в конфигурационном файле Distance Matrix Async API.

## Решение задачи коммивояжёра

Для [решения задачи коммивояжёра (TSP/VRP)](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/overview) используйте сервис TSP API. Он позволяет построить кратчайший по времени или расстоянию маршрут обхода точек одним или несколькими курьерами.

TSP API состоит из двух компонентов: VRP Task Manager и VRP Solver. TSP API взаимодействует с сервисом Distance Matrix Async API, чтобы получить матрицу расстояний для всех возможных пар точек, и выбирает оптимальную комбинацию этих расстояний для решения задачи.

Для работы TSP API установите сервис Distance Matrix Async API. Для построения маршрутов для автомобилей и грузового транспорта дополнительно установите инстансы Navi-Back, Navi-Attractor, Navi-Router и Navi-Front с соответствующими правилами (`rules`) обработки запросов `direction-car` и `direction-truck`. Для других способов передвижения (велосипедов, пешеходов и самокатов) дополнительная установка не требуется.

![Архитектура сервисов по решению задачи коммивояжёра](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/navi-tsp-architecture-470.svg)

Порядок обработки запроса:

1.  Пользователь отправляет запрос в VRP Task Manager.
2.  Сервис VRP Task Manager сохраняет данные запроса в S3-совместимое хранилище (на схеме — **Object storage**) и записывает статус задачи в базу данных PostgreSQL (на схеме — **DBMS**). На этом и следующих этапах пользователь может запрашивать статус решения задачи отдельным запросом.
3.  Сервис VRP Task Manager отправляет сервису Distance Matrix Async API задачу на расчёт матрицы расстояний для всех полученных точек из запроса и обновляет статус задачи.
4.  Distance Matrix Async API записывает результат расчёта в S3-совместимое хранилище. Сервис VRP Task Manager обновляет статус задачи.
5.  На основе рассчитанной матрицы расстояний сервис VRP Solver вычисляет оптимальный маршрут. Сервис VRP Task Manager обновляет статус задачи.
6.  Сервис VRP Solver записывает результат в S3-совместимое хранилище. Сервис VRP Task Manager обновляет статус задачи.
7.  Пользователь запрашивает статус решения задачи, и сервис VRP Task Manager возвращает решение.

Для коммуникации с другими сервисами используются топики Apache Kafka (на схеме — **Broker**) следующим образом:

![Структура топиков Apache Kafka для обмена данными между сервисами при решении задачи коммивояжёра](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/tsp_topics_diagram.svg)

-   Обмен сообщениями между Distance Matrix Async API и VRP Task Manager:
    
    -   VRP Task Manager отправляет задачу на расчёт матрицы расстояний в Distance Matrix Async API и получает от него результат через `messageBusTopic` (общий топик для обоих сервисов). Имя топика указывается в параметрах:
        
        -   `kafka.messageBusTopic` в конфигурационном файле VRP Task Manager;
        -   `kafka.vrpStatusTopic` в конфигурационном файле Distance Matrix Async API.
-   Обмен данными между VRP Task Manager и VRP Solver:
    
    -   VRP Task Manager публикует задачу на оптимизацию маршрута в `taskTopic`. Имя топика указывается в параметрах:
        
        -   `kafka.taskTopic` в конфигурационном файле VRP Task Manager;
        -   `kafka.taskTopic` в конфигурационном файле VRP Solver.
    -   VRP Solver читает задачу из `taskTopic`, вычисляет оптимальный маршрут и отправляет результат в `statusTopic`. Имя топика указывается в параметрах:
        
        -   `kafka.statusTopic` в конфигурационном файле VRP Solver;
        -   `kafka.statusTopic` в конфигурационном файле VRP Task Manager.
    -   VRP Task Manager читает результат из `statusTopic` и обновляет статус задачи для пользователя.
        

Подробнее об использовании TSP API см. в [документации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/tsp/overview).

## Работа с дорожными перекрытиями

Вы можете работать с дорожными перекрытиями только одним из способов:

-   Использовать информацию о перекрытиях из поставляемых данных 2ГИС. В этом случае устанавливать Restrictions API не нужно.
-   Установить Restrictions API и добавлять собственную информацию о перекрытиях. В этом случае для построения маршрутов будут использоваться только добавленные перекрытия. Сервис Restrictions API взаимодействует с сервисами Navi-Castle и Navi-Back для получения географических данных, а также предоставляет RESTful API.

![Архитектура сервиса Restrictions API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/img/on-premise/restrictions-architecture-522.svg)

> [!WARNING]
>
> **предупреждение**
>
> Одновременное использование сервиса Restrictions API (параметр `cron.enabled.restriction`) и поставляемых данных (параметр `cron.enabled.restrictionImport`) в [конфигурационном файле для Navi-Castle](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi-castle) приведёт к некорректной работе.

Пример конфигурационного файла для использования поставляемых данных:

> [!NOTE]
>
> **values-castle.yaml**
>
> ```yaml
> ...
>
> cron:
>   enabled:
>     import: true
>     restriction: false # Сервис navi-restrictions
>     restrictionImport: true # Поставляемые данные
>   schedule:
>     import: 11 * * * *
>     restriction: "*/5 * * * *"
>     restrictionImport: "*/5 * * * *"
>
> ...
> ```

### Добавление перекрытия

Чтобы добавить дорожное перекрытие, отправьте POST-запрос на endpoint `/points`.

В теле запроса передайте JSON с необходимыми параметрами:

```json
{
    "lat": 54.943207,
    "lon": 82.93057,
    "start_time": "2022-03-01T12:00:00Z",
    "end_time": "2022-04-01T12:00:00Z"
}
```

Где:

-   `lat` — географическая широта перекрытия.
-   `lon` — географическая долгота перекрытия.
-   `start_time` — дата и время начала перекрытия в формате [RFC 3339](https://tools.ietf.org/html/rfc3339#section-5.8) (например, `2020-05-15T15:52:01Z`).
-   `end_time` — дата и время окончания перекрытия в формате [RFC 3339](https://tools.ietf.org/html/rfc3339#section-5.8) (например, `2020-05-15T16:52:01Z`).

Если перекрытие добавлено, ответ будет содержать его UUID.

### Получение активных перекрытий

Чтобы получить список активных дорожных перекрытий, отправьте GET-запрос на endpoint `/restrictions`.

Запрос вернёт следующую информацию:

```json
[
    {
        "restriction_id": "ca89008e-186b-4a97-942b-739b646b6952",
        "edge_geometry": "...",
        "start_time": "2022-03-01T12:00:00Z",
        "end_time": "2022-04-01T12:00:00Z"
    }
]
```

Где:

-   `restriction_id` — UUID перекрытия.
-   `edge_geometry` — геометрия перекрытия в формате WKT.
-   `start_time` — дата и время начала перекрытия в формате [RFC 3339](https://tools.ietf.org/html/rfc3339#section-5.8) (например, `2020-05-15T15:52:01Z`).
-   `end_time` — дата и время окончания перекрытия в формате [RFC 3339](https://tools.ietf.org/html/rfc3339#section-5.8) (например, `2020-05-15T16:52:01Z`).

### Обновление перекрытия

Чтобы обновить время дорожного перекрытия, отправьте PATCH-запрос на endpoint `/restrictions/{id}`, где `{id}` — UUID перекрытия.

В теле запроса передайте JSON с необходимыми параметрами:

```json
{
    "start_time": "2022-03-01T12:00:00Z",
    "end_time": "2022-04-01T12:00:00Z"
}
```

Где:

-   `start_time` — дата и время начала перекрытия в формате [RFC 3339](https://tools.ietf.org/html/rfc3339#section-5.8) (например, `2020-05-15T15:52:01Z`).
-   `end_time` — дата и время окончания перекрытия в формате [RFC 3339](https://tools.ietf.org/html/rfc3339#section-5.8) (например, `2020-05-15T16:52:01Z`).

### Удаление перекрытия

Чтобы удалить дорожное перекрытие, отправьте DELETE-запрос на endpoint `/restrictions/{id}`, где `{id}` — UUID перекрытия.

Если перекрытие удалено, оно не будет учитываться при построении маршрутов. Все перекрытия, удалённые этим способом, а также перекрытия с истёкшей датой окончания будут удалены из базы данных в ближайшем цикле очистки.

## Зависимости

Подробнее о том, как проверить требования для каждого сервиса, см. в документе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

> [!TIP]
>
> **Можно использовать аналоги из реестра Минцифры**
>
> Доступные аналоги указанного программного обеспечения, включённые в реестр Минцифры, см. в разделе [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements).

-   **Для Navi-Castle**
    
    -   Общая инфраструктура:
        
        -   Поддержка Kubernetes Persistent Volume и динамических Persistent Volume Claim для хранения данных (необязательно).
            
            > [!WARNING]
            > 
            > **предупреждение**
            > 
            > Настройте функциональность Persistent Volume и Persistent Volume Claim в вашем кластере Kubernetes.
            > 
            > Без этой функциональности Navi-Castle будет хранить данные, необходимые для работы сервисов навигации, в разделе [emptyDir](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir). Это означает, что при удалении пода (pod) Navi-Castle том типа `emptyDir` также удалится, и все данные пропадут. Для запуска потребуется новый импорт данных из S3-совместимого хранилища при старте пода.
            
    -   Сервисы:
        
        -   Navi-Attractor.
        -   Navi-Back.
        -   Navi-Router (для базовых API).
        -   Navi-Front (для базовых API).
        -   Navi-Splitter (для синхронного Distance Matrix API).
-   **Для Navi-Attractor**
    
    -   Сервисы:
        
        -   Navi-Castle.
        -   Navi-Back.
        -   Navi-Router (для базовых API).
        -   Navi-Front (для базовых API).
        -   Navi-Splitter (для синхронного Distance Matrix API).
-   **Для Navi-Back**
    
    -   Сервисы:
        
        -   Сервис лицензий.
        -   Сервис сбора статистики.
        -   Navi-Castle.
        -   Navi-Attractor.
        -   Navi-Router (для базовых API).
        -   Navi-Front (для базовых API).
        -   Navi-Splitter (для синхронного Distance Matrix API).
        -   [Прокси для API пробок](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/trafficproxy) (необязательно, только для получения онлайн-данных о пробках и дорожных перекрытиях). Сервис должен использовать серверы обновлений, которые предоставляют данные в формате, подходящем для сервисов навигации.
-   **Для Navi-Router**
    
    -   Сервисы:
        
        -   Сервис API-ключей.
        -   Navi-Castle.
        -   Navi-Attractor.
        -   Navi-Back.
        -   Navi-Front.
        -   Navi-Splitter (для синхронного Distance Matrix API).
-   **Для Navi-Front**
    
    -   Сервисы:
        
        -   Navi-Castle.
        -   Navi-Attractor.
        -   Navi-Back.
        -   Navi-Router.
        -   Navi-Splitter (для синхронного Distance Matrix API).
-   **Для Distance Matrix Async API**
    
    -   Общая инфраструктура:
        
        -   S3-совместимое хранилище.
        -   PostgreSQL.
        -   Брокер сообщений Apache Kafka.
    -   Сервисы:
        
        -   Navi-Castle.
        -   Navi-Attractor.
        -   Navi-Back.
        -   Navi Async gRPC proxy (если запросы к Distance Matrix Async API будут приходить в формате gRPC).
        -   Distance Matrix Async API.
-   **Для TSP API**
    
    -   Общая инфраструктура:
        
        -   S3-совместимое хранилище.
        -   PostgreSQL.
        -   Брокер сообщений Apache Kafka.
    -   Сервисы:
        
        -   Сервис API-ключей.
        -   Navi-Castle.
        -   Navi-Attractor.
        -   Navi-Back.
        -   VRP Task Manager.
        -   VRP Solver.
        -   Distance Matrix Async API.
-   **Для Restrictions API**
    
    -   Общая инфраструктура:
        
        -   PostgreSQL с включённым PL/pgSQL для хранения данных о перекрытиях дорог.
    -   Сервисы:
        
        -   Сервис API-ключей.
        -   Navi-Castle.
        -   Navi-Attractor.
        -   Navi-Back.
        -   Navi-Restrictions.

## Что дальше?

-   Узнайте, как установить или обновить сервис:
    
    -   [Установка сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#install-navi)
    -   [Обновление сервисов навигации](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/update/navigation)
-   Узнайте больше о программном комплексе 2ГИС:
    
    -   [Архитектура программного комплекса 2ГИС](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/architecture/solution-architecture)
    -   [Системные требования](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/requirements)
