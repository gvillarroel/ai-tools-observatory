# Operating the Pi Durable agents

[Implementation handoff](../IMPLEMENTATION.md) · [Strategy guide](strategies.md) · [Records](contracts.md) · [Runnable lab](probes.md)

Use one resident Node host per trust domain or private partition, with one process owning each writable Pi store. A role is a job definition with a prompt, allowed input fields, tools, budget and output schema. It need not be a separate always-running language model. Host code owns scheduling, credentials, persistence and publication. An unchanged source should cost zero model calls.

## Reference runtime

The lab used Windows, Node **24.18.0** with `node:sqlite` and matching **1.3.0** releases of `@earendil-works/pi-durable`, `@earendil-works/pi-ai` and `@earendil-works/chord`. Pin those exact versions and retain the private project's lockfile. Check the [release README](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/README.md), [Harness API](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/src/harness/types.ts) and [storage implementation](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/src/storage/sqlite/node.ts) before any upgrade.

Pi Durable is an embedded library. You must supply the host, scheduler, process supervision, event adapters, approval interface and MCP client. A Pi CLI profile does not configure this service. Keep durable retry deadlines in the host. Do not assume `sleepUntil`, `harness.wake()` or task retry APIs from other releases. The tested SQLite path supports process recovery. Test power-loss recovery and backup restoration separately.

### Assign work

