# ApplyHere — Full Implementation Plan

> **Status:** Approved Blueprint · Local-First Architecture  
> **Runtime Target:** Next.js `16.5.3` (App Router, `cacheComponents: true`), React `19.3.1`, Tailwind CSS `4.3.3`, Node.js `v24+` (`node:sqlite`), Playwright, Google Gemini (`@google/genai`)

ApplyHere is a **local-first job application copilot** built around a transparent **three-phase workflow**:

1. **Phase 1 — Scrape & Match:** Discover and aggregate jobs matching your preferences across public ATS APIs, open job feeds, public portal listings, and pasted career URLs.
2. **Phase 2 — Tailor & Export:** Parse your existing resume into a structured Master Profile, truthfully tailor it to each target job using Google Gemini, review changes in a side-by-side diff, and export a clean, ATS-parseable PDF.
3. **Phase 3 — Assisted Auto-Fill & Apply Hub:** Launch a visible Playwright session to pre-fill supported ATS forms and attach your tailored PDF—pausing for your final review before submission—or immediately surface a direct Apply Link + Copy-Ready Apply Kit whenever a site requires login, triggers a CAPTCHA, or uses an unsupported portal.

---

## Table of Contents

1. [End-to-End Architecture](#1-end-to-end-architecture)
2. [Design Principles & Scraping Boundaries](#2-design-principles--scraping-boundaries)
3. [Technology Stack](#3-technology-stack)
4. [Phase-by-Phase Blueprint](#4-phase-by-phase-blueprint)
   - [Phase 0: Master Profile & Search Preferences](#phase-0-master-profile--search-preferences)
   - [Phase 1: Preference-Based Job Scraping & Scoring](#phase-1-preference-based-job-scraping--scoring)
   - [Phase 2: Resume Tailoring Studio & ATS PDF Engine](#phase-2-resume-tailoring-studio--ats-pdf-engine)
   - [Phase 3: Assisted Auto-Fill & Direct Apply Link Hub](#phase-3-assisted-auto-fill--direct-apply-link-hub)
5. [Database Design (`./data/applyhere.db`)](#5-database-design-dataapplyheredb)
6. [Planned Directory Layout](#6-planned-directory-layout)
7. [API Surface & UI Routes](#7-api-surface--ui-routes)
8. [Next.js 16.5 Technical Conventions](#8-nextjs-165-technical-conventions)
9. [Build Milestones & Verification Strategy](#9-build-milestones--verification-strategy)

---

## 1. End-to-End Architecture

```mermaid
flowchart LR
    P0["Master Profile & Preferences<br/>(PDF/DOCX Import + Form Editor)"] --> P1["Phase 1: Job Discovery<br/>(ATS APIs, Open Feeds, Public Portals, Custom URLs)"]
    P1 -->|"Deduplicated & Fit-Scored (0-100)"| P2["Phase 2: Resume Tailoring Studio<br/>(Gemini 2.5 Flash + Diff + ATS PDF Export)"]
    P2 -->|"Greenhouse / Lever / Ashby"| P3A["Phase 3A: Headed Playwright Auto-Fill<br/>(Fill + Attach PDF + Pause Before Submit)"]
    P2 -->|"Login / CAPTCHA / Unsupported ATS"| P3B["Phase 3B: Direct Apply Link Hub<br/>(Apply URL + 1-Click Copy Kit)"]
    P3A --> DB["SQLite Tracker (./data/applyhere.db)"]
    P3B --> DB
```

---

## 2. Design Principles & Scraping Boundaries

### Local-First & Private by Default
- All user data—SQLite database (`./data/applyhere.db`), generated PDFs (`./data/resumes/`), pre-submit screenshots (`./data/screenshots/`), and Playwright's browser session (`./data/browser-profile/`)—stays strictly on your local machine and is ignored by Git.
- Because the app relies on local SQLite persistence and a headed Chromium browser for Phase 3, it is designed for **local Node.js execution** (`npm run dev` or `npm start`) rather than ephemeral serverless hosting.

### Respectful, Gate-Aware Job Scraping
Job platforms vary widely in how openly they expose postings. ApplyHere uses a **tiered adapter model** and **never attempts to bypass logins, rate limits, Cloudflare checks, or CAPTCHAs**:

| Tier | Sources | Access Method | Auto-Apply Support | Gate Handling |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Official Public ATS APIs** | Greenhouse, Lever, Ashby | Official public JSON endpoints per company board token | Yes (Assisted Auto-Fill) | Standard HTTP error handling |
| **Tier 2: Open Feeds & Startup Lists** | RemoteOK, Remotive, Arbeitnow, HN *"Who's Hiring"* (YC startups) | Public JSON / Firebase APIs | Depends on extracted apply link (e.g., Greenhouse/Lever links qualify) | Standard rate limits |
| **Tier 3: Public Web Portals** | Y Combinator (`workatastartup.com`), Internshala, LinkedIn (public guest pages) | Respectful headless Playwright with low concurrency | Manual Apply Link + Copy Kit | Halts immediately on `AUTH_WALL`, `CAPTCHA_BLOCKED`, or `RATE_LIMITED` and logs exact status |
| **Tier 4: Direct URL / Text Import** | Any company career page | User pastes a job URL or raw job description | Classified automatically by URL detector | Instant fallback when portals block scraping |

### Truthful AI Tailoring
- Gemini (`gemini-2.5-flash`) is strictly instructed **never** to fabricate employers, job titles, dates, degrees, or fake performance metrics.
- Tailoring focuses exclusively on reordering relevant bullet points, adjusting summary framing, highlighting verified skills present in your Master Profile, and surfacing **missing keywords** transparently so you decide whether to add context.

### Human-in-the-Loop Auto-Apply
- Phase 3 **never clicks the final Submit button automatically**.
- For supported ATS forms, Playwright opens a **visible (headed) browser window**, fills fields, attaches your tailored PDF, captures a pre-submit screenshot for your audit trail, and pauses so you can inspect every field and submit intentionally.

---

## 3. Technology Stack

| Layer | Choice | Purpose |
| :--- | :--- | :--- |
| **Framework** | Next.js `16.5.3` (App Router) | Server Components, Route Handlers, `cacheComponents: true`, `partialPrefetching: true` |
| **UI & Styling** | React `19.3.1`, Tailwind CSS `4.3.3`, `lucide-react` | Responsive 3-phase workspace, side-by-side diffs, ATS resume live preview |
| **Database** | Node `24` built-in `node:sqlite` (`DatabaseSync`) | Zero-native-build local SQLite with WAL mode & synchronous transactional reliability |
| **AI Engine** | `@google/genai` (`gemini-2.5-flash`) | Structured JSON output (`responseMimeType` + `responseJsonSchema`) for parsing & tailoring |
| **Validation** | `zod` | Schema validation for API payloads, Gemini JSON outputs, and resume structures |
| **Document I/O** | `unpdf`, `mammoth`, Playwright `page.pdf()` | Extract text from PDF/DOCX uploads; export selectable-text single-column ATS PDFs |
| **Automation & HTML** | `playwright`, `cheerio` | Public portal extraction, custom URL parsing, and Phase 3 headed form auto-fill |
| **Testing** | Node `24` built-in `node --test` | Fast unit and integration test suite without extra runner overhead |

---

## 4. Phase-by-Phase Blueprint

### Phase 0: Master Profile & Search Preferences
Before running Phase 1 or Phase 2, set up your reusable baseline once:
- **Resume Upload Parser (`/profile`)**: Upload an existing `.pdf` (`unpdf`) or `.docx` (`mammoth`) resume. Gemini extracts structured sections (`summary`, `skills`, `experience`, `education`, `projects`, `certifications`, contact links) into an editable Master Profile.
- **Default Application Answers**: Store reusable answers for common ATS prompts (work authorization, visa sponsorship needed, notice period, expected compensation, relocation, LinkedIn/GitHub/portfolio URLs).
- **Job Search Preferences (`/discover`)**: Define target job titles/roles, must-have vs. nice-to-have skills, preferred locations, remote/hybrid/onsite mode, experience level, excluded companies/keywords, and your Greenhouse/Lever/Ashby company board token list.

---

### Phase 1: Preference-Based Job Scraping & Scoring

1. **Adapter Fan-Out (`lib/scraper/orchestrator.js`)**
   - Runs enabled adapters in parallel with isolated error boundaries:
     - **Greenhouse** (`boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`)
     - **Lever** (`api.lever.co/v0/postings/{company}?mode=json`)
     - **Ashby** (`api.ashbyhq.com/posting-api/job-board/{boardName}`)
     - **Open Feeds** (RemoteOK, Remotive, Arbeitnow, HN *Who's Hiring*)
     - **Public Portals** (YC Work at a Startup, Internshala, LinkedIn public guest search) guarded by `detectAccessGate()`
   - **Custom URL Importer**: Paste any job link (or raw JD text) to extract `schema.org/JobPosting` metadata or clean page content via `cheerio` / Playwright.
2. **Gate Detection (`lib/scraper/browser.js`)**
   - Checks HTTP `401`/`403`/`429`, redirects to `/login` or `/authwall`, and DOM indicators of reCAPTCHA, hCaptcha, or Cloudflare challenges.
   - Immediately aborts that source cleanly and records diagnostics (`OK`, `AUTH_WALL`, `CAPTCHA_BLOCKED`, `RATE_LIMITED`, `ERROR`) in `scrape_runs`.
3. **Filtering, Deduplication & Fit Scoring (`lib/matching/scorer.js`)**
   - Excludes blocked companies/keywords and computes a deterministic **Fit Score (`0–100`)** weighted across role title alignment, must-have skill coverage, nice-to-have skills, location/remote match, and experience level.
   - Deduplicates postings by normalized `dedupe_key` and classifies each job's `ats_type` and `auto_apply_supported` flag upfront.

---

### Phase 2: Resume Tailoring Studio & ATS PDF Engine

1. **ATS Keyword Analysis & Gemini Tailoring (`lib/resume/tailor.js`)**
   - Compares the target job description against your `master_profile`.
   - Calls `gemini-2.5-flash` with strict JSON Schema output (`responseMimeType: "application/json"`, `responseJsonSchema`) validated by `zod`.
   - Produces:
     - `tailoredResume`: Reordered and phrased summary, experience bullets, projects, and skills aligned truthfully to the JD.
     - `matchedKeywords` & `missingKeywords`: Clear gap checklist.
     - `tailoringNotes`: Bullet-by-bullet explanation of why edits were made.
     - `coverLetter`: Short, job-specific cover note.
     - `screeningAnswers`: Pre-drafted answers to common screening prompts grounded in your default answers.
2. **Interactive Studio (`/tailor/[jobId]`)**
   - Split-pane workspace showing **JD & Keyword Coverage** on the left and **Editable Resume + Side-by-Side Diff (Master vs. Tailored)** on the right.
3. **ATS-Friendly PDF Generation (`lib/resume/template.js` & `lib/resume/pdf.js`)**
   - Renders a single-column, HTML-escaped resume template with clean hierarchy and selectable text (no multi-column parser traps).
   - Converts the exact preview HTML to PDF via Playwright `page.pdf()` and saves it under `./data/resumes/`.

---

### Phase 3: Assisted Auto-Fill & Direct Apply Link Hub

```mermaid
sequenceDiagram
    participant U as User (ApplyHere UI)
    participant API as POST /api/apply
    participant PW as Headed Chromium (Playwright)
    participant ATS as Target ATS Form

    U->>API: Click "Launch Assisted Auto-Fill"
    API->>PW: Launch persistent headed browser
    PW->>ATS: Open apply_url
    PW->>PW: Run detectAccessGate() (Login / CAPTCHA)
    alt Login or CAPTCHA Gate Detected
        PW-->>API: Return blocked_login / blocked_captcha + apply_url
        API-->>U: Display Direct Apply Link + Copy-Ready Packet
    else Form Accessible
        PW->>ATS: Fill Contact, Links, Answers & setInputFiles(tailored.pdf)
        PW->>PW: Save pre-submit screenshot (./data/screenshots/)
        PW-->>API: Return filled_awaiting_submit + filled/unfilled audit
        U->>ATS: Review live browser window & click Submit manually
        U->>API: Mark application as "Applied"
    end
```

- **Path A — Assisted Auto-Fill (`greenhouse`, `lever`, `ashby`)**:
  - Dedicated semantic mappers locate fields by `<label>`, `name`, `id`, `aria-label`, and `autocomplete`, fill contact details and tailored answers, and attach your generated `.pdf` via `setInputFiles`.
  - Records a transparent audit (`filled_fields`, `unfilled_fields`, pre-submit screenshot) and leaves the headed browser open for your final inspection and click.
- **Path B — Direct Apply Link & Copy Kit (`linkedin`, `internshala`, `workday`, `custom`, or blocked forms)**:
  - Immediately displays the direct **Apply Link**, **1-Click Tailored PDF Download**, and **Copy-Ready Fields** (Summary, Cover Note, Links, Screening Answers).
  - Tracks full lifecycle statuses (`Ready → Opened → Applied → Interview → Offer / Rejected`).

---

## 5. Database Design (`./data/applyhere.db`)

Local SQLite (`node:sqlite` `DatabaseSync`) configured with `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;`. Rows are normalized to plain objects before crossing React Server Component boundaries.

```mermaid
erDiagram
    preferences ||--o{ scrape_runs : configures
    scrape_runs ||--o{ jobs : discovers
    jobs ||--o{ tailored_resumes : "tailored for"
    jobs ||--o{ applications : tracks
    tailored_resumes ||--o{ applications : attaches

    preferences {
        int id PK
        text target_roles_json
        text must_have_skills_json
        text locations_json
        text ats_boards_json
        datetime updated_at
    }
    master_profile {
        int id PK
        text full_name
        text email
        text skills_json
        text experience_json
        text default_answers_json
        datetime updated_at
    }
    scrape_runs {
        int id PK
        datetime started_at
        text status
        text sources_summary_json
        int jobs_found
        int jobs_new
    }
    jobs {
        int id PK
        text dedupe_key UK
        text source
        text title
        text company
        text apply_url
        text ats_type
        boolean auto_apply_supported
        int match_score
        text status
    }
    tailored_resumes {
        int id PK
        int job_id FK
        int version
        text tailored_json
        text cover_letter
        text pdf_path
        datetime created_at
    }
    applications {
        int id PK
        int job_id FK
        int tailored_resume_id FK
        text mode
        text outcome
        text blocker_reason
        text screenshot_path
        datetime attempted_at
    }
```

Additional table:
- **`app_settings`**: Key-value store for optional local preferences (e.g., Gemini model override, headless/headed defaults).

---

## 6. Planned Directory Layout

```text
applyhere/
├── .env.example
├── next.config.mjs                     # cacheComponents: true, serverExternalPackages
├── docs/
│   └── IMPLEMENTATION_PLAN.md          # This architectural blueprint
├── app/
│   ├── layout.js                       # Root layout + Geist fonts + AppShell
│   ├── globals.css                     # Tailwind CSS v4 theme + resume print styles
│   ├── page.js                         # Command Center (3-phase overview & health)
│   ├── profile/page.js                 # Phase 0: Master Resume upload & editor
│   ├── discover/page.js                # Phase 1: Preferences, scraper & scored feed
│   ├── resumes/page.js                 # Phase 2: Saved tailored resumes archive
│   ├── tailor/[jobId]/page.js          # Phase 2: Gemini tailoring studio & PDF preview
│   ├── apply/page.js                   # Phase 3: Application queue & pipeline tracker
│   ├── apply/[jobId]/page.js           # Phase 3: Assisted auto-fill / apply link hub
│   └── api/
│       ├── health/route.js
│       ├── preferences/route.js
│       ├── profile/route.js
│       ├── profile/upload/route.js
│       ├── jobs/route.js
│       ├── jobs/[id]/route.js
│       ├── jobs/scrape/route.js
│       ├── jobs/import-url/route.js
│       ├── resumes/tailor/route.js
│       ├── resumes/[id]/route.js
│       ├── resumes/[id]/pdf/route.js
│       ├── apply/route.js
│       ├── apply/[id]/route.js
│       └── apply/screenshots/[filename]/route.js
├── components/
│   ├── AppShell.js
│   ├── ProfileEditor.js
│   ├── DiscoverWorkspace.js
│   ├── ResumeTailorStudio.js
│   └── ApplyWorkspace.js
├── lib/
│   ├── db.js                           # node:sqlite singleton + migrations + plain-row helper
│   ├── repositories/                   # preferences, profile, jobs, resumes, applications
│   ├── ai/gemini.js                    # @google/genai structured JSON wrapper
│   ├── matching/scorer.js              # Deterministic 0-100 job fit scorer
│   ├── scraper/
│   │   ├── types.js
│   │   ├── browser.js                  # Headless/headed Playwright + gate detection
│   │   ├── orchestrator.js
│   │   └── sources/                    # greenhouse, lever, ashby, openFeeds, portals, customUrl
│   ├── resume/
│   │   ├── parser.js                   # unpdf + mammoth + Gemini extraction
│   │   ├── tailor.js                   # Truthful Gemini tailoring + keyword analysis
│   │   ├── template.js                 # ATS-safe HTML template renderer
│   │   └── pdf.js                      # Playwright HTML-to-PDF exporter
│   └── apply/
│       ├── detector.js                 # ATS URL classifier
│       └── autofill.js                 # Headed Playwright field mappers + screenshot audit
└── tests/                              # node --test unit & integration specs
```

---

## 7. API Surface & UI Routes

### Backend Route Handlers

| Endpoint | Methods | Responsibility |
| :--- | :--- | :--- |
| `/api/health` | `GET` | Verifies SQLite DB, `GEMINI_API_KEY` availability, and Playwright Chromium install |
| `/api/preferences` | `GET`, `PUT` | Reads and updates search filters, exclusions, and ATS board tokens |
| `/api/profile` | `GET`, `PUT` | Reads and updates structured Master Profile and default screening answers |
| `/api/profile/upload` | `POST` | Parses uploaded `.pdf` / `.docx` resume into structured profile JSON |
| `/api/jobs` | `GET` | Lists stored jobs filtered by source, status, ATS type, and minimum fit score |
| `/api/jobs/scrape` | `POST` | Runs Phase 1 scraping across enabled adapters and saves diagnostics |
| `/api/jobs/import-url` | `POST` | Scrapes and scores a single pasted job URL or raw JD text |
| `/api/jobs/[id]` | `GET`, `PATCH`, `DELETE` | Reads, updates pipeline status, or archives/deletes a job |
| `/api/resumes/tailor` | `POST` | Runs Phase 2 Gemini tailoring and generates the ATS PDF |
| `/api/resumes/[id]` | `GET`, `PATCH` | Fetches or updates tailored resume JSON, cover note, or answers |
| `/api/resumes/[id]/pdf` | `GET` | Streams the generated PDF for inline preview or download |
| `/api/apply` | `GET`, `POST` | Lists application attempts or launches Phase 3 Assisted Auto-Fill / manual kit |
| `/api/apply/[id]` | `PATCH` | Updates application outcome (e.g., `submitted`, `interview`, `rejected`) & notes |
| `/api/apply/screenshots/[filename]` | `GET` | Serves saved pre-submit audit screenshots from `./data/screenshots/` |

### UI Pages

| Route | Phase | Key Capabilities |
| :--- | :--- | :--- |
| `/` | Overview | Setup checklist (Profile, Gemini, Chromium), funnel metrics, latest scrape run, quick actions |
| `/profile` | Phase 0 | Drag-and-drop PDF/DOCX resume import, Master Profile editor, default application answers |
| `/discover` | Phase 1 | Preference bar, ATS board & feed toggles, Paste URL importer, per-source gate logs, scored job feed |
| `/tailor/[jobId]` | Phase 2 | JD breakdown, ATS keyword meter, Gemini Tailor trigger, Master vs. Tailored diff, PDF preview & export |
| `/resumes` | Phase 2 | Library of all tailored resume versions linked to their target jobs & PDFs |
| `/apply` & `/apply/[jobId]` | Phase 3 | Auto-fill launch & field audit for Greenhouse/Lever/Ashby; Direct Apply Link + Copy Kit for others; status tracker |

---

## 8. Next.js 16.5 Technical Conventions

1. **No `runtime` or `dynamic` Segment Exports:** With `cacheComponents: true` enabled in `next.config.mjs`, Server Components reading from `node:sqlite` must be wrapped in `<Suspense>` and call `await io()` from `'next/cache'` before synchronous DB reads.
2. **Externalized Server Packages:** `playwright`, `playwright-core`, `unpdf`, and `mammoth` are listed in `serverExternalPackages` in `next.config.mjs` so Turbopack leaves native/binary dependencies untouched.
3. **Plain-Object Serialization:** Node's `DatabaseSync` returns `[Object: null prototype]` rows; `lib/db.js` converts every row to a standard object (`{ ...row }`) before passing data to Client Components.

---

## 9. Build Milestones & Verification Strategy

### Phased Build Sequence
1. **Milestone 1 — Foundation:** Install packages, configure `next.config.mjs` & `.gitignore`, build `lib/db.js` + repositories, `/api/health`, `/profile` upload & Master Profile editor.
2. **Milestone 2 — Phase 1 Discovery:** Implement Greenhouse, Lever, Ashby, Open Feeds, gate-safe Public Portals, Custom URL importer, deterministic scorer, and `/discover` workspace.
3. **Milestone 3 — Phase 2 Tailoring & PDF:** Implement `@google/genai` structured tailoring, ATS HTML template, Playwright PDF export, `/tailor/[jobId]` studio, and `/resumes`.
4. **Milestone 4 — Phase 3 Assisted Apply & Tracker:** Implement ATS detector, headed Playwright field mappers with pre-submit screenshot pause, Direct Apply Link + Copy Kit, and `/apply` workspace.

### Automated Verification
- `node --test tests/**/*.test.mjs` — Unit & integration coverage for SQLite migrations/deduplication, scoring weights, ATS URL classification, HTML escaping, and Playwright PDF generation.
- `npm run lint` — ESLint (`eslint-config-next/core-web-vitals`) validation.
- `npm run build` — Production Next.js build verifying `cacheComponents: true` and `<Suspense>`/`io()` boundaries.

### Manual End-to-End Checklist
1. Install Playwright Chromium (`npx playwright install chromium`) and add `GEMINI_API_KEY` to `.env.local`.
2. Upload a sample PDF/DOCX on `/profile` and confirm all sections parse cleanly.
3. Run a scrape on `/discover` with ATS boards + open feeds and verify fit scores and per-source diagnostics.
4. Tailor a resume on `/tailor/[jobId]`, verify the diff view, and download a selectable-text PDF.
5. Run `/apply/[jobId]` on both a supported ATS posting (confirming headed auto-fill pauses before Submit) and an external/gated link (confirming Direct Apply Link + Copy Kit and status tracking).
