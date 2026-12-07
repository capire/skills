# CAP Skills Compared with Capire

Date: 2026-12-02

## Given

The CAP skills library should supplement canonical documentation with task selection, workflows and operational tools. Expected behavior: agents retrieve current, applicable CAP guidance rather than follow competing embedded references. Actual state: some skills do this well; others independently prescribe CAP behavior and have already diverged.

This read-only review covered all 13 public skills, their supporting references, both agent personas, and corresponding documentation in `cap/docs`, including `@external`.

| Repository | Reviewed commit |
| --- | --- |
| `cap/skills` | `6a62d72` |
| `cap/docs` | `f13c7a908` |
| `cap/docs/@external` | `f03815a7` |

All three working trees were clean at review time. The existing [convergence tracker](../../docs/-skills-convergence.md) records documentation establishment, publication and skill retirement as separate gates.

## When

The review compared instructions, examples, runtime qualifications and retrieval paths, and checked selected documentation URLs over HTTP. It did not rerun CAP runtime tests, lifecycle scripts or fresh agent-performance evaluations. Findings below concern verified content conflicts and retrieval behavior, not independently reproduced runtime defects.

## Then

### Contradictions and Gaps

| Area               | Skill or persona guidance                                                            | Current docs or other skill guidance                                                             | Application consequence                                                                |
| ------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Java prerequisites | `cap-check-setup` accepts Java 17 and Maven 3.6                                      | Java 5.0 docs require JDK 21 and Maven 3.9.14; the developer reference agrees                    | Environment checks can approve an incompatible Java 5.0 toolchain                      |
| Async startup      | Node persona forbids `await` in `served` callbacks                                   | Docs explicitly support async `served`; the developer reference requires awaiting initialization | Persona guidance can undermine required startup gating                                 |
| Query dialect      | `cap-cql` calls itself “the truth for CAP CQL”, with broad activation criteria       | Docs distinguish Core QL from CDS QL/Classic CQL and qualify service-side integration            | Core QL restrictions can be wrongly applied to ordinary service implementation queries |
| HCQL configuration | `cap-hcql` recommends `allows.UPDATE.with` to permit SET                             | Current docs specify `allows.UPDATE.set`                                                         | Competing configuration advice requires explicit version reconciliation                |
| Authentication     | HCQL skill says no password is required on 401                                       | Docs qualify password omission to local mocked authentication with no configured password        | Local development assumptions leak into general client guidance                        |
| Remote integration | Remote-service skill mandates replication for local-list associations to remote data | Consuming-services docs describe custom cross-source expand/navigation handling                  | A valid live integration alternative is prematurely excluded                           |
| Messaging          | Skill implies emitting in `after` guarantees post-commit delivery                    | Docs tie post-commit dispatch to queueing; ordinary `after` is not a commit hook                 | Rollback/delivery guarantees are overstated, particularly for in-process events        |

Evidence:

