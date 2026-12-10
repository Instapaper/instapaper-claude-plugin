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
