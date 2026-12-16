# Create a post

> Posts per platform in the brand's voice, pictures kept inside their draft; with channels, placed on the calendar to wait for a yes.

| | |
|---|---|
| MCP tool | `create_post` |
| REST routes | `POST /api/v1/agent/drafts`, `POST /api/v1/agent/articles/{article_id}/posts` |
| Earlier names | `write_post`, `repurpose_article`, still answered with their old arguments. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | One generation for the whole batch, plus image credits for pictures. |

## What it does

Writes a post about `topic` for up to four platforms in the brand's own voice. Pass only what the person said. When platforms or pictures were left out, the call writes nothing and returns `status: confirm` with every setting, where it came from (`you`, `brand`, `brand profile`, `Skryvo default`), the cost and what is left; call again with the person's final values and `confirmed: true`. `photo` takes the `photo_id` of one of the brand's own photos, such as one just added with `POST /photos`, and makes it every post's picture instead of a designed one, with no picture credits. One generation for the whole batch, plus picture credits when pictures are on. Nothing is scheduled.

With `callback_url` the call answers 202 at once with a job; the work runs as it would have, charged and refunded the same way, and its answer (or refusal) is posted to `callback_url` as `job.done` or `job.failed`, signed with the job's `secret` like a webhook and retried the same way. `GET /jobs/{job_id}` reads it meanwhile.
Each picture lives inside its draft. With `photo`, the posts are built around one of the brand's own photos, such as one [`add_media`](https://skryvo.ai/docs/tools/add-media/) just added, and no picture is designed. With `channels`, the posts go on the calendar and wait for the person's yes, unless they turned on **My assistant may publish without asking** for that brand: in apps that show cards they come back as Skryvo's approval card with an **Approve** button, an app that can ask the person a question asks them with the exact posts, and otherwise Skryvo emails them a one-tap link, or they approve them in the app. A call that needs more than about 45 seconds answers `status: working` with a `job_id`; [`job_status`](https://skryvo.ai/docs/tools/job-status/) hands back the finished posts.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `about` | string | Yes | What the post is about, 3 to 200 characters. |
| `platforms` | string[] | No | Up to 4 platforms to write for; omitted, the brand's. |
| `channels` | string[] | No | Channels by name ("my LinkedIn") or id: places the posts on the calendar. |
| `at` | string | No | ISO 8601 time, moved to the next quarter hour; omitted, about 5 minutes from now. |
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `pictures` | boolean | No | A picture in the brand's kept look with each post. |
| `from_article` | string | No | An article's id, turned into the posts instead. |
| `tone` | string | No | Omitted, the brand's tone. |
| `language` | string | No | A language code; omitted, the brand's writing language. |
| `audience` | string | No | Who the post is for. |
| `call_to_action` | string | No | What the reader should do next. |
| `hashtags` | string[] | No | Hashtags the person asked for. |
| `link` | string | No | A web page the post points to. |
| `confirmed` | boolean | No | true once the person approved the summary of what was assumed. |
| `photo` | string | No | The photo_id of one of the brand's own photos, such as one add_media just added: every post's picture instead of a designed one. |

## Example

An agent calls `create_post` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "about": "Our new week view: every channel on one screen",
  "platforms": [
    "linkedin",
    "bluesky"
  ],
  "brand": "the bakery",
  "pictures": true
}
```

A script makes the same call over REST with an API key:

```bash
curl -X POST "https://api.skryvo.ai/api/v1/agent/drafts" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "topic": "Our new studio opens Saturday",
  "platforms": [
    "linkedin",
    "x"
  ],
  "tone": "friendly",
  "pictures": false,
  "confirmed": true
}'
```

The reply:

```json
{
  "status": "written",
  "topic": "Our new studio opens Saturday",
  "brand_id": "bv_3c9d0e",
  "generation_id": "gen_5d1c9a",
  "posts": [
    {
      "platform": "linkedin",
      "text": "Our new studio opens this Saturday in Leeds. #coffee",
      "hashtags": [
        "coffee"
      ]
    }
  ],
  "settings": [
    {
      "field": "platforms",
      "value": [
        "linkedin",
        "x"
      ],
      "from": "brand"
    },
    {
      "field": "tone",
      "value": "friendly",
      "from": "you"
    },
    {
      "field": "pictures",
      "value": true,
      "from": "Skryvo default"
    }
  ],
  "differs_from_brand": [
    {
      "field": "tone",
      "value": "friendly",
      "brand_default": "professional"
    }
  ]
}
```

## What it costs

One generation for the whole batch, plus image credits for pictures. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/create-post/
