# FinFlx VAS WL — Design Context
**Version:** 0.21
**Status:** Partially confirmed — wireframe stage. A hi-fi review round is pending; all values below are wireframe-stage and will be re-confirmed at hi-fi.
**Loaded by:** All Design Department agents at session start
**Updated by:** Design Reviewer after each confirmed review session, founder-approved

Patterns are only recorded here after they have been used in 2 or more confirmed screens. Premature abstraction is a defect.

---

## Active Portals and Shell Assignments

| Portal | Actor(s) | Shell | Status |
|---|---|---|---|
| Employer Intake Portal | Employer Admin | [TO BE CONFIRMED] — APEX workshop | DC-001 open |
| Scheme Admin Portal | APEX Operator, Fund Manager, Support | Light sidebar 260px — confirmed 2026-06-09 | DC-001 closed. DC-010: ADCB Fund Manager is a role-narrowed view of this portal (built in the FF-VAS-ADMIN project `79e570e7`), not a separate portal or project (founder 2026-06-16). |
| Employer Portal | Employer Admin, HR | [TO BE CONFIRMED] | DC-001 open |
| Employee App | Employee | Native mobile (React Native), no shell — own premium mobile DS | DC-009: shared ADCB brand + new mobile component layer (founder 2026-06-15) |

---

## Design Parameters (hardcoded — founder-override only)

| Parameter | Value | Meaning |
|---|---|---|
| Density | 8 / 10 | Cockpit-dense. Operational data fills the screen. No decorative whitespace. |
| Variance | 3 / 10 | Symmetric, predictable grid. No asymmetric compositions. |
| Motion | 2 / 10 | State feedback only. No decorative animation. |
| Design mode | Product | Design serves the product. Not brand/marketing. |

---

## Audience and Design Principles (Scheme Admin Portal)

Harvested from the retired PRODUCT-DESIGN.md (DQ-007 / DR-009, 2026-06-12).

**Audience:** APEX back-office staff operating the ADCB EOSB scheme. **APEX-OPS (TA)**: primary case handlers; review employer onboarding across 4 data sections (Company Profile, Ownership and Signatories, FATCA/CRS, Banking Details), raise RFIs, stamp sections, approve under a maker-checker gate; queue-driven desk work, many cases per day. **APEX-COMP**: compliance officers, exception path only; review escalations (clear / hold / reject / RFI), decision binding. Context: desktop-only cockpit (founder 2026-06-10, no mobile breakpoints), post-auth, English only (DEC-036). Scanning speed and state legibility outrank visual delight. Success bar: a reviewer processes a case end-to-end (review, RFI, escalate, approve, sign, activate) without ambiguity about state, authority, or next action.

**Principles:**

1. Inherit TR2's discipline, not its layout: density expresses in layout (more rows, columns, panes), never in chrome (cramped clusters, shrunken padding, redundant indicators).
2. One of everything: one type scale, one border treatment, one spacing rhythm, one status badge vocabulary. No per-module inventions.
3. State must be legible at a glance: case status, stamp state, gate conditions, and escalation state are the product; their rendering is never decorative.
4. Authority is explicit: every action surface reflects who can act (OPS maker / OPS checker / COMP); disabled means visibly inert (grey, never tinted brand-red).
5. Regulatory copy is a hard constraint: AML tipping-off terms ("screening", "AML", "sanctions", "watchlist") never appear on employer-facing surfaces; internal fields are always labelled internal.

---

## Standing Build Constraints (every OD generation)

Absolute rules enforced on every screen, every portal, every OD run, without needing to be restated in the prompt. Founder-override only.

