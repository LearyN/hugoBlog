---
title: "The Half I Handed Over: A Year of Shipping Through an Agent"
tags: ["AI", "agents", "SEO", "career", "retrospective"]
date: 2026-12-28
draft: false
cover: "/images/half-i-handed-over-cover.jpg"
---

Two things happened to me this year: I got a colleague made of software, and my right eye stopped working properly for a quarter of it. One of those is funnier than the other.

![December 2026. Six screens: Ads, Analytics, Meta, Search Console, Cloudflare, and one candlestick chart that has nothing to do with work.](/images/half-i-handed-over-cover.jpg)

*December, the six-screen desk. Four of them are the job, one is the job's edge, one is chapter 5. The cat is on chapter 5.*

## 1. Half

The title is not just a shrug at a year spent building someone else's leverage.

**Half of my name.** In June I built an agent and gave it the other half of mine — "Leary" and "Claw", one word: a digital half that lives in a directory, keeps its own notes, and can be woken by a clock. Forking a person is a wonderful, absurd thing to do on a weekend.

**Half the year in each company.** January through June I was running search for a Chinese software company selling an HTML5 publishing tool into English-speaking education markets. In July I moved to the search team of a car-media platform launching into Southeast Asia: two country sites, three languages, inherited from a predecessor whose content strategy was, generously, volume-first.

**Three months half-blind.** In August I was diagnosed with central serous chorioretinopathy (中浆): fluid pooling under the retina, right at the macula, no treatment, self-limiting, three to six months. Describe it to an engineer and it sounds familiar: a leak in the buffer layer, one tile of the framebuffer corrupted. Straight lines bowed. A grey disc sat in the middle of whatever I looked at. My centre vision had a hole in it.

The eye is the interesting part of this chapter, though, because it changes what everything else meant.

Your fovea is the only part of your retina with useful resolution — roughly a thumb's width of detail at arm's length, everywhere else is a blurry perimeter. When the fovea is under a puddle, you read by eccentric fixation: you move the page so the letters fall on the surrounding retina, which can resolve them, just badly and slowly. It works. It is like rendering at the lowest mipmap and calling it a display. Reading a paragraph takes three times as long; reading a table of numbers is close to hopeless; and by evening the good eye is tired and the thing in front of the bad one is a grey smear with a halo.

For a quarter of the year I could not comfortably read small print.

Which is exactly when the agent stopped being a convenience. In August and September it was pulling Search Console data, cross-checking it against analytics, writing the query, running it, reading the output. I would have been able to do all of that in 2025 with one eye and enough time. Instead I did something better: I told it to look, explain, and show me only what mattered in large type. The whole reason the loop got long enough to matter is that I could no longer close it myself, and the cost of closing it was a headache.

That is a serious argument for agents that has nothing to do with speed. **The value of a machine reader is highest for people whose eyes are worse in some months than in others** — tired, aging, damaged, or just looking at their fourth screen of the day. Which is nearly everybody by the end of the year.

And for the record, the peripheral-vision thing has one more parallel. The tacit knowledge of a specialist — the thing you know but cannot write down — is first-class data in the fovea and interpolated noise in the periphery. I spent this year forcing my periphery into text: definitions, footnotes, prompts, reproduction steps. That is what writing a spec is. It is also, awkwardly, what the macula does on its own with a hole in it: it makes the rest carry the load.

## 2. A Loop of Thirty Steps

I had used language models since they were autocomplete with ambitions. Through 2024 and most of 2025 the shape was identical: open a window, paste context, ask, copy the answer out, do the work yourself. A very good intern who could not remember yesterday and could not touch anything.

In the first half of this year, three features stopped being separate and became one thing: tool calling that worked (run a query, read a file, fetch a URL, see the result before answering); memory on a filesystem rather than a chat log (what it wrote yesterday is still there today, in its own words); and a scheduler (it can wake up and do the thing you would have forgotten to ask for).

A window you paste into is a tool. Something with memory, hands and a clock is a colleague.

I built the first one while still at the studio company — pointed at my Search Console, my ad accounts, my analytics, my raw request logs. [The post from that week](/post/a-place-for-my-digital-half/) was about the moment you stop typing "pull this keyword's data" and start typing "what do you think."

