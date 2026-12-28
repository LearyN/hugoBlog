---
title: "The Half I Handed Over: A Year of Shipping Through an Agent"
tags: ["AI", "agents", "SEO", "career", "retrospective"]
date: 2026-12-28
draft: false
cover: "/images/half-i-handed-over-cover.jpg"
---

In January I was a search marketer writing SQL by hand and pasting screenshots into slide decks. In December I handed a product team a working page prototype, a JavaScript library and a spec for an API change. I did not type most of it.

That is the arc of this year. Below is how it happened, and what I think it means for anyone who runs search for a living.

## 1. The Bend

Two things changed this year. Only one of them was a job change.

The first half was spent at a document-SaaS company whose search curve had stopped going up. Impressions held, clicks softened, and the pages that had carried us for three years stopped compounding. I had seen the same shape twice before, at two companies that were sold or wound down within eighteen months of it appearing. When a category stops growing and the product's differentiation erodes, the search team's job shifts from growing the number to explaining it. I did not want that job. In the spring I interviewed, and on 2 July I joined a car-media platform launching into Southeast Asia: two country sites, Malaysia and Hong Kong, three languages, inherited from a predecessor whose content strategy was, generously, volume-first.

The second change does not fit on a résumé line, and it is the reason this post exists.

Between January and July my job description shrank. Previously I owned a list that did not fit on one hand: SEO, paid search, content production, compliance, security, monetization, ad operations. Each got a slice of the week. After three years of that, every domain was at fifty percent depth and none at a hundred.

Now I own one thing: search growth.

It is better in the ways that matter. I can spend a full day on one template's click-through curve without feeling guilty about the fires I am not putting out. I can write a definition, publish it, and defend it two weeks later when someone reads the number wrong, because the number and the reader are in the same loop. Depth compounds; breadth does not.

The other half of that change is less flattering.

**This is the third time I have worked in this domain.** Not this company or this market — the domain. An auto-media startup from 2021 to 2023, another from 2023 to 2025, and now this. By the third pass the questions stop being "how do I do this" and become "which of these five things do I already know will not work." That is a real advantage, and it is also dull. Diagnosis does not produce the same adrenaline the third time.

So 2026 was the first year I ran into the boredom of expertise: the work got better and less exciting at the same time. That is probably why I spent it building tooling, running experiments, and eventually handing a prototype to engineers.

## 2. The Agent Grew Up

I had used language models since they were autocomplete with ambitions. Through 2024 and most of 2025 the shape was always the same: open a window, paste context, ask a question, copy the answer, do the work yourself. A very good intern who could not remember yesterday and could not touch anything.

In the first half of this year, three separate features became one thing:

- **Tool calling that worked.** The model could run a query, read a file, fetch a URL, and see the result before answering.
- **Memory that persisted.** Not chat history — a filesystem. Notes from yesterday were still there today, in its own words.
- **A scheduler.** It could wake up at 09:30 and do the thing I would have forgotten to ask for.

A window you paste into is a tool. Something with memory, hands and a clock is a colleague.

By mid-June I had one of these running against my Google Ads and Search Console accounts, my analytics property, my ad spend and my query data. It had a name, an instruction file, and a directory it treated as home. The post I wrote that week, [A Place For My Digital Half](/post/a-place-for-my-digital-half/), was about the point where you stop typing "pull this keyword's data" and start typing "what do you think."

The useful way to describe what changed is not "the model got smarter." The 2024 models could already answer anything I asked. What changed was **the length of the loop it could close on its own.** A question-answering assistant closes a loop of one step. An agent that can query, notice an anomaly, query again, write a script to test a hypothesis, read its own output, notice the output is truncated, and go back and fix the query closes a loop of thirty steps. Thirty steps is the size of a real piece of work.

My job stopped being *produce the analysis* and became *decide what is worth analyzing, then check whether the analysis is right.* That was always the real job; the other eighty percent was the part that used to consume the week.

## 3. Five Hundred and Eleven Scripts

What the second half of the year produced, counted from disk:

| Month | Scripts written |
|---|---|
| June | 8 |
| July | 17 |
| August | 19 |
| September | 83 |
| October | 124 |
| November | 143 |
| December | 98 |

511 files in a `scripts/` directory, 31 packaged skill definitions, 55 delivered documents. The count is not the achievement; the shape of the curve is.

June through August is flat: eight, seventeen, nineteen. Those were one-off queries. Each script answered exactly one question and died after it was answered. That is normal analyst output and it does not compound.

September is a fourfold jump that never comes back down. Three things changed in the system rather than the effort.

**Scripts became pipelines.** One entry point, a config file, a JSON output, a markdown renderer, a delivery step. The weekly report suite is the clean version: `run_week.py --week W51` pulls Search Console, GA4 and ad-platform data, applies the same cleaned-segment filter, computes week-over-week on a fixed definition, writes the tables and returns a summary. Adding a week is one line in a config file.

