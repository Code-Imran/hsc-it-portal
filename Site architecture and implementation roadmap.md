# IT PORTAL — System Architecture & Implementation Roadmap

## 1. Project Overview & Target
- **Product:** Online learning, question bank, and 80-mark mock exam simulator for Maharashtra State Board Class 12 Science (Information Technology).
- **Core Value:** Exact board pattern replication, verified solutions, past board exam year tags, anti-scraping security, instant UPI/GPay monetization.
- **Keyword / Context Key:** `IT PORTAL`

---

## 2. Technology Stack & Infrastructure
- **Framework:** Astro (SSR Mode with `@astrojs/cloudflare` adapter).
- **Hosting / Deployment:** Cloudflare Worker `hsc-it-portal` at `https://hsc-it-portal.imranshaikh.workers.dev`, built from GitHub by Cloudflare Workers Builds. Active branch: `feature/portal-update`. The old GitHub Pages workflow (`.github/workflows/deploy.yaml`) is stale and is not the deployment target.
- **Database / Storage (current vs planned):**
  - **Cloudflare KV:** `wrangler.toml` pins the `SESSION` binding to KV namespace `061502be03b74a0aad895b1ed9a36f4e`; the adapter auto-adds the `IMAGES` binding. Confirm the namespace still exists in the Cloudflare dashboard before relying on session persistence.
  - **Cloudflare D1 (planned):** User profiles, subscription status, test attempts, and question-bank records are still a roadmap item. The current app keeps exam-session progress in browser `localStorage` and grades statelessly on the Worker.
- **Edge Security:** Cloudflare WAF, Rate Limiting, Bot Fight Mode.
- **Payments:** Razorpay / Cashfree UPI Intent (GPay, PhonePe, Paytm) validated via HMAC-SHA256 serverless webhooks.
- **UI Architecture:** Astro Islands (`client:load` / `client:idle`) using Preact/React/Vanilla JS for the exam runner and palette.

---

## 3. Strict Security & Anti-Scraping Contract
1. **Never Expose Answers to Client:**
   - Raw JSON containing answers, explanations, and marking keys MUST NEVER be sent to the browser.
   - Endpoint `/api/exam/start` strips all `server_only` properties before delivering question payloads.
   - Endpoint `/api/exam/submit` receives the submitted answers keyed by question ID and grades on the Cloudflare Worker. Unknown question IDs are rejected; partial/malformed answers to known questions are ignored and graded as wrong, so one bad selection cannot block the result modal.
2. **UI Defenses:**
   - Disable text selection (`user-select: none`).
   - Intercept copy (`Ctrl+C`), inspect (`Ctrl+U`, `F12`), and context menu during exam sessions.
   - Render student ID / phone watermark across the exam canvas.
3. **Session Integrity (current implementation):**
   - The 150-minute countdown and exam progress are client-side (`localStorage` plus a `sessionStorage` tab lease) for practice and crash recovery; this is **not** tamper-proof proctoring.
   - Server-enforced timers and attempt records in Cloudflare KV/D1 remain planned, not implemented.

---

## 4. Question Bank Schema Specification
Every question across all 6 chapters strictly adheres to this standard:

```json
{
  "id": "IT-C01-MCQ1-001",
  "chapter_id": 1,
  "exam_section": "Q3",
  "type": "MCQ_correct1",
  "marks": 1,
  "difficulty": "medium",
  "question": "______ element used to create a linking image.",
  "options": ["<img>", "<td>", "<map>", "<usemap>"],
  "server_only": {
    "answer": 2,
    "explanation": "The <map> tag defines a client-side image map.",
    "source_reference": "Balbharati Ex Q3.1, Page 24",
    "board_exam_appeared": true,
    "board_exam_years": ["March 2022"]
  }
}
```

---

## 5. Current Implementation Status (2026-12-07)

- **Exam result modal (fixed):** `/api/exam/submit` rejects unknown question IDs but tolerates partial/malformed answers for known questions, so a bad Q4/Q5 selection cannot abort the whole submission. `src/pages/simulator.astro` caps Q4 at 2 and Q5 at 3 selections and wraps session completion in a `try/catch`, so the result modal still appears if session bookkeeping fails.
- **Auth UI (unmounted):** `PortalNavigation.astro` no longer renders the student-profile button, `PortalAuthModal`, or the profile greeting. The modal and auth APIs still exist but are unreachable from the current UI.
- **Homepage cleanup:** `src/pages/old.astro` was deleted.
- **Deployment config:** `.wrangler/deploy/config.json` now uses POSIX relative paths (`../../dist/server/wrangler.json`) so Linux CI can resolve the adapter-generated Worker config. `wrangler.toml` also pins the `SESSION` KV binding to namespace `061502be03b74a0aad895b1ed9a36f4e`, preventing the adapter from generating an identifierless binding during deploy.
- **Verification:** `npm run build` and `wrangler deploy --dry-run` pass locally. The result-modal fix was verified in headless Firefox (science and commerce) and confirmed by the user.
- **Git/deploy:** commits `e15ac41` and `a60fd31` were pushed to `origin/feature/portal-update`. The Cloudflare Workers Builds check for `a60fd31` failed (build `0f59bffc-55c9-42b8-97aa-3048f151a369`); the live Worker still serves the previous manual deployment. Build logs require Cloudflare dashboard access or an authenticated API token. The legacy `Deply-portal.bat` helper pushes the current branch via `git add -A` and relies on Cloudflare auto-deploy; it does not pin a production branch.