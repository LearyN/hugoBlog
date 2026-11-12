---
title: "The Click Spike That Never Happened: Why You Should Cross-Check Search Console Against Analytics"
tags: ["SEO", "GSC", "GA4", "bots", "analytics", "measurement"]
date: 2026-11-12
lastmod: 2026-11-12
draft: false
author: "Leary Liang"
keywords:
  - Google Search Console
  - click spike
  - GA4
  - bot traffic
  - Marie Haynes
  - measurement integrity
  - analytics cross-check
---

![Search Console Performance report showing a vertical click spike on Monday, November 9, 2026 — clicks jumping from a ~1.3K plateau to 3,627 while the six-month total reads 135K clicks, 22M impressions, 0.6% CTR](/images/gsc-click-spike-nov-2026.jpg)

On the morning of November 10, a colleague forwarded me a screenshot of a Search Console chart. Six months of gentle, healthy growth — clicks climbing from near zero in May to a tidy plateau around 1,300 — and then, on the far right, a vertical line.

Monday, November 9. Clicks: **3,627**. Baseline: about 1,250.

The chart looks like the best day in the property's history. It is not. That day, roughly **two-thirds of the reported clicks never happened.**

This post is about how I confirmed that, and why the confirmation required a second data source. Search Console alone could never have told me the spike was fake. It looked completely real from the inside.

## First, credit where the map came from

