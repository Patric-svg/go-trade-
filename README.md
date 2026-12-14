<div align="center">

# 📊 GoTrade Sentinel

**Real-time crypto price dashboard with a resilient Go backend**

![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![Standard library](https://img.shields.io/badge/dependencies-stdlib%20only-success)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CoinGecko](https://img.shields.io/badge/data-CoinGecko-8DC63F?logo=coingecko&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

The server fetches live USD prices for six assets from the CoinGecko API and serves a lightweight dark-mode dashboard that refreshes automatically.

## ✨ Features

- 💹 **Live prices** for BTC, ETH, XRP, SOL, ADA and DOGE
- 🛡️ **Resilient API layer**: network failures, upstream errors (such as HTTP 429 rate limits) and malformed responses are handled separately, so the dashboard shows an offline state instead of crashing
- ⏱️ **5-second upstream timeout**, so a slow API never hangs the server
- 📦 **Single binary**: Go's standard `net/http` serves both the JSON API and the static dashboard
- ☁️ **Deploy-ready**: reads the `PORT` environment variable and defaults to 8080

## 🧩 How it works

```mermaid
sequenceDiagram
    participant B as Browser (static/index.html)
    participant S as Go server (main.go)
    participant C as CoinGecko API
    B->>S: GET /
    S-->>B: Dashboard HTML/JS
    loop every 20 seconds
        B->>S: GET /api/prices
        S->>C: GET simple/price (5 s timeout)
        alt success
            C-->>S: 200 JSON prices
            S-->>B: 200 {bitcoin:{usd}, ...}
        else network failure
            S-->>B: 503 {"error":"Network Error"}
        else upstream error (e.g. 429)
            S-->>B: 502 {"error":"API Error"}
        else bad JSON
            S-->>B: 500 {"error":"Data Parse Error"}
        end
    end
```

## 🚀 Run locally

Requires **Go 1.23 or newer** (`go version` to check).

```bash
git clone https://github.com/Patric-svg/go-trade-.git
cd go-trade-
go run main.go
```

Open http://localhost:8080. To use another port: `PORT=9090 go run main.go` (PowerShell: `$env:PORT=9090; go run main.go`).

**Build a binary:**

```bash
go build -o gotrade .
./gotrade            # Windows: gotrade.exe
```

Run it from the repository folder, because the dashboard is served from `./static`.

## 🔌 API

`GET /api/prices` returns an object keyed by coin (`bitcoin`, `ethereum`, `ripple`, `solana`, `cardano`, `dogecoin`), each with a `usd` price.

| Status | Meaning |
|---|---|
| 200 | Prices returned |
| 503 | Network error reaching CoinGecko |
| 502 | CoinGecko returned a non-200 status (often a rate limit) |
| 500 | CoinGecko's response could not be parsed |

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `go: command not found` | Go not installed or not on PATH | Install Go 1.23+ from go.dev/dl and reopen the terminal |
| `go.mod requires go >= 1.23` | Older Go version | Upgrade Go |
| `listen tcp :8080: bind: address already in use` | Port 8080 is taken | Stop the other process or set `PORT` to another value |
| Dashboard shows **Offline** | Server can't reach CoinGecko (no internet, firewall or proxy) | Check `curl https://api.coingecko.com/api/v3/ping` from the same machine |
| Dashboard flips to offline after many refreshes | CoinGecko free-tier rate limit (HTTP 429, returned as 502) | Wait a minute; keep the refresh interval at 20 s or longer |
| Page at `/` is 404 | Server started from a different folder, so `./static` isn't found | `cd` into the repository before `go run` / running the binary |
| Prices show as `0` | CoinGecko changed a coin id | Update the field names in `CryptoResponse` in `main.go` |

## 🗺️ Roadmap

- [ ] Unit tests for the price handler with a mocked HTTP client
- [ ] Short-lived response cache to reduce API calls
- [ ] Dockerfile and GitHub Actions CI

See [Toolkit_Document.md](Toolkit_Document.md) for notes on how the project was built.

## 📄 License

Released under the [MIT License](LICENSE).
