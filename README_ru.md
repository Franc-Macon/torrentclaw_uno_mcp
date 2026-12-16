
# TorrentClaw MCP

> Неофициальный MCP-сервер для поиска и скачивания торрентов через TorrentClaw и qBittorrent.

![Version](https://img.shields.io/badge/version-11.7.8-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Описание

TorrentClaw MCP — это сервер для Model Context Protocol (MCP), который предоставляет ИИ-ассистентам два инструмента:

- **`search_content`** — поиск торрентов в публичном каталоге TorrentClaw
- **`start_download`** — добавление выбранного torrent в очередь qBittorrent

Сервер работает через stdio и использует `curl` для HTTP-запросов.

## Возможности

- 🔍 Поиск торрентов с фильтрацией по году, типу и сортировке
- 🔄 Дедупликация результатов по infoHash
- 📊 Таблица результатов в формате Markdown для отображения пользователю
- 📥 Интеграция с qBittorrent (API v2)
- 💾 Атомарная запись кэша поиска

## Требования

- Node.js (v14+ рекомендуется)
- `curl` (или `curl.exe` на Windows)
- Доступ к API TorrentClaw (для скачивания)
- Запущенный qBittorrent с включённым веб-интерфейсом

## Установка

```bash
git clone https://github.com/Franc-Macon/torrentclaw_uno_mcp.git
cd torrentclaw-mcp
```

Убедитесь, что `curl` доступен в PATH.

## Конфигурация

Все настройки через переменные окружения:

| Переменная | Описание | По умолчанию |
|---|---|---|
| `TORRENTCLAW_KEY` | API-ключ TorrentClaw. **Обязателен для скачивания**, поиск работает и без него | — |
| `CURL_BIN` | Путь к бинарнику curl | `curl` / `curl.exe` на Windows |
| `TORRENTCLAW_CACHE_FILE` | Путь к файлу кэша поиска | `~/.config/torrentclaw/torrentclaw_cache.json` |
| `TORRENTCLAW_PROXY` | Прокси-сервер для HTTP-запросов | — |
| `TORRENTCLAW_PROXY_FALLBACK` | `true` — повторить запрос напрямую при ошибке прокси | `false` |
| `TORRENTCLAW_INSECURE` | `true` — пропустить проверку TLS-сертификата | `false` |
| `QB_HOST` | Адрес qBittorrent Web UI | `http://localhost:8080` |
| `QB_USER` | Логин qBittorrent | — |
| `QB_PASS` | Пароль qBittorrent | — |
| `QB_API_KEY` | API-ключ qBittorrent (если используется) | — |
| `QB_API_HEADER` | Заголовок для API-ключа | `X-API-Key` |
| `TORRENTCLAW_SEARCH_LIMIT` | Максимум результатов поиска | `20` |
| `TORRENTCLAW_MIN_CHOICE_DELAY_MS` | Мин. задержка перед скачиванием (мс) | `3000` |
| `TORRENTCLAW_SESSION_LOCK_MS` | Длительность блокировки сессии (мс) | `30000` |
| `TORRENTCLAW_MAX_SEARCH_AGE_MS` | Макс. возраст кэша поиска (мс) | `600000` |

## Пример конфигурации MCP

Добавьте в конфиг вашего MCP-клиента:

```json
{
  "mcpServers": {
    "torrentclaw": {
      "command": "node",
      "args": ["/полный/путь/до/torrentclaw.js"],
      "env": {
        "TORRENTCLAW_KEY": "ваш-api-ключ",
        "TORRENTCLAW_PROXY": "адрес прокси:порт", 
        "QB_HOST": "адрес сервера qBittorrent:порт",
        "QB_USER": "логин qBittorrent",
        "QB_PASS": "пароль",
        "QB_API_KEY": "api-ключ qBittorrent"
      }
    }
  }
}
```

## Инструменты

### `search_content`

Ищет торренты по запросу.

**Параметры:**
- `query` (string, обязательно) — поисковый запрос
- `type` (string, опционально) — `movie` или `show`
- `sort` (string, опционально) — `relevance`, `seeders`, `year`, `rating`, `added`

**Возвращает:** таблицу результатов в Markdown и вопрос о выборе варианта для скачивания.

### `start_download`

Добавляет выбранный торрент в qBittorrent.

**Параметры:**
- `variant` (integer, обязательно) — номер варианта из таблицы поиска
- `user_choice` (string, обязательно) — точный ответ пользователя с номером варианта

**Возвращает:** подтверждение запуска скачивания.

## Как это работает

1. Пользователь делает запрос → вызывается `search_content`
2. Сервер ищет через TorrentClaw API и отображает таблицу результатов
3. Пользователь выбирает номер варианта → вызывается `start_download`
4. Сервер добавляет torrent в очередь qBittorrent
5. Скачивание выполняется на сервере qBittorrent

## Безопасность

- API-ключи и пароли редактируются (redacted) в сообщениях об ошибках
- Куки-файлы qBittorrent удаляются после использования
- HTTP-запросы выполняются через `execFileSync` (без shell-инъекций)
- Circuit breaker блокирует сессию при повторяющихся ошибках


## Лицензия

MIT License

## Credits

 создателям torrentclaw.com

DeepSeek, QWEN 4 MAX
