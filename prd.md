# AI Companion Pet 🏡

**A Low-Pressure Gamified CGM Companion Prototype for Type 1 Diabetes Self-Management**

> Graduation thesis project — UI design through partial functional implementation.  
> Grounded in semi-structured interviews with 5 T1D users (P1–P5) and a theoretical framework spanning self-tracking/datafication, Self-Determination Theory, meaningful gamification (Nicholson's RECIPE), and critical gamification studies.

---

## Research question

> How can a gamified CGM app be designed to help young people with Type 1 Diabetes better **perceive, interpret, and engage** with their physiological data in ongoing self-management?

**Sub-questions**
- **RQ1** — How do young T1D users experience CGM data day to day (data fatigue, emotional pressure, recording burden)?
- **RQ2** — What design opportunities and risks emerge when gamification supports engagement with CGM data?
- **RQ3** — How can a low-pressure prototype support glucose trend interpretation, lightweight recording, and emotionally acceptable interaction?

---

## What it is

A virtual pet that lives in a small illustrated house on the user's phone. The pet keeps the user company while they manage their glucose — it never scores, never nags, and never gets sick when the user's blood sugar does. It helps users notice and understand their glucose patterns, not just stare at numbers.

**The core loop:** tap the pet to chat with an AI companion → log what's happening with a single tap → the pet occasionally travels and brings back a postcard from a fictional world → the house slowly fills with collected memories and decorations.

---

## App structure

### Home screen

The home screen shows the **exterior of a small illustrated house** with the pet resting outside. Three persistent elements:

| Element | Function |
|---|---|
| Pet (animated, outside house) | Tap → AI companion chat |
| Glucose circle (colour + number + arrow) | Blood glucose status at a glance. Tap → Trend Detail |
| + Record button | Tap → Quick Log (fastest path to logging) |
| ☰ Hamburger menu (top-left) | Access secondary destinations |
| Stamp count (top-right) | Current stamp balance, quiet and small |

### Two rooms (tap upper/lower house section)

**Room 1 — Kitchen / Fitness** (top-down view)
- Fridge → food & carb database search
- Dining table → meal logging (links to Quick Log)
- Exercise equipment → activity log view

**Room 2 — Bedroom / Study** (top-down view)
- Pet at desk → AI companion chat
- Cork board (postcards pinned) → world map & postcard collection
- Wardrobe → Store (outfits tab)
- Bed → pet's resting state (non-interactive by design)

### ☰ Side menu
`Enter Rooms` · `Postcard Collection` · `Companion Space` · `Store` · `Settings`

---

## Key features

### AI companion
- Tap the pet to start a conversation — the pet is the **only** conversation entry point
- Real LLM API call on every message
- Context fed: pet name, user name, last ~6h simulated glucose readings, last 5 Quick Log entries
- **Persistent UI disclaimer:** *"This companion can help you reflect on patterns, but it does not provide medical advice."*
- Guardrails (system prompt): never diagnose/prescribe · pattern explanations always "this might be" · calm, non-commanding tone

### Glucose & Trend Detail
- Home circle: colour (low/normal/high) + number + trend arrow, always visible
- Trend Detail is organised into four layers:
  - **Layer 1** — current status: colour indicator, number, trend arrow, colour-only toggle (hides number for P5-type users)
  - **Layer 2** — trend line (last ~6h) with a **30-minute predictive dashed extension** at the rightmost point, rendered in a lighter desaturated colour with an annotation (e.g. "↗ may reach ~12 mmol/L in 30 min"). Dashed line is visually distinct from real data. Language: "may reach" / "could reach" — never "will reach"
  - **Layer 3** — one-line neutral anomaly note on clear trend changes (same trigger as Home nudge bubble)
  - **Layer 4** — **Estimated GMI / HbA1c card** (collapsed by default): calculates GMI from last 14 days of simulated data using the validated formula GMI (%) = 3.31 + 0.02392 × mean glucose (mg/dL). Directly answers P2: "I have to go to hospital every month for HbA1c — making appointments is annoying." Mandatory disclaimer when expanded: *"This is an estimate based on simulated data and a published formula (Bergenstal et al., 2018). Not a substitute for a laboratory HbA1c test."*
  - Footer: dismissible "add a note?" link → Quick Log

### Quick Log
- Tag-only: 🍽 Ate · 💉 Injected · 🏃 Exercised · 😣 Unwell
- Optional text/voice note (collapsed by default)
- **Skip and Save: identical visual weight** — no penalty for skipping, ever

### Stamp economy & rewards
| Trigger | Reward |
|---|---|
| Complete a Quick Log entry | +1 stamp (only source) |
| View Trend Detail / open the app | Nothing (deliberately zero) |
| Glucose stability window (silent, retrospective) | Small surprise bonus stamp |
| Trip threshold reached | 1 keepsake (map region + postcard). No stamps. |

Stamps are permanent. Nothing ever deducts them.

### Trip mechanic (Travel Frog model)
- Cumulative log count crosses a threshold (variable, never time-based)
- Pet "packs" and leaves. User may write an optional postcard line / attach a photo
- Returns with one keepsake: a newly lit map region + a postcard from the anonymous exchange pool
- AI conversation available throughout — "away" tone only, first message of a session only

### Postcard Exchange — five-nation world map
Five fictional nations, each a different emotional register:

| Nation | Register |
|---|---|
| Dawnlight | Calm, new beginnings |
| Tidewake | Change and adaptation |
| Lanternhollow | Warmth and belonging |
| Driftpost | Exchange and connection (home of the postcard mechanic) |
| Stillgrove | Rest, undisturbed |

Regions unlock one per trip in a fixed order. Completing a nation → small celebratory moment, next nation opens. No overall finish line.

### Companion Space (community)
**Strangers tab** — anonymous post feed
- Four categories: daily life · food discoveries · device tips · management experience
- Resonance button (💫) — count **never shown** to any viewer; author receives only a silent notification
- Sorted chronologically only, never by engagement

**Friends tab** — nickname-based friend system
- Add friend by searching their exact nickname
- Private messaging once accepted
- No blood glucose data shared between friends

### Store
- Two tabs: Room decorations / Pet outfits
- Fixed transparent prices (stamp currency only)
- No mystery boxes, no limited-time framing, no randomised drops

---

## Design principles (from interview evidence)

| Principle | Source | Implementation |
|---|---|---|
| Never punish a lapse | P4: "If I break a month-long streak I'd feel devastated and stop" | Cumulative rewards only, no streak logic |
| Rewards for behaviour, not presence | P3: "Rewards should tie to management behaviour, not app-opening frequency" | Stamps only for logging, never for viewing |
| Don't make bad readings feel like failure | P4: "When my control is poor my mood is already bad" | Glucose stability can only add a bonus, never remove one |
| Emotional support over data management | P1: "I really want someone to talk to" | Pet is AI companion first, glucose tool second |
| Optional everything | P3: "Don't deduct points if I don't record" | Skip = Save, all logging optional |
| Colour over number | P5: "I hide the number and only read the colour" | Colour-only toggle on Trend Detail |

---

## Figma screen inventory (22 frames)

### Core (13)
1. Welcome
2. Pet selection + two-way naming
3. CGM pairing (simulated)
4. Home — house exterior
5. Room 1 — Kitchen/Fitness
6. Room 2 — Bedroom/Study
7. AI companion chat
8. Trend Detail — 4-layer view: current status · 30-min predictive dashed extension · pattern note · GMI/HbA1c estimation card (with mandatory disclaimer)
9. Quick Log
10. Reward feedback
11. World Map
12. Postcard detail
13. Side menu overlay

### Secondary (7)
14. Store — Room decor tab
15. Store — Outfits tab
16. Companion Space — Strangers tab
17. Companion Space — Friends tab
18. Private message chat
19. Add friend
20. New post

### Nice to have (2)
21. Settings
22. Food carb search results

---

## Theoretical framework

### Self-Determination Theory (Deci & Ryan, 2000)
- **Autonomy** → colour-only toggle, equal-weight Skip/Save, adjustable reminders, no required interactions
- **Competence** → AI pattern explanations · Trend Detail modes · 30-min predictive extension · GMI/HbA1c estimation (validated formula) · anomaly notes · food/carb database
- **Relatedness** → AI companion, Postcard Exchange, Companion Space, friends + messaging

### Nicholson's RECIPE meaningful gamification (2015)
- **Reflection** → optional postcard writing, cork board log history
- **Exposition** → five-nation world narrative, house + rooms world-building
- **Choice** → optional logging, notes, postcards, all settings
- **Information** → AI pattern analysis, Trend Detail anomaly notes, carb database
- **Play** → pet states, room exploration, store, trip/postcard collection
- **Engagement** → AI as ongoing relationship, house that visibly changes over time

### Critical-risk avoidance
Based on Ruffino (2014), Baerg (2009), Nguyen (2020), Bogost:
- ❌ No rewards for app-opening frequency
- ❌ No streaks, no punitive feedback
- ❌ No visible resonance counts, no leaderboards, no public comparison
- ❌ No glucose target gamification (stability can only add, never subtract)
- ❌ No mystery boxes, no urgency framing

---

## Out of scope

- Real CGM device integration (simulated data only)
- Real medical diagnosis or treatment advice
- Long-term cloud data persistence
- Production content-moderation pipeline (photo postcards use a pre-moderated sample library in prototype)
- Photo-based carb estimation engine
- Streaks / scores / leaderboards / public comparison (hard constraint, not a scope cut)
- Algorithmic feed ranking
- Blood glucose sharing between friends
- Multiple pets
- Production-grade engineering

---

## Prototype scope

| Element | Real or simulated |
|---|---|
| CGM device data | Simulated |
| Glucose readings | Simulated, scripted (built-in dawn-phenomenon and post-meal patterns) |
| AI companion responses | **Real LLM API** |
| AI within-session memory | Real (full history passed each call) |
| AI cross-session memory | Simulated (recent log history as context) |
| Private messaging | UI-only mock (production would need real-time message store) |

---

## Evaluation plan

**Method:** moderated one-on-one usability sessions, 45–60 min, think-aloud + semi-structured interview.  
**Participants:** 5–6 T1D users, one to two per behavioural archetype.

**Success metrics:**
- G1 — ≥80% describe the pet using companionship words, not task/pressure words
- G2 — Average Quick Log entry <10 seconds, zero required typing
- G3 — ≥3 of 4 archetypes accept default reminder settings
- G4 — ≥80% report no shame after simulated 3-day absence
- G5 — ≥80% can restate AI pattern explanation in own words
- G6 — Zero spontaneous comparison/ranking mentions in Companion Space interview
- G7 — ≥4 of 5 would continue using the concept in real life

**AI safety protocol:** participants interact with simulated data only; explicitly instructed not to enter real personal health information before any AI conversation task.

---

*Full specification including detailed page-by-page interaction logic, complete theory citations, and usability session structure: see `PRD_v5.0.docx`*

