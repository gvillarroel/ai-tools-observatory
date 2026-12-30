# AI Tools Observatory

**Start with the [implementation handoff](IMPLEMENTATION.md)** to build the data service behind the comparison and access tables. It describes how Pi Durable agents would maintain a versioned JSON catalog, collect read-only evidence in an authorized environment, map comparable capabilities and generate flat views. The [proofs of concept](docs/validation.md) distinguish tested behavior from checks that require a real tenant.

Use the [Pi Durable strategy guide](docs/strategies.md) to choose how agents divide work, what they can reuse, what needs independent review and how to recover a failed run. The [offline experiments](docs/strategy-lab.md) replay the example's 36 pending assessments without credentials.

For browser-only settings, [save the HTML, live control values and a scoped screenshot](docs/html-capture.md). The comparison covers four HTML parsers and two local OCR engines. It explains which fields can be recovered offline and which require a fresh observation.

This repository contains the design and a frozen example. No collectors run here. Keep tenant records and agent state out of this public site.

## Dashboard reference

[Open the English dashboard](https://gvillarroel.github.io/ai-tools-observatory/) · [Compare models](https://gvillarroel.github.io/ai-tools-observatory/#models) · [Replication guide](REPLICATION.md) · [Release measurements](https://github.com/gvillarroel/ai-tools-observatory/blob/main/release.json)

Explore how an organization of 15,000 people might use six AI tools. The example covers September, October and November 2026. It includes 150 teams across three divisions. The 18 people in Platform Engineering are part of those totals.

**All people, activity, workspace settings, exercises, model aliases and prices are fictional.** Product capabilities and provider access use a separate catalog of official documentation. Open any status to check its scope. Some evidence is unresolved or awaiting review.

## Five ways to try it

| Your question | Where to start | What to look for |
| --- | --- | --- |
| Is adoption growing across the company? | **Company** → **Monthly adoption** | Compare the three months, filter a division and export history. Select a team to see aggregate activity. |
| Where could my team use help? | **My team** → **Team coaching** | Change the practice task. Compare active days, accepted exercises and checks. Open Alex Morgan for a detailed example. Switch to October to see members without observed activity. |
| How can I improve? | **My usage** → **Quality & cost** | Expand **Model spend estimate** for metered usage, then compare your checks with a volunteer on the same exercises. Try Lite v2 for code review and for summaries. Inspect the difference in test results before considering a cheaper model. |
| Did we miss a setting? | **Access audit** → **Review differences** | Choose a reference tool and target. Open a setting for product evidence and simulated policy. **Enabled connections** lists and exports the recorded connections. |
| Which tools and providers fit my work? | **Compare** → **Add a use case** | Pick a workflow, adjust the selected features and choose **Suggest a tool set**. Switch to **By provider** to evaluate a subscription, API key or cloud account. **Connections** compares individual apps. |

### Which model is worth trying?

Open [Compare → By model](https://gvillarroel.github.io/ai-tools-observatory/#models) or choose **Compare models and benchmarks** from **My usage** or **My team**. Start with 1,000 attempts, 90% acceptance and any first-token time.

- For **Code review**, Lite v2 passes 33 of 40 cases. Core v2 passes 38. Set the mean **First token** limit to one second and see why no option qualifies.
- Return to **Any** and choose **Document summary**. Both current models pass 38 of 40 cases. Lite v2 costs $48.75 less for the sample batch.
- Select **Artificial Analysis** to find real [model comparisons](https://artificialanalysis.ai/leaderboards/models), task-specific research and evaluation methods. The dashboard never imports those scores into the public example. The illustrated prices, lab scores and timings are simulated.

The model view has no CSV. Expand **Rates, test conditions and limits** for the calculation and assumptions. Compare these scenarios separately from a person's activity and practice costs.

### Reading the numbers

- **Monthly adoption** divides distinct active users by everyone in the selected roster. **Tool adoption** shows the share of active people using each tool. Multi-tool users can appear in several bars.
- Sources use different activity units. Only reported tokens count. A missing feed can look like inactivity. **Data sources** explains the coverage of each tool.
- **Model spend estimate** applies example rates to tool days with complete counters. Inspect the share priced and the share still using a legacy alias. Unpriced activity has unknown cost.
- **Quality & cost** is a separate practice exercise. Acceptance measures the task rubric. Costs apply to the reviewed attempts only. The independent model test uses a different set of 40 cases. Nothing on this page measures job performance, vendor prices or an actual bill.
- **Access audit** lists configuration differences for review. A different policy can be intentional. The page cannot change settings. **Company access** starts off in the comparison grids. Turn it on to add sample policy context.

## Using the file

This repository hosts a ready-to-run release. Save `index.html` and open it in a modern browser with JavaScript enabled, or serve this directory on a static host. The dashboard bundles the data, UI, icons and Open Sans font. Filtering and downloads run locally. An evidence link opens an external site only when you choose it.

On HTTP or HTTPS the dashboard can remember your sample profile, selections and searches for 30 days in a first-party cookie. The host can receive that cookie on subsequent visits. Avoid entering sensitive information. **Reset profile and filters** clears it. Local files and browsers with cookies blocked keep preferences in memory.

Everyone who can download this file can inspect the entire sample, including all 18 example profiles. Keep real personnel data, private settings, credentials and usage history out of public static files.

[Open Sans license](https://github.com/gvillarroel/ai-tools-observatory/blob/main/OFL.txt) · [How to reproduce and adapt the design](REPLICATION.md)
