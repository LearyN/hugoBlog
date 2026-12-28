---
title: "The Half I Handed Over: A Year of Shipping Through an Agent"
tags: ["AI", "agents", "SEO", "career", "retrospective"]
date: 2026-12-28
draft: false
cover: "/images/half-i-handed-over-cover.jpg"
---

Two things happened to me this year. I got a colleague made of software, and I got bored for the first time in my career.

Those look like unrelated sentences. They are the same sentence.

![December 2026. Six screens: Ads, Analytics, Meta, Search Console, Cloudflare, and one candlestick chart that has nothing to do with work.](/images/half-i-handed-over-cover.jpg)

*December. Four of the six screens are the job. The fifth is the job's edge. The sixth is chapter 7, and the cat is on chapter 7 too.*

## 1. Two Things Changed

Only one of them was a job change, and even that one is easy to get wrong.

For the first six months I worked at a Chinese software company selling an HTML5 publishing tool to English-speaking customers, mostly in education. I ran the search side of that business. By the time I started the year, its search curve had stopped climbing: impressions held, clicks softened, the pages that had carried us for three years stopped compounding. I had seen that shape twice before, at two companies that were sold or wound down within eighteen months of it appearing. When a category stops growing and the product stops differentiating, the search team's job quietly shifts from growing the number to explaining it. I did not want that.

So while the old company's curve bent, I spent the spring building the arsenal I would need later. Search Console pulled through the API. Google Ads automated queries. Cloudflare for cache and edge and DNS. Alibaba's log service, six months of request logs, queryable with SQL, which is how you learn that a third of your crawl traffic is one bot nobody asked about. An agent that could call all of it.

I built those tools to diagnose the company I was leaving. I used them to build the one I joined.

On 2 July I started at a car-media platform launching into Southeast Asia — two country sites, Malaysia and Hong Kong, three languages, inherited from a predecessor whose content strategy was, generously, volume-first. A different market, a different language, a different business model, and the same problem: a search surface built by volume, surviving on whatever gravity it had left.

The second change does not fit on a résumé line.

Between January and July, my job description shrank. Previously I owned a list that did not fit on one hand: SEO, paid search, content production, compliance, security, monetization, ad operations. Each got a slice of the week. After three years of that, every domain was at fifty percent depth and none at a hundred. Now I own one thing: search growth.

It is better in the ways that matter. I can spend a whole day on one template's click-through curve without feeling guilty about the fires I am not putting out. I can write a definition, publish it, and defend it two weeks later when someone reads the number wrong, because the number and the reader are in the same loop. Depth compounds; breadth does not.

The other half of that change is less flattering.

**This is the third time I have worked in this domain.** Not this company, not this market — the domain. An auto-media startup from 2021 to 2023, another from 2023 to 2025, and now this. By the third pass the questions stop being "how do I do this" and become "which of these five things do I already know will not work." That is a real advantage and it is also dull. Diagnosis does not produce the same adrenaline the third time.

Which is probably why 2026 became the year I stopped trying to be the best analyst in the room and started trying to change what the room could do.

## 2. A Loop of Thirty Steps

I had used language models since they were autocomplete with ambitions. Through 2024 and most of 2025 the shape was always the same: open a window, paste context, ask a question, copy the answer, do the work yourself. A very good intern who could not remember yesterday and could not touch anything.

In the first half of this year — in the middle of the outage work, the log queries, the pentesting of my own crawl budget — three features stopped being separate and became one thing:

- **Tool calling that worked.** The model could run a query, read a file, fetch a URL, and see the result before answering.
- **Memory that persisted.** Not chat history — a filesystem. Notes from yesterday were still there today, in its own words.
- **A scheduler.** It could wake up at 09:30 and do the thing I would have forgotten to ask for.

A window you paste into is a tool. Something with memory, hands and a clock is a colleague.

By mid-June I had one of these running against my Search Console, my ad accounts, my analytics, my logs. It had a name, an instruction file, and a directory it treated as home. The post I wrote that week, [A Place For My Digital Half](/post/a-place-for-my-digital-half/), was about the point where you stop typing "pull this keyword's data" and start typing "what do you think."

