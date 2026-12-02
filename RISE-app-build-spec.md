# RISE App: Build Spec

Handoff for building the RISE companion app in a GitHub repo. The working mockup is `rise-app-mockup.html` (one self-contained file). Treat it as the source of truth for layout, copy, and interaction. This doc explains what it does, what's mocked, and what a real build needs.

**Owner:** Tyler Hill (Health Sciences Strategy), for Jason Knavel (RISE chair)
**Status:** Clickable mockup, Dec 2, 2026. All data is local to one browser.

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
- Hero: full name as H1, a three-sentence summary, two buttons ("Submit a proposal", "See how review works"). Warm cream band with pale mountain-ridge background.
- FAQ accordion with "Expand all", in two groups:
  - **About RISE:** What proposals does RISE review? (shows the RISE matrix + mission chips) · Who is on RISE? (team avatars by tier) · Who is responsible for RISE's outcomes? (numbered ownership list) · How are RISE proposals reviewed? (3 hurdle icons + six criteria) · Why is RISE necessary? (big figures: 9 yrs, 4 sites, Many → 1)
  - **For requesters:** Does my request need to go through RISE? (two bars + owner) · How does RISE decide if an idea is big enough? (table: measure / question / level that is big enough for RISE) · What if my idea isn't ready yet? (5 development levels) · What do I need to submit? · How long until I hear back? · Who helps me build the case? · What if my request can't wait for the annual cycle? · What happens if my proposal isn't pursued? · How does RISE work with the Capital and Position Review Committees? · Will I see my proposal's score? (**lorem ipsum, answer pending**) · Is my proposal kept confidential? (**lorem ipsum, answer pending**)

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

**Real pipeline data (as of Nov 20, 2026):** Bridge Clinic (Idaho), full study, re-study scoping · Transplant APCs, full study, scoping · PACE clinic, intake, queued.

### 3.4 Submit a proposal (`#submit`) — requester-facing
Five-step form with a progress bar. Requesters **never see scoring, zones, or column labels** (Stays with leader / Operations / RISE). They pick options and explain how they know.

1. **Owner:** name*, email*, title, executive sponsor*, day-to-day contact
2. **The idea:** organization* (dropdown), department, idea name*, mission* (multi-select), problem and who it serves*, system priority
3. **Size:** the six magnitude measures (see §4). Cost and revenue are number fields; the other four are plain option cards. Each has an optional "How do you know?" box.
4. **Readiness:** location, workforce plan, target market and demand, timing (all optional, with a neutral "Still blank" note); optional 5-year model, endorsement, risks and alternatives; file attachments (drag and drop)
5. **Review and submit:** answer summary with Edit links, "Still blank" callout, confirmation checkbox

On submit the record is saved and the user sees a confirmation (5 business days to hear back). Drafts autosave.

### 3.5 Submission evaluation (`#evaluate`) — RISE team only
Page title: **Project Submission Evaluation**.
- **Inbox:** every submission with title, submitter, org, date, its computed "Self-placed" zone, and status (New / In progress / outcome).
- Selecting one opens the **evaluation worksheet**, prefilled from the submission:
  - **Bar 1: Big enough?** six measures as Leader / Operations / RISE cards (prefilled with the requester's answers), each with evidence (prefilled with the figures and the requester's "how do you know")
  - **Bar 2: Ready enough?** Location, Workforce, Target market, Rough cost and revenue, Timing: Met / Not met / Unclear, with evidence prefilled from the submission. Blank answers come in as "Not met: not provided in the submission."
  - **Owner and fit:** Clear owner (prefilled), Not already under way, Belongs with RISE
  - Prefilled cards are tagged "From submission"
- **Sticky side panel:** recommendation, small matrix with a dot, progress bar, answer due date (submitted + 5 business days), and a copyable decision note.
- "Full submission" expander shows every original answer.
- "Evaluate a pitch that came in another way" opens a blank worksheet.

---

## 4. Scoring logic

### 4.1 Magnitude (Bar 1): six measures, three levels
Draft thresholds from Tyler's slides. **Illustrative, not final.**

| Measure | Question | Stays with leader (0) | Operations (1) | RISE (2) |
|---|---|---|---|---|
| Total cost | Capital + 5-year operating | Within existing budget or authority | Under $1M, no new site | $1M+, or any new site |
| Revenue or margin | 5-year, gained or protected | Under $500K | $500K to $2M | Over $2M |
| Reach | People touched | One unit or clinic | One department | Several departments or a new population |
| Service lines and missions | Lines/missions crossed | One service line | One line, cross-functional | 2+ service lines or missions |
| Population outcomes | Access or health change | No measurable change | Local quality metric moves | Measurable access or health gain |
| Reversibility | How hard to undo | Easy to stop | Stoppable within a year | Locks in a lease, capital or hires |

- **Cost** is computed: `total = one_time + 5 × annual_operating`. Level 2 if `new_site == Yes` or `total ≥ $1M`; else level 0 if `fits_existing_budget == Yes`; else level 1.
- **Revenue:** >$2M → 2; ≥$500K → 1; else 0.
- **Magnitude = the highest level any measure reaches** (not a sum). Maps to `leader | ops | rise`.

