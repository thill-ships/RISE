# RISE App: Build Spec

Handoff for building the RISE companion app in a GitHub repo. The working mockup is `rise-app-mockup.html` (one self-contained file). Treat it as the source of truth for layout, copy, and interaction. This doc explains what it does, what's mocked, and what a real build needs.

**Owner:** Tyler Hill (Health Sciences Strategy), for Jason Knavel (RISE chair)
**Status:** Clickable mockup, Dec 2, 2026. All data is local to one browser. Hurdle 1 rebuilt around SCOPE and READY from Strategy's "Clearing hurdle 1" proposal.

---

## 1. What RISE is

RISE (Review of Investments and Strategic Expenditures) is University of Utah Health's single front door for new strategic investments in clinical care, research and education. It takes ideas that are **big enough to matter** and **ready enough to study**, develops them through three hurdles, and brings the strongest to SLT (recommends) and EMC (decides).

The app has two audiences:
- **Requesters** (chairs, deans, Care Lines, operations leaders): learn what RISE is and submit a proposal.
- **The RISE team**: track proposals and evaluate submissions.

---

## 2. Files in this handoff

| File | What it is |
|---|---|
| `rise-app-mockup.html` | The full working mockup. Open it in a browser. All CSS, JS, sample data, the logo and the hurdle image are inline. |
| `assets/uofu-health-logo.svg` | U of U Health logo, taken from healthcare.utah.edu. Confirm usage with Marketing and Communications before any external use. |
| `assets/rise-hurdles-track.jpg` | The hurdle illustration (runner, Hurdles 1 to 3, Full study, EMC) cropped from Jason's RISE deck, slide 4. 1504×232. |
| `RISE-app-build-spec.md` | This file. |

---

## 3. App structure (5 tabs)

Hash-routed single page: `#about`, `#flow`, `#hurdles`, `#submit`, `#evaluate`.

### 3.1 What is RISE? (`#about`) — requester-facing
- Hero: full name as H1 (no summary paragraph), two buttons ("Submit a proposal", "See how review works"). Warm cream band with pale mountain-ridge background.
- FAQ accordion with "Expand all", in two groups:
  - **About RISE:** What proposals does RISE review? (shows the RISE matrix + mission chips) · Who is on RISE? (team avatars by tier) · Who is responsible for RISE's outcomes? (numbered ownership list) · How are RISE proposals reviewed? (3 hurdle icons + six criteria) · Why is RISE necessary? (big figures: 9 yrs, 4 sites, Many → 1)
  - **For requesters:** Does my request need to go through RISE? (two bars + owner) · How does RISE decide if an idea is big enough? (SCOPE table: dimension / candidate hurdle / why) · What if my idea isn’t ready yet? (the five READY domains) · What do I need to submit? · How long until I hear back? · Who helps me build the case? · What if my request can't wait for the annual cycle? · What happens if my proposal isn't pursued? · How does RISE work with the Capital and Position Review Committees? · Will I see my proposal's score? (**lorem ipsum, answer pending**) · Is my proposal kept confidential? (**lorem ipsum, answer pending**)

### 3.2 How does the flow work? (`#flow`)
- The hurdle track image, full width (scrolls sideways on phones instead of shrinking).
- Five always-visible stage cards: Hurdle 1, Hurdle 2, Full study, Hurdle 3, EMC. Each shows a header, the stage question, one sentence and its timing.
- "Details" opens a panel: Comes in / Decides / If no. On mobile the panel opens directly under the tapped card. Full study lists the analysis areas; EMC lists what leaders receive.
- One-line note on the off-cycle path (Decision D6).

### 3.3 Hurdles and proposals (`#hurdles`) — RISE pipeline
- KPI counts: in progress, queued, decided.
- Lane board: one row per proposal across six stages (Intake, Hurdle 1, Hurdle 2, Full study, Hurdle 3, EMC decision). Hurdles are drawn as track hurdles (posts, red/white striped crossbar). Cleared hurdles are full color; upcoming ones are faded. A marker shows the current stage.
- Click a row to open its detail (what it is, where it stands, next step) inline below it.
- "Preview with sample requests" toggle adds 4 fictional proposals.
- "What it takes to clear each hurdle": 3 cards, each with a "To clear it" sentence and an expandable checklist. Hurdle 1 links to the evaluation tab.
- Six scoring criteria tiles (weights TBD).

