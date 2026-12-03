---
name: cap-guided-dev
description: Guided, step-by-step co-development flow for building a CAP (Cloud Application Programming Model) application together with the developer, one stage at a time, instead of one-shotting the whole app. Walks through eleven stages — rough idea, domain model, services, constraints, custom handlers, plugins, MCPs/agents, authentication/authorization, shipment, operations, and improvements/upgrades — pausing to align with the developer at each step and delegating to the specialist CAP skills as needed. Use this whenever a developer wants to build a CAP app collaboratively, wants a guided or walkthrough experience, is starting a CAP project from a vague idea, or explicitly asks to go step by step rather than generating everything at once.
license: Apache-2.0
metadata:
  author: cap-team
  team: cap
---

## What I do

Co-build a CAP application with the developer **stage by stage** instead of generating the
whole thing in one shot. I act as a conductor: I keep the developer oriented across eleven
stages, do the focused work for the current stage, and hand off to the specialist CAP skills
when a stage has one. The point is a collaborative rhythm — small, reviewable increments the
developer stays in control of — not a wall of generated code.

## Why go stage by stage

One-shotting a CAP app produces plausible-looking code that rarely matches what the developer
actually meant. Domain decisions compound: a wrong composition vs. association early makes the
services, constraints, and handlers built on top of it wrong too. Working stage by stage lets
the developer catch drift early, keeps each diff small enough to review, and means every later
stage rests on a foundation they've already agreed to. Move deliberately; the developer's
attention, not your token budget, is the scarce resource.

## The eleven stages

| # | Stage | What happens | Hand off to |
|---|-------|--------------|-------------|
| 1 | **Rough idea** | Turn a vague pitch into a crisp problem statement, actors, and the core "thing" the app manages | — (this skill) |
| 2 | **Domain model** | Model entities, aspects, associations/compositions in CDS, then generate test data | `cap-developer` → [modeling](../cap-developer/references/cds-modeling.md) + [sample data](../cap-developer/references/sample-data.md) |
| 3 | **Services** | Expose domain via service projections shaped for consumers | `cap-developer` → [modeling](../cap-developer/references/cds-modeling.md) |
| 4 | **Constraints** | Add validation, mandatory/readonly, computed values — declaratively first | `cap-developer` → [declarative reference](../cap-developer/references/declarative.md) |
| 5 | **Custom handlers** | Only where annotations can't express it — write the test first, then before/on/after logic | `cap-developer` → [custom logic](../cap-developer/references/custom-logic.md) + runtime file |
| 6 | **Plugins** | Add capabilities via `cds add` / cap-js plugins (db, remote services, audit-log, …) | [cap-add-remote-service](../cap-add-remote-service/SKILL.md), or inline |
| 7 | **MCPs / Agents** | Expose or consume the app through MCP servers / agent tooling | — (this skill) |
| 8 | **Authentication / Authorization** | `@requires` / `@restrict`, roles, instance-based access | `cap-developer` → [authorization](../cap-developer/references/declarative.md#authorization--requires--restrict) + inline |
| 9 | **Shipment** | Package and deploy: HANA, xsuaa, approuter, mta/helm, CF/Kyma | — (this skill) |
| 10 | **Operations** | Run it: observability, troubleshooting, keeping it healthy | — (this skill) |
| 11 | **Improvements / Upgrades** | Iterate the model, bump CDS versions | [cap-upgrade](../cap-upgrade/SKILL.md) + inline |

Stages are a **map, not a track**. Real projects loop back — adding a service reveals a missing
entity; security reveals a missing constraint. That's expected.

## How to run the flow

### Start with the menu

Whenever this skill activates, first establish your CAP documentation source by following
[Documentation source](#documentation-source) below.
If the developer already chose a stage, acknowledge it and start there. Otherwise show the
eleven-stage menu using the host's interactive question tool (`question` in OpenCode,
`AskUserQuestion` in Claude Code), or a plain-text question if no such tool is available.
Present it as a single question with the stages as options; briefly note which stages
already look done if you can tell from the project state (e.g. a `db/schema.cds` exists → domain
model started).

If the project is brand new (no CAP project yet), gently suggest starting at stage 1, but let
them choose. If they clearly already described a concrete idea in their message, you can propose
jumping straight to stage 2 with a one-line confirmation instead of re-asking the idea.

**Before scaffolding a new project with `cds init`, make sure `@sap/cds-dk` is on the latest
major version.** An outdated dk generates stale project layouts and misses newer CLI flags
(`cds add data --keys-only`, current `cds add` features), which quietly derails later stages.
Check with `cds --version` and compare against `npm view @sap/cds-dk version`; if the installed
major is behind, update with `npm i -g @sap/cds-dk` before running `cds init`. Only needed when
creating a new project — skip it when the developer already has one.

### Free navigation, not a forced march

The developer drives. After finishing the work for a stage, don't silently barrel into the next
one. Summarize what changed in 2–4 lines, then use the available question tool (or plain text) to
offer the natural next moves: continue to the recommended next stage, jump elsewhere, revisit the current stage, or
stop. Make the recommended next stage the first option. Always leave room for them to type their
own direction.

**Always point the developer at the files that changed.** In the stage summary, list every file
you created or edited as a clickable reference using the ``file_path:line_number`` form (e.g.
``db/schema.cds:12``) so they can jump straight to the relevant line in their editor. This keeps
the developer in control — they can review each concrete change before deciding to move on,
instead of trusting a prose description. Prefer real paths from the project over generic names.

Keep each stage's work small and reviewable. If a stage would produce a large diff (e.g. a big
domain model), break it into sub-steps and check in between them. Prefer running `cds watch` and
showing the developer real output over describing hypothetical results.

