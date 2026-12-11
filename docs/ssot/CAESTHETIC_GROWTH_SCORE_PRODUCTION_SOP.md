---
owner: CAESTHETIC
status: active
version: 3.7.1
created: 2026-08-30
updated: 2026-09-10
scope: unified manager-assigned audit platform for approved CAESTHETIC verticals, from intake to direct-link delivery on caesthetic.com; password protection only on direct instruction
project_master: docs/ssot/CAESTHETIC.md
commercial_contract: caesthetic-4444-commercial-core/1.0.0
related:
  - docs/caesthetic/growth_score_spec.md
  - docs/ssot/CAESTHETIC_LEAD_TO_REVENUE_CHECK.md
  - docs/ssot/CAESTHETIC_GROWTH_SCORE_WALKTHROUGH.md
  - docs/ssot/COMPETITIVE_DECISION_ANALYSIS_STANDARD.md
  - docs/ssot/CARD_NETWORK_EXECUTIVE_SNAPSHOT.md
runtime_contracts:
  - scripts/caesthetic/growth-score-intent-router.mjs
  - scripts/caesthetic/growth-score-project-catalog.mjs
  - scripts/caesthetic/render-growth-score.mjs
  - scripts/caesthetic/multi-location-growth-score.mjs
  - scripts/caesthetic/multi-location-decision-view-model.mjs
---

Сначала прочти ПРАВИЛО №1: docs/ssot/RULE_1.md

## Report access — owner decision 2026-09-10

Cases, reports and manager-review pages open by direct link without a password by default. Set a password only on a direct instruction for the named page/package, recorded with its source. Preserve noindex, catalog rules and diagnostic review status. Authority: `docs/ssot/CAESTHETIC_GROWTH_SCORE_ACCESS_STANDARD.md`. Earlier mandatory PIN/password language is superseded; private catalog visibility is not authentication.


# CAESTHETIC — Growth Score Audit Factory SSOT

> One controlled production method for **Growth Score v5**, **Multi-Location Growth Score** and **аудит**. These names resolve to one audit intent: manager assignment → mandatory manager interview → quick public reconnaissance → autonomously recorded research scope → full public research → internal AI report → named-human Focus Selection → catalogued direct-link client pages on `caesthetic.com` → delivery.

This file is the sole operating SSOT for creating both audit formats. It owns sequence, roles, gates, inputs, outputs and fail-closed behaviour. It does not redefine Four-Surface metrics, weights, evidence classes, the current schema-v5 location report, the Valerie walkthrough or Sprint pricing. CAESTHETIC production eligibility is limited to `aesthetic_practice`, `dental_practice` and `beauty_salon`; a generic audit wrapper cannot add a fourth vertical or a second product contract.

<a id="canonical-authoring-route"></a>
## Canonical authoring route — v6 and Russian-first (2026-09-08)

**2026-09-10 presentation addition:** for Russian `v6.1` (Expert structure/design), `v6.2` (v6 logic plus evidence and Before/After in Expert design), or three views of one report, read [CAESTHETIC_REPORT_PRESENTATIONS.md](CAESTHETIC_REPORT_PRESENTATIONS.md). Explicit selection uses `createGrowthScorePresentationTemplate({version, locale:"ru"})`; default v6, schema-v5 evidence/review gates and Multi-Location packages remain intact. This scoped addition supersedes “v6 only” presentation wording solely for these two single-location profiles.

Contract: **`growth-score-authoring-route/3.0.0`**. Owner instruction: route audit/report/score assignments and synonyms through the agreed process and the new v6, like Spoken. This section supersedes older blanket “any mention starts an interview” wording and older default single-location presentation instructions in this SOP and entrypoint adapters. Diagnostic schema v5, evidence and product eligibility remain unchanged.

Apply `growth-score-authoring-route/3.0.0` before repo/project selection: `docs/ssot/CAESTHETIC_GROWTH_SCORE_PRODUCTION_SOP.md#canonical-authoring-route`. Audit deliverable requests using `аудит`, `отчёт`/`отчет`, `Growth Score`, `Multi-Location Growth Score`, `score`, `audit report`, `report`, `diagnostic`, `проверка бизнеса`, `поиск утечек`, `Top 3 gaps` or `binding constraint` resolve to CAESTHETIC. For a new audit start exactly: **Вы создаёте новый аудит? Ответьте на вопросы.** Reuse supplied facts; ask only missing intake fields. Existing reports resume their recorded stage; canon/routing/template maintenance reads or updates the canon without starting a client interview. Unrelated financial, security, code or sports reports/scores retain their domain.

New single-location RU/EN reports use `createGrowthScoreV6ReportTemplate({locale: "ru"})` and `growth-score-client/v6.0.0`, like Spoken's approved design, with empty client fields. Workflow: minimum intake → autonomous research scope → public research → complete Russian v6 pilot → named-manager corrections/APPROVE → frozen facts/decisions → translation → named-human translation QA → publication/access QA → delivery. No new diagnosis during translation; changed decisions return to Russian review. Multi-Location keeps its network parent/focus child and paired Russian approval. Historical routes and client-specific Spoken terms are not template defaults. Executable router: `scripts/caesthetic/growth-score-intent-router.mjs`. These are existing product/evidence decisions, not routine execution permission gates.

After the minimum subject/location context is resolved, AI prepares the research scope and performs public research autonomously. No manager approval of alignment, sources, service scope, query set, evidence or candidate priorities may block creation of the complete Russian audit. The first request to review AI work is the complete Russian audit; uncertainties remain explicit and unsupported scores/priorities remain unset. Final named-human evidence/focus/report approval, translation and publication gates apply after that Russian artifact exists.


### Select the task, not merely the keyword

- New client audit/report/score: resolve minimum business identity and format, reuse existing inputs, record scope and conduct public research without an intermediate approval request.
- Active interview: reuse answers even when the reply contains no audit keyword. Never restart because the user says “Valerie”, a city or a URL.
- Existing report correction, continuation or translation: resolve the case and recorded stage, preserve approval history, and perform the requested change. Do not repeat completed interviews or silently migrate frozen routes. A newly requested report version uses v6 for a single location.
- Canon, routing, methodology or template maintenance; “напомни канон”: knowledge/implementation work, no client interview. “Создай отчёт по шаблону v6” remains a new report request, not template maintenance.
- Financial reports, code/security audits and sports/credit scores are unrelated domains unless the user explicitly identifies the CAESTHETIC Growth Score task.

