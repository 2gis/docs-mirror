# Истечение лицензии

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-pro/license-expiration

Лицензионный ключ действует ограниченное время, в течение которого доступны сервисы On-Premise. Когда срок действия лицензии заканчивается, доступ к сервисам блокируется.

> [!WARNING]
>
> **предупреждение**
>
> Сервисы 2ГИС Про не поддерживают режим soft block (предупреждение о скором истечении лицензии). Блокировка наступает сразу после окончания срока действия лицензии. Вы можете посмотреть список лицензий и сроки их действия в Менеджере Платформы: см. раздел [Просмотр лицензий](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/platform-manager#viewing-licenses).

## Поведение 2ГИС Про при истечении лицензии

-   Запросы к API возвращают HTTP-код `200`, но в логах появляется сообщение об отклонении запроса:
    
    ```text
    [13:11:17 ERR] HTTP GET /license responded 500 in 6885.0271 ms
    System.Net.Http.HttpRequestException: The SSL connection could not be established, see inner exception.
    ---> System.Security.Authentication.AuthenticationException: The remote certificate is invalid because of errors in the certificate chain: NotTimeValid
    ```
    
-   Веб-интерфейс становится недоступным.
    

## Действия при истечении лицензии

1.  Обратитесь к менеджеру 2ГИС для продления лицензии.
    
2.  Повторно получите лицензию с помощью утилиты 2GIS CLI. Подробнее см. в разделе [Получение лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#get-license).
    
3.  Убедитесь, что лицензия активна. Подробнее см. в разделе [Проверка статуса лицензии](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/on-premise-api-platform/installation#check-license-status).
