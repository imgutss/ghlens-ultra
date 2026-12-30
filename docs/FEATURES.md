# Features — GitHub Lens Ultra

What the deployed bot actually does today, section by section. This mirrors the
bot's own `/help` guide and the live menus; the full command list is in
[COMMANDS.md](COMMANDS.md). Persian summary: [README](../README.md) ·
English overview: [README.en.md](../README.en.md).

## 1. Rich-message interface

- Every screen is a clean rich message (title, meta line, summary, bordered
  striped tables, lists, footer) instead of cluttered plain text.
- Each page's text matches its own buttons: one row per button with its own
  description, in keyboard order, Persian and English.
- The start page lists its sections without duplication; «بخش‌های بیشتر / More
  sections» is a full rich page of its own (Studio, live radar, help).
- **Back navigation** only re-renders the previous display screen. Action
  screens (AI analysis, export, project/workflow building, downloads, scans…)
  are skipped on the way back and never re-executed.
- Complete in-bot guide: `/help`, 12 expandable sections, Persian and English,
  every listed command verified against the bot.
- Five UI languages; Persian and English are the fully documented pair here.

## 2. Discovery & search

- Hybrid semantic + lexical search (`/search`) with automatic query translation
  and advanced filters — describe the project in your own words.
- Trending boards (`/trending`): daily, weekly, monthly, all-time, real growth
  stats, language filters.
- Curated browsing (`/browse`), hidden gems (`/gems`), interest-weighted random
  discovery (`/random`), personal feed (`/feed`), similar projects
  (`/similar`), topic map (`/map`).

## 3. Deep scout — 12 rich tabs

Sending a repo link or `owner/repo` (or `/scout`) opens the full dossier.
All 12 tabs use the same rich system as the rest of the bot:

1. Overview · 2. Growth · 3. Languages · 4. Community · 5. Releases ·
6. Issues · 7. PRs · 8. Commits · 9. Health & CI · 10. Security ·
11. Changelog · 12. Contributing

Under each tab: image card, AI analysis, download, save, subscribe, repo card.
Plus `/compare` (side-by-side with a winner per row), `/changelog`, `/chart`,
`/files` (file tree), and `/card` (shareable image card).

## 4. AI assistant

- `/ask` — questions answered with live GitHub data.
- `/repochat` — chat with a repo, answers cite sources.
- `/ai` — structured repo analysis; `/translate` — README translation;
  `/code` — code explanation; `/review` — PR review; `/arch` — architecture.
- Donated-key pool (`/keys`): users can donate an AI key to keep the shared
  pool running; keys are checked before acceptance.

## 5. Build a complete project / build a workflow

The two build sections run on a queue:

- **ساخت پروژهٔ کامل / Build a complete project** (`/appgen`, or the assistant
  button): the request enters the queue, the user sees their queue position,
  the project is built and tested, and the ZIP is delivered inside the bot to
  the same user. Quota: **2 projects/day**.
- **ساخت ورک‌فلو / Build a workflow** (`/workflow <description>`): a GitHub
  Actions workflow is built and its file delivered in the bot.
  Quota: **5 workflows/day**.
- Jobs are stored in D1 (`guts_jobs`) with status tracking; delivery happens
  through the bot, and the status message is updated on completion or failure.

## 6. Find agent skills (`/skills`)

- Main-page section in the bot; tapping it asks for a domain first — 24
  domains plus hottest, today's freshest, and free search.
- Only verified skills: a repo is listed only if its tree really contains a
  `SKILL.md`; data comes live from GitHub and refreshes daily (cached, with
  manual refresh and pagination).
- Tapping a repo opens the same 12-tab rich overview; **Install skill**
  downloads only that skill's folder as a ZIP inside a rich message.
- Mini app: Skills tab after Home and before Explore, domain chips, search,
  image cards with a ~5-line "what is this skill for?", Explore-style
  pagination, and the same one-skill install.

## 7. Download & security

