# Choosing a Pi Durable strategy

[Implementation handoff](../IMPLEMENTATION.md) · [Operating the agents](agents.md) · [Reproduce the experiments](strategy-lab.md)

**Start with a host that assigns known jobs, one SQLite owner per partition and two active public jobs.** Let Pi Durable carry evidence, proposals and review across interruptions. Keep timers, collection, validation, joins and publication in host code. Create a fresh conversation for each independent assessment. Combine a few claims only when the same passage, scope, release and review rules apply.

These choices answer different questions. A cheap way to check a page can be a poor way to review a contested mapping. Pick the smallest unit that can fail, be retried and be approved independently.

| Work to do | Start here | Change course when |
| --- | --- | --- |
| Keep provider documentation current | Conditional fetch, scope-aware change detection and a public curator for changed meaning | A page lacks reliable section boundaries. Recheck the entire versioned page. |
| Check an organization setting | Authorized read-only API, then brokered MCP capture and offline parsing | A required label exists only in pixels. Try approved local OCR on that crop and require corroboration. |
| Compare several clients | Dispatch independent work from the host. Join by requirement and surface. | The next question depends on evidence just discovered. Allow a bounded supervisor to request a specialist. |
| Decide if a feature covers a requirement | Retrieve candidates from approved mappings and facets. Evaluate both directions. | New mapping, incompatible scopes or dispute. Open a separate review against fixed evidence. |
| Rebuild the tables | Recompute a complete edition from JSON at a fixed cutoff | Full rebuild misses the publication deadline. Compare incremental output against a full rebuild before switching. |
| Recover after interruption | Reuse the saved conversation, request ID and operation receipt | Evidence or rules changed. Create a new revision and invalidate old approvals. |

## What the comparisons measured

