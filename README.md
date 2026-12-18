# peakst8 commerce

> **This repo has moved.** The live version is the [peakst8 Commerce product note](https://peakst8-basecamp.github.io/product-notes/commerce/) in [product-notes](https://github.com/peakst8-Basecamp/product-notes/tree/main/commerce). Update it there. This repo is kept for reference.

The member store behind peakst8 and FTW: one backend, run by peakst8 and built with FTW's team.

**First brand: peakst8 × One8.** One8 will give us a line of credit on a set of products. That is the first thing we take live. SuperYou, Ultrahuman, The Whole Truth and other Rainmatter portfolio brands follow; see the [brand pipeline](pipeline.md).

**We reward good behaviour.** Members who move get better prices from the brands they already buy. Brands get customers who train, without a public discount.

We build it in two versions:


- **V1, now: member pricing.** A brand lists on peakst8 and FTW at a price lower than it sells for anywhere else. Members see it and buy it. Simple for the brand, simple for the member, and the same across every brand.
- **V2, next: move to earn.** A member connects a wearable. Their steps earn a platform currency (coins). They spend coins on brand rewards, and each brand sets how many coins its product costs.

V1 is what we build first. It's the store that V2's coins are spent in.

## V1: a better price for members

```mermaid
flowchart TD
  B[Brand connects once<br/>whatever it sells from:<br/>Shopify, WooCommerce, an order system,<br/>its own site, or a simple console] --> L[Brand picks products<br/>and sets a member price<br/>below its market price]
  L --> S[Products appear in the<br/>peakst8 and FTW stores]
  M[Member signs in] --> S
  S --> C[Member buys at the<br/>member price, prepaid]
  C --> O[Order lands in the<br/>brand's system, tagged]
  O --> D[Brand packs and ships<br/>like a website order]
  D --> T[Tracking shows<br/>in the member's app]
```

| Step | Who | What happens |
| --- | --- | --- |
| 1. Connect | Brand | Connects whatever it already sells from: a Shopify or WooCommerce app, its order system, our Brand API for a custom site, or the brand console if it has no tech team. About an hour of the brand's time on a supported system. |
| 2. List | Brand, with us | Picks which products to list and sets the member price, lower than its market price. |
| 3. Browse | Member | Signs in to peakst8 or FTW and sees the member price. Non-members never see it. |
| 4. Buy | Member | Pays upfront through Razorpay. We check stock live before taking payment. |
| 5. Ship | Brand | The order arrives in the brand's own system. It packs, invoices and ships it like a website order. |
| 6. Track | Member | Tracking, delivery, returns and refunds show in the app. We answer the member first. |

## V2: steps become coins, coins become products

```mermaid
flowchart TD
  W[Member connects<br/>a wearable] --> T[Steps are tracked]
  T --> R[Earning rule<br/>steps → coins]
  R --> Wa[Coins in the<br/>member's wallet]
  Wa --> Rd[Member redeems coins<br/>for a brand reward]
  Rd --> X[Each brand sets its own rate<br/>coins → product]
  X --> O[Order goes to the brand<br/>through the V1 store]
```

**Track.** The member connects their wearable, and we count the steps they take. We start with steps only. Other kinds of movement come later.

**Earn.** A predefined rule turns steps into coins, the platform currency. The rule can change from brand to brand, for example when a brand sponsors a challenge.

**Redeem.** Coins are spent on brand products. Each brand sets its own rate, so one coin is worth a different amount at each brand:

| Reward | Coins (example) |
| --- | --- |
| 1 SuperYou bar | 100 |
| A ticket to the London Marathon | 1,00,000 |

**Map to rupees.** Behind every rate is a rupee value. The coins a product costs equal its rupee price divided by what one coin is worth at that brand. That rupee value tells us what the brand funds, what we settle and what each coin costs us.

What V2 adds to V1:

| Piece | What it does |
| --- | --- |
| Wearable connection | Reads the member's steps |
| Earning rules | Turn steps into coins; can differ per brand |
| Wallet | Coins earned, spent and expired, per member |
| Brand rate card | Coins per product, and the rupee value behind each coin |
| Checkout | Pays with coins, rupees, or both |

Health data stays in the activity system. Brands only see that a member redeemed coins, never their steps.

## What's in this repo

| Read | For | What it covers |
| --- | --- | --- |
| [Brand pipeline](pipeline.md) | Everyone | Every brand we can talk to, its stage, owner and next step |
| [Platform design](docs/platform-design.md) | Harsha and the build team | How to build for any brand system and the whole brand lifecycle; V2 coin ledger; build sequence |
| [What the specs don't cover yet](docs/gaps.md) | Arvind, Harsha, Sameer | 18 flagged gaps, five of which block the pilot |
| [Shared commerce tech spec](docs/shared-commerce-tech-spec.md) | Build team | The single API, money flow, build plan |
| [Brand integration tech spec](docs/brand-integration-spec.md) | Build team | How one brand plugs in: products, stock, orders, support, returns, onboarding |

## Status

These are working drafts from December 2026. Dates, rates and owners are proposals until both teams confirm them.
