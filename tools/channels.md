# Channels

> Your connected accounts and blogs, which need reconnecting and why, and what each one takes.

| | |
|---|---|
| MCP tool | `channels` |
| REST routes | `GET /api/v1/agent/channels`, `GET /api/v1/agent/platforms` |
| Earlier names | `list_channels`, `list_platforms`, still answered with their old arguments. |
| Changes anything | No. It reads, or returns a draft for the person to see. |
| Cost | Free. |

## What it does

The accounts the person connected: id, platform, name, the brands that use it, social or blog, whether it needs reconnecting, and `can`: what it takes (word limit, required media, video limits, thread length, polls, comments, how a link appears, its own post options and what the person must choose on every post). Read `can` at run time rather than hard-coding a platform's rules.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `platform` | string | No | One platform, with what it takes. |
| `every` | boolean | No | Also every channel Skryvo offers, connected or not. |
| `detail` | boolean | No | true gives every field and the full lists. |

## Example

An agent calls `channels` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{}
```

A script makes the same call over REST with an API key:

```bash
curl "https://api.skryvo.ai/api/v1/agent/channels" \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

The reply:

```json
{
  "channels": [
    {
      "id": "conn_8f2e1a",
      "platform": "linkedin",
      "name": "Northside Coffee",
      "brand_ids": [
        "bv_3c9d0e"
      ],
      "kind": "social",
      "needs_reconnect": false,
      "can": {
        "takes": "posts",
        "words": 3000,
        "title": null,
        "media_required": "none",
        "pictures": true,
        "most_pictures": 20,
        "video": {
          "most_bytes": 524288000,
          "shortest_seconds": 3,
          "longest_seconds": 1800
        },
        "thread_posts": 1,
        "poll": true,
        "comments": true,
        "link": "in the words",
        "options": {
          "document": {
            "type": "boolean"
          },
          "document_title": {
            "type": "string"
          }
        },
        "must_choose": []
      }
    }
  ]
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/channels/