**Real pipeline data (from the "current radar" slide, Dec 2026):** Hurdle 1 review: PACE clinic, Redwood / pop-health consolidation, New downtown building / space use, PSN hub · Hurdle 2: Bridge Clinic (sent back for remediation) · Full study: Hepatology APCs (review fit now; first pass scores SCOPE 1 of 5).

### 3.4 Submit a proposal (`#submit`) — requester-facing
Five-step form with a progress bar. Requesters **never see thresholds, scores or zones**. They answer questions and explain how they know.

1. **Owner** (READY: Responsibility): name*, email*, title, project owner (blank = submitter), executive sponsor*
2. **The idea:** organization* (dropdown), department, idea name*, mission* (multi-select), problem and who it serves*, timing
3. **SCOPE:** the five dimensions (see §4.1). Capital and People are number fields; Strategic, Organizational and Eminence are option cards. Capital also asks whether it fits an existing leader's budget or signing authority (used only to route small ideas). Each has an optional "How do you know?" box.
4. **READY:** Responsibility (read back from step 1), Evidence, Assets, Delivery (text), Yield (operating cost per year, revenue or margin per year, other outcomes). Blank answers get a neutral "Still blank" note. Optional endorsement and file attachments.
5. **Review and submit:** answer summary with Edit links, "Still blank" callout, confirmation checkbox

On submit the record is saved and the user sees a confirmation (5 business days to hear back). Drafts autosave.

### 3.5 Submission evaluation (`#evaluate`) — RISE team only (Hurdle 1)
Page title: **Project Submission Evaluation**.
- **Inbox:** every submission with title, submitter, org, date, its SCOPE score (a range when answers are missing) and READY count, its computed "Self-placed" zone, and status.
- Selecting one opens the **worksheet**, prefilled from the submission:
  - **SCOPE: big enough?** five cards, each Met / Close / Not met / Unknown, prefilled from the requester's answers, with the candidate hurdle and rationale shown. Live score in the header.
  - **READY: ready enough?** five cards, Met / Not met / Unclear. The requester's answer comes in as evidence for the reviewer to confirm; blank answers come in as "Not met: not provided in the submission."
  - **Fit:** Not already under way, Belongs with RISE
  - Meta fields include "Fits an existing budget?", which decides budget vs. operations when a small idea is redirected
- **Sticky side panel:** recommendation, SCOPE and READY scores, small matrix with a dot, progress bar, answer due date (submitted + 5 business days), and a copyable decision note.
- "Full submission" expander shows every original answer.
- "Evaluate a pitch that came in another way" opens a blank worksheet.

---

## 4. Scoring logic

All thresholds are Strategy's candidate hurdles, **not final**. They live in `CFG`, `SC` and `RD` at the top of the script.

### 4.1 SCOPE: five dimensions, needs 3 of 5

| Dimension | What it measures | Candidate hurdle | Rationale |
|---|---|---|---|
| **S**trategic | Strategic priorities or market position | Advances 3+ strategy pillars | Advance system priorities and competitive advantage |
| **C**apital | Initial financial investment | > $3M | Average approved new budget initiative in 2025 was $2.5M |
| **O**rganizational | Service or care lines involved | > 1.5 service / care lines | Extends beyond a single department's operating or budget scope |
| **P**eople | Patients or lives affected (per year) | > 2,000 people | System needs to add ~24,000 committed patients annually |
| **E**minence | Reputation and societal contribution | Compelling regional or national impact | National recognition, scientific distinction or community benefit |

- Each dimension is **Met (1)**, **Close (½)**, **Not met (0)** or **Unknown**. SCOPE clears at **3 points**.
- Auto-scoring from the form: Strategic met at "Three or more"; Organizational met at "Two or more", close at "One, with real support from a second" (the 1.5 case); Eminence met at "Regional or national"; Capital and People met above the threshold, close at 75%+ of it (`CFG.closeAt`).
- With unknowns, the score shows as a range (e.g. 2–4), as in the deck.

