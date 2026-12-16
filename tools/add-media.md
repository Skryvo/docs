# Add a photo or video

> Keeps your own photo in your brand's photo library, ready for a post, or uploads your own video and makes it ready to post. Skryvo never makes video.

| | |
|---|---|
| MCP tool | `add_media` |
| REST routes | `POST /api/v1/agent/videos`, `POST /api/v1/agent/videos/{video_id}/finish`, `POST /api/v1/agent/photos` |
| Earlier names | `add_video`, `finish_video`, still answered with their old arguments. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | Free. A photo counts toward the brand's photo library; a video against the plan's video storage. |

## What it does

Opens an upload for the person's own video file (mp4 or mov, up to 1 GB). Send the file to `upload_url` with an HTTP PUT, then call finish. Counts against the plan's video storage.
**A photo:** send one of `photo` (the file the assistant's app hands over when the person attaches a photo from their camera or files; ChatGPT passes it this way), `photo_url` (a public https address) or `photo_data` (base64 bytes). Skryvo reads the bytes to tell JPG, PNG or WebP, refuses anything over 5 MB, and keeps it in the brand's photo library like any upload, where it is read and graded. Admins and the owner only. The `photo_id` it returns goes to [`create_post`](https://skryvo.ai/docs/tools/create-post/) as `photo`, or to [`picture`](https://skryvo.ai/docs/tools/picture/) as `photo_id`. Over REST, `POST /api/v1/agent/photos` takes `url` or `data`, and `POST /api/v1/agent/drafts` takes the `photo_id` as `photo`.

**A video:** call it once with `name` and `size`, send the file by HTTP PUT to `upload_url`, then call it again with only the `video_id`, and pass the id to `schedule_post` as `by_channel.<channel_id>.video_id`.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `name` | string | No | A video's file name, with size, to open the upload. |
| `size` | integer | No | The file size in bytes. |
| `mime` | string | No | video/mp4 or video/quicktime. |
| `video_id` | string | No | Once the upload ended, makes this video ready to post. |
| `photo` | object | No | The photo file the assistant's app hands over when the person attaches one (download_url, file_id). |
| `photo_url` | string | No | A photo's public https address. |
| `photo_data` | string | No | A photo's bytes, base64. |
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |

## Example

An agent calls `add_media` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "name": "opening-day.mp4",
  "size": 48213504,
  "mime": "video/mp4"
}
```

A script makes the same call over REST with an API key:

```bash
curl -X POST "https://api.skryvo.ai/api/v1/agent/videos" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "name": "opening-day.mp4",
  "size": 48213504,
  "mime": "video/mp4"
}'
```

The reply, HTTP 201:

```json
{
  "id": "clip_9e8d7c",
  "upload_url": "https://storage.skryvo.ai/upload/clip_9e8d7c?sig=…",
  "chunk_bytes": 8388608
}
```

## What it costs

Free. A photo counts toward the brand's photo library; a video against the plan's video storage. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/add-media/
