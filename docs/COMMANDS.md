# Commands — GitHub Lens Ultra

Complete command reference for [@Gitguts_bot](https://t.me/Gitguts_bot), grouped
the same way as the bot's own `/help` guide (12 sections). Every command below
exists in the deployed bot. You rarely need commands at all: send a repo link,
`owner/repo`, a topic, or a question, and use the buttons.

<div dir="rtl">

مرجع کامل فرمان‌های ربات، با همان دسته‌بندی راهنمای داخل ربات (`/help`).
در عمل فرمان لازم نیست: لینک مخزن، `owner/repo`، موضوع یا سؤال بفرست و با دکمه‌ها جلو برو.

</div>

## Quick start · شروع سریع

| Input | Result |
|---|---|
| Repo link or `owner/repo` | Full dossier in 12 rich tabs |
| A topic, e.g. `react state management` | Smart (hybrid semantic + lexical) search |
| A direct question | AI assistant with live GitHub data |
| `/start` | Home page — every button with its own description |
| `/help` | Complete guide, 12 expandable sections |
| `/app` | Lens mini app (also the Lens button beside the message box) |

## Discovery & search · کشف و جست‌وجو

| Command | Description |
|---|---|
| `/search <topic>` | Hybrid semantic + lexical search, automatic query translation, advanced filters |
| `/trending` | Hot projects: daily, weekly, monthly, all-time, with real growth stats and language filters |
| `/browse` | Curated categories: AI, security, DevOps, web, mobile, and more |
| `/gems` | Hidden gems: low-star, high-quality, lesser-seen projects |
| `/random` | Interest-weighted random discovery |
| `/feed` | Personal feed from your interests and subscriptions |
| `/similar owner/repo` | Projects similar to a repo |
| `/map` | Topic map of projects |

## Deep scout · کاوش عمیق

A repo link or `/scout owner/repo` opens the dossier. All 12 tabs are clean
rich messages: **overview, growth, languages, community, releases, issues,
PRs, commits, health & CI, security, changelog, contributing**. Under each
tab: image card, AI analysis, download, save, subscribe, and repo card.

| Command | Description |
|---|---|
| `/scout owner/repo` | Full 12-tab dossier |
| `/compare owner/repo owner/repo` | Side-by-side comparison with a winner per row |
| `/changelog owner/repo` | Recent changes summary |
| `/chart owner/repo` | Growth and activity chart |
| `/files owner/repo` | File tree with folders |
| `/card owner/repo` | Shareable image card |

## AI assistant & building · دستیار و ساخت

| Command | Description |
|---|---|
| `/ask <question>` | Assistant with live GitHub data |
| `/repochat owner/repo` | Chat with the repo itself, with sources |
| `/ai owner/repo` | Structured repo analysis |
| `/translate owner/repo` | README translation into your language |
| `/code` | Explain code |
| `/review owner/repo#12` | Review a pull request |
| `/arch` | Explain architecture |
| `/appgen <description>` | **Build a complete project**: queued with a visible position, built and tested, ZIP delivered in the bot. Quota: 2/day |
| `/workflow <description>` | **Build a GitHub Actions workflow**: file delivered in the bot. Quota: 5/day |

## Find agent skills · پیدا کردن اسکیل‌ها

| Command | What it does |
|---|---|
| `/skills` | Open the skills finder: pick one of 24 domains (or hottest / today's freshest / search), browse verified `SKILL.md` skills refreshed daily from GitHub, open a repo's overview, and install only that skill as a ZIP inside a rich message. Also a Skills tab in the Lens mini app. |

## Download & security · دانلود و امنیت

| Command | Description |
|---|---|
| `/dl owner/repo` | Direct download; `@ref` for branch/tag, `zip` or `tar` for format; large files cached and split |
| `/scan owner/repo` | Full security scan with score and fixes |
| `/security owner/repo` | Dependencies and known vulnerabilities |
| `/secrets owner/repo` | Leaked key and secret hunt |
| `/cve` | Latest security advisories |

## Toolbox · جعبه‌ابزار

| Command | Description |
|---|---|
| `/tools` | Package conversion: deb, rpm, arch, apk |
| `/ip`, `/asn` | IP, domain, and ASN lookup with location and organization |
| `/dev` | Developer tools: cron, regex, CIDR, JWT, Base64, hash, UUID, time, JSON, gitignore, SemVer, colors |
| `/cron`, `/cidr`, `/hash`, `/jwt` | Shortcuts into the developer tools |

## More sections · بخش‌های بیشتر

| Command | Description |
|---|---|
| `/postmaker` | Channel Editorial Studio: rich channel post from any repo or topic; publishing only with your approval |
| `/netradar` | Live free-internet radar: 20 verified official projects (cores, clients, DNS & tools, measurement) with live stars/release/activity, a fresh live-search section, official sources (OONI Explorer, IODA, Cloudflare Radar, Tor Bridges, Psiphon), direct downloads, refresh |
| `/help` | This guide inside the bot |

## Hub & channels · هاب و کانال‌ها

| Command | Description |
|---|---|
| `/hub` | Watch important repos: real-changes digest nightly at **22:00 Tehran**, instant major-release/security alerts, topic radar, sentence rules, Friday report |
| `/channels` | Connect and set your default publishing channel once; Studio, Hub, and project featuring use it |
| `/project` | Feature your own project with a polished card and analysis to your default channel |

Channel publishing always happens only with the owner's approval.

## Account, profile & contributing · حساب و مشارکت

| Command | Description |
|---|---|
| `/profile`, `/dashboard` | Profile, badges, dashboard, usage stats |
| `/favorites`, `/subs`, `/interests` | Favorites, subscriptions, topic interests |
| `/connect` | Link your GitHub account |
| `/keys` | Donate an AI key to the shared pool |
| `/leaderboard`, `/refer`, `/plan` | Leaderboard, invites, plans |
| `/contribute` | Contribution opportunities and first-PR guide |
| `/issues`, `/firstpr` | Shortcuts into contribution |
| `/language` | UI and README-translation language (five languages) |

## Lens mini app · مینی‌اپ لنز

`/app` (or the Lens button) opens the mini app on your own account and data:
home, explore, toolbox, and profile, with project search and browsing, repo
dossiers, assistant chat, and complete-project and workflow building. Open it
from inside the bot so Telegram identity verifies correctly.

## Tips · نکته‌ها

| Command | Description |
|---|---|
| Back button | Shows the previous screen only; never re-runs an operation |
| Inline mode | In any chat, type the bot username, then a topic or repo name |
| `/inline` | Inline-mode guide |
| `/id` | Your Telegram ID |
| `/reset` | Clear a half-finished state |
| `/about` | About the bot |
