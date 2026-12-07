# Maharashtra HSC IT Online Exam Portal & Simulator (2027)

> **Document Purpose:** Architectural specification, syllabus mapping, UI/UX blueprint, question-bank wiring, exam engine rules, and current implementation status for the Maharashtra State Board HSC Information Technology Computerized Exam Portal & Simulator.
>
> **Last audited:** 2026-12-07 against branch `feature/portal-update` at commit `a60fd31` (Astro 7.4.5, `@astrojs/cloudflare` 14.4.4). Board-spec sections (1–2) describe the official exam; later sections describe what the repository actually implements.

---

## 1. Exam Blueprint & Board Specification

* **Governing Body:** Maharashtra State Board of Secondary and Higher Secondary Education (MSBSHSE), Pune.
* **Class:** Standard XII (HSC).
* **Subject Codes:**
  * **Science Stream:** Subject Code 97
  * **Commerce Stream:** Subject Code 99
  * **Arts Stream:** Subject Code 98 (shares theoretical modules with Science/Commerce)
* **Exam Timing:** 2 Hours 30 Minutes (150 minutes, countdown clock `02:30:00`).
* **Total Marks:** **80 Marks** Online Computerized Exam + **20 Marks** College Practical Exam = **100 Marks Total**.

### 80-Mark Computerized Paper Pattern (Q1 to Q8)
* **Section A (Objective — Auto-Graded by Exam Engine, 50 Marks):**
  * `Q. 1` — Fill in the Blanks (10 Questions × 1 Mark = 10M)
  * `Q. 2` — State True or False (10 Questions × 1 Mark = 10M)
  * `Q. 3` — Multiple Choice (Single Correct) (10 Questions × 1 Mark = 10M)
  * `Q. 4` — Multiple Choice (Two Correct) (5 Questions × 2 Marks = 10M)
  * `Q. 5` — Multiple Choice (Three Correct) (2 Questions × 3 Marks = 6M)
  * `Q. 6` — Match the Following (4 Pairs × 1 Mark = 4M)
* **Section B (Subjective & Practical Programming — 30 Marks):**
  * `Q. 7` — Answer in Brief / Short Notes (Attempt 5 out of 8 Questions × 2 Marks = 10M)
  * `Q. 8` — Programming / Practical Slips (Attempt 2 out of 4 Slips × 10 Marks = 20M)

> **Engine note:** the simulator supplies Q1–Q6 exactly as above and auto-grades only those sections (50 marks). Q7 and Q8 are written practice and are not auto-graded. The assembler currently ships 5 fixed Q7 prompts and 2 fixed Q8 slips, not the 8/4 pools implied by "5 of 8" and "2 of 4"; see §5.

---

## 2. Practical Examination Blueprint 2027 (20 Marks Total)

Internal lab examination conducted at Junior College centers across Maharashtra. Implemented on `/practicals`.

| Component | Marks | Evaluation Criteria |
| :--- | :---: | :--- |
| **Handwritten Steps & Code** | 5 Marks | Written on the official board practical answer sheet during the lab exam session. |
| **Computer Typing & Syntax** | 5 Marks | Accurate error-free entry of code/queries into the system text editor or RDBMS engine. |
| **Execution & Output Verification** | 3 Marks | Successfully rendering output in browser/terminal and verified by internal/external examiners. |
| **Printout Submission** | 2 Marks | Output hardcopy with Candidate Board Seat Number embedded in the header/body. |
| **Certified Journal / Handbook** | 5 Marks | Fully completed, hand-signed journal book with certified teacher/principal stamps. |
| **Total Practical Score** | **20 Marks** | Internal evaluation uploaded to MSBSHSE board portal. |

---

## 3. Syllabus Mapping & Cross-Stream Logic