The useful explanation is not "the model got smarter." The 2024 models could already answer anything I asked. What changed was **the length of the loop it could close alone**. A question-answering assistant closes a loop of one step. An agent that can query, notice an anomaly, query again, write a script to test a hypothesis, read its own output, notice the output was truncated, and go back to fix the query closes a loop of thirty steps.

Thirty steps is the size of a real piece of work. One step is the size of a search.

And here is the part I did not expect: once the loop got long enough, **my job stopped being to produce conclusions and became to define problems precisely enough that a machine could get them right.** Vague questions produce confident nonsense at machine speed. A question like "why did clicks drop" gets you a plausible story in four seconds. A question like "compare the seven-day window against the seven-day window before it, same weekday alignment, same denominator, and tell me which template carried the difference" gets you something you can check. The precision previously lived in my head as craft. Now it lives in the prompt and in the file. Writing it down turned out to be most of the value.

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

511 files in a `scripts/` directory, 31 packaged skill definitions, 55 delivered documents. The count is not the achievement. The shape of the curve is.

June through August is flat: eight, seventeen, nineteen. Those were one-off queries. Each script answered exactly one question and died after it was answered. That is normal analyst output and it does not compound.

September is a fourfold jump that does not come back down. Three things changed in the system rather than in the effort.

**Scripts became pipelines.** One entry point, a config file, a JSON output, a markdown renderer, a delivery step. The weekly report suite is the clean version: `run_week.py --week W51` pulls Search Console, GA4 and ad-platform data, applies the same cleaned-segment filter, computes week-over-week on a fixed definition, writes the tables and returns a summary. Adding a week is one line in a config file. A machine gets cheaper with every question you feed it; a script does not.

**Mistakes became files.** Every time something surprised me, it got written into a lessons file with reproduction steps. A search API that returns rows sorted by clicks and therefore silently drops the high-impression zero-click pages when you set a row limit. A metric whose real value is the year-over-year delta rather than the number. An analytics event whose custom dimension is named one thing and stores another. The next run does not re-learn any of it. This is the cheapest habit in the year and the one that survives every model upgrade.

**Definitions became arguments.** This consumed more time than any query, and it is the part nobody warns you about.

An example. My cleanup of one property's analytics showed that over 92% of its annual users were noise — direct and China-located traffic with no connection to search. The real annual figure was about 512,000, not the five million in the dashboard. You cannot publish both numbers and let the reader pick. You choose one, write the method in a footer, and defend it.

So we set the definitions:

- **Cleaned against raw.** Every report carries both, and names the excluded channels above the table.
- **Equal-length windows.** December is incomplete, so 1–21 December is compared with 1–21 November. This moved a headline percentage by nine points.
- **Seven-day comparisons, not five.** We had been trimming weekends to dodge a data-quality spike in one week. The spike only polluted the interior of that week and did not affect the week-over-week total, so the habit was adding a false eight-point rise to every report. Dropped.
- **Attribution before interpretation.** A channel that appears at 8 users while another drops 78% is a reclassification, not a strategy change. Ranking channels by size and writing a story about each decline would have published three wrong conclusions in one afternoon.

Once a plausible number takes four seconds to produce, the only thing between you and being confidently wrong is the definition you insisted on before the machine started.

## 4. The Case File

Each of these was a day where the obvious explanation turned out to be wrong. That is the only kind worth writing down.

**The impressions nobody searched for.** Impressions up 26.7% week over week. Clicks up 14.1%. CTR down 10%. Real growth moves clicks and impressions together. One content section carried 70% of the increase at a CTR of 0.18%: one page, 150,000 impressions, two clicks. The queries behind it were hundreds of near-identical questions in another language that appeared nowhere on the page, 98% of them new that week. The page was not targeted. It was adjacent — the nearest thing in vector space to a flood of generated questions somebody was pumping into the index. [Full write-up](/post/the-zero-click-flood/).

