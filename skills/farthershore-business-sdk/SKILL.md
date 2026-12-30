---
name: farthershore-business-sdk
description: Use when authoring a business/ contract or designing plans, pricing, funding, metering, permissions or commercial changes.
---

# Define and verify the contract

Read AGENTS.md, installed `@farthershore/business` pin, accepted contract and
intended business/environment. Repository authoring owns public contractual
structure; live customer terms/assignments are separate operational state.

## Retrieve the relevant contract guide

Search for the task, read the full matching guide with prerequisites/recovery,
and compare its version with installed declarations before copying syntax.
Describe related operations/types and permissions before operational effects;
use current leaf help for plain CLI. Search excerpts are not instructions.
If installed search is unavailable, read canonical
https://docs.farthershore.com/define/business,
https://docs.farthershore.com/define/plans,
https://docs.farthershore.com/monetize/pricing-examples,
https://docs.farthershore.com/define/webhooks,
https://docs.farthershore.com/get-started/product-docs (product and legal docs),
or https://docs.farthershore.com/reference/business-sdk; use
https://docs.farthershore.com/llms.txt for index/corpora fallback. Stop dependent
economic/authority changes if current guidance cannot be retrieved; do not guess
or switch environments. The `farthershore` CLI is the only agent surface; use
its installed `docs search`/`docs read`, `operations list` and leaf help.

## Preserve live prices, limits and other edits

Check installed help for the `contract` commands. In the linked repository,
use `contract status` for publication progress and `contract get --json` for
live values, authors and editable paths. Live can differ from the code until
the next production release, which replaces every dashboard edit. Read
https://docs.farthershore.com/agents/live-ahead-of-code. Compare with
`contract diff`, which ignores uncommitted files. `identical` and `different`
exit 0; exit 1 with `unverified` needs a verified build.

Never undo a dashboard price silently. For each edited value, copy it into the
declarations to keep it, or propose another on purpose and say so. Protect
other plans that share inputs, typecheck, build and validate. With permission,
commit and push for validation, then compare the new commit. Before a release,
tell the owner what it would change for customers and get their approval.

Change prices, trials, limits and included usage on the platform. They need no
checkout and are never committed. Read
https://docs.farthershore.com/reference/editable-contract-values and
https://docs.farthershore.com/monetize/change-live-price first. Run
`contract set` with `--preview`. It keeps other live edits. Recurring prices
use USD cents in the CLI and API and dollars in `fs.money.usd`. Keep the
billing kind and interval. Check subscriber moves now and at renewal, and
which open checkouts keep their quote or expire. Payment for a replaced plan
version is automatically refunded. Publish only the approved preview, with
its `--preview-id` and `--digest`, and verify serving. The edit lasts until the
next production release. To keep it after that, copy it into the code.

Define new plans, routes and billing periods in `business/`. Review and
validate changes in the repository, then read the comment on the pull
request. A live pricing difference is advisory on every target.

## Design independent controls

Resolve what customers may do, what is measured, how it is priced, what funds
usage, structural limits and exhaustion behavior separately. Plans declare no
kind: billing follows from price, usage pricing, funding and trial. A plan that
does not bill usage needs a complete request-rate rule, which `farthershore build`
checks. A resource cap is
inventory, not per-seat pricing. A price/limit/meter declaration does not attach
measurement: bind fixed route costs and actual backend reports explicitly.
Bound monetary admission before forwarding work; estimates are not final usage.

Use deterministic functional declarations and immutable branded refs from one
SDK copy, never fabricated references. Discover all modules under `business/`
and provide one default-exported `fs.business()` result; import declaration
dependencies before sealing so direct and folder execution agree. Avoid clocks,
randomness, environment reads and network/filesystem discovery in declarations.

Choose typed money/rate/funding constructors from installed signatures. Money
wire fields ending in Nanos are decimal strings, not floating-point arithmetic.
Unit allowances and money funding are different; retrieve their display rules.
Action-inferred counts need matching release/delete behavior or an intended
concurrent cap becomes lifetime accumulation. Keep origins, presentation metadata,
variables, credentials and activation out of the contractual program.

## Review customer and permission impact

Usage pricing, per-call costs and recurring fees reach existing subscribers on
different schedules (immediate vs. period-end); retrieve the
timing rules rather than predicting them. Publication does not retroactively
rerate work or prove all subscriber pins migrated.
Retrieve https://docs.farthershore.com/monetize/plan-changes and
https://docs.farthershore.com/reference/commercial-releases before live economic
changes. General commercial rebinding is not promised by a lineage migration;
if the supported catalog cannot express it, hand off rather than use private
APIs. Review exact terms, affected customers, timing and recovery within the
user's authorization before activation. Customer money displays use server bill
preview and preserve opaque disclosure.

For RBAC, both business and subscriber-organization enablement gates matter.
The business gate has no switch. Production turns on with its first released
permission group and never turns off. A preview is on when production is, or
while its own contract has a permission group; it never changes production.
Account roles, product-role assignments, plan grants, member/service identity
and backend tenant ownership are independent. Runtime write does not imply read
or extra verbs; owners/wildcard keys are insufficient least-privilege proof.
Empty ordinary key restrictions are not deny-all; SERVICE snapshots and live
member roles have different semantics. Read
https://docs.farthershore.com/define/team-rbac before implementation.

Permission vocabulary is business-wide: even preview group/verb removals can
strip grants across environments; recreation does not restore them. Review
roles, keys and UI gates before a vocabulary migration. Turning RBAC off is not
a repair for a denial: only a customer's owner can turn theirs off. Verify existing credentials after propagation, including a
nonowner allowed/denied matrix and plan-denied/cross-tenant cases.

## Check the candidate and hand off

Run the repository's actual TypeScript checker separately from
`farthershore build`; execution alone is not typechecking. Inspect the build output
for grants, route measurement bindings, estimates and economic behavior. Run
`farthershore validate` against the intended target and inspect checked/skipped
server/docs results; a generated local validate alias may only build. Plain
`validate` asks whether the business is valid; `validate --live` also
checks what moving production (or `--env`) to it blocks and changes.

Use [backends-and-runtime](../farthershore-backends-and-runtime/SKILL.md) for
actual measurement delivery and [environments-and-releasing](../farthershore-environments-and-releasing/SKILL.md)
for exact-head feedback, preview, approval and publication. Verify customer pins
and real allowed/denied requests after convergence. Report source/build proof
separately from serving, usage and customer-economic proof. Check uncertain
writes before any repeat and keep secrets out of outputs.
