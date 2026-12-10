---
name: instapaper-organize-articles
description: Organize an Instapaper library with folders and tags. Use to browse, create, or rename folders, move saved articles between folders, Home, and Archive, or browse, apply, remove, and replace article tags.
---

# Instapaper Organize Articles

Move articles to a folder to give them a destination. Use tags to group
articles by topic across folders. For requests for ideas or an open-ended
cleanup, propose folders, tags, and affected articles before making changes.

## Find the articles

Use `search_articles` for a title or topic, or `list_articles` to browse a
collection. Use `collection: "all"` when the user means the entire library.
Resolve ambiguous article or destination matches before changing anything.
For a bulk operation, finish paging through the matching results and collect
their IDs before making a change that alters the source collection.

## Folders

- Use `list_folders` to find writable folders and their `folder_id` values.
  To see a folder's unarchived articles, use `list_articles` with
  `collection: "folder"` and that ID.
- Use `create_folder` for a requested new folder and `rename_folder` to
  change an existing folder's title. Reuse a matching folder when the user
  asks to file articles there.
- Use `move_articles` with up to 250 resolved article IDs per call and the
  destination `folder_id`. Use `0` for Home and `-1` for Archive.

## Tags

- Use `list_tags` to see existing tag names and article counts. To browse
  articles under a tag, use `list_articles` with `collection: "tag"` and its
  name or slug.
- Use `tag_articles` to add tags and `untag_articles` to remove tags from
  selected articles. Both take up to 250 `article_ids` and 100 `tag_names` per
  call. Reuse matching tags when possible. Adding a requested tag can create
  it if it does not yet exist.
- To replace a tag on a set of articles, apply the replacement first.
  Remove the old tag only from articles that have the replacement. This
  retags the selected articles. There is no library-wide tag rename or
  delete tool.

Advance the `offset` while `has_more` is true when listing a complete
collection or resolving a match. Report the confirmed destinations, tags,
article counts, and any failed batches.