### Required authoring and release outputs

1. Versioned available intake and AI-recorded research scope, including competitors, assumptions and limitations. Historical Research Alignment approvals are preserved but no new approval is required before the Russian audit.
2. Public evidence register, platform coverage and limitations, 10 × 4 consistency matrix, complete Gap Inventory and repair plans. Apply the existing catalog/value gate; no copied Spoken observations or invented missing evidence.
3. Complete Russian pilot: all five v6 reading blocks, four independent question accordions, Connect4 synthesis, candidate Primary + two Supporting priorities where supported (explicitly unfilled otherwise), deliverables/dependencies/acceptance, Do Not Fund Yet, Sprint and two Check placements. The evidence remains available beneath the compact presentation.
4. Named manager review/corrections and explicit approval of the exact Russian version. Freeze facts, evidence references, scores, binding constraint, ordered Top 3, Do Not Fund Yet and Repair Plans. Design approval is not diagnostic approval.
5. Translate only after that approval. For US delivery use American English (`en-US` delivery context; the v6 presentation model uses `en`). Preserve original source-language evidence. Record named-human translation QA against the approved Russian pilot. A diagnosis/priority/scope correction returns to Russian review and a new freeze.
6. Validate renderer, links, mobile/desktop, privacy/access, approved version and live publication under `caesthetic.com/score/`; record deployment and delivery separately. A template card, local preview, PR or successful translation is not a published client report.

The default command `node scripts/caesthetic/growth-score-report-template.mjs` now emits a **blank Russian v6 draft**. The legacy schema-v5 base factory remains an explicit compatibility building block for existing integrations and Multi-Location; it is not the new single-location authoring route. `--presentation legacy` is explicit compatibility use. Selecting `--locale en` creates an English draft only and never supplies Russian approval or translation-release authorization. v6 currently supports RU/EN; other delivery languages require a reviewed adapter, not a silent fallback to an old presentation.

Reference: `docs/caesthetic/design/report-v6/README.md`. Reuse the layout, logo, reading sequence and CTA meanings, never Spoken's facts, evidence IDs or special offer terms. The Check stays optional; included Check, credit and lower recurring price are scoped to the named Spoken offer. Do not remove network topology or shared decisions to force Multi-Location into the single-location view.

These rules are enforced at task routing and draft selection; runtime metadata is not itself proof that human review or publication occurred. Existing workflow/release validators remain the release authority.

## 0. Non-negotiable decisions

1. Both audit formats use **public/open sources only**.
2. The robot starts every manager-assigned audit by interviewing the manager. It must not wait for the manager to remember what to provide.
3. The robot records its research scope after quick public reconnaissance; this is internal planning, not a manager checkpoint.
4. With minimum subject/location context resolved, full public research and the complete Russian audit proceed without intermediate manager approval. Assumptions and limitations are disclosed in the audit.
5. The robot finds the complete Gap Inventory and proposes a risk order and candidate Focus Selection. That proposal is internal and non-publishable.
6. A named manager manually selects the final one Primary Gap plus exactly two Supporting Gaps.
7. The selected Top 3 gaps appear first on the client page as the most dangerous approved gaps. All other verified, monitor and insufficient-evidence items remain lower in the Full Gap Inventory.
8. Risk order is not the same as score order. The lowest surface score never automatically becomes the Primary Gap.
9. The current schema-v5 visual profile remains the canonical detailed report for one location; “v5” never means an older frozen visual presentation.
10. Multi-Location Growth Score adds a parent network profile and links to one full current schema-v5 report for the manager-selected focus location.
11. A Multi-Location package has one shared final Focus Selection of exactly three gaps total, not a second network or location priority set.
12. Every real client page opens directly without a password by default, with an unguessable route and noindex controls. Add server-side password protection only on a direct owner instruction for the named page or package. Nohy V Ruky follows this same contract.
13. `Multi-Location Growth Score`, `Growth Score` and `аудит` are synonyms for the canonical `growth_score_audit` intent. A new assignment starts the same manager interview; existing-case and governance intents follow `#canonical-authoring-route`.
14. Every approved audit is registered automatically in the internal project catalog. Public listing is separate and requires a synthetic report or explicit client permission.
15. Every client audit page lives under `https://caesthetic.com/score/`; no satellite or third-party host is canonical.
16. Audit-intent detection runs before repository/project routing. The connected repository cannot suppress the mandatory opening or redirect the audit into its own product context.
17. Every current location report uses `schemaVersion=5`, `templateVersion=growth-score-report-template/5.2.0`, one unnumbered Intro and the exact nine-section cockpit. Schema v4 is historical/read-only and cannot be approved, regenerated or delivered as a current v5 report.

## 1. Authority map

| Question | Authority |
|---|---|
| Product, Four Surfaces, funnel, human approval and owner promise | `docs/ssot/CAESTHETIC.md` |
| Metrics, weights, evidence, coverage, schema v5, template `5.2.0`, the unnumbered Intro and nine-section location cockpit | `docs/caesthetic/growth_score_spec.md` |
| Creation sequence for both audit formats | this file |
| Valerie Petra walkthrough | `docs/ssot/CAESTHETIC_GROWTH_SCORE_WALKTHROUGH.md` |
| Global competitor method | `docs/ssot/COMPETITIVE_DECISION_ANALYSIS_STANDARD.md` |
| Runtime records and validation | `scripts/caesthetic/growth-score-workflow.mjs` |
| Location report rendering | `scripts/caesthetic/render-growth-score.mjs` |
| Synonym detection and mandatory interview response | `scripts/caesthetic/growth-score-intent-router.mjs` |
| Approved-project discovery and safe catalog rendering | `scripts/caesthetic/growth-score-project-catalog.mjs` |
| Satellite-to-production publication | `docs/ssot/CAESTHETIC_GROWTH_SCORE_PUBLISH_CONTROL_PLANE.md` |

The Royal Petrol/CARD_NETWORK materials are reference prior art only. CAESTHETIC reuses the useful concepts of branch registry, declared-versus-reviewed coverage, branch competitor maps, confidence states and network-level repeated patterns. It does **not** inherit internal verified datasets, rating-only health labels, exact network claims not reproduced from current public evidence, CARD_NETWORK pricing or its product funnel.

## 2. Two output formats, one factory

