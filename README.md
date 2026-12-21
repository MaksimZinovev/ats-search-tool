# ATS Search Tool

Search 29 job platforms from one page. Choose Brave, Google or Bing for
Ashby, Workday (wd1), Workday (wd3) and BambooHR. The other platforms have
one Brave checkbox each. TypeSafe can score the matches.

The app runs locally. It sends search terms to configured search providers
and, when grading is enabled, terms and result text to TypeSafe. Posting
checks contact job sites and can use Ollama for board copies. API keys stay
on the server. Your history and reviewed links stay in this browser.

![alt text](assets/screenshot.jpg)

![alt text](assets/screenshot_expanded.jpg)  

## Who is it for and use cases

Anyone job-hunting in Australia who suspects the good roles are not on Seek.
Built around one question: what is on the employer's own board right now?

- **Morning scan** — one search can cover 29 platforms. Counts appear as results arrive.
- **Hidden market** — government, university and niche boards that never sync to big platforms.
- **Freshness check** — expanding a row re-reads the actual posting pages: location, still-open, gone-flagged.
- **Niche roles** — boolean OR mode catches jobs big boards mislocate or never list.

## What

A one-page explorer for **direct-employer postings** — the obscure jobs that
Seek, LinkedIn and Indeed don't surface. Roles often live only on a company's
Applicant Tracking System (ATS): Greenhouse, Lever, Workday, government boards.
Each selected engine searches the platform's domain. Expand a platform to see
its links and the engine labels beside each result.

### Choose engines under Platforms

Brave starts checked. Each checkbox works independently, including the two
Workday domains. The app counts a platform once if at least one checked engine
is available. Hidden platforms from older settings start with every box clear.
Restore defaults removes custom entries and resets the built-ins to Brave only.

For example, select Ashby, Ashby:Google and Ashby:Bing. Search for
**QA Automation Engineer** with **remote** as the location. Each engine gets
`site:jobs.ashbyhq.com "QA Automation Engineer" remote`. A posting that several
engines find appears once with all their labels and one review checkbox.
The Ashby application link counts as the same posting. An employer's general
careers page remains separate.

- Brave asks for up to three pages of 20 results per platform.
- Google and Bing each use one paid Bright Data request per selected platform.
  Google can use a second paid request if the reported search changes the
  domain restriction, quoted terms, OR operator or location. The retry keeps
  the original query and drops the country and language settings. Missing
  query information, a timeout or zero results alone never trigger it.
- These four platforms run only the selected engines. Google and Bing require
  their original domains. Other platforms can still try the separate board
  providers after an empty Brave result. **Other job boards** uses its own
  settings and can run even with all platform engines unchecked.
- Changes apply to the next search. History uses the current checkboxes.
  **↻** repeats the displayed platform search and bypasses its cache.
  Engine links open the same query in your browser. **Open all in tabs**
  confirms the number of tabs before opening one per displayed platform
  and selected engine.

### The whole flow on one picture

```mermaid
flowchart TD
    U["You search: qa engineer · Sydney"] --> P
    U --> B

    subgraph S1["the platforms — Greenhouse, Lever, Workday and 26 more"]
        P["each selected engine searches one platform:<br/>site:boards.greenhouse.io 'qa engineer' Sydney"] --> A["the AI reads every snippet:<br/>an open QA Engineer role in Sydney?"]
        A --> R["Greenhouse lands as 13 pages · 11 jobs;<br/>lever.co as 40+ · 31 — each match graded 0–4"]
    end

    subgraph S2["other job boards — jobleads.com, jobmesh.io and two more"]
        B["the same search asked through three engines,<br/>in turn: Ollama → Bright Data → Brave"] --> M["the first engine with roles wins:<br/>one role = one row, quoting the copy —<br/>'ASX Group is seeking a Lead QA Engineer…'"]
    end

    R -. "expand Greenhouse: the real posting pages<br/>get re-read and re-graded" .-> C
    M -. "that copy can be days old —<br/>the check asks the employer's real page" .-> C
    C["board copies age — roles that claim<br/>to be open get checked against<br/>the employer's real page"] --> C1{"who managed to read the page?"}
    C1 -->|"1 — a free plain GET"| O
    C1 -->|"2 — Ollama's fetch"| O
    C1 -->|"3 — a local Lightpanda render<br/>(optional one-line install)"| O
    O{"what the page says"} -->|"still open"| O1["Transport for NSW · Hybrid QA Test Engineer<br/>keeps its live score"]
    O -->|"'…this job has recently been<br/>taken offline.'"| O2["that row flags 'no longer open'<br/>and its live score drops to 0"]
    O -->|"a bot wall nobody could read"| O3["– could not confirm;<br/>no stale numbers"]
    R --> CACHE["reuse successful searches<br/>for up to 24 hours"]
    M --> CACHE
```

