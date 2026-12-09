# The Living Draft

> Your life, one memory at a time.

**The Living Draft** is a private, voice-first journal for your whole life, laid out like a notebook. Say (or type) a memory from any age, in any order. It keeps your exact words, turns them into a story you'll want to read later, works out roughly when it happened without inventing a date, notices who was there and what they meant to you, and files it in the right chapter of your life. Tell the same memory again and both tellings are kept side by side, with what changed laid out plainly.

Built for **HackUMass XIV**.

**Developed by Akanksha Bursu**

---

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Writing Helper (AI)](#writing-helper-ai)
- [Accounts](#accounts)
- [Deployment](#deployment)
- [Scripts](#scripts)
- [Architecture](#architecture)
- [Evaluation](#evaluation)
- [Privacy](#privacy)
- [Project Layout](#project-layout)
- [Known Limits](#known-limits)

---

## Features

### Capture and understand

- **Capture.** Talk, type or both. Review everything before saving: story, title, date and why it was chosen, people and their roles, and how it felt then and now.
- **Honest dates.** "I was eight or nine" lands in both chapters but is stored once. "Sixth grade" is a hint, not a fact. "I don't know when" stays an open question instead of getting a made-up year.
- **Memory Evolution.** Every telling is kept. Differences are labelled (new detail, left out, told differently, possible inconsistency, less certain, corrected, seen differently). When two tellings disagree, you decide how to keep them.
- **People.** Aliases ("Mom", "Mummy", "my mother"), photos, merging and splitting, relationships, and a timeline of every memory a person appears in.

### Explore your life

- **Life.** Search, recent memories and saved items, then every year of your life as a glowing point on a path.
- **Milestones.** Your own turning points, dated exactly, by month and year, or by rough age.
- **Places.** A 3D globe, flat map or list, with places sized by memory count and tinted by feeling.
- **Threads in 3D.** Every memory as a light, connected by coloured threads with a quote from each side explaining the link.
- **Compare.** Put two to six memories side by side to see what's alike, different and changed.
- **Ask.** Questions answered only from what you've recorded, with citations and a plain note on what it can't tell you.
- **Saved.** Bookmarked memories, plus comparisons and answers you chose to keep.
- **Recaps.** For a chapter, season, person or search, honest about the gaps.

### Make it yours

- **Story Books.** A separate space for fiction that never mixes with your own memories.
- **Album.** Your memories in reading order, with notes, read-aloud, and a print/PDF version.
- **Atmosphere.** Lamplight that follows the time of day, optional weather, and per-memory music generated in the browser.
- **Read aloud.** Natural voices from Kokoro, an open model that runs on your own machine.
- **Control.** Time capsules, reflections, full export, real deletion, and a lock.

---

## Quick Start

**Requirements:** Node.js 22.13 or newer. No database server, API keys or paid services.

```bash
npm install
npm run seed
npm run dev
```

Open http://localhost:5173.

For everyday use, run the faster built version:

```bash
npm run serve
```

Open http://localhost:4317.

### Sample notebook

`npm run seed` loads a fictional notebook (Kinjal, 23) with 48 memories, 17 people, 13 places, photos, answered follow-ups and 11 threads. On the welcome page press **Explore the demo notebook**, or sign in with:

| Email | Password |
| --- | --- |
| `kinjal@example.com` | `kinjal-demo` |

- Re-running the seed asks before replacing an existing notebook (`npm run seed -- --force`).
- To use it as yourself, press **Start your notebook**. A notebook has one owner, so you'll be asked to replace the sample. A backup is saved to `apps/server/data/backups`, and `npm run restore-sample` brings it back.
- The seed paints a scene per memory using the free Pollinations service, which is slow (about one image every 45 seconds). Press Ctrl+C any time, use `npm run seed -- --force --no-art` to skip it, or `npm run art` to fill in the rest later. Memories without a generated scene get one painted locally in the browser.

Live speech-to-text works in Chrome, Edge and Safari. Other browsers can still record audio, and you can always type.

---

## Writing Helper (AI)

Out of the box, a fast rule-based pass reads every memory (reading copy, dates, people, feelings). For richer results, enable the writing helper in **Settings → Writing helper**.

**What it does**

- Edits each memory into a readable story without inventing anything, and writes a clear title.
- Works out who was there, their role in this memory, and how they relate to you.
- Picks feelings from a set of 28, both at the time and looking back, with reasons.
- Notices places, milestones, themes and time clues.
- Asks two to four optional follow-up questions; answers become part of the memory.
- Answers questions, compares memories and finds threads, always citing the memories used.

**Two ways to run it**

| Option | How | Speed |
| --- | --- | --- |
| **On this computer** | Press **Download** (Qwen3 4B Instruct, 2.4 GB, once, from Hugging Face). Runs in its own process, on the GPU when possible. | Slow on laptops: about 4 to 5 words per second on Intel Iris Xe. A new memory takes about a minute in the background. |
| **Hosted service** | Press **Connect a service**, pick Groq, OpenRouter, OpenAI or any OpenAI-compatible service, and paste your API key. | Seconds. |

The API key is stored in the notebook's database, never shown again and never exported. With a hosted service, the memory text being processed is sent to it over HTTPS, so choose one whose privacy terms you accept.

**Server configuration** (Settings will show it as set by the server):

```bash
LIVING_DRAFT_AI_URL=https://api.groq.com/openai/v1
LIVING_DRAFT_AI_KEY=...
LIVING_DRAFT_AI_MODEL=llama-3.3-70b-versatile
```

---

## Accounts

One notebook, one owner. Sign up with an email and password and choose whether the device stays signed in (30 days, otherwise 12 hours).

- **Two-step sign-in** is optional and can be changed in Settings (turning it off requires your password). New devices ask for an emailed 6-digit code or an authenticator app. Trusted devices skip the second step for 90 days.
- **Password reset** sends a reset link.
- **Email.** Without a mail server, codes and links are written to `apps/server/data/outbox` and printed in the server console. Set `LIVING_DRAFT_SMTP=smtp://user:password@host:587` (and optionally `LIVING_DRAFT_MAIL_FROM`) to send real email.
- **Google sign-in** appears when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set. The redirect URL is `<your address>/api/auth/google/callback`; set `LIVING_DRAFT_PUBLIC_URL` when the address isn't localhost.

---

## Deployment

### GitHub Codespaces (full app)

On GitHub, press **Code → Codespaces → Create**. The dev container installs everything, seeds the sample notebook (without art) and starts the built app on port 4317. Use a 4-core machine or larger. For speed, add `LIVING_DRAFT_AI_URL`, `LIVING_DRAFT_AI_KEY` and `LIVING_DRAFT_AI_MODEL` (and optionally `LIVING_DRAFT_SMTP`) as Codespaces secrets first.

### GitHub Pages (on-device app)

Set Pages to deploy from **GitHub Actions** in the repository settings. The workflow in `.github/workflows/pages.yml` builds the browser-only app, bundles the sample notebook behind **Explore the demo notebook**, and publishes it at `https://<user>.github.io/<repo>/`.

- No server: each visitor's notebook lives in their own browser.
- No email, so two-step sign-in uses an authenticator app.
- The writing helper works once you connect a hosted model with your own key. Without one, the rule-based pass does the reading.
- Building from Git Bash on Windows? Prefix the command with `MSYS_NO_PATHCONV=1`:

  ```bash
  MSYS_NO_PATHCONV=1 LIVING_DRAFT_BASE=/living-draft/ npm run build:app
  ```

### Android and Wear OS

`apps/android` contains a phone app and a native Wear OS watch app. Both connect to a notebook running in a Codespace, so processing happens there. The watch pairs with a one-time code sent from the phone over Bluetooth, shows a memory for today, reads it aloud, saves new memories by voice and answers questions. See [docs/apps.md](docs/apps.md#android-phone-and-wear-os-apps).

### Installable app

`npm run build:app` builds a version that runs entirely on-device with its own SQLite database and no server. It installs on Windows, Mac, Android and iPhone, works offline, and includes a watch-sized Glance screen and a hands-free mode for earbuds and Meta glasses. Try it with `npm run preview:app` at http://localhost:4180. See [docs/apps.md](docs/apps.md).

---

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | API on :4317 and web app on :5173, reloading on change |
| `npm run serve` | Builds and runs the app on :4317 |
| `npm run seed` | Loads the sample notebook (`-- --no-art` skips scene art) |
| `npm run restore-sample` | Restores the sample notebook saved at signup |
| `npm run art` | Generates missing memory scenes |
| `npm run demo:export` | Packs the current notebook into the demo zip for the on-device app |
| `npm run build:app` | Builds the on-device app into `apps/web/dist-app` |
| `npm run preview:app` | Serves the app build on :4180 |
| `npm test` | Engine unit tests and API integration tests |
| `npm run eval` | Runs the hand-labelled evaluation set |
| `npm run typecheck` | TypeScript across every workspace |
| `npm run lint` / `npm run format` | ESLint and Prettier |

---

## Architecture

```
Browser (React)                Local server (Express)                    Disk
- mic + MediaRecorder   --->   - zod-validated API               --->    - SQLite (node:sqlite)
- speech recognition           - text engine (TypeScript)                - media folder
- Web Audio soundscape         - writing helper (llama.cpp, own process) - models
- 3D map and globe (three.js)  - accounts, sessions, mail
```

Two layers read every memory:

1. **Engine** (`packages/engine`): plain TypeScript with no model behind it. It runs instantly on every save, points to the exact words behind each suggestion, and powers the on-device app.
2. **Writing helper** (`apps/server/src/modules/ai`): a local language model in a separate process, constrained to a JSON schema. Its notes are merged over the first pass when they arrive.

Ask, Compare and Threads retrieve memories using small sentence embeddings plus names, roles and synonyms, then have the model answer only from those. See [docs/architecture.md](docs/architecture.md) for the pipeline and data model.

---

## Evaluation

`npm run eval` runs a small, fictional, hand-labelled set for the rule-based layer. Latest results are in [docs/evaluation.md](docs/evaluation.md). When it says two accounts are the same memory, it has been right every time on this set, but it misses about a third of real matches: it prefers keeping two summers apart over merging them by mistake. The set is small, so treat it as a sanity check.

---

## Privacy

- **Local by default.** Everything lives in `apps/server/data`: one database file, your files and downloaded models. There is no cloud copy.
- **Accounts.** Passwords are hashed with scrypt and sessions use http-only cookies. The database file is not encrypted at rest, so treat it like a diary on your desk.
- **Writing helper.** Runs on your computer and memories never leave it, unless you connect a hosted model. Then the text being processed is sent to that service over HTTPS. Settings shows which is in use, and the key is never exported.
- **Email** goes only through your own SMTP server, or to a local folder if none is set. Google sign-in only learns that you signed in.
- **Scene art** sends Pollinations.ai a short description built only from scene and mood words, never your words, names or dates. It can be turned off in Settings.
- **Weather and location** are off until you choose. Your area (rounded to about 10 km) goes to Open-Meteo for today's weather; for a dated memory with a place, only the town and date are sent. Globe placement sends only place names, and only when you press the button.
- **Voice.** The natural voice downloads once from Hugging Face (about 330 MB), then runs locally.
- **Live transcription** uses the browser's speech service, which in Chrome and Edge sends audio to Google or Microsoft. Typing avoids it.
- **Your data, your control.** Settings offers a full `.zip` export and a delete-everything that actually deletes.

---

## Project Layout

```
apps/
  server/      Express API, SQLite schema and migrations, writing helper, accounts, sample notebook
  web/         React app (Vite, Tailwind, React Router, TanStack Query, 3d-force-graph)
packages/
  engine/      Reading copy, time clues, people, feelings, matching, version comparison,
               connections, grounded answers, evaluation set
  contracts/   Request schemas (zod) and response types shared by both apps
docs/          Architecture, evaluation results, apps, demo script
.devcontainer/, .github/workflows/   Codespaces and GitHub Pages
```

---

## Known Limits

- The local writing helper is slow on laptops without a strong GPU. Everything still works while it catches up, and a hosted endpoint fixes the speed if you're happy to send the text there.
- The on-device app (and the GitHub Pages version) needs a hosted model and your own key for the writing helper.
- The rule-based layer is tuned for English and for how people talk about their own past. Unusual phrasing will be missed and can be fixed in review.
- One owner per notebook. Shared family notebooks and cross-device sync are future ideas; export and import bridge the gap for now.
- Native watch and glasses apps, handwriting and generated video are future ideas, not current features.

---

## Credits

Developed by **Akanksha Bursu** for HackUMass XIV.