I did not discover this pattern. Dr. Marie Haynes published [a thorough write-up of the early-November 2026 GSC click spikes](https://www.mariehaynes.com/google-search-console-click-spikes-november-2026/), following Barry Schwartz's coverage on Search Engine Roundtable and a screenshot Joy Hawkins had shared. Her report described sites across unrelated industries seeing sudden 2x to 6.5x spikes in clicks while impressions stayed flat, concentrated on Desktop, concentrated in one country, and marked by absurd CTRs on deep-ranking pages.

Her conclusion, which I think is right: these are not human searchers. Either headless browsers are clicking through SERP links at scale, or Google's automated-click filtering has a gap. She lists four plausible causes — scraper click-through, CTR manipulation networks warming cookies, AI agent query fan-out, and a hole in Google's bot filtering — and explicitly tells site owners not to panic. Her advice: annotate the window, filter the report, move on.

I read that piece at 10:43 in the morning. By 11:00 I knew we were in it. But her piece described *impressions staying flat while clicks spiked*. Ours matched. What her piece could not tell me was the thing I actually needed: **was any of it real?**

For that, I needed GA4.

## Step 1: Confirm the signature

I pulled daily Search Console data with `dataState: all`, so fresh unfinalized data was included, and compared November 9 against the November 1–8 baseline.

The shape matched Marie's description almost exactly:

| Metric | Baseline (Nov 1–8) | Nov 9 | Ratio | Verdict |
|---|---|---|---|---|
| Clicks | 1,258/day | 3,627 | **2.89x** | Anomaly |
| Impressions | ~169,000 | 181,183 | 1.07x | Flat |
| Desktop clicks | 400–550 | **2,719** | **~5.5x** | Anomaly |
| Desktop CTR | 0.43–0.71% | **3.45%** | — | Anomaly |
| Mobile clicks | 749–894 | **890** | **1.0x** | Normal |
| Mobile CTR | 0.87–0.92% | 0.89% | — | Normal |

That table alone is nearly a diagnosis. A real surge in demand does not respect device boundaries. If a new audience found you, it found you on phones too — in most markets, especially on phones. Here, Mobile was untroubled to three decimal places while Desktop tripled its click-through rate.

Then the country split made it worse.

| Country | Baseline | Nov 9 | Ratio | Nov 9 CTR |
|---|---|---|---|---|
| Malaysia (primary market) | 713–721 | 776 | 1.08x | 0.93% |
| **United States** | 33–60 | **1,735** | **~35x** | **10.02%** |
| Singapore | 42–64 | 62 | ~1.1x | 1.17% |
| China | 19–62 | 124 | ~3x | 2.64% |

Our primary market — the one we actually serve, the one with the brand searches and the returning users — did not move. The United States, which normally sends us a rounding error, produced more clicks than the entire site does on a normal day, at a 10% CTR.

This is worth sitting with. Ten percent click-through is a number you see on a branded query at position one, or on a navigational search where the user typed your name. Nobody clicks through to a Malaysian automotive content site from American desktops at 10%.

**Those are not readers. Those are processes.**

## Step 2: Find where it landed

If a spike is a bot, it has a shape. I broke the day down by section.

One section — our Chinese-language knowledge base, a reference library of short explanatory articles about vehicles, driving regulations, maintenance, and ownership paperwork — absorbed **62.8% of the day's clicks** against a baseline share of 21.9%. It went from about 259 clicks a day to **2,300**: an **8.9x** jump in a single section while the rest of the site moved by single-digit percentages.

Every other section barely budged: the English news section +9%, the English wiki +21%, Malay news +14%.

Then I counted pages.

- **2,045** pages in that section recorded at least one click on November 9.
- **1,078** of them had recorded **zero clicks in the entire preceding fourteen days** — and together they produced **1,126 clicks**, 49% of the section's total.
- **832 pages got exactly one click.** Another **221 got exactly two.**
- The top 50 pages accounted for only 20.7% of clicks.

This is the fingerprint. Real traffic concentrates: a handful of evergreen pages carry most of it, and the long tail decays smoothly. This distribution was flat, wide, and suspiciously uniform — the shape of something iterating through an index, not something answering questions.

Look at what those pages are about. It is a perfectly coherent topic cluster:

- New-energy vehicle licence plates
- Drunk-driving penalty thresholds and blood-alcohol standards
- Traffic sign recognition
- Lead-acid starter batteries
- Catalytic converter efficiency fault codes (P0420)
- Tyre production date codes (DOT)
- Emergency procedures for a vehicle entering water
- Early repayment of car loans

There is a thesis hiding in that list. This is not random. Nobody building a decoy-click network to warm cookies would target *the meaning of P0420*. Someone was harvesting an automotive knowledge base — systematically, page by page, in a language and on a topic where a structured reference library is genuinely valuable training or retrieval material.

That points away from Marie's "random decoy clicks" hypothesis and toward her fourth one: **automated retrieval against a structured corpus**, with Google's filter failing to catch it.

## Step 3: Read the CTR column

Here is where the numbers stop being merely odd and start being impossible.

| Page topic | Clicks | Impressions | CTR | Position | Prior 14 days |
|---|---|---|---|---|---|
| New-energy vehicle plates | 29 | 126 | **23.0%** | 5.0 | 0 clicks |
| A specific EV model | 24 | 40 | **60.0%** | 5.2 | 0 clicks |
| Drunk-driving penalty standards | 22 | 53 | **41.5%** | 7.2 | 0.4/day |
| Traffic signs | 19 | 45 | **42.2%** | 7.8 | 0.1/day |
| Lead-acid batteries | 16 | 32 | **50.0%** | 9.8 | 0 clicks |
| Vehicle submersion emergency | 11 | 14 | **78.6%** | 4.9 | 0 clicks |

A page that averages 0.1 clicks a day does not, for one day only, convert at 78.6%. At position 4.9, with 14 impressions and 11 clicks, every human who saw that listing clicked it. In the real world, an outstanding result at position 5 might earn 5–8% CTR. This is an order of magnitude past excellent.

I also ran Marie's deep-ranking filter — average position above 10, CTR at or above 20% — and pulled **63 pages**. So the deep-ranking signature she documented was present here too. But it was not the main event. Most of our damage was on pages already ranking 5–10, where the CTR was inflated in place rather than pages being clicked out of nowhere.

That is a meaningful difference in *how* the clicks were generated, and it is why the section composition matters more than the position histogram.

## Step 4: The test that settles it

Everything so far is circumstantial. Strong, coherent, but circumstantial. All of it comes from one source — Search Console — and Search Console is a log of *what Google says happened*. If Google's counting is wrong, analyzing the count more cleverly will only give you a more precise account of a fiction.

So I asked the other system.

GA4 does not know about SERPs. It knows about sessions: a browser arrived, a container fired, a session opened, pages were viewed. A bot that pings a click-tracking redirect and never executes JavaScript produces a click in Search Console and **nothing at all** in GA4.

If the spike was real, GA4 would show it. Same day, same property, same timezone.

| Date | GA4 organic sessions | Users |
|---|---|---|
| Nov 7 | 1,752 | 1,607 |
| Nov 8 | 1,556 | 1,426 |
| **Nov 9** | **1,966** | **1,769** |
| Nov 10 | 2,159 | 1,930 |
| Nov 11 | 2,160 | 1,946 |

November 9 was **+13%** over the prior week's average. Normal noise. And it ranked **seventh out of eighteen days** — lower than November 3, 4, 5, 10, and 11. The single best day in the Search Console chart was, in actual analytics, an unremarkable Monday.

Then I did it at the section level, and the fiction collapsed into arithmetic.

That knowledge-base section was credited with **2,300 clicks** on November 9. GA4 recorded landing sessions for it as follows:

| Date | Sessions on those landing pages |
|---|---|
| Nov 7 | 178 |
| Nov 8 | 181 |
| **Nov 9** | **180** |
| Nov 10 | 30 |

One hundred and eighty.

**Clicks-to-sessions ratio: 12.8 to 1.** The property's normal ratio is about 1.4 to 1 — for reference, the baseline day was 259 clicks against 180 sessions.

The difference — roughly **2,120 clicks** — has no counterpart in the real world. No session, no user, no pageview, no engagement. It exists only in one reporting system.

That is the answer. Not "probably bots." Not "suspicious pattern." **The traffic does not exist.** Two independent systems, measuring the same property on the same day, disagree by a factor of thirteen on one section, and the disagreement is entirely explained by whether the measurement requires a browser to actually run.

I should note the honest caveat: GSC clicks count click-throughs on the results page and GA4 sessions are blocked by consent banners, ad blockers, and cookie refusal, so a small systematic gap is normal and expected. That gap lives around 1.3–1.5x in most properties, and it is stable. It does not jump to 12.8x for one day and then drop back.

## What the cross-check buys you that Search Console cannot

This is the reason I am writing this post, and I want to state it plainly:

**Search Console is not a traffic report. It is a report about Google's own accounting.** It knows what Google's systems recorded. It does not know whether a person was there. When bot-click filtering fails — whether because a new wave of headless browsers slipped through or because of a plain logging gap — Search Console will faithfully report the wrong thing, with no error, no warning, and a beautifully smooth trendline.

I want to be clear that this is not a criticism of the Search Console team so much as a statement about what the tool is. It is an accounting ledger. Ledgers record entries. They do not audit them.

A second system that measures at a different layer — sessions, not clicks — is not redundancy. It is **falsification**. It is the only thing that can tell you your first source is lying.

So here is the call I would make to anyone who publishes SEO reporting, and to the teams who build these tools:

**Cross-check GSC against GA4 as standard practice, not as an emergency procedure.** Specifically:

- **Compare clicks to organic sessions daily**, not monthly. A one-day anomaly vanishes in a monthly average — which is exactly why we found ours the day after.
- **Do it at the section or landing-page level.** Sitewide totals can mask a spike that is concentrated in one area; ours was diluted by 37% of normal traffic. The section ratio is what made it undeniable.
- **Treat a stable click-to-session ratio as a health check.** Establish your own baseline. Ours sits near 1.4:1. A ratio above 3:1 on any page, section, or day is a finding, not a rounding artifact.
- **Alert on device and country asymmetry.** If Desktop triples while Mobile is unchanged, you do not have new demand. You have processes.
- **When the two systems disagree, investigate the disagreement before you report the number.** One of them is wrong. It is rarely GA4.

And if you are building the tooling: **surface the ratio.** A dashboard that shows GSC clicks and GA4 sessions on parallel axes, with the ratio between them, would have flagged this on its own. Long, smooth trendlines are not the hard part. The hard part is having a second line to compare against.

## What it actually cost

Nothing, as far as I can tell, and I want to say that clearly so nobody overreacts the way I briefly did.

Checking six months as a whole: **137,292 clicks, 22,219,983 impressions, 0.618% CTR** — which reconciles with the 135K / 22M / 0.6% in the screenshot. The spike is visible as a spike and absorbed as a rounding error over the period. No ranking changes, no indexing changes, no lost real traffic. Rankings and average position were flat through the whole event, which is itself informative: whatever happened, it did not touch the index.

The residual on November 10 — 1,794 clicks, of which 398 American at 2.22% CTR — suggests the process ran for about two days and stopped. By November 11 the property was back at baseline.

**Do not** change your pages. **Do not** disavow anything. **Do not** touch your configuration. There is nothing to fix, because nothing broke.

What you should do is narrower and more boring:

1. **Annotate the window** in Search Console, in plain language: "automated clicks, not human traffic." Future-you, reading a monthly report, will not remember this post.
2. **Report on Mobile or exclude the affected country** when you need a clean trendline. Mobile was flat to within 0.05 percentage points for the entire period — it is an honest series.
3. **Set the alert**: Desktop CTR above 2%, or a click-to-session ratio above 3:1, for three consecutive days, escalates from "noise" to "go look."

## One loose thread

I will mention this because leaving it out would be dishonest about the method: on November 6, three days *before* the click spike, impressions jumped from about 150,000 to 212,773 — a 40% increase — while CTR fell to 0.55%. Impressions up, clicks flat, CTR down. That is the opposite anomaly: pollution on the impression side rather than the click side. It is not the same event and I have not finished diagnosing it. I mention it because if you go looking at your own data after reading this, you may find two things, not one, and they will have different causes.

## Closing

Marie Haynes did the hard part first, and publicly, and within days. Her post gave me the pattern to look for — the flat impressions, the Desktop concentration, the absurd CTRs, the deep positions. Without it I might have looked at that chart, felt a flicker of satisfaction, and put it in a slide.

What her framework could not supply was the verdict, because the verdict lives in a different database. Her fourth hypothesis — that automated retrieval is starting to look like traffic — is, I think, the one that will keep being right. As more of the web is read by machines on behalf of machines, the fraction of our "traffic" that was never a person will keep growing, and Search Console will keep counting it, correctly and uselessly.

The defense is not better interpretation of one number. It is a second number from a different layer.

Check your clicks against your sessions. Today, and every day, at the section level. The day they disagree is the day you learn something — and it is the only day you will.

---

*Details of the property have been withheld from this post; the topics, ratios, and figures are as observed. My thanks to Dr. Marie Haynes for the original analysis, and to the people who surfaced it while it was still happening.*
