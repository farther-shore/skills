# Changelog

## [Unreleased]

## [6.9.0] - 2027-01-01

- The backends and runtime skill says each business has one private network, on every plan. It named organization networks and per-plan counts.
- The backends and runtime skill covers a customer's own Kubernetes cluster: prepare the business with the guide's setup command, install the environments operator once, then verify production and a preview per pull request from observed state.
- The backends and runtime skill creates the secret key as its own step (`farthershore backends keys create <business> --for all`). Creating a business or binding a backend no longer issues one.

## [6.8.0] - 2026-12-31

- Release an active business with `businesses release`. A release published by hand on GitHub goes live only when its publisher can publish the business, and one published by automation only when the business allows it.

## [6.7.0] - 2026-12-29

- Compare the code with what is live before changing or releasing it. A release replaces every dashboard edit, so copy a live value into the code to keep it, or replace it on purpose with the owner's approval.
- Change prices, trials, limits and included usage with a reviewed `contract set`, which never writes to the repository. The change stays live until the next production release. A difference between live and the code never fails a check.

## [6.6.0] - 2026-12-28

- The backends and runtime skill covers analytics events: track one from the verified context or the SDK client, then follow the events guide to list and count it.

## [6.5.0] - 2026-12-23

- The customer operations and overview skills no longer describe change proposals, which were removed. Access requests remain: a member asks for a permission and an owner or admin approves or denies it.

## [6.4.0] - 2026-12-18

- The backends and runtime skill covers background usage: declare it with `fs.backgroundUsage`, report it with the SDK client, and end the customer's work when the answer says stop.

## [6.3.2] - 2026-12-16

- The customer operations skill says the platform Operator is retired, names the permissions automation rules need, and no longer links to the removed Operator page.

## [6.3.1] - 2026-12-11

- Clarify which permissions automation rules require and when a rule stops firing after its creator loses access.
