---
name: farthershore-backends-and-runtime
description: Use when connecting or operating a backend, hosting (including a Kubernetes cluster), runtime credentials, verified customer data, usage delivery, variables or webhooks.
---

# Connect the workload in dependency order

Read AGENTS.md and installed backend SDK/CLI pins. Resolve business, environment,
logical backend slug, concrete row, direct/tunnel transport and effective origin.
Logical backends/route bindings belong in `business/`; origins/keys are
operational, process secrets and deployments belong to the external host.
Explicitly backend-free hosted products need no backend, secret key or host.

## Retrieve the connection or repair guide

Search for the actual task and read the complete guide, prerequisites, failure
and recovery sections. Compare version/source evidence with installed pins.
Describe intended operations, types, permissions, preview and retry metadata;
plain CLI uses current leaf help. If search is unavailable, use canonical
https://docs.farthershore.com/backend/overview,
https://docs.farthershore.com/backend/sdks,
https://docs.farthershore.com/backend/transport-modes,
https://docs.farthershore.com/backend/local-preview-tunnels,
https://docs.farthershore.com/backend/testing (simulated local tests),
https://docs.farthershore.com/backend/user-data (verified tenant isolation),
https://docs.farthershore.com/backend/environment-databases,
https://docs.farthershore.com/backend/secret-keys or
https://docs.farthershore.com/backend/metering and index/corpora at
https://docs.farthershore.com/llms.txt. A search excerpt, stale/truncated guide or
missing capability does not justify guessing. Stop dependent credential or
production changes if authoritative retrieval fails; never switch environment
or use a private endpoint. Discover the installed CLI's actual capabilities
before use.

## First connection

1. For local development against an existing preview environment, no public host
   or deploy access is needed: read
   https://docs.farthershore.com/backend/local-preview-tunnels (works on every
   plan including Starter via the lock-step preview relay, with isolated loopback
   DBs and `0600` `.env` files; personas are created independently via `personas bootstrap` once the preview's contract is applied). For a hosted upstream, establish deploy
   access, secure host-secret delivery and application logs. Choose the backend
   SDK for the service's language from
   https://docs.farthershore.com/backend/sdks; each language's SDK is a
   standalone package with its own version, so read the guide matching its
   installed pin. Integrate an existing server, or scaffold from the managed
   repo root after checking `farthershore backends scaffold --help`. The Node,
   Go, Python and Rust templates accept `--lang node|go|python|rust` or the
   corresponding `--node`, `--go`, `--python`, `--rust` flag. `--name` selects
   the service folder (default `api`). Adapt the example route, meter,
   dimensions and entitlement to the actual contract; inspect the retrieved
   template/ref/pins. Inspect an existing service folder before deliberately
   choosing `--force`, which overwrites it.
2. Declare the logical backend and route refs in `business/`, push, and wait
   until that environment's apply timeline reports applied: the backend row
   exists only once a declaration is accepted, so an earlier bind fails with
   not found. Allocate the direct host/domain before starting a key-dependent
   process. Read the bound deployments first, then bind the shared URL with an
   explicit `--for all` (a linked directory or `FARTHERSHORE_ENV` otherwise
   narrows the bind to one environment). Bind before the first production
   publish: it checks targets (`BACKEND_TARGET_REQUIRED`) and never creates
   them. Every declared production backend needs a target; with several backends,
   bind every route explicitly or mark exactly one default.
