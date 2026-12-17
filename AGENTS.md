# AGENTS.md — caesthetic Cursor Agents satellite

> **Google Workspace (Gmail, Admin SDK, Drive, Docs, Calendar) — SSOT для любого агента:** `docs/ssot/GOOGLE_WORKSPACE_ENGINE.md` в `zaomir/grainee-v2` (локально `~/Projects/grainee/docs/ssot/GOOGLE_WORKSPACE_ENGINE.md`; VDS `ssh vps2402 'cat /var/www/grainee-v2/docs/ssot/GOOGLE_WORKSPACE_ENGINE.md'`; из облака/любого репо `gh api repos/zaomir/grainee-v2/contents/docs/ssot/GOOGLE_WORKSPACE_ENGINE.md --jq .content | base64 --decode`). Кросс-репо указатель: `docs/ssot/GOOGLE_WORKSPACE_CROSS_REPO_POINTER.md` там же. Читать до любой работы с доменом, ящиком, Gmail, Admin SDK, DWD, DKIM/SPF/DMARC, Drive/Docs/Sheets/Calendar. Доступ: сервис-аккаунт `id-evo@blissful-bonsai-485617-s0.iam.gserviceaccount.com` (Client ID `104216074659092579558`), ключ `/etc/evo/google_service_account.json` на `vps2402`; DWD 28 скоупов в двух тенантах — админы `ceo@fcbioo.ru` (тенант 1, primary `steit.cc`) и `aleksandr@khairullaev.ru` (тенант 2).

<!-- durable-agent-execution:v1 -->
## Durable execution / restart
Before long-running work or retry, read `.agent-execution/README.md` and the
existing task checkpoint. Use bounded atomic iterations; persist pending intent
before side effects and verified evidence/next action after each significant
unit. UI stream is not state. Reconcile pending operations and skip matching
verified work on restart. Run `python3 .agent-execution/check.py` before ship.
This execution adapter preserves all project, privacy, merge, sync and deploy
authorities below; it does not activate scheduling or outreach.
<!-- /durable-agent-execution:v1 -->

## 0. Universal Growth Score audit pre-router (highest priority)

Apply this rule before repository/project routing. It triggers on any mention or
semantic equivalent of `аудит`, `Growth Score`, `Multi-Location Growth Score`,
`score`, `diagnostic`, `audit report`, `проверка бизнеса`, `поиск утечек`, `Top
3 gaps` or `binding constraint`.

Before any substantive work, resolve the current `zaomir/caesthetic` `main`
and read the following authorities from that same current ref, in order:

1. `docs/ssot/CAESTHETIC.md`
2. `docs/ssot/CAESTHETIC_GROWTH_SCORE_CLIENT_REPORT_STANDARD.md`
3. `docs/caesthetic/growth_score_spec.md`
4. `docs/ssot/CAESTHETIC_GROWTH_SCORE_PRODUCTION_SOP.md`
5. `docs/caesthetic/GROWTH_SCORE_NEXT_VERSION_JOURNEY_GRAPH.md`
6. `docs/ssot/CAESTHETIC_LEAD_TO_REVENUE_CHECK.md`
7. for competitor work: `docs/ssot/COMPETITIVE_DECISION_ANALYSIS_STANDARD.md`
8. for evidence or impact work: `docs/ssot/EVIDENCE_AND_IMPACT_STANDARD.md`
9. for publication work: `docs/ssot/CAESTHETIC_GROWTH_SCORE_PUBLISH_CONTROL_PLANE.md`

Items 1–6 are mandatory for every matched task; items 7–9 are mandatory when
their stated scope applies. If a required authority is missing, unreadable or
unavailable on the resolved current `main`, stop and report `BLOCKED: missing
authority <path>`. Do not reconstruct canon from chat/model memory or a lower
authority.

Authority order is:

`active master SSOT → Client Report Standard → growth_score_spec → Production SOP → implementation profile → working docs`.

Four Surfaces means exactly Search/Google Business Profile, Website, Social,
and Reputation/Reviews. Cross-Surface Consistency, Lead Intake,
Lead-to-Revenue and Paid Ads are not a fifth surface.

If there is no active `growth_score_audit` interview, the first sentence must
be exactly: **`Вы создаёте новый аудит? Ответьте на вопросы.`** In the same
response ask for: new/existing audit; business/project name and aliases;
official public links; single/Multi-Location format and location list; business
model, offer and audience; priority services/products; known competitors;
client goal; language, recipient and approving manager; network shared/local
assets and focus-location candidate; constraints. Use open sources only and
block full research until Research Alignment approval. If the interview is
already active, continue with missing questions without repeating the opening.
For a request as simple as `сделай аудит X`, the first operational action is
the authority preflight above and launch of the canonical audit workflow, not
research into X. This rule is identical in every supported repo and always
routes runtime to CAESTHETIC in `zaomir/grainee-v2`.

Before taking any audit action, read and enforce
`docs/projects/caesthetic/GROWTH_SCORE_AGENT_ENFORCEMENT.md`. It is the
mandatory local adapter pinned to the canonical Growth Score production SSOT.
Any conflict is fail-closed: report `BLOCKED: audit policy drift`; never choose
the weaker rule.

