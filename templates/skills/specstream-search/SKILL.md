---
name: specstream-search
description: Search the live web and read up to 20 pages, PDFs, Word or Excel files per call through SpecStream, on one key. Use when an answer needs its source page, or when the pages to cite refuse a plain fetch.
---

# SpecStream Search

SpecStream (https://specstream.ai) has two REST endpoints on one key: a web search that returns ranked sources (and, for a factual question, a short answer with the page it came from), and an extract endpoint that returns the main text of up to 20 URLs per call, including PDF, Word and Excel files. API reference: https://specstream.ai/agents.md

## When to use SpecStream vs. Exa vs. Serply vs. WebSearch

| Query shape | Use |
|---|---|
| "Companies building agent coordination layers" | Exa (conceptual, embedding match) |
| "What ranks on page 1 for `bun sqlite orm`" | Serply search (the Google ranking is the answer) |
| "When did Bun 1.2 ship its Postgres client?" | **SpecStream** search (the answer comes back with the page that states it) |
| "Read these 12 result pages and the two PDFs they link" | **SpecStream** extract (one call, text only, no page chrome) |
| "Pull the table out of this `.xlsx` or `.docx` link" | **SpecStream** extract (Excel and Word are read like pages) |
| "What is the official Bun docs URL?" | WebSearch (one concrete lookup) |

Use search to find the sources and extract to read them. A WebFetch that comes back blank, blocked or binary is the usual sign to hand the same URL to extract.

## Step 1. Get the API key

```bash
# Via MCP tool (preferred, handles secret resolution)
mcp__agent-swarm__get-config(key="SPECSTREAM_API_KEY", includeSecrets=true)
```

The value comes back at `configs[0].value`. Export it as `SPECSTREAM_API_KEY` or pass it inline. Keys come from https://specstream.ai/workspace/keys

## Step 2. Search

```bash
curl -sS -G 'https://api.specstream.ai/v1/web-search' \
  --data-urlencode 'q=When did Bun 1.2 ship its built-in Postgres client' \
  --data-urlencode 'num=5' \
  -H "Authorization: Bearer $SPECSTREAM_API_KEY"
```

- `q` (required): the question in everyday words, in any language, 1 to 2,000 characters. Quoted phrases are searched as phrases.
- `num`: how many sources to return. 10 is the default; more is allowed and priced per started block of 10.

Response (trimmed):

```json
{
  "data": {
    "kind": "fact",
    "answer": {
      "value": "January 22, 2025",
      "page": "https://www.wikidigit.com/article/bun-1-2-built-in-postgres-s3-text-lockfile",
      "sources": ["https://www.wikidigit.com/article/bun-1-2-built-in-postgres-s3-text-lockfile"],
      "seen_at": "2026-11-26T09:46:20+00:00"
    },
    "sources": [
      {
        "url": "https://www.i-programmer.info/news/167-javascript/17793-bun-12-adds-postgres-client.html",
        "title": "Bun 1.2 Adds Postgres Client",
        "site": "i-programmer.info",
        "snippet": "Bun 1.2 Adds Postgres Client Written by Ian Elliot Thursday, 30 January 2025 ...",
        "published": "2025-01-30"
      }
    ],
    "took_ms": 3868,
    "price_usd": 0.005
  }
}
```

Everything sits under `data`. The ranked list is `data.sources`, each with `url`, `title`, `site`, `snippet` and, when the page states one, `published`. `data.answer` is filled only for a question with one factual answer and is `null` otherwise; `answer.page` is the page to cite, not the search, and `answer.seen_at` is when that page was read.

## Step 3. Extract

```bash
curl -sS 'https://api.specstream.ai/v1/extract' \
  -H "Authorization: Bearer $SPECSTREAM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"urls": ["https://bun.com/docs/runtime/sqlite", "https://arxiv.org/pdf/1706.03762"], "format": "markdown"}'
```

`urls` takes 1 to 20 `http` or `https` URLs. `format` is `markdown` (the default), `text` or `html`.

The reply has `data.results`, one item per URL in the order sent, each with `url`, `status`, `title`, `text` and `read_from`:

- `status` is `ok`, `blocked`, `not_found`, `empty`, `unsupported`, `invalid_url` or `failed`. Only `ok` pages are charged.
- `read_from` is `live` for a read of the page now. When the live page refuses or is gone, SpecStream may answer from its own dated copy or a public archive capture: then `read_from` is `archive` and `captured_at` holds the date of that copy. Cite that date with the page.

## Step 4. Cite the page, not the search

A source row gives you a title, a snippet and a rank. For anything you will quote, extract the page and quote its `text`. If a search surfaces nothing relevant, write "not surfaced" rather than a plausible link.

## Quick gotchas

- The header is `Authorization: Bearer <key>`, not `X-Api-Key`.
- Read `status` before `text`. A 404 page still comes back with its own words in `text` and `status: "not_found"`, so a check on `text` alone mistakes an error page for content.
- `price_usd` on each reply is what the call cost: $0.005 for a search of up to 10 sources, $0.0008 per extracted page. A search with no sources and a page with no text cost nothing.
- Each extract URL gets up to 30 seconds and all URLs run at once, so batch the pages you need into one call instead of looping.
