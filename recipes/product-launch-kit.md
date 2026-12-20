# A product launch kit

> Launch posts with pictures and a researched article for one product, all in the brand's voice.

## What you get

- Launch posts, one per platform, each written for its own limits, with a picture in the brand's look.
- A researched article about the product, with its claims checked against your page and other sources.

## What it costs

1 generation for the batch of posts and 2 for the article, plus image credits for the pictures. The article plan is free.

## Steps

| Piece | Tool | What to pass |
|---|---|---|
| Posts | [`create_post`](https://skryvo.ai/docs/tools/create-post/) | `about`, up to 4 `platforms` |
| Article plan | [`plan_article`](https://skryvo.ai/docs/tools/plan-article/) | `topic`, and `sources` with the product page (up to 3 pages) |
| Article | [`write_article`](https://skryvo.ai/docs/tools/write-article/) | `plan_id`, the chosen `headline`, the person's `answers` |
| On the blog | [`publish_article`](https://skryvo.ai/docs/tools/publish-article/) | `article_id`, `channel_id`, `at` for a time |

In the app the same pieces are under **Generate Content**: **Social** and **Blog post**.

## What a person approves

Each post before it goes out, the article's plan before it is written, and the article before it is published.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/recipes/product-launch-kit/
