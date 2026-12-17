# Schedule a post

> Full control over one post on several channels. It waits on your calendar for your yes, then Skryvo publishes it and checks it went live.

| | |
|---|---|
| MCP tool | `schedule_post` |
| REST route | `POST /api/v1/agent/posts` |
| Earlier names | None. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | Free. Scheduled posts count toward the plan's queue, and posts to X count against its monthly X allowance. |

## What it does

Schedules one post to each social channel; Skryvo publishes it at its time and reads it back to confirm it went live. `at` is moved to the calendar's next quarter hour; omitted, about five minutes from now. `image_url` gives every channel one picture, `images` gives a channel its own, and `by_channel` gives a channel its own words, picture, video, title, options, thread, poll and comments. A channel that cannot take the post is refused before anything is written. Get the person's go-ahead on the words, channels and time first.
Each post waits on the calendar for the person's yes, unless they turned on **My assistant may publish without asking** for that brand. A channel takes only what [`channels`](https://skryvo.ai/docs/tools/channels/) says it takes, such as `most_pictures`, the number of pictures one post holds.

**A carousel:** give the channel its pictures in order; the first is the cover. On LinkedIn, `options.document: true` posts them as a swipeable document.

```json
{
  "text": "Five things we learned this quarter",
  "channel_ids": ["<linkedin id>", "<instagram id>"],
  "at": "2026-12-08T19:00:00+05:00",
  "by_channel": {
    "<linkedin id>": {
      "image_urls": ["https://example.com/1.jpg", "https://example.com/2.jpg"],
      "options": {"document": true, "document_title": "Five things we learned"}
    },
    "<instagram id>": {"image_urls": ["https://example.com/1.jpg", "https://example.com/2.jpg"]}
  }
}
```

**A draft:** `"draft": true` puts the post on the calendar at its time without posting it; the person posts it or switches it on in Skryvo. When every channel has its own `text`, the shared `text` may be empty.

Over REST, TikTok settings go in a `tiktok` object: `privacy` (required), `allow_comments`, `allow_duet`, `allow_stitch`, `your_brand`, `branded_content` and `title` (90 characters on a photo post, 2,200 on a video; left out, the post's own words); an agent passes `tiktok_privacy`, and the person approves the post in Skryvo.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `text` | string | Yes | The post's words; empty when every channel has its own text. |
| `channel_ids` | string[] | Yes | Channels by name or id. |
| `at` | string | No | ISO 8601 time, moved to the next quarter hour; omitted, about 5 minutes from now. |
| `image_url` | string | No | One picture for every channel. |
| `brand_id` | string | No | A brand by name or id; omitted, the person's default brand. |
| `tiktok_privacy` | string | No | PUBLIC_TO_EVERYONE, MUTUAL_FOLLOW_FRIENDS, FOLLOWER_OF_CREATOR or SELF_ONLY, as the person chose. |
| `link` | string | No | A web page the post points to. |
| `images` | object | No | {channel_id: image_url}: a channel's own picture, such as its sized copy. |
| `button` | string | No | A Google Business Profile button: learn_more, book, order, shop, sign_up or call. |
| `by_channel` | object | No | {channel_id: ...}: a channel's own text, image_url, image_urls (a carousel, first picture as its cover), video_id, title, options, thread, numbered, poll, comments, tiktok and youtube, as its listing says it takes. |
| `draft` | boolean | No | Save on the calendar at its time without posting it, for the person to post or switch on. |
| `draft_id` | string | No | A draft from create_post or picture whose pictures go with it. |

## Example

An agent calls `schedule_post` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "text": "Our new studio opens this Saturday in Leeds. Come say hello.",
  "channel_ids": [
    "conn_8f2e1a"
  ],
  "at": "2026-11-24T09:00:00+00:00",
  "image_url": "https://media.skryvo.ai/images/u1/p-1200.jpg"
}
```

A script makes the same call over REST with an API key:

```bash
curl -X POST "https://api.skryvo.ai/api/v1/agent/posts" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "text": "Our new studio opens this Saturday in Leeds. Come say hello.",
  "channel_ids": [
    "conn_8f2e1a"
  ],
  "at": "2026-11-24T09:00:00+00:00",
  "image_url": "https://media.skryvo.ai/images/u1/p-1200.jpg"
}'
```

The reply, HTTP 201:

```json
{
  "posts": [
    {
      "id": "c1a2b3c4d5",
      "platform": "linkedin",
      "channel_id": "conn_8f2e1a",
      "date": "2026-11-24",
      "time": "09:00",
      "status": "scheduled",
      "reason": null,
      "awaiting_approval": false,
      "approval": null,
      "auto_publish": true,
      "text": "We just opened our new studio in Leeds. Come say hello this Saturday.",
      "topic": "New studio opening",
      "written": true,
      "publish_error": null,
      "posted_url": null,
      "open_in_skryvo": "https://app.skryvo.ai/calendar?date=2026-11-24&post=c1a2b3c4d5"
    }
  ]
}
```

## What it costs

Free. Scheduled posts count toward the plan's queue, and posts to X count against its monthly X allowance. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/schedule-post/
