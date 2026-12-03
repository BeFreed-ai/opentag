# BeFreed fork of OpenTag

This repository is `BeFreed-ai/opentag`, a fork of `first-tree-ai/opentag` (Apache-2.0). It is **not** an upstream
release and must not be presented as one (see `NOTICE`). Never open pull requests, issues or comments on the
upstream repository from our work; everything lands here first.

Baseline: upstream tag `v0.1.5` (`606a58b05541b0c4073b157374d05771f3d6fb4e`). The release line is the branch
`befreed/release-0.1.4` (the name is historical; its content is v0.1.5 plus the patches below). Do not build from
`main`: it is far behind upstream and is not a deployment baseline.

## Our patches against upstream v0.1.5

Every patch is small, default-off or diagnostics-only. Up to `0.1.5-befreed.4` none added a database migration; **`0.1.5-befreed.5` adds one** (`0073_agent_schedules_fresh_session`), see the deploy runbook.

| # | Area | Files | Why | Default |
|---|------|-------|-----|---------|
| C1 | Client | `packages/client/src/runtime/session-message-inbox.ts`, `agent-turn-runner.ts`, new `provider-launch-configuration.ts` (+ tests) | A scheduled (session-message) turn gets the MCP gateway and web tools the Server granted | on |
| C2 | Client | `packages/client/src/runtime/context-tree-command-diagnostics.ts`, `context-tree-commands.ts` (+ tests) | Log Context Tree gateway failures (diagnostics only) | on |
| C3 | Client build | `scripts/befreed/set-fork-version.mjs`, `scripts/portable/build-portable.mjs` | Allow the `<stable>-befreed.<n>` version label | n/a |
| C4 | CI | `.github/workflows/befreed-client-release.yml`, `befreed-upstream-sync.yml` | Fork client release; weekly "upstream has something new" PR inside the fork | manual / weekly |
| S1 | Server build | `.github/workflows/befreed-server-image.yml` | Upstream's `docker.yml` only runs in the upstream repo; this builds the same Dockerfile (`runtime` target) and pushes to our private ECR repository (until 2026-11: a private GHCR package) | manual |
| S2 | Server | new `packages/server/src/services/schedules/operator-service.ts`, `packages/server/src/api/operator-schedules.ts`, `packages/server/src/operator-routes-config.ts`; wiring in `packages/server/src/app.ts` (+8 lines) and `packages/server/src/index.ts` (+9 lines) | Operator-only account route to create a schedule for an agent, with no inbound IM message (cron, one-time `at`, or "run in N seconds") | **off** |
| S3 | Server tests | `packages/server/src/__tests__/operator-schedule-api.test.ts`, `operator-routes-config.test.ts`, `__tests__/integration/operator-schedules.test.ts` | Tests for S2 | n/a |
| S4 | Server | new `packages/server/src/runtime-credentials/gateway-principal.ts`; small hooks in `services/mcp/mcp-gateway-service.ts`, `mcp-gateway-upstream.ts`, `mcp-transport.ts`, `mcp-auth-headers.ts`, `api/mcp-gateway.ts` and `index.ts` (+5 lines) (+ tests) | Sign *who triggered the execution* (human / schedule / agent / system) on gateway `tools/call` requests to an MCP server that is marked as requiring it, so that server can verify the caller instead of trusting the network. Also one structured log line per gateway tool call | **off** (only a server whose extra headers contain `x-opentag-principal: required`) |
| S5 | Shared + server | `packages/shared/src/im-message.ts` (one optional field), `services/im-bindings/slack/adapter.ts`, `inbound-work.ts`, `services/im/inbound-work.ts`, `api/slack-events.ts`, `runtime/runtime-provider-message-ref.ts` (+ tests) | Record Slack's envelope `is_ext_shared_channel` as `providerContext.isExtSharedChannel` on inbound messages (jsonb column, no migration), so the signed principal of S4 can say whether the triggering message came from an externally shared channel | on (data only; absent when Slack did not send it) |