On 30 December 2026 the lab ran Node 24.18.0 on Windows with the [Pi Durable 1.3.0 Harness](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/README.md) and its [faux provider](https://github.com/earendil-works/pi/blob/v1.3.0/packages/ai/src/providers/faux.ts). The Harness, storage, restart and transcript behavior were real. Model replies, response delay and faults were scripted. No tenant, paid API, live quota or real model evaluation was involved.

The workload uses the [frozen example](validation.md#dashboard-parity). Its 36 pending assessments span five products and 27 product/source pairs. The experiments use IDs and status fields. They leave the 22 disagreements and 14 revised-source cases pending. Other experiments use explicitly described synthetic inputs. Counts of calls and text bytes help compare work. They cannot predict a bill or an accuracy rate.

## Refresh public documentation

**Reuse an extraction only if the evidence that could change its meaning is identical.** The [refresh test](strategy-lab.md#document-refresh) passed through 12 checks of one public surface. Ten had readable content. One was blocked and one was expired. The fixture included presentation changes, a changed plan heading, explicit negation, a return to an earlier version, a parser change and a rule change requiring review.

| Cache key for interpretation | Calls | Wrong outputs across 12 checks | Failure |
| --- | ---: | ---: | --- |
| New key per readable check | 10 | 0 | Repeated unchanged work |
| Entire page contents | 5 | 1 | Missed a changed parser |
| Entire page and parser version | 6 | 0 | Repeated work for unrelated edits |
| Sentence alone | 2 | 2 | Missed both the plan and parser changes |
| Sentence, governing plan and parser version | 4 | 0 | Requires a reliable dependency boundary |

A sentence that still says “invoke” can move under a different plan. For real pages include the product, surface, locale, document revision context, heading path, table headers, surrounding qualifiers, footnotes, exclusions and cited dependencies. Preserve negation and the original locator. Include the adapter, extraction schema, prompt and model versions when they influence interpretation. Keep the raw page digest for provenance. If the adapter cannot prove which text governs the statement, use the versioned whole page. Revalidate citations after any layout change.

Keep three identities separate.

1. **Observation.** Record each attempt and its time, even on a cache hit. A denied or incomplete read cannot refresh evidence. Expiry still runs with no new input.
2. **Extraction.** Reuse an immutable parsed result for the same input and extractor versions. Reuse a public fetch across surfaces only if identity, request representation and authorization match. Each surface still needs its own attribution check.
3. **Decision.** Re-evaluate the current requirement, scope and rules. A → B → A creates a new revision on the return to A. In the trace, six changes of interpretation input or rule produced four distinct scoped extractions. Hold changed decisions for review as required by the [approval policy](agents.md#prompt-contracts).

## Choose a conversation and a batch

A portfolio curator can own many independent jobs. Keep its role stable and give it only the evidence needed for the current job. The [context test](strategy-lab.md#context-and-batch-boundaries) made **36 calls for each row of this table** with compaction disabled. The last column counts calls whose input history contained at least one other product. UTF-8 totals include prior assistant replies and current input, excluding metadata, tools and system instructions.

| Conversation reused for | Conversations | Total text bytes sent | Largest call in bytes | Calls seeing another product |
| --- | ---: | ---: | ---: | ---: |
| All work | 1 | 90,651 | 4,863 | 22 |
| One product | 5 | 25,856 | 1,897 | 0 |
| One product and source | 27 | 6,079 | 515 | 0 |
| One assessment | 36 | 4,213 | 129 | 0 |

**Conversation reuse and batching are separate decisions.** The next test put each group into one request. The scripted provider omitted one ID in the four-item ChatGPT Work group. The validator rejected the entire affected answer and retried its members singly. All four strategies recovered the exact 36 IDs.

| Request groups | Calls without the omission | Rows accepted on first pass | Rows retried | Total calls with the omission |
| --- | ---: | ---: | ---: | ---: |
| All work together | 1 | 0 | 36 | 37 |
| Product | 5 | 22 | 14 | 19 |
| Product and source | 27 | 32 | 4 | 31 |
| Individual assessment | 36 | 35 | 1 | 37 |

**Does the result depend on which ID is missing?** The [full sweep](strategy-lab.md#context-and-batch-boundaries) moved the omission through every position under every policy. All 144 trials recovered all IDs. The 4,232 calls below are the batch experiment alone. Each retry submitted a single row.

| Batch boundary | Calls across 36 trials | Rows retried across 36 trials | Average rows retried per trial | Worst retry count |
| --- | ---: | ---: | ---: | ---: |
| All work | 1,332 | 1,296 | 36.00 | 36 |
| Product | 532 | 352 | 9.78 | 14 |
| Product and source | 1,036 | 64 | 1.78 | 4 |
| Individual assessment | 1,332 | 36 | 1.00 | 1 |

The product batch needed the fewest calls with one omission. The source batch bounded retries to four and kept different source contexts apart. Individual requests protected all unaffected rows. The sweep gives each missing ID equal weight. It does not estimate how often real providers omit a result or how failure probability changes with batch size.

Use one job per contested assessment. For routine extraction, start with at most four small claims per request from the same scope. Four was the largest observed group in this fixture. The grouping here uses a source key. Real jobs must also agree on surface, audience, policy scope and evidence version. Grouping only by product saved more calls in this example but tied unrelated claims to one answer. Never combine private partitions.

Require the complete expected ID set, one result per ID, allowed citations, matching scope and a valid schema. Reject duplicates, extras and unsupported conclusions. Retry smaller units under new attempt IDs linked to the failed batch. Preserve the original receipt. Retrying the exact same Pi request recovers its existing outcome. Stop on repeated invalid output and route it to the owner.

## Choose who coordinates the work

The [delegation experiment](strategy-lab.md#delegation) asked for three synthetic claims, one each for ChatGPT web, Claude Code and Copilot CLI. The second run returned an empty reply for Claude. The two delegated modes used the workflow-engineering 1.3.4 template. All modes used Pi conversations. Only the delegated modes used a model as the parent.

| Strategy | Calls with three answers | Calls with blank second answer | Usable answers after that failure | Prior specialist outputs visible to later specialists |
| --- | ---: | ---: | ---: | --- |
| Host dispatch and deterministic merge | 3 | 3 | 2 | None |
| Parent delegates in parallel | 5 | 5 | 2 | None |
| Parent delegates in sequence | 5 | 4 | 1 | Yes, third task skipped after failure |

**Known list of tasks.** Give the host the list. It saves the two parent calls for planning and summarizing in this scenario. Store each result independently. When Claude is missing, keep the ChatGPT and Copilot findings, report Claude as unresolved and leave the three-way conclusion open. A completed parent response can coexist with an unanswered child.

**Question discovered during research.** Allow a supervisor when it must decide whether a missing condition warrants another public specialist. Send the smallest approved evidence set. Disallow recursive delegation, browser access and writes. In the illustrated [host budget](agents.md#bootstrap-in-a-new-private-workspace), three one-call specialists and two parent calls leave room for only one more call. Enforce limits at dispatch including retries, model turns and parent synthesis. A child count alone cannot cap model spend. Queue a later review if the budget runs out.

**Dependent review.** Use a sequence for draft → critique → revision when critique requires the draft. If the reviewer must form an independent opinion, fork a clean approved rubric and ask for a separate assessment **before** showing the draft. Pin the rubric, source digests, prompt, tools and model at the accepted entry. Fork once per case. A fork inherits the selected history and can repeat input costs. Keep exploratory conversations out of the base. Inspect [Pi's fork semantics](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/README.md#more-conversations-and-forks) and the [tested review path](strategy-lab.md#delegation).

For example, a model can suggest that two clients both invoke a remote MCP tool. The [matching test](validation.md#matching-and-state) retrieved three of five relevant candidates by name and five of five after including the supplied intent index. Both returned three false candidates. Let host code check the required actor, action, transport and scope against cited facts. Ask a mapping reviewer to resolve partial evidence and explicit exclusions. Require [human approval](agents.md#prompt-contracts) for new mappings. A saved decision can answer repeated questions without calling a model while its prerequisites remain valid.

## Set concurrency and budgets

The [pool experiment](strategy-lab.md#concurrency-and-storage) processed 27 independent public batches with a 45 ms simulated wait per response. The two runs below each used one warm-up and five measured passes per limit, alternating order. All limits returned all 36 IDs with 27 calls. The observation counter recorded a start when at least two other replies were already in progress. No call was delayed or rejected by that counter.

| Maximum active jobs | Median ms, first run | Median ms, repeat | Median starts over an illustrative two-call ceiling, first / repeat |
| ---: | ---: | ---: | ---: |
| 1 | 2,564 | 2,425 | 0 / 0 |
| 2 | 1,230 | 1,157 | 0 / 0 |
| 4 | 620 | 611 | 17 / 15 |
| 8 | 356 | 373 | 23 / 21 |

Two was the fastest tested choice that stayed within the example ceiling. Larger pools improved throughput when unconstrained. These timings include conversation creation, submission, settlement and answer checks. They exclude opening and closing the store. Repeat on the target host with representative request sizes and actual provider quotas.

Use separate limits for host jobs, fetch origins, model provider, tokens per minute and browser sessions. Two active jobs can spawn more than two model calls. Acquire a provider permit for each turn, including child calls. Release it while the parent waits for children. Otherwise the parent can occupy a slot its child needs. Keep a single browser operation per private session. Start with one fetch per origin. Honor [retry deadlines](agents.md#proposed-starting-limits). Never use extra workers to bypass denial or throttle responses.

Measure p95 time to a reviewed result, queue age, provider throttles, token usage and cost per accepted change. Calculate cost from actual input, output and cache usage at the selected rates, including failed attempts and human review time separately. For an unchanged cycle report total cost and zero changes. A cost per change has no denominator there.

## Choose storage and test restart

Use SQLite for a resident owner. Keep the published JSON edition independent of Pi's internal storage. JSONL is an option for a short, bounded replay where inspecting the log helps. The [SQLite implementation](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/src/storage/sqlite/node.ts) uses WAL with normal synchronization. The [JSONL implementation](https://github.com/earendil-works/pi/blob/v1.3.0/packages/durable/src/storage/jsonl/storage.ts) also holds history in memory. The lab enabled `fsync` for JSONL. Synchronization guarantees differ.

Each [storage trial](strategy-lab.md#concurrency-and-storage) created 27 conversations, submitted one batch each, closed, reopened and resubmitted the identical requests. Both stores returned all original submission IDs with **zero additional calls**. Changing only the request ID and changing only the conversation each triggered a new call. Each column gives the median of three measured passes after warm-up, then the median from a repeat run.

| Backend | Open, write and close, ms | Reopen, replay and check, ms | Logical bytes after close |
| --- | ---: | ---: | ---: |
| SQLite | 937 / 840 | 7 / 4 | 212,992 / 212,992 |
| JSONL with flush | 4,268 / 2,701 | 154 / 141 | 103,022 / 103,049 |

JSONL took fewer file bytes for this small fixture. SQLite reopened and checked the receipts faster in both runs. File sizes exclude allocated block overhead. No conclusion about power loss, remote filesystems, long-term memory growth or multi-writer safety follows from this test. Keep the owner lock.

The [interruption test](strategy-lab.md#process-interruption) exited a process without closing the Harness at four points for each backend. Both stores recovered the same conversation and submission. A second replay made zero additional calls for every case.

| Exit point | Total provider starts including recovery | What the host should do |
| --- | ---: | --- |
| Submission admitted | 1 observed | Recover by the original IDs. A provider start may race the exit. |
| Inside the provider before its reply | 2 | Budget for a repeated call. Reconcile any separate external action. |
| Answer settled before writing | 1 | Validate the saved answer and apply the pending effect. |
| Effect written before acknowledging | 1 | Check the existing operation and digest, then acknowledge. |

The test used one exclusive-create file as its effect. All eight cases ended with one artifact. A real publisher needs a unique operation ID, expected parent, digest and durable receipt at the destination. Follow the [publication protocol](contracts.md#publish-once-and-recover). Validate crash recovery again with the actual database, object store and model provider.

## Keep private collection and table generation deterministic

**Private settings.** Ask the broker for one approved read operation. Prefer a typed API or export. On a browser-only page wait for the right tenant and settled controls. Save a filtered rendered fragment, current properties and a cropped screenshot when allowed. Use a restricted artifact reference in the receipt. Reparse the saved bundle locally after adapter changes without reopening the browser or moving the observation time. Never place these artifacts in a public conversation.

The [panel experiment](html-capture.md#synthetic-panel) recovered 17 known states with normalized HTML and live properties. Nine cases correctly remained unresolved. The MCP accessibility snapshot alone recovered 14. Use local OCR only for a specific image-only label or value with adequate context. The [pixel comparison](html-capture.md#pixel-only-fallback) favored Windows OCR at 2× for that English fixture. Recheck it on actual themes and languages. An OCR result by itself cannot grant or deny access. Keep a denied page blocked. Changing the reader cannot supply missing permission.

**Flat files.** Prefer a complete deterministic rebuild while it fits the reporting window. The [existing export checks](validation.md#dashboard-parity) cover 11 files and 9,728 rows without model calls. Pi should track versioned inputs, exceptions and receipts. A script should emit each row from a fixed edition and cutoff. Apply future subject and membership changes only in authorized private views.

The [dependency probe](strategy-lab.md#impact-of-a-changed-source) considered the primary citations of all 321 stored tool claims. The 143 product/source bindings referenced 135 distinct URL strings. One simulated revision per URL yielded the following counts across all 135 independent trials.

| Invalidation strategy | Candidate positions across trials | Missed dependent positions |
| --- | ---: | ---: |
| Inspect all 3,726 offer rows each time | 503,010 | 0 |
| Follow every primary URL → product claim → offer row | 2,889 | 0 |
| Follow only the first binding of each URL | 2,736 | 153 |

Eight URLs served more than one product. A change to the Work page touched four ChatGPT claims and three Codex claims, each attached to nine offers. That makes 63 positions to recheck. Following ChatGPT alone misses 27. These counts measure which rows need checking. Actual statuses can remain unchanged. The test compared primary citation revision markers against a full scan. Real incremental rebuilds must include secondary dependencies, route claims, policy inheritance, exceptions, time boundaries, ranking, suggested sets and aggregates. Recheck both old and new edges when a mapping moves. Fall back to a full rebuild if the graph is incomplete.

## Decide when to change the defaults

Treat these as proposed operating rules. Retain the baseline until a candidate passes the same tests with the same evidence, versions and cutoff.

1. **Pilot one public portfolio.** Start with a versioned whole-page key and one assessment per job. Introduce a scoped key only after proving that changed headings, conditions, negation, removed links and parser revisions invalidate the right records. Run a periodic full comparison to detect missed changes.
2. **Compare a faster policy in shadow.** Replay the same queue under both policies. Include an altered plan, a blank child, quota pressure, expired evidence, one invented citation, a duplicate delivery and a process interruption. Compare accepted IDs, claim digests, false assertions, abstentions, pending owners, duplicate effects and output hashes. Any private data exposure, false grant or denial, unowned unresolved item, skipped approval or unexplained table difference blocks promotion.
3. **Test model quality separately.** Have administrators independently label held-out public claims by product, plan, language and difficulty. Resolve disagreements before scoring. Compare the same model with and without batching, then compare models with the strategy held fixed. Measure candidate recall, false equivalences in each direction, citation support, reviewer overrides, cost and p95 completion time. Include hard negative pairs such as hosting versus invoking an MCP server. Keep the reference labels out of the agent prompt.
4. **Adopt the least expensive policy that passes the agreed quality and freshness targets.** Keep the old configuration, prompt and evidence version so it can be restored. If an adapter, rule or model changes, repeat the comparison. Run the [authorized pilot](validation.md#authorized-pilot) before any tenant-facing release.

For each comparison store a private run record with the input edition digest, partition, case set, configuration and prompt digests, dependency lock, model and extractor versions, trial number, timings, outcome counts, usage, output digest, decision and approver. Never log sensitive prompts, screenshots or unredacted browser responses to explain a benchmark.
