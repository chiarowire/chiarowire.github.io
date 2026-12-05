# queue/

Finished posts waiting to publish. This folder sits outside `src/`, so Astro never renders it.
Files here are public in the repo but not on the site. The daily routine publishes at most
1 post a day.

## How it works
- Each file is a complete post with `draft: true`. Filenames match the `slug`.
- **Dated items:** a file with `publishOn: YYYY-MM-DD` publishes on that date, or the first run
  after it, ahead of news. `publishOn` is an allowed optional field in `src/content.config.ts`,
  so it can stay in the file after the move. It has no effect on the site.
- **Slow-news items:** files without `publishOn` publish only on days with no qualifying news,
  in the order below.
- **To publish one:** `git mv queue/<slug>.md src/content/posts/`, then set `draft: false` and
  `pubDate` to today. Re-check any dated facts. Do what any `<!-- ... -->` note at the top of the
  body says, then delete that note. Remove the post from the order list below.
- Links between queued posts render as plain text until the target publishes (see
  `getQueuedSlugs()` in `src/lib/posts.ts`). Nothing breaks when one goes live.
- `npm run check` fails if a queued slug is already live, so a post can't publish twice.
  The fix is to delete the queue copy.
- HTML comments that aren't publish notes (the affiliate-box placeholder in the cloud post) stay
  as they are. Never add affiliate links: those need Alex's go-ahead.

## Video pairing (embeds)
Many queued posts pair with an Ostro video that isn't public yet. Their publish note names the
video's topic and its planned date. Planned dates move, so never trust the date alone. When you
publish one of these posts:
1. Fetch the channel's public feed:
   https://www.youtube.com/feeds/videos.xml?channel_id=UCtY_jGmeGSviw5GGxoP1DdQ
   It lists only the channel's latest public videos. Scheduled and private videos never appear in it.
2. Look for a long-form video on the post's topic. Its `<link>` is a `youtube.com/watch?v=` URL.
   Skip Shorts (their link is `youtube.com/shorts/`), and match by topic, not exact title, since
   titles change.
3. **Found:** add `youtubeId` (the entry's `yt:videoId`), `videoTitle` (its title) and
   `videoUploadDate` (its `published` value) to the frontmatter. Keep `kind: news`, so the
   template's "We explain this story in our video" line and the embed appear. Add nothing else.
4. **Not found, or the feed won't load:** publish the post with no embed, and don't link the paired
   video anywhere. Say "no embed: video not public yet" in the log note. Isagi adds the embed
   later. (Links already in a post body to other, already-public Ostro videos stay as they are.)
5. Never guess or build a video ID, never embed a video that isn't in the public feed, and never
   embed anything that isn't from the Ostro channel.

## Order
Dated:
(none)

Slow-news days, top first (queued 2026-12-05, ordered to follow Ostro's planned video dates):
1. `new-phone-settings-to-change-first` (video planned Fri Dec 25)
2. `what-are-smart-glasses` (video planned Tue Dec 29)
3. `how-do-self-driving-cars-see` (video planned Fri Jan 1)
4. `why-do-laptops-slow-down` (video planned Fri Jan 8)
5. `how-does-noise-cancelling-work` (video planned about Mon Jan 12, stretch)
6. `should-you-close-apps-on-your-phone` (video planned after Jan 19)

Held (never publish these; they wait for Alex's go-ahead naming the post, and only Isagi moves
them into the list above):
- `why-do-scammers-want-gift-cards` (video planned Tue Dec 22). Money-adjacent (consumer fraud,
  what to do after paying a scammer), so it's treated as go-ahead-only under blog-rules.md.