Each platform row shows:

| Column | Meaning |
| ------ | ------- |
| pages  | Distinct links found. Partial counts mean more results may exist, a link was skipped or a provider failed. |
| jobs   | Distinct results with a job score of at least 3 out of 4. Partial counts cover only returned links. |
| row ↗  | ranked matches, each graded 0 (poor) to 4 (strong) on four axes |

Failures stay visible. Blocked or unreachable postings are labelled with the
reason (HTTP code, timeout, bot check) and expired postings are graded **gone** —
nothing quietly disappears.

## Why

Interesting roles get posted to a company ATS and never make it onto the big
boards, or arrive there weeks later in the wrong location. Re-checking 29
boards by hand every morning is slow. This page makes one search the only
task: type keywords, click Search, expand the rows that scored.

## Quick Start

```sh
# 1. keys
cp .env.example .env    # Add a search key and optionally a TypeSafe key

# 2. run (Node >= 18, zero dependencies)
node server.mjs         # → http://localhost:8787
```

Restart the server after changing keys or updating the app. Reload the page.
With only a Bright Data key, select Google or Bing under Platforms.
If TypeSafe is unavailable, the links and page counts still work. The header
reports unavailable scores and job counts.

## How grading works

The app scores a posting once per platform even when several engines return it.

1. **Snippet pass** (one batched call per platform): every result is graded
   `rel` (keyword relevance) and `job` (is this an individual posting for an
   open role? `job ≥ 3` counts toward `jobs`).
2. **Verify pass** (when you expand a row): up to ten top-ranked
   posting pages are fetched, stripped to text and re-graded for `loc` (location fit)
   and `live` (still live now?). A deterministic gone-check runs first:
   known ATS redirect patterns dead postings emit are recognized before the
   AI is even asked.

- Successful results are cached in this browser for 24 hours per platform,
  engine, full query and search settings. Adding Google reuses cached Brave
  results. Clearing Brave removes links and labels contributed only by Brave.
  Failed requests can run again on the next search.
- A separate AI score for keywords vs location is deliberate: run-to-run
  variance is ±0.3–0.5; scores are a signal, not a verdict.

<details>
<summary><strong>What do you need to be able to use it?</strong></summary>

Copy `.env.example` to `.env`. Choose the services you want to use.

- `BRAVE_API_KEY` enables Brave and the last provider for Other job boards.
- `BRIGHTDATA_SERP_API_KEY` enables Google and Bing on the four supported
  platforms and Google for Other job boards. Set `BRIGHTDATA_SERP_ZONE`
  to your zone name if it differs from `serp_api1`.
- `TYPESAFE_API_KEY` enables scoring and the platform posting checks.
- `OLLAMA_API_KEY` enables the first provider for Other job boards and
  helps check board copies.

The grading engine is **JEV**, a scoring model from TypeSafe. It is not a
traditional LLM. It does not generate text, and it does not chat. You give it
your question and a piece of content; it returns a graded score.

A few real examples of how results get scored (search: `qa engineer, Sydney`):

