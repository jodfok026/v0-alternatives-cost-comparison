# v0 alternatives: what each one costs per year, what you can actually export, and how far Bolt's 1M free tokens goes (Bolt, Lovable, Replit and Base44 compared)

Bolt is the one to try first if the code has to end up on your own machine. The free plan gives you 1 million tokens a month, capped at 300,000 a day. Pro costs $25 a month, or $18 a month if you pay for a year. A ZIP of the project downloads at any time, and the folder runs locally with `npm install && npm run dev`.

v0 now starts new users on Plus at $30 per user per month, after the $20 Premium plan was closed to new sign-ups. Add a database and v0 sends you to the Vercel Marketplace to open a separate account with Neon, Supabase, Upstash or Vercel Blob.

This piece covers the full Bolt plan table, four concrete reasons people go looking for v0 alternatives, a 12-month cost comparison that accounts for per-seat pricing, and three Bolt limitations you should price in before paying.

> **Quick verdict**
> - Want the fastest route from a sentence to a full-stack app you can download: **Bolt Pro**, $25/month or $18/month billed yearly. 👉 [See Bolt's current plans and free token allowance](https://bolt.cello.so/1jCAVtlxjfe)
> - Want hosting, auth and database bundled and managed for you: **Lovable Pro**, $25/month.
> - Cheapest managed app with a database included: **Base44 Starter**, $16/month billed yearly, but the app keeps running on Base44.
> - Want an IDE, a database and hosting in one browser tab: **Replit Core**, $20/month.
> - Already shipping Next.js on Vercel with nobody outside the team governing the data: stay on **v0 Plus**, $30 per user per month.

## Bolt's plans, as listed today

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | 1M tokens/month, 300K daily cap, up to 3 collaborators, hosting to 333K requests/month, Bolt badge on published sites | $0 | Monthly reset, no rollover | [Start free](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro (monthly) | 10M tokens/month to start, no daily cap, token rollover, custom domain, Bolt branding removed, unlimited collaborators, connectors and MCPs | $25 | Monthly | [Open Pro monthly](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro (annual) | Same allowances as Pro, billed for the year | $18/month ($216/year) | Annual | [Open Pro annual](https://bolt.cello.so/1jCAVtlxjfe) |
| Teams | Everything in Pro plus central billing, admin controls, private npm registries, design system knowledge, priority support | $30 per member | Monthly or annual | [Open Teams](https://bolt.cello.so/1jCAVtlxjfe) |
| Enterprise | Custom token allowance, audit logs, advanced security reviews, dedicated infrastructure, data retention controls, 24/7 support | Custom | Annual contract | [Ask about Enterprise](https://bolt.cello.so/1jCAVtlxjfe) |

Those are the four tiers the pricing page currently lists. Token allowances above the entry level, add-ons and contract terms live on that page, and plan limits change, so confirm the number you are buying before you pay.

Two things stand out in that table against v0. Pro is priced per account and lists unlimited collaborators, while v0 Plus is $30 per user. And hosting is included on every Bolt plan, including Free, where v0 hands you a Vercel deployment and a separate hosting bill once you outgrow the hobby tier.

## Why people go looking for v0 alternatives

The complaints are consistent across the comparison write-ups, and most of them come down to how v0 charges and what it produces.

**Credits are dollar-denominated and every generation spends them.** Iterate on a layout ten times and you pay ten times, including for the versions you throw away. That is hard to budget when a client asks for "a few options".

**It generates one screen at a time.** Each prompt returns a component or a page. Keeping a sign-up flow, a dashboard and a settings page on the same spacing, type scale and colours is left to you, and that is exactly where multi-page projects start to drift.

**The stack is fixed.** React, Next.js, Tailwind and shadcn/ui are good defaults. If your team runs Vue, a different component library, or wants a native mobile build, the output needs translating. v0 builds web apps; its iOS app is for sending prompts from your phone, not for shipping to the App Store.

**It is a developer tool with a chat window and a code view.** Product managers and designers usually want a canvas they can look at, compare and share. v0's February 2026 update added git workflows for non-engineers and deployment protection controls, which helps, but the interface is still built around code.

Then there is the pricing move. The $20 Premium plan is being retired and is closed to new sign-ups, so a newcomer's cheapest paid option is Plus at $30 per user per month. For a two-person team that is $720 a year before you host anything.

The backend is the other structural difference. v0 has no database of its own. Neon, Supabase, Upstash and Vercel Blob arrive through the Vercel Marketplace, and each integration provisions a new account with that provider and writes the credentials into your environment variables. Stripe appears as a Marketplace integration, but v0's docs do not describe how it builds payments into an app. If your project needs auth, storage and billing tied together, you are the integration layer.

## How Bolt, Lovable, Replit, Base44 and v0 compare

| Tool | Entry paid price | Free tier | What you can export | Where the backend lives | Training on your data |
| --- | --- | --- | --- | --- | --- |
| **Bolt** | $25/mo, $18/mo yearly | 1M tokens/mo, 300K/day | ZIP of project files, anytime | Bolt Database or Supabase; Bolt Cloud handles hosting, auth, storage, edge functions | On by default; off by default only in the EU, UK and Switzerland |
| **Lovable** | $25/mo, $21/mo yearly | 5 build credits/day, 30/mo | ZIP on paid plans; one file at a time on any plan | Lovable Cloud or your own Supabase | Free and Pro may train unless you opt out, since 9 September 2026; Business and Enterprise excluded |
| **Replit** | $20/mo, $18/mo yearly | Starter plan with one published app that goes offline after 30 days; other trackers report no free plan for new sign-ups | ZIP from the file tree | Built-in PostgreSQL on Replit | Prompts used to improve models; opt-out described for Pro |
| **Base44** | $16/mo billed yearly | 25 message credits/mo, up to 5 apps | GitHub and ZIP from the Builder plan up | Base44's own backend only | All plans except Enterprise, with no opt-out setting |
| **v0** | $30 per user/mo | $5 credits/mo, 7 messages/day | Two-way GitHub sync | External: Neon, Supabase, Upstash, Vercel Blob via Marketplace | Business opts out by default |

What each is genuinely good at, beyond the table:

**Lovable** is the closest thing to a managed product. Hosting, SSL, auth and a database come with the app, it handles payments in 200+ countries, and Pro is $25 a month with 100 credits. Its hard limit: the built-in backend, AI and connectors keep running through Lovable until you replace them, so "export the ZIP" and "leave Lovable" are two different projects.

**Replit** is the only one of the five that puts an IDE, a database and monitoring in a single browser tab, and Core at $20 a month includes $20 of model credit. Busy weeks go over that. Self-hosting exists only on Enterprise, in early access, as a Docker image plus Terraform file.

**Base44**, owned by Wix since 2025 and run independently, is the cheapest managed option at $16 a month billed yearly, with a MongoDB-compatible database, Deno serverless functions, auth, connectors and scheduled jobs already wired up. Its docs describe exported code as a copy rather than a way off the platform, and Base44 does not support self-hosting. Every plan below Enterprise can be used for training with no switch to turn it off.

**v0** remains the best fit for one specific job: generating production-ready React and Next.js frontends inside a GitHub and Vercel workflow, reviewed in pull requests.

## What 12 months actually costs

| Plan | Billed monthly | Billed yearly | Year 1 | Pricing unit |
| --- | --- | --- | --- | --- |
| Bolt Pro | $25/mo | $18/mo, $216/yr | $216 to $300 | Per account |
| Lovable Pro | $25/mo | $21/mo, $252/yr | $252 to $300 | Per account |
| Replit Core | $20/mo | $18/mo, $216/yr | $216 to $240 | Per account |
| Base44 Starter | Not offered monthly | $16/mo, $192/yr | $192 | Per account, yearly only |
| v0 Plus | $30/user/mo | Not published | $360 per user | Per user |

Annual billing saves $84 a year on Bolt Pro and $48 on Lovable Pro. Base44 only sells Starter yearly, so the $192 is the whole cost, not a discount tier.

The per-seat versus per-account difference is where the totals separate. Two people on v0 Plus cost **$720 a year**. The same two people can share one Bolt Pro account, since Pro lists unlimited collaborators, for **$300 a year on monthly billing or $216 on annual**. Bolt's Teams plan at $30 per member only makes sense when you need separate seats, central billing and admin controls. 👉 [Start Bolt Pro on annual billing at $18 a month](https://bolt.cello.so/1jCAVtlxjfe)

Hosting is the line item nobody puts in these tables. v0 deploys to Vercel, where Pro is $20 a month as a platform fee including one deployment seat and $20 of usage credit, plus $20 a month for each additional seat. SAML SSO on Vercel Pro is a $300 a month add-on. Bolt includes hosting on every plan, with Free capped at about 333K requests a month and Pro at 1M.

## Three Bolt limitations to price in

**Your projects and chats may train the model unless you turn it off.** The setting is on by default and is only off by default in the EU, UK and Switzerland. If you are building anything with a client's data or an unreleased product inside it, go into account settings before the first prompt, not after.

**Bolt's docs do not say whether an app on Bolt Database keeps working after you leave.** The ZIP exports and runs, that part is documented. The managed database sitting behind it is the open question, so a project that leans on Bolt Database for auth and stored data needs a plan for that data before you commit. Connecting Supabase instead of Bolt Database is the obvious hedge if portability matters.

**Tokens burn fast under heavy iteration.** Bolt is quick from one sentence to a running full-stack app, and Pro's 10M monthly tokens go a long way when you are building forward. Rework the same feature ten times and you will feel it. Budget by iteration style, not by project count.

## Can you take the code and run it yourself?

For Bolt, yes, and the process is documented rather than implied. Download the project ZIP at any time, run `npm install && npm run dev`, and you have the app on your laptop. Projects also sync with GitHub, so an engineer can take over in a normal repo. 👉 [Download-ready projects on Bolt's Pro plan](https://bolt.cello.so/1jCAVtlxjfe)

The comparison matters here. Lovable gives you a ZIP on paid plans, but its backend, AI and connectors keep calling Lovable until you replace them with something else. Base44 calls its export a copy rather than an exit, and does not support self-hosting at all. Replit lets you export a ZIP from the file tree, but self-hosting is Enterprise-only and still in early access. Bolt is the only one of the four where "download and run it elsewhere today" is the documented default.

## FAQ

**Is v0 still worth keeping?**
Yes, if you work in the Vercel and Next.js workflow. It generates production-ready frontend code on that stack, reviews cleanly in pull requests, and deploys where your team already deploys. The $30 per user price is the problem, not the output.

**Is Bolt's free plan enough to finish something?**
Enough to find out whether the idea works. 1M tokens a month with a 300K daily cap handles a small app, a landing page or an Expo prototype. It will not survive repeated rebuilds of the same screen, and free sites carry a Bolt badge and go offline past the monthly limit.

**Is Bolt actually cheaper than v0?**
Per person, yes: $25 versus $30 a month, or $18 versus $30 on annual billing. Per team, the gap widens because v0 charges per user and Bolt Pro prices per account. Base44 Starter at $16 and Replit Core at $20 are both cheaper than Bolt if price is the only criterion.

**Can I avoid platform hosting entirely?**
With Bolt you can run the downloaded project anywhere. What is unconfirmed is whether data in Bolt Database travels with you, so if you need full independence, pair Bolt with Supabase and keep the database outside the platform.

**What about Stripe payments?**
Bolt lists Stripe as announced in private beta, so do not assume a working checkout. v0 lists Stripe as a Marketplace integration without documenting how payments get built in.

## Pick by situation, then check two things

- Need a working app and the code in your repo this week: Bolt Pro at $25, or $18 on annual billing.
- Need hosting, auth, database and payments from one vendor: Lovable Pro at $25.
- Tightest budget, no intention of touching code: Base44 Starter at $16 billed yearly, accepting that the app lives on Base44.
- Want the IDE, database and logs in one tab: Replit Core at $20.
- Shipping Next.js on Vercel with an internal audience: stay on v0 Plus.

Before you pay for anything, confirm two things in the account: how fast your token or credit balance actually drains during a normal working session, and whether model training on your projects is switched off. Both are one screen deep in settings and both change what the subscription is worth.

👉 [Compare Bolt's plans and check the free token allowance](https://bolt.cello.so/1jCAVtlxjfe)