**Compound Engineering never runs before or around this pre-router.** Any CE
skill, plan, autonomous pipeline, reviewer or generated artifact is subordinate
to this section and to the mandatory audit adapter.

This repository is the **Cursor Agents** surface for CAESTHETIC.

| | |
|--|--|
| Knowledge domain | `caesthetic` |
| Agents project | `zaomir/caesthetic` (this repo) |
| Production SSOT + deploy | `zaomir/grainee-v2` → `site-caesthetic/` → https://caesthetic.com |
| Sync | Bidirectional DEC-829 — see `docs/projects/caesthetic/AGENTS_SATELLITE.md` |

## Read first

1. `START.md`
2. `docs/projects/caesthetic/GROWTH_SCORE_AGENT_ENFORCEMENT.md`
3. `docs/ssot/CAESTHETIC.md`
4. `docs/projects/caesthetic/AGENTS.md`
5. `agents/manifests/caesthetic.yaml`
6. `STRATEGY.md` for the short agent-facing strategy index
7. `CODING_STANDARDS.md` for review criteria
8. `docs/compound-engineering/README.md` when using Compound Engineering
9. for website & landing tasks: `docs/ssot/WEBSITE_STUDIO_STANDARD.md`

## Website & Landing Page Engineering (Solokumi / Aesthetic Direct-Response)

When a task involves creating, redesigning, reviewing, auditing, or optimizing websites, landing pages, marketing funnels, or public web surfaces:
1. **Mandatory SSOT Authority:** Read `docs/ssot/WEBSITE_STUDIO_STANDARD.md` and `docs/ssot/IMPECCABLE_WEBSITE_AGENT_STANDARD.md`.
2. **Step 0 — Founder Intake & Competitor Ad Spy:**
   - **Founder Intake Interview:** Run the mandatory 7-question interview with the founder (§4.2) to establish the Hero offer, ICP/JTBD, top customer fears, proof inventory, Tripwire, calculator economics, and anti-attributes (pre-fill with known facts from repo).
   - **Competitor Intelligence:** Run `python3 scripts/spy_landing.py "<niche>" "<GEO>"` to scrape and deconstruct competitor funnels running $\ge 30–60$ days in Meta Ads Library before designing from scratch.
3. **Persuasion Architecture:** Implement the 7-block Aesthetic Direct-Response structure:
   - Hero with instant reactive switcher (dosage/plan) + trust badges;
   - Product physics & fear removal;
   - Contrast comparison table (product vs traditional approaches);
   - Interactive tier/margin calculator with dynamic pricing;
   - Verifiable social proof & batch evidence;
   - Objection-closing FAQ (SPIN methodology from top sales calls);
   - Low-friction tripwire CTA (test batch at wholesale price).
4. **Visual Standards (Anti-Slop):** Deep `#090B0E` canvas, `#12161C` glassmorphic cards, soft ambient background glows (`filter: blur(80px)`), `Space Grotesk` + `Plus Jakarta Sans` typography, monospace badges.
5. **GEO / AI-SEO:** Provide `/for-llm` (clean Markdown specs for LLMs) and configure `robots.txt` for `GPTBot`, `PerplexityBot`, and `ClaudeBot`.

## Expert Dental / RAIMOV task router

When a task mentions Expert Dental, RAIMOV, RAIM SMILE, clinic legal forms,
SQNS or electronic signing, read
`docs/external/grainee-v2/expert-dental/.mirror-manifest.json`, then the mirrored
`AGENTS.md`, `docs/projects/healthcare-ecosystem/AGENTS.md`,
`docs/projects/raimovdental/AGENTS.md` and the relevant mirrored SSOT/legal
files. The mirror is generated from current `zaomir/grainee-v2` and uses a
hybrid bidirectional policy.

- Non-PHI project documents may be edited directly in the mirrored
  `docs/projects/healthcare-ecosystem/**`, `docs/projects/raimovdental/**` and
  `docs/raimov/**` trees. The managed worker writes those allowlisted changes
  back to the same relative paths in `grainee-v2` and refreshes the mirror.
- Never edit mirrored legal, runtime, SSOT, deploy or agent-routing files;
  corrections to those paths route to `zaomir/grainee-v2` authority.
- Concurrent divergent edits fail closed. The manifest hash is the sync base;
  a successful writeback does not create a second SSOT.
- Never place patient records, PHI, secrets, credentials, private folders or
  raw recordings in this repository.

## Compound Engineering execution layer

Compound Engineering is an **execution and institutional-memory layer**, not a
new source of product truth. Configuration lives in
`.compound-engineering/config.yaml`; its artifacts live under
`docs/compound-engineering/`.

Authority order for any CE-enabled task:

1. current explicit user instruction, subject to mandatory safety/policy gates;
2. this universal pre-router plus the mandatory Growth Score adapter/canonical SOP;
3. canonical CAESTHETIC SSOT and project agent instructions;
4. repository routing/sync/deploy rules in `AGENTS.md` and `START.md`;
5. `STRATEGY.md` as a short index;
6. CE plans, solutions, pulse reports and other generated artifacts.

