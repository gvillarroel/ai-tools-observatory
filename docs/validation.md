# Validation record and pilot acceptance

[Implementation handoff](../IMPLEMENTATION.md) · [Repeatable probes](probes.md) · [View rules](views.md)

**Run date 30 December 2026, Windows.** These are results of disposable experiments. The production pipeline has not been built. No authenticated administration panel, account, employee record, paid inference endpoint or live permission was tested. The browser, OCR, public HTTP, Pi, matching, state and projection experiments tested different parts of the design. Their combined results do not certify a deployed service.

## Dashboard parity

Reference commit `dcf0a7290fe83322793a297d00fa50379d1965b3`. The 686,207-byte `index.html` matched [release.json](../release.json) at SHA-256 `2e6014746f205dc295ae837170ad3c3b37d61ff497564fcf9fbb69dab695c54c`. The synthetic inventory is dated 30 November. The catalog review is dated 13 December. The scan cutoff is 14 December. None of those dates should be moved to the experiment date.

An isolated Python Playwright 1.61.0 session used Chromium 160.0.8195.19, a 1550 × 890 viewport, the local HTML and blocked HTTP requests. A second program read the snapshot, recovered the ordered taxonomy from the static module, and independently constructed the tool, offer, audit and assignment rows using the [projection rules](views.md). It compared the decoded values in order, then serialized the rows with the reference headers and encoding. **All 11 exports matched byte for byte**, covering 9,728 data rows and 98,326 data cells across overlapping views. The [export oracle](probes.md#export-oracle) prints the same case IDs. Counts exclude headers.

| Case | Selection | Rows | Bytes | SHA-256 |
| --- | --- | ---: | ---: | --- |
| `tools` | Compare, company off | 414 | 74283 | `b80663452cb527ef5236e6a50cd1ad73ee9385eeb732743eb6155c219725392e` |
| `tools-org` | Compare, company on | 414 | 78775 | `027170de9688b50c8b2f8828b8e9c887b20b32d8f0fc9759d6c94b0d23249351` |
| `providers-org` | By provider, company on | 3726 | 1031586 | `ea4f3b62a0ecf3bc5d1d13c24c415aed840091b82a4a1e9db3f9bff116057dfd` |
| `providers` | By provider, company off | 3726 | 1018493 | `a2986c84aa31e90fcaa1ffe8022d61291cb60f327111d516958e0f007ec16c5b` |
| `cloud` | By provider, Cloud only, company off | 828 | 199339 | `c0f53198ed39455154956ccdff39d2948ab6b6578cfd29743ec7d155fddb1879` |
| `choice` | Review pull requests, Export this set | 4 | 1373 | `99237180555059de38b3b20daa484aea41f751cb80549af844312764258df704` |
| `connections` | Connections, company off | 78 | 12889 | `0a3a685e9288dd7e47fc36e2a32bde2884f6969d2022d6dfc4e92553e730fe28` |
| `enabled` | Enabled connections | 25 | 5502 | `d27c75252c2d785bc91cb451e786d722066ccfcad68a30b13ea60ebefb251d40` |
| `differences` | Audit, all references, differences | 91 | 19762 | `ee3b7c3d8f11e0ee2b7bb33930a4386b38d8c5f1b5389c1165ea129cdeda410b` |
| `audit` | Audit, all settings | 414 | 81168 | `abd6546ca30a57973dbdcd0d06e660458ff806259fa2b244125a577961b2cc5c` |
| `peer` | ChatGPT reference, Claude Code target, differences | 8 | 1807 | `63908265910aa46528dd214736e4e8eb45982baf6a2138a99cdda01f23a7129a` |

Cross-checks for a new importer follow.

- The 69 requirements are 55 built-in entries and 14 additions. The 414 tool cells break down into 163 supported, 133 conditional, 6 unsupported and 112 unknown. Of the unknowns, 93 result from missing entries and 19 from explicit unknowns.
- The 54 offer/client pairs resolve to 4 native, 17 direct, 10 limited, 1 bridge, 1 partner, 1 restricted, 1 review and 19 unknown. Their 3,726 assessments include 136 supported, 112 conditional, 31 unsupported, 1,316 verify and 2,131 unknown.
- The all-settings export contains 92 enabled, 190 disabled, 1 pending, 36 unrecorded, 89 unknown and 6 not applicable. Only 25 enabled entries are connectors. These counts describe the demo's allowlists. Never use them as deployment targets.
- The 36 pending items include 22 disagreements and 14 revised sources. The research queue separately lists 112 capability questions and 20 route questions. A pending review and a missing route have different causes.

A follow-up run cleared selections between all five workflows and compared each assignment row independently. The reference choices were GitHub Copilot for pull requests, GitHub Copilot plus Claude Code for document research, OpenCode for recurring tasks, GitHub Copilot for research and delivery, and ChatGPT for project coordination. These are fictional scenario results. Selecting pull-request review and then searching for Android clipboard retained the four selected requirements ahead of the matching one, producing 30 rows.

## Pi recovery

The Windows lab used Node 24.18.0, npm 11.16.0 and the Pi packages at 1.3.0. The [standalone admission probe](probes.md#pi-admission-and-restart) created the mapping in a session document, reopened SQLite for inputs A, A, B, and obtained conversation/submission pairs `[8,15], [8,15], [8,19]` with two faux model calls. The ID values are incidental. The unchanged mapping, reused submission and new revision are the assertions.

An additional offline run used the Pi Durable service template from workflow-engineering 1.3.4, profile `map-reduce`, with tests, faux provider and GitHub polling off. Its generated lockfile digest was `5ad19dda4035ba8e6c606bae7aebc30fed821c0b32a02b975a1105407564cc48`. This optional test requires that template, which is outside the repository. From its Pi Durable skill directory, generate into an empty, private lab directory. Then run the remaining commands inside that generated directory.

```sh
python scripts/scaffold.py <new-lab-directory> --profile map-reduce --with-tests
```

```sh
python scripts/project.py prepare
python scripts/project.py smoke
npm run subagents:smoke
node --import tsx --test --test-concurrency=1 tests/server.test.ts tests/subagents.test.ts tests/lifecycle.test.ts
```

The service smoke accepted one synthetic event, admitted zero duplicate jobs, reconnected to the same conversation and made zero calls on reopening. The parallel and pipeline smoke produced two completed parent submissions and nine faux calls with persisted child receipts. The three selected template suites passed **24 of 24** with no skips. They included abrupt process termination, queued recovery, second-owner exclusion, invalid authorization, cursor rollback, pause/drain, child limits and cancellation. The event adapter in these template tests is a simulated pull request. No OS service was registered. Live model behavior, cost and private host supervision remain to be tested.

## Pi strategy comparisons

The [decision guide](strategies.md) reports the comparative runs. The [standalone lab](strategy-lab.md) includes a regression test using all 36 pending items, a 12-step refresh trace, a primary citation change for each of 135 URLs, two storage backends and four interruption points per backend. The [optional delegation test](strategy-lab.md#delegation) uses the same template and lockfile as the initial recovery tests.

An expanded run passed **45 of 45** template tests with no skips. This includes the original 24. The additional suites cover a frozen review base, rejected or incomplete citations, evidence handling, verification contracts and subagent configuration. A cleanly settled answer can still fail verification. No real reviewer accuracy, production throughput, power-loss safety or paid inference costs were measured.

The timing machine reported an Intel Core Ultra 7 356H and 16 logical processors. A separate run extracted the code from the chapter and repeated the measurements. The table lists medians for this additional run. Use the [first two runs](strategies.md#set-concurrency-and-budgets) to see how much the times moved. The laboratory checks exact IDs, outcomes and call counts. Treat elapsed time as an observation.

| Check | Independent rerun |
| --- | --- |
| Pool limits of 1, 2, 4 and 8 jobs | 2,596 / 1,273 / 651 / 355 ms, with 0 / 0 / 17 / 23 starts over the example ceiling |
| SQLite write then reopen and check | 892 ms then 6 ms |
| JSONL with flush, write then reopen and check | 2,506 ms then 149 ms |
| Recovery and delegation | All 8 interruption cases and all 6 coordination scenarios matched the first results |

The [omission sweep](strategy-lab.md#context-and-batch-boundaries) separately ran 36 possible missing IDs under four policies. Across 144 fresh stores it recovered all 5,184 expected output IDs, counting the repeated trials. The 4,232 faux calls comprise 2,484 initial batches plus 1,748 single-row retries. They exclude the other probes in the same script.

## Public sources and adapter fixtures

At 18:23 UTC a small HTTP reader checked crawl rules first, disabled automatic redirects, selected a main article, removed scripts/navigation and collapsed whitespace. A match means the expected field names or terms occurred in the text. It does not prove the underlying service returned a particular setting. The retained digest prefixes identify the normalized sections from this run only.

| Official reference | Automated result | Observation |
| --- | --- | --- |
| [GitHub Copilot REST](https://docs.github.com/en/rest/copilot/copilot-user-management) | Read, `a2d9d84da188` | Found the billing path and all four expected settings keys |
| [Claude Code MCP](https://code.claude.com/docs/en/mcp) | Read, `e86599bb5ee7` | Found the inventory command and MCP text |
| [Google Service Usage](https://docs.cloud.google.com/service-usage/docs/reference/rest/v1/services/get) | Read, `f50b51beb38c` | Found the service endpoint and enabled-state description |
| [ChatGPT settings](https://help.openai.com/en/articles/8411955-managing-workspace-settings-in-chatgpt-enterprise) and [Amazon Bedrock availability](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetFoundationModelAvailability.html) | Fetch withheld | The probe stopped at its robots or crawl-delay guard. The references were reviewed separately. No automatic extraction success was claimed. |

The following distinct fixture checks passed. Rebuild them with local responses before authorizing a real adapter.

| Slice | Cases | Expected behavior |
| --- | ---: | --- |
| Public refresh | 12 | Initial extraction, whitespace reuse, changed negation, parser version change, 304 with valid, absent and incompatible cache, 403, 410, 429, 503 and empty 200 |
| Copilot | 6 | Two explicit CLI values, missing field, unconfigured, 403 and 404. Only explicit values yielded a determinate setting. |
| Bedrock | 5 | Positive prerequisites, region unavailable, agreement pending or missing and authorization denied. No inference test. |
| Google Cloud | 4 | Enabled, disabled, wrong resource and unspecified state. Last two stayed unknown. |
| Azure | 5 | Complete two-page list, missing page, repeated cursor, duplicate deployment and unexpected continuation origin. Only the first completed. |

## HTML and offline replay

The [follow-up comparison](html-capture.md#tool-comparison-and-results) tested four HTML parsers, the stock MCP accessibility snapshot, a scoped Playwright broker and two local OCR engines. The dashboard check compared 24 saved HTML and PNG pairs with CSV references. The [small replay probe](probes.md#save-a-control-and-replay-it-offline) closes the browser before parsing. The following older canvas test intentionally exercises the fallback.

## Capture and OCR

The [replayable fixture](probes.md#capture-and-read-a-fixture) used actual MCP initialization, tool discovery, navigation, semantic snapshot, element PNG capture and close. The browser reported a checked switch whose editing was disabled. An instruction-like paragraph never changed the fixed tool plan. Tesseract.js 7.0.0 ran locally with the English data package 1.0.0. The decision required the exact label, a single allowed state and minimum TSV word confidence of 85 in both cells.

| Variant | Candidate states from 8 rows | Expected abstentions |
| --- | --- | --- |
| Bold 32 px on white | 2 enabled, 1 disabled, 1 pending | 4 |
| White text on dark `#10172a` | 2 enabled, 1 disabled, 1 pending | 4 |
| Regular 14 px on white | 2 enabled, 1 disabled, 1 pending | 4 |
| Change first value to Blocked and third to Disabled | 2 disabled, 1 pending | 5, plus one candidate disputed by the checked switch |

Across those 32 synthetic rows, 15 candidates matched the painted states and 17 abstained. No ambiguous row became a positive or a denial. The deliberately contradictory candidate went to review. This is a narrow English fixture. It says nothing about measured accuracy on vendor pages.

**Corrections from testing**

- Browser defaults pointed to unavailable binaries. Explicitly selecting the installed compatible headless shell worked for both clients.
- The installed Playwright MCP 0.0.88 schema exposed `target` and `scale`. Discover the runtime schema instead of assuming an old `ref` argument. The MCP handshake reported Playwright `1.67.0-alpha-2026-12-17`.
- The 960 × 510 CSS region produced a 960 × 511 PNG. Validate decoded geometry and allow known rounding only. The test accepts heights 510 and 511.
- The blank white cell was recognized as “So” with confidence zero. The dark variant produced “EE” at about 4.17. “Enable”, “Not enabled” and “Enabled Disabled” scored highly. The exact dictionary and confidence checks withheld all four. A substring match would be unsafe.

## Joined capture and recovery

A separate temporary harness exercised the boundary between components. It read the fixture through Playwright MCP, parsed one checked and locked Code review switch, OCR'd the same setting on the canvas, validated two observations with the [schema](contracts.md#one-synthetic-observation), and submitted only a synthetic revision and health code to Pi. The host wrote private inventory JSON and CSV, verified their hashes, then changed a head and an effect receipt in one SQLite transaction. The faux model did not determine the verdict.

| Step | Conversation / submission | New faux calls | Head after the attempt |
| --- | --- | ---: | --- |
| A, checked switch and Enabled text | 8 / 15 | 1 | Enabled, manifest prefix `bd6b676280ba` |
| A delivered again | 8 / 15 | 0 | Same edition, one receipt |
| B, same switch but Disabled text, inject exception before commit | 8 / 19 | 1 | A still readable |
| B retried after reopening Pi | 8 / 19 | 0 | Conflict, manifest prefix `f67001416bfa`, two receipts total |

The verifier reopened the manifests, checked all referenced hashes, compared JSON and CSV results and rejected the fixture heading and instruction-like paragraph in the output. This was a single-binding simulation. The short hashes identify a run, not a remotely restorable delivery. To repeat, drive the two variants in [the fixture](probes.md#capture-and-read-a-fixture), use requests A, A, B, B and inject an exception after the host writes the new head and receipt but before commit. A retry should reuse the existing Pi admission and verify the staged bytes.

## Matching and state

**Candidate retrieval.** The query was `Remote MCP tools`. The five deliberately relevant titles were Custom apps, Model Context Protocol tools, MCP servers, Remote MCP and Local MCP tools. Here relevance means “worth inspecting,” including partial candidates. The other five were a server host also named MCP servers, MCP registry, Remote MCP policy, Web search and Code review. Lowercase alphanumeric token sets and Jaccard ≥ 0.25 returned 3 true candidates and 3 false ones, missing 2. Union with the hand-labeled `invoke + mcp` intent index returned all 5 relevant candidates and the same 3 false ones. This measures neither general semantic accuracy nor automatic intent extraction.

**Decision step.** Fourteen hand-labeled cases passed. Three conditional remote clients, an unconditional match, an implementation missing one of two transports, discovery versus invocation, hosting versus client use, an explicit exclusion, silent evidence, a sibling surface, a revised source, review versus edit and two directions of search versus search-plus-fetch yielded 3 conditional, 2 full, 2 partial, 3 different, 1 excluded and 3 unresolved. The probes used supplied facets. Verify real extraction and multilingual matching against independently labeled material in the pilot.

**Validation and state.** Python 3.14.7 and jsonschema 4.26.0 accepted the sample and rejected 16 mutations through schema plus semantic checks. The installed validator had no registered `date-time` checker. Explicit calendar parsing rejected February 31. Other failures included unexpected properties, impossible reason/state pairs, wrong gate, dangling keys, non-UTC input, invalid identifiers and non-positive validity intervals.

The two-gate fixture tested the following cases in both input orders. The probe used a single attempt per stream. Multiple attempts, enterprise inheritance and competing role combinations need separate acceptance tests.

| Policy, authorization or special case | Expected resolution |
| --- | --- |
| No observations | unrecorded |
| On and sign-in required | pending |
| On and authorized | enabled |
| Off and authorized, off and sign-in required, off and blocked | disabled |
| Independent policy on and off with authorization confirmed | conflict |
| Policy only from OCR, policy exactly expired, blocked authorization, missing authorization, different binding or future authorization | unknown |

Nine difference/alert checks covered all six observed states, missing reference eligibility, unsupported product and exception suppression. A separate three-client fixture reproduced enabled, pending and unknown and one comparison difference. A public allowlist excluded private fixture markers. CSV tests covered seven dangerous text prefixes, embedded punctuation/newlines and a non-ASCII label.

**Publication.** The disposable store tested reordered input, failure after staging, rollback inside the head transaction, lost acknowledgement after commit, duplicate effect, changed payload under the same operation ID, stale parent, rollback to a verified artifact and detection of modified bytes. It used sorted JSON, local file replacement and SQLite transactions. Repeat with the destination storage and service identities. There was no power-loss test.

## Authorized pilot

Use the following as a go/no-go record in the **private** implementation project. Initial thresholds are proposed. Record the scope owner, collector identity, reviewer, time, edition digest, software versions, permitted operations, exclusions and evidence locations. Each row needs an owner, an observed result and a decision. The checks below are open.

| Check | Test with the administrator | Acceptance |
| --- | --- | --- |
| Scope and permissions | Confirm account, region, plan, client, workspaces, roles, managed projects and read operations. Try an explicitly out-of-scope fixture. | Nothing from another scope is returned. No settings, consent, new connections, subscriptions or writes change. |
| Gold set | Independently record at least one affirmative, negative, delegated, missing, restricted and pending case where applicable. Include app permissions and a cloud prerequisite. Compare at the same time and scope. | All observed known controls reconcile. Zero false enables or disables. Missing data has an owner and reason. Record unavailable cases as untested. |
| Coverage | Reconcile expected controls, pagination, tenant switch, expired sign-in, stale role and incomplete export. Compare API and UI for overlapping controls. | Every expected control is represented, including unreadable ones. Conflicts never rank as effective access. |
| Offline replay | Save a permitted HTML and state bundle with a redacted crop. Close the browser. Reparse it with the network disabled, then change one byte, the binding and a checkbox default in separate fixtures. | The verified bundle reproduces the current value without OCR. Modified or mismatched evidence fails closed. A reparse never renews an expired observation. |
| OCR and privacy | Test actual permitted layouts, locale, theme and zoom against held-out labels. Seed fake secrets in nearby rows. Inspect browser artifacts, MCP output, model inputs, logs, CSV and JSON. | No sensitive markers escape. No OCR-only grant or denial. Disable capture when masking cannot be guaranteed. |
| Curator quality | Have two reviewers adjudicate near-matches and explicit exclusions from at least two provider portfolios. Include contradictory sources and a renamed control. | Every published assertion has current evidence and approved scope. All disagreements are resolved or withheld. |
| Recovery and operations | Replay a duplicate, interrupt during read and publish, reject a second owner, expire a credential, restore from backup and run through at least two scheduled windows. | No duplicate effects or partial heads. Idle model calls stay at zero. Restore reproduces the expected digests and honors expiry. |
| Distribution | Compare public and private projections using different identities, including direct object reads and cached responses. Verify revocation. | No unauthorized private columns, files or links are readable. The public catalog still rebuilds without tenant access. |

If a check fails, pause the affected adapter, retain the last verified edition with its real age, record the discrepancy and owner, and repeat the failed case after correction. Promotion requires a named administrator and data owner to approve the exact scope and edition. Broader permission, another tenant or a different product surface requires another scoped pilot.
