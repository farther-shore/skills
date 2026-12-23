---
name: farthershore-customer-operations
description: Use when inspecting or changing customer or builder membership, access, access requests, credentials, subscriptions, automation or notifications.
---

# Apply the exact authorized effect once

Resolve organization, immutable business ID, environment, caller and exact
subject before mutation. Builder organization membership, subscriber account
roles, product roles and runtime identities are distinct authority boundaries.
Customer state, credentials, assignments and promos are operational;
public plans/grants/pricing/vocabulary remain `business/` changes.

## Retrieve the owning operation guide

Search the task, read its full guide with prerequisites/failure recovery and
match installed CLI/package/source versions. Describe methods/types, permission,
side-effect, preview and retry metadata; plain CLI uses current leaf help.
If search is unavailable, read canonical
https://docs.farthershore.com/operate/customer-operations,
https://docs.farthershore.com/operate/service-accounts,
https://docs.farthershore.com/operate/customer-usage-limits,
https://docs.farthershore.com/operate/account-data,
https://docs.farthershore.com/operate/audit-evidence,
https://docs.farthershore.com/agents/automation or
https://docs.farthershore.com/operate/notifications; index/corpora fallback is
https://docs.farthershore.com/llms.txt. Excerpts/stale/truncated instructions do
not establish prerequisites. Stop dependent authority, money or destructive
changes if current guidance is unavailable. Discover the actual installed CLI
capabilities; no private API workaround or silent environment switch.

Business deletion, organization deletion, organization ownership transfer and
Stripe disconnect are human-only. Hand them to the responsible human, who
completes them in the dashboard with fresh sign-in; CLI sign-ins and access
tokens cannot perform them. Chat approval does not change this boundary;
`HUMAN_ONLY_ACTION` is a handoff. Do not try raw calls or another credential to
bypass it.

## Inspect, preview, apply and read back

Read current subject state and relevant policy/catalog, including pagination.
Resolve returned immutable IDs rather than substituting an email, subscription
ID or owner organization for a subscriber. A capped list's absence is not proof
of deletion. Diagnose the first failing access/payment boundary before repair;
repository defects return to [business-sdk](../farthershore-business-sdk/SKILL.md).

Review complete replacement sets, audience, privilege/economic impact and timing
within the user's authorization. Role assignment can replace the whole set;
empty can clear it, and stale keys grant nothing. Do not add authority to make a
request succeed. Preview only when supported. Apply the intended effect once, retain receipt/audit/request IDs, then obtain a fresh narrow read
and actual downstream proof. A write response is point-in-time state.

For `OUTCOME_UNKNOWN`, follow `retry.reconcile` before repeating. Inspect
`retry.kind`, enforcement and response semantics; no automatic retry means no
write loop. Repeat only when current evidence shows the effect absent and still
wanted; ambiguous outcomes need direction. Webhook tests and messages have real
external effects. Secret issuance/rotation returns once in the terminal and
cannot be read back; use secure delivery, not argv/chat/logs, and a supported
secure CLI capture or human handoff when the workload needs the actual value.

Builder automation credentials are organization-owned access tokens. They are
created, changed and rotated only in the dashboard (Settings → Access tokens);
a signed-in CLI can list and revoke them and read the permission catalog
(`farthershore access_tokens list|revoke|permissions`). A token holds exactly
the permissions it lists, capped at its creator's; changing them in the
dashboard keeps the secret. Read the inventory with pagination after
each action and verify the consumer's allowed and denied operations. See
https://docs.farthershore.com/operate/maker-tokens.

Containment and removal differ. Customer block revokes keys and currently has
no CLI unblock; removal has no restore command. Confirm exact destructive scope
and preserve audit evidence before proceeding. A suspended control-plane row
is insufficient containment: verify the old credential denied at the gateway
after propagation. Do not promise reversible pauses or successful gateway revocation
from a database/status write alone.

For commercial exceptions, preview exact subject/terms and read resulting pins.
Lineage migration (the `consumers migrate` command, one consumer at a time,
destructive) is not generalized commercial rebinding; do not invent batch migration or claim
publication migrated every customer. Current catalogs and
recurring pins differ. Promo edits can replace provider coupon
state: review complete economic spec and target plans, not only changed fields.
See https://docs.farthershore.com/reference/commercial-releases.

## Govern actors and customer-facing effects

Your agent, automation rules and customer approvers have separate permissions.
Farther Shore no longer runs the Operator. The `agents` and `bulletins` commands
still expose its settings and history. Make contract changes in the repository.
Automation uses a closed trigger/condition/action grammar; retrieve current
schemas. Start new rules explicitly disabled for review because creation can
default enabled. Inspect stored scope and effects before enabling.

Every trigger requires `analytics:read`, `billing:read` and `consumer:read`.
Filters and conditions also require `automation_rule:read` and may require other
permissions. The rule stops firing if whoever last set its trigger or conditions
loses the required access.

A member who lacks a permission files an access request; only an organization
owner or admin approves or denies it, and approval grants that one permission.
Do not approve requests on the customer's behalf or grant the permission
another way to skip their decision. Verify the resulting grant and customer
state.
An internal notification is not delivered email; audience, consent/opt-outs and
permitted transactional/product-update classes still govern outward delivery.
Never use marketing classes or bypass consent. Preserve authorized scope.

Disabling a rule stops future matches. Check in-flight work before reporting
anything as stopped/undone. Hand off actions that require someone else's
permissions.

## Prove the result

Use [environments-and-releasing](../farthershore-environments-and-releasing/SKILL.md)
for preview personas and secure hosted/local sign-in. Reuse compatible personas;
account owner success is insufficient product-role proof. Verify nonowner
allowed/denied actions, exact customer/member/organization scope and actual
gateway/backend effect after propagation. Audit records establish requested
actor/decision, not current state or completion. Report accepted state,
asynchronous convergence and observable outcome separately; escalate an
unsupported platform/provider repair with sanitized evidence.