The platform unit is an `audit_project`, not a clinic, but the approved CAESTHETIC production vertical remains mandatory. A project may enter production only when `vertical_context` resolves to `aesthetic_practice`, `dental_practice` or `beauty_salon` and its customer-choice journey has meaningful, publicly observable Search, Website, Social and Reputation surfaces. The Research Alignment Card must return `not_applicable` instead of inventing scores when those surfaces or a meaningful public decision journey do not exist.

The generic audit wrapper remains an internal platform capability only and is **not approved for CAESTHETIC production without explicit vertical approval**. An unsupported `subject_type` cannot bypass the `vertical_context` enum, freeze a research brief, create an approved report, enter the completed catalog or reach client delivery. Adding a vertical requires a versioned product decision plus coordinated schema, rubric, template, renderer and test release; it is not achieved by mapping an arbitrary subject into the `practice` object.

| Format | Internal research unit | Client deliverable |
|---|---|---|
| `single_location` | One resolved public business location | One direct-link Growth Score v5 page |
| `multi_location` | One declared network, its reviewed locations, shared assets and local assets | One direct-link network-analysis page plus one linked direct-link Growth Score v5 page for the focus location |

For Multi-Location:

- the deliverable is one parent network-analysis page plus one linked direct-link Growth Score v5 page;

- the network page is the delivery entry point;
- its hero says how many locations were declared and how many were actually reviewed;
- it explains shared versus location-specific gaps;
- it shows repeated patterns and the best observed public-surface practices inside the network;
- it names the manager-selected focus location;
- it contains one navigation link: `View the full Growth Score for [Location]`;
- the child location page links back to the network page;
- both pages use the same approved fact set, Focus Selection and access group;
- the link between pages is navigation, not a second commercial CTA;
- there is no aggregate Network Score `/100`.

Do not call a location the network's best or worst business performer. Public evidence supports only statements such as `strongest observed public Search surface among the reviewed locations` or `highest-risk observed public gap`.

## 3. Roles and decision rights

| Role | Must do | Must not do |
|---|---|---|
| Manager | assign the audit, answer the robot's intake, review the complete Russian audit and its evidence, select the focus location for Multi-Location, choose the final Top 3 Focus Gaps, approve the report and deliver it | rely on the robot's draft as final judgment; silently introduce unsupported facts |
| Robot / AI | interview the manager, run quick reconnaissance, propose competitors and scope, collect public evidence, build the complete inventory, propose risk order and repair paths, compile approved pages | use closed data; claim unreviewed findings are approved; make final Focus Selection; publish or deliver without human approval |
| Method owner | approve global changes to rubrics, prompts, templates and learning releases | promote one client correction into global canon automatically |

The manager's information is `self_reported` context until independently verified through public evidence. It may guide entity resolution and research questions, but it cannot increase score coverage or become Class A evidence by itself.

## 4. Canonical gates and case progression

The existing machine states remain authoritative. The following mandatory gates are stored inside the case/draft/review trail and do not invent new record types:

```text
score_case created
→ Manager Interview complete
→ research scope recorded by AI
→ researching
→ complete Russian audit ready (first manager review artifact)
→ named-human evidence review
→ named-human Focus Selection
→ verified fact set frozen
→ report review
→ approved report
→ direct-link access QA
→ delivered
→ closed
```

No later gate may compensate for a missing earlier gate. In particular:

- no intermediate manager approval before the complete Russian audit; research requires resolved subject/public scope, not `research_alignment.status=approved`;
- no final compilation before named-human Focus Selection;
- no render publication before approved report;
- no delivery before configured-access QA.

An approved report authored in `zaomir/caesthetic` enters production only through the exact-SHA, allowlisted control plane in `CAESTHETIC_GROWTH_SCORE_PUBLISH_CONTROL_PLANE.md`. Ordinary DEC-829 mirror sync is not publication. Both single-location and the atomic Multi-Location parent/focus-child package use the same gate.

## 5. Gate 1 — mandatory Manager Interview

For a new audit assignment classified under `#canonical-authoring-route`, the robot opens with the exact sentence: **`Вы создаёте новый аудит? Ответьте на вопросы.`** It then shows the structured interview. It must reuse facts already present in the assignment and ask only for missing information. It must continue with targeted follow-ups until the mandatory card is complete or explicitly blocked.

### 5.1 Questions for both formats

The robot asks for:

1. audit format: one location or multi-location;
2. business/trading name and known aliases;
3. official website and known public profiles;
4. exact city/region/country and public address for the target location;
5. what the business sells and how the manager understands its core offer;
6. priority services/treatments/products to use as research context;
7. target customer or patient-choice market as manager context;
8. relevant languages and final report locale;
9. known competitors and why the manager considers them relevant;
10. the client's stated concern, request or reason for the audit;
11. known rebrand, relocation, duplicate listing, closure or ownership ambiguity;
12. intended recipient, delivery language and manager responsible for approval;
13. any public URLs or prior public observations already collected;
14. explicit exclusions or scope constraints.

### 5.2 Additional Multi-Location questions

The robot also asks for:

1. the expected complete location list;
2. which locations are believed active, closed, moved or rebranded;
3. which website, booking, social and reputation assets are shared;
4. which assets are location-specific;
5. whether different locations serve materially different markets or service mixes;
6. any manager-suspected weak location, treated only as context;
7. any location that must not be included and the reason.

### 5.3 Forbidden intake

The robot must not request or use as audit evidence:

- CRM, EHR or patient records;
- GA4, GSC, ad-account or vendor credentials;
- revenue, profit, leads, bookings, conversion or show-rate data;
- call, WhatsApp, email or reception transcripts;
- internal staffing, training or workflow assertions;
- mystery-shopper calls, messages, form submissions or appointment creation;
- PHI or unnecessary personal data.

If the manager volunteers such information, record only the minimum necessary self-reported context, exclude it from evidence and explain that the audit conclusion must be reproducible from public sources.

### 5.4 Interview completion

The robot returns a Manager Intake Card showing:

- supplied fields;
- robot-resolved public identifiers;
- unanswered mandatory fields;
- self-reported assumptions;
- conflicts requiring clarification.

The gate passes only when the business can be resolved to at least one unambiguous public identifier and the requested audit format and scope are clear.

The context-resolution order remains: **resolve practice identity → resolve `vertical_context` → resolve `report_locale` → freeze research brief**. For Multi-Location, freeze also the approved branch scope and shared/local asset topology.

## 6. Research preparation — quick reconnaissance and internal scope