The useful explanation of what changed is not that the model got smarter. The 2024 models could already answer anything I asked. What changed was **the length of the loop it could close alone**. A question-answering assistant closes a loop of one step. Something that can query, notice an anomaly, query again, write a script to test a hypothesis, read its own output, notice the output was truncated, and go back to fix the query closes a loop of thirty steps. Thirty steps is the size of a real piece of work; one step is the size of a search.

Then the part I did not expect: once the loop got long enough, **my job stopped being to produce conclusions and became to define problems precisely enough that a machine could not get them wrong.** Vague questions produce confident nonsense at machine speed. "Why did clicks drop" buys you a plausible story in four seconds. "Compare the seven-day window against the one before it, same weekday alignment, same denominator, tell me which template carried the difference" buys you something you can check.

The precision used to live in my head as craft. Now it lives in a prompt and in a file. Writing it down turned out to be most of the value — because a machine will not guess what I meant, and it will not be embarrassed by being wrong.

## 3. Deeds, Not Numbers

The second half of the year went, roughly, like this: scripts that used to answer one question each turned into pipelines with an entry point, a config file, a JSON artifact, a renderer and a delivery step. Mistakes turned into files — an API that silently truncates when you set a row limit; a metric whose real value is its year-over-year delta; an analytics dimension named one thing and storing another. And **definitions became arguments**, which consumed more time than any query.

An example, with the numbers left out because the shape is the point. One property's annual user count was, when cleaned, an order of magnitude smaller than its dashboard. That is not a rounding difference, it is a different company. You cannot publish both and let the reader pick. So: cleaned against raw, equal-length windows for partial months, same-weekday alignment, attribution checked before interpretation. A channel that appears at eight users while another falls by three quarters is a reclassification, not a strategy change; rank the channels by size, write a story about each decline, and you will publish three wrong conclusions before lunch.

Each of the investigations below was a day where the obvious explanation turned out to be wrong. That is the only kind worth writing down.

**The impressions nobody searched for.** Impressions up, clicks up, click-through down: the numerator and the denominator running different races. One content section carried most of the increase at a click-through rate of a fifth of the site average; one page beneath it had six figures of impressions and two clicks. The queries behind it were hundreds of near-identical questions in another language, none of which appeared on the page, almost all of them new that week. The page was not targeted. It was *adjacent* — the nearest thing in vector space to a flood of generated questions someone was pumping into the index. [Full write-up](/post/the-zero-click-flood/).

**The redirect that pointed at itself.** A sampling tool checking responses from a few dozen proxy nodes in fourteen countries found about a third of pages redirecting to their own URL, intermittently, depending on load. Every single check passes; no dashboard shows it. Cause: a concurrency interaction at the origin, invisible until the same URL could be sampled from twenty networks at once. [Full write-up](/post/the-ghost-redirect/).

**One comma, one 500.** Errors for exactly one office, fine everywhere else, nothing at the CDN edge: the requests died at the gateway before being forwarded. One character in an `X-Forwarded-For` chain that the proxy parsed into a malformed address. The class of bug that hides from monitoring because monitoring sends a clean request. [Full write-up](/post/x-forwarded-for-enterprise-proxy-debugging/).

**The quota is the whole design.** A pipeline that pushes new URLs to a search engine as they publish. The interesting part is the ceiling, not the pipeline: a few hundred requests a day, resetting at midnight Pacific, taking a day to take effect. The engineering problem is a queue and a priority rule, not an API call. [Full write-up](/post/indexing-api-pipeline/).

**The same image, different bytes.** One URL returning a small file from some regions and a file three times larger from others: cache-version drift, edge nodes holding different generations of the same asset after a config change. A probe now samples from dozens of regions and diffs the digest. [Full write-up](/post/cdn-global-drift-checker/).

**The four die, the argument doesn't.** What the Helpful Content Update was arguing about, four years after launch and two years after it stopped existing as an update. The policy was retired; the question got louder. [Full write-up](/post/microorganisms-of-the-open-web/).

**A content-planning loop for a regional team**, and **one that had nothing to do with work** — a market watch that pulls quotes, computes indicators, scans sentiment and pushes a card to a chat app twice a day. The second one is chapter 5. [Content workflow](/post/google-trends-my-auto-content-workflow/) / [the market watch](/post/learyclaw-a-stock-integration-guide/).