**Mistakes became files.** Every time something surprised me, it was written to a lessons file with reproduction steps. A search API that returns rows sorted by clicks and therefore silently drops the high-impression zero-click pages when you set a row limit. A metric whose real value is the year-over-year delta rather than the number. An analytics event whose custom dimension is named one thing and stores another. The next run does not re-learn any of it. This is the cheapest habit in the whole year.

**Definitions became arguments.** This consumed more time than any query.

An example. My cleanup of one property's analytics showed that over 92% of its annual users were noise — direct and China-located traffic with no connection to search. The real annual figure was about 512,000, not the five million in the dashboard. You cannot publish both numbers and let the reader pick. You choose one, write the method in a footer, and defend it.

So we set the definitions:

- **Cleaned against raw.** Every report carries both, and states the excluded channels above the table in words.
- **Equal-length windows.** December is incomplete, so 1–21 December is compared with 1–21 November. This moved a headline percentage by nine points.
- **Seven-day comparisons, not five.** We had been trimming weekends to dodge a data-quality spike in one week. The spike only polluted the interior of that week and did not affect the week-over-week total, so the habit was adding a false eight-point rise to every report. Dropped.
- **Attribution before interpretation.** A channel that appears at 8 users while another drops 78% is a reclassification, not a strategy change. Ranking channels by size and writing a story about each decline would have published three wrong conclusions in one afternoon. We look at totals first, breakdowns second.

None of that is agent work. It is what agent work makes necessary: once a plausible number takes four seconds to produce, the definition you insisted on beforehand is the only thing between you and being confidently wrong.

## 4. The Case File

A year of this leaves a trail of investigations, some handed to us by the job and some started on a weekend. Several were written up at the time, with every identifying name and number removed. In each of them the obvious explanation was wrong, which is the only kind worth writing down.

**The impressions nobody searched for.** Impressions up 26.7% week over week, clicks up 14.1%, CTR down 10%. Real growth moves clicks and impressions together. One content section carried 70% of the increase at a CTR of 0.18%, a fifth of the site average. One page: 150,000 impressions, two clicks. The queries behind it were hundreds of near-identical questions in another language that appeared nowhere on the page, and 98% of them were new that week. The page was not targeted; it was adjacent, the nearest thing in vector space to a flood of generated questions. [Full write-up](/post/the-zero-click-flood/).

**The redirect that pointed at itself.** A link-sampling tool checking response codes from thirty proxy nodes in fourteen countries found about a third of pages redirecting to their own URL, intermittently, depending on load. Self-referential 301s appear in no dashboard because every individual check passes. The cause was a concurrency interaction at the origin, invisible until the same URL could be sampled from twenty networks at once. The tool was built for another job and paid for itself on the first run. [Full write-up](/post/the-ghost-redirect/).

**One comma, one 500.** A site returning errors for exactly one office, fine everywhere else, with no record of the failures at the CDN edge: the requests were dying at the gateway before being forwarded. The cause was one character in an `X-Forwarded-For` chain that the proxy parsed into a malformed address. The kind of bug that hides from monitoring because monitoring sends a clean request. [Full write-up](/post/x-forwarded-for-enterprise-proxy-debugging/).

**The quota is the whole design.** A pipeline that pushes new URLs to a search engine as they publish. The interesting part is not the pipeline but the limit: 200 requests a day, reset at midnight Pacific, up to a day to take effect. The engineering problem is a queue and a priority rule, not an API call. Measured over five days on 208 URLs. [Full write-up](/post/indexing-api-pipeline/).

**The same image, 3.4× the bytes.** One image URL returned a 12 KB file from some regions and 43 KB from others: cache-version drift, different edge nodes holding different generations of the same asset after a config change. A probe now samples an asset from dozens of regions and diffs the digest, and runs as a permanent check. [Full write-up](/post/cdn-global-drift-checker/).

**The four die, the argument doesn't.** An essay rather than an investigation: what the Helpful Content Update was arguing about, four years after launch and two years after it stopped existing as a separate update. The policy was retired; the question it raised, who is allowed to mass-produce content about things they know nothing about, got louder. [Full write-up](/post/microorganisms-of-the-open-web/).

**A content-planning loop for a regional team.** A workflow turning a search-trend signal into a ranked topic list and then into briefs, using a trends API, a SERP API, and an agent doing the joining. Built for a content team with no analyst. [Full write-up](/post/google-trends-my-auto-content-workflow/).

**One that had nothing to do with work.** A market watch that pulls quotes, computes indicators, scans a sentiment source and pushes a card to a chat app twice a day, running on a directory, four Python scripts and a routing table. See chapter 7. [Full write-up](/post/learyclaw-a-stock-integration-guide/).