| Module Name | Science Stream (Code 97) | Commerce Stream (Code 99) | Notes |
| :--- | :--- | :--- | :--- |
| **Advanced Web Designing** | Chapter 1 | Chapter 1 | Shared module: HTML5 forms, CSS3 Flexbox, Audio/Video, client-side `<map>`/`<area>`. |
| **Digital Marketing & SEO** | Chapter 2 | Chapter 2 | Science bank is SEO-focused; Commerce bank is Digital Marketing-focused. |
| **Advanced JavaScript** | Chapter 3 | — | JavaScript data exists (`tps-ch3-javascript.json`) but is **not wired into the shared exam/weightage assembler**; only `/mcqs/advanced-javascript` uses it. |
| **Emerging Technologies** | Chapter 4 | Chapter 4 | Shared module: Cloud models (IaaS/PaaS/SaaS), IoT, AI, 5G. |
| **Server-Side Scripting (PHP)** | Chapter 5 | — | Science exclusive. |
| **Database Concepts (RDBMS)** | — | Chapter 5 | Commerce exclusive (LibreOffice Base). |
| **Accounting & GST** | — | Chapter 3 | **Commerce-only chapter implemented in the bank** (`tps-comm-ch3-accounting-gst.json`); the syllabus table above historically listed Advanced JavaScript for Commerce, which the code does not do. |
| **E-Commerce & E-Governance** | Chapter 6 | Chapter 6 | Shared module: B2B/B2C/C2C, EDI, SSL/SET, G2C. |

### Actual Question-Bank Wiring (`src/data/questions/index.js`)
* **Science sources:** Ch1 web, Ch2 SEO, Ch4 emerging tech, Ch5 PHP, Ch6 e-commerce. Ch3 JavaScript is omitted.
* **Commerce sources:** Ch1 web, Ch2 digital marketing, Ch3 accounting/GST, Ch5 LibreOffice Base, Ch6 e-commerce. Ch3 JavaScript is omitted.
* **Match questions:** Science draws only from `tps-ch4-emerging-tech.json`; Commerce draws only from `tps-comm-ch5-libreoffice-base.json`.
* **Record counts (audited):** 248 (Ch1) + 69 (Sci Ch2) + 84 (Ch3 JS, unused by assembler) + 111 (Ch4) + 60 (Sci Ch5) + 185 (Ch6) + 66 (Comm Ch2) + 96 (Comm Ch3) + 48 (Comm Ch5) = **967 records**. `src/data/questions.json` is a separate placeholder bank and is not used by the simulator.

---

## 4. Complete Directory Hierarchy

