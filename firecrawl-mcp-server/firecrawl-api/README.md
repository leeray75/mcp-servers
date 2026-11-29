# firecrawl-api (reference copy of the self-hosted Firecrawl stack)

Copies of the compose files, plus a **sanitized** copy of the `.env`, of the **self-hosted
Firecrawl API** that this MCP server forwards to. The MCP side is documented in
[`../README.md`](../README.md); this folder documents the API side.

| | |
|---|---|
| Deployed location | WSL2 Ubuntu: `/home/leeray/services/firecrawl` (this folder is **not** it) |
| Upstream checkout | `github.com/firecrawl/firecrawl`, compose project `name: firecrawl` |
| Files copied here | `docker-compose.yaml` (upstream, verbatim) · `docker-compose.override.yaml` (local hardening, verbatim) · `.env.example` (secrets redacted) |
| Real secrets | only `/home/leeray/services/firecrawl/.env` — never in this repository |

**These files are documentation, not a deployment.** `build: apps/api`, `apps/playwright-service-ts`
and the `fdb-cluster-file` volume resolve only inside the upstream checkout, so
`docker compose up` from this folder will not work — and would not be the right thing to do anyway.

## Containers (project `firecrawl`, network `firecrawl_backend`)

| Container | Role |
|---|---|
| `firecrawl-api-1` | **the API.** `127.0.0.1:3002 -> 3002` (loopback only, forced by `!override`), reachable as `http://api:3002` on the network |
| `firecrawl-playwright-service-1` | browser renderer (`http://playwright-service:3000/scrape`) |
| `firecrawl-redis-1` | rate limits and queues |
| `firecrawl-rabbitmq-1` | NUQ queue broker (`amqp://rabbitmq:5672`) |
| `firecrawl-nuq-postgres-1` | NUQ store; credentials are the `.env.example` keys above |
| `firecrawl-foundationdb-1` | alternative NUQ backend (`NUQ_BACKEND=fdb`) |
| `firecrawl-mcp` | this repo's MCP server; joins `firecrawl_backend` as an external network |

## Operate the live stack (run in WSL)

```bash
cd /home/leeray/services/firecrawl
docker compose ps                    # status
docker compose logs -f api           # API logs (a scrape request shows up here)
docker compose restart api           # after editing .env
docker compose up -d                 # bring the whole stack back after a WSL restart
```

## Refresh this copy from the live stack

```bash
SRC=/home/leeray/services/firecrawl
DST="/mnt/c/Users/hoyen/Documents/Roo Code Workspace/mcp-servers/firecrawl-mcp-server/firecrawl-api"
cp "$SRC/docker-compose.yaml" "$SRC/docker-compose.override.yaml" "$DST/"
# Then hand-edit .env.example: keep the keys, and replace any real secret with a
# replace-me* placeholder before committing. Do NOT copy .env itself into this folder.
```

## Known caveats

- `USE_DB_AUTHENTICATION=false`: the API itself authenticates nobody. Anything that can reach
  `127.0.0.1:3002` on the host can make it fetch internal/LAN URLs. The MCP gateway's optional
  bearer token does not cover direct calls to the API.
- `SEARXNG_ENDPOINT` is unset in the live stack, so `firecrawl_search` uses the API's DuckDuckGo
  fallback; `domainTools`/Alexandria results are Firecrawl-cloud only. The MCP side strips those
  cloud-only request fields in `src/api-filter.mjs` (see `../docs/SPEC-search-filter.md`).