| Constraint | Rule |
|---|---|
| No dashes in copy | No em dashes (—, `&mdash;`, `&#8212;`) or en dashes (–) in any user-visible copy, anywhere in any prototype. Replace with commas, parentheses, colons, or full stops. Applies to labels, titles, descriptions, helper text, option text, button text, and inline text. Code comments exempt. |
| Metronic-only | Use only Metronic RUI components and the `--kt-` / `--adcb-` tokens defined in this file. No non-Metronic elements, no ad-hoc components, no off-token colours, no box-shadows (see Depth and Elevation Model). Match the look and feel of the existing confirmed panels. **Exemption — Employee App (mobile):** React Native, not Metronic (founder DC-009, 2026-06-15). The Employee App inherits the BRAND layer only (colour, type, logo, voice, RTL, no-dashes) and authors its own premium mobile component layer with a controlled soft-elevation scale. Governed by `[DES]/MOBILE-DESIGN-SYSTEM — Employee App.md`, not this Metronic/borders-only constraint. |
| Founder-banned patterns | Decorative "NEW" badges, AI-filler placeholder text, big-padding airy SaaS layouts, oversized bordered buttons for every action tier, dark admin sidebar, competing status systems, type-size proliferation, generic hero-metric card grids. Full scored visual anti-pattern catalog: REVIEW-RULES dimension 5. |

---

## Typography

| Decision | Value | Status |
|---|---|---|
| Primary typeface | IBM Plex Sans | Confirmed |
| Arabic typeface | IBM Plex Sans Arabic | Confirmed |
| Type scale | Fixed px only — no clamp(), no fluid values | Locked |
| Base font size | 14px | Confirmed |
| Page title size | 22px | Confirmed |
| Heading hierarchy | Functional, not expressive | Locked |
| Form label position | Above input, never inline | Locked |
| Font weights in use | 400, 500, 600, 700 | Confirmed (700 added 2026-05-30, live-verified on entry screen — wireframe stage) |
| Banned typefaces | Inter, Roboto, Arial, Space Grotesk | Locked |

---

## Colour and Tokens

ADCB tenant tokens use the `--adcb-` namespace prefix. Current implementation uses `--kt-` Metronic tokens.

| Token | Value | Status |
|---|---|---|
| --kt-app-bg (canvas) | #f7f7f7 | Confirmed — locked |
| --kt-white (surface) | #ffffff | Confirmed |
| --kt-primary (accent) | #bb131a | Confirmed |
| Accent usage rule | `--kt-primary` red appears ONLY on CTA, focus, active, and required indication. Never decorative, never on inactive or disabled states. | Confirmed (DR-009 harvest) |
| --kt-primary-dark | #a01017 | Confirmed |
| --kt-primary-active | #8a0d13 | Confirmed |
| --kt-primary-light | rgba(187,19,26,0.08) | Confirmed |
| --kt-primary-on | #ffffff | Confirmed |
| --kt-focus-ring | 0 0 0 0.25rem rgba(187,19,26,0.2) | Confirmed |
| --kt-dark | #181C32 | Confirmed |
| --kt-gray-700 | #5E6278 | Confirmed |
| --kt-gray-600 | #7E8299 | Confirmed |
| --kt-gray-500 | #A1A5B7 | Confirmed |
| --kt-gray-400 | #B5B5C3 | Confirmed |
| --kt-gray-300 | #E4E6EF | Confirmed |
| --kt-gray-200 | #EFF2F5 | Confirmed |
| --kt-gray-100 | #F5F8FA | Confirmed |
| --kt-danger | #f1416c | Confirmed |
| --kt-success | #50cd89 | Confirmed |
| Status tokens | `--kt-status-*` (8 statuses: Queued, In Review, Waiting on Employer, RFI Response Received, On Hold, Approved, Rejected, Closed). Pattern: tinted bg + dark text, contrast ≥ 4.5:1. Full palette: ADMIN-DESIGN-SYSTEM §4.1. | DC-006 confirmed |
| Surface-2 / Surface-3 | [TO BE CONFIRMED] | DC-007 open |

---

## Depth and Elevation Model

Borders only — no box-shadows anywhere.

| Level | Usage | Value |
|---|---|---|
| Canvas | Page background | #f7f7f7 |
| Surface 1 | Cards, panels, topbar, footer | #ffffff + 1px solid #E4E6EF |
| Surface 2 | Drawers, modals, dropdowns | [TO BE CONFIRMED] |
| Surface 3 | Tooltips, overlays | [TO BE CONFIRMED] |

