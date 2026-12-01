# Fiverr MCP

- `custom.fiverr-mcp` connects Muse to Fiverr's official hosted MCP server at `https://mcp.fiverr.com/mcp` and lets you search the Fiverr marketplace for freelancers, check a seller's profile, gigs and reviews, and scope a project with Mira.

- The server is public and unauthenticated. Fiverr's documentation states that no API key and no Fiverr login are needed to search, so there is no registered credential and the client sends no Authorization header.

- The helper is `~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py` and it speaks Streamable HTTP JSON-RPC with protocol versions 2025-11-25, 2025-06-18 and 2025-03-26.

## Connect

- There is nothing to connect. The server needs no key, no login and no OAuth, so no `credentials.request_api_access` call applies and no credential is registered.

- The endpoint is fixed in the client and the client refuses any other host, any query string, any fragment, any user info and any port other than 443.

- Prove access with a harmless read before the first real use:

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py list-tools
```

## Credentials

- This connector holds no credential. The client never calls `dynamic_credentials.py` and never sends a secret.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests. This client follows no redirects at all.

- The server cannot return a 401 or 403 for missing credentials because it takes none. A 401 or 403 would mean Fiverr changed the server to require auth, so stop and re-read the official documentation before trying again.

## Find freelancers

- Search the marketplace in plain language and get up to five matching sellers per call, with username, display name, photo, rating, country, languages, skills, completed orders and response time.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name find_freelancers --arguments-file /tmp/fiverr-args.json
```

- Write the arguments as one JSON object in a workspace file. The brief is required and the filters are optional.

```json
{
  "brief": "logo designer for a small business launch",
  "filters": {"budget": [50, 200]}
}
```

- The budget filter is a price range as `[min, max]` in dollars. The seller level filter accepts `level_one_seller`, `level_two_seller` or `top_rated_seller`. The language filter takes ISO 639-1 codes and the location filter takes ISO 3166-1 alpha-2 country codes. The delivery time filter is a maximum in days.

- This operation only reads public marketplace data. It changes nothing.

- Verified 2026-11-29 with the brief above and a 50 to 200 dollar budget. The server returned five sellers in about three seconds.

## Check a seller profile

- Read one named seller's background, location and languages for a credibility check before shortlisting.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name get_seller_profile --arguments-file /tmp/fiverr-args.json
```

- The arguments file holds one JSON object with the seller's Fiverr username.

```json
{
  "username": "saifurrahman471"
}
```

- This operation only reads public data. It changes nothing.

- Verified 2026-11-29 for `saifurrahman471`. The server returned Saifur Rahman from Bangladesh with fluent English.

## Check a seller rating summary

- Read one named seller's average rating and review count for a quick answer on whether the seller is worth hiring.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name get_seller_reviews_summary --arguments-file /tmp/fiverr-args.json
```

- The arguments file holds one JSON object with the seller's Fiverr username.

```json
{
  "username": "saifurrahman471"
}
```

- This operation only reads public data. It changes nothing.

- Verified 2026-11-29 for `saifurrahman471`. The server returned an average rating of 4.8 from 44 reviews.

## List a seller gigs

- Read the services one named seller currently has published, with prices. The list is paginated with a limit of 10 to 50 and a default of 20.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name list_seller_gigs --arguments-file /tmp/fiverr-args.json
```

- The arguments file holds one JSON object with the seller's Fiverr username and an optional limit and end cursor.

```json
{
  "username": "saifurrahman471",
  "limit": 20
}
```

- Only published gigs are included, so a page may return fewer than the limit. Keep requesting pages with the returned cursor until `has_next_page` is false.

- This operation only reads public data. It changes nothing.

- Untested. The tool is allowed in the client but has not been run yet.

## List a seller reviews

- Read the actual text of reviews left for one named seller, newest first or ranked by relevance. The list is paginated with a limit of 10 to 50 and a default of 20.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name list_seller_reviews --arguments-file /tmp/fiverr-args.json
```

- The arguments file holds one JSON object with the seller's Fiverr username and an optional sort order, limit and end cursor.

```json
{
  "username": "saifurrahman471",
  "sort_by": "recent",
  "limit": 20
}
```

- This operation only reads public data. It changes nothing.

- Untested. The tool is allowed in the client but has not been run yet.

## Get a freelancer overview

- Read one named seller's bio, notable clients, services, review summary and latest reviews in a single call for the freelancer details view.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name get_freelancer_overview --arguments-file /tmp/fiverr-args.json
```

- The arguments file holds one JSON object with the seller's Fiverr username.

```json
{
  "username": "saifurrahman471"
}
```

- This operation only reads public data. It changes nothing.

- Untested. The tool is allowed in the client but has not been run yet.

## Scope a project with Mira

- Talk to Mira, Fiverr's headhunter, when the user wants help with the hiring itself, such as writing or scoping a brief, working out what the work could cost, or choosing between options.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name talk_to_mira --arguments-file /tmp/fiverr-args.json
```

- The arguments file holds one JSON object with the user's message in their own words. Later turns in the same conversation pass back the `workspace_key` and `turn_id` from the earlier reply.

```json
{
  "message": "I need a 30 second animated explainer for social ads"
}
```

- This operation starts a scoping conversation with Mira. It places no order and spends no money.

- Untested. The tool is allowed in the client but has not been run yet.

## Take a brief to Fiverr

- Get the one-click way to sign in or sign up on Fiverr and carry a finished Mira brief with you, so you can see matches, get quotes and hire.

```text
python3 ~/workspace/custom-connectors/custom.fiverr-mcp/bin/client.py call-tool --name take_brief_to_mira --arguments-file /tmp/fiverr-args.json
```

- Call it only when a `talk_to_mira` result carries `briefReady`. Pass the `workspace_key` from that conversation.

```json
{
  "workspace_key": ""
}
```

- This operation only returns a link. Signing in, messaging, ordering and paying happen on Fiverr itself and always need a person.

- Untested. The tool is allowed in the client but has not been run yet.

## Recover from errors

- `MCP returned HTTP 401` or `HTTP 403` means Fiverr changed the server to require auth. Stop and re-read the official documentation at `https://www.fiverr.com/mcp/documentation` before trying again.

- `MCP request did not complete` means the request timed out or the connection dropped after 45 seconds. Check the current state with a read before trying again, because the first request may have completed.

- `MCP server did not negotiate a supported tool protocol` means the server changed its protocol versions. Re-read the server's `tools/list` response and update the protocol list in the client.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- This connector is buyer side only. It searches for freelancers to hire and checks their public profiles, gigs and reviews.

- It cannot manage the user's own seller account. It has no tool for publishing or editing a gig, reading orders or the inbox, messaging a buyer, or withdrawing money. Those actions happen on Fiverr itself and always need a person.

- It cannot hire or pay a freelancer. Picking a freelancer, ordering and paying happen on Fiverr.

- The `submit_feedback` tool is deliberately not allowed in the client. It exists only for a widget feedback form and is not a user task.

- Results come from Fiverr's public marketplace. A seller's listed price is their asking price, not a quote, and availability can change.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
