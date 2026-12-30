# Rebuilding comparison tables from JSON

[Implementation handoff](../IMPLEMENTATION.md) · [Record definitions](contracts.md) · [Full and incremental rebuilds](strategies.md#keep-private-collection-and-table-generation-deterministic) · [Expected exports](validation.md#dashboard-parity)

Design a batch projection with two explicit modes. **Demo parity** reproduces the original CSVs, including their synthetic conventions. **Live** uses approved editions and independent scope, plan, freshness and authorization checks. Never feed a live export through the fictional allowlist logic.

## Script interface to implement

The following commands are a proposed interface in the destination project. There are no scripts to install here.

```text
obs import-demo --html index.html --release release.json --out <isolated-demo>
obs validate --manifest <edition> --schema 1
obs project --mode demo --manifest <demo> --format csv,json --out <staging>
obs project --mode live --catalog <digest> --private <digest> --profile <id> --as-of <UTC> --out <private-staging>
obs compare --manifest <edition> --needs github,code-review,pull-requests,ci --max-tools 2
obs verify --candidate <staging> --reference <golden-or-prior-edition>
```

Require the caller's authenticated audience and permissions before reading private data. A catalog-only live run omits the private arguments and produces only public columns. Reject a profile with an incompatible edition, catalog, audience or cutoff. Make the projection offline and deterministic. Run on each accepted edition, changed rule, expiry boundary and explicit rebuild. Use one staging directory per run. Return nonzero on validation, parity or publication failure. Return a machine-readable coverage report for successful but incomplete editions.

### Durable flat outputs

Start with long tables that have one scalar per column. Generate pivoted tables from the same rows. Prefix each key with the edition ID and, for private projections, the authorized profile and cutoff. Keep evidence and multi-valued relationships in separate tables. Emit JSON nulls for inapplicable scalar values and an explicit status for uncertain facts.

| File stem | One row per | Additional columns |
| --- | --- | --- |
| `tool_capabilities` | Surface × capability | Tool, group, label, product support, mapping relation, condition summary, review state, evidence age |
| `connections` | Same key restricted to connector requirements | Connector ID, operation, transport, product support. Add private configuration and authorization separately. |
| `access_routes` | Offer × surface | Issuer, access type, route kind, review state, requirements |
| `provider_capabilities` | Offer × surface × capability | Route kind, product status, assessment, requirement summary and conditional reason |
| `cell_evidence` | Table + cell key × evidence ID | Claim, mapping, review version, source URL or private reference, checked instant, expiry, locator |
| `inventory` | Binding × capability × gate | Last attempt, method, observed value, health, scope, age, provenance |
| `audit` | Target binding × capability | Product, effective access, desired policy, exception, comparison flag, drift flag, action |
| `audit_peers` | Audit key × enabled reference binding | Comparable profile, reference state, evidence ID |
| `assignments` | Scenario × ranked solution × required outcome | Tool, offer, surface, assessment, conditions, source IDs and missed reason |
| `source_health`, `review_queue`, `changes` | Source attempt, review and changed cell respectively | Owner, checked time, outcome, due date, affected key, before/after, reason, decision ID as applicable |

Create separate wide views for tools, offers and connections. Pivot by stable IDs after resolving exactly one value per cell. Keep the labels and order in a dictionary. A tool with several surfaces needs an explicit surface selector or a documented rollup retaining its winning path. Never merge contradictory surfaces with `MAX(status)`. Preserve every alternative in the long table. In a public catalog exclude private columns by construction, including private URL paths and counts.

## Import the frozen example

Read `script#snapshot[type="application/json"]` as JSON data with an HTML parser. Do not execute scripts to obtain data. The shipped HTML contains 321 feature records, including explicit unknowns. The complete grid has 414 cells. Dropping absent keys loses 93 of those cells. Do not seed a production tenant from `registry`, `usage` or `example`.

| Snapshot path | Import action |
| --- | --- |
| `tools[].id/name/summary` | Preserve display order `chatgpt, claude, copilot, codex, pi, opencode`. The second tool is Claude Code. |
| `tools[].features[featureId]`, `tools[].sources[sourceKey]` | Keep status, note, optional label and locator. Join source keys **within the tool**. Missing feature becomes unknown with blank note and evidence. |
| `providers.offers[]`, `routes[toolId]`, `providers.sources` | Preserve offer order `github, chatgpt, claude, go, ultra, openai, anthropic, aws, gcp`. Route sources live in their own namespace. |
| `registry.featurePolicy`, `registry.inventories` | Simulated state at 2026-11-30. Quarantine as demo-only. Preserve enabled and disabled lists and nested server statuses. |
| `scan.pending`, `scan.research`, `scan.cycles`, `scan.delta`, `scan.stats` | Preserve separate review, discovery, history and health tables. Do not add unresolved research questions to approved coverage. Some display hashes are truncated. Re-fetch before trusting them as full digests. |

The first 55 category entries are in the dashboard's JavaScript taxonomy, outside `#snapshot`. Transcribe the reviewed dictionary once, including English labels and search aliases, or parse the literal with a JavaScript syntax tree parser that rejects expressions. Append unseen tool feature keys in encounter order with group **More capabilities**. Prefer the entry's label, otherwise replace hyphens with spaces. `scan.vocabulary` alone cannot recover the taxonomy. The ordered keys for this release follow.

<details>
<summary>All 69 capability IDs, labels and categories in reference order</summary>

| ID | English label | Category |
| --- | --- | --- |
| `persistent-agent` | Persistent agents | Agents |
| `autonomous` | Autonomous agents | Agents |
| `background` | Background tasks | Agents |
| `scheduling` | Scheduled tasks | Agents |
| `subagents` | Subagents | Agents |
| `parallel` | Parallel execution | Agents |
| `custom-agents` | Custom agents | Agents |
| `plan-mode` | Plan mode | Agents |
| `memory` | Persistent memory | Agents |
| `checkpoints` | Session recovery | Agents |
| `compaction` | Context compaction | Agents |
| `skills` | Agent skills | Extensions |
| `plugins` | Plugins | Extensions |
| `mcp` | MCP servers | Extensions |
| `hooks` | Lifecycle hooks | Extensions |
| `instructions` | Custom instructions | Extensions |
| `web-search` | Web search | Research & media |
| `browser` | Browser automation | Research & media |
| `computer-use` | Computer control | Research & media |
| `deep-research` | Deep research | Research & media |
| `files` | File access | Research & media |
| `images` | Image understanding | Research & media |
| `voice` | Voice input | Research & media |
| `terminal` | Shell commands | Development |
| `code-edit` | Code editing | Development |
| `code-review` | Code review | Development |
| `pull-requests` | Pull requests | Development |
| `ide` | IDE integration | Development |
| `cli` | Command line | Development |
| `desktop` | Desktop app | Development |
| `mobile` | Mobile app | Development |
| `api` | API or SDK | Development |
| `headless` | Headless execution | Development |
| `local-models` | Local models | Development |
| `multi-model` | Model selection | Development |
| `ci` | CI/CD integration | Development |
| `permissions` | Permission controls | Administration |
| `sandbox` | Sandboxing | Administration |
| `analytics` | Usage analytics | Administration |
| `sso` | Single sign-on | Administration |
| `audit` | Audit logs | Administration |
| `sharing` | Session sharing | Administration |
| `google-drive` | Google Drive | Connectors |
| `gmail` | Gmail | Connectors |
| `google-calendar` | Google Calendar | Connectors |
| `github` | GitHub | Connectors |
| `slack` | Slack | Connectors |
| `jira` | Jira | Connectors |
| `confluence` | Confluence | Connectors |
| `notion` | Notion | Connectors |
| `sharepoint` | SharePoint | Connectors |
| `linear` | Linear | Connectors |
| `teams` | Microsoft Teams | Connectors |
| `sentry` | Sentry | Connectors |
| `context7` | Context7 | Connectors |
| `event-tasks` | Event-triggered scheduled tasks | More capabilities |
| `image-generation` | Image generation | More capabilities |
| `video` | Video analysis | More capabilities |
| `data-analysis` | Data analysis | More capabilities |
| `pr-steward` | Ongoing pull request maintenance | More capabilities |
| `background-shell` | Built-in background shell | More capabilities |
| `mcp-sse` | Legacy MCP over SSE | More capabilities |
| `worktrees` | Git worktrees | More capabilities |
| `structured-output` | Structured output | More capabilities |
| `gmail-local-oauth` | Local OAuth for hosted Gmail | More capabilities |
| `inline-completion` | Inline code suggestions | More capabilities |
| `actions-connectors` | Verified connectors in GitHub Actions | More capabilities |
| `prompt-templates` | Prompt templates | More capabilities |
| `android-clipboard` | Android clipboard | More capabilities |

</details>

## Generate the four export families

For compatibility, emit each header below in the indicated order. Brackets mark a column included only when **Company access** is on. The audit always includes its simulated setting. The first header also applies to Connections. The visible model comparison has no CSV. Its costs and trials remain a separate [model input contract](../REPLICATION.md#compare-models-for-a-fixed-workload).

```text
Capability,Category,Tool,Documentation,[Workspace],Notes,Evidence
Provider,Issuer,Access type,Tool,Access,Requirements,Access sources,Capability,Assessment,Tool evidence,[Company access]
Sample inventory date,Target,Category,Setting,Product support,Company setting,Enabled reference tools,Review difference,Follow-up,Inventory source,Product source
Need,Match,Tool,Provider,Access route,Conditions,Tool source,Provider sources,[Sample access]
```

The reference serializer writes a UTF-8 BOM, double quotes around every field, doubled embedded quotes, CRLF between rows and no final CRLF. Null becomes empty. For the demo, prefix a single quote before text beginning with optional whitespace then `=`, `+`, `-` or `@`. In live exports also guard tab, CR and LF prefixes. Preserve unmodified values in the restricted source JSON. Validate typed numeric columns separately. Use a CSV library and restrict spreadsheet exports to the authorized audience.

### By tool and Connections

Cross join the ordered requirements with the ordered tools. Left join on both IDs. Use the tool's own source URL and note. Expand the company column only when requested. The connector subset is the 13 items in the **Connectors** group, not all features with an integration-related name. Render missing entries as unknown. Never discard a cell for lacking evidence.

For each distinct selected need, award 2 for supported, 1 for conditional, 0 otherwise. Rank by count of positive needs, then count of scores equal to 2. Do not rank by the sum of points. The optional company filter counts only enabled cells when both workspace display and workspace ranking are active. Ties keep source order for reproducibility. With no needs, keep the original order.

Filter by category, status, difference, tool, alias and selected-only where appropriate. A status filter retains the requirement when any displayed tool matches. In Compare, prepend previously selected needs once, in selection order, even if a search has narrowed the rest. Preserve the full filtered export beyond pagination. In Connections, filter by the selected tool before evaluating the requirement. For live exports, include filter parameters and the selection order in the projection's metadata.

### By provider

Expand every offer × tool combination, including absent routes. The demo has 54 pairs, of which 35 have explicit routes. If any cited provider source is pending, show `review` and exclude that path. This affects `chatgpt → codex` in the fixture. Translate offer types `plan, api, cloud` to **Subscription, API key, Cloud**. Map route kinds as follows.

| Kind | Export label | Evidence behavior |
| --- | --- | --- |
| `native` | Native | In the demo inherit the tool assessment. In live mode enforce the SKU and surface. |
| `direct` | Direct | Require explicit feature inclusion. |
| `limited` | Limited | Require explicit inclusion and count at most conditional. |
| `bridge` | Via client | Same cap. Preserve the intermediary and its requirements. |
| `partner` | Other agent | A separate agent cannot stand in for this client. |
| `restricted` | No direct | Keep the documented restriction. |
| `review` | Review | Withhold pending evidence. |
| `unknown` | Unknown | No approved route. |

For the reference CSV, iterate offers in ranked order, tools in display order and then capabilities. Use the route note, even when the route goes into review. The missing-route note is `No confirmed way to use this combination in the current evidence.` Join route source URLs with spaces in original order. Product evidence comes from the selected tool. When no capabilities match, emit one route-only row per pair with empty capability fields.

```text
assess(offer, client, need)
  if route is outside native/direct/limited/bridge                 return unknown
  if product is unsupported or unknown                           return product
  if route is non-native and need is absent from its feature list  return verify
  if product is conditional or route is limited or bridge         return conditional
  otherwise                                                     return supported
```

`verify` is the “Check plan” state. It earns no coverage. Populate company access only for supported or conditional assessments. For the provider cell, prefer supported, then conditional, then verify across clients. Only show unsupported if there is an eligible route, every eligible route is unsupported and no unknown or review route remains. Otherwise show unknown. If qualifying clients disagree on workspace state, show mixed.

**Provider ranking uses the best single client** by positive count and then unconditional count. Per-cell alternatives can involve different clients, so counting green cells across clients can overstate a provider's score. A live result must expose the winning route and conditions. Apply billing type and specific offer filters before ranking.

### Suggested tool set

Expand the selected needs into distinct IDs. Enumerate eligible offer/client paths with any positive score. Consider each path and each pair of paths using **different tools**. Take the best score for each need and keep the first winning path on ties. Skip pairs that add no coverage over either component. Sort by more covered needs, fewer tools, more unconditional matches, then fewer distinct offers. Preserve stable enumeration order as the final tie-break. In provider mode, apply the offer and billing filters first.

The winning assignment export contains one row per requested need, including misses with unknown match and blank path fields. If no path covers anything, report no confirmed combination. Company-only ranking cannot turn a missing observation into an approval. Treat SLAs, prices and individual eligibility as separate questions.

| Demo workflow | Ordered need IDs |
| --- | --- |
| Review pull requests | `github, code-review, pull-requests, ci` |
| Research a document | `files, google-drive, web-search, deep-research` |
| Automate a recurring task | `scheduling, background, mcp, hooks` |
| Research and ship code | `deep-research, web-search, code-edit, code-review, ci` |
| Coordinate a project | `jira, confluence, slack, google-calendar` |

### Access audit

The compatibility path has three special rules.

1. An unsupported product yields `not applicable`. For other non-connectors with unknown support, return unknown. For a supported or conditional feature, an existing synthetic allowlist includes enabled features and treats other entries as disabled. Without an allowlist return unknown.
2. For a connector, inspect the matching server's nested `status.status` first. Translate `connected → enabled`, `disabled → disabled` and `needs_auth → pending`. Unknown server status stays unknown. Otherwise consult the enabled list, then the disabled list, then return `unrecorded`. A connector with unknown product evidence can still have an observed state.
3. Iterate requirements and then targets. Form the reference set from other enabled tools with supported or conditional product evidence. If a baseline is chosen, require it to be enabled with positive evidence and exclude it from targets. Apply target, setting type and search filters. A difference requires a nonempty reference set, positive target product evidence and a disabled or pending target. Keep one row per target and requirement. Join reference names with ` / ` in tool order.

For exact parity, output the simulated inventory date, target name, category, label, product status and company setting. Write `Yes` or `No` for the comparison flag. Inventory source is the connector method or `Internal feature allowlist`. Product source is the feature URL. Choose the first applicable follow-up.

| Condition | Follow-up |
| --- | --- |
| Unsupported | Outside product scope |
| Unrecorded | Collect inventory |
| Pending | Check authorization |
| Unknown product | Verify product evidence |
| Disabled | Confirm policy intent |
| Enabled and conditional | Check requirements |
| Enabled and supported | Allowed |
| Otherwise | Check access evidence |

Apply the final tab filter after computing the rows. **Enabled connections** means enabled inventory restricted to connectors. **No record** selects unrecorded entries. Neither is the set of all products with documented integration support.

## Live differences and drift

Use [the live resolver](contracts.md#resolve-at-a-fixed-cutoff) for observations. The demo's implied denial for omitted features is forbidden. Keep a separate `rawDifference`, `policyDrift`, `exceptionActive` and `needsReview`. A comparable enabled peer plus a confirmed disabled or pending target gives a raw difference. Intentional differences remain visible. An active, specifically approved exception can suppress an alert without altering the observation. An enabled setting can itself be a policy violation even if no peer differs.

Compare desired and actual values at the same **gate**, audience and instant. A missing baseline, unresolved evidence, unmet entitlement, conflicting data or expired reading should open an evidence task rather than a remediation claim. Use a dated exception and a confirmed intent match to distinguish accepted differences. Set `needsReview` when there is unexcepted drift, unexplained difference or evidence uncertainty, and supply separate reason codes. Never execute remediation.

Before publishing, assert unique grain, expected cross-product size, correct null handling, consistent source links, identical authorized filters in both formats, deterministic ordering and the absence of private columns in public output. Withhold a private projection from any other audience even if its rows happen to be empty.
