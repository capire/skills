---
name: cap-diagnostics
description: Diagnose CAP failures or check development setup. For ordinary server lifecycle, use cap-inner-loop.
license: Apache-2.0
---

# Diagnose CAP problems

Start with the observed symptom or requested setup check. Establish the project, runtime, profile and relevant installed versions; ask only for missing information needed to choose the next check.

Select the relevant checks below, not a full inventory.

- Keep diagnosis read-only. Starting an application can connect to external services or initialize persistence; agree on the intended environment before reproducing.
- Preserve user work, lockfiles, intentional configuration and running processes. Apply only approved fixes; do not turn diagnosis into an unsolicited upgrade or reset.
- Inspect only relevant configuration/logs and redact credentials, tokens and personal data before sharing evidence.
- Distinguish confirmed causes, hypotheses and unverified behavior. Do not assume a model error, dependency mismatch or native defect from a symptom alone.

## Check a development setup

Inspect the project's manifests, lockfiles and version-selection files first. On a new machine, establish the intended runtime and target CAP version before assessing requirements.

| Scope | Read-only checks |
| --- | --- |
| CAP tooling | `cds version`; identify which installation supplies the command and which runtime the project resolves |
| Node.js | `node --version`, `npm --version`, `npm ls --depth=0`; compare with project engines, version pins and dependency compatibility |
| Java | `java -version`, `mvn --version`; compare the JVM Maven uses, POM/BOM requirements, wrapper and active profiles |
| Deployment tooling | Check only tools needed for the chosen target, such as CF CLI/mbt or kubectl/Helm/pack |

Classify relevant components as **compatible**, **incompatible**, **missing** or **unverified**, with the requirement and its source. Being behind the latest release or having different toolkit/runtime majors is not by itself proof of incompatibility. Local tooling is valid; a global installation is not universally required.

Use current, target-version requirements. Query the registry when a freshness check is requested; report unavailable evidence.

## Diagnose a failure

Capture the failing command/request, expected and actual outcome, error and recent relevant changes. Reuse supplied logs and configuration before rerunning anything.

| Symptom | Next useful checks |
| --- | --- |
| Startup or module failure | Actual stack/error, resolved dependencies, handler module system/discovery and selected runtime/profile; distinguish missing packages from version conflicts |
| Wrong database or remote connection | Effective configuration for the failing profile, contributing config/bindings and startup connection output; Java also requires its Spring configuration/profile |
| Port conflict | Identify the listener and its project/process ownership; reuse the intended server or propose another port instead of killing an arbitrary listener |
| HTTP 404 or routing failure | Actual served address, protocol and service path, metadata/discovery and addressed keys; an adapter-root 404 alone does not establish application failure |
| HTTP 401/403 | Selected authentication, credentials and roles, service/entity/operation restrictions, instance policy and protocol guards; do not bypass denials to make a check pass |
| Missing, ignored or invalid data | Effective model/projections/keys, query and payload, applicable validation/authorization, persisted state and write path; distinguish draft from active data |
| Build or deployment failure | First meaningful build/deployer error, selected target/profile, generated artifacts and relevant bindings; local startup is not deployment qualification |

For CAP Node.js, inspect only the relevant configuration branch, using the actual profile:

```sh
cds env get requires.db --profile <profile>
cds env get requires.<service> --profile <profile>
```

CLI configuration is not proof of another running process's environment. Preserve plug-and-play database defaults in standard Node.js setups; do not add `cds.requires.db` overrides merely because configuration looks sparse.

When model resolution matters, compile the affected model, for example `cds compile srv`, and inspect the result. Compilation does not establish persistence, authorization or protocol behavior. In Java, inspect generated types and actual Maven/Spring logs.

If more logging detail is needed, select a relevant logger, such as `DEBUG=sql` or `DEBUG=remote` for Node.js, or the appropriate Java logging category. Manage server lifecycle through `cap-inner-loop`; do not pipe a long-running watcher into `head` or start a second server without checking the existing one.

## Verify a fix or escalate

Reproduce through the original boundary and confirm the required outcome. For data writes, check stored state, identity, sibling preservation and rejection/rollback where relevant; HTTP success alone is insufficient. For authorization, include an allowed control as well as the denied request.

If supported behavior still contradicts the contract, retain a small reproducer and relevant version/configuration evidence. Separate application policy from compensation for a verified native gap; do not add speculative guards, relax tests or infer repair from a neighboring fix.

Resolve uncertain APIs and support claims using the selected documentation source, otherwise targeted pages from [Capire's index](https://cap.cloud.sap/docs/llms.txt). If the fix requires migration, use `cap-upgrade`; if guidance is unavailable, state the limit rather than substituting remembered syntax.

Report **cause or current hypothesis → evidence → proposed fix → verification**. If blocked, state what is missing and the smallest next check. Bound further investigation by a concrete decision.