```text
your-project-root/
├── IT PORTAL.MD                                 # This document
├── package.json / package-lock.json
├── astro.config.mjs                             # output:'server' + Cloudflare adapter + Tailwind v4
├── wrangler.toml                                # Worker name hsc-it-portal, ASSETS binding, observability
├── .env.example                                 # GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET
├── Deply-portal.bat / Setup-ITPortal.ps1 / dev.ps1
├── docs/
│   └── student-authentication.md                # OAuth + guest-profile + attempt-limit notes
├── public/
│   └── robots.txt
├── .github/workflows/deploy.yaml                # Legacy GitHub Pages workflow (see §5)
└── src/
    ├── env.d.ts                                 # App.SessionData (portalProfile, googleOAuthFlow)
    ├── QuizRunner.astro                         # Generic quiz component (currently not imported)
    ├── short-notes.json                         # Data for /short-notes
    ├── styles/global.css                        # Tailwind v4 import, dark-mode variant, base styles
    ├── layouts/
    │   ├── PortalLayout.astro                   # SEO head, nav, vertical stream switcher, footer
    │   └── ExamLayout.astro
    ├── components/
    │   ├── PortalNavigation.astro               # Header + nav + session elapsed-time clock
    │   ├── PortalAuthModal.astro                # Google/guest profile dialog (currently unreferenced)
    │   ├── StudentLogin.astro                   # Simulator seat-number login
    │   ├── SopCard.astro
    │   └── utils/pdfGenerator.js                # pdfmake helper (currently unused)
    ├── lib/
    │   ├── auth/
    │   │   ├── http.ts                          # JSON/origin/return-path helpers
    │   │   ├── profile.ts                       # PortalProfile + GoogleOAuthFlow types
    │   │   └── runtime-env.dev.ts               # Local env shim (currently unused)
    │   └── exam/sessionManager.js               # localStorage session, tab lock, tab-switch counter
    ├── types/
    │   └── exam-session.ts
    ├── data/
    │   ├── types.ts
    │   ├── questions.json                       # Placeholder bank (not used by simulator)
    │   ├── questions/
    │   │   ├── index.js                         # Seeded assembler: getExamData(stream, sessionId)
    │   │   ├── tps-ch1-web-designing.json
    │   │   ├── tps-ch2-seo.json
    │   │   ├── tps-ch3-javascript.json          # Only used by /mcqs/advanced-javascript
    │   │   ├── tps-ch4-emerging-tech.json
    │   │   ├── tps-ch5-php.json
    │   │   ├── tps-ch6-ecommerce.json
    │   │   ├── tps-comm-ch2-digital-marketing.json
    │   │   ├── tps-comm-ch3-accounting-gst.json
    │   │   └── tps-comm-ch5-libreoffice-base.json
    │   └── notes/
    │       ├── ch1-web-designing-notes.json
    │       ├── ch2-seo-notes.json
    │       ├── ch3-javascript-notes.json
    │       ├── ch4-emerging-tech-notes.json
    │       ├── ch5-php-notes.json               # Science (97)
    │       ├── ch5-rdbms-notes.json             # Commerce (99)
    │       ├── ch6-ecommerce-notes.json
    │       └── web-designing.astro              # Misfiled notes page (should live under pages/notes/)
    └── pages/
        ├── index.astro                          # Home, syllabus, paper pattern, PDF generator
        ├── 404.astro
        ├── contact.astro
        ├── downloads.astro                      # Balbharati PDF + study-resource hub
        ├── premium.astro                        # Web3Forms enrollment page (placeholder key)
        ├── short-notes.astro                    # Standalone Q7 notes from src/short-notes.json
        ├── q8-vault.astro                       # Six Q8 programming slips with solutions
        ├── simulator.astro                      # 80-mark mock exam client
        ├── practice.astro                       # Redirects to /mcqs
        ├── mock-exam.astro                      # Redirects to /simulator
        ├── exam/
        │   ├── login.astro                      # Seat-number / stream login
        │   └── instructions.astro               # Begin-exam confirmation
        ├── practicals/
        │   ├── index.astro                      # 20-mark blueprint + SOP hub
        │   ├── group-a.astro                    # Six shared HTML5/CSS SOPs
        │   ├── class-12-science.astro
        │   └── class-12-commerce.astro
        ├── mcqs/
        │   ├── index.astro                      # Chapter directory
        │   ├── [slug].astro                     # Weightage practice (footer links)
        │   ├── web-designing.astro
        │   ├── digital-marketing-seo.astro
        │   ├── advanced-javascript.astro        # Uses tps-ch3-javascript.json directly
        │   ├── emerging-technologies.astro
        │   ├── server-side-scripting-php.astro
        │   ├── database-concepts-rdbms.astro
        │   └── ecommerce-egovernance.astro
        ├── notes/
        │   ├── index.astro                      # Q7 short-notes hub
        │   ├── advanced-javascript.astro
        │   ├── database-concepts-rdbms.astro
        │   ├── digital-marketing-seo.astro
        │   ├── ecommerce-egovernance.astro
        │   ├── emerging-technologies.astro
        │   └── server-side-scripting-php.astro  # No web-designing.astro — link is broken
        └── api/
            ├── auth/
            │   ├── google/start.ts
            │   ├── google/callback.ts
            │   ├── register.ts
            │   ├── profile.ts
            │   └── logout.ts
            └── exam/
                ├── start.ts                     # GET + POST, strips answer keys
                ├── submit.ts                    # Server-side grading of Q1–Q6
                └── answer-key.ts                # PDF answer-key data
```

---

## 5. Current Implementation & Audit Findings

### Stack and build
* **Astro 7.4.5** with `output: 'server'` and `@astrojs/cloudflare` 14.4.4. Tailwind CSS v4 is loaded through `@tailwindcss/vite` in `astro.config.mjs`; global styles live in `src/styles/global.css`.
* `npm run dev` runs `astro dev` on `http://localhost:4321`. The adapter is always active, so the earlier claim of a "static dev output without the Cloudflare adapter" no longer matches the config.
* `npm run build` produces the Cloudflare server build. Deployment target is the Worker `https://hsc-it-portal.imranshaikh.workers.dev`; Cloudflare Workers Builds deploys with `wrangler deploy` via the adapter-generated `dist/server/wrangler.json`. `.wrangler/deploy/config.json` must use POSIX relative paths for Linux CI. The latest pushed build failed; see “Deployment status” in §6.
* `wrangler.toml` pins the `SESSION` binding to KV namespace `061502be03b74a0aad895b1ed9a36f4e`; the adapter still auto-adds the `IMAGES` binding. Confirm the namespace exists and is bound to the live Worker in the Cloudflare dashboard before relying on session persistence across requests.
* `pdfmake` is a dependency and `src/components/utils/pdfGenerator.js` imports it, but that helper is unused. The homepage loads pdfmake 0.2.7 from a CDN instead.

