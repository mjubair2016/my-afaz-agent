# Hostinger Mail

- `custom.hostinger-mail` connects Muse to Hostinger Mail through its REST API at `https://api.mail.hostinger.com`. It authenticates with the registered `api_key` credential and calls only `api.mail.hostinger.com`.

- Helpers live in `~/workspace/custom-connectors/custom.hostinger-mail/bin/`. `mail_client.py` runs the verified operations below.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect.

```json
{
  "provider": "hostinger-mail",
  "auth_scheme": "api_key",
  "placement": "bearer_header",
  "api_hosts": ["api.mail.hostinger.com"]
}
```

- Before the first change in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.hostinger-mail/bin/mail_client.py me
```

- Verified 2026-11-28: `me` returned order `OR21652d96dd65b6a589a6f387545c` and one mailbox, resourceId `ACf9efc1c9712fb00ed45df60677ce`, address `jubair@radiantsourcing.net`.

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## Get the authenticated account

- Returns the order the token is scoped to and the mailboxes it can manage. Use it first to get the mailbox resourceId needed for sending and listing.

```text
python3 ~/workspace/custom-connectors/custom.hostinger-mail/bin/mail_client.py me
```

- Output is `{"data": {"orderResourceId": "...", "mailboxes": [{"resourceId": "...", "address": "..."}]}}`.

## Send an email

- Sends a message from the managed mailbox. The API returns HTTP 204 when the message is accepted for delivery. It is dispatched within a few seconds and a copy is saved to INBOX.Sent. A delivery failure after acceptance is not reported on this call.

```text
python3 ~/workspace/custom-connectors/custom.hostinger-mail/bin/mail_client.py send --mailbox ACf9efc1c9712fb00ed45df60677ce --to jubair@radiantsourcing.net --subject "Radiant Sourcing - mail test" --text "This is a test mail from Radiant Sourcing to confirm the mailbox can send and receive."
```

- Verified 2026-11-28: sending the test above returned 204, and the message appeared in INBOX (uid 2345, 2026-11-28T17:09:42Z) and in INBOX.Sent (uid 89, 2026-11-28T17:09:45Z) with the same messageId.

## List messages in a folder

- Lists messages in a folder, newest first by default. Folder names are URL-encoded by the helper, for example `INBOX` and `INBOX.Sent`.

```text
python3 ~/workspace/custom-connectors/custom.hostinger-mail/bin/mail_client.py list-messages --mailbox ACf9efc1c9712fb00ed45df60677ce --folder INBOX --per-page 5
```

- Output is a paginated `data` list with uid, date, subject, from, to, messageId and attachments, plus a `pagination` object.

## Recover from errors

- A 401 means the API key is missing, wrong or revoked. Check the request carried the credential, then reconnect with the details above.

- A 403 means the token is not authorised for that mailbox or operation. Check the mailbox resourceId and the token scope in hPanel.

- A 422 means the send payload failed validation. Check that at least one of to, cc or bcc is present and that addresses are valid.

- A 429 means the API rate limit was hit. Wait and retry the read once. Do not retry a write until the current state has been read.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- Tokens are scoped to a single Hostinger order. Only mailboxes belonging to that order can be accessed.

- The Mail API is built for product and workflow email rather than high-volume bulk delivery. Radiant outreach stays at 5 to 10 mails per day in small batches, spaced out.

- Sending is not a delivery guarantee. A 204 means accepted for delivery, not delivered. Verify arrival by listing INBOX or INBOX.Sent.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
