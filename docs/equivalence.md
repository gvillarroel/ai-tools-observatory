# Deciding whether two features cover the same need

[Implementation handoff](../IMPLEMENTATION.md) · [JSON records](contracts.md) · [Independent and sequential review](strategies.md#choose-who-coordinates-the-work) · [Scoring the views](views.md)

The comparison agent should answer a directional question. **Can implementation B satisfy the requirement the user met with A, under the chosen conditions?** The answer can change when the question is reversed. Maintain one canonical requirement per outcome and explicit mappings from each provider implementation. This avoids maintaining every pair of products and prevents one vendor's terminology from defining the taxonomy.

## Worked comparison

The frozen example has one `mcp` cell per tool. For `claude` the cell is unknown and the pending review records disagreement. The evidence touches at least three different questions. Can the client invoke a server? Does policy permit that server? Is its required authorization complete? The first is a product claim. The other two require scoped observations.

Split the broad label into independently testable requirements. Keep the original `mcp` ID as a grouping or legacy display key. Do not silently copy its old answer to the new children.

| Canonical requirement | Required outcome | Similar but insufficient |
| --- | --- | --- |
| `mcp.remote.invoke` | A member can invoke a tool exposed by a configured remote MCP server from the named client. | Hosting a server, showing a connector directory, or merely listing available tools |
| `mcp.local.spawn` | The client can start a local stdio server process. | Reaching a remotely exposed service or tunnel |
| `mcp.server.restrict` | An administrator can restrict which servers that client may use. | A user choosing which tools to display |
| `connector.github.read` | The selected integration can read the approved repository resource. | Generic MCP support, write access to another resource, or a GitHub subscription |

The following are **candidate mappings for review**, grounded in public references checked on 30 December 2026. They are not updates to the released snapshot. Each row has independent evidence. “Conditional” here describes an implementation with documented prerequisites, never an observation of a tenant.

| Surface and native implementation | Candidate for remote invocation | Boundary to test separately |
| --- | --- | --- |
| ChatGPT web, custom MCP app | Conditional. Check eligible plan, app availability and workspace controls in [OpenAI's custom MCP guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). | A remote connection does not establish local process launch. [Desktop plugin behavior](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) has a different scope. |
| Claude Code CLI, remote HTTP server | Conditional under a permitted server configuration and required authentication. [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp) describes local and remote transports. | Evaluate local stdio separately. A cached tool list cannot prove current authentication. Do not transfer this result to Claude web. |
| GitHub Copilot CLI, remote HTTP server | Conditional on allowed configuration and applicable policies. [GitHub's CLI guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) documents remote transport. | The [policy surface matrix](https://docs.github.com/en/copilot/reference/supported-surfaces-for-policies) matters. A CLI finding does not cover a hosted coding agent or every IDE. |

For “remote or local,” a verified remote implementation can cover the remote alternative. For “remote **and** local,” a remote-only claim provides partial coverage. For “run a local server from ChatGPT web,” do not combine a desktop statement with a web statement. Require a scoped exclusion to report unsupported. If the requirement instead asks whether GitHub offers the same **per-action approval** controls, the CLI transport source alone leaves it unresolved.

### Proposed record

This synthetic proposal points to fixture IDs. Create its claim and review records before admitting the mapping. Only an approved revision contributes to coverage.

```json
{
  "v": 1, "id": "map-cc-remote-01",
  "implementationId": "cc.cli.http-client",
  "capabilityId": "mcp.remote.invoke", "capabilityRevision": 1,
  "relation": "conditional",
  "satisfied": ["member", "invoke", "mcp-tool", "remote"],
  "missing": [],
  "conditions": [{"field": "serverAllowed", "op": "eq", "values": [true]}],
  "claimIds": ["claim-cc-http-01"], "ruleVersion": 1, "reviewId": "rev-cc-01"
}
```

Keep provider-specific prerequisites at the claim or route where they arise. When projecting a result, return all applicable conditions and evidence paths. If an operator asks “why not covered?”, report the exact missing facet, conflicting evidence, failed prerequisite or absent permission to inspect it.

## Candidate generation and decision

1. **Normalize for retrieval only.** Preserve native strings and sources. Maintain curated aliases by language and product. Normalize case, separators, accents and token boundaries on a separate search field. Protect terms such as “without,” “only,” “preview,” client versions and transport names. A shared vendor, logo or category is weak evidence.
2. **Build a candidate set.** Look up prior mappings by native key, then union title/alias matches with an index on actor, verb and object. For a reproducible lexical baseline use token-set Jaccard, `|intersection| / |union|`, treating an empty union as zero. Start with a permissive candidate threshold, then measure missed neighbors. Embeddings or a model can order difficult public passages later. Record version, rank and rationale. No similarity score authorizes a match.
3. **Test the outcome.** Check client surface, version, valid dates, who initiates the action, who executes it, object, allowed inputs, operation, execution location, output, persistence and permissions. Mark each facet proved, contradicted or missing, with claim IDs. Require a single compatible realization. A feature that writes tasks on one client and reads them on another cannot prove that either supports both.
4. **Assign the relation** using the decision order below. Store a counterexample for every partial or rejected near-match. A stricter implementation may cover a smaller requirement while the converse fails. Never infer a match transitively via a third product.
5. **Review and version.** A reviewer checks the cited passages, counterexample, plan, surface and affected outputs. Bind approval to exact evidence digests. Keep proposals, rejections and stale decisions searchable. If no existing concept fits, propose a new ID with a precise test and owner. A renamed label changes aliases. A changed behavior creates a new revision.
6. **Re-evaluate dependencies.** On a changed or retired source, find dependent claims, mappings, routes, use cases and current cells. Mark them for review, preserve history and exclude unverified positives from live ranking. Reprocess only the affected edges. A change of matching algorithm can reorder suggestions without invalidating human decisions on unchanged evidence.

| First applicable rule | Relation | Effect on the comparison |
| --- | --- | --- |
| Wrong scope or stale, disputed or missing evidence | `unresolved` | Unknown. Request a specific source. |
| Different actor, verb or object defeats the outcome | `different` | Reject this candidate. Another implementation may still qualify. |
| Explicit exclusion of this precise outcome in scope | `excluded` | Negative evidence. Require review and check for a positive contradiction. |
| Same core outcome but some mandatory facets missing | `partial` | Explain the overlap. Do not count it as covered. |
| All required facets proved with explicit conditions | `conditional` | Count once in documented coverage. Check conditions for effective access. |
| All required facets proved without further conditions in scope | `full` | Count once as supported. |

Resolve competing statements for the same outcome, scope and interval before scoring. A reviewed full path wins over a conditional alternative when both are compatible. A matching explicit exclusion and a positive for exactly the same situation trigger a dispute. Do not report unsupported merely because all candidates were rejected. An exclusion that only rules out one transport says nothing about a broader outcome with other paths.

For tool-to-tool similarity, present the common covered needs, reference-only needs, target-only needs, conditional overlap and unresolved needs. For a directional fraction use the reference's covered requested outcomes as the denominator and their covered intersection as numerator. Keep unknowns visible, never treat them as proven gaps, and return null for a zero denominator. Compute a second fraction for the reverse direction. Apply the same profile and cutoff to both sides. No employee data is needed.

## Acceptance cases

A tiny [retrieval probe](validation.md#matching-and-state) found that vocabulary alone missed “Custom apps” and “Model Context Protocol tools.” The intent index recovered them but also left false candidates for the decision step. A realistic evaluation should hold out an entire provider and product version, then measure candidate recall, wrong approvals, abstentions and missed conditions on a separately labeled set. Track false grants separately from missed matches. Use reviewer disagreements to add regression examples before changing a rule.

Include at least search versus fetch, code review versus editing, scheduling versus background execution, account connector versus arbitrary MCP, hosting versus invoking, local versus cloud execution and visible versus authorized. Test multilingual aliases, explicit negatives, a renamed control, a retired plan, a different role, two valid alternatives and a missing passage. Require a human decision if a proposed change turns unknown or unsupported into coverage.
