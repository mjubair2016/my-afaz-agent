# Vercel Deploy

- `custom.vercel-deploy` connects Muse to the Vercel REST API through an API token and calls only `api.vercel.com`.

- It deploys a static frontend by uploading each file by SHA1 to `/v2/files` and then creating the deployment with `POST /v13/deployments`.

- Helpers live in `~/workspace/custom-connectors/custom.vercel-deploy/bin/`. `deploy.py` uploads a directory and creates the deployment.

- The credential for this connector is not yet registered on this machine. It is an owner-only blocker. Register it before running any command below.

- The token cannot list teams. Always pass the team id `team_OrVmfUzk9d2GYvcZ06z2Mi62` on every call.

- The Agentic OS project id is `prj_agUtmbRMhLS2bqVBnfOMjav5DohN`. Its live URL is `https://agentic-os-ecomexs-projects.vercel.app`.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect:

```json
{
  "provider": "vercel-deploy",
  "auth_scheme": "api_key",
  "placement": "bearer_header",
  "api_hosts": ["api.vercel.com"]
}
```

- Before the first deploy in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.vercel-deploy/bin/deploy.py verify --project prj_agUtmbRMhLS2bqVBnfOMjav5DohN
```

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

- Two earlier tokens were read-only and failed deployment creation with 403. The working token needs Full Access. If deployment creation returns 403, the token scope is the first thing to check.

## Verify the project

- This reads the Agentic OS project and confirms the token can reach it. It changes nothing.

```text
python3 ~/workspace/custom-connectors/custom.vercel-deploy/bin/deploy.py verify --project prj_agUtmbRMhLS2bqVBnfOMjav5DohN
```

- The output shows the project name and its latest deployment. If the project id is not found, stop and check the token and the team id.

## Deploy a directory

- This uploads every file under a directory by SHA1 and creates a production deployment for the Agentic OS project.

```text
python3 ~/workspace/custom-connectors/custom.vercel-deploy/bin/deploy.py deploy --dir ~/workspace/projects/agentic-os/web --project prj_agUtmbRMhLS2bqVBnfOMjav5DohN
```

- The helper skips files that Vercel already holds for the same SHA1. The output shows the deployment id, its URL and its state.

- Wait for the deployment state to become READY and open the returned URL before reporting that the deploy is live.

- The same deploy can be done with the Vercel CLI. Always pass the team flag:

```text
vercel deploy --prod --team team_OrVmfUzk9d2GYvcZ06z2Mi62
```

## Recover from errors

- A 403 on deployment creation means the token is read-only. Replace it with a Full Access token through the secure flow.

- A 400 on file upload means the SHA1 digest header did not match the file bytes. Recompute the digest and upload that file again.

- A 429 means the API rate limit was hit. Wait and retry the read once. Do not retry a deploy until you have read the current deployment state.

- After a failed or timed-out deploy, check the current deployment state with a read before trying again, because the first request may have completed.

## Limits

- The token cannot list teams. Every call must carry the team id `team_OrVmfUzk9d2GYvcZ06z2Mi62`.

- The helper deploys static files only. It does not run a build step. Build the frontend before deploying it.

- The operations in this doc are untested on this machine because the credential is not registered yet. The deploy flow, the team id and the project id come from the original setup on 2026-11-27.

## Related skills

- [Vercel Deploy](~/workspace/custom-skills/vercel-deploy/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
