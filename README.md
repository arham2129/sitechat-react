# SiteChat

[Try the offline demo](https://arham2129.github.io/sitechat-react/) · Enter **aibitsoft.com** and ask about its services. This independent demo simulates crawling and answers from bundled examples. No live AI service is connected.

Crawl a website, then ask it questions. Answers stream in token by token, come only from the crawled pages, and list their sources. When the pages do not cover a question, SiteChat refuses and shows the site's contact details instead of guessing.

This repository is the React frontend. The backend (Python FastAPI: crawler, hybrid retrieval, LLM with refusal) is a separate service. The frontend also ships a **mock mode**, built from 20 real pages of aibitsoft.com, that runs with no backend and no internet.

![Answer with sources, 1280 px](docs/screenshots/answer-sources-1280.png)

| Ready, with suggested questions | Phone (360 px) | Network error with Retry |
|---|---|---|
| ![Ready state at 768 px: crawled pages in the sidebar, suggested questions in the chat](docs/screenshots/ready-768.png) | ![Answer with sources at 360 px, site summary pinned at the top](docs/screenshots/answer-sources-360.png) | ![Network error with a Retry button at 768 px](docs/screenshots/error-768.png) |

All 6 states at three widths (18 captures) are in [`docs/screenshots/`](docs/screenshots/), indexed in [`docs/verification.md`](docs/verification.md).

## Run it

Use Node.js 24 LTS (24.15.0 or newer in the 24.x series). The locked test dependencies require a newer runtime than Vite alone.

```bash
npm ci
npm run dev          # http://localhost:5173, mock mode by default
```

| Mode | How | What answers |
|---|---|---|
| Mock (default) | `npm run dev` | `src/api/mockClient.ts`, offline, over `src/mocks/site.json`. Header badge: **Demo data**. |
| Live | `VITE_API_MODE=http npm run dev` | The FastAPI backend, proxied from `/api` to `http://localhost:8000` (`vite.config.ts`). Header badge: **Live**. |

Any value other than `http` falls back to mock, so a typo can never point a demo at a backend that is not running. `?simulate=chat-error` makes the first mock question fail, to show the error state and Retry offline.

| Script | Does |
|---|---|
| `npm run build` | Type-check (strict) and build to `dist/` |
| `npm run lint` | ESLint with `typescript-eslint` and `react-hooks` |
| `npm test` | Run the Vitest unit and component suite |
| `npm run test:e2e` | Playwright happy path against the production build (run `npx playwright install chromium` once) |

## Architecture

```mermaid
flowchart LR
  subgraph UI["Components (presentational)"]
    CP[Sidebar: CrawlPanel,<br/>PageList]
    CV[ChatView: MessageList, Message,<br/>SourceList, RefusalNotice,<br/>SuggestedQuestions, Composer]
  end
  subgraph State["Hooks (state and effects)"]
    CJ[useCrawlJob<br/>poll every 1 s, cancel, undo]
    CS[useChatStream<br/>stream, stop, retry]
    R[(chatReducer)]
  end
  subgraph API["src/api"]
    I{{SiteChatClient<br/>interface}}
    M[mockClient<br/>site.json, keyword search]
    H[httpClient<br/>only file that knows<br/>the wire format]
    P[sseParser<br/>fetch + ReadableStream]
  end
  CP --> CJ
  CV --> CS --> R
  CJ --> I
  CS --> I
  I -- "VITE_API_MODE=mock" --> M
  I -- "VITE_API_MODE=http" --> H
  H --> P
  H -- "/api via Vite proxy" --> B[(FastAPI<br/>localhost:8000)]
```

- **Components only render.** State and effects live in hooks: `useCrawlJob` in `App`, `useChatStream` in `ChatView`. A new crawl remounts `ChatView` (keyed by job id), so an old stream can never write into a new conversation.
- **The API contract is assumed** (`src/api/types.ts`), because the backend source was not available. `httpClient.ts` is the only file that knows URLs, JSON field names and SSE event names, so reconciling with the real API is a change to that one file.
- **One assumed extension to the contract:** `CrawlStatus.pages` (optional) lists crawled pages, which feed the sidebar list and the suggested questions. A backend that does not send it loses only those two features.
- **Chat streams over `fetch`**, because `EventSource` cannot send a POST body. `sseParser.ts` rebuilds events split across network chunks, including a split `\r\n` and a split multi-byte character.
- **Everything cancellable takes an `AbortSignal`:** Stop, Cancel crawl, a new crawl, unmount.

## Project layout

```text
src/
  api/         types, client interface, httpClient, sseParser, mockClient (+ mockSearch, mockText)
  hooks/       useCrawlJob, useChatStream, useCrawlForm, useComposer, useAutoScroll, useFocusWhenLost
  state/       chatReducer
  components/  CrawlPanel, BudgetPicker, PageList, ChatView, MessageList, Message, SourceList,
               SuggestedQuestions, RefusalNotice, Composer, StatusBadge, Button, Icon
  lib/         formatUrl, suggestQuestions
  styles/      tokens.css (from docs/DESIGN.md), global.css
  mocks/       site.json (20 pages captured from aibitsoft.com)
e2e/           happy-path.spec.ts
docs/          DESIGN.md, DECISIONS.md, DEMO.md, audit.md, verification.md, screenshots/, brand-capture/
public/fonts/  Inter (OFL), self-hosted for the offline demo
```

## Constraints this was built to

React 18 and TypeScript strict with function components only. CSS Modules and custom-property tokens, with no UI kit, Tailwind, animation library or icon font. Runtime dependencies are `react` and `react-dom` only. No file is over 150 lines. Light theme only. Contrast is AA, measured and recorded in `docs/DESIGN.md`.

## Mock data and its limits

`src/mocks/site.json` is 20 pages captured from aibitsoft.com with `playwright-cli` (text trimmed to 1,500 characters), plus the contact details from the site's own `mailto:` and `tel:` links.

The mock ranks pages by keyword overlap, weighted by how rare each word is across the pages. It answers only with sentences copied word for word from the best page, and refuses below a 0.75 match. On 34 labelled questions it wrongly answered none of the 11 it should refuse, and wrongly refused 2 of the 23 it should answer, both for vocabulary reasons. See [`docs/DEMO.md`](docs/DEMO.md).

Answers are therefore the site's own marketing copy, not neutral facts.

## Docs

- [`docs/DESIGN.md`](docs/DESIGN.md): the design system (tokens, type, spacing, radius, component rules).
- [`docs/DECISIONS.md`](docs/DECISIONS.md): key technical decisions and the alternatives rejected.
- [`docs/DEMO.md`](docs/DEMO.md): a 3-minute demo script, the question guide, and likely panel questions.
- [`docs/audit.md`](docs/audit.md): the Web Interface Guidelines audit, with each finding fixed or justified.
- [`docs/verification.md`](docs/verification.md): screenshots, console check, keyboard-only run, and e2e mutation checks.