A lower layer must never silently weaken a higher one. Stop the affected action
and report the conflict when necessary.

For non-trivial software changes, prefer the governed loop:

`brainstorm (if needed) → plan → work → simplify → review → verify → PR → compound`

Risk-bearing changes — audit gates, routing, access/privacy, pricing,
publication, sync/deploy, integrations, data handling, or any silent-pass
verification mechanism — require durable guardrails, verification evidence and
review before merge. Well-bounded autonomous pipelines such as `lfg` are
allowed only after requirements are settled and only while every repository
specific gate remains enforceable. They must not merge or deploy around human
or canonical-repo gates.

Cross-provider model review is opt-in by default (`cross_model_review_mode:
off`). Do not enable it for secrets, credentials, PII/PHI, client-identifiable
private data or other material that must stay inside the active provider
boundary.

After a verified non-trivial fix or workflow discovery with reusable value,
capture the learning in the configured CE `solutions/` store. Prefer updating
or consolidating overlapping guidance instead of creating contradictory docs.

## Do

- Edit CAESTHETIC site, SSOT, working docs, scripts and tests under mirrored trees (`SYNC_MANIFEST.yml`)
- Keep four-surface model, human approval on Growth Score, no fabricated proof
- For trivial, mechanical, low-risk changes: existing direct completion path remains allowed when no higher-priority gate requires a PR
- For non-trivial/risk-bearing changes: branch → plan/guardrails → implementation → verification → structured review → PR/CI → merge through normal authority → sync Agents↔grainee → deploy from grainee if runtime
- After merge/completion, capture reusable learning when the task produced a non-trivial verified lesson

## Do not

- Deploy from this repo
- Invent clinic/practice facts or outcome guarantees
- Edit protected pricing without gates
- Commit secrets or client-identifiable data
- Mirror or recreate `site-caesthetic/private/`
- Edit protected paths under `docs/external/grainee-v2/expert-dental/**`;
  only the explicit non-PHI project-document allowlist above is writable
- Open `grainee-v2` for CAESTHETIC-only chats (use **this** project in Cursor Agents picker)
- Let a CE artifact, autonomous pipeline or reviewer bypass Research Alignment, Focus Selection, publication, access, sync, deployment or other canonical gates
- Use the trivial fast path for behavior, policy, routing, pricing, privacy, publication, sync or deployment changes merely to avoid review

## Desktop IDE

Open multi-root workspace from grainee: `caesthetic.code-workspace`  
Or open this repo folder alone in Cursor Desktop.

## Cloud / Mobile Agents

1. Cursor → Cloud Agents → Environment for **`zaomir/caesthetic`**
2. Start agent chats on project **caesthetic** (not grainee-v2)
3. Setup guide: `docs/projects/caesthetic/CURSOR_AGENTS_SETUP.md`

<!-- BEGIN dsh-orchestrator policy (managed by adopt.sh; do not edit inside this block) -->
## Orchestration: DSH + Local LLM + Antigravity

- **Playbook:** `~/Projects/infrastructure/orchestrator` (repo `zaomir/dsh-orchestrator`, private). DSH tools: `mcp__orchestrator__local_ask`, `antigravity_run`, `antigravity_followup`, `antigravity_review`, `antigravity_models`, `orchestrator_status`.
- **Lane order:** deterministic shell/git/tests → `local_ask` (free local text) → `antigravity_run` (code and UI) → DSH (judgment, acceptance, integration). Do not use a model where a command suffices.
- **Task Packet:** every delegated task gets `.orch/tasks/<id>/brief.md` from `.orch/templates/task-packet.md` (installed by `adopt.sh`; fallback: `~/Projects/infrastructure/orchestrator/templates/task-packet.md`). One brief = one executor = one bounded result; the executor does not see the chat.
- **Context firewall:** DSH does not read whole logs/files. Compress with `local_ask`, read `git diff --stat` and the tail of tests, open files only by line range.
- **Acceptance:** `DONE` is a claim. DSH runs tests/lint/build (G1) and reviews the diff (G2); L2+ gets independent review (G3). Batch all remarks into ONE `antigravity_followup`; maximum two rounds.
- **Smart escalation (R2/R3):** for security, money, irreversible actions, production migrations, architecture, or two failed cheap attempts, run `antigravity_review` before merge/deploy — default `claude-sonnet-5-5-high`, `claude-opus-5-5-high` for critical. Max two smart calls per task including follow-ups and a re-review (R1 `hydrogen-high` also counts); different model family from the executor where possible; log `risk` and the verdict in `.orch/ledger.jsonl`.
- **Limits:** lower the AGY model tier → switch family (Gemini → Claude) → DSH takes the reasoning while local/shell take the mechanics. Never repeat an unchanged failed call.
- **Ownership:** one writer per file set; parallel work in separate worktrees; checkpoint `.orch/tasks/<id>/result.md` and `.orch/ledger.jsonl`.
- **Security:** no secrets in briefs; Antigravity runs with full permissions only inside project directories, never `/` or `$HOME`.
<!-- END dsh-orchestrator policy -->

