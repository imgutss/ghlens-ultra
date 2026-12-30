# Changelog — GitHub Lens Ultra

Notable changes to the bot and this repository. Dates are Asia/Tehran.

## 2026-12-31 — Find agent skills

- New main-page bot section «پیدا کردن اسکیل‌ها» (`/skills`): domain-first
  picker with 24 domains, only verified `SKILL.md` skills from GitHub,
  daily refresh, pagination, repo overview on tap, and an install button
  that downloads only that skill as a ZIP inside a rich message.
- New Skills tab in the Lens mini app (after Home, before Explore): domain
  chips, search, image cards with a ~5-line "what is this skill for?",
  Explore-style pagination, and one-skill install.
- README, English README, FEATURES and COMMANDS updated with the section.

## 2026-12-30 — Repository refresh

- README rewritten from zero to match the current bot (Persian primary,
  [README.en.md](README.en.md) added); outdated counts and claims removed.
- New [docs/COMMANDS.md](docs/COMMANDS.md): complete command reference grouped
  like the in-bot `/help` guide.
- [docs/FEATURES.md](docs/FEATURES.md) rewritten around the live sections:
  rich messages, 12-tab scout, build queue, live radar, mini app.

## 2026-12-30 — Bot

- **Help rebuilt**: `/help` is now a clean rich message with 12 expandable
  sections (Persian/English), every command verified, daily-post times
  false command-count claim removed.
- **Page texts**: start and «بخش‌های بیشتر» pages rewritten emoji-free, one row
  per button with its own description, exactly matching their keyboards;
  «بخش‌های بیشتر» rebuilt as a full rich page with full-width buttons.
- **Menu cleanup**: duplicate «فرصت مشارکت» and «داشبورد من» removed from the
  «بخش‌های بیشتر» menu only; both remain in their own sections.
- **Live free-internet radar**: rebuilt from a static list into a live section —
  20 verified official projects in 4 categories fetched from the GitHub API,
  a constantly changing fresh section, official sources (OONI Explorer, IODA,
  Cloudflare Radar, Tor Bridges, Psiphon), refresh/category/download buttons;
  archived and dead repos dropped.
- **Back button fixed**: back only re-renders the previous display screen and
  skips action routes, so operations (AI analysis, export, building…) are
  never re-executed by going back; explicit back destinations are preserved.
- **Repo-link rich messages**: all 12 DeepScout tabs plus compare and scout
  home rewritten in the bot's clean rich system, matching the other sections.
- **Build queue reconnected**: «ساخت پروژه کامل» and «ساخت ورک‌فلو» requests are
  picked up from the queue, built and tested, and delivered back through the
  bot (ZIP for projects); queue check stays always active.

## Earlier

- Core platform: Cloudflare Worker with D1, KV, Queues, Durable Objects, and
  Workers AI; discovery/search, 12-tab dossiers, AI assistant, downloads,
  security scans, toolbox, hub and channels, Lens mini app.
