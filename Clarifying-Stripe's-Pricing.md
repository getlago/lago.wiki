Disclaimer: This analysis is based on Stripe’s public pricing as of July 21, 2022. Some merchants may be able to negotiate fees or benefit from grandfathered plans. Lago partners with 'Stripe Payments' and can be used as a complement or replacement of 'Stripe Billing'.

——
# “How much do you pay for Stripe?”

We asked this question to dozens of SaaS founders and none of them was able to provide a precise figure. Answers ranged from 4 to 8% of their revenue.

Why is that? As Stripe is mostly known for its payment processing platform, its fees are generally perceived as card processing fees. Simple, transparent:  “Always know what you’ll pay”, as the slogan says.

![Stripe Pricing](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/6357e4608ebef14ca3014b35_62d906ad65aa708572926137_stripe-fees.png)
‍

However, Stripe not only offers Stripe Payments but also 20 other products. The payment processing fees may be clear, but as you often need to use a combination of these products, Stripe’s pricing quickly becomes complex.

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/6357e4608ebef12a1b014b36_62d906dce06f7d3675e3626c_stripe-products.png)
‍

Let’s review the different use cases featured on Stripe’s website. How many products are required? How much of your revenue will you leave to Stripe?

‍

## Example 1: B2B SaaS
Stripe features the [example of “Typographic”](https://stripe.com/use-cases/saas), a B2B SaaS company with a typical SaaS pricing page, including three subscription plans.

Below is a list of all the Stripe products you might need to replicate this business model, and direct costs.
![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/6357e4608ebef1baa3014b33_62d969b7f29d1b55ec06a904_stripe-direct-cost.png)

‍

*If only card payments are taken into account ‒ additional fees apply for bank transfers, additional payment methods (e.g. SEPA debits) and instant payouts.

**Only if all payments are made by national cards.

‍

## Example 2: Vertical SaaS
A vertical SaaS is a cloud-based company that focuses on the specific needs of an industry, or a vertical. [Toast](https://pos.toasttab.com/) is an example of a vertical SaaS that provides an all-in-one digital technology platform purpose-built for the entire restaurant community.

[Mindbody](https://www.mindbodyonline.com/) is another leading vertical SaaS for the wellness industry (i.e. business owners, wellness seekers and enterprise businesses). Their product line covers appointment management, class calendar management, and payments. For instance, a yoga studio that uses Mindbody can collect payments from its students through Mindbody’s platform, which itself relies on Stripe.

A vertical SaaS usually has two revenue streams:

* Standard SaaS pricing, including a subscription fee and usage-based charges (e.g. depending on the number of users or the number of classes); and
* Commission fees, which are a percentage of the merchants’ revenue (e.g. 2% of payments collected by the yoga studio operating through Mindbody).
A vertical SaaS would use the same set of products as Typographic (see example 1) and would also use [Stripe Connect](https://stripe.com/connect/features) to redirect payments to merchants (i.e. when the vertical SaaS company collects payments from the customer, it deducts its fees and then sends the remaining amount to the merchant).

Stripe Connect costs $2/month per active account and there’s also a transaction fee of $0.25 + 0.25% (in addition to the cost of Stripe Payments and other Stripe products).

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/6357e4608ebef19d09014b32_62d90737675a1268789b4c59_stripe-connect.png)
‍

These are the direct costs of Stripe’s products, but what about indirect costs?

‍

## The indirect costs of Stripe
Stripe may be the best payment processing API on the market, the implementation of its product suite still requires engineering resources.

Although no developer would like to “reproduce” Stripe Payments in-house, the question is worth analyzing for the other products: billing, invoicing, revenue recognition, checkout, etc. Using Stripe products beyond Stripe Payments means adapting your business processes and pricing model to Stripe’s products. In addition to this, you will have to pay rent to Stripe.

These are significant costs.

A company called [Billflow](https://www.billflow.io/) even built a user interface on top of Stripe Billing to make it simpler to use... and has been acquired by Stripe itself. Its pricing was similar to Stripe’s, with a hefty percentage of revenue.

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/6357e4608ebef1029f014b31_62d9078f262c2a4cad3f2e4d_billflow.png)
‍

### Most Stripe products can only be used with… other Stripe products
Imagine that you use Stripe Billing to manage subscriptions and Stripe Payments to collect payments from your customers. You would like to connect your billing software to another payment provider, such as:

* PayPal to offer another payment option to your customers;
* A local provider like Razorpay to develop your business in India; or
* GoCardless to process direct debits.
Well, you can’t. You only have two options:

* Only use Stripe, which limits your development opportunities; or
* Switch for another billing solution that will allow you to connect to Stripe Payments and other providers.
‍

### Relying only on Stripe products increases switching costs
The more you rely on Stripe products, the harder it is to keep your options open and have leverage when negotiating fees.

Switching payment solutions is painful and can become a nightmare if your current solution is Stripe Payments and your billing system (i.e. Stripe Billing) can’t connect to another payment processor.

Stripe knows that, which is why they can raise prices and charge for features that were initially included in Stripe Payments – see the [Hacker News conversation about Stripe Billing’s pricing](https://news.ycombinator.com/item?id=16766846) (up to 0.8% for a product that was initially included in the Stripe Payments offer).

Many customers try to negotiate Stripe’s rates but it’s an arcane process and custom contracts often come with a multi-year commitment. A few teams shared their experience:

Gmass's CEO in [this blog post](https://www.gmass.co/blog/negotiating-stripe-fees/);
Gun.io's VP Operations in this [Linkedin series](https://www.linkedin.com/pulse/how-can-i-reduce-my-stripe-processing-fees-part-1-3-tyler-newkirk/); and
DoNotPay even built a service for [appealing Stripe fees](https://donotpay.com/learn/stripe-fees/).
An increasing number of teams are attempting to de-risk their relationship with Stripe. The payment API is top-notch, and they want to keep using it, but they are introducing other payment gateways as well, to control their spending and introduce healthy competition. For instance, agnostic solutions like Primer and Inai make it easier to manage the checkout experience.

On the billing side, implementing an agnostic solution that can connect to any payment, invoicing or analytics software also allows you to build a strong financial stack.

We have the greatest admiration for Stripe. However, as former customers, we don’t agree with the “rent seeker” approach and closed ecosystem model, which is why we decided to create an open-source billing API. More about [our story here](https://www.getlago.com/company/about-us).