**The redirect that pointed at itself.** A sampling tool checking response codes from thirty proxy nodes in fourteen countries found about a third of pages redirecting to their own URL, intermittently, depending on load. Self-referential 301s appear in no dashboard because each individual check passes. The cause was a concurrency interaction at the origin, invisible until the same URL could be sampled from twenty networks at once. [Full write-up](/post/the-ghost-redirect/).

**One comma, one 500.** Errors for exactly one office, fine everywhere else, no record of failures at the CDN edge: the requests died at the gateway before being forwarded. One character in an `X-Forwarded-For` chain that the proxy parsed into a malformed address. The kind of bug that hides from monitoring because monitoring sends a clean request. [Full write-up](/post/x-forwarded-for-enterprise-proxy-debugging/).

**The quota is the whole design.** A pipeline that pushes new URLs to a search engine as they publish. The interesting part is the limit, not the pipeline: 200 requests a day, reset at midnight Pacific, up to a day to take effect. The engineering problem is a queue and a priority rule, not an API call. [Full write-up](/post/indexing-api-pipeline/).

**The same image, 3.4× the bytes.** One URL returned 12 KB from some regions and 43 KB from others: cache-version drift, different edge nodes holding different generations of the same asset. A probe now samples an asset from dozens of regions and diffs the digest. [Full write-up](/post/cdn-global-drift-checker/).

**The four die, the argument doesn't.** An essay rather than an investigation: what the Helpful Content Update was arguing about, four years after launch and two years after it stopped existing as an update. The policy was retired; the question got louder. [Full write-up](/post/microorganisms-of-the-open-web/).

**A content-planning loop for a regional team.** A search-trend signal turned into a ranked topic list and then into briefs, using a trends API, a SERP API, and an agent doing the joining. Built for a content team with no analyst. [Full write-up](/post/google-trends-my-auto-content-workflow/).

**One that had nothing to do with work.** A market watch pulling quotes, computing indicators, scanning a sentiment source and pushing a card twice a day — a directory, four Python scripts and a routing table. See chapter 7. [Full write-up](/post/learyclaw-a-stock-integration-guide/).

## 5. From Conclusion to Spec

The most important change of the year happened six weeks ago, and it was about where the output stopped.

In September the deliverables were documents ending in a recommendation. In December the deliverable was a working prototype — 582 vehicle series, 1,585 variants, 86 brands, nine filter dimensions, eleven indexable templates with complete metadata and valid structured data — plus a dependency-free 8 KB filtering library, plus a one-page spec telling the product team how their filter API has to change.

That last document is the one I care most about. The current interaction does not work the way it looks. Every option in the filter sidebar carries a count, but only one dimension's counts are real; the rest are global totals that go wrong the moment an option is disabled. Every click also re-fetches the whole page — 189 KB of HTML per click, 182 buttons, 182 potential requests per interaction. The proposal was one new field in the server's embedded filter state, keyed by a short token, about 425 bytes after compression, zero new requests, three rules for computing the counts, a test case anyone can verify blind.

I have written recommendations like that before and they were received as opinions. This one landed as a diff.

Look at why. It did not happen because the writing improved. It happened because I built the prototype myself: every claim about what was possible got checked against a real page, and a prototype is not a proposal that needs a budget. The last time I handed over a spec, I was describing something I could not build and had to trust someone's translation of my prose. This time there was no translation.

There is a job title hiding in that. Call it the reference implementation writer: someone who is not the engineer and not the person briefing the engineer, but who hands over a running sketch, a paragraph of rationale, and the acceptance test, in the same document. It is not a promotion. The team has no content editor and no front-end developer waiting on a ticket; there is one person, one agent that does not sleep, and a spec. The role absorbed four jobs because the cost of producing all four collapsed and somebody had to hold the pen.

There is a second agent now, set up in October on the local machine as a counterpart. One handles what leaves the machine: search consoles, ad platforms, reports, the 24-hour clock. The other handles what touches the inside: local files, internal networks, internal tools. Sharing credentials between two agents sounds like an infrastructure detail. It is really an org chart, and writing down what each one knows and what each can reach produces a better specification than the one I would have written by hand.

