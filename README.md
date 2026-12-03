# AI lead qualification agent: what it automates, how it differs from lead scoring, and what CloseBot actually costs

An AI lead qualification agent scores a lead against the signals around it, then acts on that score: routes it to a rep, drafts or sends the first email, calls it, or books a meeting. What separates it from the scoring rules already sitting in your CRM is that the number keeps moving. A rule-based model sets a score when the record is created and rarely revisits it. An agent re-scores as new signals land, and adjusts its thresholds when a 70-point lead closes and a 90-point lead goes cold.

That capability ships in three shapes, and they are not interchangeable: scoring built into a CRM (Salesforce, Microsoft Dynamics 365), voice agents that dial (Bland), and conversational agents that qualify inside chat (Sendwo, Patagon, CloseBot). What follows covers how to tell which shape fits your lead flow, what CloseBot charges per message and where the cost that isn't on the plans page sits, and the checklist to run before you switch anything on.

> **Quick verdict.** If leads arrive as chat or DMs and HubSpot or HighLevel already holds your pipeline, CloseBot is the shortest route: a free plan capped at 100 messages a month, paid Business plans that include 500, and an Agency tier with rebilling built in for client work. If your leads are phone-first, or nothing writes back to a CRM, an agent adds a step rather than removing one.
>
> 👉 [See CloseBot's Free, Business and Agency plans](https://closebot.com/plans?fpr=li87)

## CloseBot plans: what each tier includes and how you get billed

CloseBot sells three plan types. Free is aimed at small businesses running low volume with little complexity. Business is the standard tier. Agency exists for people building done-for-you AI agent services and reselling them, which is why the plans page leads with rebilling and white labeling rather than with lead scoring features.

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| Free | 100 messages a month included; $0.08 per message above the cap; built for low-volume, low-complexity use | $0 | Monthly, pay-as-you-go overage | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | 500 messages included on any paid business plan; message costs covered unless you go over; raise the monthly ceiling to unlock bulk pricing; overage billed at 2x the per-message rate from your wallet | Monthly fee set by the ceiling you choose | Monthly | [Open a Business plan](https://app.closebot.com/a?fpr=li87) |
| Agency | Rebilling and white labeling for client accounts; flat per-message rate you mark up however you bill | $0.012 per message (the help center still lists $0.006, so confirm the live number in-app) | Monthly | [See the Agency plan](https://closebot.com/plans?fpr=li87) |

Two things about that table are worth slowing down for.

The first is that CloseBot doesn't publish one flat monthly figure for paid plans. It publishes message economics: a ceiling you pick, bulk pricing that improves as the ceiling rises, and 2x overage drawn from a wallet when you blow through it. So the number you budget isn't a plan price, it's your monthly conversation volume times the rate at your ceiling. Estimate the volume first, then read the checkout figure for that ceiling.

The second is the gap between the two published agency rates. The plans page states $0.012 per message for agencies; the help documentation still states $0.006. One of those is stale. Confirm which before you model margin on resold messages, because at scale the difference is your entire markup.

Business plans don't carry an extra per-message charge while you stay under the ceiling. That matters more than it sounds: on a per-message model, a chatty qualification flow that asks six follow-up questions costs six times what a two-question flow costs. Writing tighter prompts is a pricing decision, not just a UX one.

## The cost that isn't on the plans page

CloseBot V2 runs on your own API keys for Anthropic or OpenAI. Your token spend goes to those providers directly, and the message fee doesn't cover any of it. Budget for two bills, not one.

The Agent Node changes the arithmetic further. Normally one message equals one segment. Unlock the Agent Node with the larger instruction and tool allowance, and you're billed token costs instead, which means a single message can consume more than one segment. Heavy Agent Node use will cost more than your message count suggests.

Knowledge library storage is billed on the actual text size of what you upload, not on file size, so a video costs you only its transcript. For scale: 1MB of text is roughly 1,000 pages.

There are no refunds. What you get instead is a free plan and a 7-day trial on any paid plan before the first charge, which is enough time to run your real qualification flow against real leads and see what a month of it would cost.

## Traditional lead scoring vs an AI qualification agent

This is the comparison most vendor pages blur. The six dimensions below are the ones that change how you staff and budget the thing.

| Dimension | Traditional lead scoring | AI lead qualification |
| --- | --- | --- |
| Data sources | CRM fields and form data | Behavioral, firmographic, intent and engagement signals |
| Score updates | Set at creation, updated manually | Updated continuously as new signals arrive |
| Scalability | Needs manual review at high volume | Handles high volume without added review time |
| Personalization | Same rules for every lead | Scores adapt to individual buying patterns |
| Accuracy over time | Slips as buyer behavior changes | Improves as the model learns from conversion outcomes |
| Setup and upkeep | Rules setup, periodic manual tuning | Initial configuration, then the model retrains automatically |

The accuracy row is the one that decides whether this is worth paying for. A rules model encodes what your team believed about good leads at the moment the rules were written. An agent records that a lead scored 70 and closed, or scored 90 and vanished, and adjusts the next prediction. That feedback loop is also why "set it and forget it" is the wrong operating model: the model learns from outcomes, and if your outcomes change, someone still has to check the scores against reality.

Underneath all of this sit three data layers: firmographic (company size, industry), behavioral (pages viewed, emails opened, replies), and past results (which leads actually became revenue). Intent signals and approved third-party data add context on top. An agent can only score what it can see, which is the single most common reason a deployment underperforms.

## Three shapes of agent, and how far each goes on its own

The word "agent" hides wildly different levels of autonomy. This is the part worth reading twice before you compare quotes.

| Product | Where it touches leads | How much it does alone | How it's billed |
| --- | --- | --- | --- |
| Salesforce Sales Cloud (Hunter, on Agentforce) | CRM records plus email outreach | Finds and ranks accounts and contacts, personalizes outreach, prepares follow-ups, creates and updates opportunities, all inside the permissions and approvals you set | AI scoring may be included in some editions; agents are often priced by usage |
| Microsoft Dynamics 365 Sales Qualification Agent | Email, on assigned leads | Research-only mode drafts the first email but never sends it and skips BANT entirely; Research and engage mode sends, follows up, runs BANT, detects positive intent and disqualifies | Prepaid capacity or pay-as-you-go capacity on your tenant |
| Bland | Phone calls | Dials on a webhook trigger, scores answers against your rubric in real time, warm-transfers with the transcript or books straight into a calendar | Not published |
| Patagon | Web chat | Qualifies, produces a 0–100 quality score, writes CRM fields, routes to a rep; meeting booking currently works by sharing your calendar link | Not published |
| Sendwo | WhatsApp, Instagram, Messenger, Telegram, web chat | Frontline, Sales and Booking agents hand conversations to each other and to humans, with scores written to custom fields | Not published |

The Microsoft and Salesforce rows are the ones people assume are equivalent. They aren't. Microsoft's Research-only mode is a research assistant: it evaluates fit against your target customer profile and generates an opening email, and a seller decides whether to send it. It doesn't judge purchase intent and doesn't touch BANT. Salesforce's Hunter will run outreach on its own, within approvals, and keeps working an account over weeks rather than handing back a score.

Patagon's page title promises auto-booking. The FAQ on the same page says direct calendar API integrations are still in development and that the agent shares your calendar link in chat today. Plan around the FAQ, not the headline.

## Where CloseBot sits in that picture

CloseBot describes itself as conversation AI only, which is a narrower claim than the CRM-embedded agents make and a more specific one than the generalists make. Two native integrations are named: HubSpot and HighLevel. Everything else, in practice, runs through the conversation layer and the CRM fields you map into it.

The mechanics that show up repeatedly in third-party reviews are the flow builder and the debugging panel. The builder gives node-level control over what the bot does at each step, and the debugging panel lets you test a flow before it goes live. Reviewers also single out running one bot across multiple subaccounts without deploying separate instances, and automatic custom field updates inside HighLevel.

What reviewers complain about is worth as much attention. Recurring points across G2 and SoftwareFinder reviews: a learning curve at setup, with at least one reviewer wishing for more done-with-you onboarding; reporting and attribution, specifically the difficulty of splitting bookings between the bot and the human team; an occasional "lost in space" error; and implementation friction with legacy systems and GoHighLevel API changes. One reviewer credits the bot with saving their support team 2–3 hours a day and estimates about 2% of responses need revision.

The company's own numbers on its plans page are 1M+ booked appointments across industries and 1,000+ agencies using the product. Both are company claims, not audited figures.

Where this lands: CloseBot is a fit when qualification happens in text, your CRM is HubSpot or HighLevel, and you want control over conversation logic rather than a black-box score. If your qualification happens on the phone, that's a different product category.

## Before you switch it on: six steps and six numbers

1. Write down your ideal customer profile: company size, industry, job title. Then list the behaviors that usually precede a purchase, such as pricing-page visits, content downloads, email opens.
2. Audit and connect the data sources. CRM, marketing automation, web analytics and email all need to feed the model. Fill the gaps before you launch, not after.
3. Choose the approach: scoring inside your CRM, a standalone scoring tool, or an agent that qualifies through conversation.
4. Set thresholds and routing rules in writing: which scores go straight to a rep, which enter nurture, which get agent-led outreach.
5. Agree with sales on what "qualified" means and when handoff happens. Great leads die in that gap.
6. Check scores against real outcomes at least quarterly. High scores that don't convert mean the thresholds are wrong.

The six numbers to track: lead score accuracy, MQL-to-SQL conversion rate, time to first contact, cost per qualified lead, sales acceptance rate, and pipeline velocity. Cost per qualified lead is the one to use when comparing vendors, because capacity-based billing, per-message billing and per-usage agent billing can't be lined up by monthly sticker price.

On timing: it depends on how clean your data is. If CRM, analytics and email already talk to each other, scoring starts quickly. If you're stitching sources together first, expect a longer runway. Either way, plan on roughly a quarter of real results before you start fine-tuning thresholds.

👉 [Check the current per-message rates before you pick a ceiling](https://closebot.com/plans?fpr=li87)

## Reading vendor numbers without being fooled

Every figure below is vendor-reported. None has been independently audited, and each has a specific denominator that changes what it means.

- **92%** of salespeople using AI agents say the agents help their prospecting, per Salesforce's State of Sales report. Self-selected respondents, self-reported benefit.
- **34%** is the reduction in prospect research time sellers expect from AI agents, from the same report. Expected, not measured.
- **18.7%** is Kin Insurance's lift in qualified transfer rate over human agents, as reported by Bland. A relative improvement, not an absolute conversion rate.
- **70.5%** is the transfer rate per conversation at Kin, across 7,802 qualified leads. The denominator is conversations, not leads.
- **200%** higher conversion than human agents on qualification calls at MyPlanAdvocate, in Bland's wording.
- **$40M+** added by one unnamed customer over five months through automated qualification. No calculation or customer name is published.

Read the first two as directional and the last four as case studies with undisclosed methodology. None of them tell you what your own cost per qualified lead will be.

## When an agent is the wrong purchase

Three situations where you should fix something else first.

Leads arrive a handful per week. At single-digit weekly volume, an agent's fixed costs and setup time exceed any triage benefit. Answer them yourself, faster.

There's no CRM, or the CRM is a mess. An agent writes scores and summaries back to records. If those records are duplicated, half-empty or split across three tools, you're automating the propagation of bad data. Clean the fields and the routing rules first; that work is free and it's most of the benefit.

The deal size can't absorb the follow-up. If your average contract is small enough that a human can't afford a second touch, an agent handling the first round may still pay off. If it's small enough that the whole qualification step is one form and one email, you don't have a qualification problem.

## FAQ

**Will an AI agent replace my reps' judgment?** Microsoft is explicit that its Sales Qualification Agent doesn't replace judgment or decision-making, and its Research-only mode won't even send the email it drafts. Salesforce's Hunter runs inside approvals you define. The honest framing: agents remove the sorting work, and a person still owns the call on who gets pursued.

**How long before it's working?** Give it about a quarter of real results before adjusting thresholds. Setup time depends almost entirely on data readiness, not on the tool.

**Do I need a data team?** You need your CRM, analytics and email feeding the same model. Whether that takes an afternoon or a month depends on what you already have connected.

**Does a voice agent have to say it's an AI?** With Bland, disclosure is configurable, and you'd turn it on where your brand or your regulators require it. Check the same question with any vendor before you deploy.

**What should I check on security?** Bland self-hosts its models and publishes SOC 2 Type II and self-attested PCI DSS, with tamper-resistant audit trails and configurable retention. For CloseBot, ask for the current compliance documentation directly rather than assuming parity with another vendor.

**Can I get a refund?** CloseBot doesn't offer refunds. Use the free plan or the 7-day trial on a paid plan to test with your own leads before the first charge.

## Picking between them

Match the tool to where the lead actually lands, not to the feature list.

- Leads land in chat or DMs, CRM is HubSpot or HighLevel, and you want to control the conversation logic: CloseBot, starting free and moving to Business once you clear 100 messages a month.
- You're reselling AI services to clients and need rebilling and white labeling: CloseBot's Agency plan, after confirming whether the live per-message rate is $0.012 or $0.006.
- Leads are phone-first and speed to first contact is the bottleneck: a voice agent.
- You live inside Dynamics 365 and want research support without autonomous outreach: Microsoft's Research-only mode.
- You live inside Sales Cloud and want outreach handled end to end inside your approvals: Hunter.

Two things to confirm before you enter a card number. First, your expected monthly message volume, because on CloseBot that number, not a plan tier, sets your bill. Second, whether you have API keys and a token budget for Anthropic or OpenAI, since those costs sit outside the subscription and scale with how much reasoning your flows do.

👉 [Compare CloseBot's plans and start with the free tier](https://app.closebot.com/a?fpr=li87)
