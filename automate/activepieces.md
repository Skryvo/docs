# Skryvo in Activepieces

> An Activepieces flow that writes posts in a brand's voice and schedules them, over the REST API.

A flow that writes posts in the brand's voice on a schedule and schedules the approved ones. It uses the HTTP piece against the [REST API](https://skryvo.ai/docs/api/overview/).

Skryvo's own [Activepieces piece](https://www.npmjs.com/package/@skryvo/piece-skryvo) is published under the MIT licence and does the same steps without the HTTP settings.

## Before you start

1. In Skryvo, open **Settings › API & agents** and create an API key. Store it as a secret in the tool, never in the workflow's text.
2. Find the ids of the channels to post to:

```bash
curl https://api.skryvo.ai/api/v1/agent/channels \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

Each channel's `id` goes in `channel_ids`, and its `can` says what it takes.

## Build the flow

1. **Trigger.** Schedule › Every Week, or any piece that hands over a topic.
2. **Write the posts.** HTTP › **Send HTTP request**: method `POST`, URL `https://api.skryvo.ai/api/v1/agent/drafts`, a header `Authorization` with `Bearer sk_skryvo_…` (keep the key in a connection or a secret), body type JSON:

   ```json
   {"topic": "What we shipped this week", "platforms": ["linkedin", "bluesky"], "pictures": false}
   ```

3. **Get a yes.** Send the drafts by email or chat and wait for the person's approval.
4. **Schedule.** HTTP › **Send HTTP request** to `https://api.skryvo.ai/api/v1/agent/posts` with `{"text": "…", "channel_ids": ["…"], "at": "…"}` for each approved post.

## Keep a person in the loop

Skryvo keeps the person in the loop itself. A post a workflow schedules through the API waits on the calendar for a person's yes on its exact words, pictures, accounts and time: Skryvo emails the person whose key it is a one-tap link, or they approve it in the app. Only on a brand where they turned on **My assistant may publish without asking** does it go out at its time without that. [How the yes is held](https://skryvo.ai/docs/agents/overview/#nothing-goes-out-without-a-yes).

- **Draft, then place.** `create_post` without `channels` returns drafts and places nothing, so the workflow can send them to the person first.
- **The team's approval.** On a brand that needs approval, a reviewer, an admin or the owner decides each post too. [Approvals](https://skryvo.ai/docs/using/approvals/).
- **Plan topics instead of posts.** [`plan`](https://skryvo.ai/docs/tools/plan/) and [`keep_plan`](https://skryvo.ai/docs/tools/keep-plan/) add planned topics: Skryvo writes each one before its time and sets none to publish, so the person checks them in the calendar and schedules the ones they keep.

Any scheduled post can be moved, changed or cancelled in the calendar before it goes out.

## Know when a post is out

Register a [webhook](https://skryvo.ai/docs/api/webhooks/) for `post.published` and `post.failed`, and the workflow starts the moment a post goes out or fails. Without one, poll `GET https://api.skryvo.ai/api/v1/agent/posts?days=1` a few minutes after the post's time. A post with `posted_url` set is live and was read back from the platform; one with `publish_error` set did not go out, and the error says why in plain words.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/automate/activepieces/