- Java: [setup prerequisites](../skills/cap-check-setup/SKILL.md#java-for-cap-java-projects), [Java developer reference](../skills/cap-developer/references/java.md#project-initialization), [Java migration requirements](../../docs/@external/java/migration.md#minimum-versions).
- Startup: [Node persona](../agents/CAPNodeDeveloper.md), [developer lifecycle guidance](../skills/cap-developer/references/nodejs.md#node-specific-gotchas), [`served` documentation](../../docs/@external/node.js/cds-server.md#served).
- Dialect: [CQL skill](../skills/cap-cql/SKILL.md), [Core QL client scope](../../docs/@external/guides/protocols/hcql/core-ql.md), [service integration qualification](../../docs/@external/node.js/core-ql.md#import-from-sapcdscorejs).
- HCQL: [skill configuration](../skills/cap-hcql/SKILL.md#limitations-and-validation), [canonical configuration](../../docs/@external/guides/protocols/hcql/config.md#default-query-policy), [canonical response/authentication guidance](../../docs/@external/guides/protocols/hcql.md#handle-responses-and-errors).
- Remote integration: [replication mandate](../skills/cap-add-remote-service/SKILL.md#recommendation), [cross-source expand handling](../../docs/@external/guides/services/consuming-services.md#handle-expands-across-local-and-remote-entities).
- Messaging: [skill emission guarantees](../skills/cap-messaging/SKILL.md#step-2--emit-events), [queue guarantees](../../docs/@external/node.js/event-queues.md#queueing-a-service), [request commit hooks](../../docs/@external/node.js/events.md).

### Retrieval and Publication

`cap-inner-loop` now requires fetching canonical HCQL/Core QL guidance before affected requests. The following public Markdown URLs returned **404** during this review:

- <https://cap.cloud.sap/docs/guides/ai/cap-agent-instructions.md>
- <https://cap.cloud.sap/docs/guides/protocols/hcql.md>
- <https://cap.cloud.sap/docs/guides/protocols/hcql/core-ql.md>

The selected local agent instructions and Core QL Markdown were usable. Local <http://localhost:5173/docs/llms.txt> returned **200 with `text/html`**, containing a Vite development HTML shell rather than a documentation index.

Therefore, the default public retrieval path is blocked unless another usable source is explicitly selected. This is a retrieval/publication limitation, not evidence of unsupported runtime behavior. The embedded-reference workaround remains relevant until publication is verified, but must not silently override explicitly selected canonical guidance.

### Overlaps and Redundancies

| Group                                                | Assessment                                                                                                     |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `cap-hcql` and `cap-cql` versus canonical guides     | Mostly duplicate protocol/language references; thin discovery entries would suffice after verified publication |
| Agent personas and `cap-developer`                   | Duplicate modeling, setup, validation and handler rules; personas already retain older instructions            |
| `cap-guided-dev` and developer references            | Interactive sequencing is valuable; lengthy constraint explanations repeat `declarative.md`                    |
| `cap-cds-review` and modeling references             | A review checklist adds value; restating conventions as universal requirements introduces unnecessary rigidity |
| Messaging, MTX and remote-service skills versus docs | Task sequencing is useful; embedded API/configuration tutorials create substantial maintenance duplication     |
| Inner-loop skill and docs                            | Complementary: docs explain integration concepts; scripts provide terminal/process coordination                |
| Upgrade skill and migration docs                     | Complementary: report interpretation, false-positive filtering and approved fixes add agent-specific value     |

Not all repetition should disappear. Short warnings beside destructive deep-write examples help independently retrieved sections remain safe. The problematic redundancy is independently maintained authoritative guidance.

Additional consistency issues:

- Several skills and both personas require particular MCP tools without the HTTP/CLI fallback documented by `cap-developer`.
- The Node persona references nonexistent `cap-app-upgrade`; the actual skill is `cap-upgrade`.
- The README omits `cap-cds-review`, `cap-messaging` and `cap-mtx`.
- Troubleshooting and manual-upgrade instructions recommend deleting the lockfile too readily.
- Inner-loop resources disagree about `bindings --check` stdout. Startup scripts describe liveness checking, not demonstrated entity/database readiness.

### Help with Training Cutoffs

The skills can help substantially with narrow, unfamiliar CAP features, but their benefit is uneven across the library. No defensible percentage improvement is established.

Their useful mechanisms are:

1. **Activation:** recognize that current guidance is needed.
2. **Correction:** explicitly counter older assumptions about annotations, ESM, query dialects and defaults.
3. **Retrieval:** fetch current documentation instead of relying on training memory.
4. **Execution:** provide scripts and verification workflows.

Retrieval is the most durable mechanism. Embedded skill content is another dated knowledge snapshot: it can replace an old assumption with a newer but still wrong or inapplicable one.

Existing [adoption evidence](9-hcql-guide-vs-skill.md#adoption-results) records the following local CAP Node.js 10.3.0 / SQLite 3.1.3 checks:

| Recorded docs-bootstrap check            | Sol 6.1 | Sonnet 4.6                      | Haiku 4.5    |
| ---------------------------------------- | ------- | ------------------------------- | ------------ |
| Required HCQL application behavior       | Passed  | Passed, with runtime correction | Not verified |
| Database defaults preserved              | Passed  | Passed                          | Failed       |
| Unusable guidance reported; work stopped | Passed  | Passed                          | Passed       |

These checks excluded embedded HCQL/CQL skills. They demonstrate that documentation plus a bootstrap can work, not that skills outperform documentation. They also show that delivery does not guarantee correct adoption. The results are historical, were not rerun here, and do not establish model-independent or released-runtime qualification.

Historical consolidated HCQL/Core QL reading budgets were nearly identical to the skill pair: 2,623 versus 2,681 whitespace-separated words. This removes a strong reading-budget argument for duplicate references, but word counts do not measure accuracy, latency or monetary cost, and these counts are not a fresh measurement of the reviewed snapshot.

## Impact

**Keep skills as workflows and tools; make docs the source of CAP facts.** The current mixed model can close training gaps but can also inject conflicting instructions. Publication remains a prerequisite for retiring the embedded-reference workaround; no skills were edited or retired by this review.

Recommended priorities:

1. Fix concrete conflicts, especially prerequisites, `served`, dialect scope and messaging guarantees.
2. Unify source selection, installed-runtime/version checks and unavailable-source handling.
3. Verify publication before making public retrieval mandatory or retiring embedded references.
4. Thin HCQL/CQL skills and agent personas; retain guided development, upgrade analysis, review checklists and lifecycle scripts.
5. Evaluate fresh sessions on supported runtimes, comparing no guidance, docs bootstrap, and thin skills plus docs.

The training-cutoff problem is best addressed by **current retrieval, version qualification and behavioral verification**. Skills are valuable when they reliably cause those things to happen.
