---
title: "Hub-and-Spoke Networking with Bicep: Azure Firewall and Peering"
category: how-to
tags: [azure, networking, hub-spoke, firewall, bicep, peering]
summary: Stand up a hub VNet, one spoke, Azure Firewall, bidirectional peering, and a default route that forces spoke egress through the firewall.
---

Corp landing zones need a real connectivity path, not a pile of isolated VNets.
This walkthrough builds a **self-managed hub-and-spoke** in one region: a hub
that hosts Azure Firewall, one workload spoke, **bidirectional peering**, and a
user-defined route that sends spoke egress to the firewall. The pattern matches
the [hub-spoke reference architecture](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/hub-spoke)
and the Cloud Adoption Framework [network topology guidance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/define-an-azure-network-topology).

You need an Azure subscription, Azure CLI, Bicep, and rights to create network
resources in a resource group. Azure Firewall Standard is the expensive piece —
budget for it before you deploy, and delete the group when you are done testing.

## What you are building

```text
Spoke 10.20.0.0/16                 Hub 10.10.0.0/16
┌─────────────────────┐            ┌──────────────────────────┐
│ snet-workload       │  peering   │ AzureFirewallSubnet /26  │
│ 10.20.1.0/24        │◄──────────►│   Azure Firewall         │
│ UDR 0.0.0.0/0 ──────┼────────────┤   private IP             │
│ private subnet      │            │ GatewaySubnet /26        │
└─────────────────────┘            │   (reserved, empty)      │
                                   └──────────────────────────┘
```

