# JSON records and publication

[Implementation handoff](../IMPLEMENTATION.md) · [Agent ownership](agents.md) · [Projection rules](views.md)

An edition is the smallest unit readers may open. The JSON documents describe facts and decisions. Pi Durable stores conversations and recoverable work. A small host database records admission, publication receipts and the current manifest digest. Rebuilding the comparison tables must never require a model, browser, live provider or conversation replay.

## Storage layout

Each of the following roots is a separate deployment and permission boundary. Paths below are proposed. A tenant gets its own private root.

```text
catalog/
  objects/<sha256>.json
  editions/<editionId>/manifest.json
  projections/<editionId>/{tools,providers,connections,...}.csv
private/<scopePartition>/
  objects/<sha256>.json
  editions/<editionId>/manifest.json
  projections/<editionId>/<profileId>/...
  evidence/<opaqueArtifactId>                 restricted, short retention
runtime/<owner>/                             outside both release roots
  pi.sqlite   host.sqlite   staging/<runId>/
```

A manifest contains `v, editionId, stream, parentDigest, asOf, createdAt, taxonomyVersion, rulesVersion, generatorVersion, objects[], projections[]`. Include `catalogDigest` on every private edition. Use `stream = catalog | private | demo`. The initial parent is null. Each file descriptor contains `kind, relativePath, sha256, bytes, rowCount, schemaVersion`. SHA-256 covers the exact UTF-8 file bytes. Store the manifest digest in the trusted head record outside the manifest. Never put a private edition ID, locator or even its hash in a public manifest.

Store one JSON array per kind, sharded by immutable scope or portfolio as it grows. Sort rows by the declared unique key. Keep record IDs stable across display renames. Sort set-valued arrays, preserve ordered lists such as fallback priority, and serialize object keys in a fixed order. Specify UTF-8, LF, final newline, no BOM, no NaN, integer counts and decimal strings for precise prices. Hash the serialized bytes once and distribute those bytes unchanged. A replay reuses the original cutoff and creation instant. Locally computed timestamps in individual rows would break reproducibility.

## Minimum data dictionary

All records have `v` and an immutable `id`. The first field group below defines the business grain. A changed assertion creates a new revision linked by `supersedesId`. Keep old editions readable. Use UTC instants to the second and half-open validity intervals `[from, to)`. Store a source's publication time separately if available. A human review time never extends the underlying observation.

### Catalog

| Kind | Business key and required payload | Constraint |
| --- | --- | --- |
| `portfolio`, `tool`, `surface` | Portfolio name. Tool has `portfolioId, label, displayOrder`. Surface has `toolId, client, platform, versionRange, environment`. | ChatGPT and Codex have separate IDs. `claude` in the demo means Claude Code. Add Claude web as another tool or explicitly named surface with separate evidence. |
| `capability` | `canonicalId, revision, label, group, aliases[], actor, verb, object, requiredFacets[], exclusions[], lifecycle` | Give each testable outcome a definition. Keep connector identity, operation and transport distinct. Record old IDs on splits and merges. |
| `implementation` | `surfaceId, nativeKey, nativeLabel, outcome, facets[], constraints[], evidenceIds[]` | A vendor label is scoped to its client and version. Several implementations may cover one outcome. |
| `source` | `portfolioId, canonicalUrl, allowedHosts[], language, extractorVersion, owner, intervalSeconds` | Uniqueness includes locale, product edition and section when pages serve several versions. |
| `evidence` | `sourceId, method, checkedAt, locator, outcome, contentSha256, textSha256, parserVersion, expiresAt` | Record final approved URL, heading or JSON pointer, and digest of relevant text. Failed attempts have a reason and null unavailable hashes. |
| `claim` | `implementationId, predicate, support, conditions[], evidenceIds[], validFrom, validTo, reviewId` | `supported, conditional, unsupported, unknown`. A negative requires an explicit exclusion in scope. Conditions are tested predicates, not only prose. |
| `mapping` | `implementationId, capabilityId, capabilityRevision, relation, satisfied[], missing[], conditions[], claimIds[], ruleVersion, reviewId` | Direction runs from implementation to requirement. Review the exact claim and definition versions. See [matching](equivalence.md). |
| `offer` | `issuerId, label, type, planOrSku, regionScope` | `type = plan, api, cloud`. A plan and API account with the same issuer have different IDs. |
| `route` | `offerId, surfaceId, kind, capabilityIds[], constraints[], evidenceIds[], reviewId` | No general access implication from model availability. An empty scope on a non-native route confirms no capabilities. |
| `review` | `subjectKind, subjectId, inputDigests[], state, reason, owner, decidedBy, decidedAt, dueAt, decisionVersion` | `proposed, approved, rejected, disputed, superseded`. Allow null decision fields before review. Approval is bound to the input digests. |

