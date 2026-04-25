# Pantry — Product Requirements Document

**A messenger-native AI agent for groceries and household spending**
Channels: Telegram (MVP), WhatsApp + Discord (V2) · Market: United States

**Owner:** Rahul Mandviya · April 2026

---

## 1. Vision & Product Thesis

**Vision:** Pantry is a messenger-native assistant — running in the chat app you already use — that quietly manages a household's groceries and spending so busy professionals stop thinking about it.

**Why it should exist:** Grocery management today is fragmented across memory, the Notes app, three different retailer apps, and the moment of standing in front of an open fridge. Every existing solution demands manual upkeep that breaks within two weeks. The household chore is small per instance but high-frequency and cognitively expensive — the textbook profile for an agent.

**What makes it compelling:**

- **Zero new app to learn.** Lives in the messenger users already check dozens of times a day.
- **Capture is conversational, not structural.** A forwarded order screenshot or a one-line "had eggs and toast" replaces forms and barcodes.
- **One thread, two tightly-coupled jobs** — inventory and spend — with an optional nutrition layer for users who want it.

---

## 2. Problem Deep Dive

### 2.1 The pain points

**P1 — "I don't know what I have."** Standing in the kitchen at 8pm trying to plan dinner. The fridge has half a head of cabbage; the pantry has something that might be lentils. You drive to Trader Joe's, buy onions you already had, and forget the eggs you actually needed.

**P2 — "I keep buying the same things and forgetting the rest."** The mental shopping list resets every visit. Repeat purchases of olive oil sit unused; specialty items keep getting forgotten.

**P3 — "I have no idea where the grocery money goes."** Monthly grocery spend is one of the largest variable expenses in a US household ($400–$1,200 for the target persona), spread across Instacart, Amazon Fresh, Whole Foods, Trader Joe's, the corner deli, and Costco. No one reconciles it.

**P4 — "I want to eat healthier but logging food is exhausting."** MyFitnessPal-style logging requires opening an app, searching a database, and confirming portions for every bite. Adherence collapses in under two weeks for the vast majority of users.

**P5 — "Re-ordering is a 15-minute chore I do every week."** Even with "Buy It Again" features, building the cart from scratch each time — remembering brands, sizes, quantities — is friction that compounds.

**P6 — Receipt fragmentation.** In the US, receipts arrive across a mix of surfaces: Instacart in-app confirmations, Amazon order screens, paper Whole Foods receipts, Costco PDFs, Walmart push notifications. There is no single inbox. Any solution has to normalize across capture surfaces — which the conversational thread does via screenshot forwarding.

### 2.2 Real-life scenarios

**Sunday 11am:** Maya opens three apps to figure out what to order. She ends up over-buying milk because she can't remember if Saturday's carton was opened.

**Wednesday 9pm:** Daniel realizes he's out of coffee beans. He orders a 12oz bag via DoorDash at a 30% premium versus his usual weekly Whole Foods order.

**End of month:** The household has spent $612 on groceries across five platforms. Neither person can answer "where did that go?" without an hour of statement-scrolling.

### 2.3 Why current solutions fail

| Solution class | Why it breaks |
|---|---|
| Notion / Google Sheets templates | Requires the user to be the system. Decays in 10 days. |
| Dedicated apps (AnyList, Out of Milk) | Yet another app to open. Manual entry. No spending or nutrition layer. |
| MyFitnessPal / nutrition apps | High-friction logging. Optimizes for athletes, not households. |
| Instacart / Amazon "Buy It Again" | Optimizes for their basket, not your pantry. No visibility into what you actually have. |
| Bank/expense apps (Copilot, Monarch) | See the money, not the items. Can't tell groceries from a Sweetgreen order. |

The unifying failure: every existing tool asks the user to do the work of being the system. Pantry inverts this — the user just talks, the system does the bookkeeping.

---

## 3. Solution Overview

Pantry is a chat agent the user adds as a contact. Every household interaction with food — buying, eating, planning — flows through one thread.

**Architecture:** A single platform-agnostic core (event ledger + intelligence) with thin per-channel adapters. The user chooses Telegram, WhatsApp, or Discord; the experience is the same.

### 3.1 How the data flows

Two distinct flows run through the same thread:

- **Purchase event → inventory update + spend log.** One input, two outputs. Tightly coupled and always active.
- **Consumption event → inventory deduction + optional nutrition estimate.** Inventory deduction is always active. Nutrition is a separate opt-in layer — off by default, with no dependency on or interaction with the core features.

