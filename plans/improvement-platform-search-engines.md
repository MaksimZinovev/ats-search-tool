# Choose search engines for Ashby, Workday and BambooHR

**Status** — Proposed. This plan covers search and display changes in ATS Search Tool.

## Why this matters

Someone searching for **QA Automation Engineer** with **remote** as the location missed an open role. The tool asked Brave to search Ashby, a website where employers publish jobs. Brave returned 40 pages, including IdeaSoft’s general careers page. Google and Bing each found the [specific IdeaSoft posting](https://jobs.ashbyhq.com/ideasoft/c8412ade-9722-4da1-bf7e-cc784d363849).

Today the tool only tries another provider for a platform when Brave returns zero pages. A busy results section can still be missing good matches. Let the user choose which engines to run for each platform and show what each contributed.

## What the user sees

Under **Platforms** in the left panel, keep the existing Brave row for every platform. Add Google and Bing directly below **Ashby, Workday (wd1), Workday (wd3) and BambooHR** only. Each checkbox works independently. In this example the user adds Google and Bing for Ashby. Lever keeps its single row.

```text
☑ Ashby           Brave     jobs.ashbyhq.com
  ☑ Ashby:Google            jobs.ashbyhq.com
  ☑ Ashby:Bing              jobs.ashbyhq.com
☑ Lever           Brave     jobs.lever.co
```

Search runs four searches across two platforms. Results have one expandable section per platform. If Google and Bing return the same posting, it appears once with both labels. A link to the employer’s careers page stays a separate result.

```text
▾ Ashby
  Fetching posting pages… Checking location and whether jobs are open.

  QA Automation Engineer (Backend) @ Ideasoft     [Google] [Bing]
  Ideasoft Jobs                                  [Brave]
```

Show a small rotating ring beside **Fetching posting pages…** in the section header. Keep it visible while the check runs, even when the section is collapsed. Use stronger text and a tinted background. When the device requests reduced motion, show a stationary ring with the same text. Remove the ring when the work finishes, fails or is cancelled.

Try the interactive examples in Sideshow. The counts and loading states are illustrative. [Platform checkboxes](http://localhost:8228/p/6SQCR5MkoE0) · [Results and progress](http://localhost:8228/p/KFbCz_cZVLo)

## When Google gets a second attempt

The tool sends this search to Google through Bright Data, the service that retrieves Google and Bing results.

```text
site:jobs.ashbyhq.com "QA Automation Engineer" remote
```

The first part limits results to Ashby. The quotes keep the three words together in that order. The word remote stays in the search even if the tool changes Google's regional settings.

In one test with Australia and English selected, Bright Data reported that Google used the following wording.

```text
jobs.ashbyhq.com QA Automation Engineer remote
```

The website restriction and quotation marks had disappeared from the reported query. The tool should keep valid Ashby results and send the original search once more, omitting the country and language settings (`gl=au` and `hl=en`). In our test, that second search found IdeaSoft at position 9. The browser showed it at position 4. These positions can change. The reported difference tells us when to retry. It does not prove why the results differed.

1. Compare the original search with Bright Data’s `general.detected_query`. Ignore differences in spacing and letter case. Retry if the requested site restriction, a quoted phrase, an OR operator or a requested location is missing or changed.
2. Skip the retry when the wording matches, when there is no reported query to compare, or when an unchanged search simply returns zero results. A timeout alone does not trigger this retry.
3. Combine valid links from both attempts under one Google label. If the second attempt fails or still reports changed terms, show a brief warning and keep valid results. Stop after two Google requests per platform query.

## Delivery plan

### 1. Save engine choices per platform

- Use the built-in platform IDs `ashby`, `workday`, `workday3` and `bamboohr` to decide where to add rows. In `index.html`, derive each pair of extra rows from the platform's name and domain. Editing or removing a platform updates its whole group. Keep the two Workday domains independent. Ignore saved Google or Bing choices for all other platforms, including custom entries.
- Start with Brave checked on visible platforms. When loading older browser settings, leave every checkbox clear for hidden platforms. Remember changes in this browser. Restore defaults returns to the built-in, Brave-only setup.
- Treat a platform as active if it has at least one checked, available engine. Count platforms once. Explain disabled options beside the controls. Expose availability through `/api/config` in `server.mjs`. Brave needs `BRAVE_API_KEY`. Google and Bing share `BRIGHTDATA_SERP_API_KEY`. Keep keys on the server.
- If no platform is active, explain how to enable one. Keep the separate **Other job boards** search available. Clarify in the interface that those boards have their own provider settings.

### 2. Run the selected searches

- Capture keywords, location, OR mode, domains and checked engines when Search starts. History uses the current checkboxes. Checkbox changes apply to the next search. A row refresh repeats the displayed search for that platform and bypasses saved results.
- In `server.mjs` and `lib.mjs`, allow Google and Bing for the four eligible entries only. Keep Brave as the default for existing callers. Reject unsupported platform and engine combinations before contacting a provider. Run checked engines independently, even if the first returns results. For these four entries, skip the automatic fallback that can call unchecked engines. Keep the existing search behavior for other platforms.
- Keep Brave’s limit of three pages of up to 20 results each. Request one Google page and one Bing page through Bright Data. Allow the single Google retry described above. Use the correct response format for each engine. Keep the existing provider order for **Other job boards** separate from platform searches.
- Show available results as engines finish. Limit each engine request to a finite timeout. If one fails, name it in the header and retain successful results. Distinguish all engines failing from a successful search with zero matches.
- Keep the 24-hour browser cache. Save successful searches by engine, full query and search settings. Ignore older entries without source information. Reuse Brave when Google is newly selected, and fetch Google separately. Never save a failure as an empty success. Ignore late replies from older searches and refreshes.

### 3. Merge links and display sources

- Resolve search redirects before comparing links. Accept only valid web links on the requested domain or its subdomains. Skip unresolved redirects and unrelated hosts, and indicate incomplete results. Preserve job identifiers in paths and query parameters. Remove known tracking parameters. For Ashby, treat the posting and its `/application` link as the same job and prefer the posting URL.
- Merge by posting identity within each platform. Never merge on title alone. Keep all contributing engine labels in Brave, Google, Bing order. Preserve a single reviewed checkbox. Count each distinct page once and each qualifying job once using the existing score threshold of 3 out of 4. Label counts as partial when an engine failed or more pages were available.
- Score each unique result once. If scoring is unavailable, display the links and engine labels with scores marked unavailable. Keep the existing check of up to ten posting pages on expansion. Checking a returned page never adds links found on that page.
- In each results header, show the current work, such as **Searching Bing…**, **Retrying Google without regional settings…** or **Fetching posting pages…**. Clear completed work, keep any failure message visible, and remove the old progress text below the table. Apply the same placement to **Other job boards** while it checks postings.
- Update the app hints, manual search links and README to describe selected engines, additional paid requests and limits. For **Open all in tabs**, show the tab count before opening one search per active platform and engine.

## Acceptance checks

Use saved example responses for repeatable tests. A live search can confirm that the providers respond, but rankings and available jobs change over time.

| Test | Action | Expected result |
|---|---|---|
| Eligible platforms | Open Platforms with all built-ins and one custom entry. | Exactly eight extra rows appear, two each under Ashby, Workday wd1, Workday wd3 and BambooHR. Lever and the custom entry each have one row. |
| First visit and upgrade | Load a new profile, then older settings with Lever hidden. | Only Brave starts checked for visible platforms. Lever stays unchecked in the older profile. |
| Independent choices | Select only Ashby:Google, Workday wd1:Bing and BambooHR:Google. Reload and search. | Three platform searches run. Workday wd3 stays off. No Brave request runs for these platforms. |
| No matches | Have Google alone return zero results with the original query intact. | Show zero pages. No retry or hidden fallback runs. |
| Missing credentials | Configure Bright Data alone, then Brave alone. | Google and Bing work without Brave. With Brave alone, both extra rows explain why they are disabled. |
| IdeaSoft | Return the careers page from Brave and the exact posting from both Google and Bing. Give only the posting a job score of 3 or higher. | One Ashby section shows two pages and one job. The job has two labels and one review checkbox. The careers page has a Brave label. |
| Google changes the query | Return the two example wordings above, then return the job on retry. | The second request keeps the original quoted title, domain and remote term and omits both regional settings. Earlier valid links survive. |
| Retry limits | Drop a quoted alternative in OR mode twice. Repeat with missing query information, then with a change only in capitalization. | Two Google calls in the first case with a warning, one in each remaining case. |
| Link identity | Supply an Ashby job, its application link, a tracked copy, a second job with the same title and an unrelated host containing the Ashby name. | Two distinct jobs remain. The unrelated link is excluded. |
| Slow or failed engine | Delay Bing while Brave succeeds, then fail Bing. Repeat with all engines failing. | Brave results remain usable. The header names Bing. Total failure shows an error instead of zero jobs. |
| Progress | Expand a long list, collapse it during verification and reopen it. | A ring rotates beside “Fetching posting pages…” in the header throughout the check. Verification runs once. No duplicate message appears below the table. |
| Motion and completion | Enable reduced motion. Repeat the check with success, failure and cancellation. | The ring stays still during the check. Each outcome removes the ring and loading text. A failure leaves a readable warning. |
| Cache and refresh | Search Brave, add Google, then uncheck Brave and search again within 24 hours. Refresh the Google-only result. | Only newly needed searches run. Brave-only links and labels disappear. Refresh calls Google again. |
| Overlapping searches | Start a different search while an old posting check is pending. | Old replies cannot replace the new links, labels, scores or progress. |
| Scoring outage | Return valid links while the scoring service fails. | Links and labels remain visible. Job counts and scores show unavailable. |

## Scope decisions

The extra checkboxes control searches under **Platforms**. The separate **Other job boards** section keeps its own search behavior. Employer careers pages can appear as ordinary search results. Automatic discovery of jobs from those pages, careers-page checkboxes and related configuration are deferred.