Use typed predicates such as `{field: "plan", op: "in", values: ["enterprise","edu"]}` with a closed set of fields and operations. Evaluate to true, false or unknown. Reject executable expressions and provider-supplied code. Deduplicate canonical capabilities before counting them. Keep reverse indexes from source to claims, mappings, routes and affected projections.

### Private inventory

| Kind | Business key and required payload | Constraint |
| --- | --- | --- |
| `scope` | `partitionId, parentId, kind, externalRef, region, cohortId` | Opaque references only. Model enterprise, organization, workspace, account, project and managed installation explicitly. Prevent cycles and cross-tenant parents. |
| `binding` | `scopeId, surfaceId, offerId, resourceRef, clientVersion, roleClass, region, environment` | Captures one comparable configuration. An unobserved dimension is unknown, never a wildcard. Use a dedicated binding for a different account, region, role or server. |
| `profile` | `cohortId, purpose, bindingIds[], catalogDigest, asOf` | An administrator approves a cross-tool comparison for this audience. Never join tenants by name or select favorable values from different bindings. |
| `controlPlan` | `bindingId, capabilityId, requiredGates[], streamIds[], sourcePriority, inheritanceRule, ttlSeconds` | Declare which gates prove the requested claim. Record exact upstream scopes and permitted fallback methods. A missing plan prevents a positive verdict. |
| `attempt` | `streamId, runId, bindingId, controlKey, startedAt, finishedAt, outcome, expectedPages, seenPages, complete` | Unknown page counts stay null. Save a bounded reason and coverage even on error. |
| `privateEvidence` | `attemptId, bindingId, locatorCode, method, capturedAt, digest, parserVersion, redactionVersion, restrictedRef, deleteAfter` | Link only an approved redacted artifact or null. OCR adds locale, box, engine/model version and word scores. Never expose a browser session. |
| `observation` | `bindingId, capabilityId, gate, observedAt, evidenceId` plus the schema below | One normalized reading per independent stream and control. Provider-native enum and constraints remain in restricted evidence. |
| `intent`, `exception` | `bindingId, capabilityId, gate, desiredValue, owner, validFrom, validTo, approvalRef` | Exceptions also carry reason and expiry. Intent comes from a policy owner. It cannot establish actual configuration. |
| `resolution` | `profileId, bindingId, capabilityId, effective, gateResults[], observationIds[], reasonCodes[], ruleVersion, asOf` | Derived and reproducible. Include blockers and unknowns even when a decisive denial exists. |

A stream is one scheduled read of a particular authority, scope and control family, for example a GitHub organization policy response. A fresh observation must refer through its evidence to an attempt for the same binding and stream. Privately store collector decisions and OCR reviews with the same review contract as public decisions.

