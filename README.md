# Is the viral app pro plan Worth It? Current Pricing, Real Limits, Credit Math, and When Ultra Is the Smarter Buy

Short answer: the current Pro plan is the right entry point for a small team running one creator campaign at a time — provided you can live with 15 active creator records, 1,000 tracked videos, three seats, and automatic refreshes twice a day. It already includes API access, webhooks, the MCP server, and video downloads, which is why so many older reviews misrepresent what you get.

**Disclosure up front:** the links to viral.app in this article are affiliate links. If you subscribe through them, I earn a commission at no extra cost to you. I'm recommending Pro where the numbers justify it — and pointing you to Ultra or away from annual billing where the fine print cuts against you, because a plan you refund helps neither of us.

If you already know Pro fits, you can start it on monthly billing (which carries a trial, unlike annual billing) here: [👉 Check out viral.app Pro with a monthly plan](https://viral.app/?atp=PXPhZ1).

## Current viral.app plans at a glance

Viral.app currently sells three self-serve plans — Pro, Ultra, and Scale — plus custom Enterprise agreements. Prices below come from viral.app's official billing documentation (last modified December 11, 2026). All paid plans are flat per workspace, not per user, though team seat caps apply.

| Plan | Price & billing cycle | Key limits & main differences | Purchase link |
| --- | --- | --- | --- |
| **Pro** | **$199/mo** monthly<br>**$139/mo** billed yearly ($1,668/yr) | 1,000 tracked videos · 15 active creators · 1 live job · 30 invites/day · 3 seats · 20,000 credits/mo · 2 daily syncs (every 12 hrs) · API, webhooks & MCP included | [ Get viral.app Pro](https://viral.app/?atp=PXPhZ1) |
| **Ultra** | **$399/mo** monthly<br>**$279/mo** billed yearly ($3,348/yr) | Everything in Pro, plus 5,000 tracked videos · 100 active creators · 2 live jobs · 100 invites/day · 10 seats · 40,000 credits/mo · 3 daily syncs (every 8 hrs) · on-demand refresh · shared links · historical data retention · priority support | [ Get viral.app Ultra](https://viral.app/?atp=PXPhZ1) |
| **Scale** | **$599/mo** monthly<br>**$419/mo** billed yearly ($5,028/yr) | Everything in Ultra, plus 20,000 tracked videos · unlimited active creators · 3 live jobs · 500 invites/day · unlimited seats · 60,000 credits/mo · custom sync schedules · highest refresh queue priority · WhatsApp founder support | [ Get viral.app Scale](https://viral.app/?atp=PXPhZ1) |
| **Enterprise** | Custom quote (annual/monthly terms set per deal) | Hourly data refreshes · unlimited creators and tracking per third-party listings · live-job and invite limits set per contract · custom integrations, workflows, support and onboarding · no self-serve Switch Plan | [ Ask viral.app about Enterprise](https://viral.app/?atp=PXPhZ1) |

Annual billing saves $60 a month on Pro ($720 a year, just over 30%), and a similar ~30% on Ultra and Scale. There is no free plan.

Before you pick yearly to save that $720, read the next two sections. The refund and trial rules differ sharply between billing cycles, and Pro's limits have a few non-obvious traps.

## What Pro's limits actually mean in daily use

Most summaries copy the limit numbers and stop. How viral.app counts them is what determines whether you hit a wall in month one.

| Pro metric | Official limit | What catches people off guard |
| --- | --- | --- |
| Active creators | 15 | Every unarchived creator record counts — even if they were only added to your roster, haven't been hired, aren't on a campaign, and have no tracked social account. Archiving records you aren't using is the only way to free capacity. |
| Live job listings | 1 | Drafts never count against the limit. Pausing a live job frees its slot immediately. If you pause a job, resuming it requires being under the limit. |
| Applicants | Unlimited | Applications are never capped on any plan. Your marketplace listing can receive 300 applications on Pro; only the creators you accept into Creator Hub count toward the 15 active creator cap. |
| Creator invites | 30 per day | This is a workspace-wide quota per **UTC day**, resetting at 00:00 UTC — not 30 per job and not a rolling 24 hours. AI match lists themselves are uncapped; you only spend quota when you send an invite. |
| Tracked videos | 1,000 | Tracked accounts are listed as unlimited, but video tracking draws on plan capacity. Individually tracked videos count toward this meter, so 1,000 videos is the practical ceiling to plan around. |
| Team seats | 3 | Creators never take up a seat. Seats are only for teammates logging into your workspace for tracking, analytics, Creator Hub, billing, or API settings. |
| Daily syncs | 2 (every 12 hours) | Sync timing is automatic on Pro. You cannot pin syncs to specific hours — custom sync schedules are a Scale feature. |

The 15-active-creator cap is the tightest constraint for agencies. If you manage three clients with eight creators each, you already have 24 active records on your books. Even if only five of them are live on a campaign this week, Pro won't hold them all unless you archive the rest.

## Pro credits: 20,000 sounds like a lot until you do the math

Pro includes 20,000 extra credits per month. Scheduled tracking never spends credits — those 20,000 are strictly for metered extras that all draw from **one shared balance**.

Here is what each action costs, and roughly what an entire month's Pro credit allowance would buy if you spent it on nothing else:

- **Video downloads:** 3 credits per download (1 credit if no file is available; stored and cached files are free). All 20,000 credits equals about **6,666 downloads**.
- **AI tagging (AI rules):** 11 credits per evaluated video, with cached evaluations free. Spent entirely here, your allowance covers about **1,818 videos**.
- **`/api/v1/live` API requests and MCP live lookups:** 3 credits per request. That's about **6,666 live lookups** — note that standard API access is included, but *live* lookups are metered.
- **Copilot video analysis:** 11 credits per analyzed video, or about **1,818 analyses** on its own.
- **Copilot chat:** metered per turn based on model usage, with no fixed per-turn credit number published.
- **On-demand refreshes:** the credit table lists 3 credits per refreshed video (and 3 per tracked video for an account refresh, rounded up per account), but on-demand refresh itself is documented as an Ultra/Scale capability. Don't buy Pro assuming you can hit "refresh now" whenever a campaign goes live just because the credit table mentions it.

A realistic mixed month makes the shared pool clear: analyzing 500 videos in Copilot (5,500 credits) and tagging 1,000 videos with AI rules (11,000 credits) already eats 16,500 of your 20,000 credits, leaving 3,500 credits — roughly 1,166 downloads or live lookups. Yearly plans receive 12 times the monthly credit amount for the year (240,000 credits on Pro), rather than the monthly amount resetting in the same way — verify how your annual credit balance is granted on the Subscription page if your usage is front-loaded.

## What Pro does not include

These are the gaps most likely to make someone upgrade — or refund within 14 days.

**No shared links.** This is the biggest one for agencies. Shared links give clients or external partners a live, read-only view of your Analytics Overview, Videos or Accounts table, Creator Hub overview, or a specific campaign without needing a seat. They are included with **all Ultra plans and above, and not Pro**. On Pro, anyone outside your workspace who needs to see a dashboard must either take one of your three seats (or an extra paid seat) or receive a static export.

**No on-demand refresh or historical data retention.** Ultra adds on-demand refresh, faster automatic syncs every 8 hours instead of 12, and historical data retention. If your workflow depends on pulling fresh numbers right before a client call, or analyzing older campaign history inside the platform, Pro will feel restrictive quickly.

**Standard support, not priority support.** Pro includes live support. Viral.app's billing doc also notes that the private Slack channel (one per workspace, opened by an owner or admin from the support dialog) is available on every plan except Basic — including trials. What Ultra adds is priority support, which moves your requests to the front of the queue. Be aware that viral.app explicitly states priority support comes with no fixed reply-time guarantee.

**Creator payout fees are separate.** Your subscription never caps how much you can pay creators, and payouts carry a separate per-payout provider fee. Product listings put this payout fee at 3%, though the billing doc itself only confirms that the fee applies per payout separately from your subscription without restating the percentage. Confirm the exact payout fee on the payout page before budgeting a large campaign — on $10,000 of monthly creator payouts, a 3% fee is another $300 on top of your plan.

## Monthly trial vs. annual billing: how to test Pro without risking $1,668

Annual plans have **no trial**. They charge the full $1,668 upfront at checkout. What they do include is a **14-day money-back guarantee**: email support@viral.app within 14 days and support processes the refund.

Monthly billing is the way to try Pro first. Third-party listings (SoftwareAdvice) advertise a 14-day free trial on monthly plans, while viral.app's own billing doc confirms a monthly trial exists without stating its exact length — check the number of trial days displayed at checkout before entering your card.

One billing trap to avoid: if you start a monthly trial and click **Switch Billing Cycle** in the Subscription Menu to move to yearly, that **immediately ends your trial and charges you for the full year right away**. You still keep the 14-day money-back guarantee on that charge, but you won't get free trial days afterward. Stay on the trial until you've genuinely tested tracking, credit burn, and creator limits, and only switch once you're sure.

If you do decide Pro works after testing, you can subscribe directly here: [👉 Start your viral.app Pro subscription](https://viral.app/?atp=PXPhZ1).

## When to stay on Pro with extra seats instead of upgrading to Ultra

Pro and Ultra both let you buy extra team seats. Each extra seat costs **$15/month on monthly billing**, or **$120/year on a yearly plan** (equivalent to $10/month).

Because Pro's base price is half of Ultra's, seat math sometimes favors Pro — and sometimes hides the real reason you need Ultra. Here is the monthly-billed comparison:

- **5 users on Pro:** $199 + (2 × $15) = **$229/month**. Ultra would be $399. Pro saves $170 a month.
- **10 users on Pro:** $199 + (7 × $15) = **$304/month**. Ultra is $399. Pro is still $95 cheaper if you don't need Ultra's other features.
- **On yearly billing (base monthly equivalent plus annual seats):** 5 users on Pro costs $139 + $20 = **$159/month equivalent**, versus $279/month equivalent for 5 users on Ultra.

Extra seats only solve headcount. Choose Ultra anyway if you need any of the following, because Pro cannot be patched into having them:

- Shared links for clients or external partners
- On-demand refresh or 8-hour automatic refresh
- More than 15 active creator records or more than 1,000 tracked videos
- A second live marketplace job at the same time (plus 100 daily invites instead of 30)
- Historical data retention

And move to Scale ($599/month or $419/month billed yearly) if you need custom sync schedules, unlimited active creators and seats, 20,000 tracked videos, or WhatsApp founder support.

Why older articles quote $99 for Pro (and why legacy plans matter)

If you searched around before landing here, you probably saw Pro listed at $99/month with one seat, 10 active creators, 10,000 credits, and no API access (with API access supposedly gated behind Ultra). Those numbers are outdated.

In **November 2026**, viral.app changed its plans and pricing. Current Pro jumped to $199/month ($139/month annual), gained video downloads, additional sync slots (two daily syncs now), and API access, and moved to 3 seats, 15 active creators, and 20,000 monthly credits. Third-party review pages written in September and October 2026 are describing the old plan.

Customers who bought before that change keep a **Legacy Plan** badge on their Subscription page, and viral.app does not change their price, limits, or sync schedule when current plans change. A legacy Pro plan specifically does **not** get the November 2026 additions — no video downloads, extra sync slots, or API access. Owners and admins on legacy plans may see a limited-time upgrade offer on their dashboard (open for 7 days from when anyone in the workspace first sees it, with certain eligibility exclusions). That does not affect new buyers today, but it explains why forum comments from early users describe a completely different Pro product.

## The cancellation rule you should know before entering card details

Viral.app ties cancellation to creator payouts. You **cannot cancel your subscription while you still owe creators money**. The cancellation dialog will list what you need to settle first:

- Due payouts
- Payouts waiting for your approval on Talentir
- Payouts that expired on Talentir before you approved them

If creator assignments extend past the end of your billing period, you also have to confirm ending them. The good news is that even after canceling — or if you ever end up without an active subscription — you can still pay what's due and approve payouts on Talentir. The app shows a "Settle your payouts first" prompt for exactly this.

When you do cancel, your job listings leave the marketplace immediately, though they keep their status and come back if you resubscribe before or after. Until your paid period ends, clicking **Reactivate Subscription** on the Subscription page keeps your plan and restores your jobs. Once the period actually ends without renewal, scheduled syncs stop, so views, pacing, and estimates stop updating.

If you want to hand billing over to a finance lead or business partner later, don't just share logins: transfer workspace ownership in Members. Billing then goes to the new owner's email, you stay on as an Admin, and you must sign in again. Ownership transfer isn't available if you own multiple workspaces with active subscriptions or if the new owner has ever had their own viral.app subscription (even a canceled one) — in those cases, support has to handle it.

## Bottom line: who should buy Pro today

Buy Pro on monthly billing first if you match this profile:

- You have up to 3 internal users (or a bit more if you don't mind $15 per extra seat).
- You actively work with 15 or fewer creator records at a time, or you're disciplined about archiving inactive ones.
- You run one live marketplace job at a time and don't mind 30 invites per UTC day.
- You track 1,000 videos or fewer and are fine checking numbers on a 12-hour sync cycle.
- You want API access, webhooks, the MCP server, video downloads, and Copilot built in from the lowest current tier.

Skip straight to Ultra ($399/month or $279/month billed yearly) if you manage clients who need shared read-only links, need to refresh data on demand, or expect to exceed 15 active creators quickly. Jumping from Pro to Ultra later costs you $200/month more — which is still cheaper than paying for two plans or scrambling mid-campaign because external reporting is blocked.

To try Pro with the monthly trial and 14-day money-back safety net on annual, start here: [👉 Get started with the viral app pro plan on viral.app](https://viral.app/?atp=PXPhZ1).