After the interview, the robot performs a **quick**, non-scored public check. This is not the full audit.

The quick check may inspect:

- the official site and obvious service proposition;
- Maps/GBP identity and visible location list;
- public social-profile ownership;
- obvious shared versus local assets;
- branded search results;
- candidate local competitors;
- obvious ambiguity, duplicate or stale entities.

The robot records an internal research scope containing:

1. **Business understanding** — a plain-language statement of what the business is, what it sells, to whom and in which market.
2. **Resolved entities** — business, target location or proposed network registry and public URLs.
3. **Audit format** — single or Multi-Location and the exact deliverables.
4. **Research scope** — Four Surfaces, separate Cross-Surface layer and public-only limitations.
5. **Competitor proposal** — names, URLs, geography/type and why each is comparable.
6. **Multi-Location topology** — declared, found and unresolved locations; shared and local assets.
7. **Proposed comparison method** — query family, geography, observation windows, review sample and path checks.
8. **Unknowns and exclusions** — what cannot yet be verified and what will remain `Insufficient evidence`.
9. **Planned output** — what the robot will research and what the manager will later decide.

### 6.1 Competitor proposal rules

For one location, propose 3–5 competitors: relevant local alternatives plus a category or positioning reference only when useful.

For Multi-Location:

- identify a compact local comparison set for each reviewed location where geography materially changes customer choice;
- propose the full 3–5 competitor CDA set for the likely focus-location candidates;
- do not force one national competitor list onto every branch;
- preserve comparable geography, query, review window and customer task;
- public ads show visible strategy, not effectiveness.

### 6.2 No intermediate work-review request

The research scope is not sent for APPROVE/CLARIFY before the Russian audit. AI resolves routine research choices itself, records changes and continues. If sources cannot confirm a service or ownership, disclose the uncertainty in the audit; do not ask the manager to review research fragments. Ask only for an indispensable identifier or user-controlled login when it is genuinely necessary for access, never for approval of AI work. Preserve existing alignment approvals without replaying them.

## 7. Gate 3 — full public research

After recording scope, collect dated, reproducible evidence across exactly:

1. Search / Google Business Profile;
2. Website;
3. Social;
4. Reputation / Reviews;
5. Cross-Surface Consistency as a separate, unweighted layer;
6. Competitive Decision Analysis as a cross-cutting, unscored decision layer.

Mandatory platform pass (`platform-access-pass/1.0.0`, owner decision 2026-09-06): inspect Instagram, Facebook, TikTok, YouTube and Google Maps / GBP for every new or explicitly resumed research scope. Follow `docs/ssot/CAESTHETIC_4444_CONSISTENCY_STANDARD.md` §5.1 for ownership discovery, source types and per-platform coverage. Prefer available Aside, or another available browser with a user-authorized research session. Ordinary sign-in to read public material is allowed; it does not grant access to private audit evidence or require clinic/admin credentials.

If sign-in is required to continue, immediately remind the user to sign in directly in the named browser with the exact source URL and blocked material types. Never request passwords or 2FA codes in chat. Continue independent accessible research, retain the pending source, then retry it after sign-in and update coverage. A login prompt alone must not be labelled private content, absent evidence or completed research. Public YouTube/Maps sources need no login when already readable. Keep all five platform records even when discovery or access fails; retain actual provenance and sample limits. This is an in-task reminder, not a scheduled notification or permission to send messages/react/publish.

Every candidate evidence item retains:

- business and location identity;
- surface and canonical metric id where applicable;
- source URL, screenshot/export reference or reproducible path;
- collection date/time;
- method and comparable window;
- proposed Class A or labelled Class B status;
- reviewer status;
- limitations and supersession link.

Unknown, inaccessible, stale, unsupported or contradictory evidence remains unavailable. Never convert missing evidence into zero.

### 7.1 Public-only boundaries

Allowed:

- public Maps/GBP, SERP, directories and reproducible public geo-grid evidence;
- public website pages and measured PageSpeed/Lighthouse data;
- public booking/enquiry navigation only up to non-submission;
- public, practice-owned social profiles and dated content samples, using the automated collector governed by `docs/caesthetic/growth_score_spec.md` §2.3 when public access and platform rules permit reliable collection;
- public ratings, reviews and owner responses under disclosed windows;
- public competitor surfaces using the same comparison task.

Forbidden:

- sending a form, message or test enquiry;
- making a call or appointment;
- claiming internal causes such as reception, CRM, staffing or training;
- claiming revenue, patient, lead, conversion or operational impact;
- presenting a public competitor's visible activity as proof of commercial effectiveness.

### 7.2 Multi-Location collection

For every declared location, record one of:

- `reviewed`;
- `not_found`;
- `ambiguous`;
- `closed_or_moved_publicly_observed`;
- `excluded_by_approved_scope`.

Build:

- a branch registry;
- a location × Four Surfaces comparison matrix;
- a shared/local asset map;
- repeated network patterns;
- location-specific gaps;
- best observed public-surface patterns inside the reviewed network;
- a focus-location shortlist.

One shared-site or shared-social defect is one systemic gap, not a duplicate gap for every location. Use `Observed in N of M reviewed locations` unless every declared active location was actually reviewed.

## 8. Gate 4 — Internal AI Report and candidate danger order

The robot compiles an internal, non-publishable report containing:

- resolved scope and coverage;
- one defensible objective strength;
- complete candidate evidence;
- proposed scores where coverage gates pass;
- complete Gap Inventory;
- proposed binding constraint;
- proposed competitor decisions;
- proposed `Do Not Fund Yet`;
- draft Treatment Opportunity Matrix, Provider Visibility Map, Trust Chain, categorical Patient Friction Index and candidate `Do Not Promote Yet by Treatment` holds, derived only from the already collected Growth Score evidence;
- Repair Plan for every verified gap;
- candidate risk order;
- candidate Primary Gap and exactly two candidate Supporting Gaps;
- for Multi-Location, a focus-location recommendation and the alternative shortlist.

### 8.1 Candidate risk order

The robot may rank candidates as `critical`, `high`, `medium` or `monitor` and assign an internal `candidate_rank`. The explanation must cite approved candidate evidence and separately address:

1. observable obstruction of discovery, trust, enquiry or booking;
2. evidence strength, recurrence and freshness;
3. breadth across surfaces or locations;
4. shared-asset/systemic scope;
5. observable disadvantage against the approved competitor set;
6. dependency or binding-constraint role;
7. remediation dependency and 30-day feasibility.