For a browser read, use the [capture bundle contract](html-capture.md#private-bundle-contract). Set `privateEvidence.digest` to the manifest SHA-256 and `restrictedRef` to its opaque handle. The HTML, state JSON, accessibility snapshot and cropped PNG belong to one observation. Do not count them as independent corroboration. Keep the original observation time when replaying. Use `method = dom` for an observed property or explicit rendered value and `method = ocr` only for a pixel-derived proposal.

## One synthetic observation

For the Claude Code row in the [opening example](../IMPLEMENTATION.md#what-a-useful-answer-looks-like), assume `b-cc-demo` is the authorized CLI binding and `ev-021` is an approved, redacted export explicitly reporting sign-in required. The scope of the reading is one connector on that installation. The separate policy observation is enabled.

```json
{
  "v": 1, "id": "obs-021", "bindingId": "b-cc-demo", "capabilityId": "mcp.remote.invoke",
  "gate": "authorization", "value": "pending", "reason": "needs-auth",
  "method": "export", "evidenceId": "ev-021",
  "observedAt": "2026-12-30T10:00:00Z", "expiresAt": "2026-12-31T10:00:00Z"
}
```

The following JSON Schema is a tested contract for this one record type. Build similarly closed schemas for the remaining kinds. Use a validator with actual date-time support and parse instants independently. Reject duplicate JSON keys and control characters before normalization.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": ["v", "id", "bindingId", "capabilityId", "gate", "value",
               "reason", "method", "evidenceId", "observedAt", "expiresAt"],
  "properties": {
    "v": {"const": 1},
    "id": {"$ref": "#/$defs/id"},
    "bindingId": {"$ref": "#/$defs/id"},
    "capabilityId": {"$ref": "#/$defs/id"},
    "gate": {"enum": ["policy", "entitlement", "configuration", "authorization", "service"]},
    "value": {"enum": ["enabled", "disabled", "pending", "unknown"]},
    "reason": {"enum": ["explicit", "needs-auth", "blocked", "absent", "ambiguous",
                        "incomplete", "unmapped", "session-expired", "error"]},
    "method": {"enum": ["api", "export", "dom", "ocr", "manual"]},
    "evidenceId": {"$ref": "#/$defs/id"},
    "observedAt": {"type": "string", "format": "date-time", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$"},
    "expiresAt": {"type": "string", "format": "date-time", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$"}
  },
  "$defs": {"id": {"type": "string", "pattern": "^[a-z0-9][a-z0-9._-]{0,95}$"}},
  "oneOf": [
    {"properties": {"value": {"enum": ["enabled", "disabled"]}, "reason": {"const": "explicit"}}},
    {"properties": {"value": {"const": "pending"}, "reason": {"const": "needs-auth"},
                    "gate": {"const": "authorization"}}},
    {"properties": {"value": {"const": "unknown"}, "reason": {"not": {"enum": ["explicit", "needs-auth"]}}}}
  ]
}
```

Enforce foreign keys, `observedAt < expiresAt`, known method for the stream, unique IDs, allowed expiry, matching scope, provenance and proof of human review separately. The schema accepts an OCR candidate for staging. The resolver must withhold it until independently confirmed. If a provider exposes `selected groups`, retain the restriction and evaluate the selected cohort. Never reduce the entire workspace to enabled.

## Resolve at a fixed cutoff

1. Select one approved profile, edition pair and UTC cutoff. Resolve only declared bindings, scope ancestors and conditions. Exclude observations later than the cutoff. Use provider-specific inheritance rules. An enterprise override may be decisive, while delegated decisions require a child observation. Never assume a universal “last writer wins” rule.
2. For each required gate, take the latest attempt at or before the cutoff per authoritative stream. Order by observation time and provider sequence when available. Incompatible ties are conflicts. Keep last known good values for history. A newer failed read, expired reading, partial page, unmapped enum or missing authority produces uncertainty. It cannot silently refresh a prior success. Replay identical attempts once.
3. After checking scope, compare independent authoritative results for the same gate. Reject mismatched scopes before comparing values. A disagreement yields `conflict`. Treat unreadable required inputs as `unknown`. An OCR-only reading is a proposal. If it disagrees with equivalent structured evidence, open a review. Do not let low quality text outvote a reliable source. Record `unrecorded` where no attempt exists.
4. For a plan that requires **all** gates, use this order. A conflict takes precedence. An explicit, applicable hard denial gives `disabled`. If all readings are absent, use `unrecorded`. A missing or indeterminate prerequisite gives `unknown`. With the other gates satisfied, explicit required authorization gives `pending`. Only all affirmative gates give `enabled`. Treat unknown plan inheritance as unknown before applying precedence. For alternative paths, evaluate each whole path independently, record which path passed and never mix credentials across paths.
5. Report the raw setting, resolved gate vector, intended state and product assessment separately. Do not erase a real observation if product support is unresolved. An apparent enablement for an explicitly unsupported product triggers review. Unsupported cells have no applicable product comparison. A match with policy does not imply the product works for a person.

At `2026-12-30T12:00:00Z` an enabled policy plus `obs-021` yields `pending` for a two-gate plan. At exactly `2026-12-31T10:00:00Z` that reading has expired. Even with a fresh affirmative policy, the answer becomes `unknown`. The record is still useful for a historical report.

### Trace the same cell into a private table

This example groups excerpts from three files for readability. Join the preceding `obs-021` and the policy reading below through the binding and capability. Assume the profile has verified the client, scope and entitlement, and that these two streams are the remaining required checks. Both exports are complete and current. The evidence links stay in the protected store.

```json
{
  "plan": {
    "v": 1, "id": "plan-cc-01", "bindingId": "b-cc-demo",
    "capabilityId": "mcp.remote.invoke", "requiredGates": ["policy", "authorization"],
    "streamIds": ["server-policy", "server-auth"], "sourcePriority": ["export"],
    "inheritanceRule": "explicit-scope-only", "ttlSeconds": 86400
  },
  "policy": {
    "v": 1, "id": "obs-022", "bindingId": "b-cc-demo", "capabilityId": "mcp.remote.invoke",
    "gate": "policy", "value": "enabled", "reason": "explicit",
    "method": "export", "evidenceId": "ev-022",
    "observedAt": "2026-12-30T10:00:00Z", "expiresAt": "2026-12-31T10:00:00Z"
  },
  "resolution": {
    "v": 1, "id": "res-cc-01", "profileId": "demo-team", "bindingId": "b-cc-demo",
    "capabilityId": "mcp.remote.invoke", "effective": "pending",
    "gateResults": [{"gate": "policy", "value": "enabled"},
                    {"gate": "authorization", "value": "pending"}],
    "observationIds": ["obs-021", "obs-022"], "reasonCodes": ["needs-auth"],
    "ruleVersion": 1, "asOf": "2026-12-30T12:00:00Z"
  }
}
```

With a supported, enabled reference in the same authorized profile, the resulting private audit row can be inspected without a UI. The empty desired state means policy intent was never supplied. The difference requires investigation and cannot yet be called policy drift.

```csv
profileId,bindingId,capabilityId,product,effective,desired,rawDifference,policyDrift,reason,asOf
demo-team,b-cc-demo,mcp.remote.invoke,conditional,pending,,true,unknown,needs-auth,2026-12-30T12:00:00Z
```

For a catalog-only reader, the corresponding row ends at the product assessment and its public conditions. It must contain no private profile, binding, internal timestamp, sign-in reason or difference flag.

## Publish once and recover

1. A single writer takes an expected parent digest and a durable operation ID. Validate schemas, uniqueness, authority, freshness annotations, link closure, licensing, coverage counts and redaction. Build flat views using a fixed source cutoff. Compare row counts and sampled evidence paths to the previous edition. Quarantine malformed artifacts and unexpected structural losses. Publish an explicit blocked outcome when collection fails but the edition is otherwise sound.
2. Write immutable files under a run-specific staging root on the destination volume. Flush, verify lengths and full digests, then finalize immutable objects and the manifest. With object storage, use create-if-absent and verify readback. Never overwrite an existing object with different bytes. Only an authorized reader service may resolve a private digest to content.
3. In one host transaction, check the operation receipt. Same ID and digest returns the existing result. Same ID and different digest fails. Otherwise compare the current head to the expected parent, update exactly one head and insert the receipt. A stale parent forces a new validation against the latest edition. Acknowledge only after commit. Readers resolve the head once and verify the entire manifest before use.
4. Before a head change, an interruption leaves the prior edition active. After commit, retry with the original operation ID. A lost acknowledgement must produce the same receipt. Failed builds never advance the head. To roll back, verify a retained earlier manifest, restore its pinned catalog dependency and promote that digest with a new audited operation. Display its true age. Never restore expired permissions as current.
5. Retain approved editions and old schema readers for the agreed recovery window. Garbage-collect only unreferenced staging files after checking active work and retained manifests. Expire restricted evidence under its own policy, record a tombstone and require recollection when review needs the original. A digest alone cannot recreate removed evidence.

For a breaking change, assign a new schema version, transform a copy, keep old IDs and an explicit migration table, rebuild both projections and compare. A capability split makes both successors unresolved until reviewed. Refuse a future unsupported schema. Test restoration with the previous reader before promoting the new version.
