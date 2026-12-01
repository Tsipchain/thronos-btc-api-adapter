# Railway node-agent rollout runbook

This procedure upgrades the Thronos BTC API adapter behind
`btc-api.thronoschain.org` so the local read-only Bitcoin observer can publish
authenticated liveness and recovery diagnostics.

It does not enable deposit delivery, automatic credits, withdrawals, signing,
or Bitcoin RPC access from Railway.

## Current production baseline

The production service is:

- Railway project: `upbeat-rebirth`
- Service: `thronos-btc-api-adapter`
- Environment: `production`
- Source branch: `main`
- Custom domain: `btc-api.thronoschain.org`
- Current deployment: record the active deployment ID and commit before rollout

The adapter must be treated as **not compatible** until the deployed OpenAPI
document contains both:

- `POST /api/node-agent/tip` (canonical node-agent heartbeat path)
- `POST /api/node-agent/heartbeat` (operational alias)

The local Core node agent currently publishes to `/api/node-agent/tip`. The
alias is provided for diagnostics and controlled fallback; both routes use the
same authenticated monotonic sequence store.

## Safety gates before deployment

1. Keep PR #9 reviewed and mergeable. Railway deploys from `main`; do not
   deploy an unreviewed working tree.
2. Record the current successful deployment ID, commit SHA, and Railway
   snapshot. The previous deployment is the rollback target.
3. Keep the existing `NODE_AGENT_TOKEN` unchanged for the first rollout. The
   local Core value `BTC_ADAPTER_NODE_AGENT_TOKEN` must match it exactly after
   trimming whitespace. Never place the value in source, a URL, a query string,
   logs, or a screenshot.
4. Keep these conditions true:

   - deposit ingest is not configured;
   - `BTC_DEPOSIT_DB_PATH` is unset while ingest is disabled;
   - `credit_enabled=false`;
   - no signing or payout service is connected;
   - no Bitcoin Core RPC/ZMQ endpoint is exposed publicly.

5. A Railway volume is not required for this heartbeat-only rollout. Before
   enabling deposit evidence ingest, mount persistent storage and set
   `BTC_DEPOSIT_DB_PATH` inside that mount, for example
   `/data/btc-deposits.sqlite`.

## Controlled deployment

1. Merge PR #9 only after its CI is green and the reviewer confirms that the
   adapter changes are limited to authentication compatibility, monotonic
   trusted data, and non-secret recovery diagnostics.
2. Wait for Railway to build and deploy the new `main` commit. Do not accept a
   staged change or redeploy an older snapshot by accident.
3. Confirm the deployment is `SUCCESS`, one replica is running, and there is no
   pending Railway work.
4. Verify the public contract without credentials:

   ```powershell
   $base = 'https://btc-api.thronoschain.org'
   $openapi = Invoke-RestMethod "$base/openapi.json"
   $openapi.paths.PSObject.Properties.Name
   Invoke-RestMethod "$base/api/health"
   Invoke-RestMethod "$base/api/tip/status"
   ```

   The route list must include both node-agent POST paths. Health must still
   report `deposit_ingest.configured=false`, `accepted_events=0`, and
   `credit_enabled=false`.

5. Verify authentication failure behavior with a harmless empty request. A
   missing or wrong token must return `401`; it must not mutate sequence state:

   ```powershell
   $headers = @{ 'Content-Type' = 'application/json' }
   Invoke-WebRequest "$base/api/node-agent/heartbeat" `
     -Method Post -Headers $headers -Body '{}' -SkipHttpErrorCheck |
     Select-Object StatusCode,Content
   ```

6. Only after the route and auth gates pass, run one local observer heartbeat
   with delivery disabled. Do not clear any SQLite reconciliation flag:

   ```powershell
   Set-Location 'C:\thronos\thronos-V3.6'
   $env:BTC_DEPOSIT_DELIVERY_ENABLED = '0'
   py -3 -m services.btc_node_agent --once
   $LASTEXITCODE
   ```

   Exit code `2` is expected while reconciliation is still required. The
   useful success condition is an authenticated adapter response and health
   showing `node_agent.connected=true`, the received sequence, tip height, and
   recovery diagnostics. It is not permission to credit a deposit.

## Authentication and sequence compatibility

The Core agent sends both headers on its server-to-server request:

- `X-Node-Agent-Token: <shared secret>`
- `Authorization: Bearer <shared secret>`

The adapter accepts either form and authenticates before validating the body.
The body uses the same contract on `/tip` and `/heartbeat`:

```json
{
  "height": 978329,
  "hash": "<64 hex characters>",
  "sequence": 38699,
  "status": {
    "mode": "degraded_reconciliation_required",
    "reconciliation_required": true,
    "recovery_phase": "mempool_scanning",
    "recovery_cursor": 5000,
    "recovery_processed": 5000,
    "recovery_total": 76496,
    "recovery_coverage_complete": false,
    "mempool_coverage_complete": false,
    "historical_coverage_complete": false,
    "financial_settlement_ready": false
  }
}
```

The sequence is a durable observer counter. Retries reuse the same sequence
and payload. A `409` means duplicate or stale sequence; do not reset the local
SQLite counter and do not invent a higher number manually.

## HTTP 403/401/404 diagnostics

The application returns `401` for missing or incorrect node-agent credentials.
Therefore:

| Response | Interpretation | Action |
| --- | --- | --- |
| `404` on `/heartbeat` | Old deployment or route not present | Check OpenAPI and deployment commit; do not start `--once` |
| `401` on `/tip` or `/heartbeat` | Token missing, mismatched, or stripped | Compare variable names only; verify both headers and whitespace |
| `403` before the application | Railway/Cloudflare/proxy policy or method/header filtering | Compare custom domain with Railway domain, inspect HTTP logs/request ID, and check proxy/WAF rules; never put the token in the URL |
| `409` | Duplicate or stale sequence | Preserve SQLite state and inspect the last accepted sequence |
| `422`/`400` | Body or recovery status schema mismatch | Compare the Core status payload with the adapter schema; do not retry blindly |
| `503` from deposits | Expected while ingest is disabled | Keep delivery and credits disabled |

Use the Railway HTTP log stream and the response request ID to distinguish an
edge rejection from an application response. A browser GET is not a valid
heartbeat test; the heartbeat is an authenticated server-to-server POST.

## Rollback

Rollback is allowed only if the new deployment fails health checks, returns an
unexpected status, or rejects the known-good local token. Do not roll back by
changing sequence numbers or deleting databases.

1. Stop the local observer before repeated retries so it does not create a
   stream of failed requests.
2. In Railway, select the previously recorded successful deployment and use
   **Rollback** (or redeploy that exact snapshot). Do not use a new source
   commit for rollback.
3. Wait until the old deployment is `SUCCESS` and the replica is running.
4. Verify `/api/health`, `/api/tip/status`, and the OpenAPI route list again.
5. Leave the local SQLite database, checkpoint, sequence, and reconciliation
   flags untouched. Resume only after the rollback target is confirmed.

The adapter rollback is independent of Bitcoin Core. The local node remains
read-only and no financial operation is enabled by either rollout or rollback.