Risk order is a decision aid, not a financial-loss model. Do not estimate lost patients or revenue. Do not derive the order mechanically from the lowest surface score.

The Top 3 candidate gaps are visually separated in the internal report as `Robot recommendation — manager approval required`. The internal report must never look like a delivered client cockpit.

## 9. Gate 5 — named-human review and final Focus Selection

Only after the complete Russian audit exists, the named manager reviews that document and must:

1. verify entity and branch scope;
2. approve or reject source lineage, dates and collection method;
3. approve or reject every proposed Class A fact and publishable metric score;
4. review Class B methods and assumptions;
5. confirm or correct the competitor set and decision summary;
6. group duplicate observations into repair initiatives;
7. for Multi-Location, select exactly one focus location;
8. select exactly one Primary Gap and exactly two Supporting Gaps;
9. ensure every selected gap is verified and has approved Class A evidence;
10. assign at least two `close_in_30_days` gaps;
11. allow at most one `start_in_30_days` gap;
12. confirm the Primary Gap as the binding constraint;
13. approve exactly one `Do Not Fund Yet`;
14. approve or reject treatment mapping, provider resolution, trust inferences, friction classifications and every proposed treatment-specific promotion hold; absence of an approved hold is not permission to promote;
15. record rationale, name and timestamp.

The manager normally chooses from the robot's highest-risk candidates. The manager may reject or reorder them when evidence, dependency or 30-day feasibility requires it, but must record the reason. Human approval, not AI rank, controls publication.

After approval:

- the selected Primary Gap is displayed first and marked `1`;
- Supporting Gaps are displayed next as `2–3`;
- every remaining verified gap moves below into `Fix next` or backlog;
- monitor and insufficient-evidence items remain visible lower in the inventory;
- the risk labels and ordering shown to the client are the human-approved version.

For Multi-Location, the one shared Top 3 selection must affect the focus location directly or affect a shared network asset used by that location. Other branch-only problems stay in the network inventory and do not silently become Sprint scope.

## 10. Gate 6 — fact-set freeze and final compilation

Create an append-only review trail and freeze a versioned verified fact set. Final scores are calculated deterministically. Final narrative may use only:

- facts in the frozen set;
- visibly labelled Class B items whose method and assumptions were approved;
- the named-human Focus Selection;
- the approved competitor decisions and Do Not Fund Yet;
- the five reviewed decision views, whose references resolve only to existing frozen Growth Score evidence.

Any new fact requires a new review event, fact-set version and approval. AI approval, an unnamed reviewer or a visually plausible draft is insufficient.

### 10.1 Russian-first approval and translation release

For every new non-Russian deliverable, the manager reviews the complete internal pilot in Russian and records `APPROVE` before translation begins. The approved facts, evidence references, scores, binding constraint, ordered Top 3, Do Not Fund Yet and Repair Plans are frozen. Translation may change presentation language only and requires named-human translation QA.

For Multi-Location, the Russian pilot always contains both the network parent and the focus-location child. They are approved and translated as one package. Release validation must compare both localized pages with both approved Russian pages and block publication when the project/access identity, fact-set version, focus location, evidence, scores or frozen decisions differ.

## 11. Client page contracts

### 11.1 Growth Score v5

Render one unnumbered Intro immediately before the counted cockpit. Its kicker is `YOUR GROWTH SCORE · HOW TO READ THIS REPORT`; it explains the four public surfaces reviewed, the constraint-first purpose, the recommended reading order, 4444 as CAESTHETIC's demand-language alignment product and the four implementation choices without creating a service commitment. It also shows the shared orientation cards `01 UNDERSTAND`, `02 PRIORITIZE` and `03 ACT`. `vertical_context` adapts nouns/context and `report_locale` localizes the copy inside this one shared Intro; neither changes approved facts or decisions.

Then render exactly nine counted sections in this order:

1. Gap Map (`gap-map`);
2. Focus Gaps (`focus-gaps`);
3. Sprint Fit (`sprint-fit`);
4. Repair Paths (`repair-paths`);
5. Do Not Fund Yet (`do-not-fund`);
6. Full Gap Inventory (`gap-inventory`);
7. Evidence and competitors (`evidence-and-competitors`);
8. Scores and methodology (`scores-and-methodology`);
9. Next step (`next-step`).

The nine sections preserve the full v5 decision package: diagnosis, executive context and the four derived treatment/provider/trust/friction views live in Gap Map; the unscored `Do Not Promote Yet by Treatment` view lives with the global decision in Do Not Fund Yet; complete remediation stays in Sprint Fit and Repair Paths; evidence, competitors, scores and limitations retain their dedicated combined sections. Sprint Fit translates the approved priority into applicable 4444 deliverables—priority-service demand language, booking-intent queries, shared service/provider/location vocabulary, query allocation, content cadence, honest-review/owner-response system and consistency verification—then contains the post-enquiry explanation or Lead-to-Revenue Map followed by the first contextual Check500 section. Next step carries all four implementation paths, honest `Why CAESTHETIC / Why the 30-Day Sprint`, client ownership/no lock-in, at most one evidence-backed Sprint CTA with price confirmed after scope review to implement the approved 4444 priority, and the second Check500 section immediately after that primary offer. Both Check sections derive from `check500-section/en-US/1.0.0`. The derived views add no source, surface, weight, score, automatic constraint/Top 3 selection or automatic promotion decision.

The page shows the exactly three human-approved highest-risk Focus Gaps first. Scores remain secondary, `/100` is absent from the hero, and there is at most one evidence-backed Sprint CTA plus exactly two always-visible `check500-two-placement/1.0.0` sections. Both Check sections use `check500-style/1.0.0`; the final instance remains visually secondary to the primary Sprint offer. Their standard visibility is product presentation, not proof of an internal leak or a case-specific recommendation. A name change, duplicate cleanup, redirect, schema repair or other isolated technical task may remain in the instructions, but must not replace 4444 as the primary commercial story.

### 11.2 Multi-Location Growth Score

All newly authored packages use additive profile `multi-location-growth-score/1.2.0` while retaining `schemaVersion=5` and `templateVersion=growth-score-report-template/5.2.0`. Older packages without a profile marker and frozen profile-1.1 packages remain readable; they are not silently upgraded.

Render the same shared unnumbered Intro first, adapted only to network/locations wording, then one parent network cockpit with the same nine-section narrative order:

1. Network Gap Map;
2. Focus Gaps;
3. Sprint Fit;
4. Repair Paths;
5. Do Not Fund Yet;
6. Full Network Gap Inventory;
7. Locations, evidence and competitor comparison;
8. Scores, coverage and methodology;
9. Next step.

The hero must state:

- network name;
- `N of M declared locations reviewed`;
- research date;
- public-only method;
- selected focus location;
- `View the full Growth Score for [Location]`.

Before those coverage details, the hero renders an Executive Network Decision Summary with **Protect / Fix first / Shared issue / Pilot / Scale rule / Decision required**. These fields are frozen with the approved diagnosis and do not create a Network Score.

The child page is a complete current schema-v5 Growth Score for that focus location. Each selected gap carries `shared_asset`, `repeated_pattern` or `focus_location` scope. The parent and child show the same ordered Top 3, one shared binding constraint and one Do Not Fund Yet. The parent may compare per-location surface evidence where coverage passes, but it must not create an aggregate Network Score.

The parent profile additionally requires:

- a validated branch registry and declared-versus-reviewed count;
- a shared/local public-asset registry;
- one reviewed Journey Graph reference for each reviewed location, including explicit `not_assessed` artifacts;
- repeated-pattern records with affected location IDs, evidence references and exact `N of M reviewed` counts;
- a location × Four Surfaces matrix using `Protect | Watch | Fix now | Needs verification`;
- separate internal location comparison and external local-competitor comparison;
- network-scope and pilot/replication acceptance fields on every selected gap.
- a four-criterion focus-location decision card with evidence references and the explicit `not_business_performance_ranking=true` assertion;
- per-selected-gap `execution_owner`, `accountable_role`, `public_baseline` and `day_30_public_check`;
- approved propagation candidates with source/target locations, public evidence, standardization rule and limitation;
- a publication approval card matching the named reviewer, selected focus location and ordered Top 3, with `public_sources_only=true`.
- one approved `decisionViews` projection for every reviewed location, including explicit approved `not_assessed` projections where evidence is insufficient;
- `network.decision_intelligence` review matching the named report reviewer, with source policy `existing_growth_score_evidence_only` and every automation flag false.

The parent does not merge every location into one graph. In section 1 it renders a derived Network Risk Profile and approved focus-selection criteria before the internal location × Four Surfaces comparison, followed by a Network Overview and the five network decision views derived from approved per-location projections. Section 5 groups approved treatment-specific holds by affected location beneath the one global Do Not Fund Yet decision. Section 7 shows a compact named-comparator decision summary, then retains external competitor and metric/technical evidence in separate disclosure groups without repeating the internal matrix. The parent links to the ordinary detailed Journey Graph of the focus location. The focus child uses single-location wording, not the network Intro.

The parent renders its exact approved Top 3 once in section 2 as compact decision cards. Client-visible card summaries show scope, affected-location count, pilot, observed surface/journey, why the issue matters, reachable result, accountable ownership, public baseline and Day-30 public check. Evidence IDs, dependencies, sprint detail and implementation instructions remain available under native progressive disclosure. Section 3 converts those same priorities into Days 1–10, 11–20, 21–30 and a Day-30 protect/iterate/scale decision. Section 4 shows HQ/local/shared responsibility and rollout gates. Section 6 may surface approved replication candidates. Section 8 makes the public-evidence boundary explicit. Section 9 asks the CMO to approve pilot, owners and scale gate. The first four locations are visible; larger registries and matrices retain additional rows under native disclosure. Raw package states and evidence references remain unchanged and auditable.

A selected gap must affect the focus location directly or through a shared asset used by it. Other branch-only gaps remain below in the Full Network Gap Inventory. The package parent has exactly two always-visible `check500-two-placement/1.0.0` sections and may have at most one separate evidence-backed implementation CTA: the first Check follows the post-enquiry explanation or map, and the second follows the primary Sprint offer. The child has navigation back to the parent implementation decision and no commercial section or CTA.

## 12. Direct-link access, privacy and optional protection

Every real audit package opens directly without a password by default. Retain:

- unguessable route slugs;
- `noindex,nofollow,noarchive,nosnippet`;
- exclusion from every sitemap;
- existing private/unlisted catalogue state and no-store controls.

This default also applies to Nohy V Ruky and to both the Multi-Location parent and focus child. A shared `access_group_id` may retain package identity; it does not itself enable authentication.

Add password protection only after a direct owner instruction naming the page or package. Record the instruction source and affected routes under the access standard. For that explicitly requested mode, use server/edge validation, rate limiting or cooldown for repeated failures and an `HttpOnly`, `Secure`, `SameSite` cookie after success. Parent and child then share the requested session.

Never embed a password, password hash or comparison secret in HTML, client JavaScript, report JSON or the repository. Any explicitly requested protection stores its salted hash only in protected runtime configuration.

Demo/synthetic reports remain clearly labelled synthetic and excluded from real-client routing. Removing a password does not approve a diagnostic conclusion, public catalogue listing or client publication.

## 13. Walkthrough

The walkthrough is compiled only from the approved report and frozen fact set under `docs/ssot/CAESTHETIC_GROWTH_SCORE_WALKTHROUGH.md`.

- A single-location package uses the normal approved location walkthrough.
- A Multi-Location package uses one package walkthrough that begins with network coverage and repeated public patterns, then explains the focus location, shared binding constraint, approved Top 3 Focus Gaps and one Do Not Fund Yet.
- The same package walkthrough may be embedded or linked from both pages; a second video is not mandatory.
- The walkthrough never introduces a gap, competitor claim or priority absent from the approved pages.

## 14. Delivery

After render, direct-link access (or explicitly requested protection), mobile, link, evidence and walkthrough QA:

1. record case/report/fact-set/focus-selection versions;
2. record unlisted route, package identity and access mode; record the instruction source only if protection was directly requested;
3. record intended recipient and manager/operator;
4. record delivery channel and timestamp;
5. record walkthrough status and any delivery failure;
6. for single-location, send the location page link;
7. for Multi-Location, send only the parent network page link; the focus-location link is inside it. Supply a password only when directly requested for that package.

The case becomes `delivered` only after the attempt is recorded. Historical approved reports remain immutable. A Sprint, Day-30 review or later review is a new business state and artifact.

## 15. Fail-closed exceptions

