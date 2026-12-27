# Firuz Yuldashev

Full-stack developer.
Studying Software Engineering @ Sichuan University, Chengdu.

I build web apps and Telegram bots with TypeScript and Python, and run them in production.

---

## Projects

### [voiceover-cleanup](https://github.com/FiraYuld/voiceover-cleanup) — Local Voice-Over Cleanup
Open-source command-line tool with a skill for Claude Code and Codex. Removes steady
noise, shortens long pauses, softens breaths between phrases and sets the loudness.
- Runs on the CPU with no uploads; a 10-minute recording takes about 25 seconds on my laptop
- Never changes the original file and lists every edit in a report

`Python` `SciPy` `ONNX Runtime` `FFmpeg`

### [HSR Draft](https://hsrdraftsite.vercel.app) — Tournament Draft Platform
Runs competitive pick/ban matches and whole tournaments for a gaming community:
single and double elimination brackets, scoring rules organizers can edit,
separate links for teams and spectators.
- 2 tournaments completed: 36 duos, about 60 different players; 30+ registered accounts
- Lua compare-and-swap writes in Redis: a stale edit gets a conflict instead of overwriting newer data
- Discord OAuth sign-in and role-based admin access
- 140+ test files, from unit and property-based to Playwright E2E, run in CI

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS v4` `Upstash Redis` `Playwright`

### Aventurine — Telegram Moderation Bot
Protects a channel's discussion group from reaction spam and sleeper accounts.
Scores suspicious activity, bans repeat offenders automatically and leaves
the unclear cases to moderators as Ban / Keep cards.

`Node.js` `TypeScript` `grammY` `Upstash Redis` `Vercel`

### Postupalkin — Telegram Bot for Applicants
Guides applicants to Chinese universities: free and paid sections, payment review
by the team, and support chats built on Telegram forum topics.

`Python 3.12` `aiogram 3` `FastAPI` `Upstash Redis` `Vercel`

<sub>Source code for HSR Draft, Aventurine and Postupalkin is private.</sub>

---

## Tech Stack

**Frontend** — Next.js · React · TypeScript · Tailwind CSS

**Backend** — Node.js · Python · FastAPI · grammY · aiogram

**Data** — Upstash Redis · Turso · Drizzle ORM

**Testing** — Playwright · Vitest · node:test · fast-check · pytest

**Deployment** — Vercel · Docker · GitHub Actions

**AI Workflow** — Claude Code · Codex · Antigravity

---

## Languages

🇬🇧 English · 🇷🇺 Russian · 🇹🇯 Tajik · 🇨🇳 Chinese (HSK 2)

---

[![Telegram](https://img.shields.io/badge/Telegram-FiraYuld-2CA5E0?style=flat&logo=telegram)](https://t.me/FiraYuld)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-firuzyuldashev-0A66C2?style=flat)](https://www.linkedin.com/in/firuzyuldashev/)
[![Email](https://img.shields.io/badge/Email-fyuldashev36@outlook.com-0078D4?style=flat)](mailto:fyuldashev36@outlook.com)