---

## Spacing and Layout

Base grid: 8px (locked).

| Element | Value |
|---|---|
| `.app-main` padding-block | clamp(20px, 3vw, 36px) |
| `.app-main` padding-inline | 30px (20px at ≤1023px, 16px at ≤639px) |
| `.content-col` max-width | 600px (480px on pre-auth form panels, 640px on panel-04) |
| `.card` margin-top | 16px |
| `.card-body` padding | 22px 24px 20px (20px at ≤639px) |
| `.form-group` margin-bottom | 16px |
| `.step-actions` margin-top | 16px |
| `.stepper` margin-top | 20px |

---

## Component Patterns

| Component | Treatment | Confirmed on |
|---|---|---|
| Primary button | `--kt-primary` bg, #fff text, border-radius 7px, padding 10px 22px, font-weight 600, disabled opacity 0.45 | all panels |
| Back button | Plain text link, font-size 14px, font-weight 500, `--kt-gray-600`, no background, hover `--kt-dark`, margin-right auto | panels 02a–04 |
| Side-action button (non-CTA) | Subtle text button: icon + text, no border, no background, no shadow, `--kt-primary` text, opacity hover. For "add"-type actions (Add another country, Add signatory, Add UBO). | FC-1, panel-06, panel-07 |
| Form control | 1px solid `--kt-gray-300`, border-radius 6px, padding 10px 14px, focus `--kt-primary` border + focus ring | panels 02a–04 |
| Form label | Above input, font-size 14px, font-weight 600, `--kt-dark` | panels 02a–04 |
| Card | 1px solid `--kt-gray-300`, border-radius 10px, no shadow | all panels |
| Entry card | Centred max-width 420px, border-radius 12px, padding 32px, canvas bg, no topbar | panel-01 |
| Topbar | 60px height, #ffffff bg, 1px border-bottom, sticky — post-auth only; absent from DOM pre-auth (DEC-032) | panels 03–04 |
| Pre-auth shell | No topbar. No stepper. Panel-01: full-viewport centred entry-card. Panels 02a–02c: centred column max-width 480px, vertically centred. | panels 01–02c |
| Step actions bar | flex row, Back left (margin-right auto), CTA right, margin-top 16px | all form panels |
| OTP input | 6 individual boxes, underline-only border-bottom 2px, font-size 22px, centred | panel-02b |
| Inline error | font-size 12px, `--kt-danger`, below input on `.is-invalid` | form panels |
| Validation states | **Error only gets colour.** Invalid: `--kt-danger` border + inline error text below field. Valid: no border-colour change — input returns to default (`--kt-gray-300`). No green/success border on any validated field, ever. `--kt-success` is reserved for non-input status indicators (e.g. upload slot, password rule checklist). | all form panels — locked |
| Stepper | Post-auth wizard panels only. Never on pre-auth screens. Text tabs, 2px `--kt-primary` underline on current. | panel-04 |
| Password rules | Inline checklist below password field, neutral dot → success checkmark when met | panel-02c |
| Scheme badge | Muted/neutral pill — `--kt-gray-100` bg, `--kt-gray-600` text, never accent colour | panel-01 |
| Entry scheme label | Padding 4px 10px (live-verified 2026-05-30; supersedes the retired pilot "3×8" note) | panel-01 |
| Verified / trust marker | Inline under qualified content, left-aligned — not centred floating pills | [ASSUMPTION: pilot 2026-05-28; component absent from current entry artifact; confirm at hi-fi] |
| Facts block | 3 rows — Employer, Scheme, Operator; no expiry row | [ASSUMPTION: pilot 2026-05-28; component absent from current entry artifact; confirm at hi-fi] |
| Footer | Mandatory all panels. See Footer section. Exception — Scheme Admin Portal: not rendered (admin exception, confirmed 2026-06-09). | all panels |

---

## Footer

