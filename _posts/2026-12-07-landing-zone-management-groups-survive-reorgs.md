---
title: "Lessons Learned: Landing Zone Management Groups That Survive Reorgs"
category: lessons-learned
tags: [azure, landing-zones, management-groups, governance, bicep]
summary: Why org-chart management groups collapse under reorgs — and how archetype-based Azure Landing Zone design stays stable.
---

The first Azure Landing Zone I inherited had a management group for every business
unit, then a nested one for every team. It looked tidy in a slide. Six months and
two reorgs later, nobody trusted the hierarchy and every subscription move was a
policy surprise. Here's what I'd do differently — aligned with the Cloud Adoption
Framework [management group design area](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-management-groups).

## Lesson 1: Model policy intent, not the org chart

Management groups exist to **aggregate policy and initiative assignments**, not to
mirror HR. When Finance becomes FinOps and Retail absorbs Digital, your MG tree
shouldn't need a rewrite. Organize by **security, compliance, and connectivity** —
the ALZ archetypes (`Corp`, `Online`, `Sandbox`, plus regulated slices like PCI
when you truly need them). Keep the tree **flat** (ideally three to four levels).
Microsoft's [tailoring guidance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/tailoring-alz)
is blunt: expand archetypes horizontally; don't deepen the hierarchy for every new
requirement.

Capture org ownership with **tags** (`costCenter`, `owner`, `businessUnit`)
enforced by Azure Policy — tags survive reorgs without moving subscriptions.

## Lesson 2: Environments are subscriptions, not management groups

Dev / Test / Prod as sibling management groups feels natural and ages poorly.
Policy drift multiplies with every environment MG, and "move the app to prod"
becomes a hierarchy surgery. Prefer **separate subscriptions under the same
archetype** so they inherit the same guardrails. CAF says this explicitly: don't
create management groups for production, testing, and development environments.

Same rule for regions — don't invent a West Europe MG and an East US MG unless
you have real data-residency or sovereignty requirements that demand different
policy sets.

A durable starter shape:

```text
Tenant Root
└── Contoso (intermediate root)
    ├── Platform          (identity / connectivity / management / security)
    ├── Landing Zones
    │   ├── Corp          (hybrid / hub-connected workloads)
    │   ├── Online        (internet-facing or VNet-optional)
    │   └── Pci           (only if a subset needs stricter compliance)
    ├── Sandbox
    └── Decommissioned
```

## Lesson 3: Deploy the hierarchy as code — and protect who can change it

Hand-built trees rot. Encode the structure in Bicep so a reorg discussion becomes
a pull request, not a portal safari. Latest GA API for
`Microsoft.Management/managementGroups` is `2023-04-01`:

```bicep
targetScope = 'managementGroup'

@description('Stable management group id (not the display name).')
param parentMgId string = 'contoso'

@description('Archetype children under the intermediate root.')
param children array = [
  { name: 'platform', displayName: 'Platform' }
  { name: 'landingzones', displayName: 'Landing Zones' }
  { name: 'sandbox', displayName: 'Sandbox' }
  { name: 'decommissioned', displayName: 'Decommissioned' }
]

resource childGroups 'Microsoft.Management/managementGroups@2023-04-01' = [
  for child in children: {
    name: child.name
    scope: tenant()
    properties: {
      displayName: child.displayName
      details: {
        parent: {
          id: '/providers/Microsoft.Management/managementGroups/${parentMgId}'
        }
      }
    }
  }
]
```

```bash
az deployment mg what-if \
  --management-group-id contoso \
  --location eastus \
  --template-file mg-hierarchy.bicep

az deployment mg create \
  --management-group-id contoso \
  --location eastus \
  --template-file mg-hierarchy.bicep
```

Also turn on **Azure RBAC authorization for management group operations** so
every Entra principal can't spawn rogue MGs under the tenant root, and point the
**default management group** for new subscriptions at `Sandbox` (or a dedicated
holding group) so nothing lands unmanaged under Tenant Root.

## Lesson 4: Moving a subscription is a governance event

When a workload changes archetype — Online to Corp, or into a PCI MG — the
subscription **inherits the destination's policies and RBAC**. Existing resources
are audited against new policies; they are not magically remediated. Before you
move, compare what the subscription inherits **today** with what the destination
assigns — `az policy state summarize` at the target MG only reports resources
already under that MG, so it is not a pre-move preview for the incoming
subscription ([CAF transition guidance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/enterprise-scale/transition)):

```bash
SUB=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
DEST_MG=corp

# Where the subscription sits today
az account management-group entity list \
  --query "[?name=='${SUB}']"

# Policies the subscription inherits now (direct + parent MGs)
az policy assignment list \
  --scope "/subscriptions/${SUB}" \
  --disable-scope-strict-match true \
  --query "[].{name:displayName, scope:scope, mode:enforcementMode}" \
  -o table

# Policies waiting at the destination archetype (and its parents)
az policy assignment list \
  --scope "/providers/Microsoft.Management/managementGroups/${DEST_MG}" \
  --disable-scope-strict-match true \
  --query "[].{name:displayName, scope:scope, mode:enforcementMode}" \
  -o table

# Diff those lists (and an ARG inventory of locations/SKUs) before you move.
# True compliance against destination policies appears only after the move —
# then run: az policy state trigger-scan --subscription "$SUB"

# Move only after Owner/write rights exist on child + current + target parents
az account management-group subscription add \
  --name "$DEST_MG" \
  --subscription "$SUB"
```

Watch custom role definitions: if a role's `AssignableScopes` lives on the old
parent MG, the move can fail until you widen the scope or remove the assignment.
ARM can cache hierarchy changes for up to **30 minutes** — don't panic if the
portal lags.

## Lesson 5: Keep workload RBAC off the management group

Assigning Contributor to an app team at the Landing Zones MG feels convenient and
over-privileges every subscription under it. Hand workload access at the
**subscription or resource group** during subscription vending. Platform
operators who need broad read/write across subscriptions should use **Privileged
Identity Management** for time-boxed elevation — not standing Owner on a deep MG.
Secrets stay in **Key Vault** behind **managed identity**; never bake them into
templates, outputs, or pipeline variables.

## Wrap-up / next steps

Treat the hierarchy as a **policy delivery plane**, not an org chart. Ship
archetypes as code, attribute cost and ownership with tags, and make subscription
moves an explicit change with a compliance check first. When you need a new
requirement (PCI, confidential compute, a dedicated SOC platform slice), add a
sibling archetype under Landing Zones or Platform — don't nest another layer for
the team that asked for it.

Next up on the backlog: a how-to for **hub-and-spoke networking with Bicep**
(Azure Firewall + peering) so Corp landing zones have a real connectivity path
to inherit.