| Exception | Required response |
|---|---|
| Manager has not completed the interview | keep case blocked; ask the missing targeted questions |
| Business or branch identity is ambiguous | request one public identifier; do not merge entities |
| Research scope has not been approved | no approval is required; AI records the scope and proceeds to the Russian audit |
| Competitor set is disputed | record the correction and comparison limits; continue preparing the Russian audit |
| Public evidence is missing | show `Insufficient evidence`; do not guess or use internal data |
| Fewer than three verified eligible gaps | deliver the complete Russian audit with explicit unfilled priorities and `evidence_incomplete`; do not invent Focus Gaps or stop before the document |
| No named-human Focus Selection | internal Russian authoring is allowed; no final fact freeze, approved client rendering or delivery |
| Multi-Location coverage is partial | disclose `N of M reviewed`; prohibit network-wide claims |
| No approved focus location | block Multi-Location publication |
| Direct-link access or explicitly requested protection QA fails | block delivery until the configured mode works |
| Post-approval correction | supersede through a new draft/fact-set/report version and reapprove |

## 16. Record mapping

The current logical record types remain:

```text
score_case
candidate_evidence
verified_fact_set
draft
review_event
approved_report
learning_candidate
rule_release
```

Store the new factory checkpoints without inventing parallel truth:

- `score_case`: audit format, manager intake, declared locations, alignment version/status and manager owner;
- `candidate_evidence`: public evidence and location/asset scope;
- `draft`: Internal AI Report, candidate risk order and candidate Focus Selection;
- `review_event`: alignment approval, evidence decisions, focus-location decision and final Focus Selection;
- `verified_fact_set`: approved public facts and competitor evidence;
- `approved_report`: single page or Multi-Location package references, access group and delivery state.

Runtime schema changes require implementation and tests in `scripts/caesthetic/growth-score-workflow.mjs`; this document does not make an unimplemented field silently operational.

## 17. Audit project architecture

### 17.1 Repository storage

Every audit, including a draft, has exactly one repository card at
`docs/audits/caesthetic/growth-score/cases/<project_id>/case.json`. This shared
tree is mirrored bidirectionally between `zaomir/grainee-v2` and the public
`zaomir/caesthetic` satellite. New client working folders must not be created
under `docs/projects/caesthetic/clients/`; that legacy tree is retained only for
historical provenance.

The card is the stable navigation record. Repo-safe report records live under
the same case folder and contain dated public evidence plus report decisions.
The card may also point to corresponding production artifacts in
`site-caesthetic/score/**`, but those paths are outputs, not satellite authoring
paths. Rendered client HTML, previews, passwords, hashes, tokens, private
attachments, CRM data and contact lists are not part of the shared audit store.

The storage contract is verified by `scripts/caesthetic/audit-storage.mjs` and
`tests/caesthetic/audit-storage.test.mjs`. The generated navigation index is
`docs/audits/caesthetic/growth-score/index.generated.json`; it must never be
edited by hand.

Every approved project resolves to this minimum platform record:

| Field | Contract |
|---|---|
| `project_id` | Stable non-secret identifier; unique across the catalog |
| `subject_type` | Internal classification only; it cannot expand the approved `vertical_context` enum or change v5 scoring weights |
| `audit_format` | `single_location` or `multi_location` |
| `display_name` | Internal resolved entity name |
| `locations` | One resolved location or the declared/reviewed network registry |
| `report_state` | Only `approved_report` enters the completed-project catalog |
| `report_refs` | Parent and child routes as applicable, all under `caesthetic.com/score/` |
| `catalog_visibility` | `private`, `synthetic` or explicitly approved `public_case` |
| `access_group_id` | Runtime reference for real packages; never a password or hash |
| `prepared_at` | Report evidence/preparation date |
| `repository_access` | Exactly `zaomir/grainee-v2` and `zaomir/caesthetic` for the shared audit package |
| `evidence_policy` | `public_sources_only`; private operational data is stored outside the shared package |

Single-location projects have one standalone v5 report reference. Multi-Location projects have one parent network reference and one child v5 focus-location reference. The parent and child share the same project/package identity and access group.

Projects outside the three approved verticals may be retained only as internal research candidates with `production_eligibility=not_approved`. They stop before Research Alignment approval and cannot receive a current template version, client route or catalog entry until explicit vertical approval is released.

## 18. Canonical intent routing

### 18.1 Repository-independent pre-routing

The pre-router is loaded at the root entry point of every supported repository: `zaomir/grainee-v2`, `zaomir/caesthetic`, `zaomir/raimovdental` and `zaomir/artemis`. It runs before local `read_first`, project manifest or knowledge-domain selection. Therefore a Growth Score/audit mention inside another repository still resolves to the CAESTHETIC `growth_score_audit` intent and begins with the same mandatory sentence. Routing starts the interview; it does not establish vertical eligibility. Unsupported verticals remain blocked under §2 before research or production.

The trigger is state-aware. When an audit interview is already active, a message such as `это новый аудит` is an answer, not a new trigger: the robot continues with missing questions and does not repeat the opening. Repository-independent routing does not authorize copying CAESTHETIC audit runtime into satellite repositories; production remains in `zaomir/grainee-v2` and on `caesthetic.com`.

The router normalizes case, Unicode dashes and spacing, then resolves all of these to `growth_score_audit`:

- `Growth Score`;
- `Multi-Location Growth Score` and its dash/spacing variants;
- Russian `аудит` and ordinary grammatical forms;
- English `audit` may be accepted as a convenience alias, but does not create a second intent.

The only allowed initial action is `start_manager_interview`. The router returns the exact Russian opening, the complete questionnaire, `public_open_sources_only` and the `resolved_subject_and_public_scope` prerequisite (no human approval). It does not start research, select competitors or create a draft report from a bare mention.

After `audit_format` is answered, `scripts/caesthetic/growth-score-intent-router.mjs` is the fail-closed template router. `single_location` resolves only to `createGrowthScoreReportTemplate()`. `multi_location` resolves only to `createMultiLocationGrowthScoreReportTemplate({ packageRole: "network_parent" })` for the package parent and the same factory with `packageRole: "focus_location"` for the location child. Every resolved route carries `check500-section/en-US/1.0.0`, `check500-two-placement/1.0.0`, `check500-style/1.0.0` and the locked reference hash. The single-location report and network parent own `mid_report` plus `final_alternative`; the focus child owns neither. Unknown formats, mixed roles or missing Multi-Location roles outside the parent default fail closed instead of falling through to a generic template.