| Result | What JEV decides | rel · job · loc · live |
| ------ | ---------------- | ---------------------- |
| `boards.greenhouse.io/acme/jobs/4192` "QA Engineer, Core, Sydney" | an individual posting for an open role, strong keyword and location fit | `3.6 · 3.5 · 3.0 · 3.5` |
| `acme.engineering/how-we-test` "How we test in 2025" | a blog post, not a hiring page, so it can rank pages but never counts as a job | `1.2 · 1.4 · – · 2.0` |
| `jobs.lever.co/bravo/2201` "QA Engineer, Melbourne" | right role, wrong city, so rel scores high but loc exposes the mismatch | `3.0 · 3.4 · 1.0 · 3.2` |
| any dead posting (page redirects to the board list) | gone-check fires first: live is forced to 0 and the row is flagged, without asking JEV | `3.5 · 4.0 · ✕ · 0.0` |

Scores 0–4 per axis; 0 (poor) to 4 (strong). `rel`, `job` and the first look at
`loc/live` come from the search snippet; expanding a row re-reads the actual
posting pages for the full grade.

**One scoring call, input and output.** The tool sends your search plus every
new result of one platform in a single request. This example shows two of
the four scoring questions for one Greenhouse result in a search for
`qa engineer, Sydney`.

```json
{
  "state": {
    "keywords": "qa engineer",
    "location": "Sydney",
    "results": [{ "i": 0, "title": "QA Engineer, Core",
      "description": "Build test automation for our retail platform. Sydney, hybrid. Posted this week." }]
  },
  "model": "jev-latest",
  "questions": {
    "job0": {
      "type": "score",
      "instructions": "Is `results[0]` an individual job posting page for a currently open role? Judge by its title and snippet.",
      "criteria": ["Clearly not a job posting: blog post, category or board index…", "Probably not an individual job posting", "Unclear whether this page is an individual job posting", "Probably an individual job posting for a currently open role", "Clearly an individual job posting for a currently open role"]
    },
    "rel0": {
      "type": "score",
      "instructions": "How relevant is `results[0]` to a job seeker searching for `qa engineer`?",
      "criteria": ["Unrelated to the searched role", "Same broad field but a different role", "Partially relevant", "Relevant match", "Strong direct match"]
    }
  }
}
```

The output is only typed scores, no generated text, no reasoning to parse:

```json
{ "answers": { "job0": { "score": 4 }, "rel0": { "score": 3 } } }
```

`job0: 4` says the criteria line "Clearly an individual job posting for a
currently open role" fits. `rel0: 3` is "Relevant match" (a core QA Engineer
rather than, say, a Test Manager). The UI then maps each score to its color
bucket. One call per platform scores every result's every question in
parallel.

</details>

## Structure

```text
ats-search-tool/
├── server.mjs            # zero-dependency HTTP server: APIs, verify pass, page text
├── lib.mjs               # query building, Brave, Google, Bing, the second
│                           search's engine chain, board-row parsing, the reader
│                           chain behind the gone-checks
├── index.html            # the whole UI (single file)
├── .env.example          # keys template
├── DESIGN.md             # design system (Ollama-derived monochrome)
├── PRODUCT.md            # product intent, register, principles
├── .blocks/              # reusable caveman-blocks scripts
└── agents/PROGRESS.md    # work log
```

## Platforms

29 defaults: 18 global ATS (Ashby, Greenhouse, Lever, iCIMS, Workday, BambooHR,
SmartRecruiters, JazzHR, Workable, Gem, Welcome to the Jungle, Teamtailor,
Recruitee, Breezy, Pinpoint, Homerun, …) plus 11 AU boards — state government
jobs boards (QLD/NSW/WA/TAS/NT), university PageUp boards (UniMelb, UNSW, ANU),
LiveHire, Employment Hero and EthicalJobs, each tagged with a region chip.

Some ATS hosts (NSW Jobs, LiveHire, UNSW, UniMelb) refuse scripted fetches;
their verify pass reports the exact failure instead of guessing.

## Other job boards

Some postings are newer than the search engine. A role posted four days ago on
a job board can sit there for a week before any index crawls it, and a plain
fetch of that page is usually refused by the board's bot protection.

