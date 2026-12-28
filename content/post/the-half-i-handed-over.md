---
title: "The Half I Handed Over"
tags: ["AI", "agents", "SEO", "career", "retrospective"]
date: 2026-12-28
draft: false
cover: "/images/half-i-handed-over-cover.jpg"
---

A few things happened this year. I got a colleague made of software. My right eye stopped working properly for about three months. I changed jobs in July. That's most of it.

![December 2026. Six screens: Ads, Analytics, Meta, Search Console, Cloudflare, and one candlestick chart that has nothing to do with work.](/images/half-i-handed-over-cover.jpg)

## 1. Half

The title is partly about my name. In June I built an agent and gave it the other half of mine — Leary and Claw. It lives in a directory, keeps notes, wakes up on a schedule. It's the closest thing to forking yourself that a person can do on a weekend.

It's also about the year being split in two. January to June I ran search for a software company selling an HTML5 publishing tool to English-speaking education markets. In July I moved to a car-media platform launching into Southeast Asia: two country sites, three languages, inherited from a predecessor whose content strategy was mostly volume.

And it's about August, when I was diagnosed with central serous chorioretinopathy. Fluid under the retina, at the macula. No treatment, self-limiting, three to six months. Straight lines bowed and a grey disc sat in the middle of whatever I looked at. If you describe it to an engineer it sounds like a leak in the buffer layer, one tile of the framebuffer corrupted.

The eye changed how everything else in this post reads. The fovea is the only part of your retina with useful resolution. When it's covered, you read by moving the text so it lands on the surrounding retina, which can resolve it, just slowly and badly. It works. Paragraphs took three times as long, tables of numbers were hopeless, and by evening the good eye was tired.

Through August and September I was doing exactly the work that needs small print: pulling Search Console data, checking it against analytics, reading query output. So the agent stopped being a convenience. I'd ask it to look, explain, and show me only what mattered in large type. I could have done the same work alone in 2025 with one working eye and enough time. I didn't want to spend the time or the headache.

For the rest of the year I kept trying to put things into text that I'd normally only know in my head. Definitions, footnotes, reproduction steps. It's probably not a coincidence that this started when my centre vision went.

## 2. The Loop Got Longer

I'd been using language models since they were autocomplete with ambitions. Through 2024 and most of 2025 the routine was the same: open a window, paste context, ask, copy the answer out, do the work yourself. A good intern who couldn't remember yesterday and couldn't touch anything.

In the first half of this year three features stopped being separate. Tool calling worked properly, so it could run a query, read a file, fetch a URL and see the result before answering. Memory went on a filesystem instead of a chat log, so what it wrote yesterday was still there today. And it got a scheduler, so it could do the thing I'd forgotten to ask for.

I set the first one up while I was still at the software company, pointed at my Search Console, ad accounts, analytics and raw request logs. The post I wrote that week, [A Place For My Digital Half](/post/a-place-for-my-digital-half/), was about the point where you stop typing "pull this keyword's data" and start typing "what do you think."

What changed wasn't that the model got smarter. The 2024 models could answer anything I asked. What changed was how many steps it could take without me. A question-answering assistant closes one step. Something that can query, notice an anomaly, query again, write a script to test a guess, read its own output, notice the output was truncated and go back and fix the query closes thirty. Thirty steps is about the size of a real task.

What I didn't expect: once it could go that far, my job shifted from producing conclusions to describing problems precisely enough that a machine couldn't get them wrong. Vague questions get confident nonsense at speed. "Why did clicks drop" buys a plausible story in four seconds. "Compare this seven-day window with the one before it, same weekday alignment, same denominator, tell me which template carried the difference" buys something I can check. That precision used to live in my head as craft. Now it's in a prompt and in a file.

## 3. Deeds, Not Numbers

The second half of the year looked like this. Scripts that each answered one question turned into pipelines with an entry point, a config file, a JSON output, a renderer and a delivery step. Mistakes turned into files: an API that silently truncates when you set a row limit, a metric whose real value is its year-over-year delta, an analytics dimension named one thing and storing another. And definitions turned into arguments, which took more time than any query.

One example without the numbers. A property's annual user count, cleaned properly, came out an order of magnitude smaller than its dashboard. That's not a rounding difference. You can't publish both numbers and let the reader pick one, so we picked, wrote the method in the footer, and started defending it: cleaned against raw, equal-length windows for partial months, same weekday alignment. Attribution before interpretation, because a channel that appears at eight users while another drops by three quarters is a reclassification, not a strategy change.