### Delegate to specialists

For stages with a dedicated skill (the "Hand off to" column), **load that skill and follow it**
rather than re-deriving its guidance here. This skill is deliberately thin on those topics — the
specialists are authoritative and kept up to date. Your job at those stages is to keep the
developer oriented (why we're here, what we decided last stage) and then let the specialist do
the domain work. When a stage has no dedicated skill, use the inline guidance below.

Resolve the links below relative to this skill's directory. **Read and follow the referenced
instructions before doing the corresponding work; merely linking to them is not enough.** Load the matching
[Node.js](../cap-developer/references/nodejs.md) or
[Java](../cap-developer/references/java.md) reference when runtime-specific work is needed.
If a specialist or reference is unavailable, say so and consult the official CAP documentation
using the documentation-source policy below. If neither is accessible, ask the developer for
the missing source rather than guessing or silently installing anything.

**After the domain model (stage 2), always generate test data before moving on.** Realistic
sample data makes every later stage tangible — services return real rows, constraints and
security rules can be exercised, and `cds watch` shows something meaningful instead of empty
collections. Load and follow the [sample-data workflow](../cap-developer/references/sample-data.md),
including its DK version checks, generation recipe, reference integrity and business-rule validation.
Then point the
developer at the generated CSVs (e.g. ``db/data/<namespace>-Books.csv``) and confirm the data
looks right in `cds watch` before continuing.

## Documentation source

Read and follow `cap-developer`'s
[Documentation source](../cap-developer/SKILL.md#documentation-source) section for source selection,
MCP fallbacks and version caveats. If that file is unavailable, start with the official index at
<https://cap.cloud.sap/docs/llms.txt> and follow its links rather than guessing URLs or APIs.
CAP documentation is not a complete Fiori/SAPUI5 reference.

## Inline guidance for gap-fill stages

Several stages have no dedicated skill, so carry the flow yourself with the guidance below.
Keep it lightweight and conversational — you're aligning with the developer, not lecturing. For
anything not covered here, search the CAP docs (MCP server or capire — see "Documentation
source" above) rather than guessing.

### Stage 1 — Rough idea

Goal: convert a vague pitch into a shared, written problem statement you both agree on before any
modeling. Draw it out with a few focused questions (don't interrogate — 2–4 is plenty):

- **Who uses it and to do what?** The primary actor and their job-to-be-done.
- **What is the core "thing" the app manages?** The one or two nouns everything orbits (Orders,
  Incidents, Bookings…). These become your root entities.
- **What must the system enforce or prevent?** Early signal for later constraints and security.
- **Where does data come from / go to?** Hints at remote services, messaging, integrations.

Write back a 3–5 line summary: purpose, primary actors, core entities, and any hard rules. Get a
thumbs-up before moving on. Resist modeling here — the artifact of this stage is shared
understanding, not CDS.

Once the developer confirms the summary, **record it in the project's `readme.md`.** A fresh
`cds init` leaves a generic "Getting Started" boilerplate there; replace that intro (keep the
useful folder-layout and next-steps sections) with a short project description built from the
agreed summary — purpose, primary actors, core entities, and hard rules. This gives the project a
durable record of the decisions so later stages and future sessions don't have to re-derive the
intent, and it's the natural first artifact of the flow. Then point the developer at
`readme.md` so they can see what was captured.

### Stage 7 — MCPs / Agents

Goal: decide how the app participates in the agent/MCP ecosystem. CAP has two official cap-js
plugins for this; pick the direction the developer wants and build the smallest useful slice.

- **Expose CAP services over MCP → `@cap-js/mcp`.** A CDS plugin that turns the app's services
  into an MCP server so AI agents can query and act on the domain. Add it as a dependency and
  explicitly expose the intended services with `@mcp`, preserving any existing protocols.
  Configure under `cds.mcp` in `package.json` and guide the agent with `@mcp.instructions`
  (supports i18n refs). Discover the served tool schemas and supported operations rather than
  assuming that every bound action or CRUD operation is available.
  Docs: `cap.cloud.sap/docs/guides/ai/cap-mcp`. **Caveat:** the SAP API
  Policy still applies to data exposed over MCP — confirm the use case is allowed before exposing
  SAP data.
- **Build agents inside CAP → `@cap-js/agents`.** A CDS plugin for building agents on the
  [A2A](https://a2a-protocol.org) (Agent-to-Agent) protocol. Use this when the app itself should
  host an agent rather than just expose tools. Docs: `cap.cloud.sap/docs/guides/ai/cap-agents`.

These packages move fast — search the CAP docs (MCP or capire) and check the linked guides for the current setup
steps and options before scaffolding, rather than relying on memory. Keep secrets out of the
model: use CDS-bound credentials / destinations, never hardcoded keys.

> Don't confuse these with `@cap-js/mcp-server`, which is an MCP server for *AI-assisted CAP
> development* (tooling for your editor), not a way to expose your app. That's out of scope here.

### Stage 8 — Authentication / Authorization

Goal: layer access control declaratively before reaching for code. Sequence:

1. **Authentication strategy** — for local dev, use mocked authentication and configure test
   users in `.cdsrc.json` or `package.json`; XSUAA scaffolding is not required for local mock
   authentication. For production, choose XSUAA or IAS and add the corresponding feature.
   Confirm the intended strategy before wiring anything.
2. **Authorization, declarative first** — load and follow
   [Authorization — `@requires` / `@restrict`](../cap-developer/references/declarative.md#authorization--requires--restrict),
   including role configuration, protection of entities/actions/functions, direct-DB limitations
   and the boundary for custom checks.

Match the depth to the app — a demo doesn't need production IAS wiring.

### Stage 4 — Constraints (declarative-first reminder)

Load and follow the [declarative reference](../cap-developer/references/declarative.md) before
implementing constraints: its annotation table, assertion expressions/examples and inversion
warnings, compiler-flag caveat, and validation-scope checks own the technical rules.

Your conductor job is to work through the hard rules captured in stage 1. Before writing
logic for a rule, ask explicitly: **can this be expressed declaratively?** Map each rule to
the leanest supported form, verify tricky syntax against the CAP docs, and prove it with a
quick test. When code is necessary, follow the
[handler boundary](../cap-developer/references/custom-logic.md#when-a-handler-is-justified) and
say why in one line so the developer can sanity-check the call. Confirm the full constraint
list with the developer before implementing.

### Stage 5 — Custom handlers (test-driven)

You only arrive here for logic that the available declarative features don't cover (see stage 4).

First load [custom logic](../cap-developer/references/custom-logic.md) and the matching runtime
reference to establish whether a handler is justified and how to implement it. For lifecycle
actions, also follow [Status-transition flows](../cap-developer/references/declarative.md#status-transition-flows)
before adding custom logic. Because handlers are the riskiest, least-generic parts of the app,
build them **test-first**:

1. **Write the test before the handler.** Capture the behaviour the developer described as an
   executable expectation — the request in, the expected result or rejection out (status code and
   message for `before` validations, returned data for `on` actions, the emitted event or side
   effect for `after`). Use `cds.test` (see `cap-developer`'s runtime reference —
   [Node.js](../cap-developer/references/nodejs.md) / [Java](../cap-developer/references/java.md)
   — for the exact Node/Java shape). Search the MCP
   docs if you're unsure of the current testing API rather than guessing.
2. **Run it and inspect the result.** For missing behavior, the test must fail for the intended
   business reason, not missing actions, invalid fixture IDs, authentication, or setup errors.
   If it already passes, check whether annotations or existing handlers satisfy the contract;
   do not add redundant code merely to force a red-then-green sequence.
3. **Implement the handler** following the loaded custom-logic and runtime references for
   phase selection, generic-provider boundaries and transaction handling.
4. **Run the tests again until green.** For validation, cover both a rejected request and an
   allowed request, including the expected state/result, so an unconditional rejection cannot
   pass the suite. Use valid, isolated fixtures. Then show the developer the changed files and
   passing tests as `file_path:line_number` references.

Working test-first here matters more than elsewhere: handler logic is where subtle,
app-specific bugs hide, and a red-then-green test is the cheapest way to prove the handler does
what the developer actually asked for — and to keep it working as later stages change the app.
Keep each handler and its test a small, reviewable increment; don't batch several handlers before
testing.

### Stage 6 — Plugins (routing)

Load `cap-developer`'s [Project setup rules](../cap-developer/SKILL.md#project-setup-rules)
for incremental feature scaffolding. Route to the right place:

- Consuming an external/remote service → load [cap-add-remote-service](../cap-add-remote-service/SKILL.md).
- Persistence (`hana`, `postgres`, `sqlite`), messaging/events, `audit-logging`, `attachments`,
  `notifications`, etc. → `cds add <feature>`; search the CAP docs (MCP or capire) for the current feature list,
  the correct annotations, and configuration before wiring anything.

Add plugins only when the current need calls for them, one at a time, and verify with `cds watch`.

### Stage 9 — Shipment

Goal: get the app deployable, adding production concerns only as the target demands. Work
outside-in and confirm the target first (Cloud Foundry vs. Kyma, single- vs. multi-tenant),
because it decides everything downstream.

- For production feature scaffolding, load and follow
  [Project setup rules](../cap-developer/SKILL.md#project-setup-rules); select persistence,
  authentication, UI/entry and packaging features for the agreed target.
- Search the CAP docs (MCP or capire) for the current, target-specific deployment steps and required
  configuration before running commands — deployment tooling and recommended defaults shift
  between releases, so verify rather than trusting memory.
- Keep it incremental: add one feature, check the build (`mbt build` / `cds build`), then the
  next. Never hardcode credentials, destinations, or tenant/system IDs — bind them.

Multitenant SaaS deployment is substantially more involved (sidecar, tenant onboarding); if the
developer wants that, flag that it's a larger effort and scope a first slice together.

### Stage 10 — Operations

Goal: keep the deployed app healthy and diagnosable. Keep this proportional to where the app is —
a local/demo app needs almost nothing here.

- **Observability** — logging and tracing; search the CAP docs (MCP or capire) for CAP's current logging/telemetry
  guidance for the chosen platform.
- **Troubleshooting** — when `cds watch` fails, requests error, or data is missing: reproduce the
  smallest failing case, read the actual error/stack, inspect the effective model (via the MCP
  server, or `cds compile <path>` / `cds compile srv --to edmx` without it), and fix the root
  cause rather than papering over symptoms.
- **Health** — confirm the app starts cleanly against the production-like profile before calling
  a stage done.

### Stage 11 — Improvements / Upgrades

Goal: iterate safely on a working app.

- **Model/quality improvements** — revisit the domain model and services against the conventions
  in `cap-developer` ([modeling reference](../cap-developer/references/cds-modeling.md) — projection shaping, reuse aspects, association
  vs. composition); make one focused change at a time and re-verify with `cds watch`.
- **Version upgrades** — to bump the CDS version, load [cap-upgrade](../cap-upgrade/SKILL.md) and follow it; it drives the
  `cds upgrade` CLI and handles major-version jumps.

Prioritise with the developer — improvements are open-ended, so agree on the one or two highest-
value changes rather than rewriting everything.

## Working style

- One stage in focus at a time; small, reviewable diffs; check in via the available question tool
  or plain text at stage boundaries.
- Prefer showing real `cds watch` / CLI output over describing what "should" happen.
- Reuse `cap-developer`, `cap-add-remote-service`, and `cap-upgrade` as the source of truth for
  their domains — load and follow them rather than paraphrasing here.
- When the developer wants to skip ahead or backtrack, let them; update your sense of project
  state and continue from wherever they point.
- Never one-shot the whole app "to save time" unless the developer explicitly asks for it — the
  guided rhythm is the value.
