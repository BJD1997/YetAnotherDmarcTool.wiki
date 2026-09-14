# Deploying on Azure Container Apps

A managed, autoscaling cloud deployment: a **private (VNet-integrated)**
PostgreSQL Flexible Server, a **private** Key Vault holding every secret,
and Container Apps that scale the `api` on HTTP concurrency and the
`worker` on the background-job queue depth. A **sizing-tier system**
(Test / Small / Medium / Large) pre-fills network, Postgres, and
replica-count sizing so you pick one option instead of reasoning about a
dozen numeric fields individually.

> **This page is the narrative overview.** The exact parameter tables,
> prerequisites, and manual `az deployment` path live in
> [`deploy/azure/README.md`](https://github.com/BJD1997/YetAnotherDmarcTool/blob/v0.1.5-beta/deploy/azure/README.md)
> in the repo, right next to the Bicep source it documents — that file is
> the source of truth; this page won't duplicate it.

## What it provisions

- **VNet** with three subnets — Container Apps, Postgres, and a
  non-delegated one for the Key Vault private endpoint — plus private DNS
  zones for both.
- **PostgreSQL Flexible Server**, private access only, SKU/storage sized by
  the deployment tier.
- **Key Vault**, private-endpoint-only, holding every secret the app needs.
- **Container Apps environment**: `api` (external ingress, HTTP-concurrency
  autoscale) and `worker` (internal, KEDA Postgres-queue-depth autoscale),
  each running a DNSSEC Unbound resolver sidecar.
- A one-off **migrate job** that creates the app's database role, runs
  Alembic, and bootstraps the platform admin — gated so the apps don't start
  until it succeeds.

## Sizing tiers

One radio-button choice (Test / Small / Medium / Large) pre-fills VNet
CIDRs, the Postgres SKU, and api/worker replica ceilings from a single
lookup table. Every value stays individually overridable. **Postgres high
availability** is a separate, independent checkbox — not tied to any tier
— since availability posture and compute size are different decisions;
it's hidden for Test/Small, since Azure's Burstable Postgres tier those two
use doesn't support zone-redundant HA at all.

## Current status

The Deploy-to-Azure button resolves a real, compiled template
(`bicep build` clean — 0 errors, 0 warnings) with its parameters
cross-checked against the Portal wizard. What it hasn't had yet is a
deployment against a live Azure subscription, so treat the first click as
the actual end-to-end test — if anything doesn't resolve as expected, the
manual `az deployment group create -f main.bicep` path
(documented in [`deploy/azure/README.md`](https://github.com/BJD1997/YetAnotherDmarcTool/blob/v0.1.5-beta/deploy/azure/README.md#manual-deploy-instead-of-the-button))
is the fallback, and `az deployment group what-if` previews before anything
is actually created.

This work currently lives on the `v0.1.5-beta` branch, not yet promoted to
`master`/a stable release.

## Next step

Once deployed, **[Onboarding Your First Organization](Onboarding-Your-First-Organization)**
is the same flow regardless of which deployment path you used to get there.

---
*[← Deploying with Portainer](Deploying-with-Portainer) · [Configuration Reference →](Configuration-Reference)*