### Navigation and URL map
* `src/layouts/PortalLayout.astro` renders the SEO head, `PortalNavigation`, the desktop edge-docked Science/Commerce stream switcher (`localStorage` key `selected_stream`), and the footer.
* `PortalNavigation` shows brand, a desktop session elapsed-time clock, and the link row: **Home** (desktop), **All MCQs** `/mcqs`, **Short Notes** `/notes`, **Q8 Coding** `/q8-vault`, **Paper Pattern** `/#pattern` (desktop), **Practicals** `/practicals`, **Contact us** `/contact`, **Exam Demo** `/simulator`.
* Redirects: `/practice` → `/mcqs`, `/mock-exam` → `/simulator`.
* **Auth UI is currently unmounted:** `PortalNavigation.astro` has the student-profile button, `PortalAuthModal` mount, and `/api/auth/profile` greeting fetch removed. The modal and auth APIs still exist but are no longer mounted anywhere.

### Authentication and profiles
* `src/pages/api/auth/*` implements Google OAuth (authorization code + PKCE, random state stored in the server session with a 10-minute TTL, verified Google `userinfo`, `email_verified` required) and a guest "student profile" that is explicitly **not** identity-verified.
* `PortalAuthModal.astro` implements the sign-in UI, guest registration form, sign-out, and the "one completed attempt requires Google" client-side gate (`localStorage` key `hsc_portal_completed_assessment_attempts`). Because the modal is currently unmounted, that gate is inactive in the current build.
* `docs/student-authentication.md` documents the intended flow and Google Cloud configuration. It still claims production sessions use Cloudflare KV; treat that as an intention to verify, not a confirmed binding in this checkout.

### Exam simulator
* `src/pages/simulator.astro` uses the seeded assembler in `src/data/questions/index.js`. A paper is reproducible from `(stream, sessionId)` at both `POST /api/exam/start` and `POST /api/exam/submit`.
* `/api/exam/start` strips `ans` and `server_only` before returning questions. `/api/exam/submit` rejects unknown question IDs but tolerates partial/malformed answers for known questions (graded as wrong or ignored), so a bad multi-select cannot block the result modal. It grades only Q1–Q6; Q4 answers 2 marks, Q5 answers 3 marks, everything else 1 mark. Score is computed only from answered questions. The simulator caps Q4 at 2 and Q5 at 3 selections.
* `src/lib/exam/sessionManager.js` stores the simulator session in `localStorage` (`hsc_it_session`), uses a `sessionStorage` tab binding plus a `localStorage` cross-tab lease, and counts tab focus loss. This is crash recovery and practice-only anti-tamper, not secure proctoring.
* Exam flow: `/exam/login` (name, 4–12 character alphanumeric seat number, stream) → `/exam/instructions` (150 minutes, 80 marks) → `/simulator`. The end-exam dialog uses demo invigilator password `1234`.
* Q7/Q8 text is rendered but never submitted for grading; the result modal scores only the objective sections.

### Router and content
* `/mcqs/[slug].astro` is prerendered and generates seven weightage slugs used by the footer: `fill-in-the-blanks`, `true-false`, `one-correct`, `two-correct`, `three-correct`, `short-notes`, `match-pairs`.
* Chapter MCQ pages each import a specific JSON bank. `/mcqs/advanced-javascript` is the only page that reads `tps-ch3-javascript.json`.
* `/notes` hub links to chapter notes pages that each import `src/data/notes/*.json`. `/short-notes` is a separate page backed by `src/short-notes.json`.
* `/practicals/index.astro` implements the 20-mark split (15 lab + 5 journal), Group A SOP cards, and Science Group B cards. `/practicals/group-a.astro` contains six shared HTML5/CSS SOPs; `/q8-vault.astro` contains six Q8 slips.

