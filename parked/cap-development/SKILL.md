---
name: cap-development
description: Guidance for designing, building, extending or reviewing CAP (Cloud Application Programming Model) applications in Node.js or Java: domain models, service APIs, constraints, handlers and integration code. Covers domain-first iteration, native features and preserved defaults. Not needed for server discovery/start/stop or ad-hoc requests to existing services, such as listing books.
license: Apache-2.0
---

# CAP Guidance for Coding Agents

<!-- Adapted and revised from capire's guides/ai/cap-agent-instructions.md for the fresh CAP skills baseline. -->

Use for application design and code/model work, including implementing fixes and tests. Do not load this skill merely because a task involves CAP. Operational tasks and requests to existing services need only their relevant skills, tools and protocol guidance.

## Start Small and Grow Vertically

- Start with a minimal domain model; validate intent with the human in small, reviewable increments.
- Go vertically into services and, when in scope, frontends rather than modeling full breadth upfront.
- Add scope and features only when needed. Preserve existing intentional choices; do not reinitialize or add unrelated demo scaffolding.

## Keep Models Simple

- Capture intent in concise, flat entities. Avoid unnecessary structured fields and inheritance hierarchies; use aspects for reuse and separation of concerns.
- Prefer a single immutable primary key, usually a UUID using `cuid` from `@sap/cds/common`. Respect keys required by existing contracts, code lists or external systems.
- Prefer managed **to-one** associations where the owning model can supply foreign keys. Use explicit conditions where required, including to-many relationships. Use compositions for owned document parts, associations for independent references.
- Separate core entities from auxiliary concerns. Split growing subdomains and code lists as needed. Put constraints, status flows, API documentation, access control and UI annotations in separate model fragments.

## Shape Services for Consumers

- Design services as use-case/persona-oriented facades, not automatic exposure of every domain entity.
- Use projections to expose only needed data and operations; denormalize where it serves the consumer. Preserve identities and relationships required by that contract.
- Keep service definitions and implementations together in focused files or `srv/*` subfolders; subfolders are optional.

## Native Features Before Custom Code

- Prefer generic CRUD, declarative constraints, calculated elements and authorization over boilerplate handlers.
- Consider `@assert: (case when …)` for conditional/related-data validation and generic status flows for approve/reject/cancel actions. Check installed-runtime support and feature setup first.
- Integrate through CAP service proxies, such as `cds.connect.to()` in Node.js, not hand-written HTTP plumbing. Use imported APIs and local mocks for inner loops; verify real connectivity and cross-source queries separately.
- Write custom logic only where supported native features fall short; explain why and verify behavior through the intended service boundary.

## Preserve Database Defaults

For standard **CAP Node.js** setup, do not add `cds.requires.db` overrides in `package.json`, `.cdsrc.json` or other configuration sources:

| Package | Defaults |
| --- | --- |
| `@cap-js/sqlite` | SQLite implementation and in-memory database in development |
| `@cap-js/hana` | HANA implementation and production-profile selection |

Inspect effective configuration and startup output instead of generating settings. Preserve intentional non-default configuration. Plugins do not provision HANA or replace service bindings; Java setup follows its own guidance.

## Choose Protocols for the Client

- Prefer HCQL for HTTP requests to supporting Node.js services: REST-style CRUD, Core QL for richer queries. Discover endpoints/contracts; do not infer Java support from Node.js examples.
- Use MCP for clients needing supported MCP tools. Application adapters differ from development-documentation MCP servers; respect adapter contracts and SAP API Policy restrictions.
- Retain OData for clients requiring it, including Fiori UIs; expose both when needed. This does not change CAP's default protocol.
- Do not transfer HCQL client restrictions or Core QL support assumptions to implementation queries. Use APIs supported by the installed runtime.

## Retrieve Only What the Task Needs

- This is the modeling/service baseline: do not fetch full older guides for routine tasks. Load installed specialists only when needed.
- Identify runtime, actual installed versions and relevant configuration. Latest documentation and local drafts do not prove installed-runtime support.
- Use explicitly selected sources, otherwise the links below. Read HCQL/Core QL client guidance before those requests. Resolve other questions through focused sections found in the index or CAP documentation tools; do not guess APIs/URLs.

| Task | Documentation entry |
| --- | --- |
| HCQL client requests | [HCQL](https://cap.cloud.sap/docs/guides/protocols/hcql.md) and [Core QL](https://cap.cloud.sap/docs/guides/protocols/hcql/core-ql.md) |
| Constraint details | [Constraints](https://cap.cloud.sap/docs/guides/services/constraints.md) |
| Lifecycle action details | [Status Flows](https://cap.cloud.sap/docs/guides/services/status-flows.md) |
| Remote integration details | [Integration](https://cap.cloud.sap/docs/guides/integration/index.md) |
| Other unresolved CAP questions | [Documentation index](https://cap.cloud.sap/docs/llms.txt) |

- Canonical location does not guarantee accuracy or efficiency. Use older guides selectively, not as automatic replacements for checked guidance. Reuse content; refresh when scope, dependencies, sources or behavior change.
- If required guidance is unavailable/conflicting, report the limits and agree on an alternative before affected implementation. Do not substitute remembered syntax, start documentation servers or bypass disabled skills.

## Avoid Unsafe Writes and Rabbit Holes

- Prefer inline fields over composition of one merely grouping values; targeted updates for isolated edits. These are preferences, not unsupported-feature claims.
- For deep updates, check support and semantics: supplied full-set collections can delete unlisted children. Verify replacement or sibling preservation; Java delta semantics do not apply to every protocol.
- Verify required identity, stored state and rejection/rollback outcomes, not merely compilation or HTTP success. Do not relax authorization/query guards or replace required atomic operations with client read → compute → write.
- Report the smallest observed contradiction and offer alternatives before extended probes/workarounds. Distinguish preferences, limitations, verified defects and untested assumptions.
- Consult current requirements and release notes for upgrade/new-feature work. Agree on scope; do not initiate unsolicited upgrades or scheduled maintenance.