S2 reuses upstream code for every rule: `ScheduleService.createForAgent` validates the cron grammar, timezone,
future occurrence, prompt size (16 KiB), and writes the row, the revision and the audit event;
`SessionService.ensureChatSession` finds or creates the target conversation and requires an active agent bound to a
computer. S2 only builds the "scope" that upstream normally derives from an agent's session proof, after the caller
passed authentication, the operator allow-list and the ownership check. It never reads or forges a session proof.

### What S2 does and does not do

- Route: `POST /api/v1/operator/agents/:agentId/schedules`. Registered only when `OPENTAG_OPERATOR_ROUTES_ENABLED=true`;
  otherwise the path does not exist (404, like any unknown path).
- Order of checks: Bearer token of the platform account (cookie sessions are refused) -> the user id must be in
  `OPENTAG_OPERATOR_USER_IDS` (else 403 `AGENT_FORBIDDEN`, before the body is read) -> strict body schema (400) -> the
  agent must belong to the calling account and not be deleted (else 404, same concealment as the account list/show
  routes) -> the agent needs an active IM binding (409 `SCHEDULE_TARGET_REQUIRED`) and an active agent bound to a
  computer (409 `SCHEDULE_TARGET_INVALID`).
- It still needs an existing IM binding (Slack or Feishu) for the agent: a session always hangs off one. It removes
  the need for a person to send the first message, not the need for a binding.
- Body: `channelId`, `conversationKind` (`channel|dm|group_dm`), `name`, `prompt`, either `schedule` (`cron` or `at`,
  or `every`) with `timezone`, or `runInSeconds` (5..3600, computed on the Server's database clock, one-time, cannot be
  combined with `enabled:false`), and optional `enabled` (default true; false creates it paused).
- It only creates. Listing, reading, pausing, resuming and deleting use the existing account routes
  (`GET/POST/DELETE /api/v1/agents/:agentId/schedules...`).
- Audit: one structured log line per call (`operator.schedule.created|denied|failed`) with the operator user id, agent
  id, schedule id and rule kind. Never the prompt, the token or any header. Upstream's own `schedule.created` event is
  logged as well. The log is not a durable audit trail; keep the Host-side audit chain for that.
