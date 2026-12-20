# ApplyHere

> **A local-first, three-phase job search copilot** built with **Next.js 16.5**, **SQLite (`node:sqlite`)**, **Playwright**, and **Google Gemini (`gemini-2.5-flash`)**.

ApplyHere automates the repetitive mechanics of job hunting while keeping your personal data local and putting **you** in final control of every application.

📖 **Read the complete engineering blueprint:** [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md)

---

## How the 3 Phases Work

```mermaid
flowchart LR
    P0["Master Profile & Preferences"] --> P1["Phase 1: Scrape & Match"]
    P1 -->|"Fit Score (0-100)"| P2["Phase 2: Tailor Resume & Export PDF"]
    P2 -->|"Supported ATS"| P3A["Phase 3A: Assisted Auto-Fill (Pause Before Submit)"]
    P2 -->|"Auth Wall / CAPTCHA / Other"| P3B["Phase 3B: Direct Apply Link + Copy Kit"]
```

| Phase | Purpose | Key Capabilities |
| :--- | :--- | :--- |
| **Phase 1 — Discover & Match** | Find relevant openings automatically | Scrapes official public ATS APIs (**Greenhouse**, **Lever**, **Ashby**), open feeds (**RemoteOK**, **Remotive**, **Arbeitnow**, **HN Who's Hiring**), public portal pages (**Y Combinator**, **Internshala**, **LinkedIn** guest search with strict gate respect), plus **any pasted job URL**. Filters by preferences and scores fit (`0–100`). |
| **Phase 2 — Tailor & Export** | Customize your resume truthfully per job | Parses uploaded PDF/DOCX resumes into a structured Master Profile, uses **Google Gemini (`@google/genai`)** to align wording and bullet order to each JD without inventing facts, shows a side-by-side diff + ATS keyword coverage, drafts cover notes/answers, and exports selectable-text PDFs via Playwright. |
| **Phase 3 — Apply & Track** | Speed up submission safely | Launches a **headed Playwright session** for supported ATS forms (`Greenhouse`, `Lever`, `Ashby`), fills fields, uploads your tailored PDF, captures a pre-submit screenshot, and **pauses for your final submit click**—or provides a **Direct Apply Link + Copy-Ready Kit** when login, CAPTCHA, or unsupported portals appear. |

---

## Architecture Highlights

- **Local-First Privacy:** Database (`./data/applyhere.db`), tailored PDFs, screenshots, and browser sessions remain strictly on your machine.
- **Zero Anti-Bot Bypass:** Public portal scrapers halt cleanly on login walls, rate limits, or CAPTCHAs (`AUTH_WALL`, `CAPTCHA_BLOCKED`, `RATE_LIMITED`) rather than trying to evade gates.
- **Next.js 16.5 App Router Ready:** Built for `cacheComponents: true` and `partialPrefetching: true` using `<Suspense>` + `await io()` with Node 24's built-in `node:sqlite`.

---

## Tech Stack

- **Frontend / Server:** Next.js `16.5.3`, React `19.3.1`, Tailwind CSS `4.3.3`
- **Database:** Node.js `v24` built-in `node:sqlite` (`DatabaseSync` with WAL mode)
- **AI Engine:** `@google/genai` (`gemini-2.5-flash` structured JSON outputs) + `zod`
- **Scraping, Parsing & PDF:** `playwright`, `unpdf`, `mammoth`, `cheerio`

---

## Project Status

- [x] **Architecture & Implementation Blueprint:** Documented in [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md)
- [ ] **Milestone 1:** Foundation (`node:sqlite` schema, repositories, `/api/health`, `/profile` resume parser)
- [ ] **Milestone 2:** Phase 1 Job Scraping, Gate Detection, Deduplication & Fit Scorer (`/discover`)
- [ ] **Milestone 3:** Phase 2 Gemini Tailoring Studio & ATS PDF Generator (`/tailor/[jobId]`, `/resumes`)
- [ ] **Milestone 4:** Phase 3 Assisted Auto-Fill, Direct Apply Link Hub & Application Tracker (`/apply`)

---

## Local Repository Structure

Currently initialized with the Next.js 16.5 starter plus the full architectural documentation:

- [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md) — Detailed system design, database ER diagram, API specification, UI routes, and verification plan
- [`app/`](app/) — Next.js App Router entry point
- [`next.config.mjs`](next.config.mjs) — Next.js configuration (`cacheComponents: true`, `partialPrefetching: true`)
