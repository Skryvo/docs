# The calendar

> Plan, move and repeat posts on one calendar in your time zone, with posting times, previews and an AI plan.

The **Calendar** holds every post and article you schedule, for every brand and channel, in month, week and day views in your device's time zone.

## Add a post

- Choose **+ Add** on a day or an empty time slot, or **Create post**. A drawer opens with a short brief: platform, topic, preset and campaign.
- **Write with AI · 1 credit** writes the posts in the drawer, in the brand's voice and look. **Write it myself** opens a plain editor held to the strictest platform's limit.
- **Plan your first week**, on an empty calendar, offers an AI plan.

## Move, hold and repeat

- **Drag** a post to a new day and quarter hour; every move offers Undo. On a phone, press and hold first.
- **Move** in a post's details picks a date, then a time.
- **Hold it** pauses a post.
- **Bring it back** repeats a post every 1 to 12 weeks, 1 to 12 times. Each repeat is rewritten, for one generation, so it never goes out word for word again; a take too close to the original is held.
- **Search**, the magnifier beside **Today**, finds a post on any date, among your latest 500, by the words in it or its topic.
- **Duplicate** makes a fresh copy at a date and time you pick. **Unschedule** removes the post from the calendar and keeps the post.

Posts go out on the quarter hour: :00, :15, :30 or :45. A time between moves to the next one.

## Upload many posts

**Upload posts**, at the top of the calendar, brings in a spreadsheet with one post on each row: a CSV file, which Excel, Google Sheets and Numbers can save, or rows pasted straight from a sheet, up to 100 posts at a time. **Download template** gives every column with three example rows.

- Each row needs `date`, `time`, `channels` and `text`. `time_zone` takes a name such as Europe/London or an offset such as +05:30; left empty, the calendar's own zone is used. `brand` takes one of your brands' names; left empty, your default brand.
- `channels` names platforms, such as LinkedIn or X, or accounts by their name. A platform takes the brand's account for it, the way a post with no account chosen does.
- `pictures` holds picture addresses separated by spaces, and `video` names a video you uploaded to Skryvo; a row carries one or the other.
- `first_comment`, `title` and `link` are optional, and so is each network's own setting, written as the network and the setting: `pinterest_board` names a board, `tiktok_privacy` says who can see a TikTok post, and `youtube_made_for_kids` answers YouTube's question. A TikTok row needs `tiktok_privacy`, and a YouTube row needs a video and `youtube_made_for_kids`.
- Every row goes through the checks a single scheduled post does: the time is still ahead, the account is connected for that brand, the network gets the picture or video it needs and no more pictures than it takes, and the words fit. A row repeated in the table, a post already on the calendar at that time on that account, and X posts past the month's allowance are held back too. Each row's problems are named in plain words.
- Nothing is scheduled until you press **Schedule**. Rows that pass are ticked; untick one to leave it out, edit a row that needs a fix and it is checked again, or remove it. The rows you schedule are checked once more first, and the rest stay in the list to fix.

## Posting times

Each platform keeps up to four usual posting times. A new post takes the first one still ahead that day and not yet used on that platform. The [Performance](https://skryvo.ai/docs/using/results/) page can put your best measured hour first.

## Plan a week or a month

The AI plan writes a week or a month of topics for the brand, one generation, each row with its date, time, platform, topic and why. Nothing is added until you accept the rows you keep, as planned topics. To see what a full week looks like first, read [five filled-in content calendars](https://skryvo.ai/blog/content-calendar-examples/).

## Share a preview

**Preview link** makes a link to one post that shows it as its feed will, for 30 days, with no account needed. To ask a client to approve posts, see [Client review](https://skryvo.ai/docs/using/client-review/).

## The feed

For Instagram, **Feed** shows the brand's grid as followers will see it: what goes out next above what is live. Drag to swap two posts' times. Its check names blank squares, gaps over a week and two posts on one day.

## States you will see

| State | What it means |
|---|---|
| Draft | Not set to go out yet |
| Scheduled | Set to go out at its time |
| Going out now | Locked two minutes before its time; edits wait |
| Posted | Out, with its link |
| Didn't post | It could not go out; the reason and **Try again** are on the post |

## When something goes wrong

- **The time zone changed.** Scheduled posts keep their clock time in the new zone.
- **Upgrade to schedule.** Scheduling needs a plan; the trial includes it.

## From an agent

[`plan`](https://skryvo.ai/docs/tools/plan/) plans the rows and [`keep_plan`](https://skryvo.ai/docs/tools/keep-plan/) adds the ones the person keeps. [`find`](https://skryvo.ai/docs/tools/find/), [`change`](https://skryvo.ai/docs/tools/change/) and [`cancel`](https://skryvo.ai/docs/tools/cancel/) work on what is there.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/using/calendar/
