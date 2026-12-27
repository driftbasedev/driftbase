---
layout: ../../layouts/Doc.astro
title: Sync to Algolia
description: Keep an Algolia index in sync with a Postgres table using Driftbase, covering index settings, source and sink config, deletes and backfilling existing rows.
---

This guide syncs an `articles` table, with its author and tags, into an Algolia `articles`
index that supports filtering by tag and ranks newer articles first.

## Set the index settings first

Driftbase writes records but leaves index settings to you, so keep them in version control
next to your app. Apply these once, in the Algolia dashboard or with an Algolia API client:

```json
{
  "searchableAttributes": ["title", "body", "author"],
  "attributesForFaceting": ["filterOnly(tags)", "author"],
  "customRanking": ["desc(published_at)"]
}
```

`customRanking` needs a number, so the query below sends `published_at` as a Unix timestamp.

## Configure the source and sink

```toml
[source.main]
url = "env:DATABASE_URL"
slot = "driftbase_main"
publication = "driftbase_main"

[sink.search]
type = "algolia"
app_id = "env:ALGOLIA_APP_ID"
api_key = "env:ALGOLIA_ADMIN_KEY"
batch_size = 500
```

The source role needs the `REPLICATION` attribute and the database must run with
`wal_level = logical`. See the [configuration reference](/configuration) for every option.

## Define the pipeline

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

Renaming a tag updates every article that carries it, and changing a user’s display name
updates all of their articles.

## Handle deletes

A `DELETE` on `articles` removes the record from the index. So does a row that stops matching
the query: when an article is unpublished, `WHERE a.published_at IS NOT NULL` no longer
matches it and Driftbase deletes the record just as it would for a `DELETE`.

To keep deleted records in the index and filter them out at query time instead, set
`on_delete = "soft"` on the pipeline. Driftbase then sets `_deleted: true` on the record.

## Backfill existing rows

`drift sync` backfills existing rows the first time the pipeline starts. After changing the
query, backfill again:

```sh
drift backfill --pipeline articles
```

Live changes keep streaming while it runs. See [Run a backfill](/guides/backfills) to pause,
resume or throttle it.

## Check it

```sh
drift sync --pipeline articles
drift status
```

`drift status` shows documents written, current lag and the last applied LSN for each
pipeline. Algolia indexes asynchronously, so a record can take a moment to become searchable
after Driftbase reports it written.
