# Cross-source navigation and federation

Use when a request combines local and remote data. Read the relevant [Calesi navigation/expand sections](https://cap.cloud.sap/docs/guides/integration/calesi.md#navigation) and [consuming-services guidance](https://cap.cloud.sap/docs/guides/services/consuming-services.md) through the selected documentation source.

## Choose by required behavior

| Approach | Tradeoff |
| --- | --- |
| Live split queries | Current provider data without local storage; depends on provider latency, availability and supported queries |
| Local replica or database federation | Enables local joins/filter/order where supported; introduces refresh, storage or infrastructure requirements |
| Hybrid | Different read paths may have different freshness/outage behavior; make that policy explicit |

An association or list view alone does not require replication. Conversely, declaring an association does not make it a distributed SQL join. Inspect available native/provider support before implementing a split plan.

## Preserve semantics across the split

- For local-parent navigation, resolve the actual parent and complete relation keys while preserving service authorization and handlers. Distinguish absent parent, null foreign key and missing remote target; a request context does not apply service policy to a direct database read.
- For expands, clone before removing remote clauses from local execution. Collect non-null keys, batch within provider limits and correlate results by complete key, not row position. Retain local enrichment and remove temporary helper fields outside the public contract.
- Preserve requested nested selection/filter/order and per-parent paging. A child filter narrows related results; a root predicate on remote data selects parents. Do not filter or sort an already paged parent set and claim globally correct results.
- If the required query cannot be split correctly, propose a supported federation strategy or reject that query explicitly. Do not silently discard clauses or return partially populated results as complete.
- Extensions of remote models cannot add provider storage. Use supported virtual/calculated fields or unmanaged backlinks for application-local relations, and keep local-only fields out of upstream requests.

## Verify the requested paths

Exercise direct reads, parent navigation and expands separately where in scope. Use matching/missing relations and meaningful paging controls; confirm parent authorization, result shape and correlation. Check provider failure separately from absence and verify unrelated local behavior survives. Live correlation does not establish a cross-service snapshot.

If local replication is selected, continue with [replication](replication.md).