Some of the work made it into blog posts. Each of these was a day where the obvious explanation turned out to be wrong.

**The impressions nobody searched for.** Impressions up, clicks up, click-through down. One content section carried most of the increase at a click-through rate a fifth of the site average, and one page below had six figures of impressions and two clicks. The queries behind it were hundreds of near-identical questions in another language, none of which appeared on the page, almost all new that week. The page hadn't been targeted, it just happened to be the nearest thing in vector space. [Full write-up](/post/the-zero-click-flood/).

**The redirect that pointed at itself.** A sampling tool checking responses from thirty-odd proxy nodes in fourteen countries found about a third of pages redirecting to their own URL, intermittently, depending on load. Every single check passes, so no dashboard shows it. [Full write-up](/post/the-ghost-redirect/).

**One comma, one 500.** Errors for exactly one office, fine everywhere else, nothing at the CDN edge. The requests were dying at the gateway before being forwarded, because of one character in an X-Forwarded-For chain that the proxy parsed into a malformed address. [Full write-up](/post/x-forwarded-for-enterprise-proxy-debugging/).

**The quota is the whole design.** A pipeline that pushes new URLs to a search engine as they publish. The hard part is the ceiling, not the pipeline: a few hundred requests a day, resetting at midnight Pacific, taking a day to take effect. So the problem is a queue and a priority rule. [Full write-up](/post/indexing-api-pipeline/).

**The same image, different bytes.** One URL returning a small file from some regions and a file three times larger from others. Cache-version drift, edge nodes holding different generations of the same asset. A probe now samples from several dozen regions and diffs the digest. [Full write-up](/post/cdn-global-drift-checker/).

**The four die, the argument doesn't.** An essay about what the Helpful Content Update was arguing about, four years after launch and two years after it stopped existing as an update. [Full write-up](/post/microorganisms-of-the-open-web/).

**A content-planning loop for a regional team**, and **one that has nothing to do with work** — a market watch that pulls quotes, computes indicators, scans sentiment and pushes a card to a chat app twice a day. [Content workflow](/post/google-trends-my-auto-content-workflow/) / [the market watch](/post/learyclaw-a-stock-integration-guide/).

The part I care most about came in December. In September I was still handing over documents that ended in a recommendation. In December I handed over a reference implementation: pages that already run, with the search thinking in their structure, a small dependency-free library the pages use, and a note telling the product team what their API has to grow to support all of it. Two templates went that way, a comparison page and a faceted selection page. The second one came with an audit of the current interaction, which doesn't work the way it looks.

It's an odd thing to hand to engineers. It isn't a design and it isn't a ticket. It does part of a product manager's job and all of a search specialist's job, and it stops where the wiring starts — the developers need one adaptor layer to get it into production. I think it saves them time, mainly because every question about what the page should do had already been settled against a version that exists. A product manager friend said it was the first time she'd seen an SEO deliver a prototype with working code behind it. I've been enjoying that one for a while.

None of it was hard, though. It was slow, it needed thinking about details nobody asked about, and it needed willingness to build something I wouldn't maintain. That's all it took.

I've been calling the role a reference-implementation writer, which is awkward. The team has no content editor and no front-end developer in the queue, just one person, one agent that doesn't sleep, and a spec. Four jobs ended up in one person because the cost of all four dropped and someone had to hold the pen.

There's a second agent now, set up in October on the local machine. One handles what leaves the box: consoles, ad platforms, reports, the clock. The other handles the inside: local files, internal networks, internal tools. Splitting credentials between two agents sounded like infrastructure, but it's really an org chart, and writing down what each one knows and what it can reach gave me a better spec than I'd have written by hand.

## 4. Predator and Microbes

Most of my writing this year was about crawlers and machine traffic at the scale of one site's logs. Worth widening the lens.

Cloudflare's year-end radar review put bot HTML requests above human ones across its network, about a year ahead of its own forecast. Human requests also grew. Nothing is being replaced; the machines are just growing faster. In the fourth quarter, one vendor's agent accounted for half of all real-time agentic traffic.

On the money side, Google spent the year making the bet everyone else feared: put the answer at the top, make the interface conversational. In the autumn it reported queries at an all-time high, search revenue growing more slowly than the year before, and capital expenditure more than doubling. The share price fell more than a tenth in a day, partly because management said the new experience monetises less per query than ten blue links. It recovered some of that later. Google needs the open web to exist — pages to index, publishers to make them, a reason for both to keep going — and at the same time every answer it generates in place competes with the people who make those pages.

