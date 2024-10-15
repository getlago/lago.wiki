# How far can Stripe go?

In 2014, tasked with replacing a payment stack at a Paris-based startup, I found it surprisingly hard to evaluate payment processors due to unclear info and technical challenges. We eventually chose Stripe, even though it was brand new in Europe, thanks to its clear pricing, easy developer adoption, and straightforward documentation. Despite initial skepticism, Stripe is now a highly respected brand in tech and beyond. The key question now is how much of the financial stack Stripe will dominate going forward. Here’s a brief look at the key ingredients behind an outlier’s success.

## Disclaimer

I’m not a fan of “overnight success stories” because they overlook the hard work, resilience, and persistence involved. Stripe worked tirelessly to build a complete product, overcome trust issues, and navigate regulations—especially challenging when handling money flows.

## Stripe picked the right “wave”

Stripe was founded in 2010 and definitely rode the e-commerce wave. The same year that Cyber Monday Sales in the US surpassed $1 billion. To give another example, in 2000, only 22% of Americans used a computer or phone to buy something online, whereas 80% of them did it in 2017. Stripe was picked by Shopify, and it definitely grew with the winners they were picking as customers. Although it seems to be obvious in hindsight (like all things in entrepreneurship), picking the right wave (powerful enough) at the right moment (before it becomes obvious), and matching its speed by paddling hard enough (ok I’ll stop the surf metaphors here) is a skill.

## Stripe had an incredibly good taste

Stripe prioritized a group often overlooked in the payments industry: developers. Traditionally, payment processors were selected by finance teams, focusing on pricing, regulations, and coverage. Developers' input was rarely considered, even though a payment solution that wasn’t developer-friendly could lead to significant technical and business issues. Only experienced leaders understood that involving developers in the decision-making process was crucial to avoid long-term technical debt.

Stripe fully committed to the developer community, prioritizing the developer experience with strong conviction. While its documentation is highly praised, the true breakthrough was that developers could implement a payment system over a weekend, allowing businesses to start earning revenue quickly. This was a stark contrast to the traditional banking process, which involved multiple calls, extensive paperwork, and outdated technical documentation.

## Stripe diversified the product offering early on, and Stripe Connect was a hit

Beyond expanding into Europe and Canada in 2013, Stripe also ventured into adjacent markets. They launched **Stripe Atlas** in 2015, helping global entrepreneurs set up U.S. businesses, and **Stripe Radar**, a fraud prevention tool. However, the standout product is **Stripe Connect**, which enables businesses to create their own payment platforms with minimal regulatory effort, effectively turning many into vertical SaaS providers. While payments are often commoditized, Stripe Connect's ease of use remains unmatched in the market.

## Stripe showed extreme resiliency in 2022 and is now “gushing with cash”

According to The Information, Stripe reported around $615 million in free cash flow for the quarter ending in June, a major improvement from its $500 million cash burn in 2022. This figure exceeded the free cash flow of its rival Adyen for the first half of 2023. Stripe’s non-payments business, particularly billing software, has seen significant growth, with clients such as OpenAI, Atlassian, and Notion. The company expects its billing and tax software division to soon reach an annual revenue run rate of $500 million. Gartner recently recognized Stripe as a top provider in this space.

## Stripe continues to switch gears and is eyeing software margins

At the Stripe Session in April 2024, several major updates were announced, with a strong focus on using AI to enhance payment systems and improve user experience. Some key announcements include:

- **AI-powered tools**: Stripe introduced AI-driven upgrades like the "Optimized Checkout Suite," which personalizes payment methods for users, and new fraud prevention features through "Radar Assistant." This allows businesses to use AI to reduce fraud while minimizing false positives.
- **Modular Services: Stripe is opening up**: Stripe made its core products—such as the Optimized Checkout Suite and Stripe Billing—available to companies using other payment providers. This modular approach provides flexibility for businesses looking to integrate specific Stripe features without overhauling their payment systems.
- **Revenue automation**: Stripe also enhanced its revenue management tools, including the ability to support more B2B pricing models, in addition to the B2C and pure subscription models it catered to so far.

## How far can Stripe go?

### Stripe: Moving Beyond Payments to Financial Software

Stripe is expanding its focus from payments to financial software. It’s easy to envision Stripe becoming a leader in financial software, with payments evolving into more of a “loss leader” to drive adoption of other products. However, this raises some key questions:

**Can Stripe’s software products stand on their own?**  
Would companies use them even if they don’t rely on Stripe Payments?

