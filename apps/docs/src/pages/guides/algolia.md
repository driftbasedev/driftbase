---
layout: ../../layouts/Doc.astro
title: Sync to Algolia
description: Keep an Algolia index in sync with a Postgres table using Driftbase, including index settings, nested documents, handling deletes and backfilling existing rows.
---

This guide syncs an `articles` table, with its author and tags, into an Algolia `articles`
index that supports filtering by tag and ranks newer articles first.

## Create the index settings first

Driftbase writes records but leaves index settings to you, so they live in version control
next to your app. Set searchable attributes, facets and ranking once, in the Algolia dashboard
or with any Algolia API client:

```json
{
  "searchableAttributes": ["title", "body", "author"],
  "attributesForFaceting": ["tags", "author"],
  "customRanking": ["desc(published_at)"]
}
```

Algolia ranks on numbers, not dates, so the pipeline below sends `published_at` as a Unix
timestamp.

## Define the pipeline

Set up the source as in [getting started](/getting-started), then add the pipeline:

```toml
[[pipeline]]
source = "main"
sink = "search"
index = "articles"
query = """
SELECT a.id, a.title, a.body,
       extract(epoch FROM a.published_at)::bigint AS published_at,
       u.display_name AS author,
       coalesce(array_agg(t.name) FILTER (WHERE t.name IS NOT NULL), '{}') AS tags
FROM articles a
JOIN users u ON u.id = a.author_id
LEFT JOIN article_tags at ON at.article_id = a.id
LEFT JOIN tags t ON t.id = at.tag_id
WHERE a.published_at IS NOT NULL
GROUP BY a.id, u.display_name
"""
```

Renaming a tag now updates every article that carries it, and changing a user’s display name
updates all of their articles.

## Handle deletes

A `DELETE` on `articles` removes the record from the index. The
`WHERE a.published_at IS NOT NULL` clause matters too: when an article is unpublished, its row
still exists but no longer matches the query, and Driftbase deletes the record just as it would
for a `DELETE`.

## Backfill existing rows

To copy the rows already in `articles` into the index, see [Run a backfill](/guides/backfills).

## Check it

```sh
drift sync --pipeline articles
drift status
```

`drift status` shows documents written, current lag and the last applied LSN for each
pipeline. Algolia indexes asynchronously, so a record can take a moment to become searchable
after Driftbase reports it written.
