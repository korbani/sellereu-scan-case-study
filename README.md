# SEU Scan — Public Case Study

A personal lab project built end-to-end: a **Chrome extension** that audits amazon.de listings for German compliance (GPSR / LUCID / WEEE), keyword coverage and PPC risk.

> **Note:** the source code is **private**. This repo is the public case study — problem, approach, scope, screenshots, and lessons learned — published for portfolio review.

🌐 **Live interactive demo:** [korbani.de/portfolio/seu-scan](https://korbani.de/portfolio/seu-scan)

---

## At a glance

| | |
|---|---|
| **Built by** | Solo — product, code, design, compliance research |
| **Tech stack** | Chrome Manifest V3 · Side Panel API · React 18 · TypeScript · Tailwind |
| **Status** | Internal beta — used to audit live amazon.de listings |
| **Why it exists** | Built initially to solve my own compliance overhead on a side e-commerce project; kept building because the German marketplace lacks a single tool that combines listing audit + GPSR + keywords + PPC waste in one view |
| **Public assets** | This case study + [demo on korbani.de](https://korbani.de/portfolio/seu-scan) |

---

## Problem

For amazon.de sellers, four operational pain points compound:

1. **GPSR (EU Reg. 2023/988)** — in force since 13 Dec 2024. Non-compliant listings risk takedown. The German marketplace has stricter enforcement than other EU markets.
2. **Keyword gaps** — sellers often optimise to English-translated keywords, missing high-volume German colloquial terms.
3. **PPC spend leakage** — small accounts (<€10k/mo spend) rarely run weekly search-term audits, leading to 15–30 % wasted spend on irrelevant queries.
4. **No single audit view** — sellers run 3–4 tools to get a complete picture, none of which talk to each other.

SEU Scan brings those four into a single Chrome side panel that activates on any amazon.de product page.

---

## Scope

The extension does **four audits** per listing:

> ⚠️ **The 4 images below are UI mockups, not screenshots of the live extension.** The mockups reflect the actual feature layout and data shape but are rendered programmatically (PIL/PNG) so the case study doesn't expose seller data or the GPSR ruleset. I'll replace them with real-browser screenshots once a public test fixture is ready (planned Q3 2026).

### 🟢 1. Listing audit
Health score (0–100) across title, bullets, A+, imagery, keyword coverage, pricing band.
Cross-checked against category medians.

![Audit summary mockup](screenshots/01-audit-summary.png)

### 🛡 2. GPSR compliance check
EU Reg. 2023/988 conformance. Detects responsible-person block, manufacturer details, CE markings, safety warnings, language coverage. RED / AMBER / GREEN per requirement.

![GPSR check mockup](screenshots/02-gpsr-check.png)

### 🔍 3. Keyword gap analysis
Compares the listing's coverage against top 200–500 terms in the category. Surfaces high-intent missed clusters. Filters by competition level so sellers can prioritise quick wins.

![Keyword gaps mockup](screenshots/03-keywords.png)

### 💰 4. PPC waste radar
Pulls search-term reports (when authorised) and identifies top wasted spend. Generates a recommended negative-keyword list with projected saving.

![PPC risk mockup](screenshots/04-ppc-risk.png)

---

## Approach & lessons

### Why a Chrome extension, not a SaaS?
Sellers live inside Seller Central and product pages. A SaaS forces context-switching; an extension surfaces audit data exactly where the decision is made. Side Panel API (Chrome 114+) means the panel stays open while the seller edits the listing.

### Why a closed-source repo?
Two reasons:
1. **Compliance data quality** — the GPSR ruleset is hand-curated from EU and BAuA guidance. Open-sourcing the ruleset would make it trivial to circumvent without improving compliance.
2. **Personal scope** — this is a lab tool that informs my consulting work. I prefer to publish the *thinking* rather than the source.

### What worked
- **Side Panel API** — much better UX than the legacy popup. Stays open during edits, doesn't steal focus.
- **GPSR ruleset as JSON** — separated rules from code; updating for regulatory changes is a data change, not a code change.
- **Hand-curated keyword seed lists** per category beat scraping; smaller but higher-signal.

### What didn't
- **First version was a single-page popup** — abandoned after two weeks; users couldn't keep it open while editing.
- **PPC integration via cookie scraping** — fragile, broke twice. Migrated to user-authorised CSV upload.
- **Tried multi-marketplace v1** — too much complexity. Scoped down to amazon.de only.

---

## Project management view

> Treating this lab project with the same rhythm as client delivery — RAID register, fortnightly review, written decisions. Surprisingly useful even for solo work.

| Artefact | Purpose |
|---|---|
| `RAID-LOG.md` (private) | 12 risks, 8 issues, 6 decisions captured over 4 months |
| Weekly status note (to self) | What shipped, what slipped, what to scope down |
| Decision Briefs | 3 written briefs for material scope decisions (single marketplace, ruleset closed-source, PPC integration model) |
| Operating rhythm | Friday self-review against the [project-operating-rhythm](https://github.com/korbani/project-operating-rhythm) cadence |

---

## Compliance references

- **EU GPSR** — Regulation (EU) 2023/988 (General Product Safety Regulation)
- **LUCID** — VerpackG packaging register (Germany)
- **WEEE** — ElektroG / EAR registration (Germany)
- **BAuA guidance** — Federal Institute for Occupational Safety and Health (Germany)

---

## What's published vs private

| Item | Status |
|---|---|
| Case study (this repo) | ✅ Public |
| Live demo on korbani.de | ✅ Public |
| Mockup screenshots | ✅ Public |
| GPSR ruleset | 🔒 Private |
| Extension source code | 🔒 Private |
| Real seller data | 🔒 Never published — all examples are synthetic |

---

## Companion repos

- 📋 **[pmo-playbooks](https://github.com/korbani/pmo-playbooks)** — Decision Brief template used for the 3 scope decisions
- 🔁 **[project-operating-rhythm](https://github.com/korbani/project-operating-rhythm)** — The weekly review rhythm applied to this lab project

---

## License

[MIT](LICENSE) — for this case study repo. The extension itself remains closed-source.

---

<sub>Case study by [Armin Korbani](https://korbani.de) · PMP® · MSc Project Management · Part of [github.com/korbani](https://github.com/korbani)</sub>
