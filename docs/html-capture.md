# Reading saved HTML and screenshots without routine OCR

[Implementation handoff](../IMPLEMENTATION.md) · [Provider adapters](collection.md) · [Reproducible probe](probes.md#save-a-control-and-replay-it-offline)

**Capture once, parse offline.** When a permitted API or export already answers the question, use it. For a browser-only control, capture the smallest approved HTML fragment and the live control values in the same browser session. Pair them with a clipped screenshot where visual evidence is permitted and useful. Read the structured data first. Leave OCR off unless the relevant text exists only in pixels.

The screenshot lets a reviewer check what the operator saw. The HTML preserves structure and context for later parsing. A small JSON file preserves the current state that copying the HTML can lose. All three describe the same observation. They do not constitute three independent confirmations.

## Choosing the evidence path

| What the agent can actually read | Preferred capture | Decision |
| --- | --- | --- |
| Documented read endpoint or approved export | Permitted fields, response version and scope | Use the adapter's typed value. No browser or OCR needed. |
| Source HTML contains the documentation, table or an approved embedded dataset | Selected sections, headings, table relationships and provenance | Parse offline without JavaScript. No screenshot needed for routine public refreshes. |
| A page renders a setting as text or ARIA after loading | Scoped rendered fragment and current attributes, optional PNG | Resolve an exact scoped state. A button labeled Enable describes an action. |
| Native checkbox, radio or select | Current properties in JSON plus a normalized HTML copy, optional PNG | Read live state. Preserve mixed, disabled-for-editing and inherited independently. |
| Frame, open shadow tree or virtualized list | Explicitly authorized child context or mounted page, with parent and coverage IDs | Collect each approved part separately. Unmounted or inaccessible items remain unresolved. |
| Only a screenshot exists | Locate a known row and value region in the redacted image | Use local OCR for text candidates only. Require confirmation. |
| Only an icon, color, ambiguous text or a conflicting source exists | Restricted diagnostic and reason | Abstain. Ask the adapter owner for a supported read or human confirmation. |

A saved file is still useful if collection has finished. If it contains a label and an explicit current state, recover those directly and cite the saved fragment. If it contains only a form default, record insufficient evidence. A later parser cannot reconstruct properties that were never saved.

## What to preserve

Three representations are easy to confuse.

- **Source HTML** is the response before scripts run. A single-page application might supply little beyond a loading shell.
- **Rendered HTML** is serialized markup such as the approved element's `outerHTML`. It includes newly inserted text and changed attributes. [Checked](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/checked) and [selected](https://developer.mozilla.org/en-US/docs/Web/API/HTMLOptionElement/selected) attributes can still hold defaults. [Indeterminate](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/indeterminate) is a separate property. [Ordinary outerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/outerHTML) omits shadow roots.
- **Normalized evidence HTML** is a safe, labeled reconstruction for offline parsing. Preserve only reviewed labels, row and column relationships, roles, option names and non-sensitive values. Apply live checked and selected states to a detached copy or serialize an allowlisted representation from scratch. Include an explicit mixed flag. Never change the live document to make it easier to scrape. Mark reconstructed HTML as derived.

For example, the captured markup may contain `<input type="checkbox" checked>` while the property is false. Save the default and the live value separately if both are needed. The form is off when the authoritative property is false and the item is not mixed. The presence of a lock affects who can edit it.

## Browser operation

1. **Resolve a named operation.** The Pi job supplies an authorized binding and operation ID. A trusted broker resolves permitted URLs, frame origins, expected row IDs, locators, locale, allowed fields and maximum pages. Bind the capture to the current account, role and offer. Deny arbitrary script, selector, URL, output path or shell arguments supplied by a model or webpage.
2. **Wait for evidence.** Verify identity, the expected control container, a positive readiness signal, stable row keys and completion of loading. Require an explicit no-results state for an empty list. Use a bounded timeout and fail closed. A fixed sleep, network silence or an absent loading message alone cannot prove readiness.
3. **Read a first structured snapshot.** Use [Playwright locators](https://playwright.dev/python/docs/locators) in the approved region. Match the label to a unique control in the same row or fieldset. Read `is_checked()`, `:indeterminate`, the selected options, explicit `aria-checked` or `aria-pressed` and the separate edit lock as appropriate. Use a reviewed dictionary per native control. A multi-select needs every selected value. Preserve the reason for abstaining. Never click to learn the current state.
4. **Collect the matched evidence.** In the same page and frame, extract only allowed HTML and capture the bounded region if permitted. Use [frame locators](https://playwright.dev/python/docs/frames) for approved child documents. Inspect an open shadow root through locators. Never bypass a closed or unauthorized boundary. Exclude hidden templates, unrelated controls and off-screen duplicates. Track mounted keys, cursor and expected total across pages.
5. **Read again.** Recheck the same binding, route, revision, current values, labels, visible keys and pagination position. If they changed, discard the attempted pair and retry within limits. Exhaustion yields `unknown / incomplete`. Two matching reads reduce races but cannot prove an atomic server snapshot. Prefer a provider-supplied revision when possible.
6. **Seal and replay.** Verify redaction, write immutable artifacts and a manifest to private storage, then queue a parse job using the manifest digest. Close the browser. On replay verify every byte count, digest, scope and version first. Reject missing or modified artifacts. Rebuild the observation from stored evidence without network, browser, OCR or model calls whenever it is sufficient.

### Playwright MCP and the broker have different jobs

The tested [Playwright MCP](https://github.com/microsoft/playwright-mcp) 0.0.88 exposes an accessibility-oriented `browser_snapshot`. Its tool list had no dedicated HTML export operation. On the fixture, `--snapshot-mode none` suppressed the automatic navigation snapshot. An explicit `browser_wait_for` with `textGone` followed by `browser_snapshot` targeting the ready container prevented an early read. A scoped target excluded a fake account marker that appeared in the full snapshot. Still filter metadata such as titles and URLs before retaining it.

For paired HTML, state and PNG, run a narrow MCP operation backed by a trusted Playwright library adapter. The adapter owns **one browser session** throughout the operation. It can use a fixed, reviewed DOM extractor internally. Do not expose unrestricted evaluation to Pi. Do not open a second browser and assume it is looking at the same revision. The lab tested both stock MCP and a separate single-operation MCP broker. Only the latter produced the complete bundle. Their synthetic panel PNGs were byte-identical in this run.

### Private bundle contract

Use one capture ID for the set. Store each page separately and link pages through the attempt. The manifest must record `v, captureId, attemptId, bindingId, controlPlanId, operationId, pageKey, observedAt, revisionBefore, revisionAfter, locale, browserVersion, extractorVersion, redactionVersion, coverage, artifacts[]`. Each artifact has `kind, restrictedRef, mediaType, bytes, sha256, derivedFrom, deleteAfter`. Record omitted artifacts and the reason separately. The trusted host stores the manifest digest outside it.

| Artifact | Role | Retention |
| --- | --- | --- |
| `control.html` | Approved rows and context, serialized as inert markup. Declare whether this is a sanitized fragment or a normalized reconstruction. | Keep only for the authorized replay period. |
| `state.json` | Control identity and kind, current value, mixed and editing state, visibility, scope and reason codes. | Minimize to the fields needed for the observation. |
| `panel.png` | Optional reviewer evidence clipped to the approved region. Record scale, dimensions and crop reference. | Use the shortest approved retention. Never send it to an external OCR service by default. |
| `accessibility.json` | Optional selected roles, names and explicit states extracted from the snapshot. | Remove transient references, full URLs, hidden identifiers and unrelated text. |

Keep authentication state, response headers, hidden inputs, event handlers, scripts, comments, account identifiers, unapproved free text and unrelated settings out of retained HTML. Prefer an allowlist serializer. Treat all stored markup as untrusted input. Parse offline without executing scripts or fetching links. Do not reopen a private dump as a live webpage. A public documentation parser may read an explicitly authorized JSON data block by exact ID and MIME type. This exception does not authorize collecting a private application's entire bootstrap state.

The collector can persist a `dom` observation with one evidence ID referencing the bundle. A revised parser creates a new extraction linked to the same original capture. It cannot move `observedAt` forward or extend access after expiry. Key parser jobs by partition, capture digest, extractor version and rule version. Reuse verified inputs for exact retries. Keep the binary evidence digest separate from the semantic fingerprint over stable IDs, current state, conditions and scope. Ignore purely cosmetic differences for change detection only after proving they cannot affect meaning.

## Tool comparison and results

**30 December 2026 · Windows · Chromium 160.0.8195.19 · no tenant access.** These measurements compare strategies on a synthetic control panel, the shipped public dashboard and a small public documentation sample. An “answer” means a scoped observation or an OCR candidate where explicitly indicated. No tool was asked to change a real setting.

### Dashboard and documents

Four parsers recovered the **same 471,585 UTF-8 bytes** of embedded JSON from the trusted `#snapshot` data block in the original HTML without executing the dashboard. SHA-256 was `59ec9569bc206d0b1db4320f1c861165d6cf4fb56ba78f2a4e09f9e86c99ec78`. Each returned 6 tools, 321 feature records, 9 offers and 36 pending reviews. The [full taxonomy](views.md#import-the-frozen-example) still requires the separate category definitions.

| Parser tested | Dashboard median | Rendered fixture median | When to choose it |
| --- | ---: | ---: | --- |
| [Cheerio 1.2.0](https://cheerio.js.org/docs/advanced/configuring-cheerio/) on Node 24.18.0 | 25.680 ms | 0.616 ms | Default for a Node-only Pi host. Use a local string with `load` and CSS selectors. |
| [lxml.html 6.1.1](https://lxml.de/lxmlhtml.html) | 13.115 ms | 0.252 ms | Default for Python adapters needing XPath, table joins and diagnostics. |
| [selectolax 1.0.2](https://selectolax.readthedocs.io/en/latest/) with Lexbor | 7.998 ms | 0.165 ms | Fastest here. Consider it for high-volume CSS-based parsing. |
| [Beautiful Soup 4.15.0](https://beautiful-soup-4.readthedocs.io/en/latest/) with html5lib 1.1 | 73.605 ms | 3.277 ms | Useful as an independent parser for regression and malformed-markup investigation. |

Each row measures one warm-up and the median of 20 in-memory dashboard parses with JSON decoding and checks, or 50 panel parses with extraction. Python was 3.14.7. The measurements exclude navigation, file I/O, OCR and startup. Differences in implementation and runtime matter. These timings guide local choices and are not general performance guarantees.

The three Python readers also found all nine field or phrase checks across the [GitHub](https://docs.github.com/en/rest/copilot/copilot-user-management), [Claude Code](https://code.claude.com/docs/en/mcp) and [Google Cloud](https://docs.cloud.google.com/service-usage/docs/reference/rest/v1/services/get) documents listed in [public source validation](validation.md#public-sources-and-adapter-fixtures). Each received the same response per URL after the crawl guard. Presence of a phrase does not establish an approved claim.

### Save a rendered table and verify it offline

The lab took **24 HTML and PNG pairs** from the existing local dashboard using Playwright, with HTTP blocked. After closing the browser, lxml read the saved table fragments. Separate CSV downloads supplied the reference values. No OCR ran.

| Saved table | Result |
| --- | --- |
| Compare, company off | All 414 requirement/tool/product triples matched the export. |
| Compare, company on | All 414 product assessments and 319 visible workspace badges matched. The other 95 badges were absent. The CSV distinguishes 89 unknown and 6 not applicable. The missing badge alone does not determine which. |
| Connections, company on | All 78 product and company states matched. |
| Access audit, All settings | The first page held only 20 entries. Capturing 21 pages yielded 414 unique rows. Setting, category, target, company setting, product support and follow-up matched **2,484 of 2,484** CSV values in order. |

The test extracted the visible table element's `outerHTML` before and after the paired screenshot. The default screenshot operation left empty `style=""` attributes on 69 inputs. Using `caret="initial"` on this fixture avoided the change. Redaction always takes priority over byte equality. A display-only digest change must not create a policy event.

### Synthetic panel

The expected set contained 17 determinate controls and nine cases where the structured reader had to abstain. A wrong assertion includes any definite answer on a case that required abstention. “Missed” counts only known states for which the method declined to answer. The first two rows deliberately test a naive parser treating form attributes as current state. They are baselines to reject.

| Evidence available | Correct determinate | Wrong assertions | Missed | Correct abstentions |
| --- | ---: | ---: | ---: | ---: |
| Initial HTML response | 9 | 5 | 4 | 8 |
| Rendered `page.content()` with ordinary markup rules | 11 | 4 | 3 | 8 |
| Stock Playwright MCP snapshot after readiness, explicit states only | 14 | 0 | 3 | 9 |
| Live properties, scoped frame and visible rows | 17 | 0 | 0 | 9 |
| Saved normalized HTML read offline by each of the four parsers | 17 | 0 | 0 | 9 |

Recreate the 26-row experiment with the following cases. Give every row a unique label and stable ID. Evaluate the same value vocabulary and abstention rules in every reader.

- **Nine stable outcomes.** Text Enabled, Disabled, Sign-in required and Spanish Habilitado. One true locked switch and one false switch. Two native checkboxes, one on and one off. One list explicitly selected to Enabled.
- **Eight dynamic outcomes.** Flip a checked box off and an unchecked box on using only current properties. Change a select from Enabled to Disabled via `selectedIndex`. Change Loading to Enabled after 75 ms and set a readiness marker. Change `aria-checked` from false to true. Add Disabled in an open shadow root. Put Enabled inside an approved same-origin fixture frame. Place a CSS-hidden Enabled beside a visible Disabled.
- **Nine abstentions.** Mixed ARIA state, action button, inherited setting, hidden row, two conflicting statuses, a checked but indeterminate native input, unmounted row, canvas text and an icon. Only the canvas text warrants a separate OCR candidate.

The wrong rendered answers came from the two flipped checkboxes, select and indeterminate input. The simple top-level markup reader missed the shadow content, frame and CSS visibility distinction. Stock MCP omitted affirmative checked markers for three off controls. The conservative parser declined to treat a missing marker as proof of false. Before waiting, one scoped snapshot still contained Loading. Waiting for its disappearance and verifying the ready container fixed that case.

The broker used the Python MCP SDK 1.26.0 over stdio with Playwright 1.61.0. It returned a 1,461-byte normalized fragment, 1,294-byte state file and 55,703-byte PNG. A wrong binding, revision change, live-state change without revision change and unknown operation all produced no bundle. Altering any one of the three artifacts failed hash verification. The fixture used allowlisted fields and synthetic markers. Repeat redaction and completeness checks in each authorized tenant.

### Pixel-only fallback

For each of two resolutions, both engines read the **same 30 PNGs** from a 420 × 60 CSS pixel canvas. Use bold 28 px Arial on light and dark backgrounds and regular 14 px Arial on white. Render each of ten values in all three styles. The dictionary accepts Enabled, Disabled and Sign-in required. It must withhold Enable, Disable, Not enabled, Enabled Disabled, Pending review, a blank and Blocked. The second run rendered the original canvas in a browser context with device scale factor 2 and captured at device resolution.

| Local engine | Capture scale | Exact transcriptions including blanks | Correct explicit candidates | False declarations on 21 ambiguous inputs |
| --- | --- | ---: | ---: | ---: |
| [Tesseract.js 7.0.0](https://github.com/naptha/tesseract.js/blob/master/docs/api.md), English, single line | 1× | 27/30 | 9/9 | 0 |
| [Windows.Media.Ocr](https://learn.microsoft.com/en-us/uwp/api/windows.media.ocr.ocrengine), en-US | 1× | 26/30 | 7/9 | 0 |
| Tesseract.js | 2× | 27/30 | 9/9 | 0 |
| Windows.Media.Ocr | 2× | 30/30 | 9/9 | 0 |

Tesseract invented characters in the blank crops but failed the dictionary and minimum word score of 85. Windows missed two explicit small-text values at 1×. Both engines were judged on exact accepted strings, with the additional TSV guard for Tesseract. These results support Tesseract.js for a portable Node fallback and Windows OCR at 2× on an approved Windows host. They do not establish a universal winner or a safe threshold for unattended permissions. Use neither for ordinary HTML fields.
