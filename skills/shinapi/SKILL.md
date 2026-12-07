---
name: shinapi
description: "Use for facts about Japan, or anything Japanese sources cover, that may be newer than your training, whatever language the user asks in. Searches Japanese web pages and returns passages with their URLs and credit lines. Write the query in Japanese."
---

# ShinAPI

Search Japanese web pages. Write the query in Japanese whatever language the user asks in, and answer in the user's language. Cite each result's url and show its attribution. On out_of_scope, use a general web search.

## Ask

Every search takes a key, sent as `Authorization: Bearer $SHINAPI_KEY`, and costs $0.001.
A search that answers with an error costs nothing.

As an MCP tool: `search` at `https://api.shinapi.com/mcp`, over Streamable HTTP, with the same header.

Over HTTP:

```sh
curl https://api.shinapi.com/v1/search \
  -H "Authorization: Bearer $SHINAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "最新の消費者物価指数"}'
```

## Request

| Field | Type | Required | What it is |
| --- | --- | --- | --- |
| `query` | `string` | yes | Search query in Japanese. Translate the user's question; keep names such as NISA or iPhone as written. |
| `max_results` | `integer` | no | The most passages to return. |
| `include_domains` | `string[]` | no | Sites to search alone, each a host such as nta.go.jp: only passages of that host or of a host under it are returned. A suffix many sites share, such as go.jp or co.jp, names no one site and is refused. Where a site holds more passages than one search reads of it, the search says it is incomplete. |
| `exclude_domains` | `string[]` | no | Sites to leave out, each a host such as example.co.jp: no passage of that host or of a host under it is returned. |
| `exclude_text` | `string[]` | no | Phrases to leave out: no passage whose title or text holds one is returned, whatever its width or case. |

A query holds at most 512 characters.
`max_results` is 8 when left out and at most 32.
A passage left out by `exclude_domains` or `exclude_text` is passed over for the next, so a search may return fewer.
With `include_domains`, a search reads the passages of the sites named alone, and `out_of_scope` says they hold nothing on it.

## Response

| Field | Type | Required | What it is |
| --- | --- | --- | --- |
| `outcome` | `"answered" \| "no_match_in_scope" \| "out_of_scope"` | yes | answered: passages follow. no_match_in_scope: no passage answers the query as it was asked: the index holds its words, or the hint says how to ask again. out_of_scope: the index holds nothing on the question. |
| `hint` | `"ask_in_japanese" \| null` | yes | How to ask again where the search can tell, or null. ask_in_japanese: the query is a sentence in another language and found nothing, and only pages written in Japanese are indexed: ask again in Japanese. |
| `incomplete` | `boolean` | yes | True when a part of the index could not be reached in time: a passage may be missing, and an outcome other than answered is not final. |
| `results` | `object[]` | yes | The passages, the best first. |
| `request_id` | `string` | yes | This request's id. Name it when you write to us about a search. |

Act on the outcome:

- `answered`: answer from the passages alone. Cite each one's `url`, and show its `attribution` wherever its
  `text` is shown.
- `no_match_in_scope`: no passage answers the query as it was asked. Where `hint` is `ask_in_japanese`, the
  query was a sentence in another language: ask again in Japanese. Otherwise the sources hold the question's
  words and no passage says it: ask again in other words, or say the sources do not say it, and do not guess.
- `out_of_scope`: ShinAPI indexes nothing on it. Ask a general web search instead.
- `incomplete` true: a part of the index did not answer in time. Ask again before concluding.

## A result

| Field | Type | Required | What it is |
| --- | --- | --- | --- |
| `title` | `string` | yes | The document's title. |
| `url` | `string (uri)` | yes | Where the publisher serves the document. |
| `publisher` | `string` | yes | Who published it, as the publisher names its own site, or its host where it does not. |
| `published_at` | `string (date) \| null` | yes | The date the publisher gives the document, or null when it gives none. |
| `author` | `string \| null` | yes | Who wrote the document, as the publisher names them, or null when it names no one. |
| `image` | `string (uri) \| null` | yes | The image the publisher shows the document by, or null when it gives none. |
| `favicon` | `string (uri) \| null` | yes | The icon of the publisher's site, or null where it was not read. |
| `last_changed_at` | `string (date)` | yes | The date its text was last seen to change. |
| `licence` | `"pdl-1.0" \| "gjstu-2.0" \| "cc-by-4.0" \| "cc0-1.0" \| "publisher-terms"` | yes | The terms the passage is published under: an open licence the source is known to publish under, or publisher-terms when the publisher's own terms apply. |
| `attribution` | `string` | yes | The credit line. Show it wherever the passage is shown. |
| `score` | `number \| null` | yes | How far the passage answers the question, as a model that read both scored it. null where none did: the passage is past the first 16 found, or the model did not answer in time. |
| `text` | `string` | yes | The passage as published, in Markdown. |

## Errors

| Field | Type | Required | What it is |
| --- | --- | --- | --- |
| `error` | `string` | yes | What went wrong, in English. |
| `code` | `"invalid_request" \| "unauthorized" \| "payment_required" \| "forbidden" \| "rate_limited" \| "not_found" \| "internal" \| "unavailable"` | yes | The same fact as a fixed word a program can branch on. |
| `request_id` | `string` | yes | This request's id. Name it when you write to us about a search. |

| Status | `code` | When |
| --- | --- | --- |
| 400 | `invalid_request` | The body is not JSON, or a field is missing or out of range. The error names it. |
| 401 | `unauthorized` | The key is missing, unknown, revoked or past its expiry. |
| 402 | `payment_required` | The workspace's balance is spent, or the key has spent its cap for the month. Top up or raise the cap in the console. |
| 403 | `forbidden` | The workspace is suspended. |
| 429 | `rate_limited` | Too many searches at once. Retry-After says how many seconds to wait. |
| 404 | `not_found` | The path is not served. |
| 500 | `internal` | The search failed on our side. |
| 503 | `unavailable` | No part of the index could be reached. Ask again. |

## Gotchas

- Only pages written in Japanese are indexed: write the query in Japanese whatever language the user asks in,
  keep a name such as NISA or iPhone as it is written, and answer the user in their own language.
- The order of `results` is the ranking. A `score` is null where no model read the passage, and says how
  far a passage reads like an answer, not that it is one.
- ShinAPI writes no answer of its own: every `text` is the publisher's words.

## Resources

- Docs: https://docs.shinapi.com
- OpenAPI: https://docs.shinapi.com/openapi.json
- llms.txt: https://docs.shinapi.com/llms.txt
