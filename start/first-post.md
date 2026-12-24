# Your first post, from sign-up to live

> Sign up, say what your first post is about or bring one you have, and watch it go live.

This is the shortest path from a new account to a post that is published and checked. Each step names the screen you will see.

## 1. Sign up

Create an account at https://app.skryvo.ai/signup with your email, Google or Bluesky. Setup opens on one question.

## 2. Pick where to start

The screen asks **What do you want to do first?** Pick one of four answers; the others stay a click away.

| Choice | What happens next |
|---|---|
| **Write a post for me** | Say what it is about, and add your website if you like, so the post sounds like you. Skryvo writes the post and designs its picture straight away; with a website it reads that first, for up to about 15 seconds. Check it, then schedule it (step 7). |
| **Schedule a post I already have** | Paste the post, then pick the account and the time (step 7). Your own words use no generation. |
| **Set up my brand first** | Give your website or a social account. Setup goes on to three steps: **Brand**, **Channels** and **Plan** (steps 3 to 5). |
| **Make a picture** | Describe it, and the image page opens with your description in it. You make the picture there, so you see its credits first. |

The other three choices end setup at once and start the 7-day trial on Hobby, for $0 and with no card. **Skip setup** ends setup the same way and opens your dashboard.

## 3. Let it read your brand

In the **Brand** step, give your website's address. Skryvo reads its pages and builds the brand's kit: logo, colours, fonts, the photos it can use, and what the business does. Beside the kit it designs your first posts in a look made from all of it.

- If the site does not say something outright, such as who you serve, Skryvo asks, with a few likely answers to pick from.
- Under **Voice**, a sample post asks if it sounds like you, and the facts from your site wait for a yes where they can change. See [Brands and voice](https://skryvo.ai/docs/using/brands-and-voice/).
- **Make it yours** changes the direction, a photo or the fonts. Two redesigns are free.
- **Use this look** keeps the look. Every picture Skryvo designs for the brand from then on wears it.

No website? Start from your social accounts, from photos you upload, or from a starting look.

## 4. Connect a channel

The **Channels** step lists every channel. Pick one and sign in on the platform's own page; Skryvo keeps the access it is given, encrypted with its own key. Telegram, Dev.to and self-hosted WordPress connect differently; each [channel page](https://skryvo.ai/docs/channels/) says how. If you skipped the brand steps, press **Connect** in the Schedule window when you schedule your first post, or connect from **Settings › Connected Accounts**.

## 5. Start the trial

The **Plan** step offers Hobby and Pro, each with a 7-day free trial that costs $0 and needs no card: press **Start for $0**. See [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/).

## 6. Approve your first week

On the brand path, setup ends on your dashboard. Skryvo has drafted a first week of posts for the brand, and they wait there for your approval. Read each one, change the words if you want, and approve it. An approved post is set to go out at its time.

## 7. Schedule it

Pick a time. Posts go out on the quarter hour (:00, :15, :30 or :45) in the calendar's time zone, so 9:07 becomes 9:15. A time that has passed is refused.

## 8. The live check

At its time Skryvo publishes the post through the platform's API, then reads it back from the platform. Only a post that reads back counts as published, and the calendar shows its link. Slack is the one exception: its webhook answers "ok" and returns no post to read, so Slack's own answer is the confirmation. If a platform refuses the post, the calendar shows its reason in plain words. See [Publishing and the live check](https://skryvo.ai/docs/using/publishing/).

## Do the same from an AI agent

Connect your agent ([Connect an agent](https://skryvo.ai/docs/agents/connect/)) and ask it for a post. It writes with [`create_post`](https://skryvo.ai/docs/tools/create-post/) and places the post on your calendar, where it waits for your yes: tap the link Skryvo emails you, or approve it in the app.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/start/first-post/
