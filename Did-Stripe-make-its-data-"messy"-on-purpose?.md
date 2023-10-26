The founder of [Cal.com](https://cal.com/) had some choice of words for Stripe:

<img width="479" alt="Capture d’écran 2023-10-26 à 10 26 58" src="https://github.com/getlago/lago/assets/85290767/7d162323-cae7-4080-8727-288272a55175">
Source: [X](https://twitter.com/peer_rich/status/1701291062927503499?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E1701291062927503499%7Ctwgr%5Ef27ef9916f11184ec4995cd6dde1389330364ad0%7Ctwcon%5Es1_&ref_url=https%3A%2F%2Fwww.getlago.com%2Fblog%2Fcalculating-stripe-mrr-is-difficult)

Not very kind words. But unfortunately, he’s right. Calculating MRR using Stripe’s out-of-the-box API is very difficult. This might come as a surprise to many because Stripe does provide a nifty embedded dashboard in its admin portal that includes MRR amongst other core metrics.

![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e5132526ff2911a2412c4_StripeMRR_screen1.png)

To a founder of a seed stage startup, this dashboard is both helpful and likely sufficient. But as companies grow, they want to do more with their data. And Stripe doesn’t have an API route that’s equivalent to `/getMRR` or something similar. Without serious legwork, getting statistics into your own warehouse or database using Stripe’s main API is tough.

This isn’t a matter of poor engineering. Stripe has one of the best engineering (and design) teams in the world. It’s just profit-maximizing strategy. Stripe keeps its API pretty barebones, expecting customers to purchase Stripe Sigma (fancy SQL editor) or Stripe Data Pipeline (in-house ETL tool) to better access data. Both of these tools add a cost per transaction, which is a little ridiculous given that Stripe’s base rate is higher [than competitors](https://directpaynet.com/stripe-fees-breakdown-comparison/), PayPal and Square.

## What options do you have?
If you are locked into Stripe, you still have options. Some, as aforementioned, are internal Stripe add-ons. Others are third-party tools. And, to spoil the surprise, they all come with a cost.

### Stripe Data Pipeline
[Stripe Data Pipeline](https://stripe.com/en-fr/data-pipeline) is a limited ETL product that syncs Stripe data with a Snowflake or Amazon Redshift warehouse (presumably, they are building more integrations, but Stripe only supports those two presently). Advertised customers of Stripe Data Pipeline include Doordash, Slack, Zoom, and Hubspot.

While Stripe will definitely cut a volume deal to larger players, its base cost is $0.03 or €0.025 per transaction. Transaction, in this case, includes whenever a user was charged, an authorization was submitted, or a payment was requested. (While this post is mostly critical of Stripe, it’s worth acknowledging that Stripe includes provisions to not double charge customers for the same transaction, e.g. if an authorization is captured, it counts as one transaction, not two).

These Stripe extra fees can sound small. What’s a few cents, here and there? Well, it’s not a few cents. Sure, Stripe Data Pipeline is a great deal for customers where the median charge is $200-300, as the per-transaction fee reduces to a rounding error. But for companies with lots of smaller transactions (e.g. DoorDash or Lime), these charges are hardly trivial. They won’t overshadow Stripe’s core rake, but they add-up. [There were 816 million](https://backlinko.com/doordash-users) DoorDash orders in 2020; even if Stripe cut DoorDash a hefty 50% discount, that’s **10,200,000 annually. For 10M/year, I’m willing to bet you could build an entire billing company.**

### Stripe Sigma
Stripe Sigma isn’t exactly a replacement for exporting data (it supports CSV exports of reports, but that’s hardly data warehouse material). However, it does address some of the needs that a data warehouse might be attempting to solve, so it’s a worthy mention. For instance, you can calculate MRR (within reason) using Stripe Sigma.

Stripe Sigma is advertised as a collaborative, data-querying product that looks like a [PopSQL](https://popsql.com/?utm_source=google&utm_medium=CPC&utm_campaign=all_search_brand&utm_term=brand&utm_term=Popsql&gad_source=1&gclid=Cj0KCQjwpc-oBhCGARIsAH6ote_fJ1-Ifuk7zp8NrJTZKUkUtYqgeFI7SxuMNgtAE3qdYkm7nZbf3IMaAkMnEALw_wcB) or [Basedash](https://www.basedash.com/). Teams can collaborate on SQL queries and filter / group data like they would when accessing a Postgres database. Data can be exported as a CSV or shared via a platform link.

And, for what it’s worth, Stripe Sigma is a helpful solution for a very specific type of company. A company where a data warehouse is overkill, transaction count is manageable, but data is abundant requiring analysis. I can name twenty people heading up mid-sized companies that’ll likely benefit from Stripe Sigma.

But just like Stripe Data Pipeline, Stripe Sigma is expensive when you add up the numbers. Alongside a base fee ($10/mo - $100/mo for <50K transactions), Stripe charges an additional $0.020/transaction/mo - $0.014/transaction/mo based on volume. If a DoorDash employee queried all of their transaction history using Stripe Sigma, DoorDash’s CFO might have a stroke.

### Both solutions fall flat for usage-based billing
When you hear “usage-based billing”, you might think of a classic developer tool that charges per API call or server hours. Realistically, many SaaS applications feature usage-based billing because of seats. Technically, seats are a metric of usage. They can go up and down on a month-by-month basis, and seat costs are typically prorated.

The thing is, seats aren’t usually a volatile thing. Most SaaS apps don’t see customers radically changing seats unless there was a fresh round of funding, a massive layoff, or some weird restructuring. They are a quasi-MRR unit. We call it usage-based MRR, even if that sounds like an oxymoron.

**Stripe makes usage-based metrics impossible.** We’re not arguing that they should be easy; accounting for various nuances of different billing metrics is difficult. But Stripe is entirely based on a subscription-based model. It’s not designed to be personalizable to businesses with various growth metrics. This creates a mess when analyzing data, even raw data exported from Stripe.

### Third-Party Financial Metrics tools
This is my favorite part. I’m always humored when massive companies could be built due to some design flaw of another product. Salesforce has a ton of these, and Stripe is no exception. [ChartMogul](https://chartmogul.com/) (39M / yr [in revenue](https://chartmogul.com/)) and [ProfitWell](https://profitwell.com/) ([acquired for $200M](https://techcrunch.com/2022/05/25/paddle-acquires-profitwell-for-200m-to-bring-analytics-and-retention-tools-to-its-saas-payments-platform/)) strictly exist due to Stripe’s limitations.

With both, you can generate reports or consolidate exports into data warehouses. They won’t account for everything (e.g. usage-based MRR), but they are a level-up from Stripe’s raw API.

### Third-Party FP&A Tool, Pigment
This one is a bit extraneous, but [Pigment](https://www.gopigment.com/) is a neat tool designed for FP&A teams (Financial Planning and Analysis). Basically the folks that evaluate how to save money and make more money.

Today, Pigment [does not integrate](https://www.gopigment.com/integrations) with Stripe, but it’s high-up on their roadmap. If I was to make a wild guess, they’ll announce an integration soon given how big of a space this is. With Pigment, teams could answer big-picture growth-based financial questions and build helpful dashboards. But, as you might gather, it’s for very large companies and isn’t priced for your average Series ABC startup.

### Use an ELT / ETL to dump the data into a warehouse
Instead of using Stripe’s native ETL tool, Stripe Data Pipeline, you can use a third-party ETL / ELT tool to pull Stripe’s data into a warehouse. This is a good strategy for teams that already use an ETL / ELT tool for other purposes. Common examples of these are [Airbyte](https://docs.airbyte.com/integrations/sources/stripe/), [Fivetran](https://www.fivetran.com/connectors/stripe), and [Stitch](https://www.stitchdata.com/docs/integrations/saas/stripe). (The difference between ELT and ETL is where and how the data is transformed, but the general I/O is the same).

Of course, pulling data into Redshift or Snowflake doesn’t automatically solve your problem. You still need to calculate MRR. This is non-trivial. If we were to return to our [Cal.com](https://cal.com/) friend, you can witness the frustration with his Benjamin Franklin offer:

<img width="449" alt="Capture d’écran 2023-10-26 à 10 32 43" src="https://github.com/getlago/lago/assets/85290767/3d2fcfa9-15c7-412a-a4ba-b821de89cad7">

Source: [X](https://twitter.com/peer_rich/status/1701303837452083543?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E1701303837452083543%7Ctwgr%5Ef27ef9916f11184ec4995cd6dde1389330364ad0%7Ctwcon%5Es1_&ref_url=https%3A%2F%2Fwww.getlago.com%2Fblog%2Fcalculating-stripe-mrr-is-difficult)

## Why open source billing solutions can solve it
Full disclosure, Lago is an open source billing solution. But the reason we’re so passionate about this subject is the same reason we built the Lago framework.

By leveraging open source billing solutions, you’ll retain full ownership over your billing infrastructure. Of course, you can also build your own billing engine, and if you have the engineering bandwidth to do that, more power to you. But, given that [billing is very hard with lots of edge cases](https://www.getlago.com/blog/why-billing-systems-are-a-nightmare-for-engineers), many companies turn to external billing providers; all we’re saying is use an open-source one.

Take Lago, for instance. If you use our Docker distribution, you’ll immediately get a leg-up on Stripe users:

No reliance on ELT / ETL solution to dump data at defined intervals
No dependence on third-party tools to crunch complex queries
Ability to build financial reports directly on top of your financial queries
Of course, as developers of commercial open source software (COSS), we have our biases. But no one can deny, even Stripe engineers, that getting instant access to your financial data in Postgres—sweet, open-source Postgres—is very handy. (We use Postgres, if that wasn’t obvious). The table is broken into simple tables like invoices, events, and fees.

Because you own your data, you can easily ingest it into an analytics tool (like [open-source Metabase](https://www.metabase.com/)) to build your own dashboards.

![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e513d5bb09ed398e2c283_StripeMRR_Screen2.png)

Or, if you use one of the many closed-source BI tools, that works too. The point is that the data is yours, and the PSQL queries are your oyster.

## Some Lago examples to demonstrate our point
If you are serious about considering an open source library like Lago, it’s worth flipping through some basic revenue queries. To be clear, these are only basic queries for the sake of example—you can go a lot deeper with more advanced retention data.

### Calculating Total Revenue
If you want to calculate the total revenue with Lago, you will need to use the invoices table. In this table, there’s a simple trinity:

`payment_status` = 0 are for `pending invoices`
`payment_status` = 1 are for `paid invoices`
`payment_status` = 2 are for `failed invoices`
Accordingly, a sample query for calculating total revenue looks like:

![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e516e752aac3a535fd521_Screenshot%202023-10-17%20at%2011.10.46.png)

If you want to break that data into month-by-month buckets, you can truncate it using `COALESCE` and a simple `GROUP BY` / `ORDER BY` pair.

![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e51763a347ae481fd54d0_Screenshot%202023-10-17%20at%2011.11.04.png)

This results in a table that looks like this (please pardon my literal French):
![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e5147d39ee5e0f8bac7e3_StripeMRR_Screen3.png)

Some notes on the table:

This revenue gathers **subscriptions**, **usage based billing** and **add-ons**.
We use the `issuing_date` of an invoice instead of the `created_at`. Because Lago can issue draft invoices, this always ensures we take the date of final stage of an invoice.

### Calculating Basic MRR & ARR

MRR is tracking and calculating revenue from recurring `subscription` fees. To effectively calculate MRR, you'll need to fetch data from the `fees` table as part of the input data, and remove anything related to usage (called `charge` in Lago) and `add-ons` (created by one-time invoices).

The query amounts to:
![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e5185a9fe75c41dfbc48f_Screenshot%202023-10-17%20at%2011.11.24.png)

A likewise query for calculating ARR looks like:
![](https://assets-global.website-files.com/63569f390f3a7ad4c76d2bd6/652e5191461837bf0598e625_Screenshot%202023-10-17%20at%2011.11.32.png)

Some notes here:

We might want to remove any discounts from this calculation in the future. In that case, we can just remove `coupons` or `wallets` data.
We might want to remove refunds (`credit_notes` table) from this calculation.
Regardless, even with some additional contingencies, calculating MRR or ARR using an open source solution is really easy.

### Usage MRR
Since Lago operates first as a **usage-based billing solution**, optimizing the calculation of usage is crucial. You can refer to this as "Usage MRR," which may not follow a consistent usage pattern (i.e. not necessarily recurring) and can exhibit fluctuations between months.

To calculate Usage MRR, you will need to fetch data from the `fees` table as part of the input data, and add only fees related to usage (called `charge` in Lago). Some of the charges can be `recurring` (more predictable), and others can be `metered` (less predictable).


## Closing Thoughts
Unfortunately, as closed-source companies grow, they tend to forgo basic features in favor of incentivizing upgrades. This is exactly the case with Stripe. Stripe wants customers to purchase Stripe Data Pipeline or Stripe Sigma to increase their per transaction revenue per customer. In certain cases, these tools are great and affordable, but for many, it’s very expensive.

Worse, Stripe’s structure makes calculating recurring revenue very, very difficult whenever organizations leverage a usage-based billing model. And that includes everyday SaaS apps that bill on a per-seat basis. There are tools to solve this (such as ProfitWell and Pigment), but they are either expensive, built for larger companies, or both.

The most surefire approach to conquer your billing woes is to build billing in-house or leverage an open source framework. We’re obviously biased towards the latter (particularly our open source framework), but the point stands that companies shouldn’t let their financial data be held hostage to the land and expand goals of Stripe’s sales team.

‍