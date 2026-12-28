---
title: "Azure Policy as Code: Ship Guardrails Through Pull Requests"
category: how-to
tags: [azure, policy, governance, bicep, github-actions, devops]
summary: Deploy custom Azure Policy definitions, an initiative, and a subscription assignment from GitHub Actions with Bicep and OIDC — audit first, then enforce.
---

Portal-clicked policy assignments drift the moment someone "fixes" production
by hand. This walkthrough puts two custom guardrails — a required
`environment` tag and an allowed-location list — into GitHub, deploys them
with Bicep at subscription scope, and gates the change behind a pull request.
The first assignment lands in **`DoNotEnforce`** so you can read compliance
before anything is denied. That is the workflow Microsoft describes in
[Design Azure Policy as Code](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-as-code).

## Prerequisites

- An Azure subscription you can assign policy on, plus permission to create
  an app registration (or a user-assigned managed identity) and a federated
  credential.
- Azure CLI, Bicep CLI, and a GitHub repository that will own the pipeline.
- `Microsoft.PolicyInsights` registered on the subscription if you plan to
  query compliance after the assignment lands.

You will grant the pipeline identity **Resource Policy Contributor** at the
subscription. That role can write definitions, initiatives, assignments, and
deployments. It cannot create role assignments, which is fine here: both
policies use `Deny`, so the assignment does not need a managed identity.
`Modify` and `DeployIfNotExists` would need extra RBAC on the assignment
identity — leave those for a later change.

## What you are shipping

One subscription-scoped Bicep file creates:

1. A custom policy that denies resources missing the `environment` tag.
2. A custom policy that denies resources outside an approved region list.
3. An initiative that binds those definitions together.
4. A subscription assignment named `guardrails-dev`.

Keep assignment **resource names** short. At subscription scope the limit is
64 characters; at management group scope it is **24**
([naming rules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules)).
The display name can be longer.

API version `2026-07-01` is the current GA version for
`policyDefinitions`, `policySetDefinitions`, and `policyAssignments`.

## Author the Bicep

Save this as `policy/main.bicep`. `targetScope = 'subscription'` is required
for policy resources at this level
([subscription deployments](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-to-subscription)).

```bicep
targetScope = 'subscription'

@description('Allowed Azure regions for resources that have a location.')
param allowedLocations array = [
  'eastus'
  'eastus2'
  'westus2'
]

@description('DoNotEnforce audits without blocking. Default enforces deny.')
@allowed([
  'Default'
  'DoNotEnforce'
])
param enforcementMode string = 'DoNotEnforce'

resource requireEnvTag 'Microsoft.Authorization/policyDefinitions@2026-07-01' = {
  name: 'require-environment-tag'
  properties: {
    displayName: 'Require an environment tag on resources'
    policyType: 'Custom'
    mode: 'Indexed'
    metadata: {
      category: 'Tags'
    }
    parameters: {
      tagName: {
        type: 'String'
        defaultValue: 'environment'
      }
      effect: {
        type: 'String'
        defaultValue: 'Deny'
        allowedValues: [
          'Audit'
          'Deny'
          'Disabled'
        ]
      }
    }
    policyRule: {
      if: {
        field: '[concat(\'tags[\', parameters(\'tagName\'), \']\')]'
        exists: 'false'
      }
      then: {
        effect: '[parameters(\'effect\')]'
      }
    }
  }
}

resource allowedLocationsPolicy 'Microsoft.Authorization/policyDefinitions@2026-07-01' = {
  name: 'allowed-locations'
  properties: {
    displayName: 'Allowed locations'
    policyType: 'Custom'
    mode: 'Indexed'
    metadata: {
      category: 'General'
    }
    parameters: {
      listOfAllowedLocations: {
        type: 'Array'
        metadata: {
          strongType: 'location'
        }
      }
      effect: {
        type: 'String'
        defaultValue: 'Deny'
        allowedValues: [
          'Audit'
          'Deny'
          'Disabled'
        ]
      }
    }
    policyRule: {
      if: {
        allOf: [
          {
            field: 'location'
            notEquals: 'global'
          }
          {
            field: 'location'
            notIn: '[parameters(\'listOfAllowedLocations\')]'
          }
        ]
      }
      then: {
        effect: '[parameters(\'effect\')]'
      }
    }
  }
}

resource guardrailSet 'Microsoft.Authorization/policySetDefinitions@2026-07-01' = {
  name: 'platform-guardrails'
  properties: {
    displayName: 'Platform guardrails'
    policyType: 'Custom'
    metadata: {
      category: 'Governance'
    }
    parameters: {
      allowedLocations: {
        type: 'Array'
        metadata: {
          strongType: 'location'
        }
      }
    }
    policyDefinitions: [
      {
        policyDefinitionReferenceId: 'requireEnvironmentTag'
        policyDefinitionId: requireEnvTag.id
        parameters: {
          tagName: {
            value: 'environment'
          }
          effect: {
            value: 'Deny'
          }
        }
      }
      {
        policyDefinitionReferenceId: 'allowedLocations'
        policyDefinitionId: allowedLocationsPolicy.id
        parameters: {
          listOfAllowedLocations: {
            value: '[parameters(\'allowedLocations\')]'
          }
          effect: {
            value: 'Deny'
          }
        }
      }
    ]
  }
}

resource guardrailAssignment 'Microsoft.Authorization/policyAssignments@2026-07-01' = {
  name: 'guardrails-dev'
  properties: {
    displayName: 'Platform guardrails (dev subscription)'
    policyDefinitionId: guardrailSet.id
    enforcementMode: enforcementMode
    parameters: {
      allowedLocations: {
        value: allowedLocations
      }
    }
    nonComplianceMessages: [
      {
        message: 'Resources in this subscription must carry an environment tag and live in an approved region.'
      }
    ]
  }
}

output assignmentId string = guardrailAssignment.id
```

