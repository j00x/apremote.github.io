---
title: "Lessons Learned: Migrating to Azure Container Apps from App Service"
category: lessons-learned
tags: [azure, container-apps, app-service, revisions, networking]
summary: What actually broke when a familiar App Service workload moved to Container Apps — ports, scale-to-zero, disk, identity, and ingress.
---

App Service trained us to treat a web app as a long-lived host: Always On,
deployment slots, a writable `/home`, and app settings that just appear as
environment variables. Azure Container Apps is a better fit for container
microservices, but it is not App Service with a different SKU. The first
cutover I ran looked healthy in the portal and failed in production for
reasons that had nothing to do with the image build. These are the lessons
that stuck.

Microsoft's own comparison is the right starting point: App Service is
optimized for websites and web APIs; Container Apps is optimized for
general-purpose containers, revisions, and event-driven scale
([compare container options](https://learn.microsoft.com/en-us/azure/container-apps/compare-options)).
Stay on App Service when the app is a conventional web host. Move when you
need scale-to-zero, multiple active revisions, or jobs beside the HTTP app.

## Lesson 1: The listen port is not `WEBSITES_PORT`

App Service can auto-detect ports 80 and 8080, or you set `WEBSITES_PORT`.
That setting is **not** injected into the container
([App Service app settings](https://learn.microsoft.com/en-us/azure/app-service/reference-app-settings)).
Container Apps ignores it entirely. Ingress needs an explicit
`targetPort` that matches the process inside the image. External HTTP still
lands on 443 at the edge; the target port is only the container side
([configure ingress](https://learn.microsoft.com/en-us/azure/container-apps/ingress-how-to)).

If the app binds `0.0.0.0:8080` and ingress still points at 80, probes fail
and the revision never becomes ready. Make the port part of the image
contract, not an App Service leftover.

## Lesson 2: Scale-to-zero is not Always On

App Service Always On pings the app so it is not unloaded after idle time
([configure an App Service app](https://learn.microsoft.com/en-us/azure/app-service/configure-common)).
Container Apps defaults `minReplicas` to **0**. After idle, the next request
pays a [cold start](https://learn.microsoft.com/en-us/azure/container-apps/cold-start):
image pull, replica start, and app warmup. In-memory caches, sticky
background threads, and "the worker is always running" assumptions die here.

If the HTTP app must stay warm, set `minReplicas` to 1 or higher
([scaling rules](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)).
If the work is a queue consumer or cron job, do not hide it inside the web
process. Use a Container Apps job. A web revision that scaled to zero cannot
run a timer.

Also: if ingress is disabled and you set neither `minReplicas` nor a scale
rule, the app scales to zero and has no way to start again.

## Lesson 3: Revisions are not deployment slots

Slots give you a staging hostname and a swap. Container Apps gives you
immutable [revisions](https://learn.microsoft.com/en-us/azure/container-apps/revisions).
Single revision mode is the default: a new revision comes up, passes probes,
then takes traffic. Multiple revision mode is how you do blue-green or
canary, and **you** own the traffic weights.

Two traps showed up immediately:

- Ingress, secrets, and revision mode are **application-scope**. Changing
  them does not create a revision. Secret updates also do not restart
  existing revisions until you deploy or restart.
- Image, scale rules, and probes are **revision-scope**. A bad probe fails
  the new revision; in single mode, traffic stays on the old one.

Do not point DNS at a revision label and call it a slot swap. Labels are
useful, but production cutover is a traffic rule, not a hostname rename.

## Lesson 4: The container filesystem is ephemeral

Linux App Service can persist `/home` when
`WEBSITES_ENABLE_APP_SERVICE_STORAGE` is true. Container Apps gives each
replica a small ephemeral disk — 1 to 8 GiB depending on vCPU — that
disappears when the replica stops
([storage mounts](https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts)).
Uploads, SQLite files, and local Data Protection keys vanish on scale-in.

Mount Azure Files for anything that must survive a restart. Blob mounts are
not supported. If the app wrote session state to local disk, move that state
before you move the compute.

## Lesson 5: Identity and secrets do not copy across

App Service managed identity and Key Vault references feel similar, but the
token endpoint is different. Code that called the App Service identity URI
directly will break. The Azure Identity SDK hides that; raw HTTP does not
([managed identity](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity)).

Container Apps secrets live on the app, not in a revision. Prefer Key Vault
references over inline values, and grant the identity **Key Vault Secrets
User**
([manage secrets](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets)).
A system-assigned identity does not exist until after the app is created, so
the first Key Vault pull often needs a user-assigned identity. Never put
connection strings in the image or in plain revision environment variables.

ACR pulls should use that same identity, not a registry admin password.

## Lesson 6: Ingress visibility is not "public vs private"

This one burned a VNet design. App ingress `external` means "publish at the
environment boundary." App ingress `internal` means "only other apps in this
environment," and callers in the VNet get HTTP 404
([ingress overview](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview),
[connect apps](https://learn.microsoft.com/en-us/azure/container-apps/connect-apps)).

To keep an app off the internet but reachable from the spoke VNet:

1. Create the environment as internal (`--internal-only`). You cannot flip
   this later.
2. Set the app ingress to **external** so it is published on the
   environment's internal load balancer.

Default TCP probes are added when ingress is enabled. A slow-starting App
Service image can fail those probes and restart forever. Set a startup probe
with a realistic failure threshold
([health probes](https://learn.microsoft.com/en-us/azure/container-apps/health-probes)).

Custom domains also change. A subdomain CNAME must point at the container
app FQDN, not an intermediate CDN, or the managed certificate will not renew
([custom domains](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates)).
Keep `minReplicas` above zero while a managed certificate is issued if the
app would otherwise scale to zero.

## A revision contract worth copying

This is the shape I now require before cutover. API versions are
`2026-07-01`. Replace the image and identity IDs; do not paste secrets.

```bicep
resource env 'Microsoft.App/managedEnvironments@2026-07-01' = {
  name: 'cae-app'
  location: resourceGroup().location
  properties: {
    workloadProfiles: [
      {
        name: 'Consumption'
        workloadProfileType: 'Consumption'
      }
    ]
  }
}

resource app 'Microsoft.App/containerApps@2026-07-01' = {
  name: 'ca-orders'
  location: resourceGroup().location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.ManagedIdentity/userAssignedIdentities/id-orders': {}
    }
  }
  properties: {
    environmentId: env.id
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: true
        targetPort: 8080
        allowInsecure: false
        transport: 'auto'
      }
      secrets: [
        {
          name: 'sql-connection'
          keyVaultUrl: 'https://kv-orders${environment().suffixes.keyvaultDns}/secrets/sql-connection'
          identity: '/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.ManagedIdentity/userAssignedIdentities/id-orders'
        }
      ]
    }
    template: {
      containers: [
        {
          name: 'orders'
          image: 'crorders.azurecr.io/orders:2026-12-21'
          probes: [
            {
              type: 'Startup'
              httpGet: {
                path: '/healthz'
                port: 8080
              }
              failureThreshold: 30
              periodSeconds: 5
            }
            {
              type: 'Readiness'
              httpGet: {
                path: '/healthz'
                port: 8080
              }
            }
          ]
          env: [
            {
              name: 'SQL_CONNECTION'
              secretRef: 'sql-connection'
            }
          ]
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 10
      }
    }
  }
}
```

```bash
az containerapp revision list \
  --name ca-orders \
  --resource-group rg-orders \
  --query "[].{name:name, active:properties.active, traffic:properties.trafficWeight}" \
  --output table

az containerapp show \
  --name ca-orders \
  --resource-group rg-orders \
  --query properties.configuration.ingress.targetPort
```

## Wrap-up / next steps

Treat the migration as a contract change, not a host rename. Pin the listen
port, decide whether zero replicas are acceptable, move durable files off
local disk, and re-home identity and secrets before DNS cutover. Keep App
Service where slots, Always On, and `/home` are doing real work. Use
Container Apps where revisions, scale rules, and jobs are the point.

Next on the backlog: a how-to for a policy-as-code pipeline that deploys
Azure Policy through GitHub Actions and Bicep.
