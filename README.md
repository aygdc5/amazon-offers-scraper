# Amazon Offers API Explained: How to Pull Live Seller Prices, Buy Box Status & Deal Data by ASIN, Why Amazon's Official PA-API Just Got Retired, and How to Pick the Right ScraperAPI Plan

*Quick disclosure: this post contains an affiliate link. If you sign up through it, we may earn a small commission at no extra cost to you.*

If you've landed here searching for "amazon offers api," you're probably trying to do one of three things: track how a product's price moves across different sellers, figure out who currently owns the Buy Box, or build a tool that flags deals and price drops before your competitors do. And if you tried to go the "official" route first, you've likely run into a wall — because the API Amazon built for exactly this purpose just went through a pretty disruptive retirement.

Let's untangle what's actually going on, what an Amazon offers API needs to deliver to be useful, and where a service like ScraperAPI fits into the picture.

## What Does "Amazon Offers API" Actually Mean?

A single Amazon product page (one ASIN) almost never has just one price. Behind that "Buy Now" button sits a list of *offers* — different sellers, each with their own price, condition (new, used, refurbished), fulfillment method (FBA vs. merchant-fulfilled), shipping cost, and stock status. Amazon picks one of them to feature prominently as the **Buy Box winner**, but the rest are still there if you click "See All Buying Options."

An Amazon offers API is simply a way to query that full list programmatically, by ASIN, instead of clicking through pages by hand. A useful one should return, at minimum:

- Price and currency per offer

- Seller name/ID and rating

- Condition and any condition notes

- Fulfillment type (FBA, FBM, "Sold by Amazon")

- Buy Box winner flag

- Shipping cost and estimated delivery

- Stock/availability status

- Active deals, coupons, or limited-time pricing

That data is the backbone of price-tracking tools, repricers, dropshipping margin calculators, and competitive intelligence dashboards.

## The Official Route Just Got More Complicated

For years, the default answer to "how do I get Amazon offer data" was Amazon's own **Product Advertising API (PA-API)**, specifically the Offers/OffersV2 resource. That's no longer a simple answer.

Amazon retired the legacy Offers V1 resource on PA-API in early 2026, and the PA-API v5 endpoint itself was deprecated on April 30, 2026 and fully shut down on May 15, 2026. Anything still calling the old AWS-signature-based PA-API stopped working after that date. Offer data — pricing, availability, deal badges — now lives behind the new **Amazon Creators API**, which uses a completely different authentication model (OAuth/Login with Amazon instead of AWS Sig V4) and a different request format. If a tool or plugin you're using hasn't migrated, your offer data has simply stopped updating.

Even setting the migration headache aside, PA-API access was never open to everyone. It's tied to the Amazon Associates affiliate program, which means you generally need an approved affiliate account and a minimum volume of qualifying sales to keep your access active — not exactly a fit if you just want to monitor competitor pricing or power an internal tool that doesn't link out to Amazon at all.

There's also Amazon's **Selling Partner API (SP-API)**, which has a `getItemOffers` operation — but that one is built for registered Amazon *sellers* checking their own listings, requires AWS account setup and a more involved OAuth flow, and isn't designed for pulling data on arbitrary competitor ASINs at scale.

So if your use case is "I want offer-level data for ASINs I don't sell, without running an affiliate program, without an AWS developer setup, and without rebuilding my integration every time Amazon changes its auth model" — the official tools don't really fit.

## Why Developers Turn to a Third-Party Amazon Offers API Instead

This is the gap that scraping-as-a-service APIs were built to fill. Instead of authenticating against Amazon directly, you send a request to a provider's endpoint with the ASIN you want, and the provider handles the actual job of fetching the live Amazon page, dodging anti-bot defenses (Amazon is aggressive about blocking automated traffic), and parsing the result into clean JSON.

The trade-offs are roughly the opposite of the official API: no affiliate account requirement, no AWS signing, works for any public ASIN you point it at — but you're paying a vendor for the infrastructure (proxies, CAPTCHA solving, parsing logic) instead of using Amazon's free-but-restricted API.

## ScraperAPI's Amazon Offers API, in Practice

The link that brought you here points to [ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons), one of the more established names in this space (the company says it handles over 11 billion requests a month for more than 10,000 businesses, including teams at Sony, Alibaba, and Deloitte). Alongside its general-purpose scraping API, it maintains a dedicated **Amazon Offers structured endpoint** purpose-built for exactly this use case.

The request is a single GET call:



curl --request GET \

