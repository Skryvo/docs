# Publishing and the live check

> How a scheduled post goes out on time, how Skryvo checks it went live, and what happens when it cannot.

A scheduled post with **Post it for me** on is published by Skryvo at its time, through the platform's own API, to the account you picked. Then Skryvo reads it back from the platform to confirm it is live.

## Connect an account

Open **Settings › Connected Accounts** and choose a tile under **Add a channel**. Sign in on the platform's page and approve. Where a sign-in reaches several accounts, such as Facebook Pages or Business Profile locations, you pick which to connect. Each channel page says how it connects: see [Channels](https://skryvo.ai/docs/channels/).

Then pick which brands each account posts for, under the brand's **Channels**.

## Ask a client to connect

On Pro, Team and Agency, a client can connect their own accounts with no Skryvo account and without sending you a password.

1. Choose **Ask a client to connect** on **Connected Accounts**. The owner and admins can.
2. Pick the brand, the networks to ask for and how long the link lasts: 1, 3, 7 or 14 days (7 is picked).
3. Choose **Create link** and send it to your client yourself.

The client signs in on each network's own page, and the account joins the brand you picked. You hear in the app when it does. The dialog offers the networks whose connection is a sign-in; one that needs a key, a bot or a server address is connected by you. **End link** stops a link at once, and accounts already connected stay connected.

## How a post goes out

1. You schedule it, with **Post it for me** on, to one account. Skryvo never falls back to another account.
2. Two minutes before its time, it reads **Going out now** and edits wait.
3. A sweep every five minutes publishes what is due, on the quarter hour.
4. Skryvo reads the post back from the platform. A post counts as live only once it is read back. Slack's webhook returns no post to read, so Slack's own answer is the confirmation.
5. The post shows **Posted** with its link, and results start an hour later. See [Results](https://skryvo.ai/docs/using/results/).

With **Post it for me** off, Skryvo emails you a reminder before it is due and you post it yourself; **I posted it** with the post's link connects its results.

## Schedule before you connect

You can schedule to a channel you haven't connected yet. The Schedule window shows **Not connected yet** beside it, with **Connect**. The post is saved first, so closing the sign-in page loses nothing, and the calendar marks it **Needs an account**. Connect that channel before the post's time and it goes out by itself. If it is still not connected when the reminder is due, the email says so and carries the text to paste in yourself.

TikTok and YouTube ask one question about every post: who can see it, or whether the video is made for kids. Answer it on the post in the calendar after connecting.

## After it posts

Up to five comments can go out at their own times after a post, the first as soon as it is live and the last within a day. On X, Bluesky, Mastodon and Threads they form a thread; on Instagram, Facebook and LinkedIn each answers the post. A comment can carry one picture on X, Bluesky, Mastodon, Threads and Facebook; Instagram and LinkedIn comments are text only. On X, Bluesky and LinkedIn, a comment or a repost can come from another of your accounts on the same network. With **Follow up winners** on (**Automations › After posting**), a post that reaches twice its account's usual engagement within a day gets a follow-up comment Skryvo writes, which waits for your approval. With **Repost evergreen winners** on, such a post on X, Bluesky, Mastodon or LinkedIn gets a repost from the account that posted it, which waits for your approval too. These run only where the platform's permissions allow; where a platform has yet to approve them, the app says so.

Comments on Instagram, Facebook and Threads need a Meta permission that Skryvo asks for when you connect. An account connected before 11 December 2026 shows **Reconnect <account> to allow comments** where you add comments, and **Reconnect for comments** on its card, until you sign in again once from **Settings › Connected Accounts**. A comment that could not post says why under **Automations › After posting**, such as a sign-in that ended or a post that was deleted.

## Articles

A finished article goes to WordPress, WordPress.com, Ghost, Blogger or Dev.to from **Publish article**: tick one site or several, then **Publish now** (a draft first, by default) or **Schedule**. When an article goes to WordPress and Dev.to, WordPress goes first and Dev.to follows 15 minutes later with a canonical link to the WordPress post.

## Why a post did not go out

| What you see | Why | The fix |
|---|---|---|
| Didn't post, with the platform's reason | The platform refused it | Change what it names, then **Try again** |
| Needs a picture or clip | Instagram, TikTok and Pinterest take no post without a picture or a video | Add one, then schedule it |
| Reconnect before a day | The account's access ends soon | **Reconnect** in Connected Accounts |
| The X post stops | The month's X posts are used up | Other channels keep posting; X posts again next month |
| Waiting for approval | The brand needs approval | A reviewer decides in [Approvals](https://skryvo.ai/docs/using/approvals/) |

Skryvo renews each account's access before it lapses. A post refused for access is renewed and sent once more before it stops. Once a day Skryvo checks every connected account. When one's access has ended, or ends within 7 days with no way to renew it, the workspace owner gets an email naming the account and why, then one a week while it stays that way; **Settings › Notifications** turns it off. Each channel's own reasons and fixes are on its [channel page](https://skryvo.ai/docs/channels/).

## From an agent

[`schedule_post`](https://skryvo.ai/docs/tools/schedule-post/) schedules one post per channel; [`find`](https://skryvo.ai/docs/tools/find/) with `kind: "scheduled"` shows each post's status, `posted_url` and any `publish_error`. [`publish_article`](https://skryvo.ai/docs/tools/publish-article/) sends an article to a blog.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/using/publishing/