And then the thing that mattered most, six weeks ago.

In September the deliverables were documents ending in a recommendation — *do X, I suggest we*. In December the deliverable was a **reference implementation**: pages that already run, with the search thinking built into their structure, a small dependency-free library the pages use, and the note telling the product team what their API has to grow in order to support all of it. Two templates went over that way — a comparison page and a faceted selection page — and the second one came with an audit of the existing interaction, which, it turns out, does not work the way it looks.

It is a strange object to hand to engineers, because it is not a design and it is not a ticket. It does part of a product manager's job and all of a search specialist's job at once, and it stops exactly where the wiring starts: the developers need one adaptor layer to plug what we built into production. I think it saves them time, mostly because every argument about what the page should do has already been settled against a version that exists.

A product-manager friend said it was the first time she had seen an SEO deliver a prototype with working code behind it. I have been enjoying that compliment for a while now, and I should be honest about its cost: none of it was hard. It was slow, it required thinking about details nobody had asked me to think about, and it required being willing to build a thing I was not going to maintain. That is all.

The role that emerges from this has no name yet. Call it **the reference-implementation writer**: not the engineer, not the person briefing the engineer, but the one who hands over a running sketch, the rationale, and the acceptance test in the same packet. The team has no content editor and no front-end developer in the queue; there is one person, one agent that does not sleep, and a spec. Four jobs collapsed into one because the cost of producing all four went to roughly zero and somebody had to hold the pen.

There is a second agent now, set up in October on the local machine: one handles what leaves the box — consoles, ad platforms, reports, the clock — the other handles what touches the inside. Sharing credentials between two agents sounds like infrastructure. It is really an org chart, and writing down what each one knows and what each can reach gives you a better spec than writing it by hand.

## 4. Predator and Microbes

Most of my writing this year was about crawlers and machine traffic at the scale of one site's logs. Worth zooming out, because this is the year the wider picture stopped being a prediction.

Cloudflare's year-end radar review put **more HTML requests from bots than from humans** across its network, a year ahead of its own forecast — and human requests also grew. Nothing is being replaced. The machine population is simply growing faster, and in the fourth quarter a single vendor's agent accounted for half of real-time agentic traffic.

On the money side, Google spent the year making the bet everyone else feared: put the answer at the top, make the interface conversational. In the autumn it reported queries at an all-time high, search revenue growing slower than the year before, and capital expenditure more than doubling. The share price dropped more than a tenth in a day. Management said the new experience monetises less per query than ten blue links. The stock recovered part of it later; this is not a funeral, but the tension is now on the income statement. Google needs an open web: pages to index, publishers to make them, a reason for both to keep showing up. Every improvement that answers a question in place competes with the people who make the pages. For two decades those interests were aligned enough to hide — Google took a toll on the road and kept the road in business. This year the toll booth became a destination.

And the measurement converged. When an AI summary is present, people click a conventional result at roughly half the rate they do without one; a randomised study put the causal effect at a large double-digit decline, with zero-click searches correspondingly up. The finding that matters most: **paid clicks did not move.** The AI layer takes the free click and leaves the paid one alone. That makes this not a change in how people find things but a re-pricing of what a page's attention is worth. Publisher reach has been sliding a couple of points a year — a slope, not a cliff, and slopes compound.

Cloudflare's counter-move was to turn crawling into a market: pay-per-crawl, plus a policy giving AI companies a deadline to separate their search crawlers from their training crawlers so a site can price them differently. As of now it is still a closed beta. The mechanism to charge exists; the money has not moved. Licensing happens at the top, between a few large publishers and a few model vendors. Below that line there is no market, because the transaction cost of licensing a thousand-page site dwarfs the fee.

My reading, with the caveat that any forecast is a guess with a chart attached:

- **The crawlable web and the fundable web are separating.** Being indexable becomes free and worth little; being worth quoting becomes the thing with a price. The wall goes up as a tariff rather than a lock: a few licensed corpora inside, an enormous amount of public text outside that no model has a commercial reason to pay for.
- **Structure becomes the currency.** When the reader is a model, what survives is what can be cited: the fact table, the number, the dated record, the labelled entity. Prose gets summarised; the structured claim gets quoted. Structured data used to earn rich snippets; it is now how a page becomes quotable, and quoting is the traffic that still arrives with attribution.
- **Small sites get consolidated by irrelevance, not acquisition.** Nobody buys the thousand-page site. It stops being read, starts being summarised from, and the summary is where the reader stops. Survivors have a data-generating loop: proprietary numbers, a community, a transaction — the page types a model cannot regenerate from other pages.
- **The traffic-quality question inverts.** Abnormal traffic used to be noise to filter out. Now a mid-size site's logs are more than half machines by default, and the question is not how much is bot but which bots are customers. Two layers get counted separately in the reports I write now: impressions where we are cited inside an AI answer, and impressions where we are a blue link. They move on different days, in different directions. That split did not exist in any tool a year ago.

## 5. What It Costs, and What It Cost Me

Everything above reads as a gain. Two things were not.

**An agent is wrong in a way people are not: it does not know when it does not know.** An analyst says "I can only get a thousand rows here, I suspect something is missing." An agent returns a thousand rows and writes a confident paragraph. That exact failure happened — a report sorted by clicks, a row limit quietly dropping the highest-impression zero-click pages, and a conclusion that the anomaly was not in the section where the anomaly almost entirely was. Fixing it required a person going back and raising the limit.

So the fault lines, if you run one of these: any row limit is a lie with no warning, so log the count, compare it to the limit, treat equality as failure. Watch for units drift — rank averages over impressions you did not mean to include, percentages that move because the denominator moved, AI-cited impressions whose position is zero by definition; if a metric has a special case, the special case belongs in the file, not in your head. Timeouts are a failure mode with nothing to resume from, so write intermediate state to disk. And confidence scales with length: longer output reads as more convincing regardless of whether it is correct, so with a machine author the shorter the summary the harder you should look at it.

Every conclusion now has to survive a check that does not depend on my agreeing with it: a second query with a different filter, a count that must reconcile, a reproduction script somebody else can run. **Verifiability is becoming the scarce asset.** Producing a plausible conclusion takes seconds and costs nothing; producing one that survives an independent check is the whole job. Which is also the answer to chapter 4: if attention is being re-priced downward, whoever can prove a claim about a page, a query, or a number holds the one asset that does not lose value when fewer people click.

**And the second thing that was not a gain: I trade.** Small account, short-term, mostly by feel, with a ledger I reviewed monthly and a watchlist tool I built that pulled quotes, computed indicators, scanned sentiment and pushed a card twice a day. The year closed on the same number it opened on. A flat win rate, a peak in the middle and a drawdown on the way back down, and the whole curve published as a [year-end video](https://www.bilibili.com/video/BV1xYSuzLE5o/).

The connection is the point. Everything I wrote above about choosing the definition before the query, writing the method in a footer, distrusting a number whose denominator you did not pick — I never applied any of it to the account. I built the instrument and not the discipline. **A tool is a decision about what you will no longer have to decide.** I automated fetching, tabulating, reminding — the easy part — and left the hard part on instinct, and the year's return is what that combination costs. The scripts did the same thing in the other direction: they forced the definition into the open because a machine will not guess what I meant. The market never asked me to write the definition down, so I never did.

The year ended on a correction, which is the right way for it to end. Both sites finished December down, one of them double-digit, on the day a major ranking update completed, with the citation-layer split reversing for the first time all year. I read it for most of a day before writing anything, because the temptation when a causal story takes thirty seconds to produce is to accept the first one that fits. The narrower reading: the update rearranged citation slots inside specific templates, and one template had been earning its slots through structured data too uniform to be trusted. The fix is not a new pillar page. It is to make each template's markup stop claiming that thousands of rows are equally worth citing.

Which is, more or less, the same sentence as the eye. The centre carries too much; the periphery is doing more work than you think; give the periphery the pen and it learns to see.

The attention economy travelled further this year than in many of the years before it put together. In the idle days at the end of December I keep thinking about the obvious next question: if it breaks, how many jobs like this one will still exist? I would like to keep this one. Half of it is arguing with everybody. Half of it is solving a puzzle — finding out why something broke. A thin slice of it is designing a better way to present information and content. That combination gives me a feeling I can only describe as participation: the feeling of a microbe taking part in the cycle of its ecosystem.

Not a large part. A part. It turns out that is enough.

---

*For the record: the log opens in mid-June and this is its final entry.*
