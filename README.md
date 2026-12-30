# FartherShore Skills

Six workflows for building and operating a FartherShore business. Skills retain
critical decisions, dependency order, authority and evidence boundaries. Current
versioned documentation owns syntax, catalogs, provider recipes and recovery
detail. Load only workflows needed for the task; each works when invoked directly.

| Skill                                                                                 | Use for                                                                        |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [overview](skills/farthershore-overview/SKILL.md)                                     | Ownership, installed capability discovery, creation and diagnostic routing     |
| [business-sdk](skills/farthershore-business-sdk/SKILL.md)                             | Contract design, commerce, metering and permission vocabulary                  |
| [backends-and-runtime](skills/farthershore-backends-and-runtime/SKILL.md)             | Host/binding/token/start order, verified identity and observed usage           |
| [building-uis](skills/farthershore-building-uis/SKILL.md)                             | Product-led managed/custom composition and customer journey proof              |
| [environments-and-releasing](skills/farthershore-environments-and-releasing/SKILL.md) | Managed repo checks, preview/personas, first paid launch and recovery          |
| [customer-operations](skills/farthershore-customer-operations/SKILL.md)               | Live customer/builder state, access requests, automation and communications |

Design contractual structure in `business/`. Live edits can change supported
values without the repository. They stay until the next production release,
which replaces them. Compare with the live contract before releasing. Check installed
help for the contract workflow and report missing commands before proceeding.
Platform operations own live metadata, origins, credentials, customers and activation.
External hosts own application deployment and process secrets. Hosting is a
prerequisite only for products with an upstream. Explicitly backend-free hosted
products are valid. Builder repositories and the platform monorepo have different
branch/release rules.

## Documentation and tooling

Resolve target, principal and installed pins → search in task language → read the
full guide including prerequisites/recovery → describe methods/types, permissions
and safety metadata → execute the authorized effect → verify its actual outcome.
Search excerpts select guides; they do not replace them. The `farthershore` CLI
is the only agent surface: `farthershore docs search`/`docs read` retrieve
guides, `farthershore operations list` and leaf `--help` describe operations,
and `farthershore outdated` reports stale npm packages or CLI. There is
no platform-hosted agent server (MCP) and no `code` command. Sign-in is
`farthershore login` (browser, or `--device`/`--headless`); unattended
automation uses an organization access token through `--token-stdin` or
`FARTHERSHORE_TOKEN`. Discover what is installed rather than assume the newest
source is deployed.

If search is unavailable, use canonical reads, section reads, index/corpora or
full Markdown retrieval through https://docs.farthershore.com/llms.txt. If current
critical instructions cannot be read, report the gap before dependent launches,
payment, credential or authority changes. Do not guess or silently change target.
Repository changes still use edits/builds/Git, even if a similarly named operation
appears in search. No private API workaround.

Check `farthershore --version` and current leaf help before using commands
such as `businesses`, `backends` or `access_tokens`. Match documentation to
the installed CLI and SDKs. The skills version does not select an SDK version.
`scripts/docs-link-evidence.json` records the checkout commit and page hashes
used for local validation. Verify deployment and live retrieval separately.

## Install or update

Agents setting up a builder's machine use `farthershore skills install`, which
installs the latest release the installed CLI supports (its `minCli`) and
verifies its archive hash.
Maintainers install the complete immutable tagged bundle directly:

```bash
npx skills add https://github.com/farther-shore/skills/tree/<tag> --skill '*' -g -y
```

Use the release required by the business repository; do not mix bundle tags.
Source commits do not publish a release or update existing clients; the
platform pins one reviewed tag, commit and archive hash.

After successful complete installation, move only recognized retired bundle
entries to a recoverable backup outside discovered skill roots. Preserve unrelated
and customized skills, prior working installation on failure, and rollback
protections. Never remove old entries before candidate installation succeeds.
Verify the installed CLI supports this retirement mapping before rollout; older
installers may know a different name set. No minimum version is invented here.

| Retired name                                   | Retained destination             |
| ---------------------------------------------- | -------------------------------- |
| [farthershore-agent-operations](skills/farthershore-overview/SKILL.md) | [farthershore-overview](skills/farthershore-overview/SKILL.md) |
| [farthershore-quickstart](skills/farthershore-overview/SKILL.md) | [farthershore-overview](skills/farthershore-overview/SKILL.md) |
| [farthershore-observability-and-troubleshooting](skills/farthershore-overview/SKILL.md) | [farthershore-overview](skills/farthershore-overview/SKILL.md) |
| [farthershore-plans-and-metering](skills/farthershore-business-sdk/SKILL.md) | [farthershore-business-sdk](skills/farthershore-business-sdk/SKILL.md) |
| [farthershore-governance](skills/farthershore-customer-operations/SKILL.md) | [farthershore-customer-operations](skills/farthershore-customer-operations/SKILL.md) |

There are no active alias/shim skills. `bundle.json` is the declared active and
retired inventory; discovery must match names exactly.

## Verify a contribution

```bash
node --test scripts/*.test.mjs
node scripts/validate-skills.mjs
node scripts/validate-doc-links.mjs --docs-root /path/to/candidate/packages/platform-docs/docs
```

See [CONTRIBUTING.md](CONTRIBUTING.md). Local fixtures, source-link checks and
behavioral evaluations do not certify live search ranking, deployments, payments
or end-to-end platform behavior. Compatible docs/search publication, verified
complete-bundle installation/retirement and an approved immutable release/pin
update remain distribution prerequisites.
