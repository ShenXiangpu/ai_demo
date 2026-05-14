# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```sh
# Frontend (root)
pnpm dev          # Start Vite dev server on port 1002
pnpm build        # Build frontend (type-check + vite build)
pnpm lint         # ESLint check
pnpm lint:fix     # ESLint auto-fix
pnpm type-check   # vue-tsc --noEmit

# Backend (service/)
cd service && pnpm start    # Run dev server on port 3002
cd service && pnpm dev      # Run with watch mode
cd service && pnpm build    # Build with tsup
cd service && pnpm prod     # Run built production server
cd service && pnpm lint     # ESLint check
```

## Architecture

### Project Structure

- **`src/`** — Vue 3 frontend (Vite, TypeScript, Pinia, Vue Router, Naive UI)
- **`service/`** — Express backend (TypeScript, tsup for building)

Not a pnpm workspace monorepo (despite `pnpm-workspace.yaml` existing — it only blocks esbuild/vue-demi builds). Frontend and backend are separate folders.

### Frontend (`src/`)

- **Routing** (`src/router/`): Hash-based, single main route `/chat/:uuid?` with a catch-all → 404. Layout is `ChatLayout` in `src/views/chat/layout/`.
- **State** (`src/store/modules/`): Pinia stores — `auth` (API key/accessToken auth), `chat` (conversation history & messages), `settings` (system message, temperature, top_p), `user`, `app`, `prompt`. Chat state persists to localStorage via `helper.ts` in each module.
- **API layer** (`src/api/`): Axios-based. Key endpoints: `/chat-process` (streaming chat), `/config`, `/session`, `/verify`. Request utility at `src/utils/request/axios.ts`.
- **Chat view** (`src/views/chat/`): `index.vue` is the main chat component. Layout has a sider (session list) and header. Hooks at `src/views/chat/hooks/` for chat logic, scroll, context toggle.
- **UI**: Naive UI component library, Tailwind CSS, custom styles in `src/styles/`. Multi-language support via `vue-i18n` in `src/locales/`.

### Backend (`service/`)

- **Entry** (`service/src/index.ts`): Express app on port 3002. Routes at `/` and `/api/`.
- **Chat adapter** (`service/src/chatgpt/index.ts`): Wraps `chatgpt` npm package. Supports two modes:
  - `ChatGPTAPI` — official OpenAI API (requires `OPENAI_API_KEY`)
  - `ChatGPTUnofficialProxyAPI` — unofficial proxy access (requires `OPENAI_ACCESS_TOKEN`)
  - Proxy support: SOCKS5 (`SOCKS_PROXY_HOST/PORT`), HTTPS proxy (`HTTPS_PROXY`/`ALL_PROXY`)
- **Middleware**: Auth (`AUTH_SECRET_KEY` env var), rate limiter (configurable via `MAX_REQUEST_PER_HOUR`)
- **Config**: `service/.env` for environment variables (copy from `.env.example`)
- **Build**: tsup bundles service into `build/` for production

### Key Environment Variables

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | Official OpenAI API key |
| `OPENAI_ACCESS_TOKEN` | Unofficial access token |
| `OPENAI_API_MODEL` | Model name (default: gpt-3.5-turbo) |
| `OPENAI_API_BASE_URL` | Custom API base URL |
| `AUTH_SECRET_KEY` | Password-protect the instance |
| `MAX_REQUEST_PER_HOUR` | Rate limit |
| `HTTPS_PROXY` / `SOCKS_PROXY_HOST:PORT` | Proxy configuration |

### Docker

- `Dockerfile` at root for containerized deployment
- `docker-compose/` contains Docker Compose configs (with optional nginx)
- Service runs on port 3002
- `AUTH_SECRET_KEY` recommended for public deployments