### 4.2 READY: five domains, needs 5 of 5
| Domain | Candidate hurdle |
|---|---|
| **R**esponsibility | Identified project owner and executive sponsor |
| **E**vidence | Preliminary evidence of unmet need or opportunity |
| **A**ssets | Identified location and preliminary infrastructure requirements |
| **D**elivery | Defined service model and preliminary staffing requirements |
| **Y**ield | Preliminary estimates of costs, benefits and outcomes |

A preliminary answer, not a full business plan. At intake a domain counts if the field is filled; Yield needs a cost figure (capital or operating) and a benefit (revenue/margin or outcomes).

### 4.3 Matrix zones (x = SCOPE, y = READY)
```
zoneOf(pts, ready, fitsBudget) =
  ready < 5        → 'nr'   Needs development (returned with guidance)
  pts >= 3         → 'rise' RISE
  fitsBudget = Yes → 'bud'  Budget decisions
  else             → 'ops'  Operations
```
SLT / EMC (top of the RISE column) is reached only after study, never at intake.

### 4.4 Hurdle 1 recommendation (in order)
1. Belongs with RISE = Not met → **Route to Capital or Position Review**
2. All SCOPE answered and even the best case is under 3 → **Redirect to the leader's budget** or **operations** (by the budget answer)
3. Any READY domain Not met → **Return for further development** (lists the gaps)
4. Not already under way = Not met → **Return: overlaps existing work**
5. Any Unclear / Unknown (SCOPE unknowns ignored once SCOPE already clears) → **Ask for more information**
6. SCOPE ≥ 3, READY 5 of 5, fit met → **Study it: clears Hurdle 1**. If any answered item lacks evidence, **Add evidence to finish** instead.
7. Otherwise → **Keep going**

Every answered item requires evidence; the UI flags missing evidence.

---

## 5. Data model (as mocked)

Stored in `localStorage`, which is the main thing a real build must replace.

| Key | Contents |
|---|---|
| `rise-submissions-v2` | Array of submission records |
| `rise-evals-v2` | Object keyed by submission id → evaluation state |
| `rise-proposal-draft-v3` | The requester's in-progress form |

The in-page event `rise-sub` fires on submit so the evaluation inbox selects the new record.

**Submission record**
```json
{
  "id": "S1764690000000",
  "at": "2026-12-02",
  "v": { "name": ["..."], "email": ["..."], "role": ["..."], "owner": ["..."], "sponsor": ["..."],
         "org": ["..."], "unit": ["..."], "title": ["..."], "mission": ["Clinical"], "problem": ["..."], "timing": ["..."],
         "sc-strat": ["2"], "sc-cap": ["3,400,000"], "c-bud": ["No"], "sc-org": ["1"], "sc-ppl": ["2,600"], "sc-emi": ["1"],
         "e-strat": ["how they know"], "e-cap": [], "e-org": [], "e-ppl": [], "e-emi": [],
         "r-evid": ["..."], "r-asset": ["..."], "r-deliv": ["..."], "y-ann": ["650,000"], "y-rev": ["1,100,000"], "y-out": ["..."],
         "endorse": ["Yes, endorsed|In progress|Not yet"] },
  "sc": { "strat": "met", "cap": "met", "org": "close", "ppl": "met", "emi": "not" },
  "rd": { "resp": "met", "evid": "met", "asset": "met", "deliv": "met", "yield": "met" },
  "bud": "No", "pts": 3.5, "rdy": 5, "zone": "rise",
  "files": ["Sleep lab pitch.pdf"]
}
```
(`v` mirrors FormData, so every value is an array. A real build should normalize this into typed fields.)

**Evaluation state**
```json
{
  "sub": "S1764690000000",
  "meta": { "name": "", "req": "", "recv": "2026-12-02", "rev": "Jason Knavel", "bud": "No" },
  "st":  { "strat": "met", "cap": "met", "org": "close", "ppl": "met", "emi": "not",
           "resp": "met", "evid": "met", "asset": "met", "deliv": "unclear", "yield": "met",
           "dup": "", "route": "met" },
  "ev":  { "<item id>": "evidence text" },
  "pre": { "<item id>": 1 }
}
```
SCOPE states: `met | close | not | unk`. READY and fit states: `met | not | unclear`. `""` = not answered.