3. A business has no secret key until one is created; creating a business or
   binding a backend issues none. Create it with `farthershore backends keys
   create <business> --for all` (dashboard: Generate secret key on the
   backend). It is shown once and serves every environment for requests, usage
   and webhooks; a private tunnel backend's key also needs `--operations
   gateway_verification,metering,health,tunnel`. For a
   dedicated environment key, create an absent environment row bound to its own
   URL (or bind the existing one), then mint the key; a key with no such row is
   refused. Capture the key once into the host secret store as
   `FS_SECRET_KEY`, configure other process secrets, then deploy/start the
   SDK-integrated service.
   The CLI shows the key once and it cannot be read back; a redacted or lost
   result cannot configure a host. Use secure CLI capture (`--secrets-file`, load the file into the host secret
   store, then delete it) or human delivery. Do not mint repeatedly after a lost/redacted response.
4. For private tunnels, retrieve the exact guide for the topology:
   https://docs.farthershore.com/backend/local-preview-tunnels for local laptop
   or agent-swarm testing against an existing preview environment (works on
   every plan including Starter via the lock-step preview relay, with isolated
   loopback DBs and `0600` `.env` files),
   https://docs.farthershore.com/backend/hosted-pr-tunnels for hosted PR and
   production private backends on the business's private network (one for
   each business, on every plan),
   https://docs.farthershore.com/backend/connector-operations for the
   connector you install once on a private host, container or cluster (it
   enrolls itself from a single-use enrollment and follows the network's rules;
   that page gives the command that adds a rule for each backend and preview),
   https://docs.farthershore.com/backend/kubernetes-environments when the
   services run on the customer's own Kubernetes cluster (an operator they
   install once runs production and one preview per pull request, each with
   its private connection; one setup command in the guide makes the keys and
   prints the install command),
   and
   https://docs.farthershore.com/backend/tunnel-migration for upgrading legacy
   multi-environment SDK instances. Pin every Node backend process with exact
   `FS_BACKEND` and `FS_ENVIRONMENT` identity; never copy
   `FS_ENVIRONMENT=production` into a preview. For repeatable multi-environment
   hosting, retrieve the infrastructure guide; review the plan and protect
   remote locked state because it can contain secrets.

## A customer's Kubernetes cluster

Use this when the customer already runs on Kubernetes and wants production and
a preview per pull request there. Read the complete guide at
https://docs.farthershore.com/backend/kubernetes-environments before acting,
and check that the installed CLI has the setup command the guide names; if
it is missing, stop and report the gap.

1. Confirm what only the customer can give: `kubectl` and `helm` access to
   the cluster, a GitHub token for the one repository, and images their
   pipeline pushes per commit. Never ask for the token in chat or print it;
   have them export `GITHUB_TOKEN` in the shell that runs the install.
2. Confirm the business has a private backend, and that the repository's
   default branch has `deploy/stack.yaml` naming the service that is it.
3. Run the guide's setup command once. It mints two keys and writes them
   to a private values file; on an uncertain result list the business's keys
   before repeating, and never mint again to replace a lost file without
   revoking the first pair. Name `--network` only when production is to be
   served from the cluster.
4. Run the printed `helm install`, then delete the values file.
5. Verify with observed state: a test pull request gets its preview and its
   comment, a request through the preview's public address returns from the
   cluster, and one without a customer key is refused. A preview also needs
   its environment on Farther Shore; the guide says how it gets one.
   "Installed" is not serving.
6. Production runs the repository's newest published GitHub release, not the
   branch: merging deletes the preview and leaves production where it is.
   Until the first release there is no production environment, and the
   project says it is waiting; that is not a failure. Publishing a release
   rolls production out and is the customer's decision: ask before you
   publish one. Then verify that the production environment is ready at the
   release's commit. The guide says how to follow the branch instead.

## Multiple services in one managed repository

Keep `business/` and one sibling folder per service. Retrieve the complete
https://docs.farthershore.com/backend/multiple-services guide, then scaffold
each service from the repository root with its own folder name, for example:

```bash
farthershore backends scaffold --lang node --name api
farthershore backends scaffold --lang python --name search
```

Declare one `fs.backend()` per service and bind each route to its backend ref.
With multiple backends, mark exactly one `default: true` or name the backend on
every route; missing both fails with `DEFAULT_BACKEND_REQUIRED`. Routing uses
method + path only: one request goes to one backend, with no fan-out. `/_fs`
is reserved in any case; non-canonical paths (`//`, `.`, `..`) fail the build.

Bind each service's origin explicitly using its slug and intended environment
scope. Create a separate key with `farthershore backends keys create <business>
--backend <backend-id>` and store it as `FS_SECRET_KEY` in only that service's host.
Never share one key across independently deployed services.
Deploy each folder separately with its language's startup/security sequence.
For webhook event selection, retrieve https://docs.farthershore.com/define/webhooks;
use `farthershore webhooks create <business> --backend <slug> --events <a,b>`
to select the receiving service. Verify each origin, key scope, signed route and
selected webhook delivery independently; one healthy service proves no other.

## Host, infrastructure as code and previews

Use the host the human chose. With permission, install its CLI (or confirm SSH
for a single server); deploys and infrastructure as code run through it. Its
official MCP server is optional and never replaces the CLI; the human adds it
and signs in, never pasting a provider token into chat. Read that host's deploy
guide completely (for example `backend/deploy-railway`, `backend/deploy-vps` or
`backend/deploy-cloudflare`; with none, use `backend/infrastructure-opentofu`)
and declare service, database and secret NAMES in the committed infrastructure
file that guide names (Railway IaC, `fly.toml`, a `render.yaml` Blueprint,
`wrangler.jsonc`, a Compose file, OpenTofu) instead of console clicks or one-off
CLI changes; secret values never enter it. For a service not written in Node,
keep the guide's order and secret handling and take build/run commands from that
language's template or SDK guide. Keep at least one instance running:
a sleeping or free tier turns into a cold start on a paying customer's call.