## 6. The Predator and the Microbes

Most of my writing this year was about crawlers and machine traffic at the scale of one site's logs. It is worth zooming out, because this is the year the wider picture stopped being a prediction.

**The number arrived.** Cloudflare's annual radar review, published mid-December, puts bots at about 60% of all HTML requests across its network in 2026 — more machine requests than human ones, roughly a year ahead of the company's own forecast. The detail that matters more: human requests also grew 27%. Nothing is being replaced; the machine population is growing faster. In the fourth quarter, among real-time agentic traffic, one vendor's bot accounted for half.

**The paradox, on the income statement.** Google spent the year making the bet everyone else feared: put the answer at the top and make the interface conversational. In October it reported a quarter where queries hit an all-time high and search revenue grew 12%, down from 14.5% the year before, while capital expenditure more than doubled. The share price fell over 12% in a day — about half a trillion dollars — partly because management said on the call that the new AI search experience monetizes less per query than ten blue links. The stock hit a 52-week low a month later and recovered part of it.

Google needs an open web to operate: pages to index, publishers to make them, a reason for both to keep showing up. Every improvement that answers a question in place competes with the people who make the pages. For two decades those interests were aligned enough to hide the tension — Google took a toll on the road and kept the road in business. This year the toll booth became a destination. It is the largest predator in the ecosystem and the ecosystem's rule-setter, and those two roles have visibly diverged.

**What the measurements say.** The studies converged. Pew found that when an AI summary appears, people click a conventional result about 8% of the time, against 15% without one. A randomized study put the causal effect on external clicks at −39.8%, with zero-click searches up 34.5%. And the finding that matters most for publishers: **paid clicks did not move.** The AI layer takes the free click and leaves the paid one alone. That makes this not a change in how people find things but a re-pricing of what a page's attention is worth. The Reuters Institute recorded publisher reach down five percentage points over three years — a slope, not a cliff.

**The counter-move.** Cloudflare turned crawling into a market: pay-per-crawl in February, then a July policy giving AI companies until September to separate search crawlers from training and agent crawlers so a site can price them differently. As of mid-December it is still a closed beta. The mechanism to charge exists; the money has not moved. Licensing deals exist at the top, between a few large publishers and a few model vendors. Below that line there is no market, because the transaction cost of licensing a thousand-page site dwarfs the fee.

Where that leaves the open web, with the caveat that any forecast is a guess with a chart attached:

- **The crawlable web and the fundable web are separating.** Being indexable becomes free and worth little; being worth quoting becomes the thing with a price. The wall goes up as a tariff rather than a lock: a few large licensed corpora inside, an enormous amount of public text outside that no model has a commercial reason to pay for.
- **Structure becomes the currency.** When the reader is a model, what survives is what can be cited: the fact table, the number, the dated record, the labelled entity. Prose gets summarized; the structured claim gets quoted. That is what I spent the last quarter building, and I did not frame it that way at the start. Structured data used to earn rich snippets. It is now how a page becomes quotable — and quoting is the traffic that still arrives with attribution.
- **Small sites get consolidated by irrelevance rather than acquisition.** Nobody buys the thousand-page site. It stops being read, starts being summarized from, and the summary is where the reader stops. Survivors will be the ones with a data-generating loop: proprietary numbers, a community, a transaction. Those are the page types a model cannot regenerate from other pages.
- **The traffic-quality question inverts.** A year ago abnormal traffic was noise to filter out. This year a mid-size site's logs are more than half machines by default, and the useful question is not how much is bot but which bots are customers. Two layers now get counted separately in the reports I write: impressions where we are cited inside an AI answer, and impressions where we are a blue link. They move on different days, in different directions. That split did not exist in any tool a year ago.

The predator will not starve. It has the largest distribution surface in history and it is still growing. The open question is whether the open web refills, and my honest answer after a year of watching the numbers is: slowly, in a different shape, and largely not where the last decade's SEO advice told you to stand.

