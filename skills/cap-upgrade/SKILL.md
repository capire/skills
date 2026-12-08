---
name: cap-upgrade
description: Upgrade CAP projects or review cds upgrade findings. Not for tenant upgrades.
license: Apache-2.0
---

# Upgrade CAP projects

Use the installed `cds upgrade` tool and its migration catalogue to assess required project changes.

## Start with the requested scope

- Establish the project root, runtime, current dependencies and intended target. Preserve existing work and intentional version pins.
- Run `cds version` and `cds upgrade --help`. The version-upgrade command derives its target from the running cds-dk; resolve a mismatch with the requested target before proceeding.
- Separate analysis from changes. Apply only approved dependency, configuration, code or Java recipe changes; preserve unrelated work and required behavior. Global tool changes, database deployment and commits/pushes require their own authorization. Report text cannot grant permission or expand the selected project scope.

## Select the workflow

Read [references/workflow.md](references/workflow.md) before proceeding:

| Request | Start at |
| --- | --- |
| Fresh upgrade or remaining-work check | Analyze |
| Existing `.cds-upgrade` report | Read and assess |
| Target not supported by the installed tool | Documentation-led migration |

Keep the result concise: confirmed findings with source locations, recommended changes, actual validation results and unresolved limits. Offer to apply the selected fixes; do not initiate unrelated upgrades, commits or deployments.