### 3.2 Core capabilities

1. **Inventory ledger** — A live, structured view of what's in the home, derived from screenshots and chat.
2. **Screenshot ingestion** — In-app order confirmation screenshots parsed into line-item inventory and spend updates.
3. **Consumption logging** — Natural-language meal entries that deduct from inventory and, for users who opt in, feed a banded nutrition estimate.
4. **Replenishment intelligence** — Per-item consumption rates drive predictive low-stock alerts before the user notices.
5. **Spending intelligence** — Grocery spend rolled up by category, retailer, and time, with anomaly flags.
6. **Nutrition intelligence (optional)** — Banded calorie and macro estimates, surfaced as weekly trends, only for users who explicitly activate the feature.

---

## 4. Target Users & Use Cases

### 4.1 Primary persona — "The default household manager"

**Maya Patel, 32, senior product manager at a B2B SaaS company.**

- Lives with her partner in Brooklyn. No kids yet.
- Runs the household's groceries by default — not by choice, by inertia.
- Orders from Instacart 1–2×/week, plus a weekly Amazon Fresh or Whole Foods order, an occasional Trader Joe's run, and a monthly Costco trip.
- Tried nutrition-tracking apps twice. Lasted less than two weeks each time.
- Spends 30–60 minutes per week on grocery logistics and resents every minute.
- Uses WhatsApp and iMessage daily; has Telegram installed for one group chat.

### 4.2 Secondary personas

**The Discord-native household** — Younger renters (24–32) in tech metros who already run household coordination through a personal Discord server. A Pantry server bot maps naturally to a shared-household setup.

**The diaspora household** — Indian-American, Latino, Filipino, and other communities where WhatsApp is the primary messenger. WhatsApp adoption in these segments runs 3–5× the US baseline.

**The health-conscious tracker** — Already tracks workouts; wants effortless food logging as the missing input. The most likely cohort to activate the optional nutrition feature.

### 4.3 Key use cases

- "I just got back from Whole Foods." → Sends a screenshot of the in-app receipt. Inventory updates. Done.
- "What's about to run out?" → Asks. Gets a ranked list by urgency.
- "Plan my Instacart cart." → Gets a suggested list based on consumption history and current low stock.
- "How much did I spend on groceries this month?" → Spend breakdown by retailer and category.
- "Don't let me forget coffee." → Adds a per-item alert rule.
- Proactive: "Heads up — you're ~2 days from running out of milk based on the last 3 weeks."

---

## 5. Core Features

### 5.1 Inventory Tracking

**What it does:** Maintains a structured, per-household catalog of items — name, estimated quantity, unit, estimated days remaining, last purchased.

**Why it matters:** This is the foundational asset. Every other feature depends on a trustworthy ledger.

**Design choices:**

- Items are normalized to a canonical name internally; the user always sees their own phrasing.
- Quantities are estimates, not authoritative counts. The inventory is a probabilistic model.
- Drift is measured in pilot and published. We do not assert an accuracy number we haven't earned.

**Example:**

```
User: Bought a half gallon of milk and a dozen eggs from the corner deli
Pantry: Added: 🥛 Milk +½ gal (now ½ gal), 🥚 Eggs +12 (now ~14).
        Want me to assume $4.50 for milk and $5 for eggs based on last purchase?
User: Yes
Pantry: Logged $9.50 to Corner deli.
```

### 5.2 Receipt Ingestion via Screenshot

**What it does:** The user takes a screenshot of their in-app order confirmation and sends it directly to the Pantry chat. Vision AI extracts line items, quantities, prices, and merchant, then prompts for confirmation before updating inventory.

**Why it matters:** Removes all setup friction from receipt capture. Taking and sending a screenshot is a gesture users already perform — there is no configuration, no inbox rule, no forwarding setup. A three-second screenshot replaces fifteen minutes of manual entry.

**How it works:**

1. User completes an order in a retailer app (Instacart, Amazon Fresh, Walmart, etc.)
2. Takes a screenshot of the order confirmation screen
3. Sends the image directly to the Pantry thread
4. Pantry parses line items, quantities, prices, and merchant using vision AI
5. Presents a confirmation before any inventory mutation

**MVP scope:** Instacart, Amazon Fresh, and Walmart Grocery in-app order confirmations.