## 7. One Year, Net Zero

I trade. Small account, 100,000 in local currency, mostly short-term. This year I kept a ledger and reviewed it monthly. The year closed at 99,906.29, a return of **−0.09%**.

Not a gain, not a loss: a rounding error containing a year of effort. 188 trades, 95 wins against 93 losses, a 50.5% win rate, a peak of 128,477 mid-year, a 22.24% maximum drawdown on the way back down. I published the whole curve as a year-end video: [1 minute 45 seconds](https://www.bilibili.com/video/BV1xYSuzLE5o/).

The pattern in the curve is the one I already knew from my own ledger: a mediocre win rate, wins smaller than losses on average, a habit of adding to positions already underwater. Fifty percent of trades won and the year ended where it started means the wins and losses were the same size. 188 coin flips with a narrative attached.

The connection to the rest of this post is why I mention it.

Everything in chapter 3 about choosing the definition before the query, writing the method in a footer, not trusting a number whose denominator you did not pick — **the market is the one place I never applied any of it.** I built a watchlist tool that pulls quotes, computes indicators, scans sentiment and delivers a card twice a day. I had the pipeline and the data, and I still traded by feel. The instrument was built and the discipline was not.

That is the most useful thing I learned about agents all year, and it has nothing to do with them. **A tool is a decision about what you will not have to decide again.** I automated the part that was already easy — fetching, tabulating, reminding — and left the hard part on instinct. The 511 scripts did the same thing, in the other direction: they forced the definition into the open because a machine will not guess what I meant. The market never asked me to write the definition down. So I never did.

## 8. What It Costs to Trust One

Almost everything above reads as a gain. This is the part that was not.

An agent is wrong in a way people are not: **it does not know when it does not know.** An analyst says "I can only get a thousand rows here, I suspect something is missing." An agent returns a thousand rows and writes a confident paragraph. That exact failure happened: the report was sorted by clicks, the row limit dropped the thousand highest-impression zero-click pages, and the conclusion read "the anomaly is not in the encyclopedia section." The anomaly was most of the encyclopedia section. Finding that out required someone going back and raising the limit.

Fault lines to design around:

- **Silent truncation.** Any row limit is a lie with no warning. Log the row count, compare it to the limit, treat equality as failure.
- **Units drift.** Rank positions averaged over impressions you did not mean to include, percentages that move because the denominator moved, AI-cited impressions whose position is zero by definition. If a metric has a special case, the special case belongs in the file, not in your head.
- **Timeout as a failure mode.** Long investigations hit response timeouts with nothing to resume from. The fix is smaller steps with state on disk, not a longer timeout.
- **Confidence that scales with length.** Longer output reads as more convincing regardless of whether it is correct. With a machine author, the shorter the summary, the more it deserves interrogation.

Every conclusion now has to survive a check that does not depend on my agreeing with it: a second query with a different filter, a count that must reconcile, a reproduction script someone else could run.

That is the thought I would keep from the year. **Verifiability is becoming the scarce asset.** Producing a plausible conclusion now takes seconds and costs nothing. Producing one that survives an independent second check is the whole job. It is also the answer to chapter 6: if attention is being re-priced downward, whoever can prove a claim about a page, a query or a number holds something that does not lose value when fewer people click.

The year ended on a correction, which is the right way for it to end. The two sites I have looked after since July finished December down, one of them double-digit, on the day a major ranking update completed, with the citation-layer split reversing for the first time all year. I read it for most of a day before writing anything, because the temptation when a causal story takes thirty seconds is to accept the first one that fits. The narrower reading: the update rearranged citation slots inside specific templates, and one template had been earning those slots through structured data too uniform to be trusted. The fix is not a new pillar page. It is to make each template's markup stop claiming that thousands of rows are equally worth citing.

---

*For the record: the first entry in the log is dated 17 June. This post is entry 82. I read all of them before writing this, which is something you can only do if you wrote them down.*
