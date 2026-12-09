---
name: cap-integration
description: Integrate CAP services with external APIs. Use for imported service models, remote proxies, delegation, cross-source navigation or replication.
license: Apache-2.0
---

# Integrate services

## Select the approach

Inspect the existing runtime, dependencies, service models, handlers and tests. Establish the provider/API source, protocol, connection and requested behavior: lookup, navigation, filtering/paging, writes, freshness and outages. Preserve existing local CRUD and policy; adding a lookup does not authorize replacing local entities or data.

| Need | Approach |
| --- | --- |
| Direct remote reads or value help | Imported API, consumption projection and remote delegation |
| Combine local and remote data | Read [federation](references/federation.md); select live correlation or local federation based on query/freshness requirements |
| Maintain a local copy | Read [replication](references/replication.md); define refresh and failure behavior |
| Remote writes or operations | Delegate only the requested, provider-supported operations; use a transactional queue when delivery can be asynchronous |

Use CAP service proxies before lower-level HTTP plumbing. Consult the relevant current guidance through the selected documentation source; reuse it while applicable. Match APIs and supported behavior to the installed runtime, not merely the newest example.

| Task                                                     | Guidance                                                                                                                                                                |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Import, map and delegate                                 | [CAP-level Service Integration](https://cap.cloud.sap/docs/guides/integration/calesi.md) — Importing APIs, Consumption Views, Connecting to Remote Services, Delegation |
| Node.js connectivity, authentication or client selection | [Remote Services](https://cap.cloud.sap/docs/node.js/remote-services.md)                                                                                                |
| Java configuration and remote APIs                       | [Java Remote Services](https://cap.cloud.sap/docs/java/cqn-services/remote-services.md)                                                                                 |
| Local mocks versus real remote calls                     | [Inner Loops](https://cap.cloud.sap/docs/guides/integration/inner-loops.md)                                                                                             |
| Reliable asynchronous delivery                           | [Event Queues](https://cap.cloud.sap/docs/guides/events/event-queues.md)                                                                                                |

## Import → configure → map → delegate

1. **Import the interface.** Consume a CAP package's public CDS/CSN entry, or use `cds import <api.edmx>` for supplied OData metadata. Inspect actual service names, complete keys, types and associations. Do not import provider persistence models or infer valid fields from mock CSVs.
2. **Configure the connection.** Reuse package presets and existing configuration where suitable. Distinguish the connection key from the imported service name; supply the service-root URL or destination/binding for the intended environment. Verify the selected protocol and runtime client support; do not add production connectivity packages merely for a local URL. Keep credentials out of committed files.
3. **Map for the consumer.** Prefer a consumption projection with domain-friendly names and needed fields, preserving all keys. Expose it in the intended application service; mark only the lookup entities read-only. Check protocol-specific projection limitations and verify required data-scope predicates through the actual read paths.
4. **Delegate narrowly.** Preserve existing initialization and handlers. In Node.js, connect through `cds.connect.to(<connection>)` and scope delegation to the intended entity, for example `this.on('READ', this.entities.Customers, req => remote.run(req.query))`. Java uses its configured remote service APIs. Forward the original query when unchanged; clone before modifying it. Retain selection, predicates, ordering, paging and single/collection shape, and target the consumption projection so mapping remains intact.

## Verify the boundary

Use in-process mocks for quick domain work, but verify integration with a separate-process provider or conformant HTTP fixture and an explicit connection. Shared mock persistence can conceal missing remote handling; stubbed `remote.run` is not wire evidence. Respect restrictions on real providers and use `cap-inner-loop` for local server lifecycle.

Cover the implemented contract, not every possible feature:

- Check mapped fields, complete keys, selection/filter/order/page and required scope exclusions through public collection/key reads and requested navigation/expands.
- Change upstream data and verify the selected freshness behavior. Distinguish a missing record or null relationship from authentication, endpoint, network and provider failures; do not turn arbitrary errors into empty results.
- Confirm lookup writes are denied without forwarded writes, while existing local CRUD/policy still works. Direct database success is not proof of service authorization or validation.
- For requested remote writes, verify inputs, results and failure behavior. Local transactions or queues do not establish a distributed transaction or exactly-once external effects.

Report changed files, actual connection/model names, selected strategy, executed tests and unsupported or unverified scope. If a supported combination fails, isolate the smallest contradiction before adding compensation.
