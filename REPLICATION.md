# Replicating AI Tools Observatory

This guide covers two independent goals. To host this exact example, use the files in this repository. To build a similar service for an organization, follow the data, authorization, processing and validation steps below. This distribution contains the compiled application and release documentation. The build pipeline and its private research checkpoint stay outside the public release.

## 1. Run the exact published example

1. Clone `https://github.com/gvillarroel/ai-tools-observatory.git` or download a release by commit. Keep `index.html` byte-for-byte intact. The inline scripts are identified by hashes in the content security policy.
2. Check its SHA-256 against [release.json](https://github.com/gvillarroel/ai-tools-observatory/blob/main/release.json) with `Get-FileHash .\index.html -Algorithm SHA256` on Windows or `shasum -a 256 index.html` on macOS and Linux. A matching digest detects copy errors. Use a trusted revision as the reference.
3. Open `index.html` directly or run `python -m http.server 8080 --bind 127.0.0.1` inside the cloned directory. Visit [the local preview](http://127.0.0.1:8080/). The HTTP version exercises preference persistence.
4. For a public replica, publish these synthetic files on static hosting. For GitHub Pages use the repository root on the publishing branch. Keep `.nojekyll` and the Open Sans license. Serve HTML as UTF-8. Disable HTML rewriting and script injection.
5. Check a fresh browser session, a nested URL, the mobile layout and the most important CSV exports. Compare the response digest with the release. Roll back by redeploying the last verified files together.

The HTML is self-contained. There are no dashboard API calls, tracking beacons, model requests, external scripts, background synchronization or runtime databases. A new publication changes what the next page load shows.

## 2. Design the service around the audience

| Audience | Decision | Minimum inputs | Scope of a real release |
| --- | --- | --- | --- |
| Leadership | Where is adoption changing? | Roster by period, eligible tools, activity and source completeness | Suppressed company and division aggregates |
| Manager | Where should we offer coaching or access help? | Time-bounded manager relationship, activity days, eligible review samples | Authorized reports only |
| Individual | Which practices and model choices could improve my results? | Own activity, eligible task reviews, consented references, cost and model version | Self and explicitly approved comparisons |
| Administrator | Which settings or connections need investigation? | Dated inventory, intended policy, scope, entitlement, connector and authentication state | Authorized tenants and managed projects |
| Tool user | Which tool and provider cover my workflow? | Capability taxonomy, official evidence, offers, plan constraints, allowed configuration | Public evidence and any permitted internal catalog |

Each release has a declared audience, an owner, a source cutoff and a refresh cadence. The example profile picker demonstrates navigation only. For real data the host must establish identity and check access before returning a document or data object. Disabling a control or hiding a table cannot protect its contents.

## 3. Keep independent inputs independent

| Input | Minimum fields | Example and checks |
| --- | --- | --- |
| Roster | Stable person ID, effective month, team, division, permitted manager | Include inactive people. Assign a single reporting team per period or compute distinct counts upstream. |
| Tool activity | UTC day, person ID, tool, activity unit and positive count, nullable input, output, cache reads and writes | Collapse duplicate events. Keep non-user identities separate. A missing token split stays null. |
| Skills | Tool, activation count, explicitly tagged request tokens | Count tagged tokens once within tool totals. Exclude prompts and content. |
| Practice outcomes | Task and rubric version, matched case set, participant, month, model version, attempts, first-pass acceptances, verification count | Check that each count is bounded by attempts. Verify the reference has consented and used the same cases. |
| Model economics | Version alias, lifecycle, effective dates, units, currency, price source and measured cost | Separate test pricing, contract rates, committed seats and real usage. Report unavailable costs as unknown. |
| External benchmarks | Exact model version, creator, index methodology version, measurement window, units, reference rates and retrieval time | Confirm the permitted audience. Keep external research separate from matched task trials and employee measures. |
| Product evidence | Tool and feature IDs, status, surface, prerequisites, official URL, checked time, content fingerprint | Supported, conditional, explicitly unsupported or unconfirmed. Preserve conflicting evidence for review. |
| Workspace inventory | Tenant or project, tool, capability or connector, actual state, intended policy, observation method and date | Distinguish disabled, authorization pending, missing record, unavailable evidence and product limitations. |
| Provider access | Offer ID, issuer, access type, client, supported capability list, restrictions, evidence | A subscription and an API key from the same issuer can have different scopes. |

Use the dashboard's **Data sources** panel for the six example inputs. They model ChatGPT workspace analytics, Codex CLI events, Copilot CLI metrics, Claude Code analytics and skill telemetry, Pi assistant usage and OpenCode usage exports. The example imports no employee accounts.

## 4. Compute once, distribute many times

The reference implementation uses an Astro static build and plain JavaScript for interaction. Other static generators can implement the same contract.

1. Normalize each source in a controlled job. Reconcile time zones, exported periods, service accounts, retries and overlapping pages. Retain a coverage report for each source.
2. Aggregate one team at a time. Store roster size, distinct monthly users, active person-days, users of two or more tools, daily distinct users and tokens, plus user counts, activity and tokens for each tool. Validate membership before adding counts across teams.
3. Derive company and division totals from disjoint teams. Never add distinct users across days or tools. Compute percentages from total counts. Weighting teams equally biases the result.
4. Publish a compact read-only snapshot. This example uses 150 teams over three months, six tools and one separately generated sample team with 18 named profiles. The shared-only variant excludes all profiles. The public example verifies that its named team is identical to the generated fixture.
5. Embed the style, local font, data and script. Escape serialized data, restrict scripts by hash and deny background connections. Limit rendered table rows while exporting the entire filtered result. Treat CSV text as untrusted input.
6. Keep public evidence and safe shared summaries cacheable. Place private overlays behind identity and authorization checks. Version data by snapshot, revalidate cached documents, and isolate personal and manager responses from shared caches.

**Usage calculations.** Adoption equals active people divided by roster size. Per-tool reach in the bar chart uses active people as its denominator. The history table uses roster size. A daily chart counts unique people within each day. Weekdays align by weekday sequence. Percentage point changes compare monthly adoption. Token totals sum disjoint reported input, output and cache fields only. No messages are converted to tokens.

**Sizing.** This prototype enforces a 250,000-byte gzip budget for each large edition. Inspect `gzipBytes` in the [manifest](https://github.com/gvillarroel/ai-tools-observatory/blob/main/release.json). Multiply by 15,000 and divide by one billion for decimal GB per full-company download with gzip. At the budget ceiling this is 3.75 GB before headers, retries or other traffic. Revalidation, popularity, release frequency, regional egress, authentication, cache capacity, build time and review labor determine actual cost. A 15,000-person roster does not measure concurrent traffic.

## 5. Make the cost and coaching examples reproducible

**Monthly estimate.** A separate fictional gateway assigns a rate code per fully metered person, tool and UTC day. The rate card uses these illustrative USD amounts per million tokens for September through November 2026.

| Internal alias | Input | Output | Cache read | Cache write |
| --- | ---: | ---: | ---: | ---: |
| Core v1 | 5.00 | 15.00 | 0.75 | 6.25 |
| Core v2 | 3.00 | 10.00 | 0.30 | 3.75 |
| Lite v2 | 0.75 | 2.50 | 0.08 | 0.95 |

Multiply each of the four disjoint token counters by its own rate, add them and divide by one million. Only complete records with a known rate qualify. Report priced tokens divided by reported tokens and legacy tokens divided by priced tokens. For Alex Morgan in November this gives 5,354,133 priced tokens out of 6,777,630 reported, about 79% coverage. The estimate is USD 8.18 with 23% of the priced volume on the legacy alias. The rates exclude seats, taxes and commitments. A real gateway would supply actual model and price book identifiers. Do not infer them from the tool name.

**Practice exercises.** These use their own per-attempt rates and must never be added to the usage estimate.

The selected activity month determines which practice sets are available. A complete sample contains 20 matching exercises. Each code review must identify a defect and provide a fix accepted without changes. A document summary must be accurate, complete and traceable to its source. Verification measures test execution or checking source material. The example suppresses recommendations below 10 reviewed cases and permits a volunteer comparison only on matched sets with at least 90% acceptance and checks.

| Fictional model | Lifecycle | USD per exercise | Code reviews accepted / 40 | Summaries accepted / 40 |
| --- | --- | ---: | ---: | ---: |
| Core v1 | Legacy | 0.22 | 32 | 34 |
| Core v2 | Current | 0.13 | 38 | 38 |
| Lite v2 | Current | 0.05 | 33 | 38 |

The last two columns come from an independent fixed-prompt exercise. Total practice cost is the sum of attempts times each rate. Cost per accepted result divides **all** practice cost by accepted results, with a blank for zero acceptances. For Alex Morgan in November, code review uses 8, 7 and 5 attempts respectively. These total $2.92 for 14 acceptances, or $0.21 per acceptance rounded. Using Core v2 for all 20 would cost $2.60 at the same volume.

The suggestion chooses the least costly current model matching the best independent score among models used. A cheaper option may have a lower score. Changing the task can change the recommendation. For a real rollout, verify task mix, case difficulty, reviewer agreement, consent, effective rates and statistical uncertainty. Recheck acceptance, retries, safety, latency and cumulative cost in a small pilot. Avoid employee rankings from activity or practice counts.

### Compare models for a fixed workload

[By model](https://gvillarroel.github.io/ai-tools-observatory/#models) uses the preceding 40-case trials and fictional gateway input and output rates. The sample assumes 12,000 input tokens and 1,500 billed output tokens per code review, or 20,000 and 500 per summary. Multiply each by its corresponding rate and divide the total by one million. Multiply by attempts for the batch cost. Divide the per-attempt cost by the observed acceptance fraction to estimate cost per accepted result. An unknown quote or zero acceptances leaves the latter unknown.

At 1,000 summaries the two current models each pass 38 of 40. Core v2 costs $65.00 and Lite v2 costs $16.25. Their expected costs per acceptance round to $0.0684 and $0.0171. For code review only Core v2 meets 90% acceptance. It costs $51.00 for 1,000 attempts. Adding a one-second mean first-token limit leaves no eligible model. The sample timings are 1.9, 1.2 and 0.5 seconds for Core v1, Core v2 and Lite v2. The sample output speeds are 42, 82 and 145 tokens per second. The fictional lab scores are 63, 76 and 69 on a 0–100 scale.

Exclude legacy versions, missing prices and untested or below-target results. Compare unrounded counts. Apply an optional maximum mean time to first token only when the timing is measured. Prefer the lowest cost per accepted result, then higher acceptance, and show exact ties. Neither a general benchmark score nor output speed establishes internal task quality. Avoid adding the batch cost to usage or practice spending. Keep retries, human review, licenses and contract terms in the production business case.

### External evidence and private deployment

The public example links to [Artificial Analysis model comparisons](https://artificialanalysis.ai/leaderboards/models), [coding agents](https://artificialanalysis.ai/agents/coding-agents), [long-context reasoning](https://artificialanalysis.ai/evaluations/artificial-analysis-long-context-reasoning) and methods for [intelligence](https://artificialanalysis.ai/methodology/intelligence-benchmarking) and [performance](https://artificialanalysis.ai/methodology/performance-benchmarking). Open the relevant evidence in a new tab to check comparable versions, reasoning settings and providers. The public file includes no licensed measurements or API client.

A private implementation needs authorized access and a separate distribution path. Check the [commercial plan and organization size](https://artificialanalysis.ai/data-api) and [Data Platform Terms](https://artificialanalysiscdn.com/legal/ProDataPlatformTerms.pdf) against the intended audience and use. Use the [v2 model detail endpoint](https://artificialanalysis.ai/data-api/docs/reference) once per approved model during a controlled refresh. Verify UUID, slug, tier, index version and composition. Project only the permitted figures. Retain nulls, use Performance v3, record measurement and retrieval dates, expire old results and never send personal telemetry. Do not scrape the site or ship API keys. A 24-hour cache can serve an unchanged model list without per-visitor calls.

Keep the operator configuration, license, raw responses and private report out of public storage and CI artifacts. Gate access to the complete HTML before returning it. A missing download button cannot prevent copying. Keep licensed values out of CSV, the public catalog and third-party dashboards. Use simulated fixtures to test error responses, missing values, expiry, incomplete refreshes and release isolation.

## 6. Maintain the catalog and identify gaps

For the proposed implementation, follow the [data service handoff](IMPLEMENTATION.md). It includes [the exact comparison and audit exports](docs/views.md) and [the authorized pilot checklist](docs/validation.md#authorized-pilot). The existing allowlist convention below applies to the fictional example only. In a real workspace, an omitted setting needs an explicit reason and never establishes a denial by itself.

Run the research worker independently of visitors. The reference implementation uses Pi Durable. Seed official URLs and stable identifiers, enforce host and redirect policies, respect crawl restrictions, fingerprint relevant documents and retain a private checkpoint. Reuse unchanged extractions and provider checks. Retry transient failures within limits. Put unconfirmed features and provider routes into a review queue. Recheck the cited passages when sources change. Record decisions and account for blocked sources. An optional model step needs a separate budget and public documentation only.

The audit flags a documented feature enabled in one reference tool but explicitly disabled or awaiting sign-in on another compatible target. Missing records, unresolved product evidence and unsupported features remain separate. Inspect **All settings** and **No record** for incomplete coverage. The demo uses an explicit feature allowlist and connector inventories. In a live deployment compare the observed state against approved policy and documented exceptions before changing it.

The tool comparison counts supported and conditional needs once, then favors fewer conditions. A provider's score uses its strongest individual client. **Suggest a tool set** separately tests one or two distinct tools with documented credentials. It favors coverage, then fewer tools, fewer conditions and fewer distinct credentials. It respects provider filters in provider mode and the optional company ranking filter. It does not estimate license prices. Verify the actual account and plan.

## 7. Release checklist

- Reconcile roster size, adoption, multi-tool users and absence of duplicate memberships. Spot-check drill-downs for the same month.
- Test missing sources, null tokens, unknown support, stale evidence, consent withdrawal, incomplete samples, disabled settings and sign-in requirements.
- Confirm exported scope matches the screen, including full filtered results beyond pagination. Check a narrow screen, zoom, keyboard navigation and screen-reader labels.
- Examine the entire HTML and metadata before publishing. Reject private rosters, prompts, sensitive inventories, analytics identifiers, credentials and research logs. A digest alone cannot establish that the contents are appropriate.
- Check the model selection at the 90% target with and without a one-second limit. Test a missing price and an untested model in the authorized build. Preserve the previous valid release after a failed refresh.
- Verify that only the HTML loads during normal use. Measure cold requests, repeat visits, cache misses and peak concurrency independently. Retest the final hosted bytes after publication.
- Assign owners for sources, evidence disputes, access exceptions, incident response, retention and rollback. Conduct task-based acceptance sessions with representatives of all five audiences.
