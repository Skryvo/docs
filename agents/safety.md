# What an agent can and cannot do

> The limits on a connected agent: its tools, the approvals it waits for, what Skryvo sees and how to stop it.

## Only these tools

A connected agent can use the 26 [agent tools](https://skryvo.ai/docs/tools/) and nothing else. It cannot change the person's plan, password, connected accounts or billing, and it sees only the signed-in account: asking for another person's posts is refused.

## Tools that change something

11 tools change the calendar, a brand, its photos and videos, or what goes out. None of them publishes on its own: every post, article and inbox reply an agent places waits for a person's yes held by Skryvo, unless the person let their assistant publish for that brand. `brand_look` with `keep`, `keep_defaults` and `add_brand` ask the person first:

- [`create_post`](https://skryvo.ai/docs/tools/create-post/): Writes a post for each platform in your brand's voice, with a picture in your look or your own photo. Named channels put it on your calendar to wait for your yes.
- [`approve`](https://skryvo.ai/docs/tools/approve/): Your yes for one post or reply. Unless you let your assistant publish for that brand, you give it yourself: on the card in your chat, to your assistant's question, with the link Skryvo emails you, or in Skryvo.
- [`change`](https://skryvo.ai/docs/tools/change/): Moves a post, changes its words or sends it back with a note; writes or changes a reply. Nothing is sent.
- [`cancel`](https://skryvo.ai/docs/tools/cancel/): Takes one post on one channel off your calendar before it goes out, once you confirm that exact post.
- [`schedule_post`](https://skryvo.ai/docs/tools/schedule-post/): Full control over one post on several channels. It waits on your calendar for your yes, then Skryvo publishes it and checks it went live.
- [`keep_plan`](https://skryvo.ai/docs/tools/keep-plan/): Adds the plan rows you keep to your calendar as planned topics. Nothing is published.
- [`publish_article`](https://skryvo.ai/docs/tools/publish-article/): Schedules a finished article to a connected blog, where it waits for your yes, or sends it there as a draft.
- [`brand_look`](https://skryvo.ai/docs/tools/brand-look/): Designs your look again bolder, calmer, closer to your site or with another photo, or keeps the one on show.
- [`keep_defaults`](https://skryvo.ai/docs/tools/keep-defaults/): Keeps your choices as the brand's defaults, after you say yes.
- [`add_brand`](https://skryvo.ai/docs/tools/add-brand/): Adds a brand and reads its voice, kit and facts from its website.
- [`add_media`](https://skryvo.ai/docs/tools/add-media/): Keeps your own photo in your brand's photo library, ready for a post, or uploads your own video and makes it ready to post. Skryvo never makes video.

The rest read, or return a draft for the person to see. A post goes on the calendar only through `create_post` with `channels` or `schedule_post`, an article through `publish_article`, and an inbox reply leaves only after its yes; threads about money, a legal matter or a complaint the person answers in Skryvo.

How the approval is held, the one-tap link and the per-brand switch: [Nothing goes out without a yes](https://skryvo.ai/docs/agents/overview/#nothing-goes-out-without-a-yes).

## The person's rules still apply

Plan limits, brand settings and each platform's own rules apply exactly as in the app. In a team, the member's role decides what the agent may do: only reviewers, admins and owners decide posts waiting for approval, only admins and owners change a brand's look or keep defaults, and an editor's post on a brand that needs approval waits for a reviewer. A refusal arrives as a sentence the agent can show.

## What Skryvo receives

Only the tool calls the agent makes, never the rest of the conversation with it.

## Keys and sign-ins

- An API key is shown once, stored only as its hash and opens the agent API and nothing else in the account.
- OAuth tokens are stored the same way. Access tokens last 1 hour; refresh tokens last 90 days and rotate on each use.
- Each key or sign-in may make 60 requests a minute, and a looping agent is held back by the [rate limit](https://skryvo.ai/docs/api/limits/).

## Stop an agent

In Skryvo, **Settings › API & agents** lists every connected app and every key. Disconnecting an app or revoking a key stops it at once. Turning off **My assistant may publish without asking** on a brand makes every new post wait for a yes again. Any post an agent scheduled stays on the calendar, where it can be moved, changed or cancelled before it goes out.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/agents/safety/