## 5. From Conclusion to Spec

The most important change of the year happened six weeks ago, and it was about where the output stopped, not about better analysis.

In September the deliverables were documents ending in a recommendation. In December the deliverable was a working prototype — 582 vehicle series, 1,585 variants, 86 brands, nine filter dimensions, eleven indexable templates with complete metadata and valid structured data — plus a dependency-free 8 KB filtering library, plus a one-page spec telling the product team how their filter API has to change.

That last document is the one I care most about. The current interaction does not work the way it appears to: every option in the filter sidebar carries a count, but only one dimension's counts are real. The rest are global totals that go wrong the moment an option is disabled. Every click also re-fetches the whole page — 189 KB of HTML per click, 182 buttons, 182 potential requests per interaction. The proposal was one new field in the server's embedded filter state, keyed by a short token, about 425 bytes after compression, zero new requests, then three rules for computing the counts and a test case anyone can verify blind.

I have written recommendations like that before and they were received as opinions. This one landed as a diff. In June I could produce an analysis; in December I could hand over something that runs, plus the argument and the acceptance criteria. That step did not happen because the writing improved. It happened because building the prototype myself let me check every claim against a real page, and a prototype is not a proposal that needs a budget.

The team shape changed over the same period. There is no content editor on this team and no front-end developer waiting on a ticket. There is one person, one agent that does not sleep, and a spec. A specialist role ended up writing the prototype, the library, the specification and the acceptance test, not because anyone promoted the role but because the cost of all four collapsed and someone had to hold the pen.

There is a second agent now. In October a second system — different harness, running on the local machine instead of the cloud — was set up as a counterpart. One handles everything that leaves the machine: search consoles, ad platforms, reports, the 24-hour clock. The other handles everything that touches the inside: local files, internal networks, internal tools. Sharing credentials between two agents sounds like an infrastructure detail. It is really a small org chart, and writing down what each one knows and what each can reach produces a better specification than the one I would have written by hand.

## 6. The Predator and the Microbes

Most of my writing this year was about crawlers and machine traffic at the scale of one site's logs. It is worth zooming out, because this is the year the wider picture stopped being a prediction.

**The number arrived.** Cloudflare's annual radar review, published mid-December, puts bots at about 60% of all HTML requests across its network in 2026 — more machine requests than human ones, roughly a year ahead of the company's own forecast. The detail that matters more: human requests also grew 27%. Nothing is being replaced; the machine population is growing faster. In the fourth quarter, among real-time agentic traffic, a single vendor's bot accounted for half.

**The paradox, on the income statement.** Google spent the year making the bet everyone else feared: put the answer at the top and make the interface conversational. In October it reported a quarter where queries hit an all-time high and search revenue grew 12%, down from 14.5% the year before, while capital expenditure more than doubled. The share price fell over 12% in one day, about half a trillion dollars, partly because management said on the call that the new AI search experience monetizes less per query than ten blue links. The stock hit a 52-week low a month later and recovered part of it. Google needs an open web to operate: pages to index, publishers to make them, a reason for both to keep showing up. Every improvement that answers a question in place competes with the people who make the pages. It is the largest predator in the ecosystem and the ecosystem's rule-setter, and those two roles have visibly diverged.

**What the measurement says.** The studies converged this year. Pew found that when an AI summary appears, people click a conventional result about 8% of the time, against 15% without one. A randomized study put the causal effect on external clicks at −39.8%, with zero-click searches up 34.5%. And the finding that matters most for publishers: **paid clicks did not move.** The AI layer takes the free click and leaves the paid one alone, which makes this not a change in how people find things but a re-pricing of what a page's attention is worth. The Reuters Institute recorded publisher reach down five percentage points over three years — a slope, not a cliff.

**The counter-move.** Cloudflare turned crawling into a market: pay-per-crawl in February, then a July policy giving AI companies until September to separate search crawlers from training and agent crawlers so a site can price them differently. As of mid-December it is still a closed beta. The mechanism to charge exists; the money has not moved. Licensing deals exist at the top, between a few large publishers and a few model vendors. Below that line there is no market, because the transaction cost of licensing a thousand-page site dwarfs the fee.

Where that leaves the open web, with the caveat that any forecast is a guess with a chart attached:

