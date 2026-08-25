# Product ↔ SC Visibility Loop — Scope & Gap Analysis

**Author:** Banke Balogun (Solutions Consulting)
**Date:** 2026-08-25
**Status:** Draft for scoping / review with Ankit + Product Ops (Noelle)

---

## TL;DR

The goal is a two-way visibility loop:

- **Product → SC:** SC reliably learns when a feature hits alpha/beta, what to ask Product, and how to position it for Sales Directors (SDs).
- **SC → Product:** Product sees what SC produces off each release (discovery questions, positioning notes) *and* knows this SC tracking process exists at all.

The good news after mapping the current state: **most of the plumbing you need already exists.** Product already runs a commit bot, a weekly alpha/beta digest, per-feature Q&A channels, a daily Q&A→feature-guide scraper, and a Builders Roadmap that is the single source of truth. The build is less "stand up new infrastructure" and more "tap existing rails + add the two SC-specific artifacts (discovery questions, positioning notes) + agree the handshakes with Product."

**One thing in the proposal is now out of date:** `#product-releases` was archived on 2026-06-26. See "Current-state map" below — the live equivalents are different channels, though the underlying data source (the Builders Roadmap commit) is unchanged.

---

## Current-state map (what already exists)

| System | What it is | Owner | Relevance to this project |
|---|---|---|---|
| **Builders Roadmap** (Notion DB `27fc967b…`) | Single source of truth for feature stage (Discovery / Alpha / Beta / GA). PMs write to it via the `/feature-commit` Claude skill. | Product Ops | The upstream trigger for everything. SC should read *from here*, not from a hand-maintained list. |
| **`/feature-guide` + `/feature-commit` Claude skills** | PMs generate the feature guide and commit the feature; output is linked on the Builders Roadmap. | Product | Feature guide is the canonical per-feature doc SC links out to. |
| **Feature guide structure** | Every guide has 3 sections: **Partner-facing**, **Internal-only**, **Q&A**. | Product | The Q&A section is auto-updated (see scraper below). SC's discovery questions/positioning could attach here *or* live in an SC tab — a key design decision. |
| **Commit bot** (Slack bot `U00`) | On PM commit, auto-posts a formatted "Woohoo! X committed Y" card (PM, GA month, build required?, build-guide linked?, Loom?, feature-page link, "ask X in thread"). | Product Ops automation | This is the exact notification mechanism you want to "mirror." It already exists — the question is routing it to SC. |
| **`#builders-announcements`** (`CBHMTN95F`) + **`#gtm-team`** (`C04A32BUJ0K`) | Weekly "bite-sized builder update" with a **Release Hub** section: features live/entering Alpha & Beta this week, each linking its feature page and per-feature channel. Posted by Noelle. | Product Ops | This is the **live** weekly alpha/beta feed (the role `#product-releases` used to play). |
| **Per-feature `#alpha-[name]` channels** | e.g. `#alpha-pre-visit-summary` (`C0ABK2X947M`), `#alpha-inpatient-notes-cdi` (`C0B8CUE0G93`). Where feature-specific Q&A happens during alpha/beta. | Product / PX | Where SC questions should be asked — and where SC-visible-to-Product output can land. |
| **`#ask-product`** (`C028LMY3EAD`) | Q&A routing for **GA** features. | Product | GA equivalent of the alpha channels. |
| **Daily Q&A scraper** | "A Slack automation scrapes the appropriate channels daily and reflects any Q&A back into the relevant feature guides." (per *[NEW] GA Release Process*) | Product Ops | **Big deal for the reverse loop:** questions SC asks in `#alpha-[name]` / `#ask-product` already flow back into the feature guide Q&A automatically. |
| **Weekly Alpha/Beta tracker** (Notion `34ac967b…9d92ee9`) | Self-serve page: inline **linked/filtered views of the Builders Roadmap** ("Alpha next week", "Beta this week"). | Product Ops | This is the exact pattern SC's "Product Releases" tab should copy — a filtered view of the roadmap, not a duplicated list. |
| **Product Release Information page** (Notion `82ec967b…`) | Refreshed Product-owned hub with tabs: current release, roadmap, resources, trainings; links all feature guides. | Product / PX | Product's home for this. SC's tab should link out to it, not re-create it. |
| **Preview Partner Feature Release SOP** (Notion `33bc967b…`) | The weekly alpha/beta cadence: PM commits Thu → PX assets Fri → Demo Office Hours Mon → comms Tue → live Thu. | PX Ops / Innovation Lab | Defines the calendar SC's process must slot into. |
| **`#innovation-lab-preview-partner`** | Channel named in the Preview Partner SOP; hub for preview-partner release activity. | Innovation Lab | Candidate home for the step-4 "this process exists" heads-up. |
| **SC channels** | `#ask-solutionsconsulting` (`C07RYLYPDGF`), `#sc-ticket-tracking` (`C06QXSV9THN`). | SC (Ankit) | Candidate targets for the SC-facing notification (or a dedicated SC channel — see Open Decisions). |