**Scope:** Mandatory on every screen across all portals.
**Layout:** Two zones — left: copyright; right: Powered by FinFlx · Privacy Policy · Terms of Use.
**Content (left):** © 2026 ADCB. All rights reserved.
**Content (right):** Powered by FinFlx · Privacy Policy · Terms of Use — all links, `href="#"`.
**FinFlx note:** "Powered by FinFlx" (right zone) is the sole permitted FinFlx mention on employer-facing surfaces. It is a defined commercial attribution, not a contradiction of ADCB-only branding. "Powered by FinFlx" stays in English in both LTR and RTL (`dir="ltr"` on that span).
**Treatment:** No background set (inherits canvas). No border-top. Font-size 11px, `--kt-gray-400`. Padding 8px 30px.
**Position:** Outside `#panels-container`, inside `<body>` — always visible, pushed to bottom by flex layout.
**Body layout:** `height:100vh; display:flex; flex-direction:column`. `#panels-container` is `flex:1 1 0; overflow-y:auto`. Footer sits below.

**Exception — Scheme Admin Portal:** Footer not rendered. Admin portal exception confirmed 2026-06-09. The footer mandate applies to employer-facing portals only.

---

## Topbar Variants

| State | Contents |
|---|---|
| Pre-auth | No topbar in DOM (DEC-032) — not rendered, no ghost, no height reservation. `goTo()` inserts the topbar before `#panels-container` on transition to post-auth and removes it on transition to pre-auth. No lang toggle (Employer Intake is EN-only, DEC-033). |
| Post-auth | ADCB logo (left) + portal label + user cluster (right). "Save and exit" shown on wizard panels only. |

---

## RTL / Arabic

| Decision | Value | Status |
|---|---|---|
| RTL support required | Employer Intake Portal: No (DEC-033). Scheme Admin Portal: No (DEC-036). Employer Portal, Employee App: Yes | Locked |
| Arabic typeface | IBM Plex Sans Arabic (Employer Portal, Employee App only) | Confirmed |
| Copy elements tagged | `data-rtl="required"` — Employer Portal, Employee App only | Confirmed |
| RTL layout trigger | `html[dir="rtl"]` via `setLang('ar')` — Employer Portal, Employee App only | Confirmed |
| Specific layout mirroring | [TO BE CONFIRMED] | DC-008 open |

---

## White-Label Rules (ADCB Tenant)

| Decision | Value | Status |
|---|---|---|
| Token namespace | `--adcb-` prefix (mapped to `--kt-` in current wireframe) | Confirmed |
| Tenant logo placement (post-auth) | Topbar left + sidebar header | Confirmed |
| Tenant logo placement (pre-auth) | Above the content card, centred (entry card has no topbar per DEC-032) | Confirmed — wireframe, live-verified 2026-05-30 |
| Tenant logo height | 40px | Confirmed — wireframe, live-verified 2026-05-30 |
| ADCB branding | Exclusive on all employer-facing surfaces | Confirmed |
| FinFlx branding — employer-facing | Footer only: "Powered by FinFlx" — sole permitted exception | Confirmed |
| FinFlx branding — operator/admin-facing | ADCB exclusive branding. "Powered by FinFlx" footer right zone only — same rule as employer-facing (DEC-037) | Confirmed |
| Scheme name — first mention | ADCB Voluntary Alternative Scheme | Confirmed |
| Scheme name — subsequent mentions | ADCB VAS | Confirmed |
| Scheme name — abbreviation | VAS | Confirmed |

---

## Open Design Decisions

| ID | Decision needed | Affects | Owner | Status |
|---|---|---|---|---|
| DC-001 | Shell assignment per portal | All portals | Founder + APEX | Partially resolved — Scheme Admin Portal: light sidebar confirmed 2026-06-09. Employer Portal and Employee App remain open; Employer Intake Portal pending APEX workshop. |
| DC-007 | Surface-2 and Surface-3 values | All portals | Founder | Open — Design Director to present 2 candidate ramps from the locked Metronic gray palette at the next design session; founder decides on rendered evidence (directed 2026-06-10). |
| DC-008 | RTL layout mirroring specifics (excludes Employer Intake Portal — DEC-033, Scheme Admin Portal — DEC-036) | Employer Portal, Employee App | Founder | Open |

