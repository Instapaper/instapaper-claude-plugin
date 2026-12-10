---
name: instapaper-save-article
description: Save an article, web page, or list of web URLs to Instapaper for later reading, optionally with a destination folder or tags. Use when the user wants to bookmark an existing page by URL.
---

# Save a web page to Instapaper

Use `save_article` when the user asks to save an existing web page. Use
`save_markdown` for a standalone document and `save_chat_transcript` for a
conversation. If the user names a page without providing its URL, use a known
link from the conversation or find the page with an available browsing tool.
Ask for the link if the intended page is unclear.

Pass the page URL as `url`. Supply a custom `title` or `description` only
when requested, and use `archived: true` when the user asks to save directly
to Archive. Pass either a named folder or Archive as the destination. Leave
redirect resolution at its default unless the user asks to skip following
redirects.

For a named folder, use `list_folders` to find its writable `folder_id`.
Paginate if needed. Resolve ambiguity before saving and create a missing
folder only when the user authorizes it. Pass requested tag names in `tags`.
If the user gives no destination or tags, use the tool defaults.

Call `save_article` once per distinct requested URL. Return the confirmed
`instapaper_url` as “Read in Instapaper” and identify any URLs that failed.
The tool returns a library entry and content parsing can happen later. Report
the confirmed save without promising that the article text is ready to read.
