# Hostinger

- `custom.hostinger` connects Muse to the hosted Hostinger MCP server at `https://mcp.hostinger.com` and calls only `mcp.hostinger.com`.

- It authenticates with OAuth 2.0 and dynamic client registration. The only scope is `mcp:use`.

- Helpers live in `~/workspace/custom-connectors/custom.hostinger/bin/`. `mcp_client.py` lists tools and calls them.

- The credential for this connector is not yet registered on this machine. It is an owner-only blocker. Register it before running any command below.

- The VPS this connector manages is id 1340130, hostname `srv1340130.hstgr.cloud`, IP `72.62.228.196`, KVM 2, running.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect. The resource is the canonical MCP resource URI from the server protected resource metadata, verified live on 2026-11-27:

```json
{
  "provider": "hostinger",
  "auth_scheme": "oauth2_code",
  "issuer_domain": "auth.hostinger.com",
  "authorization_url": "https://auth.hostinger.com/api/external/v1/oauth-server/authorize",
  "token_url": "https://auth.hostinger.com/api/external/v1/oauth-server/token",
  "token_endpoint_auth_method": "none",
  "scopes": "mcp:use",
  "resource": "https://mcp.hostinger.com",
  "revocation_url": "https://auth.hostinger.com/api/external/v1/oauth-server/token/revoke",
  "registration_url": "https://auth.hostinger.com/api/external/v1/oauth-server/register",
  "api_hosts": ["mcp.hostinger.com"]
}
```

- Before the first change in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.hostinger/bin/mcp_client.py list-tools
```

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## List tools

- This lists every tool the MCP server offers. It changes nothing. Run it first after connecting, because the tool list is only visible after OAuth.

```text
python3 ~/workspace/custom-connectors/custom.hostinger/bin/mcp_client.py list-tools
```

- The output shows tool names and their input schemas. The server exposes three tools named search, execute and multi-execute. Read the schema of the tool you need before calling it.

## Call a tool

- This calls one MCP tool with arguments from a JSON file. Add the exact tool name to `ALLOWED_TOOLS` in `mcp_client.py` after you have inspected its schema.

```text
python3 ~/workspace/custom-connectors/custom.hostinger/bin/mcp_client.py call-tool --name execute --arguments-file /tmp/hostinger-args.json
```

- The arguments file must hold a JSON object. The output shows the tool result. A result with `isError` true means the call failed and nothing was retried.

- After an uncertain write, inspect the current state with a read before trying again, because the first request may have completed.

## Recover from errors

- A 401 means the OAuth token is missing or expired. Reconnect with the details above.

- A 403 from the Hostinger edge means the request lacked a browser User-Agent. The helper sends a browser User-Agent on every request. Do not remove it.

- A 429 means the API rate limit was hit. Wait and retry the read once. Do not retry a write until you have read the current state.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- The `mcp:use` scope reaches everything the Hostinger account can do in hPanel, including purchases. Treat every write as a real account action and confirm it with the user first.

- The tool list is untested on this machine because the credential is not registered yet. The endpoint and the metadata in this doc were verified live on 2026-11-27.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
