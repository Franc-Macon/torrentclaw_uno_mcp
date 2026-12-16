> Unoficcial MCP server for searching and downloading torrents via TorrentClaw and qBittorrent.

![Version](https://img.shields.io/badge/version-11.7.8-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Description

TorrentClaw MCP is a server for Model Context Protocol (MCP), which provides AI assistants with two tools:

- **`search_content`** — Searching for torrents in the public TorrentClaw catalog
- **`start_download`** — Adding a selected torrent to the qBittorrent queue

The server operates via stdio and uses `curl` for HTTP requests.

## Features

- 🔍 Search torrents with filtering by year, type, and sorting
- 🔄 Deduplication of results based on infoHash
- 📊 Results table in Markdown format for user display
- 📥 Integration with qBittorrent (API v2)
- 💾 Atomic caching of search results

## Requirements

- Node.js (v14+ recommended)
- `curl` (or `curl.exe` on Windows)
- Access to the TorrentClaw API (for downloading)
- A running qBittorrent with the web interface enabled

## Installation

```bash
git clone https://github.com/Franc-Macon/torrentclaw_uno_mcp.git
cd torrentclaw-mcp
```

Ensure `curl` is available in PATH.

## Configuration

All settings are via environment variables:

| Variable | Description | Default |
|---|---|---|
| `TORRENTCLAW_KEY` | TorrentClaw API key. **Required for downloading**; searching works without it | — |
| `CURL_BIN` | Path to the curl binary | `curl` / `curl.exe` on Windows |
| `TORRENTCLAW_CACHE_FILE` | Path to the search cache file | `~/.config/torrentclaw/torrentclaw_cache.json` |
| `TORRENTCLAW_PROXY` | Proxy server for HTTP requests | — |
| `TORRENTCLAW_PROXY_FALLBACK` | `true` — retry request directly upon proxy error | `false` |
| `TORRENTCLAW_INSECURE` | `true` — bypass TLS certificate verification | `false` |
| `QB_HOST` | qBittorrent Web UI address | `http://localhost:8080` |
| `QB_USER` | qBittorrent login | — |
| `QB_PASS` | qBittorrent password | — |
| `QB_API_KEY` | qBittorrent API key (if used) | — |
| `QB_API_HEADER` | Header for the API key | `X-API-Key` |
| `TORRENTCLAW_SEARCH_LIMIT` | Maximum search results limit | `20` |
| `TORRENTCLAW_MIN_CHOICE_DELAY_MS` | Minimum delay before downloading (ms) | `3000` |
| `TORRENTCLAW_SESSION_LOCK_MS` | Session lock duration (ms) | `30000` |
| `TORRENTCLAW_MAX_SEARCH_AGE_MS` | Max age for search cache (ms) | `600000` |

## Example MCP Configuration

Add the following to your MCP client config:

```json
{
  "mcpServers": {
    "torrentclaw": {
      "command": "node",
      "args": ["/full/path/to/torrentclaw.js"],
      "env": {
        "TORRENTCLAW_KEY": "your-api-key",
        "TORRENTCLAW_PROXY": "proxy-address:port", 
        "QB_HOST": "qbittorrent-server-address:port",
        "QB_USER": "qbittorrent-login",
        "QB_PASS": "qbittorrent-password",
        "QB_API_KEY": "qbittorrent-api-key"
      }
    }
  }
}
```

## Tools

### `search_content`

Searches for torrents based on a query.

**Parameters:**
- `query` (string, required) — Search query
- `type` (string, optional) — `movie` or `show`
- `sort` (string, optional) — `relevance`, `seeders`, `year`, `rating`, `added`

**Returns:** A Markdown table of results and a question about selecting a variant for download.

### `start_download`

Adds the selected torrent to qBittorrent.

**Parameters:**
- `variant` (integer, required) — Variant number from the search table
- `user_choice` (string, required) — Exact user response with the variant number

**Returns:** Confirmation of download start.

## How it Works

1. User makes a request → `search_content` is called
2. The server searches via TorrentClaw API and displays the results table
3. User selects the variant number → `start_download` is called
4. The server adds the torrent to qBittorrent queue
5. Downloading is executed on the server (qBittorrent)

## Security

- API keys and passwords are redacted in error messages
- qBittorrent cookies are removed after use
- HTTP requests are performed via `execFileSync` (without shell injection)
- Circuit breaker locks the session upon repeated errors

## License

MIT License

## Credits

Creators of torrentclaw.com

DeepSeek, QWEN 4 MAX