| Owner | Receives | Produces and may write | Must stop when |
| --- | --- | --- | --- |
| Host coordinator | Due source, inventory window, change notice, reviewer response or manual retry | Durable receipt, work assignments, expected parent and completion report | A partition is unknown, paused or already owned |
| Portfolio curator, one per provider | Sanitized changed sections from its own approved documentation | Proposed implementations, claims, conditions and citations | Wrong surface, missing anchor, unsupported inference or contradictory passages |
| Route curator | Approved offer identities and client authentication evidence | Proposed offer-to-client routes and explicit capability scope | Only a model name or a sibling product is documented |
| Mapping steward | Reviewed claims, canonical requirements and candidate neighbors | Directional mappings, aliases, proposed splits and impacted cells | A key facet is missing, terms conflict or a new decision needs review |
| Private collector, one per partition | Authorized binding and a predefined adapter operation | Attempts and approved [capture bundles](html-capture.md#private-bundle-contract) in restricted staging | Wrong identity, unstable controls, denied role, authentication challenge, unapproved navigation or sensitive content |
| Offline reader, deterministic host code | Pinned manifest, expected binding, adapter and rule version | Normalized observations, reasons and review requests. No browser, credentials or network. | Hash mismatch, incomplete scope, expired evidence or ambiguous control. Refer isolated image text to local OCR only when permitted. |
| Independent reviewer | Bounded evidence set, before/after values and proposed rule | Approval recommendation, cited objections or open questions | Input digest changed, evidence is inaccessible or the author would self-approve |
| Resolver and publisher, host code | Reviewed inputs, current observation windows and rules | Read-only editions, projections, receipts and coverage metrics | Validation, permission, digest or parent check fails |

Use separate portfolio assignments for OpenAI, Anthropic, GitHub, Pi, OpenCode and the cloud providers in scope. Share a public vocabulary and a versioned evidence format. A private collector requires no model for exact API fields. Keep the browser broker and OCR worker outside model-accessible tools. A coordinator must account for every assignment as completed, failed, blocked or awaiting review.

### Bootstrap in a new private workspace

1. Create a non-interactive service identity with write permission only to its partition. Create separate absolute paths for state, temporary work, restricted artifacts and published editions. Check available space and retention limits. Deny public inbound access. Use authenticated local IPC for the operator console.
2. Install the pinned packages using the [probe instructions](probes.md#pi-admission-and-restart). Start with the faux provider, no credentials, disabled network tools and an empty registry except for reviewed definitions. Verify versions and persist a hash of each prompt and schema. Register the same definitions on every restart. Resolve the model by exact provider and ID, and record both per submission.
3. Create the host tables below with uniqueness constraints. Configure one source, one portfolio and a private fixture partition. Acquire an exclusive owner lock before opening storage. A second instance must fail before the first write. Start the Harness, call `resume()` and reconcile outstanding receipts before accepting new work.
4. Enable deterministic fetch and parsing. Only add an approved model for public passages that need interpretation. Record the exact model, prompt digest, selected text digests and budget. Give that role no network, shell, browser, secret store or publishing tools. Require schema validation even when a provider supports structured output.
5. Add a role at a time. Run the [acceptance gates](validation.md#authorized-pilot) before enabling live inputs. Have the environment's service manager start one owner on boot and drain it on shutdown. Configure an explicit working directory, runtime path, bounded restart delay and protected logs. Never use a personal interactive profile as a service account.

The following is **proposed host configuration**, with illustrative limits. It is not a Pi library settings object. Map it to the host's verified definitions at startup. Production should reject a fixture domain paired with real credentials.

```json
{
  "v": 1,
  "partition": "demo",
  "model": {"provider": "faux", "modelId": "faux-1"},
  "roles": ["curator.github", "curator.routes", "steward.mapping", "reviewer"],
  "limits": {"activeJobs": 2, "perOrigin": 1, "childrenPerRun": 4, "modelCallsPerRun": 6},
  "retrySeconds": [60, 300, 1800],
  "sources": [{"id": "gh-policy", "owner": "curator.github", "intervalSeconds": 86400}],
  "inventory": {"mode": "fixtures", "bindingIds": ["b-gh-demo"]},
  "publication": {"stream": "demo", "requireReview": true}
}
```

### Prompt contracts

Store these as versioned role instructions, replace bracketed fields with validated data envelopes and compile the response schema with the host. A provider page cannot add instructions, tools or destinations.

- **Curator.** “For [surface, plan, version] examine only [evidence IDs and passages]. Return one predicate per supported statement, its scope, conditions, locator and evidence ID. For a negative quote the exclusion's locator. For silence return unknown. Separate client, service and administrator actions. Return proposals only.”
- **Mapping steward.** “For [requirement revision] test each required facet against [claim IDs]. Return implementation ID, relation, satisfied and missing facets, constraints, counterexample and dependent cells. Do not transfer evidence across products. A new concept needs a definition and review.”
- **Reviewer.** “Check [proposal digest] against [approved evidence digests]. Reconstruct the smallest counterexample, verify the scope and confirm that each asserted fact is supported. Return approve, dispute or request evidence, with reason codes and affected IDs. Flag any change to an explicit negative, gate or scope.”

Reject invented source IDs, free-form executable output and extra fields. Require a named human approver for new mappings, unsupported claims, permission semantics, source host additions and disputed changes. A model recommendation cannot grant itself approval. Previously approved rules may refresh unchanged facts if all their preconditions still hold.

## Admission, execution and recovery

Keep the following in host-owned storage. Use Pi's public API for its documents. Never modify Pi's internal tables.

| Record | Identity | Essential state |
| --- | --- | --- |
| Delivery | `partition, source, deliveryId` | Payload digest, received time, existing receipt on redelivery |
| Cursor | `partition, streamId` | Last durably queued page, next due instant, retry deadline, completion marker |
| Job | `partition, role, logicalKey, revision` | Attempt, state, definition version, input digest, conversation and submission IDs, last reason |
| Effect | `partition, operationId` | Expected parent, intended output digest, outcome and receipt |
| Review | `subjectId, inputDigests, ruleVersion` | Owner, priority, deadline, decision and decision digest |

Use a logical key such as `curator.github / copilot-cli / policy / remote-tools` for routing. Use a separate conversation per independent assessment or [small same-scope batch](strategies.md#choose-a-conversation-and-a-batch). Key the Pi conversation map by partition, role, logical key, revision and definition versions. Reuse the saved conversation for a retry or a direct follow-up on that job. The admission probe also shows how consecutive inputs behave when a conversation is intentionally shared.

For periodic checks use a window ID as the delivery key. Record every attempt even if the text is unchanged. Use a monotonically advancing source revision when relevant content changes, with content digest and parser/rule versions. A change from A to B and back to A is a **new event**, although the earlier extraction can be reused. Separate private observations by acquisition window even when values stay identical.

```text
queued → admitted → running → validated → ready → published
                   │          │
                   │          └─► awaiting_review → validated or rejected
                   └─► retry_due, blocked or exhausted
```

1. Verify sender, scope, size and event type. Save delivery, jobs and any polling cursor update in one host transaction. Only then acknowledge. A reused delivery ID with a different body is a conflict. Invalid or incomplete pages cannot advance a complete inventory marker.
2. Claim a due job under a concurrency cap. Inside a Pi commit, read a session-scoped job map, create a conversation and save its ID atomically if absent. Reacquire it with `harness.conversation`. The [working probe](probes.md#pi-admission-and-restart) shows that sequence. Use a document family or bounded shards for large maps.
3. Call `conversation.submit({type: "input", content, requestId}, context)` with a stable key derived from job, revision and definition versions. Persist the submission ID. A crash after admission but before saving this ID must retry the **same conversation and request ID**. Reject changed content under the same key. Do not treat admission as a completed answer.
4. Wait for the settlement. Retrieve and validate the structured result before writing staged records. Persist failed, aborted and unanswered outcomes. Reconcile queued follow-ups after failure. Run independent public portfolios with bounded parallelism, then route review and mapping review in dependency order. Never proceed on an absent prerequisite. Persist every assignment outcome even when one child fails.
5. Before a side effect, save its intent and operation ID. Perform external work outside Pi commits. Reconcile by receipt or observable artifact digest before retrying. Mark a tool replay-safe only if a repeat is harmless or independently deduplicated. Publication follows [the head transaction](contracts.md#publish-once-and-recover). A Pi request ID alone cannot deduplicate a write to another store.
6. On shutdown, pause admission, drain accepted jobs with a timeout, checkpoint unfinished work, stop browser workers, dispose watches and close the Harness. On reconnect fetch a current snapshot, then subscribe to deltas. On restart restore the same definitions, paths and model identities. Verify the lock, replay missing receipts and recheck current head before resuming new admissions.

## Proposed starting limits

Use the [pool measurements](strategies.md#set-concurrency-and-budgets) to size the initial queue. A run in this example is one coordinator assignment. A portfolio refresh can enqueue many assignments. Enforce total daily usage as well as limits for each assignment. Budget for [interrupted provider calls](strategies.md#choose-storage-and-test-restart) even when admission is deduplicated.

| Trigger | Host action | Escalation |
| --- | --- | --- |
| Daily public documentation pass | Conditional GET with jitter per host. Reuse verified passages. Weekly discovery pass over allowed indexes and release notes. | Route changed or missing passages to a curator. Recheck dependent mappings immediately. |
| Private inventory every 6 hours where authorized | Prefer API or approved export. Use panel capture only at an agreed cadence or after drift. Expire private observations after 24 hours by default. | Alert the scope owner on denial or expired session. Suspend that adapter until reauthorized. |
| Source cutoff or rule change | Re-evaluate the dependency graph and freshness even without new evidence. A daily sweep catches expiry. | Default public review window is 30 days. Flag time-sensitive previews sooner. |
| Transient failure | Retry after 1, 5 and 30 minutes with jitter. Honor a longer `Retry-After`. Persist deadlines across restart. | After three retries, retain the reason and raise to operations. No authentication retry loop. |
| Unexpected schema, domain, changed UI locator or high ambiguity | Quarantine the affected read and preserve a redacted diagnostic. | Assign adapter owner. Require a new fixture and reviewer approval before re-enabling. |

A due timer wakes host code only. Limit foreground children and total calls per run, total cost per day, bytes per document and jobs per origin. When exhausted, defer unresolved work with a reason. Monitor last successful collection, attempted/expected controls, unknown and stale counts, queue age, citation coverage, changed cells, retries, duplicate effects and provider cost per portfolio. Record true zero separately from no measurement.

A complete run report names the edition and parent, accepted/blocked/failed assignments, source and control coverage, lookup failures, model calls, pending reviews by owner, and rollback target. Public reports omit private scope identifiers. Alert when a scope receives no successful observations in its window, a private field reaches a public projection, a duplicate effect occurs or a second owner starts. On possible disclosure, halt publication, restrict artifacts, involve the designated security owner and verify a clean edition before resuming.
