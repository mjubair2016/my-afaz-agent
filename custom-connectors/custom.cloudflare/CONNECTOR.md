# Cloudflare

- `custom.cloudflare` connects Muse to the Cloudflare API through a scoped API token and calls only `api.cloudflare.com`.

- The token is scoped to Edit zone DNS for the ecomex.cloud zone only. The zone id is `a8a32923a3538b9c8ae6a0f715bd60b9`.

- The OAuth MCP route was tried and abandoned. It failed with missing required parameters. The token route is the working one.

- Helpers live in `~/workspace/custom-connectors/custom.cloudflare/bin/`. `client.py` lists and creates DNS records and reads and updates SSL settings.

- The credential for this connector is not yet registered on this machine. It is an owner-only blocker. Register it before running any command below.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect:

```json
{
  "provider": "cloudflare",
  "auth_scheme": "api_key",
  "placement": "bearer_header",
  "api_hosts": ["api.cloudflare.com"]
}
```

- Before the first change in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/client.py verify-zone
```

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## Verify the zone

- This reads the ecomex.cloud zone and confirms the token can reach it. It changes nothing.

```text
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/client.py verify-zone
```

- The output shows the zone name, its status and its plan. If the zone id does not match `a8a32923a3538b9c8ae6a0f715bd60b9`, stop and check the token scope.

## List DNS records

- This lists DNS records for the zone, optionally filtered by name or type. It changes nothing.

```text
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/client.py list-dns --name solixoo.ecomex.cloud --type A
```

- The output shows each record id, type, name, content, proxied flag and TTL. Keep the record id when you plan to change or delete that record.

## Create a DNS record

- This creates one DNS record in the zone. Use it for new subdomains, mail records and verification records.

```text
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/client.py create-dns --type A --name app.ecomex.cloud --content 72.62.228.196 --proxied false
```

- The `--type` value is one of A, AAAA, CNAME, TXT or MX. The `--content` value is the address or target. Pass `--proxied true` only when the record must go through the Cloudflare proxy.

- The output shows the new record id. Read the record list back after creating it.

## Update SSL settings

- This sets the SSL mode, the Always Use HTTPS switch and the minimum TLS version for the zone. The values verified live in the original setup are SSL strict, Always HTTPS on and minimum TLS 1.2.

```text
python3 ~/workspace/custom-connectors/custom.cloudflare/bin/client.py set-ssl --mode strict --always-https true --min-tls 1.2
```

- The `--mode` value is one of off, flexible, full or strict. Pass `--always-https` and `--min-tls` only when you want to change them.

## Recover from errors

- A 403 means the token lacks the permission for that call. Check that the token is scoped to Edit zone DNS for the ecomex.cloud zone and recreate it with the right scope when it is not.

- A 404 on a zone call means the zone id is wrong or the token cannot see the zone. Re-check the zone id `a8a32923a3538b9c8ae6a0f715bd60b9`.

- A 429 means the API rate limit was hit. Wait and retry the read once. Do not retry a write until you have read the current state.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- The token reaches only the ecomex.cloud zone and only DNS editing plus zone settings. It cannot manage other zones or the account.

- The helper does not delete DNS records. Delete a record from the Cloudflare dashboard or add a delete command after testing it.

- The operations in this doc are untested on this machine because the credential is not registered yet. The verified facts come from the original setup on 2026-11-27.

## Related skills

- [Cloudflare Deploy](~/workspace/custom-skills/cloudflare-deploy/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