### ⚠️ Correction to the proposal's assumptions

- **`#product-releases` (`C01E2BY3VU0`) is archived (2026-06-26).** Reason given: "not broadly used." So "mirror what already happens in #product-releases" describes a channel that no longer receives these posts. The live sources are the **commit bot** + **`#builders-announcements`/`#gtm-team` weekly Release Hub** + **per-feature `#alpha-[name]` channels**. The underlying trigger (Builders Roadmap commit) is unchanged, so the intent still holds — just re-point the source.
- **Stale doc to watch:** the *[NEW] GA Release Process* page (last edited 8/18) still says commit updates post to `#product-releases`. That line is now inconsistent with the archive. Worth confirming with Product Ops where the commit bot posts today before wiring SC to it.

---

## The build, component by component

### Step 1 — Slack notification to SC when a feature hits alpha/beta

**Reframed:** don't build a parallel channel; tap the existing trigger.

**Option A — Process-only (fastest, ~hours):** SC joins `#builders-announcements` (or `#gtm-team`) and the relevant `#alpha-[name]` channels; one SC owner skims the weekly Release Hub and drops a short SC-flavored summary into the SC channel. Zero engineering; relies on a person.

**Option B — SC-owned automation (recommended target, ~1–2 wk eng or a Claude/Zapier/Slack-workflow build):** A job reads the Builders Roadmap filtered view (Alpha next week / Beta this week) and posts a digest to the SC channel with: feature, stage, PM, feature-guide link, per-feature channel link, and a templated "SC actions" nudge. Because it reads the roadmap directly, it's not dependent on Product's bot config.

**Option C — Extend Product's commit bot (lowest marginal effort *if Product agrees*):** Ask Product Ops to add the SC channel as an additional destination for the commit bot. Near-zero build for SC, but it's **not SC's to change** — needs Noelle/Product Ops buy-in and puts SC at the mercy of that bot's roadmap.

> **Recommendation:** Start with A this week; build B as the durable version. Treat C as a "nice to have" to negotiate with Product Ops.

**Dependencies:** target SC channel decided; access to the Builders Roadmap view; whichever automation platform SC is allowed to use.

---

### Step 2 — "Product Releases" tab on the SC Notion page

Add under **Resources** on the Solutions Consulting page (`26fc967b…`). Two parts:

**2a. The release list — reuse, don't rebuild.** Mirror the *Weekly Alpha/Beta tracker* pattern: an **inline linked view of the Builders Roadmap DB**, filtered to Alpha/Beta, showing feature name + stage + a link to the existing feature guide. This auto-updates and never duplicates feature-guide content. Low effort (~a few hours in Notion), no maintenance drift.

**2b. The two SC-specific artifacts (the actual new content):**
- **Discovery / qualifying questions** SC should ask Product about each release.
- **Sales positioning notes:** how to frame for SDs, likely objections, competitive angle.

