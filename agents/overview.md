# How AI agents work with Skryvo

> The MCP server and the REST API, how an agent signs in, and what it does before it spends anything.

An AI agent such as Claude, ChatGPT or Cursor works in a person's Skryvo account through 26 tools, each named for what the person wants done: a [`briefing`](https://skryvo.ai/docs/tools/briefing/) of what went live and what needs them, [`create_post`](https://skryvo.ai/docs/tools/create-post/) in a brand's voice, [`approve`](https://skryvo.ai/docs/tools/approve/), [`change`](https://skryvo.ai/docs/tools/change/), articles, results and replies in the [inbox](https://skryvo.ai/docs/using/inbox/). The tools run the same code as the app, so plan limits, brand settings, team roles and each platform's rules apply exactly as they do there.

Every answer opens with `say`: one or two sentences in the account's language that a voice assistant can read aloud. The fields follow, matching each tool's published output schema, and lists are short unless the call passes `detail: true`. Brands and channels can be named the way people say them ("the bakery", "my LinkedIn") as well as by id; a name that fits more than one is refused with each match's id.

## Two ways in

| | MCP server | REST API |
|---|---|---|
| For | AI agents | Scripts, CI jobs and automations |
| Address | `https://api.skryvo.ai/mcp` | `https://api.skryvo.ai/api/v1/agent` |
| Speaks | Streamable HTTP, stateless, JSON replies | JSON in, JSON out, one route per tool |
| Signs in with | OAuth sign-in, or an API key | An API key, or an OAuth token |

Every tool has a REST route, so whatever an agent can do, a script can do too. The [agent tools](https://skryvo.ai/docs/tools/) section documents each one, with its routes.

## Earlier tool names

The 30 names the server offered before 16 December 2026 still answer, with their old arguments, through the tool that now does the same work. Their descriptions start with "Deprecated", and a new agent uses the names below.

| Earlier name | Now |
|---|---|
| `list_brands` | [`brand`](https://skryvo.ai/docs/tools/brand/) |
| `list_channels` | [`channels`](https://skryvo.ai/docs/tools/channels/) |
| `list_platforms` | [`channels`](https://skryvo.ai/docs/tools/channels/) |
| `write_post` | [`create_post`](https://skryvo.ai/docs/tools/create-post/) |
| `repurpose_article` | [`create_post`](https://skryvo.ai/docs/tools/create-post/) |
| `design_picture` | [`picture`](https://skryvo.ai/docs/tools/picture/) |
| `post_results` | [`results`](https://skryvo.ai/docs/tools/results/) |
| `article_results` | [`results`](https://skryvo.ai/docs/tools/results/) |
| `list_scheduled_posts` | [`find`](https://skryvo.ai/docs/tools/find/) |
| `cancel_post` | [`cancel`](https://skryvo.ai/docs/tools/cancel/) |
| `change_post` | [`change`](https://skryvo.ai/docs/tools/change/) |
| `review_post` | [`approve`](https://skryvo.ai/docs/tools/approve/) |
| `brand_design` | [`brand`](https://skryvo.ai/docs/tools/brand/) |
| `change_look` | [`brand_look`](https://skryvo.ai/docs/tools/brand-look/) |
| `article_status` | [`job_status`](https://skryvo.ai/docs/tools/job-status/) |
| `article_seo` | [`improve_article`](https://skryvo.ai/docs/tools/improve-article/) |
| `write_email` | [`write_copy`](https://skryvo.ai/docs/tools/write-copy/) |
| `write_listing` | [`write_copy`](https://skryvo.ai/docs/tools/write-copy/) |
| `write_ad` | [`write_copy`](https://skryvo.ai/docs/tools/write-copy/) |
| `balance` | [`briefing`](https://skryvo.ai/docs/tools/briefing/) |
| `plan_calendar` | [`plan`](https://skryvo.ai/docs/tools/plan/) |
| `accept_plan` | [`keep_plan`](https://skryvo.ai/docs/tools/keep-plan/) |
| `find_content` | [`find`](https://skryvo.ai/docs/tools/find/) |
| `add_video` | [`add_media`](https://skryvo.ai/docs/tools/add-media/) |
| `finish_video` | [`add_media`](https://skryvo.ai/docs/tools/add-media/) |
| `list_videos` | [`find`](https://skryvo.ai/docs/tools/find/) |
| `inbox_today` | [`waiting_for_me`](https://skryvo.ai/docs/tools/waiting-for-me/) |
| `read_inbox_item` | [`waiting_for_me`](https://skryvo.ai/docs/tools/waiting-for-me/) |
| `draft_inbox_reply` | [`change`](https://skryvo.ai/docs/tools/change/) |
| `approve_inbox_reply` | [`approve`](https://skryvo.ai/docs/tools/approve/) |

## Signing in

- **OAuth.** A client that supports it discovers Skryvo, registers itself and opens Skryvo's consent page, which names the app and the account. The person chooses Authorize. Access tokens last 1 hour and refresh tokens 90 days, rotating on each use.
- **API key.** Made in Skryvo under **Settings › API & agents**, starting `sk_skryvo_`, shown once and stored only as a hash. A person can keep up to 10. The key is sent as `Authorization: Bearer`.

Details for developers are on [API overview](https://skryvo.ai/docs/api/overview/).

## What happens in one request

1. [`create_post`](https://skryvo.ai/docs/tools/create-post/) writes one post per platform in the brand's voice, one generation for the batch, with a picture in the brand's kept look inside its draft. Named `channels` place the posts on the calendar.
2. Each placed post waits for the person's yes. In ChatGPT and Claude it comes back as a card with its picture and an **Approve** button; elsewhere Skryvo emails them a one-tap link, or they approve it in the app. [`waiting_for_me`](https://skryvo.ai/docs/tools/waiting-for-me/) lists what waits, and [`week`](https://skryvo.ai/docs/tools/week/) shows the brand's seven days.
3. Once approved, Skryvo publishes it on the quarter hour and reads it back from the platform to confirm it went live.
4. [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what went live and what is taking off, and [`results`](https://skryvo.ai/docs/tools/results/) how it did.

## Nothing goes out without a yes

Skryvo holds the approval on its own server, so the rule does not depend on an agent following its instructions, which a scheduled task may skip. A post or inbox reply an agent places waits until a person approves its exact words, pictures, accounts and time; the publish sweep, publish now and the reply send each check that the yes covers what would go out, and a change opens a new round.

- **The card.** In an app that shows cards, the person presses **Approve** on the post as the card shows it. Only the card holds the signed token that press sends, so the yes is the person's own, never the assistant's.
- **The question.** Where the assistant's app can ask the person a question, `approve`, and `create_post` placing posts, show them the exact posts and ask. Only their yes counts.
- **The one-tap link.** Skryvo emails the person whose assistant placed it a signed link to the post as it will go out. It works for 7 days or until the post's time, and the yes covers only the version the page showed.
- **[`approve`](https://skryvo.ai/docs/tools/approve/)** is the assistant's yes. It counts only where the person turned on **My assistant may publish without asking** for that brand in Skryvo (off by default, set only in the app by an admin or the owner, never by an agent). Otherwise it is the person's yes that counts: on the card, to the question, or with the link.
- **Replies about money, a legal matter or a complaint** are always the person's, in Skryvo.
- **A TikTok post** is always approved by the person in Skryvo, on the post or with the one-tap link, where they see who can see it, its title and its other TikTok settings; the card and the question send them there.
- A draft (`draft: true`) sits on the calendar and posts nothing until a person sets it to.

## What the person sees in the chat

ChatGPT, Claude and other apps that show MCP Apps cards draw Skryvo's own views inside the conversation, in light or dark to match the app and at phone width:

- **The approval card** comes with [`waiting_for_me`](https://skryvo.ai/docs/tools/waiting-for-me/) and [`create_post`](https://skryvo.ai/docs/tools/create-post/): each post's picture, words, account and time, one platform at a time, and each reply under the message it answers. **Approve** gives the person's yes; **Change** asks the assistant for a change, or opens the post in Skryvo.
- **The week view** comes with [`week`](https://skryvo.ai/docs/tools/week/): seven days of a brand's posts with each one's time, platform, words, picture and whether it waits for a yes, is scheduled or went out, and a link to the calendar.

There the pictures are shown in the card only. An app without cards gets the first three pictures as images in the answer and the rest as links, and the person approves with the one-tap link, in the app, or to the assistant's question where the app can ask one. The card's labels come in the account's language, and its only outside reach is the pictures, from Skryvo's own storage.

## Photos from the chat

A photo the person takes or picks in their assistant can become a post. [`add_media`](https://skryvo.ai/docs/tools/add-media/) keeps it in the brand's photo library: `photo` is the file the app hands over (ChatGPT passes an attached photo this way), `photo_url` a public https address, `photo_data` its base64 bytes. JPG, PNG or WebP, up to 5 MB, added by an admin or the owner. Then [`create_post`](https://skryvo.ai/docs/tools/create-post/) with `photo` writes the posts around it, and they wait for the person's yes like any other.

## A summary before anything is spent

An agent passes only what the person said. Skryvo fills the rest from the brand's saved defaults and profile. When a call would rely on a choice the person did not make, such as which platforms or whether to add pictures, it writes nothing and returns `status: "confirm"`: every setting with where it came from (`you`, `brand`, `brand profile` or `Skryvo default`), the cost in generations and image credits, and what is left this month. The agent shows that as one message and calls again with the person's final values and `confirmed: true`. A cost the balance cannot cover is refused before anything is spent.

When the person's choices differ from the brand's defaults, the reply lists them in `differs_from_brand`, and [`keep_defaults`](https://skryvo.ai/docs/tools/keep-defaults/) saves them on the person's yes.

## In a team

A key acts in the workspace it was made in, and an OAuth sign-in in the team the person picks when they sign in, with that member's role and brands. An assistant's post goes to the person whose assistant it is when they decide on that brand, and to the brand's reviewers, admins and owner otherwise. A reviewer's agent decides with [`approve`](https://skryvo.ai/docs/tools/approve/), under the same rule, or sends a post back with [`change`](https://skryvo.ai/docs/tools/change/) and a `note`. How teams and approvals work in the app: [Teams](https://skryvo.ai/docs/using/teams/) and [Approvals](https://skryvo.ai/docs/using/approvals/).

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/agents/overview/