### Known gaps and inconsistencies
1. **Mounted auth UI missing.** `PortalAuthModal` is not imported by any layout/page after the nav change. Google/guest UI and the post-attempt Google gate are unreachable even though the APIs work.
2. **Broken notes link.** `/notes` links Chapter 1 to `/notes/web-designing`, but no such page exists. The file was saved as `src/data/notes/web-designing.astro` instead of `src/pages/notes/web-designing.astro`.
3. **Weightage slug mismatches.** `mcqs/[slug].astro` maps `fill-in-the-blanks` to `targetType: "fill_blank"` while the JSON uses `"fill_in_the_blanks"`, and maps `short-notes` to `"notes"` while notes data is not in the question bank. Both hit the zero-result fallback, which shows the first 10 Ch1 questions with the first option marked correct.
4. **Chapter 3 JavaScript is unwired.** `tps-ch3-javascript.json` (84 records) is absent from both the exam assembler and `[slug].astro` source list. The simulator and weightage pages never use it.
5. **Commerce Chapter 3 mismatch.** The bank uses Accounting & GST for Commerce Ch3 while the homepage/syllabus copy still presents Advanced JavaScript as the shared Ch3 module.
6. **Q7/Q8 presentation conflicts.** The board-pattern table says Q7 = 5 of 8 × 2 = 10M, but the homepage callout says "Q7 SECTION (8 MARKS) • Answer 2 of 4 (4 Marks Each)" and `/short-notes` says "Q7 (8 Marks Total)". The assembler provides 5 Q7 prompts and 2 Q8 slips.
7. **Stale GitHub Pages workflow.** `.github/workflows/deploy.yaml` still deploys to GitHub Pages on `main`, but the app uses `output: 'server'` with the Cloudflare adapter and server APIs. Cloudflare is the real target.
8. **SEO placeholders.** `astro.config.mjs` has no `site`, so `PortalLayout` canonical URLs fall back to `https://yourdomain.in`. `public/robots.txt` points its sitemap at `https://yourdomain.com/sitemap.xml`.
9. **Unused assets.** `src/QuizRunner.astro`, `src/components/utils/pdfGenerator.js`, and `src/lib/auth/runtime-env.dev.ts` are not imported anywhere. `src/pages/premium.astro` still contains `YOUR_WEB3FORMS_ACCESS_KEY_HERE`.
10. **Tracked local Wrangler state.** `.astro/dev.json` and `.wrangler/**` (including Miniflare SQLite state) are tracked and change whenever dev/build runs; they are not source changes. The adapter redirect in `.wrangler/deploy/config.json` must keep POSIX separators for Linux CI.

### Deferred task: bare-bones student sign-in log (no email notifications)
When asked to implement this later, keep it simple and do not add an admin dashboard:

1. Create a Cloudflare D1 database and bind it to the `hsc-it-portal` Worker; add a SQL migration for a minimal student sign-in table.
2. On successful Google sign-in, record the verified Google subject, name, email, and timestamp. On guest registration, record submitted name, school/college, city, optional email, and timestamp; clearly treat these as user-entered and unverified details.
3. Do not collect or store request IP addresses, location, or OAuth tokens. Never expose student rows through a public API or frontend route.
4. Update the privacy notice to disclose stored fields, purpose, and retention. Verify locally with a D1 test binding before deploying.

---

## 6. Project Handoff & Development Notes

Use this section as a concise starting point for future maintenance; confirm current files and `git status` before editing because this is a shared checkout with user-owned staged and unstaged work.

### Local workflow
- `npm run dev` starts the local server (normally `http://localhost:4321`). API routes that need runtime behavior must keep `export const prerender = false`.
- `npm run build` runs the Cloudflare server build. Check the build output and smoke-test `/`, `/mcqs`, `/notes`, `/practicals`, `/q8-vault`, `/simulator`, and the `/api/exam/*` routes after changing shared layout or APIs.
- Local OAuth settings belong in ignored `.env.local` (see `.env.example`); production values belong in Wrangler secrets. Never put client secrets in source, frontend variables, chat, or committed files.

### Authentication configuration
- Google sign-in uses authorization code + PKCE, one-time state in the server session, verified Google userinfo, and does not persist access tokens or ask for Google passwords.
- "Continue without Google" creates a session-only, unverified student profile. It is not password authentication and must not grant protected access by itself.
- For Google OAuth, register `https://hsc-it-portal.imranshaikh.workers.dev/api/auth/google/callback` as an Authorized redirect URI and set the secrets on the `hsc-it-portal` Worker:
  `npx wrangler secret put GOOGLE_CLIENT_ID --name hsc-it-portal`
  `npx wrangler secret put GOOGLE_CLIENT_SECRET --name hsc-it-portal`
