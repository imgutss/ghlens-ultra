<div align="center">

<img src="docs/assets/avatar.png" width="118" alt="GitHub Lens Ultra">

# GitHub Lens Ultra

**An open-source observatory inside Telegram: discovery, deep repo dossiers, AI assistance, complete project and workflow building, security, downloads, a live free-internet radar, and a daily-refreshed agent-skills finder.**

**Cloudflare Workers · D1 · KV · Queues · Durable Objects · Workers AI**

[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-f38020?style=flat-square&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![Telegram](https://img.shields.io/badge/Telegram-%40Gitguts__bot-26a5e4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Gitguts_bot)
[![MIT](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square)](LICENSE)

<img src="docs/assets/hero.jpg" width="620" alt="GitHub Lens Ultra">

**[Telegram bot](https://t.me/Gitguts_bot)** · **[فارسی](README.md)** · **[Commands](docs/COMMANDS.md)** · **[Features](docs/FEATURES.md)** · **[Architecture](docs/ARCHITECTURE.md)** · **[Deploy](docs/DEPLOY.md)** · **[Changelog](CHANGELOG.md)**

</div>

## What it does

Send a GitHub repo link, or just `owner/repo`, and get its full dossier in
**12 rich-message tabs**. Type a topic and smart search finds projects. Ask a
question and the assistant answers with live GitHub data. Or describe the
project you want: it is built, tested, and delivered as a ZIP right inside
Telegram.

```text
https://github.com/owner/repo   →  full dossier in 12 rich tabs
react state management          →  hybrid semantic + lexical search
/appgen a light FastAPI API     →  build queue → tests → ZIP in the bot
/netradar                       →  live free-internet radar
```

## Find agent skills 🧩

<img src="docs/assets/skills.svg" width="100%" alt="Find agent skills">

From the bot's main page or the mini app's **Skills** tab (after Home, before
Explore): pick a domain first (**24 domains**), then browse only verified
skills — every repo is checked for a real `SKILL.md` before it is listed, and
the data refreshes **daily** from GitHub. Tapping a repo opens its 12-tab
overview; **Install skill** zips only that skill and delivers it inside a rich
message. The mini app shows image cards with a ~5-line "what is this skill
for?" and Explore-style pagination. Direct command: `/skills`.

## Features at a glance

| Area | What you get |
|---|---|
| **Discovery & search** | Hybrid semantic + lexical search with automatic query translation and advanced filters (`/search`) · daily/weekly/monthly/all-time trending with real growth stats (`/trending`) · curated browsing (`/browse`) · low-star, high-quality hidden gems (`/gems`) · random discovery (`/random`) · personal feed (`/feed`) · similar projects (`/similar`) · topic map (`/map`) |
| **Deep scout** | Every repo dossier in 12 rich tabs: overview, growth, languages, community, releases, issues, PRs, commits, health & CI, security, changelog, contributing — with image-card, AI-analysis, download, save, subscribe, and repo-card buttons under each tab · side-by-side comparison (`/compare`) · changelog (`/changelog`) · growth chart (`/chart`) · file tree (`/files`) · share card (`/card`) |
| **AI assistant** | Questions answered with live GitHub data (`/ask`) · chat with the repo itself, with sources (`/repochat`) · structured repo analysis (`/ai`) · README translation (`/translate`) · code explanation (`/code`) · PR review (`/review`) · architecture explanation (`/arch`) |
| **Build project & workflow** | **Complete project building** (`/appgen`): your request enters a queue with a visible position, the project is built and tested, and the ZIP is delivered in the bot — quota 2 projects/day · **Workflow building** (`/workflow`): a GitHub Actions workflow is built and its file sent in the bot — quota 5 workflows/day |
| **Download & security** | Direct repo download with `@ref` for branch/tag and `zip`/`tar` format; large files cached and split automatically (`/dl`) · full security scan with score and fixes (`/scan`) · dependencies and known vulnerabilities (`/security`) · leaked key/secret hunt (`/secrets`) · latest advisories (`/cve`) |
| **Toolbox** | Package conversion for deb/rpm/arch/apk (`/tools`) · IP, domain, and ASN lookup (`/ip`, `/asn`) · developer tools: cron, regex, CIDR, JWT, Base64, hash, UUID, time, JSON, gitignore, SemVer, colors (`/dev`, shortcuts `/cron`, `/cidr`, `/hash`, `/jwt`) |
| **Free-internet radar** | Live and constantly changing (`/netradar`): 20 verified official projects across cores, clients, DNS & tools, and measurement, with live stars, language, latest release, and activity from each official repo, a fresh live-search section, official sources (OONI Explorer, IODA, Cloudflare Radar, Tor Bridges, Psiphon), direct downloads, and a refresh button |
| **Hub & channels** | Hub (`/hub`): watch important repos — a real-changes digest every night at **22:00 Tehran**, instant major-release and security alerts, topic radar, sentence rules, Friday report · My channels (`/channels`): connect your publishing channel once for Studio, Hub, and project featuring · Channel Editorial Studio (`/postmaker`): build a rich channel post from any repo or topic — publishing only with your approval |
| **Account & contributing** | Profile and dashboard (`/profile`, `/dashboard`) · favorites and subscriptions (`/favorites`, `/subs`, `/interests`) · link GitHub (`/connect`) · donate an AI key to the shared pool (`/keys`) · leaderboard, invites, plans (`/leaderboard`, `/refer`, `/plan`) · contribution opportunities and first-PR guide (`/contribute`, `/issues`, `/firstpr`) · feature your own project (`/project`) |
| **Lens mini app** | From the Lens button beside the message box or `/app`: home, explore, toolbox, and profile, with project search and browsing, repo dossiers, assistant chat, and complete-project and workflow building, on your own account and data |
| **Interface & help** | Every screen is a clean rich message whose text matches its own buttons · complete guide with 12 expandable sections (`/help`) · Back only shows the previous screen and never re-runs an operation · inline mode in any chat (`/inline`) · five UI and README-translation languages (`/language`) |

Full command list: **[docs/COMMANDS.md](docs/COMMANDS.md)**

## Architecture

The bot runs on a single Cloudflare Worker — no side server.

```mermaid
flowchart TB
  TG["Telegram<br/>webhook · inline · Lens mini app"] --> W
  GH["GitHub API<br/>REST · GraphQL · search"] --> W
  W["Worker — TypeScript<br/>command/button router · rich messages"]
  W --> D1[("D1<br/>users · build queue")]
  W --> KV[("KV<br/>CACHE + STATE")]
  W --> Q["Queues<br/>heavy jobs"]
  W --> DO["Durable Object<br/>per-user session & lock"]
  W --> AI["Workers AI<br/>assistant & analysis"]
```

- The **project/workflow build queue** lives in D1; a user's request is queued,
  built and tested, and the result is delivered back to that same user by the bot.
- The **free-internet radar** reads live data from the GitHub API with a short
  cache and falls back to the last good data if the API is briefly unavailable.
- More detail: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** and **[docs/HUB-OS.md](docs/HUB-OS.md)**

## Run it

```bash
git clone https://github.com/imgutss/ghlens-ultra && cd ghlens-ultra
npm ci
./scripts/bootstrap.sh     # create Cloudflare resources + D1 schema + deploy
./scripts/set-secrets.sh   # set secrets (names only in docs/DEPLOY.md)
npx wrangler deploy
WORKER_URL=https://ghlens-ultra.<sub>.workers.dev ./scripts/set-webhook.sh
```

Step-by-step guide, variable/secret names (never values), and troubleshooting:
**[docs/DEPLOY.md](docs/DEPLOY.md)**

## Quality gate

```bash
bash scripts/check.sh
# schema generation from schema/d1.sql · strict typecheck · SQL/bind matching
# button-key uniqueness · command & callback audits · algorithmic tests
```

## Limits

| Limit | Behaviour |
|---|---|
| Telegram upload cap | Large files are cached and split automatically |
| Daily build quota | 2 complete projects and 5 workflows per user per day |
| Channel publishing | Always only with the channel owner's approval |
| Mini-app identity | Open the mini app from inside the bot so Telegram identity verifies |

## Repository layout

```text
src/          Worker code: router, Telegram, GitHub, AI, hub, features
schema/       D1 schema
scripts/      bootstrap, secrets, webhook, audits, tests
docs/         commands, features, architecture, deploy, guides
actions/      helper workflow for repo packaging
preview/      mini-app preview
```

## License

MIT — [LICENSE](LICENSE). Data comes from GitHub's public APIs and the official
sources listed in the radar, each under its own terms.
