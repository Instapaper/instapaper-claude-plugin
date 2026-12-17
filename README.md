# Instapaper for Claude

Save, read, and organize your Instapaper library from Claude.

This plugin connects Claude to Instapaper's hosted MCP server at
`https://mcp.instapaper.com/mcp` and adds skills that guide how Claude finds,
reads, saves, and files your articles.

## Requirements

An Instapaper account with an active Instapaper Premium subscription.

## Install

In Claude Code:

```
/plugin install instapaper --marketplace Instapaper/instapaper-claude-plugin
```

## Things to try

- "Show me my newest unread articles."
- "Save this page to Instapaper."
- "Summarize an article from my Instapaper library."
- "Move my saved articles about urban planning to a new folder and tag them."
- "Save this plan to Instapaper."

## Skills

| Skill | Use it to |
| --- | --- |
| `instapaper-reading` | Find saved articles, read or summarize their text, and get links to open them in Instapaper. |
| `instapaper-save-article` | Save a web page by URL, optionally to a folder or with tags. |
| `instapaper-save-markdown` | Save a standalone Markdown document, such as a plan, spec, or report, as a private article. |
| `instapaper-save-chat` | Save the conversation, or selected exchanges from it, as a private transcript. |
| `instapaper-organize-articles` | Create and rename folders, move articles, and add or remove tags. |

## What the server's tools can do

The plugin's MCP server (`https://mcp.instapaper.com/mcp`) acts only on the
signed-in user's own Instapaper library. Its tools can read, save, change, and
**permanently delete** items in that library. They cannot send email or
messages, publish or share anything publicly, make payments or change a
subscription, or change who can access an account or its content. They cannot
make a folder public. If you have already made a folder public in Instapaper,
saving or moving an article into it shows that article on your public profile,
as it would in the Instapaper app; otherwise what the tools save is private.

**Delete (permanent, cannot be undone):**

| Tool | What it does |
| --- | --- |
| `delete_articles` | Permanently deletes up to 250 saved articles, along with their highlights and comments. |
| `delete_note` | Permanently deletes one highlight and its comment. |
| `delete_folder` | Deletes one folder. The articles in it stay in the library. |

**Save and change (writes to the user's library):**

| Tool | What it does |
| --- | --- |
| `save_article` | Saves a web page by URL, optionally to a folder and with tags. |
| `save_markdown` | Saves a Markdown document as a private article. |
| `save_chat_transcript` | Saves the conversation, or selected exchanges, as a private article. It never creates a public share link. |
| `update_article` | Changes an article's title, description, reading progress, archive state, or folder. |
| `move_articles` | Moves up to 250 articles to a folder, Home, or Archive. |
| `set_articles_liked` | Likes or unlikes up to 250 articles. |
| `tag_articles` | Adds tags to up to 250 articles, creating tags that don't exist yet. |
| `untag_articles` | Removes tags from up to 250 articles. |
| `create_note` | Creates a highlight on an article, with an optional comment. |
| `update_note_comment` | Replaces or clears a highlight's comment. |
| `create_folder` | Creates a folder. |
| `rename_folder` | Renames a folder. |

**Read only:** `list_articles`, `search_articles`, `get_article`,
`get_article_content`, `list_notes`, `search_notes`, `list_folders`, and
`list_tags`.

Tools that delete require the `library:delete` permission, and tools that
save or change require `library:write`, both granted when you connect your
account. The server marks its delete tools as destructive.

## Connecting your account

The first time Claude uses Instapaper, it opens Instapaper in your browser so
you can sign in and approve access. The consent screen lists the permissions
being requested:

- `library:read`: read your articles, notes, folders, and tags.
- `library:write`: save and modify your articles, notes, folders, and tags.
- `library:delete`: delete your articles, notes, and folders.

You can revoke access at any time from
[Applications](https://instapaper.com/settings/applications) in your
Instapaper settings.

## Privacy and support

- [Privacy policy](https://instapaper.com/about-legal/legal/privacy-policy)
- [Terms of service](https://instapaper.com/about-legal/legal/terms-of-service)
- [Help and documentation](https://instapaper.com/docs)