With any one of the three search keys in `.env` (`OLLAMA_API_KEY`,
`BRIGHTDATA_SERP_API_KEY` or `BRAVE_API_KEY`), every search also asks four
job boards — jobmesh.io, jobflurry.com, thebigjobsite.com and jobleads.com —
through a second search index. The results land in an "Other job boards"
section below the platform rows:

- The page text comes back with the results, so a posting behind a bot wall is
  readable and its location and posting date can be scored.
- When enabled, TypeSafe also scores each board's results.
- One role is one row, even when it is listed on three boards. The row says
  which boards it was found on.
- A row that is a board's copy of a posting is marked "from a board copy", and
  a board's copy can lag the employer's own page — open the posting to check.
- The board round runs on the quota you give it: Ollama on your monthly
  Ollama Cloud quota, Bright Data per request, and a Brave-only config spends
  boards from its Brave account (a board search is a paged crawl — up to ~12
  Brave calls per search). Board search results are cached for 24 hours.
  Posting checks and manual refreshes may make additional requests.

The boards to ask are in `config.json` (gitignored) if you want to change them.
The defaults live in `lib.mjs`. The second search tries its providers in a
fallback chain: Ollama first, then Bright Data's Google index (with
`BRIGHTDATA_SERP_API_KEY`), then the same Brave channel the platform rows use.
An engine that comes back empty is walked past the same way: the posting is
asked of the next engine's index, and only when every configured engine has
found nothing does the board say so.

### Is the posting actually still open?

Board copies age. Roles that claim to be open are therefore checked against
the real posting page in the background (about six per search, the strongest
claims first). The section then reports, for example: "Checked 3 roles that
claim to be open: 2 are still open, 1 is closed, 0 we could not confirm."

- A page that states the role is gone ("no longer available", "taken
  offline"), or a real 404, flags the row **no longer open** and its live
  score drops to 0.
- A page no reader could fetch shows an em dash **–** in the live column:
  we are honest that we could not confirm it, rather than repeat a possibly
  stale board copy.
- The readers are tried in order: a free plain GET, then Ollama's fetch, then
  a local render with **Lightpanda** — a small headless browser that reads
  pages the scripted GETs cannot (bot walls). Lightpanda is optional; one
  line installs it and a wall page stops being a dash and starts being a
  verdict:

    `brew install lightpanda-io/browser/lightpanda-nightly`

  Without it every check still runs — plain GET answers many pages — but
  walled postings stay dash-marked instead of verified.

### Reading the row marks

- **muted score** — judged from the search snippet only (weak evidence)
- **✕** — that page refused the fetch (bot check); the reason is in the tooltip
- **–** — checked but the posting page could not be read, so no live verdict

## Features

- Add, edit or remove platforms and restore defaults. This browser remembers your choices.
- Boolean OR mode (comma-separated keyword variants), optional location
- Search history: last 50, click to re-run, clear
- Sort by `pages` or `jobs` (default: jobs); open-state preserved across sorts
- Open all in tabs (popup blockers may cap this — rows open individually)
- Reviewed marks: an ✓ checkbox per match ("n of N reviewed" per row) stored in the browser, keyed by URL — survives re-searches and refreshes

## Blocks (reusable scripts)

```sh
caveman-blocks run brave-count --q 'site:jobs.lever.co "qa engineer" remote'
caveman-blocks verify brave-count   # needs BRAVE_API_KEY in .env or env
```

## Troubleshooting

- **Disabled engine** — check the key or domain shown beside its checkbox.
  Restart the server and reload after editing `.env`.
- **Grading missing** — no `TYPESAFE_API_KEY`; raw page counts still work.
- **✕ with "bot check"** — the ATS (or its CDN) refused scripted fetches; open
  the row's links in the browser instead.

## Roadmap (not built)

- Stop button for an in-flight search
- Shareable URL state (keywords/location/sort survive reload)
- Suggested keywords + long-tail keywords via a cheap OpenRouter LLM



Design doc: `DESIGN.md` · Product: `PRODUCT.md` · Progress: `agents/PROGRESS.md`
