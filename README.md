# GAT-website
Website redesign and growth strategy for Golden Assisted Transportation — KC-based wheelchair &amp; medical transport. Includes UX audit, copy, and brand assets.
# 🚐 Golden Assisted Transportation (GAT)
### Kansas City's ADA-Ready, Family-Owned Medical Transport Service

> **Website:** [goldenassistedtransportation.com](https://www.goldenassistedtransportation.com)  
> **Phone:** 816-500-9090  
> **Service Area:** 11 Kansas City Metro Communities  
> **Status:** 🔴 Active Redesign — See [Audit](#-uxconversion-audit-summary) below

---

## 📋 Table of Contents

- [About GAT](#-about-gat)
- [Project Overview](#-project-overview)
- [Brand Identity](#-brand-identity)
- [UX/Conversion Audit Summary](#-uxconversion-audit-summary)
- [30-Day Implementation Roadmap](#-30-day-implementation-roadmap)
- [Repo Structure](#-repo-structure)
- [Target Audiences](#-target-audiences)
- [Contributing](#-contributing)

---

## 🏢 About GAT

Golden Assisted Transportation is a **private-pay, non-emergency medical transport (NEMT)** company serving the Kansas City metro area. Services include:

- ♿ Wheelchair-accessible rides
- 🏥 Dialysis transport
- 🩺 Cancer treatment rides
- 🚑 Hospital discharge transport
- ✈️ MCI Airport transfers

**Key differentiators:** Family-owned · ADA-ready vehicles · Real drivers, real care · Google-rated

---

## 📁 Project Overview

This repository contains all assets related to the GAT website redesign and digital growth strategy, including:

- UX & conversion audit findings
- Brand tokens and design system
- Copywriting drafts (FAQ answers, landing pages, service pages)
- SEO strategy and LocalBusiness schema
- Content calendar (social/Reels)
- B2B (discharge planner) outreach materials

---

## 🎨 Brand Identity

| Token | Value | Usage |
|---|---|---|
| Primary Navy | `#1C2B4A` | Headers, CTAs, backgrounds |
| Primary Gold | `#C8991A` | Accent, phone buttons, highlights |
| Body Font | `Figtree` | All body copy (bump to 18–20px) |
| Heading Font | `Figtree` | Bold, ≥36px for 65+ readability |
| Min Body Size | `18px` | WCAG / senior-accessibility standard |
| Min Contrast | `7:1` | Key text on backgrounds |
| Tap Target | `≥48×48px` | All buttons (arthritis-safe) |

---

## 🔍 UX/Conversion Audit Summary

> **Audited:** 6 May 2026 · **Platform:** Framer  
> **Auditor:** Internal Strategy Team

### ✅ What's Working
- Hero photo uses **real GAT van + real passenger** — strong trust signal vs. stock-photo competitors
- Phone number visible top-right + hero CTA
- Trust strip ("Family-Owned · ADA-Ready · Google Rated") directly under hero
- Service categories well-segmented (Wheelchair, Dialysis, Cancer, Hospital Discharge, Airport)
- Brand palette is dignified and unique

---

### 🔴 Critical Conversion Blockers (Fix First)

| # | Issue | Fix |
|---|---|---|
| 1 | **Hero form is too long** (6 fields) — overwhelming for seniors and stressed caregivers | Replace with 2-field "Get a Callback" form (Name + Phone) + giant `tel:` call button |
| 2 | **Phone CTA is undersized** — dark navy on dark background, loses to the form | Make phone the dominant hero element: gold background, ≥56px, "Tap to Call" label |
| 3 | **Body text too small + low contrast** — 16px Figtree; several gray-on-gray subtitles fail WCAG AA | Bump to 18–20px, line-height 1.6, add A+/A− toggle in header |
| 4 | **Testimonials repeat 4×** — same 3 quotes looping; reads as fake | Show 3 unique quotes + live Google Reviews widget with KC zip codes |
| 5 | **No price transparency** — "Transparent pricing" is claimed but no numbers exist | Add "Rides from $XX" section + zone map + "100% private pay, Medicaid not accepted" |
| 6 | **FAQ questions have no answers** — "Do you accept Medicaid?" left blank | Answer all FAQs or remove them; Medicaid answer is especially urgent |

---

### 🟡 High-Impact UX Improvements

1. **Sticky mobile bar** — always-visible `Call` (gold) + `Text` (navy) buttons while scrolling
2. **Availability signal** — replace weather widget with "Today: 4 ride slots open"
3. **"For Caregivers" section** — current site speaks only to seniors; adult children are the primary buyers
4. **"How Booking Works"** — numbered visual cards with icons, not text-only
5. **Service-area map** — Google Maps embed highlighting all 11 KC communities
6. **B2B / Discharge Planner block** — one section + `/partners` page for Saint Luke's, KU Health, Research Medical referrals
7. **Fix broken social links** — `/facebook`, `/twitter`, `/instagram` go nowhere; fix or remove
8. **"Meet Our Drivers" page** — Marcus + team; supports upcoming Reels content
9. **Spanish toggle** — KC metro is ~10% Hispanic; even "Llámenos" on key CTAs is an unlock
10. **SEO on service pages** — H1: "Wheelchair Transportation in Kansas City" + LocalBusiness JSON-LD

---

## 🗓 30-Day Implementation Roadmap

### Week 1 — Highest ROI, Lowest Effort
- [ ] Shrink hero form → Name + Phone only
- [ ] Make phone button dominant hero CTA
- [ ] Add sticky mobile call/text bar
- [ ] Fix testimonial duplication + add Google Reviews widget
- [ ] Answer open FAQs + remove broken social links

### Week 2–3 — Trust & Clarity
- [ ] Add pricing transparency block
- [ ] Add service-area map + 11 communities list
- [ ] Bump typography to 18px + A+/A− toggle
- [ ] Add "For Caregivers" lane above the fold
- [ ] Add LocalBusiness JSON-LD + per-service SEO titles

### Week 4 — Growth Infrastructure
- [ ] Build `/partners` (discharge planner) page
- [ ] Build `/team` (drivers) page
- [ ] Spanish toggle on key CTAs
- [ ] A/B test: phone-only hero vs. mini-form hero (measure call volume + form fills)

---

## 📁 Repo Structure

```
GAT/
├── README.md
├── audit/
│   └── ux-audit-2026-05-06.md      # Full audit with screenshots
├── design/
│   ├── brand-tokens.md              # Colors, fonts, spacing
│   └── wireframes/                  # Before/after mockups
├── content/
│   ├── copy-drafts/                 # Page copy, headlines
│   ├── faq-answers.md               # Completed FAQ content
│   └── seo/
│       ├── local-business-schema.json
│       └── service-page-titles.md
├── social/
│   └── content-calendar.md          # Reels + posts schedule
└── partners/
    └── discharge-planner-outreach.md
```

---

## 👥 Target Audiences

### Primary — The Adult Child Caregiver
- **Age:** 40–60, often female, working full-time
- **Situation:** Arranging transport for an aging parent, often remotely or from a hospital
- **Needs:** Fast answers, trust signals, phone access, price transparency
- **Device:** Mobile, during a hospital visit or lunch break

### Secondary — The Independent Senior
- **Age:** 65+, may visit the site themselves
- **Needs:** Large text, simple navigation, one-tap calling, no jargon
- **Device:** Mobile or desktop, reading glasses on (or off)

### Tertiary — Discharge Planners / Medical Referrers
- **Role:** Social workers at Saint Luke's, KU Health, Research Medical Center
- **Needs:** A dedicated `/partners` page, reliability data, contact for recurring bookings

---

## 🤝 Contributing

1. Branch from `main` using the format `feature/description` or `fix/description`
2. All copy changes go through review before pushing to production
3. Design changes should include mobile + desktop screenshots
4. Tag issues with `conversion`, `accessibility`, `seo`, or `content`

---

> **The north star for every decision:**  
> *Can a stressed 52-year-old daughter at a hospital bedside reach Marcus by phone in under 5 seconds?*  
> *Can an 81-year-old grandmother holding her phone 6 inches from her face do the same?*  
> If yes — ship it. If no — fix it.
