![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b417a56dc9877f4078d57_stars.jpg)

> “The first 1000 stars are the hardest, then you’ll be unstoppable”, we heard.

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b41b395c9c158d9fe5a8b_linkedin.png)

We finally reached this milestone 180 days after opening our [repo](https://github.com/getlago/lago). What was our journey like?

## Consistency
In the early days of [Lago](https://www.getlago.com/) (open source metering and usage-based billing API), we decided to publish an article twice a week. This cadence is hard to keep as we don’t have anyone fully dedicated to content, marketing or go-to-market in general. But consistency is key when building  a startup, so we applied this discipline to content publishing.

We decided to “test and learn”, to identify the best angles by publishing regularly on HackerNews first. Even if you decide to publish one or two articles a week, a lot of them will drop away sharply into the depths on the platform. The his is totally fine! Keep publishing and learning from what ticked with this audience and it will pay off. By taking a look at the timeline below, about 3 or 4 articles out of 60 created got traction on HackerNews.

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b4239126c074194e54be5_star-history-explained.png)

## Explaining why something is hard
Communities, especially HackerNews, don’t resonate too much with blant self-promotion. We tried a few self-promoting posts… and no one cared. They might care when you’re a well known brand, but in the early days, it never works. What resonates though, is problems: why they’re not that simple, and ways to solve them.

That’s what we decided to double down on. We only bumped into this tweet from “[PG](https://twitter.com/paulg?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor)” (Paul Graham, father of YC… and Hacker News) after learning this the hard way, but it says it all:


![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b427e651c0a143e3d239c_pg.png)

## The 777-point Hacker News hit that got us 000 star
So we wrote another post (a bit depressed by the number of posts we made, that nobody cared about, but kind of persisted), this time around [“why billing systems are still a nightmare for engineers”](https://news.ycombinator.com/item?id=31424450). After all these failed posts on HackerNews, we were losing hope, but it happened!

I remember, I had closed my laptop just after posting, ready to have a cold beer and my co-founder kept pounding me on Whatsapp asking me to come back online to help her answering the comments that kept flowing.

It was an incredible feeling.

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b42dc5c1ff1ca2ac0d897_billing.png)

The “only” drawback of this post was: we had not even opened our repository yet, and even if the website was up, our Github repository was still private.

However, we ranked #1 (not only on the front page, but #1) on HackerNews for more than 48 hours and got more leads, visitors and early signs of traction than ever. Not that bad for a non-launch!

After a hard pivot, it felt good to feel we had “hit a nerve”.

We also tried to post on Reddit, [dev.to](http://dev.to/), Medium, Hackernoon, but our content didn’t resonate as widely as on Hacker News.

## Heads down, but don’t get your hopes too high
We started having high expectations from Hacker News. The truth is, 90% of your posts will never get seen.

Here are what the following posts’ traction looked like:

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b43344164422266273114_posts.png)

We opened the repo on May 31st 2022, and couldn’t reproduce the Hacker News hit we got initially. It really felt like we had wasted a one-time opportunity.

We took about 8 weeks to get around the 300 stars mark, by sharing our content on social media, nurturing the leads we had, animating our community. But it felt quite slow.

## Focusing on the questions we had in discovery calls
Circling back on PG’s tweet, we decided to focus on the top questions that kept coming back in our discovery calls and in [our community Slack](https://www.getlago.com/slack). And it paid off.

People didn’t get why generating PDF invoices was “more complex that it seemed”. Original post [here.](https://www.getlago.com/blog/generating-pdf-invoices-using-lago)

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b439bafca5fdf762380e2_pdf.png)

They had no idea how much they paid to Stripe (that Stripe had 21 products, that their fees would add up, and that they were probably using several products without really knowing). Original post [here.](https://www.getlago.com/blog/we-crunched-the-fees-of-stripes-21-products)

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b43c35c1ff176cac0ee1e_stripe.png)


For those who knew “Stripe Billing”, they didn’t get how Lago was different. We scratched our heads around a creative angle, and found one we really liked. If you were to have a pricing similar to “Stripe Payments” ($0.30 per transaction + 2.9%), you couldn’t use “Stripe Billing” to implement this (without many workarounds).

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b43f256dc98ec6b07b5e7_percentage-stripe.png)


We were even blessed with an answer from the “Stripe Billing” team and, as pointed out by one of the commenters, our whole point was showing how the architecture of Stripe Billing isn’t flexible. Original post [here.](https://www.getlago.com/blog/is-stripe-using-stripe)

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b441f752f4361d7882939_Stripe%20answer%201.png)
![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b442ac681a2dfba6c3eb5_stripe%20answer%202.png)

## Automating the flow for self-hosted users
The early traction provided by these articles created hundreds of self hosted signups. Unfortunately, not all of these signups would star our Github repository, even if they were actively using out product! It was very frustrating, and focused on fixing that asap.

Every time a user would sign up on the self-hosted product (without opting out), we would trigger a welcome email that invites the receiver to star our Github repository and join the community.

After releasing this automated flow, we’ve seen a spike for both KPIs.

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b4463171a4b7b2f1a006c_mail.png)

## Distribution > Production
When 4 out of our 60 articles got traction, we decided to create more and more content on a weekly basis. It was the race to production, more than the race to content distribution.

A parallel with product management would be to think you’ll have a spike in sign ups because you release 10 new features.

Of course, it doesn’t work this way. Hacker News is a “hit or miss” platform, so posting once and not seeing traction, shouldn’t deter you to keep posting.

Also, sharing your content on multiple channels help, sometimes people will organically repost your content on HN.

For instance, one of our most successful posts only took off the third time. My co-founder Anh-Tho had connected with Shawn ([@Swyx](https://twitter.com/swyx)) on Twitter who then decided to post it (thanks Shawn!).
![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b4493f6b7d25c85115b91_tweet.png)


Here is another example (unrelated to Lago) which only took off on the 3rd post:
![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b44ae752f43564a88351d_barilla.png)


In case you’re wondering:

The number of karma points from the “original poster” doesn’t impact how popular the post is going to be. The more karma points you have, the more your comments can be visible, and also, past 500 points, you get the right to downvote comments (but not the comments that are made directly to you).
We read posts about the “best day/time”: we got hits and misses at different days and times, and haven’t truly found a pattern yet
‍

We hope it was helpful!

To sumarize:

Write about problems you found interesting and how you solved them
Persist: the more you write, the easier it will be to produce content. Spend as much time distributing content on multiple channels (HN, Reddit, Twitter, Linkedin, Slack, your own newsletter…) than producing content. It all adds up at some point.
Update: It took us 6 months to reach 1000 stars, and then only 14 days to reach 1500 stars! Keep pushing!

![](https://uploads-ssl.webflow.com/63569f390f3a7ad4c76d2bd6/639b44daa7b77a6924a4f91f_Maneki%201528%20stars.png)
