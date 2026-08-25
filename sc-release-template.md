# SC Release Enablement — Sub-Page Template + Worked Example

This file has two parts:

1. **The template** — copy this per feature into an SC sub-page under the "Product Releases" tab.
2. **A worked example** — the template filled in for a real, current feature (Pre-Visit Summary), so the level of detail is clear.

The template deliberately does **not** duplicate the feature guide. It links out to it and adds only the two SC-specific things the guide doesn't cover: **discovery/qualifying questions** and **sales positioning**.

---

## PART 1 — TEMPLATE (copy per feature)

> **How to use:** Fill this in when a feature hits alpha/beta commit (Thursday). Aim to have the Discovery Questions done *before* Monday Demo Office Hours so you can ask them live. Positioning can follow once you've seen the feature. Keep it short — this is a cheat sheet, not a doc.

### `[Feature Name]`

| | |
|---|---|
| **Stage** | Alpha / Beta / GA (+ date) |
| **Feature guide** | `[link to the PM's feature guide — source of truth]` |
| **Per-feature Slack channel** | `#alpha-[name]` (where SC asks Qs + drops SC POV) |
| **PM** | `[name]` |
| **Surfaces / connections** | e.g. Inside / Integrated / Copy-paste; Desktop / Mobile / Haiku |
| **Availability today** | Preview Partners only? Build required? Opt-in vs default-on? |
| **SC relevance** | ⭐ High / Med / Low — is this something SDs will sell on soon? |

**One-line (SC framing):** _One sentence a Sales Director could repeat._

---

#### 🔎 Discovery / qualifying questions for Product
_What SC needs to know that the guide doesn't answer — ask these in `#alpha-[name]` so they auto-flow back into the feature guide Q&A._
- …
- …
- …

#### 🎯 Sales positioning (for Sales Directors)
> ⚠️ **Maturity caveat (always include for alpha/beta):** This feature is in [alpha/beta] and limited to Preview Partners. Do not commit dates or availability to prospects — frame as direction, not a dated promise. (Mirrors SC's standard RFP guidance.)

- **The frame:** _How to introduce it in one or two sentences._
- **Who it's for:** _Buyer/persona/specialty/care setting where it lands hardest._
- **Value / ROI angle:** _The business case, ideally quantified or displacement-based._

#### 🥊 Likely objections & responses
| Objection | Response |
|---|---|
| … | … |

#### ⚔️ Competitive angle
- _Who this competes with, and the wedge._

#### 📌 Known limitations SDs should not over-promise
- _Straight from the guide's "Known Limitations" — the traps._

#### 💬 SC POV shared back to Product
- Posted in `#alpha-[name]` on `[date]`: `[link]` — _one-line of what we said / any correction from Product._

---

## PART 2 — WORKED EXAMPLE (filled in)

### Pre-Visit Summary (Inside)

| | |
|---|---|
| **Stage** | **Beta** (Alpha 6/18 → Beta 7/30 → GA target 8/25). Currently high GA risk — monitor. |
| **Feature guide** | [Pre-Visit Summary (Inside)](https://app.notion.com/p/281c967bdf0980bbba33e903cf837568) |
| **Per-feature Slack channel** | `#alpha-pre-visit-summary` |
| **PM** | See feature guide (Precharting pod) |
| **Surfaces / connections** | Inside + Integrated; Desktop (Hyperspace), Native Mobile, Haiku, notes.abridge.com |
| **Availability today** | Build required (Pinned Tab build + SMART on FHIR v1.3); orgs must be opted into Sensitive Note features. Default-on with exceptions. |
| **SC relevance** | ⭐ **High** — clean scribe-displacement ROI story; sells well to buyers already on Abridge. |

**One-line (SC framing):** _Abridge now prepares the clinician before the visit — a 30-second summary of what's changed since the last encounter — turning hours of chart-diving (and scribe precharting spend) into a capability every provider gets on every visit._

---

#### 🔎 Discovery / qualifying questions for Product
_(ask in `#alpha-pre-visit-summary`)_
- What's the current minimum bar for a prospect to see this live — must they be a Preview Partner, on SMART on FHIR v1.3, **and** have the Pinned Tab build done? What's the realistic lead time to get a non-preview org there?
- Where did the **opt-in vs. default-on** decision land, and does that change how I position rollout effort to a buyer?
- What's the guidance on **API cost for Epic-hosted customers** (flagged as a commercial GA blocker) — is there a cost story I need to pre-empt with buyers?
- For a prospect displacing **Augmedix/human scribes**, is there an approved ROI/quant framing (per-provider hours, cost offset) I can use?
- Care Everywhere / Happy Together Notes dependency — what should I confirm about a prospect's Epic config before I promise external-records coverage?

#### 🎯 Sales positioning (for Sales Directors)
> ⚠️ **Maturity caveat:** In Beta, Preview Partners only, GA not yet confirmed. Position as near-term direction, not a dated commitment.

- **The frame:** "You already trust Abridge to document the visit — now it prepares you *for* the visit. A 30-second glance surfaces what's changed since last time, so clinicians walk in informed instead of chart-diving."
- **Who it's for:** Outpatient clinicians with longitudinal/complex panels; systems currently paying for **human scribes** or **Augmedix-style precharting**; specialties where interval history matters (primary care, specialty follow-ups).
- **Value / ROI angle:** Precharting is **1–4 hrs/provider/week** of manual EHR work. For orgs staffing scribes for precharting, this converts a recurring per-provider staffing cost into an included capability at no added operational cost. Buyer quote to echo: _"Precharting is the main thing my human scribe does for me."_ (UCSF urologist)

#### 🥊 Likely objections & responses
| Objection | Response |
|---|---|
| "Is it accurate / will it miss things?" | Fails safe: shows any section it can populate, leaves the rest blank rather than guessing; LinkedEvidence lets clinicians hover to see the source. Retention is running ~85% in Beta — clinicians keep using it. |
| "Will this slow clinicians down?" | First summary per patient takes 10–60s to generate; every subsequent one is instant. One-time "show pre-visit summary" click, then auto-generates. |
| "Does it pull records from outside our system?" | Only what's downloaded locally in Epic (incl. Happy Together Notes). Care Everywhere records that were only *viewed*, not downloaded, aren't captured — confirm their config. |
| "What about MyChart messages?" | Not captured today — Epic API limitation, actively being pursued. Don't promise it. |

#### ⚔️ Competitive angle
- Direct wedge against **human scribes / Augmedix precharting**: same job, every visit, no staffing dependency. Strongest where a system is already paying for precharting labor and looking to consolidate on Abridge.

#### 📌 Known limitations SDs should not over-promise
- **MyChart messages** not included (Epic API limitation).
- **Care Everywhere** notes only if downloaded locally (Happy Together) — under investigation.
- **Radiology reports & procedures** not included in chart data today.
- Requires **Pinned Tab build + SMART on FHIR v1.3** — not instant for a brand-new org.

#### 💬 SC POV shared back to Product
- _e.g._ Posted in `#alpha-pre-visit-summary` on `[date]`: "SC positioning this as scribe-displacement for buyers already on Abridge — flagging so Product can correct the ROI framing if off-base." `[link]`

---

*Feature details sourced from the Pre-Visit Summary (Inside) feature guide and Builders Roadmap, current as of 2026-08-25.*