Peering is [non-transitive](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview).
The spoke learns the hub prefix automatically; it does **not** learn other
spokes, and it does **not** send internet traffic to the firewall until you
override the system default route. That override is a
[user-defined route](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
for `0.0.0.0/0` with next hop **Virtual appliance** and the firewall's private IP.

New virtual networks created with API versions after 31 March 2026 use
[private subnets by default](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access).
Workloads then need an explicit egress path. In this design that path is the
firewall, not a public IP on the VM.

## Address plan and subnet rules

Keep prefixes non-overlapping and easy to summarize later (`10.10.0.0/16` hub,
`10.20.0.0/16` first spoke). Two hub subnets have hard requirements:

- **`AzureFirewallSubnet`** must use that exact name and be at least `/26`. Do
  not attach an NSG. See the [Azure Firewall FAQ](https://learn.microsoft.com/en-us/azure/firewall/firewall-faq).
- **`GatewaySubnet`** is reserved for a future VPN or ExpressRoute gateway.
  Create it now so you do not have to reshuffle addresses later. A `/26` is
  enough headroom.

Use **Firewall Policy**, not classic firewall rules. Standard SKU is enough for
L3–L7 filtering and threat intelligence; move to Premium when you need TLS
inspection or IDPS ([Azure Firewall overview](https://learn.microsoft.com/en-us/azure/firewall/overview)).
For new firewalls, omit `zones` and let Azure place instances in zone-redundant
regions ([deploy Firewall with Bicep](https://learn.microsoft.com/en-us/azure/firewall/deploy-bicep)).

## Deploy the topology

Save the following as `main.bicep`. API versions are `2026-05-01`. The spoke
subnet is private, the route table points at the firewall private IP (never
hard-code `10.10.1.4`), and peering is created in both directions with
forwarded traffic allowed so a later second spoke can hairpin through the hub.

```bicep
@description('Azure region for every resource.')
param location string = resourceGroup().location

var hubPrefix = '10.10.0.0/16'
var firewallSubnetPrefix = '10.10.1.0/26'
var gatewaySubnetPrefix = '10.10.2.0/26'
var spokePrefix = '10.20.0.0/16'
var workloadSubnetPrefix = '10.20.1.0/24'

resource firewallPip 'Microsoft.Network/publicIPAddresses@2026-05-01' = {
  name: 'pip-fw-hub'
  location: location
  sku: {
    name: 'Standard'
  }
  properties: {
    publicIPAllocationMethod: 'Static'
    publicIPAddressVersion: 'IPv4'
  }
}

resource firewallPolicy 'Microsoft.Network/firewallPolicies@2026-05-01' = {
  name: 'fwpol-hub'
  location: location
  properties: {
    sku: {
      tier: 'Standard'
    }
    threatIntelMode: 'Alert'
  }
}

resource firewallRules 'Microsoft.Network/firewallPolicies/ruleCollectionGroups@2026-05-01' = {
  parent: firewallPolicy
  name: 'DefaultRuleCollectionGroup'
  properties: {
    priority: 200
    ruleCollections: [
      {
        ruleCollectionType: 'FirewallPolicyFilterRuleCollection'
        name: 'allow-spoke-https'
        priority: 300
        action: {
          type: 'Allow'
        }
        rules: [
          {
            ruleType: 'ApplicationRule'
            name: 'microsoft'
            sourceAddresses: [
              workloadSubnetPrefix
            ]
            protocols: [
              {
                protocolType: 'Https'
                port: 443
              }
            ]
            targetFqdns: [
              'www.microsoft.com'
            ]
          }
        ]
      }
    ]
  }
}

resource hubVnet 'Microsoft.Network/virtualNetworks@2026-05-01' = {
  name: 'vnet-hub'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        hubPrefix
      ]
    }
    subnets: [
      {
        name: 'AzureFirewallSubnet'
        properties: {
          addressPrefix: firewallSubnetPrefix
        }
      }
      {
        name: 'GatewaySubnet'
        properties: {
          addressPrefix: gatewaySubnetPrefix
        }
      }
    ]
  }
}

resource firewall 'Microsoft.Network/azureFirewalls@2026-05-01' = {
  name: 'fw-hub'
  location: location
  properties: {
    sku: {
      name: 'AZFW_VNet'
      tier: 'Standard'
    }
    firewallPolicy: {
      id: firewallPolicy.id
    }
    ipConfigurations: [
      {
        name: 'ipconfig1'
        properties: {
          subnet: {
            id: '${hubVnet.id}/subnets/AzureFirewallSubnet'
          }
          publicIPAddress: {
            id: firewallPip.id
          }
        }
      }
    ]
  }
  dependsOn: [
    firewallRules
  ]
}

resource spokeRouteTable 'Microsoft.Network/routeTables@2026-05-01' = {
  name: 'rt-spoke-workload'
  location: location
  properties: {
    disableBgpRoutePropagation: true
    routes: [
      {
        name: 'default-via-fw'
        properties: {
          addressPrefix: '0.0.0.0/0'
          nextHopType: 'VirtualAppliance'
          nextHopIpAddress: firewall.properties.ipConfigurations[0].properties.privateIPAddress
        }
      }
    ]
  }
}

resource spokeVnet 'Microsoft.Network/virtualNetworks@2026-05-01' = {
  name: 'vnet-spoke-app'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        spokePrefix
      ]
    }
    subnets: [
      {
        name: 'snet-workload'
        properties: {
          addressPrefix: workloadSubnetPrefix
          defaultOutboundAccess: false
          routeTable: {
            id: spokeRouteTable.id
          }
        }
      }
    ]
  }
}

resource hubToSpoke 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2026-05-01' = {
  parent: hubVnet
  name: 'hub-to-spoke-app'
  properties: {
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: false
    useRemoteGateways: false
    remoteVirtualNetwork: {
      id: spokeVnet.id
    }
  }
}

resource spokeToHub 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2026-05-01' = {
  parent: spokeVnet
  name: 'spoke-app-to-hub'
  properties: {
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: false
    useRemoteGateways: false
    remoteVirtualNetwork: {
      id: hubVnet.id
    }
  }
  dependsOn: [
    hubToSpoke
  ]
}

output firewallPrivateIp string = firewall.properties.ipConfigurations[0].properties.privateIPAddress
output firewallPublicIp string = firewallPip.properties.ipAddress
```

Deploy it, then confirm peering and the default route:

```bash
az group create --name rg-hubspoke-demo --location eastus

az deployment group create \
  --resource-group rg-hubspoke-demo \
  --template-file main.bicep

az network vnet peering list \
  --resource-group rg-hubspoke-demo \
  --vnet-name vnet-hub \
  --query "[].{name:name, state:peeringState}" \
  --output table

az network route-table route list \
  --resource-group rg-hubspoke-demo \
  --route-table-name rt-spoke-workload \
  --output table
```

Firewall provisioning often takes 10–15 minutes. Both peerings should show
`Connected`. The route table should list `0.0.0.0/0` with next hop type
`VirtualAppliance`.

Drop a test VM with **no public IP** into `snet-workload`, connect through
Bastion or a jump path you already trust, and check egress:

```bash
# From the spoke VM
curl -I https://www.microsoft.com    # allowed by the application rule
curl -I https://example.com          # denied unless you add a rule
```

Default Azure DNS (`168.63.129.16`) is a host virtual IP and
[is not subject to UDRs](https://learn.microsoft.com/en-us/azure/virtual-network/what-is-ip-address-168-63-129-16),
so name resolution still works without a firewall rule. The
`AzurePlatformDNS` service tag is valid on NSGs and
[not supported on Azure Firewall](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview).
Application rules still need the firewall to resolve the same FQDNs the VM
resolved. For production, enable DNS proxy on the policy and point spoke VNets
at the firewall private IP so both sides use one resolver.

## Routing details that bite later

Associate the route table with **workload subnets only**. Do not put a
`0.0.0.0/0` UDR on `AzureFirewallSubnet` in this basic design.

When you add a VPN or ExpressRoute gateway:

- Set `allowGatewayTransit` on the hub peering and `useRemoteGateways` on the
  spoke peering.
- Put a route table on `GatewaySubnet` with a route for **each spoke prefix**
  (not a summary) to the firewall private IP. Peering injects more-specific
  system routes; a `10.20.0.0/16` summary loses to the `/24` peering route.
  See [Azure Firewall in a multi-hub-and-spoke topology](https://learn.microsoft.com/en-us/azure/firewall/firewall-multi-hub-spoke).
- Keep `disableBgpRoutePropagation` true on spoke route tables so on-premises
  prefixes do not bypass the firewall.

Do not send the entire hub prefix (`10.10.0.0/16`) to the firewall from the
spoke. Return traffic after firewall SNAT would hairpin and drop.

Leave workload VMs without public IPs. Shared egress comes from the firewall
public IP (SNAT). If partners allow-list you, give them that address — or a
public IP prefix / NAT Gateway on `AzureFirewallSubnet` when SNAT ports run
out.

## Wrap-up / next steps

You now have a hub, a firewalled spoke, and peering that can grow: add the next
spoke with a new prefix, a second peering pair, and the same default route.
Keep shared services such as DNS resolvers in a dedicated spoke, not in the
hub VNet. When the gateway lands, fix `GatewaySubnet` routing before you
advertise anything on-premises.

Clean up the lab when you are finished:

```bash
az group delete --name rg-hubspoke-demo --yes --no-wait
```

Next on the backlog: lessons learned from **migrating to Azure Container Apps
from App Service**.