`mode: 'Indexed'` evaluates resource types that support tags and location,
and skips resource groups. Use `All` only when you intend to evaluate every
resource type, including resource groups. `DoNotEnforce` still evaluates
compliance; it does not apply the deny effect
([assignment structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/assignment-structure)).

Validate locally before the first pull request:

```bash
az bicep build --file policy/main.bicep

az deployment sub what-if \
  --name policy-guardrails \
  --location eastus \
  --template-file policy/main.bicep \
  --parameters enforcementMode=DoNotEnforce
```

Subscription deployments need a `--location`. That region stores deployment
metadata; it is not the region of the policy objects.

## Give GitHub a federated identity

Do not store a client secret. Create an app registration, grant it
**Resource Policy Contributor** on the target subscription, and trust GitHub
OIDC
([OIDC login](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)).

```bash
ORG=contoso
REPO=platform-policy
SUB=$(az account show --query id -o tsv)

APP_ID=$(az ad app create --display-name "gh-policy-pipeline" --query appId -o tsv)
az ad sp create --id "$APP_ID"

az role assignment create \
  --assignee "$APP_ID" \
  --role "Resource Policy Contributor" \
  --scope "/subscriptions/${SUB}"

# Pull requests run what-if
az ad app federated-credential create --id "$APP_ID" --parameters "{
  \"name\": \"github-pr\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:${ORG}/${REPO}:pull_request\",
  \"audiences\": [\"api://AzureADTokenExchange\"]
}"

# Merges to main deploy
az ad app federated-credential create --id "$APP_ID" --parameters "{
  \"name\": \"github-main\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:${ORG}/${REPO}:ref:refs/heads/main\",
  \"audiences\": [\"api://AzureADTokenExchange\"]
}"
```

Store `AZURE_CLIENT_ID` (the app ID), `AZURE_TENANT_ID`, and
`AZURE_SUBSCRIPTION_ID` as GitHub Actions secrets. Those values identify the
federated app; they are not passwords. Scope the federated subject to this
repo. A wildcard subject lets any workflow in the org mint tokens for the
subscription.

## Wire the GitHub Actions workflow

Pull requests run **what-if**. Merges to `main` deploy. Microsoft's current
Bicep quickstart uses `azure/login@v3` and `azure/bicep-deploy@v2`
([deploy Bicep with GitHub Actions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-github-actions)).
Subscription-scoped `bicep-deploy` jobs must pass `location`.

```yaml
name: policy-guardrails

on:
  pull_request:
    paths:
      - "policy/**"
      - ".github/workflows/policy-guardrails.yml"
  push:
    branches: [main]
    paths:
      - "policy/**"
      - ".github/workflows/policy-guardrails.yml"

permissions:
  id-token: write
  contents: read

jobs:
  what-if:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/bicep-deploy@v2
        with:
          type: deployment
          operation: whatIf
          name: policy-guardrails
          location: eastus
          scope: subscription
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
          template-file: ./policy/main.bicep
          parameters: '{"enforcementMode":"DoNotEnforce"}'

  deploy:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: azure/login@v3
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/bicep-deploy@v2
        with:
          type: deployment
          operation: create
          name: policy-guardrails
          location: eastus
          scope: subscription
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
          template-file: ./policy/main.bicep
          parameters: '{"enforcementMode":"DoNotEnforce"}'
```

Protect `main` so this workflow is the only writer of policy assignments.
Human Owner rights on the subscription will otherwise recreate portal drift.

## Read compliance, then enforce

A new assignment can take several minutes to apply, and a full evaluation
cycle can take longer
([compliance data](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data)).
Trigger a scan, then list non-compliant resources:

```bash
az policy state trigger-scan

az policy state list \
  --filter "PolicyAssignmentName eq 'guardrails-dev' and ComplianceState eq 'NonCompliant'" \
  --query "[].{resource:resourceId, policy:policyDefinitionName}" \
  -o table
```

Fix the noisy resources, or add a time-boxed exemption if a workload truly
cannot comply yet. When the deny would have blocked only the changes you
intend to block, flip the pipeline parameter to `Default` in a second pull
request. Keep `DoNotEnforce` on a dedicated validation subscription if you
want a permanent audit lane.

Costs stay small: policy evaluation is included with Azure Resource Manager.
The operational cost is process — every exception now needs a pull request
instead of a portal click. That is the point.

## Wrap-up / next steps

Treat policy like any other production dependency: definitions in Git,
what-if on the pull request, deploy from `main`, audit with `DoNotEnforce`,
then enforce. The pipeline identity stays on **Resource Policy Contributor**
and authenticates with OIDC, so there is no client secret to rotate or leak.

Next, pin the assignment at a management group once the subscription shape
is stable, and add a required-tags policy for `owner` and `costCenter`. When
you introduce `Modify` or `DeployIfNotExists`, give the assignment a managed
identity and grant only the roles named in the policy rule.