## 19. Catalog and site route contract

| Route/artifact | Purpose | Visibility |
|---|---|---|
| `/growth-score/` | Canonical product explainer and external request intake | public |
| `/audit/`, `/audits/`, `/multi-location-growth-score/` | Synonym aliases to `/growth-score/` | noindex redirect |
| `/score/` | Safe catalog of synthetic demos and explicitly approved public cases | noindex |
| `/score/<unguessable-slug>/` | Real standalone report or Multi-Location parent | unlisted/direct-link |
| `/score/<unguessable-parent>/<unguessable-child>/` | Optional Multi-Location focus-location v5 child | unlisted/direct-link |
| `docs/audits/caesthetic/growth-score-projects.generated.json` | Complete internal catalog of approved audits | repository/internal only |
| `site-caesthetic/score/catalog.json` | Sanitized public listing data | synthetic or consented only |

`scripts/caesthetic/growth-score-project-catalog.mjs` recursively discovers every `approved_report` in `site-caesthetic/score/**/report.json`. The CAESTHETIC build regenerates the internal catalog, the sanitized public JSON and `/score/index.html`; `--check` fails CI on drift. Therefore a newly approved report enters the internal catalog without a second manual registry edit.

Real projects default to `private`. A real client appears publicly only when the report declares `catalog.visibility=public_case`, `catalog.public_listing_approved=true` and a separate safe `catalog.display_name`. Private names, locations and unguessable routes must not enter either public catalog artifact. Catalog generation is fail-closed on leakage, duplicate `project_id`, invalid format or a route outside `https://caesthetic.com/score/`.

## 20. Production acceptance checklist

An audit is deliverable only when all are true:

- manager interview completed without relying on the manager to remember the required inputs;
- business, location/network scope, vertical and locale resolved;
- vertical is one of `aesthetic_practice`, `dental_practice` or `beauty_salon`; unsupported verticals are `not_approved` for production;
- Research Alignment Card version approved by a named manager;
- competitor proposal approved or corrected before full research;
- only public, dated and reproducible evidence used;
- Four Surfaces, Cross-Surface and applicable competitor analysis complete;
- one reviewed `decisionViews` artifact presents the five unscored views from existing approved evidence only; unsupported mappings are `not_assessed`, all automation flags are false, and named-human inference/promotion-hold approval passes;
- full Gap Inventory exists;
- internal AI candidate risk order exists and is marked non-publishable;
- named manager selected one Primary plus exactly two Supporting Gaps;
- at least two selected gaps can close in 30 days and at most one can only start;
- exactly one Do Not Fund Yet approved;
- verified fact set frozen and Class A/coverage gates pass;
- Growth Score uses schema v5, template `growth-score-report-template/5.2.0`, the shared unnumbered Intro and the exact nine-section detailed location report;
- Multi-Location, when used, has a validated parent network profile and one linked current schema-v5 focus-location page;
- parent and child share project/access identity, ordered Top 3, binding constraint and Do Not Fund Yet;
- every reviewed location has a registry record, comparison row and reviewed Journey Graph reference;
- every repeated pattern declares exact affected locations, evidence and N-of-M coverage;
- every selected gap has approved scope plus focus-location pilot and later-replication acceptance evidence;
- current Multi-Location profile marker is present on new parent and child reports;
- focus location has four approved selection criteria with public evidence and is explicitly not presented as a business-performance ranking;
- Network Risk Profile counts are derived from the comparison matrix, not stored or scored;
- each selected gap has approved HQ/local/shared ownership, accountable role, public baseline and Day-30 public check;
- propagation candidates and compact competitor decision summary are evidence-backed and limitations are visible;
- public-evidence boundary distinguishes observable public findings from unassessed internal conversion/economics;
- internal publication approval matches the named reviewer, focus location, ordered Top 3 and `public_sources_only=true`;
- internal location comparison is separate from external competitor analysis;
- internal location comparison appears once, before the Top 3, while external competitor and technical evidence remain progressive disclosures in section 7;
- the Top 3 appears once as decision cards with complete detail available under native disclosure;
- focus-child navigation clearly returns to the parent network analysis and the parent implementation decision;
- the package exposes exactly two always-visible `check500-two-placement/1.0.0` sections derived from `check500-section/en-US/1.0.0` and at most one evidence-backed implementation CTA on the parent, with navigation-only return on the child;
- the parent explains `caesthetic-4444-commercial-core/1.0.0`, links the primary `price confirmed after scope review` Sprint action to the approved 4444 priority and does not center the sale on an isolated naming or technical repair;
- no aggregate Network Score, average location score, revenue inference or best/worst-business label is shown;
- anonymous direct-link access and robots controls pass QA; only directly requested protection requires shared-session/password checks;
- walkthrough uses only approved content;
- manager delivery is recorded.

**Canonical factory loop:**

```text
Manager Assignment
→ Manager Interview
→ Quick Reconnaissance
→ Research Alignment Approval
→ Full Public Evidence
→ AI Candidate Risk Order
→ Human Focus Selection
→ Approved Client Pages
→ Direct-link Delivery
```


## 2026-09-06 — Catalog-bound selection before report publication

Apply `docs/ssot/CAESTHETIC_PRODUCTS_AND_SERVICES.md` §2.1 (`report-value-gate`),
owner directive #1521, before publishing findings, answers, priorities, repair
plans or offers. Every client-visible task maps to a supported catalog module
and its actual eligibility/horizon. An out-of-catalog task stays internal until
a named CAESTHETIC manager discusses and explicitly decides its exact publication
and scope. A general implementation request is not that case-specific decision.

Separate patient-choice/enquiry materiality from the value of CAESTHETIC delivery.
Do not justify a Sprint with an isolated outdated name, typo or other easy
DIY correction. Small observations belong in a compact final team-fixes section;
they are not lost-client evidence or a Top 3 sales argument. A quick but genuinely
urgent broken-path fix should be disclosed for immediate correction, without
inflating the paid scope. First-month selection requires evidence, a supported
intervention, meaningful client value, feasible deliverable/dependencies and a
verification criterion. Missing research is not itself a business leak. If the
material priority set is not yet supported, research further rather than fill
it with minor errors. Preserve the human selection gate and the existing
Primary + two Supporting schema. Longer/recurring eligible work is shown later.
The optional $500 Check remains the separately authorized post-enquiry branch.