Before a preview writes anything, retrieve `backend/environment-databases`
and choose the isolation topology for your stack. Bind each Node backend
process to one explicit backend and one concrete environment (`FS_BACKEND` and
`FS_ENVIRONMENT`, or the singular `backend` and `environment` SDK options);
other environments are then refused with `environment_mismatch`. A preview
without its own binding fails closed rather than falling back to production.
The platform never creates, copies or
deletes databases or branches and never tears previews down: own branch
creation, per-branch credentials (Neon branches inherit parent roles) and
teardown of the environment, host resources and branch.

## Scope, identity and measurement

A preview without its own binding is served by the shared `all` deployment;
this never imports production plans, grants, pricing or customer state, and
nothing falls back to a production-only binding. A preview override bound with
`--env` changes that target. Isolation requires deliberately separate deployment
and storage where customer writes matter. Before an explicitly bound preview
credential, establish a concrete row in that scope and verify bootstrap/effective
target agree; do not silently broaden key scope to repair a mismatch. Discover
per-command environment defaults: list scope and mutation scope can differ.

Preserve SDK raw-byte capture and fail-closed verification **before JSON parsing**
or application logic, with open health outside protected middleware. Never trust
unsigned identity headers or a supplied tenant ID. Use the verified
context's principal organization id and the SDK's require-member,
require-service and permission checks (named per language in its guide)
appropriate to the actual subject. Signed traffic alone is not customer identity
or record authorization. Scope every storage query; unique constraints/atomic
upsert prevent concurrent first-write races but do not replace tenant predicates.

Report through the verified context's one report call (`ctx.report` in Node;
each SDK names its own) with the original served identity and contract meter
keys. Do not report gateway-counted fixed costs again. One served request uses
one reporting channel and one post-stream callback: batch late meters under one
dimension tuple; do not mix in-band and later post-stream settlement. Whether
the framework adapter can still stamp the response, not timing alone, chooses
delivery. Deferred work must belong to that request; saved context is not an
independent cron credential. Usage with no request behind it (a running sandbox,
stored data, a scheduled job) is declared with `fs.backgroundUsage` and reported
with the SDK client's background usage call, which names the customer, a stable
event id and when it happened. It is always counted; when its answer says stop,
end that customer's work. Read
https://docs.farthershore.com/backend/background-usage first. An offering whose cost the backend reports takes
exact decimal units consumed, with or without a meter, before or after the
response; there are no backend quotes. Inspect delivery results: `ok: false`,
a returned report error, queued work or a successful application response is
not observed usage. Reconcile uncertain delivery before repeating billing-affecting work.

Record what customers do, apart from what they are billed for, as analytics
events: one call on the verified context with a dotted lowercase name and up to
eight properties (`ctx.track("report.exported", { format: "pdf", pages: 12 })`
in Node; each SDK names its own, and the client has the same call for work with
no request). Events need no declaration in `business/`, are never billed, and
can never fail a request: read the service's warnings when one is missing. They
are sent in the background, so on a host that freezes once it has answered,
flush the client before the handler returns, also when the handler fails, such
as in a `finally` or a `defer`. Put no personal data in a name or
property. Only production events are kept: a preview's
are discarded with no warning, so check tracking in tests with the SDK's
testing kit. Events can be queried about a minute after they are sent; the
dashboard does not show them yet. Read
https://docs.farthershore.com/backend/events first: it covers sending events,
then listing and counting them with the CLI.

## Verify, rotate or diagnose

Verify separately: bootstrap/health; real signed protected success; unsigned
origin rejection; wrong-principal/permission/cross-tenant denial; observed usage.
A resolved ready promise or healthy row proves none of the complete journey.
Correlate host deployment, effective row, exact contract/apply, request and usage
identities. For origin_unavailable or upstream failures, inspect logs and actual
binding before changing routing. For webhooks/variables retrieve current ownership,
delivery and secret visibility rules rather than treating them as host process
configuration; webhook tests cause external delivery.

Secret-key rotation is a hard cutover: predecessor revocation and distributed
successor propagation can be separated in time. Obtain authorization covering disruption.
For planned overlap, separately mint the same kind, operations, allowlists and
business/environment/backend scope, securely deploy every replica, verify traffic
and reporting, then revoke the predecessor. Do not rely on creation defaults.
After a lost create/rotate result, reconcile metadata and lineage first; the old
secret is not readable. Choose a deliberate recovery and secure delivery path.
Never print secret keys in argv, chat or logs, and never wrap writes in blind
retries.

Use [environments-and-releasing](../farthershore-environments-and-releasing/SKILL.md)
for publication evidence. Report each verified fact and gap separately; a
reachable backend is not final billing or production-release proof.