- On behalf of a Slack human (optional `onBehalfOf: {"slackUserId": "U..."}`): the Server records a task source so the
  schedule's runs can obtain GitHub credentials and Context Tree sync. The caller never supplies a delivery id. The
  Server itself looks up the newest accepted inbound human message of that Slack user in this channel Session of this
  agent's binding and records that delivery as the source. No such message, a bot, the agent's own bot user, or a
  non-Slack binding -> 409 `SCHEDULE_ON_BEHALF_NOT_VERIFIED`; it never falls back to no source. The proof is "the user has
  spoken in this channel and the message was accepted", not a live Slack membership call (a user who left the channel
  still passes; a member who never spoke gets 409). Without `onBehalfOf` the behavior is unchanged (no source). The log
  line also carries `onBehalfOfSlackUserId`. Credential scope is unchanged (the agent's bound repositories only).
- Known limits: a request that fails rule validation (for example a bad cron) can leave an empty channel session behind
  (harmless: the session is reused by the next call for the same channel). `enabled:false` is two steps (create, then
  pause), so a schedule due within milliseconds could in theory run once; do not combine it with an imminent `at`.
- The cookie-session refusal is a defensive second check; the unit tests cannot reach it because the test auth
  stub only produces Bearer sessions (see "Not verified" in the PR).

### S4: the signed principal on gateway tool calls

A server **opts in per MCP server**, by an extra header on the server definition (or on an agent's override):
`x-opentag-principal: required` (name compared case-insensitively, value exactly `required`). The marker is configuration,
not something to send: it is removed from every outbound header set (probes included), and the signer then sets a header
of the same name that carries the signed statement. Any other value of the marker (for example `true`) fails the call
closed rather than being ignored, so a typo cannot silently switch the protection off. A server without the marker gets
byte-for-byte the same request as before.

For a marked server, each `tools/call` request carries four headers (`X-Opentag-Principal`, `-Key`, `-Timestamp`,
`-Signature`): a base64url JSON statement (account, agent, execution, a fresh `call` uuid, tool, `iat`, and the
`principal`), the key id, the timestamp, and `v1=` plus the lowercase hex HMAC-SHA256 of
`keyId.timestamp.principalB64.sha256(exact body bytes)`. The hash is computed in the transport (`mcp-transport.ts`,
`applyBodySignature`) over the very string passed to the fetcher, so it is the bytes on the wire; the protocol-version
retry is a different body and is signed again with its own `call` id. Only `tools/call` is signed (not `initialize`,
notifications, `tools/list` or probes).

The `principal` is derived from the execution record and existing tables only (`derivePrincipal`), on every `tools/call`
(contract v1.1). A delivery is judged over the whole turn: the root delivery plus every delivery in the same session whose steer
target is that root (batch members and later steers, including a member still pointing at a steer that points at the root).
It is `human` only if every message of the turn is by a human with the same author id on the same IM binding; a second
author, a bot or system author or a missing row is `unknown` with `user` and `team` null. `shared_channel` is true if any
message says true, else null if any says nothing, else false; `attention` is `ambient` if any delivery of the turn is
ambient, else `direct`. A scheduled session message maps to `scheduled` with the
creator resolved from its recorded task source, an agent-sent session message to `agent`, a validation run to `system`,
anything else or any failed lookup to `unknown`. It never throws.

`principal.thread` (S4, added after `0.1.5-befreed.9`): `string | null`, added after the original keys of the `principal` object, so the
existing keys keep their order and the signing string format is unchanged. For a `human` principal on Slack it is the thread
root `ts` a reply to the turn's triggering message belongs under: the root delivery's message `thread_key` (its `thread_ts`) when
the message is inside a thread, else the message's own `ts` (its `external_message_id`), so a reply starts a thread under it. It
is `null` for every other principal (scheduled, agent, system, unknown, Feishu). Like `channel`, it comes from the turn's root
delivery only. **Compatibility:** a verifier that requires the principal's key set to equal a fixed list rejects a statement with
this extra key, so the verifier must be deployed first (accepting `thread` as optional) and this Server second.

`principal.schedule_prompt_sha256` (S4, added after `0.1.5-befreed.10`): `string | null`, added after `thread` in the `principal` object, so the existing keys keep their order and the signing string format is unchanged. For a `scheduled` principal it is the lowercase hex sha256 (UTF-8) of the prompt text that run's session message was dispatched with: the message's `content_hash`, which the scheduler writes when it claims the occurrence (`sha256(schedule.prompt)`). It is not re-read from the schedule later. It covers the prompt text only, not the schedule name or other metadata the client adds to the turn. It is `null` for every other principal. It is inside the signed principal like `schedule_id`. Pause/resume do not touch the prompt, so the hash stays the same; editing the prompt changes the hash of every occurrence claimed after the edit. An occurrence already claimed before an edit keeps the old prompt and the old hash, so a verifier that binds an authorization to a hash stops matching from the next claimed run on, not instantly. **Compatibility:** a verifier that requires the principal's key set to equal a fixed list rejects a statement with this extra key (every turn, not only scheduled ones, because the key is always present), so the verifier must be deployed first (accepting `schedule_prompt_sha256` as optional) and this Server second.

Keys: `OPENTAG_GATEWAY_PRINCIPAL_KEYS` (JSON object, key id to secret; each secret at least 32 bytes, used as its UTF-8 bytes;
key ids are 1-64 of `A-Za-z0-9_-`) and `OPENTAG_GATEWAY_PRINCIPAL_KEY_ID` (the id to sign with). Both unset means no key: the
Server starts and every call to a marked server fails closed with a fixed error, nothing is sent upstream, and it is never
sent unsigned. A half-set or malformed pair stops the Server at startup. Rotate by adding the new key to both sides, switching
`KEY_ID`, then removing the old one at the verifier.

Every gateway `tools/call` writes one structured line (`MCP_GATEWAY_TOOL_CALL`): account, agent, execution, call id, server
name, tool name, outcome, duration, principal kind and whether it was signed. Never headers, secrets, tool arguments or the
principal's user, team or channel ids.

Release notes for operators (S4, S5):

- Mixed versions and rollback: stored inbound work and stored message contexts now carry `isExtSharedChannel`. An image older
  than this patch rejects them (strict schemas in `services/im/inbound-work.ts` and the old `runtime-provider-message-ref.ts`),
  so rolling back after a deploy breaks queued work and deliveries for messages stored by the new version. A rolling deploy
  must not run old and new instances together.
- The gateway cannot guarantee that the marker is present: an agent-level `extraHeadersOverride` replaces the headers and can
  remove it. The upstream verifier must therefore reject unsigned calls to protected tools.
- Only `tools/call` is signed (not `initialize`, notifications, `tools/list` or probes).
- `team` is the IM binding's workspace, not the author's own workspace.
- `shared_channel: null` means not known; the verifier must treat it as unsafe, like `true`. `attention` of `ambient` or null
  must not authorise a write.

S5 adds one optional boolean to the Slack variant of the inbound provider context. It is set only when the Events API
envelope carries `is_ext_shared_channel` (true or false); absent means "not known", never "false", and the principal
then reports `shared_channel: null`. Older stored messages and older durable inbound work (without the field) still
parse; work written by this version is not readable by an older server image (its inbound-work schema is strict), which
only matters for the seconds an event spends in the durable queue across a rollback. The field is stripped before the
provider message ref is built, because the runtime ref schema is strict.

## Image build and publish (S1)

Registry: the **private ECR repository `opentag-server`** in BeFreed's AWS account (created by a CloudFormation stack that BeFreed keeps
internally). The workflow logs in to AWS with a short-lived GitHub OIDC credential (a role trusted for exactly this repository and the
release branch, allowed to push to that one repository only): no key or token is stored in GitHub. The one setting is the non-secret repository variable
`OPENTAG_ECR_PUSH_ROLE_ARN`. Versions `0.1.5-befreed.1`, `.3`, `.4` and `.5` were published to `ghcr.io/befreed-ai/opentag` (private) and stay there (`.2` has a client release only, no server image).

Tag format: `<upstream-version>-befreed.<n>`, for example `0.1.5-befreed.1`. The base must equal the source's upstream
version (`apps/cli/package.json`); `n` is never reused (the run refuses when the image tag or the git tag
`befreed-server-v<version>` exists). The git tag records the exact source SHA.

```bash
gh workflow run "BeFreed server image" --repo BeFreed-ai/opentag --ref befreed/release-0.1.4 \
  -f version=0.1.5-befreed.1 -f ref=<our release branch or SHA>
gh run watch --repo BeFreed-ai/opentag
```

One-time, by an owner of the AWS account: deploy that registry stack (it needs the numeric ids of this repository and
the release branch name; the steps are in BeFreed's internal runbook), then set the repository variable:
`gh variable set OPENTAG_ECR_PUSH_ROLE_ARN --repo BeFreed-ai/opentag --body <PushRoleArn output>`. The server box pulls from ECR with its own
instance role (the stack attaches a read-only policy to it): no credential is stored on the box; the deploy logs it in to ECR with that role for the duration of the pull and logs it out again.

**Dispatch the workflow from the release branch** (`--ref befreed/release-0.1.4`, as above). The AWS login trusts only that branch; `-f ref=` only chooses what is checked out and built, it does not change which branch the workflow runs from. Run from another branch (for example the default branch) the login fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity`. Every step after the login can see the push role's short-lived credentials, including the test steps; the workflow is manual, only people with write access can run it, and the role can only push new immutable tags to one repository.

**This repository and its images are public (it is a fork of a public repository).** Never commit a secret, a customer value, an internal
identifier (account ids, instance ids, bucket names) or private code here. An audit on 2026-11-19 of the images `.1`, `.3`, `.4` and `.5` and of every
commit of this fork that upstream does not have found none.

Platform: `linux/amd64` only (the OpenTag host is x86_64). Provenance and SBOM attestations are off so the tag is a
plain single-platform manifest. Pin by digest when you want byte-for-byte certainty; the workflow summary prints it.

## Deploy runbook (EC2 + docker compose) and rollback

**Use BeFreed's internal server release tool and read its runbook first.** It runs the gates, takes the snapshot and the dump, swaps the image, verifies it and puts the
old one back on failure. The hand-typed steps below are the manual fallback; if a command fails after `docker login`, run `docker logout <ecr registry>` anyway so no ECR login stays in `~/.docker/config.json`.

Prerequisites: not during the daily SEO round (a restart cuts a running agent turn, and the Server is a single
instance); a fresh EBS snapshot and a fresh `pg_dump` (same as the 0.1.5 upgrade); the image above exists and is
pullable from the host. **Count the migrations before you swap**: `0.1.5-befreed.1`, `.3` and `.4` carry 73 migration files and `0.1.5-befreed.5` carries 74
(`0073_agent_schedules_fresh_session`), so an earlier statement here that our patches add no migration is no longer true. A swap to an image with
the same migration count as the database is symmetric and the rollback is a one-line revert; an image with more (or a database that is ahead of the image
you go back to) is not: upstream migrations are not rolled back with the image, and undoing one means restoring the pre-change dump.

On the host (as the user that owns `/opt/opentag`), placeholders in angle brackets:

```bash
cd /opt/opentag
cp .env ".env.bak.$(date +%Y%m%d-%H%M%S)"                 # keep it; it holds the OLD image line
grep '^OPENTAG_IMAGE=' .env                               # write down the current value = the rollback target
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ecr registry>   # the host's instance role; nothing is stored
sed -i 's|^OPENTAG_IMAGE=.*|OPENTAG_IMAGE=<ecr registry>/opentag-server:<version>|' .env
docker compose pull opentag && docker compose up -d       # service name: use the one in docker-compose.yml
docker logout <ecr registry>
docker compose ps                                         # opentag healthy (the image has a /healthz healthcheck)
curl -fsS http://127.0.0.1:8000/healthz
```

Rollback, when the old image and the database have the same migration count (see above; otherwise restoring the pre-change dump is part of it). The previous version is
normally still on the host, and a private GHCR name cannot be pulled without a login, so do not pull:

```bash
cd /opt/opentag
sed -i 's|^OPENTAG_IMAGE=.*|OPENTAG_IMAGE=<the old value you wrote down, e.g. ghcr.io/befreed-ai/opentag:0.1.5-befreed.5>|' .env
docker compose up -d --pull never
```

Verify after a swap: `GET /healthz` is 200; the Web App loads; an existing schedule listing returns; the new route
is still absent (404) until you enable it.

## Enable the operator route, and call it

Do this only on a server whose image is a `-befreed` build that contains S2, and only after the swap above is healthy.

1. Find the platform account's user id (it is the account that owns the customer agents). With its token:
   `curl -fsS -H "Authorization: Bearer $TOKEN" "$SERVER/api/v1/me"` -> `user.id`.
2. In `/opt/opentag/.env` add (the compose file passes the whole `.env` through `env_file`):

   ```
   OPENTAG_OPERATOR_ROUTES_ENABLED=true
   OPENTAG_OPERATOR_USER_IDS=<platform-account-user-id>[,<second-id>]
   ```

   Enabled with an empty or malformed list stops the Server at startup instead of guessing. At most 16 ids.
3. `docker compose up -d` (restarts the container with the new env).
4. To switch it off again: set `OPENTAG_OPERATOR_ROUTES_ENABLED=false` (or delete both lines) and `docker compose up -d`.

Calls (placeholders only; `$TOKEN` is the platform account token and is never written to a file in the repository):

```bash
# Cron, with an explicit timezone
curl -fsS -X POST "$SERVER/api/v1/operator/agents/$AGENT_ID/schedules" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"channelId":"<slack-channel-or-dm-id>","conversationKind":"dm","name":"daily-seo",
       "prompt":"<task text>","schedule":{"kind":"cron","expression":"0 9 * * *"},"timezone":"America/Los_Angeles"}'

# One-time at an absolute instant
#   "schedule":{"kind":"at","at":"2026-11-09T17:00:00Z"},"timezone":"UTC"
# Run once in about 10 seconds (the scheduler scans every 5 s; a run later than 30 s after due is skipped)
#   {"channelId":"...","conversationKind":"dm","name":"run-now","prompt":"...","runInSeconds":10}
# Create paused:   add "enabled": false

# Read it back with the existing routes
curl -fsS -H "Authorization: Bearer $TOKEN" "$SERVER/api/v1/agents/$AGENT_ID/schedules"
```

Errors: `401` no/invalid token; `403 AGENT_FORBIDDEN` not on the allow-list; `404` unknown agent, another account's
agent, or the route is switched off; `400` invalid body or rule (`SCHEDULE_INVALID_RULE`,
`SCHEDULE_INVALID_TIMEZONE`); `409` no IM binding / agent not active or not bound to a computer / no future occurrence.

Risk to keep in mind: the platform token has no scope. With this route on, whoever holds it can give any of that
account's agents a prompt and trigger a turn. Keep the token in Secrets Manager, keep the allow-list to the platform
account only, and switch the route off when it is not in use.

## Known limits of the operator schedule route

Found in the independent security review of the S2 route (no P1/P2 blockers; these are accepted, documented limits):

1. **No idempotency or duplicate protection.** Two identical create calls create two schedules. Usage rule: the
   stage-relay script must **list the agent's schedules before creating** (idempotency is the caller's job), and must
   not blindly retry a create whose response was lost.
2. **Create-then-pause is not one transaction.** Creating with `enabled: false` is done as create, then pause. If the
   pause step fails, a live schedule can remain. After any error on a paused create, list schedules and pause or delete
   the stray one.
3. **Binding selection is non-deterministic** when an agent has both a Slack and a Feishu binding: the route picks one of
   them without a stable rule. Keep one IM binding per agent that uses this route.
4. **No rate limit** on the route. The only brake is the per-token allow-list and the operator keeping the route off when
   unused.
5. **`channelId` is not validated** against the agent's binding or the IM platform. A wrong ID fails later at delivery
   time, not at create time.

## Rebasing onto a newer upstream

Policy: stay on v0.1.5 plus our patches; move the baseline only for a needed fix, through an upgrade rehearsal.

1. `git fetch upstream && git checkout -b befreed/release-<new> befreed/release-0.1.4`
2. `git merge <upstream tag>`; our files to expect conflicts in: `packages/server/src/app.ts` and `index.ts` (the
   wiring is a few lines), and `packages/server/src/services/schedules/service.ts` is **not** modified by us, but
   `operator-service.ts` imports `AgentScheduleScope`, `ScheduleClock`, `scheduleDatabaseClock` from it and calls
   `createForAgent` / `pauseForAgent`: if upstream changes those signatures (it rewrote the create-target logic in
   `522ef31d`, after v0.1.5) adapt `operator-service.ts`, not upstream.
3. Re-run: `pnpm --filter @opentag/server exec vitest run src/__tests__/operator-schedule-api.test.ts src/__tests__/operator-routes-config.test.ts`
   and the integration test `src/__tests__/integration/operator-schedules.test.ts` (needs Docker).
4. If upstream ships a real account-level create route, delete S2 and use theirs.
