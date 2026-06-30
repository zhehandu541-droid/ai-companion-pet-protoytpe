# AI Companion Pet

**A Low-Pressure Gamified CGM Companion Prototype for Type 1 Diabetes Self-Management**

> Thesis project — UI design through partial functional implementation. Grounded in semi-structured interviews with 5 Type 1 diabetes users (P1–P5), thematic analysis, and a theoretical framework spanning self-tracking/datafication, Self-Determination Theory, meaningful gamification, and critical gamification studies.

---

## Table of contents

1. [Product overview](#1-product-overview)
2. [Research question & theoretical framework](#2-research-question--theoretical-framework)
3. [Target users](#3-target-users)
4. [Design problem](#4-design-problem)
5. [MVP scope](#5-mvp-scope)
6. [Feature list](#6-feature-list)
7. [User flow](#7-user-flow)
8. [Page structure](#8-page-structure)
9. [Interaction logic](#9-interaction-logic)
10. [Theory-to-feature mapping](#10-theory-to-feature-mapping)
11. [Out of scope](#11-out-of-scope)
12. [Prototype evaluation plan](#12-prototype-evaluation-plan)

---

## 1. Product overview

**One-line positioning:** A virtual pet that lives quietly inside a user's phone, keeping company with someone managing Type 1 diabetes — it never scores, never nags, and never gets sick when the user's blood sugar does. It helps users notice and understand their glucose patterns, not just look at numbers.

CGM gives young Type 1 diabetes users continuous visibility into glucose data, but visibility alone doesn't produce understanding or sustainable engagement — it can just as easily produce data fatigue, anxiety, and avoidance. This product competes on **interpretive gentleness**, not monitoring precision.

CGM device data is simulated throughout. The AI companion's conversational responses are the one component built as a real, working feature, calling a live LLM API; everything else is UI-level and fabricated underneath.

## 2. Research question & theoretical framework

**Main RQ:** How can a gamified CGM app be designed to help young people with Type 1 Diabetes better perceive, interpret, and engage with their physiological data in ongoing self-management?

- **RQ1** — How do young people with T1D experience CGM data day to day, particularly data fatigue, emotional pressure, and recording burden?
- **RQ2** — What design opportunities and risks emerge when gamified mechanisms support young users' engagement with CGM data?
- **RQ3** — How can a low-pressure gamified prototype support glucose trend interpretation, lightweight recording, and emotionally acceptable interaction?

**Three theoretical anchors:**

| Anchor | Source | Design implication |
|---|---|---|
| Data fatigue / self-tracking & datafication | Lupton, 2016; Ruckenstein & Schüll, 2017 | Design problem is interpretation and emotional sustainability, not just data access |
| Self-Determination Theory + meaningful gamification | Deci & Ryan, 2000; Nicholson, 2015 (RECIPE) | Autonomy, competence, relatedness translated directly into constraints |
| Critical risks in gamification | Ruffino, 2014; Baerg, 2009; Nguyen, 2020; Bogost | No app-opening rewards, no public comparison, no streaks, no deductions, no leaderboards |

## 3. Target users

Four behavioural archetypes — not mutually exclusive; the same person may shift between them over time.

| Archetype | Representative | Job-to-be-done |
|---|---|---|
| High-frequency anxious checker | P1, P5 | Wants a presence that won't add to anxiety, offers reassurance |
| Low-frequency, body-feeling-reliant | P4 | Wants a lightweight companion that never demands daily interaction |
| Companionship-seeking | P1, P2 | Wants an AI that knows recent context and is available to talk |
| Anti-gamification | P3, P4, P5 | Wants no scoring, no punishment, nothing childish |

## 4. Design problem

**Primary design question:** How might we build a single companion experience that feels reassuring to anxious, high-frequency checkers and feels unobtrusive to low-frequency, anti-gamification users — without splitting into two different products?

**Sub-questions:** notification boundaries · reward mechanics without punishment · companion identity · logging friction · data perception & interpretation · relatedness without comparison.

## 5. MVP scope

**Core:** pet room with multi-state display · trend number/arrow/colour with colour-only toggle · Quick Log tap-only tags · cumulative stamp economy · reminder settings · Store (open catalog) · Wardrobe · Postcard Exchange (five-nation map) · trip mechanic · real AI companion chat with visible non-medical-advice disclaimer.

**Excluded:** real CGM integration, real medical advice, account/login system, long-term cloud storage, streaks/scores/leaderboards, deep private messaging, real carb/calorie tracking, production-grade content moderation.

**Success metrics (G1–G7):** companionship over surveillance · low-friction logging (<10s) · default notifications accepted by ≥3/4 archetypes · no negative reaction to a lapse · pattern interpretation support · relatedness without comparison · overall concept validation.

## 6. Feature list

| Feature | Answers | Theoretical grounding |
|---|---|---|
| Pet room, multi-state display | Companion identity | Meaningful gamification — Play |
| Home nudge bubble, hard frequency cap | Notification boundaries | SDT — Autonomy |
| Trend Detail: number/arrow/colour toggle | Notification boundaries + perception | SDT — Competence |
| Quick Log: tap-only tags | Logging friction | SDT — Autonomy |
| Equal-weight Skip/Save | Logging friction | Critical-risk avoidance |
| Cumulative stamp economy | Reward mechanics | Critical-risk avoidance |
| Trip mechanic (Travel Frog model) | Reward mechanics + identity | Meaningful gamification — Play, Exposition |
| Postcard Exchange, five-nation map | Relatedness without comparison | SDT — Relatedness; Reflection, Exposition |
| Store: open catalog, universal-fit outfits | Reward mechanics | Critical-risk avoidance |
| Real AI companion chat | Companion identity + interpretation | SDT — Competence, Relatedness |
| AI non-medical-advice disclaimer (UI) | Safety / ethics | Bridges AI architecture to research ethics |
| Settings: frequency, channel, nudge toggles | Notification boundaries | SDT — Autonomy |

## 7. User flow

Home is the only navigational hub. Quick Log is the one exception, reachable from Trend Detail and returning to whichever screen opened it.

```
Onboarding → Home
Home → Trend Detail        (tap status dot / room)
Home → AI companion chat   (tap the pet itself)
Home → Quick Log / Store / Postcard Exchange / Settings / Wardrobe   (bottom nav)
Any screen → Home          (back)
```

> **Resolved conflict:** earlier drafts had tapping the pet open Wardrobe. Corrected — the pet's primary identity is the AI conversation entry point (serves RQ1–RQ3); Wardrobe is reached only via bottom navigation.

**Reward and exchange chain:** Quick Log → Reward Feedback → (trip threshold reached) → optional postcard prompt → Postcard Exchange map + AI "just returned" conversation.

## 8. Page structure

| Screen | Purpose |
|---|---|
| Onboarding — Welcome | Set companion framing before any data/setup appears |
| Onboarding — Pet selection & two-way naming | Establish pet identity + how the AI addresses the user |
| Onboarding — CGM pairing (simulated) | Device-aware onboarding, 5 real brands, no real integration |
| Home | Emotional anchor + only navigational hub (5 interaction zones) |
| Trend Detail | Glucose status at user-preferred depth (number/arrow/colour) |
| Quick Log | Near-zero-effort context capture, tap-only |
| Reward Feedback | Acknowledge logging warmly, never evaluate |
| Store | Spend stamps on cosmetics, open catalog, no gating |
| Wardrobe | Dress the one pet, zero compatibility logic |
| Postcard Exchange — world map | Anonymous relatedness via five-nation map |
| Settings | Resolve the central design tension via user-tunable defaults |

**Home's 5 zones:** status dot (colour-only signal) · room scene (tap pet → AI chat, tap room → Trend Detail) · nudge bubble (capped, dismiss-forever) · bottom navigation · arrange-room mode (long-press).

## 9. Interaction logic

**Global rules:** Home is the only hub · nothing is a forced modal except data clearing · Skip and Save are equal-weight · state never degrades · no public comparison, ever.

**Stamp economy:** Quick Log = +1 stamp (only source) · viewing/opening = 0 · trip completion = one keepsake, **no stamps** (corrected from an earlier double-reward redundancy).

**Trip mechanic:** Travel Frog model only — no scheduled investment (rejected Stardew Valley pattern), no absence punishment (rejected Forest pattern). Cumulative-trigger, no real elapsed time required, AI conversation always available during a trip.

**AI companion architecture:**

| Element | Real or simulated |
|---|---|
| CGM device data | Simulated |
| Glucose readings | Simulated, scripted (built-in dawn-phenomenon / post-meal patterns) |
| AI companion responses | **Real API call** |
| AI memory within session | Real |
| AI memory across sessions | Simulated (recent log history as context) |

Guardrails: never diagnose/prescribe · pattern explanations always "this might be" · calm, non-commanding tone · **UI-visible disclaimer**, distinct from the system-prompt guardrail: *"This companion can help you reflect on patterns, but it does not provide medical advice."*

**Postcard Exchange (five-nation map):** Developed to satisfy SDT's relatedness pillar after earlier passive peer-tip cards proved too weak. A forum/feed format was explicitly considered and rejected (structurally produces public comparison). Instead: optional postcard before a trip departs → drawn from an anonymous, untraceable exchange pool on return → no persistent identity, no contribution count.

Five nations, each a different emotional register:

| Nation | Register |
|---|---|
| Dawnlight | Calm, new beginnings |
| Tidewake | Change and adaptation |
| Lanternhollow | Warmth and belonging |
| Driftpost | Exchange and connection (narrative home of the mechanic) |
| Stillgrove | Rest, being left undisturbed |

Photo postcards: auto-cropped/lightly blurred before pooling; prototype-stage evaluation uses a **pre-moderated sample library**, not a live open pool. Full content-moderation pipeline is named future work.

## 10. Theory-to-feature mapping

**SDT:** Autonomy → equal-weight Skip/Save, adjustable reminders, colour-only toggle. Competence → trend display modes, AI pattern explanations, anomaly notes. Relatedness → Postcard Exchange, personalised AI address, consistent AI presence.

**Nicholson's RECIPE:** Reflection → postcard-writing prompt. Exposition → five-nation narrative, trip framing. Choice → optional logging/notes/postcards, adjustable settings. Information → anomaly notes, AI pattern analysis. Play → room states, Wardrobe, Store, collection. Engagement → ongoing AI relationship.

**Critical-risk avoidance:** no app-opening rewards · no streaks/punitive feedback · no leaderboards/comparison/contribution counts · no perfect-value optimisation (stability can only add, never subtract, a reward) · no mystery-box/limited-time Store mechanics.

## 11. Out of scope

Real CGM integration · real medical diagnosis/advice · account/login system · long-term cloud persistence · production-grade content moderation pipeline · carb/calorie/weight management · streaks/scores/leaderboards/comparison · forum/feed-style posting (explicitly rejected) · multiple pets/shape-changing · production-grade engineering.

## 12. Prototype evaluation plan

**Method:** moderated, one-on-one usability sessions (45–60 min), think-aloud + semi-structured interview. 5–6 participants, one to two per archetype.

**Session structure (10 steps):** warm-up → onboarding walkthrough → free Home exploration → timed Quick Log task → Trend Detail exploration → Settings adjustment → simulated 3-day absence scenario → AI companion conversation (includes restating the pattern explanation back) → Postcard Exchange walkthrough → closing interview.

**Safety protocol (real LLM API use):** participants use simulated glucose data only · explicit instruction not to enter real personal health information · UI disclaimer tested directly in interview · transcripts handled under standard consent/retention terms, never used for model training.

**Synthesis:** findings coded against G1–G7, grouped by archetype rather than averaged — the design question is specifically about whether opposing archetypes are both served.

---

*Full specification, including detailed page-by-page interaction logic and complete theory citations, lives in the dissertation PRD document.*