---

## Session Discipline

**Post-build Screen Inventory update (mandatory):** Before closing any DES agent session in which screens were built or modified, the Design Director must update `[FACT]/Onboarding/WL Phase 1 - EPIC-07 Screen Inventory.md` — set the build-status cell for each new or changed screen to `Built` and note any superseded panels. Apply as a direct local edit before the session ends (the changeset flow is retired; publishing still requires the founder's APPROVE COMMIT). Any session that ends without this update is incomplete; the next session must treat the Screen Inventory as stale and reconcile before proceeding.

---

## Change Log

| Date | Change | Confirmed by |
|---|---|---|
| 2026-05-28 | File initialised. | Founder |
| 2026-05-29 | v0.2–0.8 — Progressive confirmation of tokens, typeface, components, canvas, footer, stepper scope, back button, FinFlx attribution clarified. | Founder |
| 2026-05-29 | v0.9 — Synced fully to actual prototype state after founder direct edits in OD. Canvas #f7f7f7 (confirmed). Topbar height 60px. Footer: no border, no bg, 11px gray-400, two-zone layout. Panel-03/04 fluid type accepted. Panel-02a/02b/02c centred 480px column. Spacing tightened throughout. Hard-stop state removed from panel-01. All five previously flagged issues accepted as confirmed prototype state. | Founder |
| 2026-05-29 | RTL scoped per DEC-033: Employer Intake Portal is EN-only (no lang toggle, no setLang, no data-rtl). RTL remains in scope for Scheme Admin, Employer Portal, Employee App. DC-008 scope narrowed accordingly. | Founder |
| 2026-05-29 | Synced to DEC-032: pre-auth topbar removed from DOM entirely (no ghost, no height reservation); inserted/removed at runtime by `goTo()`. Topbar Variants and Component Patterns rows updated. | Founder |
| 2026-05-30 | v0.10 — Promoted retired REVIEW-RULES pilot values. Live-verified (wireframe): font-weight 700 added; tenant logo height 40px; pre-auth lockup above content card; entry scheme label padding 4×10 (corrects stale pilot "3×8"). Founder-directed from pilot note, unverified (components absent, confirm at hi-fi): verified/trust marker style; facts block row set. All wireframe-stage, pending hi-fi review. | Founder |
| 2026-05-31 | v0.11 — Added Standing Build Constraints: (1) no em or en dashes in any user-visible prototype copy, prototype-wide; (2) Metronic-only, using only defined `--kt-`/`--adcb-` tokens and Metronic components, no non-Metronic or off-token elements. Added Component Pattern: subtle non-CTA side-action button (icon + text, no border/background/shadow), confirmed on FC-1 and panels 06, 07. Enforced on every OD generation without restating. | Founder |
| 2026-05-31 | v0.12 — Added Session Discipline section: post-build Screen Inventory update is mandatory before closing any DES agent session. | Founder |
| 2026-05-31 | v0.13 — Validation States rule locked: error-only gets colour (`--kt-danger` border + inline text). Valid state has no border-colour change; input returns to default. `--kt-success` border never used on form inputs. Applies to all portals, all form validation. | Founder |
| 2026-05-31 | v0.14 — Session audit: OD changes applied to VAS TR 2 during this DES session — (1) panel-08 deleted, p07 Continue → panel-fc1 wired, FC-1 Back → panel-07 wired; (2) temp review bridge button removed from panel-07; (3) FC-1 TRN/VAT label, hint removal, pfc1EvalTin validation (UAE 15-digit, reason auto-hide), non-UAE rows reason always visible; (4) borderColor lines removed from pfc1EvalTin (error-only rule); (5) non-UAE oninput handlers removed, pfcReset1 scoped to UAE only. All 5 runs verified via od_capture_flow with live nav click evidence. | Founder |
| 2026-06-07 | v0.15 — DEC-036: Scheme Admin Portal RTL out of scope (English-only, no lang toggle, no setLang, no data-rtl, no IBM Plex Sans Arabic). DEC-037: DC-005 resolved — ADCB exclusive branding on operator/admin surfaces, "Powered by FinFlx" footer right zone only. RTL section rows updated to Employer Portal and Employee App only. DC-005 removed from Open Decisions table. DC-008 scope narrowed to Employer Portal and Employee App. | Founder |
| 2026-06-09 | v0.16 — DC-001 partially resolved: Scheme Admin Portal confirmed as light sidebar 260px (shell sign-off 2026-06-09). Footer exception: Scheme Admin Portal has no footer — admin portal exception confirmed same date. Active Portals table and Component Patterns footer row updated accordingly. | Founder |
| 2026-06-10 | v0.17 — DC-006 resolved and removed from Open Decisions table (DC-005 precedent): status token palette locked as DEC-048 (8 statuses, tinted bg + dark text, contrast ≥ 4.5:1; full palette ADMIN-DESIGN-SYSTEM §4.1). Status Tokens row was updated in the same session's DES changeset; this entry closes the register and version sync that changeset missed. DEC-047 (DC-001 Scheme Admin shell) already reflected in v0.16. | Founder |
| 2026-06-10 | v0.18 — DC-007 resolution path set: Design Director to present 2 candidate surface ramps from the locked Metronic gray palette at the next design session; founder decides on rendered evidence. Open Decisions row annotated. | Founder |
| 2026-06-12 | v0.19 — DQ-007 resolved (DR-009, option A): PRODUCT-DESIGN.md harvested and deleted. Added: Audience and Design Principles section (APEX-OPS/APEX-COMP profile, desktop-only cockpit, 5 principles incl. AML tipping-off copy rule and disabled-is-grey authority rule), accent usage rule row (#bb131a only for CTA/focus/active/required), founder-banned patterns row (pointer to REVIEW-RULES dimension 5 catalog). Housekeeping: Session Discipline changeset reference updated to direct-edit protocol (changesets retired). | Founder (DQ-007) |
| 2026-06-16 | v0.20 — DC-010 resolved (born-resolved, DC-005/DC-006 precedent): the ADCB Fund Manager portal is a role-narrowed view of the Scheme Admin Portal, generated as role-rendered views inside the existing FF-VAS-ADMIN OD project (`79e570e7-98af-46c7-be4a-fd455f30b8f9`), NOT a separate "FF-VAS-FM" portal or project. Reverses the FF-VAS-FM sibling-project framing in the SUB-20 and INIT-37 kickoffs and the EPIC-19 inventory (all three retargeted to FF-VAS-ADMIN). Aligns with the Active Portals table, which already lists Fund Manager as a Scheme Admin Portal actor. Removes the founder one-time "create FF-VAS-FM shell" step (SUB-20 blocker cleared). | Founder |
| 2026-06-17 | v0.21: DC-011 (born-resolved). Design owns a journey-first screen inventory at author-of-intent tier (Opus); the screen inventory is design authorship, not PO-derived transcription. Two-handoff model: the PO produces the technical/dev pack (PRD); the design-side Product IA Designer authors a separate Design Brief as intake (from PRD + story cards + DESIGN-CONTEXT) with autonomous gap-back to the PO via the OQ register. Re-scoped ia-flows-architect to Product IA Designer (Opus, DR-007 carve-out); SKILL at [DES-AGENTS]/Product-IA/. Director v1.6, REVIEW-RULES v1.2. Premium-craft heuristics harvested from external skills into owned files, split by applicability: cross-cutting to the Director quality bar + REVIEW-RULES (A-04/A-05/A-07/A-09); mobile-specific to the mobile brief + REVIEW-RULES (M-01 to M-04). | Founder (DC-011) |

## Provenance

Formalized by Open Design from candidate b99b49e2-c646-4868-8723-3dba1e920f35.