- Keep the portal and login on the Worker origin; GitHub Pages cannot run the server APIs or share its session cookies. The `.github/workflows/deploy.yaml` Pages workflow is stale for this architecture.

### Exam engine
- `src/pages/simulator.astro` uses the bank assembler in `src/data/questions/index.js`; do not substitute `src/data/questions.json`, which is a separate placeholder bank.
- The paper must be reproducible from the same `sessionId` at both `POST /api/exam/start` and `POST /api/exam/submit`, so server-side grading matches the displayed paper. The start response must not disclose answer keys; numeric MCQ answer indexes and T/F values are normalized before paper option shuffling.
- Keep the browser session-recovery flow and simulator seat-number login distinct from the Google/guest student identity system. Browser storage anti-tamper protections are practice-only, not secure proctoring.
- Q1–Q6 are auto-graded; Q7–Q8 remain written practice. If the board pattern must show 5-of-8 and 2-of-4, expand the Q7/Q8 pools in `index.js` and align the homepage/`/short-notes` copy.

### Recent changes
- The exam result modal was fixed: `/api/exam/submit` rejects unknown question IDs but tolerates partial/malformed answers for known questions, so a bad Q4/Q5 selection cannot abort the submission. The simulator caps Q4 at 2 and Q5 at 3 selections and wraps session completion in a `try/catch`, so the result modal still appears.
- The portal auth UI is unmounted: `PortalNavigation.astro` no longer renders the student-profile button, `PortalAuthModal`, or the profile greeting. The modal and auth APIs remain in the code but are unreachable.
- `src/pages/old.astro` was deleted.
- `.wrangler/deploy/config.json` was normalized to POSIX paths so Linux CI can resolve the adapter-generated Worker config.
- `wrangler.toml` now pins the `SESSION` KV binding to namespace `061502be03b74a0aad895b1ed9a36f4e`, so the adapter no longer generates an identifierless KV binding during deploy.
- Weightage practice pages shuffle question order on load. Quiz and objective mock-exam results count only answered questions/marks, show a personalized score message, and provide a share/copy-link action.
- A completed assessment increments a per-assessment counter in browser `localStorage`; later attempts are intended to require Google sign-in. This is a UX-only restriction, not tamper-proof, and is currently inert while `PortalAuthModal` is unmounted.
- `practicals/group-a.astro` was added with six shared HTML5/CSS SOPs and per-SOP anchor links from the practicals hub.
- The header was simplified; a mobile bottom dock and promotional overlay are no longer present. Check with the user before restoring removed navigation elements.

### Deployment status (2026-12-07)
- Commits `e15ac41` (exam result fix) and `a60fd31` (auth UI removal + deploy config) are pushed to `origin/feature/portal-update` (`6fec66b..a60fd31`).
- Local `npm run build` and `wrangler deploy --dry-run` pass.
- The Cloudflare Workers Builds check for `a60fd31` failed (build `0f59bffc-55c9-42b8-97aa-3048f151a369`). Logs are available only in the Cloudflare dashboard or through an authenticated API token.
- The live Worker `https://hsc-it-portal.imranshaikh.workers.dev` still serves the previous manual deployment; the new commits are not live yet.
- Previous deploys used `Deply-portal.bat`: it runs `git add -A`, commits, and pushes the current branch, after which Cloudflare Workers Builds auto-deploys. It does not pin a production branch and stages tracked local-state files (`.astro/dev.json`, `.wrangler/state/**`), so prefer explicit staging for source-only commits.
- Next step: inspect the Cloudflare build log to determine whether the failure is in the build or deploy step before changing config further.

### Safe editing in this checkout
- The active branch is `feature/portal-update` (not `main`) in the current Linux workspace. The last pushed commit is `a60fd31` (2026-12-07). The historical notes referenced `E:\Videos\web\IT PORTAL` on `main`; confirm the actual path and branch before publishing.
- There may be unrelated staged/unstaged source, content, and Wrangler local-state changes. Inspect `git status --short` and targeted diffs before editing.
- Preserve existing user changes; do not reset, broadly stage, commit, push, or deploy unless the user explicitly asks. Stage/commit only the intended paths when specifically requested.