Design options for where 2b lives:
- **(i) Sub-page per feature under the SC tab**, linked from the roadmap view. Keeps SC content SC-owned and editable; clean separation from Product's guide.
- **(ii) Added properties/columns** on an SC-side database keyed to each feature.
- **(iii) Contributed into the feature guide's Internal-only section.** Maximizes Product visibility (see Step 3) but puts SC content in a Product-owned doc.

> **Recommendation:** (i) — SC sub-pages — as the system of record, with a **lightweight template** (Discovery Qs / Positioning / Objections / Competitive) so entries are consistent. Then *sync a pointer or excerpt* to Product per Step 3, rather than authoring directly in Product's doc.

**The real cost here is content, not construction.** Someone in SC has to actually write good discovery questions and positioning per release, every week. That's the recurring load — budget for it explicitly (see Gaps).

---

### Step 3 — Visibility back to Product on SC's release-specific output

You already have a rail: the **daily Q&A scraper** pulls from `#alpha-[name]` / `#ask-product` into the feature guide Q&A. So:

- **Discovery/qualifying questions:** if SC asks them in the feature's `#alpha-[name]` channel (alpha/beta) or `#ask-product` (GA), they **automatically** surface in the feature guide Q&A where Product sees them. This is the cheapest, highest-fidelity half of the reverse loop and needs almost no build — just the discipline to ask in-channel rather than in DMs. (The FAQ knowledge base in this repo already notes SC's habit of asking Product in DMs — those never make it back. This fixes that.)
- **Positioning notes / competitive angle / objection handling:** these are *not* Q&A and shouldn't be dumped raw into a Product channel (noise, and some competitive framing isn't for a broad channel). Better: post a **short structured "SC POV on this release" note** into the `#alpha-[name]` channel or link the SC sub-page, inviting Product to correct anything off-base. Optionally sync a trimmed version into the feature guide's Q&A/Internal section.