--url "https://api.scraperapi.com/structured/amazon/offers?api_key=API_KEY&asin=ASIN&country=COUNTRY&tld=TLD"



You pass your API key, the ASIN, and optionally a country code and Amazon TLD (`com`, `co.uk`, `de`, `co.jp`, `in`, and over a dozen others) to simulate a buyer in a specific marketplace. The response comes back as structured JSON with the item name, image, rating, and a `listings` array — each entry carrying price, shipping cost, condition, fulfillment method, seller name and ID, and Buy Box status. There's also an async version of the same endpoint for batching large ASIN lists through a webhook, which matters once you're tracking thousands of products instead of a handful.

A few things make this specific endpoint useful beyond "it returns JSON":

- **It's built for offer-level monitoring specifically** — separate from ScraperAPI's Product API (full product detail pages) and Search API (search result pages), so you're not over-fetching data you don't need.

- **Country and TLD targeting** lets you check the same ASIN's pricing and Buy Box winner across multiple Amazon marketplaces, which is the basis for most cross-border arbitrage and repricing tools.

- **It rides on the same infrastructure as ScraperAPI's general scraper** — rotating proxies, JavaScript rendering, and CAPTCHA handling — so it's built to keep working as Amazon tweaks its anti-bot defenses, rather than breaking every time the page layout changes.

- **DataPipeline**, ScraperAPI's no-code scheduler, can run Amazon offer-scraping jobs on a recurring schedule (up to 10,000 ASINs per project) without you writing a script at all, which is worth knowing if you'd rather not maintain a cron job.

## Getting Started Without Committing to Anything

New accounts get a 7-day trial with 5,000 API credits and no credit card required — enough to pull offer data for roughly a thousand ASINs while you test whether the data quality matches what your project needs. After that, ScraperAPI keeps a standing free plan with 1,000 credits per month if you're not ready to upgrade. You can [👉 start a free ScraperAPI trial here](https://www.scraperapi.com/signup?fp_ref=coupons) and have your first Amazon offer request running in a few minutes — the documentation includes ready-to-copy snippets in Python, Node, PHP, Ruby, and Java, so there's no need to build the request from scratch.

## What Amazon Offer Requests Actually Cost

ScraperAPI runs on a credit system rather than a flat per-request price, and not every site costs the same. A standard web page costs 1 credit. Amazon specifically costs **5 credits per request** because of the extra work involved in bypassing its bot detection reliably. Google and Bing run 25 credits, LinkedIn runs 30, and any site sitting behind Cloudflare, Datadome, or PerimeterX adds another 10 credits on top when that protection has to be bypassed. You can check the exact cost for any URL with the Domain Cost Estimator in the dashboard, and set a `max_cost` cap per request so a single call can't blow past your budget.

That 5-credit figure matters a lot for budgeting, because it directly determines how many ASINs you can realistically monitor per month on a given plan.

## Full Pricing Breakdown for Every ScraperAPI Plan

Here's the complete, current lineup pulled directly from ScraperAPI's pricing page, plus a rough estimate of how many Amazon offer lookups each tier supports at 5 credits per call (actual usage will vary if Amazon serves you a CAPTCHA challenge that needs an extra bot-protection bypass).

| Plan | Price (monthly / billed annually) | API Credits / month | Concurrent Threads | Geotargeting | ~Amazon Offer Calls/month* | Get Started |

|---|---|---|---|---|---|---|