**V2 scope:** Paper receipt photos (Trader Joe's, Costco, Wegmans, corner stores) and PDF receipts.

**Example:**

```
(User sends a screenshot of their Instacart order confirmation)
Pantry: Reading that order…
        ✅ 12 items · $62.40 · Instacart · today.
        Tap ✅ confirm · ✏️ edit · ❌ discard.
```

### 5.3 Consumption Logging

**What it does:** The user describes a meal in natural language. Pantry deducts the implied ingredients from inventory. For users with nutrition tracking active, it also surfaces a banded calorie and macro estimate.

**Why it matters:** Closes the inventory loop. Without consumption data there is no run-out prediction. Nutrition, when active, is a byproduct — not the point.

**Design choices:**

- No gram weights requested. Casual phrasing is the input.
- Nutrition estimates are always shown as a range. A single confident number from a vague description is false precision.
- Consumption logging functions fully without nutrition being active.

**Example (nutrition off — default):**

```
User: lunch was a chicken caesar wrap and an apple
Pantry: Logged. Deducted: chicken (~4 oz), tortilla (1), romaine (~1 cup), apple (1).
        Tap ✏️ to refine.
```

**Example (nutrition on — user has opted in):**

```
User: lunch was a chicken caesar wrap and an apple
Pantry: Logged. ~550–700 kcal · ~25–35g protein.
        Deducted: chicken (~4 oz), tortilla (1), romaine (~1 cup), apple (1).
        Tap ✏️ to refine portions.
```

### 5.4 Smart Replenishment

**What it does:** Predicts when each item will run out based on rolling consumption rate. Surfaces a "what's low" view on demand and fires proactive nudges 2–3 days before stockout for high-confidence items.

**Why it matters:** When the system tells you something useful before you noticed, trust compounds.

**Honest design:** Most household consumption is bursty — eggs go untouched for days, then drop quickly. A naive rolling average misfires on irregular items. The approach:

- Classify items as **predictable** (milk, eggs, coffee, bread) or **bursty** (specialty produce, snacks) by consumption variance.
- Proactive nudges fire only for predictable items.
- Bursty items appear only on user-initiated "what's low?" queries, with an explicit uncertainty marker.

**Example:**

```
Pantry (Tuesday morning): Heads up — you're ~2 days from running out of milk
                          and coffee. Want me to draft an Instacart list?
User: Yes, add bananas too
Pantry: Drafted. 3 items, est. $11.40. [Open in Instacart]
```

### 5.5 Shopping Suggestions

**What it does:** On request or on a weekly schedule, produces a tailored list combining low-stock items, regular repeats, and forgotten staples.

**Example:**

```
User: What should I order this weekend?
Pantry: Based on the last 3 weeks, here's your usual + what's low:
        🛒 Likely low: milk, eggs, bread, onions
        🛒 Usual repeats: Greek yogurt, tomatoes, garlic
        🛒 Worth checking: you bought olive oil 3 weeks ago
        Format for: Instacart · Amazon Fresh · Plain text?
```

### 5.6 Expense Tracking

**What it does:** Aggregates grocery spend across all logged purchases. Breaks down by retailer, category, and time period. Flags anomalies.

**Why it matters:** Solves "where did the grocery money go" with zero extra work — it is a free byproduct of receipt ingestion.

**Example:**

```
User: how much did I spend on groceries this month?
Pantry: $487 across 11 orders (vs $412 last month, +18%).
        Biggest jump: snacks/drinks, +$38.
        Top retailers: Instacart ($246), Whole Foods ($131),
                       corner deli ($72), Trader Joe's ($38).
```

### 5.7 Nutrition Tracking — Optional, Off by Default

**What it does:** Banded calorie and macro estimates per logged meal, with a weekly trend summary. Observational only — no coaching, no goals, no nudges.

**Activation:** The user types `enable nutrition` or asks "can you track my calories?" Pantry explains the feature and its limitations before confirming. It is never mentioned during standard onboarding.

**Deactivation:** The user types `disable nutrition` at any time. All other features continue without interruption. Nutrition data is deleted on opt-out.

**When active, it always:**

- Shows a range, never a point estimate ("~550–700 kcal")
- Discloses that figures are estimates
- Stays out of the way of inventory and spending features entirely

**Why optional and off by default:** The core value proposition is inventory and spend. Nutrition is a power-user layer for a specific subset of users. Keeping it invisible by default protects the main trust loop from an under-validated feature, and removes any risk of nutrition shame as a churn driver.

**Example (when active):**

```
User: how was my eating this week?
Pantry: Rough estimate: ~1,800–2,300 kcal/day · ~55–80g protein/day.
        Bands are wide because portion estimation is fuzzy.
        Highest day: Saturday brunch + ice cream.
        Want suggestions to shift the protein band up?
```

---

## 6. Conversational UX

### 6.1 Channel strategy

**MVP: Telegram only.**

- No business-account verification process
- No per-message cost
- Rich UI primitives: inline keyboards, callback buttons, file uploads, in-place message editing
- ~20–30M US users — sufficient for a 50–100 household pilot

**V2: WhatsApp and Discord**, via per-channel adapters on a shared engine. The core (intent routing, parsing, inventory model) is channel-agnostic from day one. Adapters are thin.

WhatsApp is the priority V2 channel for reach, especially in diaspora households. Discord maps naturally to shared households via server-bot mode.

### 6.2 Per-channel capabilities

| Channel | Buttons | Inline edits | File handling | Proactive messaging |
|---|---|---|---|---|
| Telegram | Inline keyboards, unlimited, edit-in-place | Yes | Native, generous limits | Free, anytime |
| WhatsApp | Max 3 reply buttons, 20 chars each | No | Yes, no edit-in-place | Template-only outside 24h window; per-message cost |
| Discord | Up to 25 buttons, edit-in-place | Yes | Native | Free in server; DM rate-limited |

Screenshot sending works identically across all three channels — the image is sent as a file; parsing is server-side. There is no channel-specific capture setup.

WhatsApp's edit limitations mean that line-item correction flows must degrade gracefully to discard-and-resend. This is a design constraint, not a blocker.

### 6.3 Onboarding (target: under 90 seconds)

```
Pantry: Hi! I'm Pantry. I'll help you keep track of groceries and spending.
        To start, send me one of:
        1️⃣ A screenshot of your last Instacart or Amazon Fresh order
        2️⃣ A photo of a grocery receipt
        3️⃣ A list of what's in your fridge right now

        Or type skip and we'll learn as you go.
```

Nutrition is not mentioned in onboarding.

### 6.4 Sample interactions

**Adding groceries by text:**

```
User: got a loaf of sourdough, a block of cheddar, half a pound of tomatoes
Pantry: Added. 🍞 Sourdough +1, 🧀 Cheddar +1 block, 🍅 Tomatoes +½ lb.
        Where from?
User: Trader Joe's
Pantry: Got it. Want me to estimate the bill or did you save the receipt?
```

**Logging a meal:**

```
User: dinner — pasta primavera, a big plate
Pantry: Logged. Deducted: pasta (~2 oz dry), zucchini (~½),
        bell pepper (~½), olive oil (~1 tbsp), parmesan (~1 oz). Sound right?
User: add a piece of garlic bread
Pantry: Updated.
```

**Receiving a proactive alert:**

```
Pantry (Wednesday 8am): ☕ You're ~1 day from running out of coffee beans.
                         Want me to add it to your next order?
User: add to weekend list
Pantry: Done. I'll include it in the Saturday draft.
```

### 6.5 UX principles

- **Always show what was understood.** Never silently mutate inventory. Always echo the change.
- **Undo is one word.** `undo` reverts the last inventory or consumption event.
- **Quiet by default.** Proactive messages are capped at ~3/week unless the user opts in to more.
- **Show uncertainty.** "I think you have ~6 eggs" beats "you have 6 eggs."
- **Nutrition is invisible unless activated.** No mentions, no prompts, no nudges toward it during normal use.
- **Channel-graceful degradation.** Every flow has a workable fallback for WhatsApp's constraints.

---

## 7. Intelligence Layer

### 7.1 Where AI earns its place

| Capability | Why AI is needed |
|---|---|
| Screenshot parsing | Vision + reasoning to map image line items to canonical inventory entries |
| Paper receipt OCR (V2) | Vision + reasoning on unstructured layouts |
| Meal → ingredient inference | "Chicken caesar wrap" → tortilla + chicken + romaine + dressing, with quantity bands |
| Item normalization | "Horizon organic 1%", "milk", "almond milk" → distinct canonical items |
| Intent routing | "I bought milk" vs "did I buy milk?" vs "remind me to buy milk" |
| Shopping list generation | Weighing recency, frequency, and seasonality per household |
| Nutrition band estimation (opt-in only) | Mapping vague portions to plausible kcal/macro ranges |

### 7.2 Where deterministic logic wins

| Capability | Approach |
|---|---|
| Run-out prediction | Rolling consumption rate + variance, gated by item predictability class |
| Spend roll-ups and anomaly flags | SQL aggregations + percentile thresholds |
| Reminder scheduling | Cron + per-item priority |
| Quantity arithmetic | Math |
| Weekly summaries | Templates |

### 7.3 Cost discipline

Every LLM call is latency, cost, and a non-zero risk of confident wrongness. The architecture uses a rule-based pipeline with LLM escape hatches at parsing and inference boundaries — not an agent loop running arithmetic.

Hard rules:

- Intent routing uses a classifier or pattern matching, not a model call.
- Canonical-item mappings are cached indefinitely per household.
- Screenshots are hashed on receipt; the same image is never parsed twice.
- The nutrition estimator is only invoked for users with the feature active.

---

## 8. Product Scope & Phasing

### 8.1 MVP — 8–10 weeks, Telegram, single-household pilot

**In scope:**

- Telegram bot integration
- Single household per thread
- Manual + chat-based inventory additions
- Receipt ingestion via in-app order confirmation screenshots (Instacart, Amazon Fresh, Walmart Grocery)
- Consumption logging with inventory deduction
- On-demand low-stock and shopping suggestion queries
- Spend roll-up by week, month, and retailer
- One scheduled proactive nudge per week (Sunday morning shopping draft), predictable items only
- Optional nutrition tracking, off by default, activated only by user request
- Internal eval set: 100 screenshots + 100 meal logs to baseline parsing accuracy

**Out of scope for MVP:**

- WhatsApp and Discord channels
- Paper receipt photo OCR
- PDF receipt parsing
- Multi-user shared households (data model is shared-ready; feature ships in V2)
- Cart pre-fill via retailer APIs (MVP outputs paste-able lists)
- Micro-nutrient tracking, nutrition goals, streaks
- Voice input, web dashboard

**Why this scope:** Telegram removes channel approval friction and per-message cost. Screenshot ingestion eliminates onboarding setup steps. Three online retailers cover the highest-frequency receipt surface for the target persona. Nutrition as an invisible default keeps the core trust loop — inventory and spend — clean and independently evaluable.

**Build estimate (one engineer, full-time):**

| Workstream | Eng-weeks |
|---|---|
| Telegram bot + intent routing | 1.5 |
| Inventory + spend data model (shared-household-ready) | 1.5 |
| Vision-based screenshot parser (3 retailers) + eval harness | 2.5 |
| Consumption logging (inventory deduction) | 1.0 |
| Optional nutrition band estimator | 0.5 |
| Replenishment predictor + proactive scheduler | 1.0 |
| Onboarding flow | 0.5 |
| Confirm / edit / undo flows | 0.5 |
| Logging, monitoring, eval pipeline | 1.0 |
| **Total** | **10.0** |

### 8.2 V2 — 6–8 weeks post-MVP

- WhatsApp channel (Meta Business verification + per-channel adapter + WhatsApp-graceful UX)
- Discord channel (server-bot mode, native shared-household support)
- Paper receipt photo OCR (Trader Joe's, Costco, Wegmans, corner stores)
- PDF receipt parsing (Costco delivery)
- Shared households (2–4 members; conflict resolution; per-member consumption attribution)
- Per-item rules ("always keep ≥½ gal milk", "never let coffee run out")
- Recipe suggestions from current inventory
- Spend categorization and budgets
- Cart pre-fill where retailer APIs allow

### 8.3 V3 and beyond

- Cross-platform price comparison
- Health insights from longer trend windows
- Meal planning with auto-cart generation
- Subscription auto-orders for staples
- Family-level intelligence and per-member patterns
- Voice-first interaction
- Spanish and Mandarin localization

---

## 9. Success Metrics

### 9.1 North-star

**Weekly active logging households (WALH)** — a household that logged at least one purchase and at least three consumption events in the past seven days. Best proxy for "the system is being used as intended."

### 9.2 Activation (first 14 days)

- ≥40% of new users complete at least one inventory add and one consumption log within 24 hours
- ≥30% reach "first proactive nudge accepted" within 14 days
- Median time-to-first-screenshot-sent: under 48 hours from onboarding

### 9.3 Engagement

- Median consumption logs per week per active user: ≥5
- Median screenshots forwarded per week per active user: ≥1.5
- ≥30% of weekly shopping suggestions result in a confirmed cart

### 9.4 Retention

- Week-4 retention: ≥30%
- Week-12 retention: ≥20%
- Users disabling proactive nudges: <15%

### 9.5 Trust & correctness

- **Ledger trust score:** In-product audit prompts ask "we said you have ~X of Y — was that right?" Target: ≥80% agreement at week 4.
- **Proactive nudge accuracy:** <20% of "you're running out" alerts rejected by the user as incorrect.
- **Screenshot parse accuracy:** ≥90% line-item correctness on the 100-screenshot eval set.
- **Nutrition band coverage (opt-in users):** ≥75% of the time, the user's self-corrected portion falls within the band shown.

### 9.6 Behavior change & value delivered

- Self-reported time saved on grocery planning: ≥30 min/week (week-4 survey)
- Spend visibility: ≥60% of active users can correctly recall last month's grocery total within 10% (week-6 survey)

### 9.7 Nutrition opt-in rate (observational)

Tracked but not used as a success or failure gate. Hypothesis: 10–20% of users activate within 30 days. Used to inform V2 investment in the nutrition layer.

### 9.8 Operational quality

- p95 response latency: <4s for screenshot parsing, <2s for queries
- Inventory ledger drift: measured at month 1 of pilot via audit prompts; actual number published

---

## 10. Risks & Mitigations

### 10.1 Technical

**Screenshot parsing on edge cases** — combo packs, regional brand names, weight vs count ambiguity, low-resolution or cropped images. Mitigation: MVP scoped to three well-structured sources; confirmation flow required before any mutation; user can always correct.

**Bursty-item prediction failures** — naive rolling average misfires on irregular consumption. Mitigation: proactive nudges fire only for items classified as predictable; bursty items shown on demand with an uncertainty marker.

**Cost per user** — vision model calls for screenshots cost more than text-only parsing. Mitigation: image-hash caching prevents re-parsing the same screenshot; nutrition estimator only runs for opted-in users. See Appendix B.

**WhatsApp Business API constraints (V2)** — outbound proactive messages outside a 24-hour customer-initiated window require approved templates. Mitigation: MVP avoids this entirely; V2 batches nudges into template-compatible formats.

### 10.2 UX

**Notification fatigue** — proactive messages become noise. Mitigation: hard cap of ~3/week in MVP, user-tunable, frequency decays on non-engagement.

**Trust collapse on a wrong inventory state** — one silent bad update does more damage than ten asked confirmations. Mitigation: always express uncertainty; one-word undo; ledger trust score tracked as a primary metric.

**Nutrition shame** — contained by making the feature invisible and opt-in. Users who don't want it never see it.

### 10.3 Adoption

**Channel-market fit** — Telegram has 20–30M US users vs WhatsApp's 80–100M. Mitigation: pilot will determine whether Telegram is a viable wedge. WhatsApp and Discord in V2 widen the funnel substantially.

**The "tried it for a week" pattern** — the first screenshot sent must produce a visibly correct, useful inventory state. This is the most important UX moment in the product.

**Multi-user households** — pilot is deliberately recruited from single-shopper households to avoid confounding retention signals. Multi-shopper beta before any growth investment.

### 10.4 Privacy & compliance

**Screenshot data sensitivity** — screenshots contain home addresses, payment last-4, full names, and item details. Mitigation: at-rest encryption; raw screenshot content retained 12 months maximum; immediate purge on user request.

**Messenger encryption posture** — Telegram (MVP) is server-side encrypted in transit, not end-to-end. WhatsApp Business API (V2) messages are not end-to-end encrypted. Both are disclosed plainly at onboarding for their respective channels.

**CCPA:** Data export and deletion endpoints live from MVP. User-readable data inventory available on request.

**Nutrition data:** Treated as sensitive regardless of HIPAA applicability. No third-party sharing. Not used in any cross-user model training. Deleted immediately on opt-out.

### 10.5 Business & strategic

**Platform dependence** — multi-channel from V2 is the primary mitigation. SMS evaluated as a future fallback.

**Incumbent risk** — addressed in §12.

---

## 11. Key Product Decisions

### 11.1 User confirmation before inventory mutation

Pantry requires explicit confirmation before applying any inventory change in MVP. Auto-apply is a V2 opt-in. A trustworthy ledger is the foundation. One silent wrong update destroys more trust than ten asked confirmations.

### 11.2 Accepting drift in exchange for low friction

Pantry does not ask users to weigh portions or scan barcodes. Inventory is a probabilistic model. Drift is measured and published. Precision is the enemy of adherence.

### 11.3 LLMs at the boundaries, deterministic everywhere else

Every LLM call is latency, cost, and a non-zero risk of wrong confidence. LLMs are used for parsing and inference. Everything else — prediction, aggregation, scheduling, arithmetic — is deterministic. See §7.3.

### 11.4 Single household at MVP, shared-ready data model

Shared households introduce auth, conflict resolution, and notification routing — all of which delay validation of the core loop. The data model is designed for sharing from day one; the feature ships in V2. Pilot users are recruited from single-shopper households to avoid biasing retention numbers.

### 11.5 Screenshot over email forwarding for receipt capture

Email forwarding requires a one-time inbox-filter setup during onboarding — real friction at the moment when a new user has delivered the least value. Screenshot forwarding is a zero-setup gesture. Vision parsing covers the same high-frequency retailers. The higher per-parse cost of vision models is mitigated by image-hash caching.

### 11.6 Proactive nudges kept scarce

≤3 proactive messages per week, only for predictability-classified items. Proactive alerts are the most powerful and most dangerous feature. The right to expand frequency is earned through accuracy, not assumed.

### 11.7 Nutrition as a fully invisible default

The core product is inventory and spend. Nutrition is a power-user add-on. Keeping it invisible by default means the main trust loop can be evaluated cleanly, and churn from nutrition-related friction is structurally impossible for users who never activate it.

### 11.8 Telegram first, shared engine from day one

The engine is channel-agnostic from the start. Telegram is chosen for MVP because it offers the lowest risk, lowest cost, and richest UI primitives for a pilot. WhatsApp and Discord ship in V2 as adapter additions, not rewrites.

---

## 12. Competitive Defensibility

### 12.1 Likely competitors at scale

**Instacart, Amazon Fresh, Walmart** — they already have receipts and the buyer relationship. Their structural disadvantage is that they only see their own basket. Building a cross-retailer ledger is against their incentives.

**MyFitnessPal, WHOOP, Apple Health** — could add a grocery and spend layer. Structurally weak at receipt parsing and household sharing; strong on nutrition trust.

**New entrants** — most likely from the consumer AI wave. The moat is built before they arrive, not after.

### 12.2 Where the moat comes from

**Cross-retailer ledger** — no retailer will ever build this. A user with 18 months of cross-retailer purchase history has a structural reason not to leave that Instacart cannot replicate. This is the defensibility thesis.

**Personalization depth** — canonical-item normalization, per-household portion calibration, learned brand preferences. These compound over months. Leaving means starting over.

**Affiliate distribution** — a pre-built cart export that converts well becomes a revenue stream that retailers may eventually want to integrate or acquire.

**Brand trust** — slow to build, but real. Being visibly the non-retailer aligned with the user's interests is a distinct position.

### 12.3 What is not a moat

- "We have AI." Everyone does.
- "Our UX is better." Subjective and copyable.
- "Network effects." There are none in single-household consumer use.

### 12.4 Strategic priority

Expand retailer breadth before channel breadth if forced to choose. Cross-retailer history is the durable asset. Paper-receipt OCR in V2 extends that story further.

---

## 13. Failure & Recovery Design

### 13.1 Failure modes and recovery

| Failure | Likelihood | User impact | Recovery |
|---|---|---|---|
| Wrong inventory quantity | High | Plans dinner around items not actually there | `undo` reverts last write; weekly audit prompt asks user to confirm 5 items |
| Misparsed screenshot line item | Medium | Item entered under wrong canonical entry | Confirmation flow catches most cases; `correct {item}` patches any entry; corrections update the household's canonical mapping |
| Screenshot too blurry or cropped to parse | Low–medium | Items not captured | Pantry flags the issue and asks the user to resend or type items manually; never silently skips |
| Wrong proactive nudge | Medium–high early, declines with calibration | Nudge fatigue, trust erosion | User reply "no I'm not" reduces confidence on that item's predictor; three wrong nudges disables the predictor until re-anchored by a fresh receipt |
| Wrong nutrition band (opt-in users) | High by design | User loses confidence in nutrition feature | Bands are sized for ~75% coverage; user can refine portions to tighten; weekly summary always shows a range, never a point |
| Misrouted intent | Low–medium | Breaks flow | Echo-back gives immediate signal; "that wasn't right" resets the interaction |
| Cost spike from a single heavy user | Low | Unit economics break | Per-user rate limit at 50 inbound messages/hour with a friendly throttle message |

### 13.2 Recovery primitives

- `undo` — reverts the last inventory or consumption event
- `correct {item} {correction}` — patches a specific inventory entry
- `audit` — Pantry asks the user to confirm 5 items; updates anything wrong
- `quiet 7d` — silences proactive nudges for a week
- `enable nutrition` / `disable nutrition` — toggles the nutrition layer with no side effects
- `delete everything` — full data purge, no confirmation loop

### 13.3 The principle

Every failure mode has a one-message recovery. The friction to correct must be lower than the friction to give up.

---

## 14. Future Opportunities

### 14.1 Product expansion

- **Recipe layer** — "Here are 3 dinners you can cook with what you have right now."
- **Household intelligence** — per-member consumption patterns, kids' SKUs, shared budgets.
- **Meal planning + auto-cart** — a weekly plan that builds the order automatically against inventory, budget, and nutrition targets.
- **Health coaching (opt-in, premium)** — a real coaching tier built on top of the passive nutrition layer.

### 14.2 Integrations

- Cart pre-fill via retailer APIs (Instacart, Amazon Fresh, Walmart)
- Smart kitchen devices (smart fridges, scales) — enhancements, never requirements
- Calendar (Google Calendar, iCal) — "You have 4 dinners at home this week"
- Fitness apps (Strava, Apple Health, Whoop) — calories-out complement
- Personal finance apps (Copilot, Monarch, Splitwise) — auto-share grocery splits

### 14.3 Monetization

- **Freemium** — core inventory and spend free; paid tier ($9.99/month or $79/year) for advanced nutrition, recipe planning, multi-member households, and price-comparison alerts.
- **Affiliate revenue** — commission on orders placed via Pantry-generated carts.
- **Premium analytics** — annual household spending report.
- **B2B (long-horizon)** — anonymized aggregate grocery demand data, only after scale and a clean privacy posture.

### 14.4 Long-horizon thesis

Groceries are the wedge. The same architecture applies to medicines, household supplies, and family logistics. The ceiling is a chat-native operating system for the US household.

---

## Appendix A — Open Questions

1. **Pilot cohort representativeness.** If only Telegram-power-users sign up, retention numbers won't transfer to WhatsApp and Discord users in V2. Requires deliberate recruiting outside the Telegram-native demographic.

2. **Screenshot quality distribution.** What percentage of user-sent screenshots are parseable without manual correction? Target: ≥85% clean-parse rate. Measured in pilot before scaling.

3. **Screenshot data storage.** Screenshots contain more PII than structured order data (visible addresses, payment details, item images). 12-month default retention needs legal review for CCPA edge cases.

4. **Shared household UX per channel.** Telegram has no native shared-server concept. WhatsApp groups are messy. Each V2 channel needs its own shared-household UX design.

5. **Paper receipt gap severity.** Costco and Trader Joe's are significant in-person spend categories for the target persona. Whether the absence of paper-receipt OCR is product-blocking will be measured in pilot.

6. **Nutrition opt-in rate.** Actual rate (hypothesis: 10–20% within 30 days) determines whether to invest further in the nutrition layer in V2 or deprioritize it.

---

## Appendix B — Unit Economics

### B.1 MVP (Telegram, single household)

| Cost line | Per household per month |
|---|---|
| Telegram bot messaging | $0.00 |
| LLM inference — text (intent routing, meal parsing, suggestions; ~100–180 calls/mo) | $0.30–$0.90 |
| LLM inference — vision (screenshot parsing; ~12–20 screenshots/mo, cached by image hash) | $0.40–$0.90 |
| Storage + infrastructure (allocated) | $0.10–$0.20 |
| Monitoring and eval pipeline (allocated across 100-household pilot) | $0.15 |
| **MVP COGS** | **~$0.95–$2.15/household/month** |

Vision parsing costs more per call than text-only parsing. Offset by image-hash caching (the same screenshot is never parsed twice) and the elimination of email-forwarding infrastructure.

### B.2 V2 (WhatsApp added)

| Cost line | Per household per month |
|---|---|
| WhatsApp Business API messaging (~30 inbound + 30 outbound) | $1.50–$3.00 |
| LLM inference — text | $0.30–$0.90 |
| LLM inference — vision (screenshots + paper receipts) | $0.50–$1.20 |
| Storage + infrastructure | $0.10–$0.20 |
| Monitoring | $0.15 |
| **V2 WhatsApp COGS** | **~$2.55–$5.45/household/month** |

### B.3 Pricing implications

The free tier is viable on Telegram at moderate scale (~$1–$2/household COGS). WhatsApp's messaging costs make the free tier significantly tighter — a ≥30% paid conversion rate at $9.99/month, or message volume caps for free users, is required to make the economics work.

### B.4 What pilot data replaces

The numbers above are estimates. Pilot will produce actual per-household message volume, model call distribution (text vs vision), screenshot re-send rate, and per-channel cost. Those numbers replace these estimates before any growth investment.