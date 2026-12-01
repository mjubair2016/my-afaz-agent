# Facebook MCP

Manage one Facebook **Page** through the Graph API, via the open-source MCP server
[HagaiHen/facebook-mcp-server](https://github.com/HagaiHen/facebook-mcp-server.git)
(pinned commit `61b2128555d7582b19daf772186c03bc051c1c05`).

## Scope — read this first

- **Page only.** Every tool acts on the single Page named by `FACEBOOK_PAGE_ID`.
  It cannot read a personal profile's friends list, timeline, or inbox — for the
  personal profile use the built-in `facebook_cli` connector instead.
- The server speaks Graph API `v22.0` at `graph.facebook.com`.
- **40 tools verified by `list-tools`** (2026-11-30, dummy token): posting,
  scheduling, comment replies/moderation (hide/unhide/delete/bulk), insights
  (impressions, reach, clicks, reactions, shares, engaged users, top commenters),
  fan count, scheduled-post listing, Page info, and Page DMs (`send_dm_to_user`).
- Write tools (post, delete, hide, DM) need Boss's approval each time — never
  run them silently.

## Auth

- Connection: `custom.facebook-mcp` (API key, placement `query_param:access_token`,
  host `graph.facebook.com`). The credential **must be a Facebook Page access
  token — a user access token does NOT work** for most tools: under the new
  Pages experience, `/{page-id}/posts`, feed posts, comments and insights
  reject user tokens (`OAuthException 190, subcode 2069032, "A Page access token
  is required"`). Verified 2026-11-30: with a user token, `get_page_info`
  worked but `get_page_posts` failed with that error.
- The token is stored in the Secure Vault; it is never in a file. The client
  passes a surrogate in `FACEBOOK_ACCESS_TOKEN` and Muse swaps in the real
  credential only on an approved request to `graph.facebook.com`.
- `FACEBOOK_PAGE_ID` is not a secret — it is passed as an environment variable
  at call time. **ভুল থেকে শেখা Page ID per the token's own `/me/accounts`
  list: `1561796923683442`** (verified 2026-11-30). NOTE: an older record said
  `61596689475929` — the token's list is authoritative; treat 61596689475929 as
  unverified until checked.
- The first token Boss entered (2026-11-30 23:01) was a **user token** managing
  8 Pages: ভুল থেকে শেখা, Safi Trading, Safi Trading Int., Safi Jubair Vlog,
  Safi Apparels, Safi Fashion, Safi Export Zone, Bazaar Ghaat. The ICP page
  (iip.invest) is NOT among them — this token cannot manage it.

### How Boss creates the token

1. Open [Graph API Explorer](https://developers.facebook.com/tools/explorer).
2. Pick his Facebook app (create one at developers.facebook.com if needed).
3. Click **Generate Access Token**, add permissions: `pages_manage_posts`,
   `pages_read_engagement`, `pages_read_user_content`, `pages_messaging`,
   `pages_show_list`, `read_insights`.
4. **Do NOT paste the token from step 3** — that is a user token and the Page
   tools reject it. Instead run `me/accounts` in the Explorer and copy the
   `access_token` shown next to the Page (ভুল থেকে শেখা).
5. Paste that Page token on the secure entry page (the "Add a custom connector"
   link). Explorer tokens are short-lived (about 1–2 hours) — for lasting access
   exchange it for a long-lived token (60 days) from the app dashboard; otherwise
   the token must be re-entered when it expires.

## Install (done 2026-11-30)

- Server copied to `~/workspace/custom-connectors/custom.facebook-mcp/`
  (`server.py`, `manager.py`, `facebook_api.py`, `config.py`).
- Python venv at `.venv/`, deps installed from `requirements.txt` with
  `mcp` pinned to `>=1,<2` (the server uses the v1 `FastMCP` API; `mcp` 2.x
  renamed it) plus `mcp[cli]` (the `mcp run` entrypoint).
- `server.py` has no `__main__` block — it must be launched as
  `.venv/bin/mcp run server.py`, which is what `bin/client.py` does.
- Code reviewed 2026-11-30: only Graph API calls, no exfiltration, no extra
  network hosts. `requirements.txt`: `mcp`, `python-dotenv`, `requests`.

## Client

Stdio MCP client (official `mcp` SDK session) at:

```text
~/workspace/custom-connectors/custom.facebook-mcp/bin/client.py
```

```text
FACEBOOK_ACCESS_TOKEN=<surrogate> FACEBOOK_PAGE_ID=<page-id> \
  ~/workspace/custom-connectors/custom.facebook-mcp/.venv/bin/python \
  ~/workspace/custom-connectors/custom.facebook-mcp/bin/client.py list-tools

FACEBOOK_ACCESS_TOKEN=<surrogate> FACEBOOK_PAGE_ID=<page-id> \
  ~/workspace/custom-connectors/custom.facebook-mcp/.venv/bin/python \
  ~/workspace/custom-connectors/custom.facebook-mcp/bin/client.py call-tool \
  --name <tool> --arguments-file <path-to-json>
```

Arguments go in a workspace JSON file (one object). Keep credentials out of it.
The client exits 1 when a tool result carries `isError`. A transport success is
not a tool success — read the returned JSON.

## Verified operations

- `list-tools` — 40 tools, verified 2026-11-30 (dummy token, no Graph call).
- `call-tool get_page_info` with a dummy token — reached Graph API and returned
  `OAuthException code 190 "Invalid OAuth access token"` — proving the server,
  client, and API path work.
- `call-tool get_page_info` with the stored token (2026-11-30 23:01) — **WORKED**:
  returned ভুল থেকে শেখা, id `1561796923683442`, Digital creator. First real
  credential proof.
- `call-tool get_page_posts` with a user token — failed as expected
  (`190, subcode 2069032, Page token required`).
- **Page token stored 2026-11-30 23:08 (reconnect) — FULLY VERIFIED:**
  `get_page_info` + `get_page_posts` both work; posts read back are the real
  ভুল থেকে শেখা posts (#4 phone-before-sleep 30 Nov, #3 medicine expiry 30 Nov,
  OTP 29 Nov, salary 29 Nov). Multi-page: one PAGE_ID per run; loop over pages
  for the same post. Other 7 pages need their own Page tokens (not yet stored).
- All other tools: **untested** until run with the Page token. Verify with a
  harmless read before any write.

## Multi-page management (Boss, 2026-11-30 23:14)
- Design: one Page token per page, one provider per page (a stored credential
  is single-valued, so pages cannot share one). Registry: `pages.yaml`.
- Runner: `bin/fb-run.py [--provider custom.facebook-mcp-<slug>] <PAGE_ID>
  call-tool ...` — default provider is `custom.facebook-mcp` (ভুল থেকে শেখা).
- Token source for every page: Graph API Explorer -> `me/accounts` -> the
  `access_token` shown next to that page. Paste it on that page's capture link
  (provider `facebook-mcp-<slug>`). Verify each new token with
  `get_page_info` + `get_page_posts` before any write.
- **Page ID lesson (2026-12-01 ~00:32): `profile.php?id=` is the PROFILE id,
  not the Graph page id — using it gives Graph 100/33 "object does not
  exist". Get the real page id from `facebook-cli pages list` or
  `me/accounts`. Example: Mafars page `1401329669739475`, profile
  `61597015743848`. Full multi-page status: `MULTI-PAGE-SYSTEM.md`.
- Capture links created 2026-11-30 23:1x for the 7 remaining pages (see
  pages.yaml): Safi Trading, Safi Trading Int., Safi Jubair Vlog,
  Safi Apparels, Safi Fashion, Safi Export Zone, Bazaar Ghaat.
- Posting to N pages = N calls, one per page (the server takes one PAGE_ID
  per run). Same post can be looped across pages.
- Explorer tokens are short-lived (~1-2h). On expiry, re-paste via a
  reconnect capture for that provider; a 60-day long-lived token needs the
  app dashboard (flag to Boss).

## Routing decision (Boss, 2026-12-01 00:14)
- Verified 2026-12-01 00:1x via SolMarrow `list_accounts` (workspace
  ef60f092-428b-4986-88e7-e23a96c2cd09): the ONLY connected account in SolMarrow
  is LinkedIn ("Engr. Md. Jahidul Hasan", active). **No Facebook account was
  ever connected in SolMarrow** — so there is nothing Facebook to remove
  from SolMarrow.
- Routing from now: **Facebook Page work -> this MCP** (ভুল থেকে শেখা live;
  other Pages as their tokens arrive). **Personal-profile Facebook posts
  stay on the built-in `facebook_cli`** — the MCP is Page-only and cannot
  post to a personal profile. **SolMarrow keeps LinkedIn only** (its only
  connected account here).

## Recovery

- `401/403`: first confirm the request carried the credential; then check the
  token value, its expiry (Explorer tokens last ~1–2 hours), and the granted
  scopes. Re-enter the token via `credentials.request_api_access` with
  `reconnect: true` only when a request that carried it is still rejected.
- `mcp` 2.x installed by mistake breaks the server (`FastMCP` renamed) — pin
  `mcp>=1,<2` and reinstall `mcp[cli]`.
- If the server exits silently on launch, it was started as `python server.py`
  — use `mcp run server.py` instead.

## Related skills

- Social media branding work lives in `~/workspace/social-media-marketing/`.
- Personal-profile Facebook work uses the built-in `facebook_cli` connector.