The measurement this year has been consistent. When an AI summary is present, people click a conventional result at about half the rate. A randomised study put the causal drop in external clicks in the high double digits, with zero-click searches up correspondingly. The finding that matters most for publishers is that paid clicks didn't move. The AI layer takes the free click and leaves the paid one alone. Publisher reach has been sliding a couple of percentage points a year, which isn't a cliff.

Cloudflare's response was to turn crawling into a market: pay-per-crawl, plus a deadline for AI companies to separate search crawlers from training crawlers so a site can price them differently. As of December it's still a closed beta. The mechanism to charge exists, the money hasn't moved. Licensing happens at the top, between a few large publishers and a few model vendors. Below that there's no market, because the transaction cost of licensing a thousand-page site is bigger than the fee.

My guess, for what it's worth:

- The crawlable web and the fundable web are separating. Being indexable is free and worth little; being worth quoting is where the price is. The wall is a tariff rather than a lock.
- Structure matters more than prose. When the reader is a model, what survives is the fact table, the number, the dated record, the labelled entity. Structured data used to be for rich snippets. Now it's how a page gets quoted.
- Small sites get consolidated by irrelevance rather than acquisition. Nobody buys the thousand-page site. It stops being read, starts being summarised from, and the summary is the end of the road. Survivors have a data-generating loop: proprietary numbers, a community, a transaction.
- The traffic-quality question inverts. A year ago abnormal traffic was noise to filter out. Now a mid-size site's logs are more than half machines, and the question is which bots are customers. Two layers get counted separately in the reports I write now: impressions where we're cited in an AI answer, and impressions where we're a blue link. They move on different days, sometimes in opposite directions.

## 5. What It Costs, and What It Cost Me

Two things this year weren't gains.

An agent doesn't know when it doesn't know. An analyst says "I can only get a thousand rows here, I suspect something is missing." An agent returns a thousand rows and writes a confident paragraph. That happened: a report sorted by clicks, a row limit quietly dropping the highest-impression zero-click pages, and a conclusion that the anomaly wasn't in the section where the anomaly mostly was. Fixing it needed a person to go back and raise the limit.

So: log the row count and compare it to the limit, treat equality as failure. Watch for metrics that average over things you didn't mean to include, percentages that move because the denominator moved, and AI-cited impressions whose position is zero by definition. Timeouts have nothing to resume from, so write intermediate state to disk. And longer output reads as more convincing whether or not it's right, so the shorter the summary the harder I look at it.

Every conclusion now has to survive a check that doesn't depend on me agreeing with it: a second query with a different filter, a count that has to reconcile, a reproduction script someone else can run. Producing a plausible conclusion takes seconds and costs nothing. Producing one that survives an independent check is the job. Which is also the answer to the industry question: if attention is being re-priced downward, whoever can prove a claim about a page, a query or a number holds the one thing that doesn't lose value when fewer people click.

The other thing: I trade. Small account, short term, mostly by feel. I kept a ledger and reviewed it monthly, and I built a watchlist tool that pulls quotes, computes indicators, scans sentiment and pushes a card twice a day. The year closed on the same number it opened on. Flat win rate, a peak in the middle, a drawdown on the way back down, and the whole curve in a [year-end video](https://www.bilibili.com/video/BV1xYSuzLE5o/).

The connection is the reason I mention it. Everything above about picking the definition before the query, writing the method in a footer, distrusting a number whose denominator you didn't choose — I never applied any of it to the account. I built the instrument and not the discipline. I automated the fetching, tabulating and reminding, and left the decisions on instinct. The scripts did the same thing in the other direction: they forced the definition into the open because a machine won't guess what I meant. The market never asked, so I never wrote it down.

The year ended on a correction. Both sites finished December down, one double-digit, on the day a major ranking update completed, with the citation-layer split reversing for the first time all year. I read it for most of a day before writing anything. The narrower reading is that the update rearranged citation slots inside specific templates, and one template had been earning its slots through structured data too uniform to be trusted. The fix isn't a new pillar page. It's making each template's markup stop claiming that thousands of rows are equally worth citing.

The attention economy moved further this year than in many of the years before it put together. In the idle days at the end of December I keep coming back to the obvious question: if it breaks, how many jobs like this one will still exist? I'd like to keep this one. Half of it is arguing with everybody. Half of it is finding out why something broke. A small slice is thinking about how to present information better. That combination gives me a feeling I can only describe as participation — a microbe taking part in the cycle of its ecosystem. Not a large part, just a part. It turns out that's enough.
