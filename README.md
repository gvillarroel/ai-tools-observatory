# AI Tools Observatory

[Open the English dashboard](https://gvillarroel.github.io/ai-tools-observatory/) · [Replication guide](REPLICATION.md) · [Release measurements](https://github.com/gvillarroel/ai-tools-observatory/blob/main/release.json)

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
