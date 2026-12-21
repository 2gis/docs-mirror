# Локальный MCP-сервер

Источник: https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/ai/mcp-server/downloadable

Скачиваемый дистрибутив MCP-сервера позволяет развернуть сервер локально и использовать его с ИИ-агентами.

## Требования

Для работы локального MCP-сервера требуются следующие компоненты:

-   [Ключ доступа](#get-access-key) к API 2ГИС.
-   ИИ-клиент с поддержкой протокола MCP для взаимодействия с локальным сервером.

## Доступные инструменты и API

MCP-сервер предоставляет следующие инструменты для работы:

| Инструмент | Функция | <br><br>Сервис<br><br> |
| --- | --- | --- |
| `search_poi` | Поиск мест и организаций по запросу и координатам | [Places API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/places/overview), [Geocoder API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/overview) |
| `calculate_route` | Построение маршрутов на разных видах транспорта, расчёт времени в пути и расстояния | [Routing API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/routing/overview) |
| `geocode` | Прямое геокодирование: преобразование адреса в координаты | [Geocoder API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/overview) |
| `reverse_geocode` | Обратное геокодирование: преобразование координат в адрес | [Geocoder API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/search/geocoder/overview) |
| `create_map_view` | Создание статической карты с маркерами в формате PNG | [Static API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/maps/others/static/overview) |
| `calculate_isochrone` | Построение областей, которые достижимы от начальной точки за определённое время (изохрон) | [Isochrone API](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/api/navigation/isochrone/overview) |

## 1\. Получите ключ доступа

1.  Зарегистрируйтесь в личном кабинете Менеджер Платформы.
    
    [В кабинет](https://platform.2gis.ru/ru/?utm_source=docs&utm_medium=referral&utm_campaign=ai_docs)
2.  Получите ключ для доступа к нужным API:
    
    -   Оформите бесплатный [демо-ключ](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/demo-key) (действует 30 дней, есть [ограничения по количеству запросов](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing#limits)). В демо-ключе автоматически подключены все нужные API для работы с MCP-сервером.
        
    -   Купите [подписку](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/purchase). При оформлении укажите все нужные API для работы с MCP-сервером. Первый ключ доступа создастся автоматически после активации подписки.
        
        > [!TIP]
        > 
        > **Использование двух ключей**
        > 
        > Если вы хотите отдельно контролировать использование API карт и поиска и API навигации, рекомендуется создать два ключа для работы с MCP-сервером. Количество ключей не влияет на стоимость подписки. Рекомендуемое распределение API по ключам:
        > 
        > -   Ключ для работы с картами и поиском: Static API, Geocoder API, Places API.
        > -   Ключ для работы с навигацией: Routing API, Isochrone API.
        
    
    Подробнее о стоимости сервисов см. в разделе [Тарифы и лимиты](https://kit-docs-gefest-5856-gener-ztbkux.web-staging.2gis.ru/platform-manager/subscription/pricing).
    

## 2\. Установите и настройте MCP-сервер

1.  Клонируйте [репозиторий MCP-сервера](https://github.com/2gis/2gis-mcp).
    
2.  Установите зависимости:
    
    ```bash
    npm install
    ```
    
3.  Запустите сборку MCP-сервера:
    
    ```bash
    npm run build
    ```
    
    После сборки в корне репозитория будет создан файл `dist/index.js`, путь до которого нужно указать в конфигурации запуска на следующем шаге.
    

## 3\. Подключите MCP-сервер к агенту

### Claude Desktop

В файл настроек `claude_desktop_config.json` добавьте конфигурацию MCP-сервера 2ГИС:

```json
{
  "mcpServers": {
    "2gis": {
      "command": "node",
      "args": ["PATH_TO_REPO/dist/index.js"],
      "env": {
        "MAPGL_API_KEY": "YOUR_API_KEY",
        "ROUTING_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

Где:

-   `PATH_TO_REPO` — путь к папке с репозиторием MCP-сервера, в которой находится файл `dist/index.js`.
    
-   `YOUR_API_KEY` — ваш API-ключ для доступа к сервисам 2ГИС.
    
    Если вы используете отдельные ключи для работы с картами и поиском и для работы с навигацией, укажите их в переменных `MAPGL_API_KEY` и `ROUTING_API_KEY` соответственно.
    

Если сервер развёрнут удалённо (с доступом по HTTP), используйте Supergateway:

```json
{
  "mcpServers": {
    "2gis": {
      "command": "npx",
      "args": [
        "-y",
        "supergateway",
        "--streamableHttp",
        "https://YOUR_HOST/mcp"
      ]
    }
  }
}
```

### LM Studio

LM Studio позволяет работать с MCP-сервером полностью локально: без облачных LLM-провайдеров. Модель работает на вашем компьютере, а MCP-сервер обращается только к API 2ГИС.

Подключите MCP-сервер по [инструкции](https://lmstudio.ai/docs/app/mcp). В файл настроек `mcp.json` добавьте конфигурацию MCP-сервера 2ГИС:

```json
{
  "mcpServers": {
    "2gis": {
      "command": "node",
      "args": ["PATH_TO_REPO/dist/index.js"],
      "env": {
        "MAPGL_API_KEY": "YOUR_API_KEY",
        "ROUTING_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

Где:

-   `PATH_TO_REPO` — путь к папке с репозиторием MCP-сервера, в которой находится собранный файл `dist/index.js`.
    
-   `YOUR_API_KEY` — ваш API-ключ для доступа к сервисам 2ГИС.
    
    Если вы используете отдельные ключи для работы с картами и поиском и для работы с навигацией, укажите их в переменных `MAPGL_API_KEY` и `ROUTING_API_KEY` соответственно.
    

### Cursor

В файл настроек `.cursor/mcp.json` добавьте конфигурацию MCP-сервера 2ГИС:

```json
{
  "mcpServers": {
    "2gis": {
      "command": "node",
      "args": ["PATH_TO_REPO/dist/index.js"],
      "env": {
        "MAPGL_API_KEY": "YOUR_API_KEY",
        "ROUTING_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

Где:

-   `PATH_TO_REPO` — путь к папке с репозиторием MCP-сервера, в которой находится собранный файл `dist/index.js`.
    
-   `YOUR_API_KEY` — ваш API-ключ для доступа к сервисам 2ГИС.
    
    Если вы используете отдельные ключи для работы с картами и поиском и для работы с навигацией, укажите их в переменных `MAPGL_API_KEY` и `ROUTING_API_KEY` соответственно.
    

### VS Code (GitHub Copilot)

Создайте файл `.vscode/mcp.json` в корне рабочей директории и добавьте конфигурацию MCP-сервера 2ГИС:

```json
{
  "servers": {
    "2gis": {
      "command": "node",
      "args": ["PATH_TO_REPO/dist/index.js"],
      "env": {
        "MAPGL_API_KEY": "YOUR_API_KEY",
        "ROUTING_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

Где:

-   `PATH_TO_REPO` — путь к папке с репозиторием MCP-сервера, в которой находится собранный файл `dist/index.js`.
    
-   `YOUR_API_KEY` — ваш API-ключ для доступа к сервисам 2ГИС.
    
    Если вы используете отдельные ключи для работы с картами и поиском и для работы с навигацией, укажите их в переменных `MAPGL_API_KEY` и `ROUTING_API_KEY` соответственно.
    

### Любой MCP-совместимый клиент

MCP-сервер 2ГИС работает по стандартному MCP-протоколу через `stdio`. Любое приложение, поддерживающее протокол MCP, может подключиться к серверу, указав команду запуска:

```bash
MAPGL_API_KEY=YOUR_API_KEY ROUTING_API_KEY=YOUR_API_KEY node dist/index.js
```

Где `YOUR_API_KEY` — ваш API-ключ для доступа к сервисам 2ГИС. Если вы используете отдельные ключи для работы с картами и поиском и для работы с навигацией, укажите их в переменных `MAPGL_API_KEY` и `ROUTING_API_KEY` соответственно.