**Dependency / decision:** confirm the scraper's channel list and format so SC's posts are actually captured (and aren't misfiled). Confirm with Product what belongs in-channel vs. kept SC-internal.

> **Recommendation:** questions → ask in the existing per-feature channel (free reverse loop). Positioning → SC sub-page + a one-paragraph "SC POV" note dropped in the feature channel for correction.

---

### Step 4 — Tell Product this SC process exists

One-time + light recurring. Two low-effort vehicles, do both:
- **One-time heads-up** in `#innovation-lab-preview-partner` (and/or `#gtm-team`) explaining the three mechanisms: SC Slack notification, SC Notion tab, and the feedback loop — so Product isn't surprised when SC's questions/POV start appearing in `#alpha-[name]` channels.
- **Durable note** added to the Product release resources (e.g. a short "SC-side tracking" blurb on the Product Release Information page or the 26.05 Release Enablement resources), linking the SC tab.

**Dependency:** a named Product/Innovation-Lab counterpart (Noelle is the natural owner given she owns the cadence + archived the old channel). Get their sign-off on the reverse-loop posts before broadcasting.

---

## Gaps & risks you're missing

1. **Your anchor channel is gone.** `#product-releases` is archived; re-point Step 1 to the live sources (above). Confirm where the commit bot posts *today*.
2. **This is a content commitment, not a tooling project.** The tabs and automations are the easy 20%. The 80% is *writing* discovery questions + positioning for every alpha/beta feature, weekly, forever. Alpha/beta volume is high — the 6/15 and 7/1 builder updates each listed ~7+ features in flight. Without a named owner and a realistic cadence (e.g. "positioning only for features SC deems competitively relevant"), this dies in month two. **Decide the triage rule up front:** all features, or only sales-relevant ones?
3. **Timing vs. the release calendar.** PMs commit Thursday; features go live the following Thursday; Demo Office Hours are Monday. SC's discovery questions are most useful *before* Demo Office Hours (so SC can ask them live) — not after go-live. Wire Step 1 to fire on **commit (Thu)**, not go-live, to give SC a working window.
4. **Alpha/beta is Preview-Partner-gated.** Early access is limited to Preview Partners (with a rare exception process). Positioning "how to sell this to SDs" for an alpha feature must carry a **maturity/availability caveat** so SDs don't over-promise unreleased features — this mirrors the existing RFP guidance in the SC FAQ ("no specific dates or commitments"). Bake a disclaimer into the positioning template.
5. **Ownership & permissions of the reverse loop.** Posting SC content into Product-owned channels/guides needs Product's blessing (Step 4 is partly to earn it). Also confirm SC write-access to feature guides if you choose option 2b(iii).
6. **Duplication risk with Product's own hub.** Product already has a refreshed Release Information page with tabs and feature guides. Keep SC's tab strictly to (a) a filtered roadmap view and (b) the two SC-only artifacts; link out for everything else, exactly as the proposal intends. Re-check this quarterly so it doesn't drift into a parallel copy.
7. **Competitive/sensitive content in shared channels.** Some positioning (competitive angle, objection handling) may not be appropriate to broadcast in a wide Product/Preview-Partner channel. Separate "questions for Product" (share freely) from "internal sales positioning" (SC-controlled, share selectively).
8. **Single point of failure.** If one SC person owns the digest + content, PTO breaks the loop. Define a backup and put the template + checklist somewhere durable (this repo / the SC Notion page).
9. **Measuring whether it works.** Add a simple success signal (e.g., # releases with SC discovery Qs asked pre-Demo-Office-Hours; # positioning notes used by SDs; Product corrections logged). Otherwise you can't defend the time investment.
10. **GA, not just alpha/beta.** The proposal focuses on alpha/beta, but SDs sell GA. Decide whether the tab also tracks GA (source: monthly Builder newsletter + `#ask-product`) or explicitly scopes to alpha/beta only.

---

## Open decisions (need your input)

1. **SC notification target:** dedicated SC channel, or an existing one (`#ask-solutionsconsulting` / a private SC channel)?
2. **Triage rule:** cover *every* alpha/beta feature, or only sales-relevant ones?
3. **Where SC content lives:** SC sub-pages (recommended) vs. contributed into Product's feature guide Internal section.
4. **Automation platform SC is allowed to use** for Step 1 Option B (Slack Workflow Builder / Zapier / a scheduled Claude job / eng ticket).
5. **Product counterpart** who signs off on the reverse loop (recommend Noelle DiClemente, Product Ops).
6. **Scope:** alpha/beta only, or include GA?

---

## Recommended phasing

**Phase 0 — Align (this week).** Confirm with Product Ops (Noelle): where the commit bot posts today, the scraper's channel list, and blessing for SC to post questions/POV in `#alpha-[name]`. This is Step 4's one-time heads-up, done first so nothing surprises Product.

**Phase 1 — MVP, mostly process (1–2 weeks).**
- SC joins `#builders-announcements` + relevant `#alpha-[name]` channels.
- Create the SC "Product Releases" tab: a filtered Builders Roadmap view + an SC sub-page **template** (Discovery Qs / Positioning / Objections / Competitive, with availability caveat).
- Start the discipline: ask discovery questions in-channel (free reverse loop); publish positioning to the SC sub-page and drop a one-paragraph "SC POV" in the feature channel.
- One SC owner writes a weekly SC summary post in the SC channel off the Release Hub.

**Phase 2 — Automate (2–4 weeks).** Replace the manual weekly summary with an SC-owned job reading the roadmap view and posting the digest on commit (Thursday). Add the success metrics.

**Phase 3 — Institutionalize.** Add SC's process to the SC SOP set (alongside RFP/InfoSec/Solution Design SOPs), define backup owner, and revisit duplication with Product's hub quarterly.

---

*Sources: Solutions Consulting Notion page; Preview Partner Feature Release SOP; [NEW] GA Release Process; 26.05 Product Release Enablement notes; Weekly Alpha/Beta tracker; #product-releases, #builders-announcements Slack history. Channel IDs current as of 2026-08-25.*
