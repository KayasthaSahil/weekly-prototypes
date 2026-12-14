# Weekly Brief, 2026-12-15

**Winner: Small Indian online sellers lose money on fake or wrong returns and cannot prove it well enough to win the claim.**

**Evidence limits:** Moderate to thin. The seller quotes are short excerpts returned by search; the Reddit pages themselves would not open, so I have no confirmed dates, and some are probably older than 30 days. Most "how claims fail" detail comes from a company that sells a fix. I found no user reviews of the existing tools. No usable wildcard turned up this week.

**Repo check:** Repo reachable. Past winners (agent PR review, runaway agent spend, agent rule-file rot) are all coding-agent problems, so this week's pick moves away from them. **Rising signal:** MCP connection trouble, a runner-up on 12-08, is back as the sign-in problem below. India small business was thin in all three earlier briefs; this is the first week with sellers complaining in their own words.

## 1. Problem
A seller ships an item. A different, used or worthless item comes back, or a return is claimed falsely. The seller has to prove what was sent and what came back. Who hurts: solo and small sellers on Meesho, Flipkart and Amazon. When: on each bad return. How badly: they lose the goods, and often the claim too.

Quotes:
- "I'm a handmade artist selling our jewellery on Meesho, and honestly, these wrong returns are getting out of hand now." ([r/EcommerceIndia](https://www.reddit.com/r/EcommerceIndia/comments/1xu3g27/meesho_sellers_how_are_you_dealing_with_fake/))
- "I recently started selling men's kurtas on Meesho, but I am facing a serious issue with returns. Instead of receiving my original product back..." ([r/IndiaBusiness](https://www.reddit.com/r/IndiaBusiness/comments/1rxsog6/wrong_return_items_on_meesho_anyone_else_facing/))
- "I used to these fake returns so i started video recording all my products during packaging so it will easier when raising..." The thread title asks what legal action to take after rejected claims. ([r/LegalAdviceIndia](https://www.reddit.com/r/LegalAdviceIndia/comments/1q7e7nq/what_legal_action_i_can_take_against_meesho_for/))

Amazon's India seller forum also has a thread saying SAFE-T claims on some returns need packing and unboxing video ([excerpt](https://sellercentral.amazon.in/seller-forums/discussions/t/e16b3432-a47d-4699-8433-0fdded84949a)). Buyers complain about the reverse case too ([example](https://www.reddit.com/r/LegalAdviceIndia/comments/1teo59j/received_wrong_product_from_meesho_pickup_agents/)).

## 2. Why current tools fail
This space is **not empty**.
- **[TrackVid](https://trackvid.in/):** records packing, links video to order and AWB, files claims on Meesho, Flipkart, Myntra, AJIO and others, and has an Android app. It claims 1,100+ sellers. Misses: Amazon claim filing is "in build", the home page shows no price (it pushes a demo), and the main setup is a station camera. Its 85-90% win rate is its own figure and assumes the full procedure is followed.
- **[PackCapture](https://packcapture.com/):** video by order ID, from $60 a month. Priced in dollars, and I saw no Indian marketplace claim filing.
- **[PackProof](https://apps.shopify.com/packproof-packing-video-record):** free, but Shopify only, no reviews.
- **Also seen, not checked:** [vAudit](https://vaudit.ai/packing-video-recorder-for-health-and-wellness-products/), [Robnu](https://robnu.com/features/vms-video-proof), [Packing Recorder](https://apps.microsoft.com/detail/9nmsv5656nvv).
- **DIY phone or CCTV video:** TrackVid's [own article](https://trackvid.in/blogs/why-ecommerce-claims-get-rejected-india.html) says claims fail when footage is not tied to the order, only photos are sent, IDs are missing, or the claim window has passed.

The likely gap: a cheap, self-serve, Hindi/Hinglish option for a one-person seller, and help after a rejection. I have not confirmed that sellers lack this.

## 3. Three ways to solve it

### A. Phone evidence recorder
**Idea:** Scan the shipping label, record packing; scan again when a return arrives, record opening. It builds the claim bundle and counts down the deadline.
**For:** Sellers doing under 20 orders a day with only a phone.
**Architecture:** Android app or PWA, barcode scan, offline queue, upload to S3, Spring Boot API, Postgres. Flow: scan, record, hash and timestamp, upload, bundle per marketplace.
**Hard part:** Video upload and storage cost on cheap data plans.
**Verdict:** Easy to build, but closest to TrackVid.

### B. WhatsApp claim-appeal helper (no recording)
**Idea:** The seller forwards the rejection message, video and label. The bot says what evidence is missing and drafts the appeal or grievance.
**For:** Sellers whose claim was already rejected.
**Architecture:** WhatsApp Business API, Python and LangChain, a hand-written rule checklist per marketplace, a vision model for video frames and labels, Postgres. Flow: forward, extract IDs, check rules, gap list, draft, deadline reminder.
**Hard part:** Keeping marketplace rules correct, and honestly saying when a claim cannot be won.
**Verdict:** Cheapest way to learn why claims really fail.

### C. Return-loss finder from reports
**Idea:** Upload marketplace return and payment reports. It lists returns never received or claimed, claims near deadline, approved claims never paid, and worst products and pincodes.
**For:** Sellers with hundreds of orders a month, or their accountants.
**Architecture:** Next.js upload, Python/pandas parsers per marketplace, rules engine, Postgres. Flow: upload, normalise, reconcile, money-at-risk list. No video.
**Hard part:** Report formats differ and change. I did not check existing reconciliation tools.
**Verdict:** Different buyer and possibly clearer payback, but unresearched.

## 4. Recommendation
Start with **B**, run by hand for 10 sellers before writing much code. If most losses are from missing video, build a slim A. If they come from missed deadlines, build C.

**Biggest risk:** Marketplaces may reject claims even with good evidence, so no tool changes the result. TrackVid already covers the main workflow.

## Scores (1-5, my judgment)
| Problem | Pain | Gap | Buildable in 4 weeks | Skills fit | Total |
|---|---|---|---|---|---|
| Seller fake-return claims (India) | 5 | 3 | 4 | 3 | 15 |
| MCP sign-ins expiring | 4 | 2 | 4 | 5 | 15 |
| Agents repeating actions on retry | 3 | 2 | 4 | 5 | 14 |

The first two tie. I chose sellers because the loss is money and MCP sign-in bugs are likely to be fixed by the vendors. If you want to stay in developer tools, take MCP.

## Runner-ups
1. **MCP sign-ins keep expiring** (strong evidence): "Users lose access to every remote data source several times a day" ([copilot-cli #5651](https://github.com/github/copilot-cli/issues/5651), Dec 2 2026; also [claude-code #65036](https://github.com/anthropics/claude-code/issues/65036), [#95113](https://github.com/anthropics/claude-code/issues/95113), [LibreChat #16011](https://github.com/LibreChat-AI/LibreChat/issues/16011)). Gateways such as Nango and Arcade already handle token refresh ([comparison](https://manveerc.substack.com/p/best-mcp-gateways)).
2. **Agents send the same email or charge twice after a retry** (thin): many how-to posts, few real incident reports ([example](https://dev.to/dekita/your-ai-agent-retried-the-tool-call-the-first-one-had-already-succeeded-b3c)).

**Watch:** From 23 December, many UPI merchant disputes are routed to the bank that signed up the shop ([Gadgets Now](https://gadgetsnow.indiatimes.com/tech-news/how-indian-shoppers-can-dispute-excess-charges-on-upi-payments/articleshow/136150234.cms)). Worth checking for merchant complaints in January.