| Free | $0 | 1,000 | 5 | — | ~200 | [👉 Create a free account](https://www.scraperapi.com/signup?fp_ref=coupons) |

| Hobby | $49 / $44.10 | 100,000 | 20 | US & EU only | ~20,000 | [👉 Start with Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| Startup | $149 / $134.10 | 1,000,000 | 50 | US & EU only | ~200,000 | [👉 Start with Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| Business | $299 / $269.10 | 3,000,000 | 100 | Global (country-level) | ~600,000 | [👉 Start with Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| **Scaling** *(most popular)* | $475 / $427.50 | 5,000,000 | 200 | Global (country-level) | ~1,000,000 | [👉 Start with Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| Professional | $975 / $877.50 | 10,500,000 | 300 | Global (country-level) | ~2,100,000 | [👉 Start with Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| Advanced | $1,975 / $1,777.50 | 21,500,000 | 500 | Global (country-level) | ~4,300,000 | [👉 Start with Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

| Enterprise | Custom | 22,000,000+ | 500+ | Global (country-level) | Custom | [👉 Talk to ScraperAPI sales](https://www.scraperapi.com/contact-sales/?fp_ref=coupons) |

*\*Estimate based on Amazon's standard 5-credit cost per request; pages requiring an extra bot-protection bypass cost more.*

Every paid tier — Hobby through Enterprise — includes the same core feature set: JavaScript rendering, premium residential and mobile proxies, JSON auto-parsing, custom headers and sessions, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee. What changes as you move up isn't features so much as headroom: more credits, more concurrent threads (which controls how many requests you can run in parallel), broader geotargeting, and — starting at the Scaling tier — access to Pay-As-You-Go, which lets you keep scraping past your monthly limit at a fixed per-credit rate instead of getting cut off or forced into an upgrade mid-cycle.

Choosing annual billing knocks 10% off every paid plan, which is worth doing once you know your usage pattern is stable — on the Business plan alone that's about $360 saved over a year. ScraperAPI also backs every plan with a 7-day no-questions-asked refund window and lets you cancel anytime without a final charge, so testing a paid tier for a week to validate your Amazon offer-tracking workload carries fairly low risk.

For most people getting started with Amazon offer monitoring — say, tracking a product catalog of a few thousand SKUs daily — **Hobby or Startup** covers it comfortably. Agencies or repricing tools watching tens of thousands of ASINs across multiple marketplaces tend to land on **Business or Scaling**, which is also where Pay-As-You-Go starts removing the anxiety of hitting a hard wall mid-month.

## Beyond Offers: The Rest of the Amazon Toolkit

If offer-level pricing is only part of what you need, ScraperAPI's structured endpoints extend further: the **Amazon Product API** pulls full product detail pages (title, images, specs, reviews, variations) by ASIN; the **Amazon Search API** returns ranked search results and ad placements for a given keyword, useful for tracking how a listing ranks; and there's a dedicated reviews endpoint for sentiment and feedback analysis. All of them draw from the same credit pool and plan tiers described above, so you don't need a separate subscription to combine offer tracking with, say, search-rank monitoring for the same product line.

## Is Scraping Amazon Offer Data Legal?

This comes up a lot, and the short, non-lawyer answer is: collecting publicly visible data (the kind anyone can see by visiting the page in a browser, without logging in) has generally held up in U.S. courts, most notably in the *hiQ Labs v. LinkedIn* case. That said, Amazon's own Terms of Service restrict automated access, and the legal landscape varies by jurisdiction and use case — particularly if you're republishing data, scraping at a volume that strains their servers, or accessing anything behind a login. If your project has real legal exposure (reselling data commercially, for instance), it's worth a conversation with an actual lawyer rather than taking any blog post's word for it — this one included.

## What Users Actually Say About ScraperAPI

Reviews on independent platforms like Capterra describe ScraperAPI as straightforward to set up, with the credit-based billing being the one recurring point of confusion — people generally need a session or two with the dashboard's cost estimator before pricing per request feels intuitive. Ilya Sukhar, founder of Parse and a partner at Y Combinator, has noted that ScraperAPI is a solid example of how developer experience can make a difference in a crowded category of scraping tools. On the support side, customers cite fast turnaround — Optimization Director Cristina Saavedra at SquareTrade credited the team's patience helping debug an early integration, and other reviewers mention support responses landing within a day.

## Quick FAQ

**Is there a free Amazon offers API option?**

Yes — ScraperAPI's free plan gives you 1,000 credits a month on an ongoing basis (about 200 Amazon offer calls), and new accounts additionally get a one-time 7-day trial with 5,000 credits to test at higher volume.

**How many credits does one Amazon offers request use?**

Five credits per request under ScraperAPI's standard pricing, versus 1 credit for a typical non-Amazon page.

**Do unused credits roll over?**

No. Credit balances reset at renewal, so it's worth sizing your plan to your actual monthly volume rather than overbuying "just in case."

**Can I switch plans or cancel later?**

Yes, anytime from the dashboard, with no cancellation fee, and a 7-day refund window if a plan turns out to be the wrong fit.

**Do I need an Amazon Associates or seller account to use a third-party Amazon offers API?**

No — that's the main practical difference from Amazon's own PA-API/Creators API, which does require an approved affiliate account, or SP-API, which requires a registered seller account.

---

Whether you're rebuilding a price-tracking tool after Amazon's PA-API retirement or starting an offer-monitoring project from zero, the fastest way to know if this fits your workflow is to run a handful of real ASINs through it yourself. The free trial covers that without any commitment — [👉 grab your free ScraperAPI API key and test the Amazon Offers endpoint here](https://www.scraperapi.com/?fp_ref=coupons).