- **The crawlable web and the fundable web are separating.** Being indexable becomes free and worth little; being worth quoting becomes the thing with a price. The wall goes up as a tariff rather than a lock: a few large licensed corpora inside, an enormous amount of public text outside that no model has a commercial reason to pay for.
- **Structure becomes the currency.** When the reader is a model, what survives is what can be cited: the fact table, the number, the dated record, the labelled entity. Prose gets summarized; the structured claim gets quoted. That is what I spent the last quarter building, and I did not frame it that way at the start. Structured data used to earn rich snippets. It is now how a page becomes quotable, and quoting is the traffic that still arrives with attribution.
- **Small sites get consolidated by irrelevance rather than acquisition.** Nobody buys the thousand-page site. It stops being read, starts being summarized from, and the summary is where the reader stops. Survivors will have a data-generating loop — proprietary numbers, a community, a transaction — because those are the page types a model cannot regenerate from other pages.
- **The traffic-quality question inverts.** A year ago abnormal traffic was noise to filter out. This year a mid-size site's logs are more than half machines by default, and the useful question is not how much is bot but which bots are customers. Two layers now get counted separately in the reports I write: impressions where we are cited inside an AI answer, and impressions where we are a blue link. They move on different days, in different directions. That split did not exist in any tool a year ago.

## 7. One Year, Net Zero

I trade. Small account, 100,000 in local currency, mostly short-term. This year I kept a ledger and reviewed it monthly. The year closed at 99,906.29, a return of **−0.09%**.

Not a gain, not a loss — a rounding error containing a year of effort. 188 trades, 95 wins against 93 losses, a 50.5% win rate, a peak of 128,477 mid-year, a 22.24% maximum drawdown on the way back down. I published the whole curve as a year-end video: [1 minute 45 seconds](https://www.bilibili.com/video/BV1xYSuzLE5o/).

The pattern in the curve is the one I already knew from my own ledger: a mediocre win rate, wins smaller than losses on average, and a habit of adding to positions that are already underwater. Fifty percent of trades won and the year ended where it started means the wins and losses were the same size, which means 188 coin flips with a narrative attached.

The connection to the rest of this post is why I mention it.

Everything in chapter 3 about choosing the definition before the query, writing the method in a footer, not trusting a number whose denominator you did not pick — **the market is the one place I never applied any of it.** I built a watchlist tool that pulls quotes, computes indicators, scans sentiment and delivers a card twice a day. I have the pipeline and the data, and I still traded by feel. The instrument was built and the discipline was not, and the year's return is what that combination costs.

Professionally this was the year of the most leverage I have had: a narrower, faster role; a working method that went from a one-step assistant to a thirty-step loop; 511 scripts and a prototype in front of engineers. On the one axis where I keep a scoreboard I cannot argue with, the result is flat after 188 attempts.

## 8. What It Costs to Trust One

Almost everything above reads as a gain, so the last chapter is the part that was not.

An agent is wrong in a way people are not: **it does not know when it does not know.** An analyst says "I can only get a thousand rows here, I suspect something is missing." An agent returns a thousand rows and writes a confident paragraph. That exact failure happened: the report was sorted by clicks, the row limit dropped the thousand highest-impression zero-click pages, and the conclusion read "the anomaly is not in the encyclopedia section." The anomaly was most of the encyclopedia section. Finding that out required someone going back and raising the limit.

Fault lines to design around:

- **Silent truncation.** Any row limit is a lie with no warning. Log the row count, compare it to the limit, treat equality as failure.
- **Units drift.** Rank positions averaged over impressions you did not mean to include, percentages that move because the denominator moved, AI-cited impressions whose position is zero by definition. If a metric has a special case, the special case belongs in the file, not in your head.
- **Timeout as a failure mode.** Long investigations hit response timeouts with nothing to resume from. The fix is smaller steps with intermediate state on disk, not a longer timeout.
- **Confidence that scales with length.** Longer output reads as more convincing regardless of whether it is correct. With a machine author, the shorter the summary the more it deserves interrogation.

The workaround is boring: every conclusion has to survive a check that does not depend on my agreement — a second query with a different filter, a count that must reconcile, a reproduction script someone else could run. The verification loop is the product; the analysis is what the loop emits.

That is the one thing worth building on. **Verifiability is becoming the scarce asset.** Producing a plausible conclusion now takes seconds and costs nothing; producing one that survives an independent second check is the whole job. It is also the answer to chapter 6: if attention is being re-priced, whoever can prove a claim about a page, a query or a number holds the only asset that stays valuable when fewer people click.

The year ended on a correction. The two sites I have looked after since July finished December down, one of them double-digit, on the day a major ranking update completed, with the citation-layer split reversing for the first time all year. I read it for most of a day before writing anything, because the temptation when a causal story takes thirty seconds to produce is to accept the first one that fits. The narrower reading: the update rearranged citation slots inside specific templates, and one template had been earning those slots through structured data too uniform to be trusted. The fix is not a new pillar page. It is to make each template's markup stop claiming that thousands of rows are equally worth citing.

---

*For the record: the first entry in the log is dated 17 June. This post is entry 82. I read all of them before writing this, which is something you can only do if you wrote them down.*