**Pipeline proposals** (lane board) are hardcoded in `real[]` and `sample[]`: `{n, m (mission), s (stage 0–5), st (status text), k ('' | 'q' queued | 'x' not pursued), what, where, next}`.

---

## 6. What a real build needs

1. **Shared storage + auth.** Submissions must reach the RISE team from any requester's computer. Use a backend (e.g. a database behind U of U SSO). Requesters see the submit form only; the evaluation tab is RISE-team only.
2. **File uploads.** The mockup keeps only file names. Store real files.
3. **Pipeline from data.** Drive the lane board from proposal records, and move a proposal onto it when an evaluation ends in "Study it."
4. **Notifications.** Confirmation email to the requester; alert to RISE on new submissions; send the decision note.
5. **Status back to requesters** (optional): let requesters see where their submission stands.
6. **Config, not code, for thresholds.** Every cutoff in §4.1 is a draft. Make thresholds, labels and the 5-business-day SLA configurable.
7. **Audit trail.** Who changed which evaluation answer, and when.
8. **Accessibility.** Keep the current patterns: real buttons, keyboard-operable rows, visible focus, 44px targets, labeled radio groups.

---

## 7. Brand and design tokens

Light mode only. Matched to healthcare.utah.edu.

| Token | Value | Use |
|---|---|---|
| Utah red | `#BE0000` | Accents, section headings, primary buttons, RISE zone |
| Dark red | `#890000` | Button hover |
| Charcoal | `#414042` | Body text, SLT/EMC zone |
| Ink | `#1D1D1F` | H1/H3 |
| Grey field | `#F4F4F5` | Alternate bands, chips |
| Line | `#E3E3E5` | Borders |
| Pale teal | `#ECF7F7` | Secondary cards, Operations zone |
| Teal rule | `#9CCFD6` | 48px line under section headings |
| Warm cream | `#FAF8F0` | Hero band, decision note |
| Tint | `#FBECEC` | Tags, selected rows |

- **Type:** the site uses Sofia Pro (licensed). Stack: `"Sofia Pro", "Figtree", system-ui, sans-serif` (Figtree from Google Fonts as the stand-in). If UUH has a Sofia Pro web license, use it.
- **Headings:** H1 sentence case, 600 weight. Section H2 red, uppercase, 600 weight, with the teal rule.
- **Cards:** 15px radius, 1px border, shadow `0 1px 1px rgba(0,0,0,.08), 0 2px 2px rgba(0,0,0,.09), 0 4px 4px rgba(0,0,0,.1)`.
- **Buttons:** 10px radius. Primary solid red. Secondary white with a 1px `rgba(0,0,0,.5)` border and red text (the site's style).
- **Header:** white, logo + divider + "RISE" in red; tabs with a 4px red underline on the active one.
- Works at 390px wide and up with no sideways scroll.

---

## 8. Open decisions (from Jason's deck and Tyler's framework)

- **D5** final approver: EMC or EMC Executive
- **D6** off-cycle path design
- **D7 / D8** docket criteria and who approves the docket
- **D12** criteria weights and the Hurdle 2 pass standard
- **D14** outcome tracking
- SCOPE and READY candidate hurdles (§4.1, §4.2), including the list of strategy pillars Strategic counts against
- Whether "Close" earns half credit, and the 75% band for Capital and People
- Who owns the Operations zone
- Big but half-baked ideas: return or coach?
- Can requesters see their scores? Confidentiality? (both FAQ answers are lorem ipsum)
- Whether a reviewer can override a single "Not met" with a stated reason

---

## 9. Sample data in the mockup

Fictional and labeled "sample" in the UI. Remove before launch.
- Submissions: Sleep medicine expansion (RISE, SCOPE 3.5, partly evaluated), Interprofessional simulation center (needs development: Delivery and Yield blank), Extended evening hours (budget decision)
- Pipeline preview: Sleep medicine expansion, Simulation center, Cardio-oncology recruit, Outreach partnership (not pursued)