Recently, Stripe has focused heavily on billing, with major public announcements at Sessions, billboards in the Bay Area, and white papers. Stripe’s RFA products are projected to generate over $500 million in revenue. This rapid growth is clear, but a critical question remains: Despite their efforts, Stripe’s billing product is still playing catch-up with more specialized B2B billing solutions ([example 1](https://www.reddit.com/r/stripe/comments/1dzr099/meters_usage_based_billing_aggregation_methods/), [example 2](https://www.reddit.com/r/stripe/comments/1fjqlx4/using_usagebased_pricing_for_saas/), [example 3](https://www.linkedin.com/safety/go?url=https%3A%2F%2Fwww.roastmypricingpage.com%2Fblog%2Fimplementing-usage-based-pricing-with-stripe)). Shifting from a product rooted in B2C and subscription models to one that serves B2B use cases is a significant transition that takes time. Stripe has moved quickly given its size, but competing priorities—unlike vertical specialists focused solely on billing, tax, or fraud—slow progress.

Stripe also entered the tax software space, launching **Stripe Tax** and acquiring **TaxJar** in 2021. TaxJar was meant to become a key part of Stripe’s revenue platform, but the two products are still marketed separately, with Stripe Tax positioned as “working better with Stripe Payments.” Meanwhile, specialized players like **Avalara**, **Anrok**, and **Fonoa** have continued to thrive, offering solutions compatible with multiple payment processors, including Stripe. This highlights the market opportunities that remain open, even after Stripe’s acquisition of TaxJar.

![Source: Taxjar.com](https://lh7-rt.googleusercontent.com/docsz/AD_4nXci3zo-jTYam1SQVOCoQVftQOPZaPqw1V3ZSD6t8PPpIbmwGS5U6ov-w1f5khElMg37OVdlPx0cJvjDNsCM3opUGsjq5v0KA1ZRFnhooiB7NIXAtTv-QGA8_OEhyYQ6c4Nl_VQ16O4kMlCP2p03r1CqlyE?key=95R-o0PPO4v_j_nrySM-ew)

# Pricing Structure: A Double-Edged Sword

Stripe is known for pricing its products with a percentage-based cut on revenue, including for software offerings. This strategy hasn’t seen significant changes, likely because it works for both Stripe and its customers. Modifying it could disrupt Stripe’s installed user base and negatively affect financial metrics—something the company would want to avoid ahead of an IPO.

![Source](X)

![Source](X)

![Source](X)

## How Open Can Stripe Be?

A recent focus for Stripe has been “extended interoperability”—allowing products like Stripe Billing and Stripe Radar to work with non-Stripe transactions. However, questions arise:

- How far will Stripe go with interoperability?
- Will they connect with processors requested by users, even if those processors are direct competitors?
- Can Stripe balance openness with maintaining the value of its ecosystem without cannibalizing revenue?

![Source](X)

Stripe’s success is built on a closed ecosystem of interconnected products centered around payments. While these products work seamlessly within the Stripe environment, exporting data out of Stripe can be challenging. This raises concerns about how transparent and open they can be, especially when their users’ interests conflict with their own.

Here’s a slide from our Series A deck. While I’m an ex-McKinsey consultant (and not a fan of building slides, building companies is much more fun :) ), the design is simple because we weren’t actively fundraising at the time ([full deck here](link-to-full-deck)).

We believe Stripe succeeded with its closed ecosystem strategy—a model that comes with trade-offs but undoubtedly fueled its growth. That said, we also see demand for an open and transparent approach:

- Transparency and openness: Open-source and user-centric.
- Interoperability from day one: Lago is tool-agnostic, allowing anyone to build connectors and prioritizing native integrations based on user requests.
- Financial software-first: Users own and control their data, with the option to self-host instead of paying for Stripe Data Pipeline.

Is it bold, maybe even a bit crazy, to think alternatives to Stripe can succeed? Probably. But that’s the essence of entrepreneurship!

## Closing Thoughts

Last but not least, Stripe keeps announcing “extended interoperability”: meaning Stripe Billing and Stripe Radar can now be used with “non-Stripe transactions.” 

How far can they go on interoperability? Will they prioritize interoperability with processors that are asked by their user base, even if that means connecting with direct competitors? Can they still maintain their value and avoid revenue cannibalization? How transparent and open can this be when their users and their own interests are conflicting?

To reiterate, Stripe’s success was built out of a closed ecosystem of “compound products” that revolved around their payment product. Even getting revenue data out of the Stripe ecosystem is painful, but the Stripe products work seamlessly together.

Here’s a slide we used in our series A deck. I’m an ex-McKinsey but hate making slides, and we were not actively raising, so the design is simplistic.

We simply believe Stripe “won” through their “closed ecosystem” strategy—that, as any strategy has pros and cons, definitely made Stripe successful. We also strongly believe there’s demand for a more open and transparent approach.

An approach that:

- Is as transparent and open as possible: with open-source
- Emphasizes interoperability from day one - Lago is agnostic to adjacent tools; anyone can build connectors, and we prioritize native integrations based on users’ requests.
- Starts with financial software, not payments, and lets users own their own data, even host it if they want to (versus making them pay for Stripe Data Pipeline).

Is it bold and a bit crazy to think alternatives can exist, when Stripe won? Probably, but that’s what entrepreneurship is all about!

## The Bigger Question

The question is: can Stripe build a “best of breed” software product, or are their products just riding the wave opened by “Stripe Payments”? 

Historically, Stripe's products like Stripe Billing only worked with Stripe Payments, meaning customers couldn't use them with other processors like Adyen or RazorPay. However, recent announcements indicate that Stripe will now allow some core products to integrate with other payment providers.

This is a bold move to reposition Stripe as a **financial software company**, leveraging the trust and network it has built over the years. The decision to enter the software market makes business sense, but it also raises questions about execution.

For example, Stripe Billing was designed to work seamlessly with Stripe Payments. Now, it will need to function just as well with competing processors like Adyen. Similarly, Stripe Tax, their tax management software may face challenges in adapting to different payment processors since it was built around Stripe’s payment data. There’s also a risk that offering modularity could lead to customers churning away from their own payment product (which is the least differentiated and the most sensitive to pricing).

The bigger question is therefore: how open can Stripe be? 

Can they still maintain their value and avoid revenue cannibalization? Stripe’s success was built out of a closed ecosystem of “compound products” that revolved around their payment products. Even getting revenue data out of the Stripe ecosystem is painful. How will it compete with specialized software companies that have always been open to multiple payment processors, and flexed the go-to-market muscle on selling financial software itself, not selling software as a byproduct of Stripe Payments?