### 4.2 Development (Bar 2): levels 0 to 4
- 0 Shower thought: idea only
- 1 Framed: name + sponsor + problem
- 2 Scoped: + location, workforce, market, timing, and a cost figure → **enters RISE at Hurdle 1**
- 3 Modeled: + 5-year model = Yes, endorsement = Yes, risks filled → Hurdle 2
- 4 Fully baked: studied and ranked → Hurdle 3, SLT/EMC (never reached at intake)

### 4.3 Matrix zones (x = magnitude, y = development)
Coordinates in % of the plot:
- **Not ready yet:** x 0–100, y 0–30 (full bottom band). Returned with what's missing.
- **Budget decisions:** x 0–22, y 30–100. Leader with the budget decides.
- **Operations:** x 22–50, y 30–100. Small, ready ideas.
- **RISE:** x 50–100, y 30–82.
- **SLT / EMC:** x 50–100, y 82–100.

```
zoneOf(mag, dev) =
  !mag        → null
  dev < 2     → 'nr'    (Not ready)
  mag=leader  → 'bud'
  mag=ops     → 'ops'
  dev >= 4    → 'emc'
  else        → 'rise'
```

### 4.4 Evaluation recommendation (in order)
1. Belongs with RISE = Not met → **Route to Capital or Position Review**
2. Any Bar 2 item Not met → **Return: needs development** (lists what's missing)
3. Magnitude not RISE and all six measures answered → **Stays with the leader's budget** or **Route to operations**
4. Clear owner = Not met → **Return: needs a clear owner**
5. Not already under way = Not met → **Return: overlaps existing work**
6. Any Unclear → **Ask for more information**
7. Magnitude = RISE, all Bar 2 met, all fit items met → **Study it**. If any answered item lacks evidence, show **Add evidence to finish** instead.
8. Otherwise → **Keep going**

Every answered item requires evidence; the UI flags missing evidence.

---

## 5. Data model (as mocked)

Stored in `localStorage`, which is the main thing a real build must replace.

| Key | Contents |
|---|---|
| `rise-submissions` | Array of submission records |
| `rise-evals` | Object keyed by submission id → evaluation state |
| `rise-proposal-draft-v2` | The requester's in-progress form |

The in-page event `rise-sub` fires on submit so the evaluation inbox selects the new record.

**Submission record**
```json
{
  "id": "S1764690000000",
  "at": "2026-12-02",
  "v": { "name": ["..."], "email": ["..."], "sponsor": ["..."], "contact": ["..."],
         "org": ["..."], "unit": ["..."], "title": ["..."], "mission": ["Clinical"],
         "problem": ["..."], "priority": ["..."],
         "c-one": ["400,000"], "c-ann": ["650,000"], "c-site": ["No"], "c-bud": ["No"],
         "r-rev": ["1,500,000"], "m-reach": ["2"], "m-lines": ["1"], "m-outc": [], "m-undo": ["2"],
         "e-cost": ["how they know"], "e-rev": [], "e-reach": [], "e-lines": [], "e-outc": [], "e-undo": [],
         "loc": ["..."], "work": ["..."], "market": ["..."], "timing": ["..."],
         "model": ["Yes|In progress|No"], "endorse": ["Yes, endorsed|In progress|Not yet"], "risks": ["..."] },
  "r": { "cost": 2, "rev": 1, "reach": 2, "lines": 1, "outc": null, "undo": 2,
         "tot": 3650000, "one": 400000, "ann": 650000 },
  "dev": 2,
  "zone": "rise",
  "files": ["Sleep lab pitch.pdf"]
}
```
(`v` mirrors FormData, so every value is an array. A real build should normalize this into typed fields.)

**Evaluation state**
```json
{
  "sub": "S1764690000000",
  "meta": { "name": "", "req": "", "recv": "2026-12-02", "rev": "Jason Knavel" },
  "mag": { "cost": 2, "rev": 1, "reach": 2, "lines": 1, "undo": 2 },
  "st":  { "loc": "met", "work": "unclear", "market": "met", "money": "met", "timing": "met",
           "owner": "met", "dup": "", "route": "met" },
  "ev":  { "<item id>": "evidence text" },
  "pre": { "<item id>": 1 }
}
```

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
- Magnitude thresholds (all of §4.1): flat numbers vs. tied to signing authority
- Who owns the Operations zone
- Big but half-baked ideas: return or coach?
- Highest-level vs. weighted scoring for magnitude
- Can requesters see their scores? Confidentiality? (both FAQ answers are lorem ipsum)
- Whether a reviewer can override a single "Not met" with a stated reason

---

## 9. Sample data in the mockup

Fictional and labeled "sample" in the UI. Remove before launch.
- Submissions: Sleep medicine expansion (lands in RISE, partly evaluated), Interprofessional simulation center (not ready), Extended evening hours (operations)
- Pipeline preview: Sleep medicine expansion, Simulation center, Cardio-oncology recruit, Outreach partnership (not pursued)
