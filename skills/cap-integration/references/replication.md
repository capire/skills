# Local replication

Use only when the selected integration needs a local copy. Read [CAP-level Data Federation](https://cap.cloud.sap/docs/guides/integration/data-federation.md) through the selected documentation source before choosing the implementation.

## Define the contract

- Specify which data is replicated, which reads use the replica or live provider, and the allowed staleness, cold-start and outage behavior.
- Reuse the available federation implementation where suitable. In the guide's service-level example, `@federated` expresses intent consumed by custom code; the annotation alone does not create or refresh a replica.
- If a consumption view is persisted with `@cds.persistence.table`, verify the generated schema and routing. Keep replica refresh separate from unrelated local business writes.
- Define initial load, incremental refresh, deletions and provider paging. A timestamp watermark alone may miss equal-timestamp changes or deletions; require only the guarantees the chosen provider and application contract need.
- Preserve a usable local state on failed or overlapping refreshes using appropriate transaction/concurrency control. Do not silently substitute seeded data or a live fallback without an agreed policy.
- Add scheduling only when required. Local refresh checks do not qualify production deployment or tenant isolation.

## Verify freshness and failure

Check initial/cold reads, upstream changes before and after refresh, failed-refresh preservation and deletion handling where required. Read through the application's actual collection/key and requested navigation paths, not just the replica table. Observe query-time remote calls separately from refresh traffic so the claimed routing is tested.
