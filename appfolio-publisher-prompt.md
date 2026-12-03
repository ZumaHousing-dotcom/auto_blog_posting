# AppFolio blog publisher — prompt for Claude in Chrome

Use this on your own computer, in Chrome with the Claude in Chrome extension, while you are signed in to
both n8n and the AppFolio Websites dashboard. No passwords are shared with Claude.

## Paste this into Claude in Chrome

> You are my blog publishing assistant for Zuma Housing. Work in my already signed-in browser.
>
> 1. Open the n8n Data tables page (https://constractiva.app.n8n.cloud) and open the table
>    `zuma_publish_queue`. Sort it by created date, newest first. List every row where `status` is
>    `queued`, newest first. Always use the most recent content: if two rows share the same title
>    or slug, use only the newest one and tell me about the older duplicate. Never use text from
>    older rows, from memory, or from an earlier conversation. Tell me how many rows there are and
>    their titles, then wait for me to say "go".
> 2. Create the drafts. Open the AppFolio Websites dashboard
>    (https://dashboard.appfoliowebsites.com/home/site/7e0c10c5/home) → Blog → Manage Posts →
>    New Post. For each queued row, paste in:
>    - Title: the row's `title`
>    - Body: the row's `body_html`. Paste it as formatted content, or switch the editor to its
>      HTML/source view if it has one, so the headings, bullets and bold text come through.
>    - Image: open the row's `cover_link` (a direct Google Drive download link), download the PNG,
>      upload it, and set the alt text to `cover_alt`. If the link is empty or fails, tell me and skip the image.
>    Save it as a draft, then repeat for the remaining rows.
> 3. Add post details. Open each draft and click Post Settings. Then:
>    - Subtitle: replace the template placeholder line ("This is a subtitle for your new post")
>      with the row's `meta_description`. Never leave placeholder text in a draft.
>    - Author: set it to "No Author".
>    - Tags: use at most 3 tags, the first 3 in `tags`. Reuse an existing AppFolio tag with the same
>      name if there is one. Create a new tag only if none exists, and never create a blank or
>      unnamed tag. Never attach any other existing tag (for example "Care Tips"). After
>      saving, check the post shows only those tags.
>    - SEO description: `meta_description`. Set the slug to `slug` and the SEO title to
>      `seo_title` if those fields exist.
>    - Image alt text: `cover_alt`, set when you upload the cover.
>    - Skip `faq_jsonld`. AppFolio generates schema markup itself when a post is published.
>    - Replace the editor's stock template image with the cover. If the row has no cover, tell me
>      and leave it for me to fix. Do not schedule a post that still shows the stock image
>      unless I say so.
> 4. Schedule the go-live dates. Do NOT click Publish. Show me a short summary of every draft
>    (title, fields filled, fields you could not fill) and wait for my OK. Then, for each post, click the arrow next to
>    Publish in the top-right corner, choose Schedule Post, and pick the date and time I gave
>    you, one post per date. AppFolio then publishes each post automatically on that date. If I
>    gave no dates, leave the drafts unscheduled and ask me.
>    After each post is scheduled, go back to n8n and change that row's `status` from `queued`
>    to `scheduled`.
> 5. If anything looks different from what I described, or you are unsure which button does what,
>    stop and ask me. Never delete or edit existing posts.

## Notes

- n8n fills `zuma_publish_queue` automatically each time you tap 🚀 Publish in Telegram.
- Posts are saved to the queue first, so you can run `/start` several times, then batch-create and schedule a month of posts in one sitting. They still have to be entered by hand (or by the assistant); AppFolio then publishes each one on its scheduled date.
- The first run should be a test with a single post. Confirm the formatting looks right on the
  live page before queuing more.
