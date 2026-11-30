# Post to Dribbble

> What Skryvo posts to Dribbble, its limits, how to connect it, and why a post can fail.

Sign in with Dribbble and schedule shots on one calendar with your other channels. Skryvo sizes your picture to the shot Dribbble takes and sends your hashtags as its tags.

## What it can post

- Shots of your designs at 800 x 600
- A title from the first line
- Up to 12 tags from your hashtags

## Limits

- One picture a shot, at 800 x 600
- A title of up to 64 characters
- Up to 12 tags

Source: [Dribbble API docs](https://developer.dribbble.com/v2/shots/).

## Good to know

- **Sized for you.** Dribbble takes a shot at exactly 800 x 600, so Skryvo crops and scales your picture to fit.
- **Title and tags.** The first line of your post is the shot's title, and its hashtags become the shot's tags.
- **Accounts that can post shots.** Connect a Dribbble account that can post shots (Player or Team).
- **Limited accounts.** Shots from a Limited Dribbble account are saved privately on Dribbble.

## Connect it

1. In Skryvo, open **Settings › Connected Accounts** and choose Dribbble under **Add a channel**.
2. Sign in with Dribbble and approve Skryvo. Only a Player or Team account can post shots; any other ends with "That Dribbble account can't post shots. Connect a Dribbble account that can post shots (Player or Team)."
3. Skryvo connects the account signed in on Dribbble. To add a second one, sign out or switch accounts on Dribbble first.
4. On the account's card, **Choose brands** sets which brands it posts for, and **Make default** makes it the account a brand uses for Dribbble when it has more than one.

An account the sign-in reaches is connected at once. When it reaches several, such as Pages or locations, Skryvo lists them and connects only the ones you tick. **Add another** connects a second account of the same kind.

## The live check

After a post goes out, Skryvo reads it back from Dribbble before it counts as published, and keeps its link. A post that went out but could not be read back stays published and is marked as not verified, so you can check it there.

Shots from a Limited Dribbble account are saved privately on Dribbble. Dribbble shares no views, likes or comments through its API, so Skryvo shows delivery but no results. Dribbble's access does not expire.

## Why a post can fail

A post that does not go out is marked failed on the calendar with Dribbble's reason, and its author and the workspace owner get a notice and an email (the email can be turned off in Settings). Fix the cause, then press **Try again** on the post.

| What the post says | Why | What to do |
|---|---|---|
| A Dribbble shot is a picture. Add one to the post and it posts. | A shot is one picture, and the post has none. | Add a picture from the Studio or your own. |
| A Dribbble shot needs a title. Start the post with one. | The first line of the post is the shot's title, and it was empty. | Start the post with a title. |
| Dribbble didn't let this account upload the shot. Only players and teams can. | The account can no longer post shots. | Reconnect with a Player or Team account. |
| Dribbble did not accept the shot | Dribbble refused the title, description, tags or picture. | Check the title, tags and picture against the limits above, then try again. |
| Dribbble needs reconnecting | The connection was removed or revoked on Dribbble. | Settings › Connected Accounts › **Reconnect**. |
| One of the post's images could not be read | A picture's link no longer answers. | Replace the picture in the post. |
| Dribbble did not accept the post | Dribbble refused it without a reason Skryvo can name. | Check the post against the limits above and on Dribbble, then try again. |

## From an AI agent

[`list_channels`](https://skryvo.ai/docs/tools/list-channels/) returns this account's id and `can`: its word limit, required media, video limits, thread length, polls, comments, how a link appears, its own options and what the person must choose on each post. Read `can` at run time rather than hard-coding these rules. [`schedule_post`](https://skryvo.ai/docs/tools/schedule-post/) takes the account's id in `channel_ids`; `by_channel` gives it its own text, picture, video, options or thread.

The channel's marketing page, with its questions and the platform's own scheduling: [Dribbble on Skryvo](https://skryvo.ai/channels/dribbble/).

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/channels/dribbble/