- `/dl owner/repo` with `@ref` (branch/tag) and `zip`/`tar` format; large files
  are cached and split automatically for Telegram's upload cap.
- `/scan` full security scan with score and fixes; `/security` dependencies and
  known vulnerabilities; `/secrets` leaked key/secret hunt; `/cve` latest
  advisories.

## 8. Toolbox

- Package conversion deb/rpm/arch/apk (`/tools`).
- IP, domain, and ASN lookup with location and organization (`/ip`, `/asn`).
- Developer tools (`/dev`): cron, regex, CIDR, JWT, Base64, hash, UUID, time,
  JSON, gitignore, SemVer, colors — with `/cron`, `/cidr`, `/hash`, `/jwt`
  shortcuts.

## 9. Live free-internet radar (`/netradar`)

Rebuilt as a live section, not a static list:

- **20 verified official projects** in four categories — cores (Xray-core,
  sing-box, mihomo, Hysteria, shadowsocks-rust, v2ray-core), clients (v2rayNG,
  Hiddify, Karing, sing-box Android, Lantern, Throne), DNS & tools (AdGuard
  Home, dnscrypt-proxy, cloudflared, 3x-ui, LibreSpeed), measurement (OONI
  Probe, Tor, net4people).
- Per project, live from the official repo via the GitHub API: stars, language,
  latest release and its age or last activity; Tehran "last updated" time and
  a responding-projects count; short cache with fallback to last good data.
- A constantly changing **fresh** section from live GitHub search (recent
  anti-censorship / sing-box / xray activity), with spam/config filtering.
- **Official sources**: OONI Explorer, IODA, Cloudflare Radar, Tor Bridges,
  Psiphon.
- Category screens, per-project and direct client downloads, and a live
  refresh button. Archived or dead repos are dropped, not listed.


  (about 7–10).
- Professional rich messages with linked titles, stats, and a one-line
  "why it's cool" per project; no repeats within 14 days and no morning/night
  repeats where possible.
- Content is prepared ahead of time (preparation starts 08:45 / 23:15) so
- Anti-duplicate log per date/slot/user and opt-out («دیگه نفرست») are enforced;
  eligible recipients only (not banned, recently active, not opted out).

## 11. Hub, channels & studio

- **Hub** (`/hub`): watch important repos — real-changes digest every night at
  **22:00 Tehran**, instant major-release and
  security alerts, topic radar, sentence rules, Friday report.
- **My channels** (`/channels`): connect a publishing channel once; Studio,
  Hub, and project featuring (`/project`) all use it.
- **Channel Editorial Studio** (`/postmaker`): build a rich channel post from
  any repo or topic. Publishing always happens only with the owner's approval.

## 12. Account & contributing

- Profile, dashboard, badges, usage stats (`/profile`, `/dashboard`).
- Favorites, subscriptions, topic interests (`/favorites`, `/subs`, `/interests`).
- Link GitHub (`/connect`), leaderboard, invites, plans
  (`/leaderboard`, `/refer`, `/plan`).
- Contribution opportunities and first-PR guide (`/contribute`, `/issues`,
  `/firstpr`); duplicate menu entries were removed so each section lives in
  its own place (dashboard inside profile, contribution in its own section).

## 13. Lens mini app (`/app`)

- Opens from the Lens button beside the message box, on the user's own account
  and data (Telegram `initData` identity; open it from inside the bot).
- Sections: home, explore, toolbox, profile — project search and browsing,
  repo dossiers, assistant chat, and complete-project / workflow building.

## Platform

- Single Cloudflare Worker (TypeScript): Telegram webhook, inline mode, mini
  app, GitHub REST/GraphQL, Workers AI.
- D1 (users, build queue, daily-post log/featured/opt-out, hub data), KV
  (cache + state), Queues for heavy jobs, Durable Object per-user session/lock.
- Cron-driven schedules in Asia/Tehran: Hub digest 22:00
- Secrets and variable **names** are documented in [DEPLOY.md](DEPLOY.md);
  values never belong in this repository.
