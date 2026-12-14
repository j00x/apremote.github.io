---
title: "Hub-and-Spoke with Bicep: Azure Firewall and Peering"
category: how-to
tags: [azure, networking, firewall, bicep, hub-spoke]
summary: Deploy a hub, Azure Firewall Standard, and two spokes in Bicep so east-west and internet traffic is inspected.
---

Peering two spokes to a hub does not connect the spokes to each other, and it
does not give a private subnet a path to the internet. This walkthrough deploys
the piece that does both: a hub virtual network, **Azure Firewall Standard**
with a Firewall Policy, and two spokes whose default route is the firewall.

It is the self-managed hub from the Architecture Center
[hub-spoke topology](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke),
with the routing behavior in
[Use Azure Firewall to route a multi-hub and spoke topology](https://learn.microsoft.com/en-us/azure/firewall/firewall-multi-hub-spoke).
Virtual WAN is the managed alternative when you want Microsoft to own the hub.
This post keeps the hub in your template so the routes stay visible.

You need **Network Contributor** on a subscription, `az login`, and the
`Microsoft.Network` provider registered. The template contains no secrets. The
firewall SNATs internet traffic to its own Standard public IP.

**Cost.** Azure Firewall Standard bills for every hour it exists, plus data
processed. That hourly charge is the lab. Read the
[pricing page](https://azure.microsoft.com/pricing/details/azure-firewall/)
before you deploy, and delete the resource group when you are finished. Basic
is the wrong SKU here: it requires a second subnet,
`AzureFirewallManagementSubnet`, and it cannot run threat intelligence in deny
mode. Premium adds IDPS and TLS inspection you do not need to prove the routing.

## Address plan

- **Hub** `10.0.0.0/16` — `AzureFirewallSubnet` `10.0.1.0/26`
- **Spoke app** `10.1.0.0/16` — `snet-app` `10.1.1.0/24`
- **Spoke data** `10.2.0.0/16` — `snet-data` `10.2.1.0/24`

Leave **10.0.2.0/27** unused in the hub. That is the future `GatewaySubnet`.
This template does not deploy VPN or ExpressRoute.

The firewall subnet must be named exactly `AzureFirewallSubnet`, at least a
**/26**, and it must not have a network security group. A /26 covers every
scale-out the service does. Subnet NSGs on that name are disabled so they
cannot break the fabric. See the
[Azure Firewall FAQ](https://learn.microsoft.com/en-us/azure/firewall/firewall-faq).

## What the routes actually do

Spokes peer only to the hub. Peering is not transitive, so `10.1.0.0/16` has
no system route to `10.2.0.0/16`. One user-defined route, `0.0.0.0/0` with
next hop **VirtualAppliance** (the firewall private IP), covers spoke-to-spoke
and spoke-to-internet. More specific system routes still win. Traffic inside a
spoke stays in that spoke. Traffic to the hub prefix `10.0.0.0/16` follows the
peering. That second case is the one people break: the firewall private IP
lives in the hub, so packets addressed to it have to use the peering, not a
route that sends them back to the firewall.

API versions released after 31 March 2026 default new subnets to private:
`defaultOutboundAccess` is `false`, and a VM no longer receives an implicit
public IP. This template uses `2026-03-01` and sets that property itself, so
the subnets are private on the API version current Bicep still type-checks.
The firewall public IP is the explicit egress path. See
[default outbound access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access).

Turn on **allow forwarded traffic** on every peering leg. The firewall
forwards packets it did not originate. With the flag off, those packets are
dropped at the peering.

Azure Firewall does not SNAT network-rule traffic whose destination is RFC 1918
(`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) or RFC 6598 (`100.64.0.0/10`).
Spoke-to-spoke keeps the real source address, so the return path has to hit
the firewall too. Both spokes share one route table. See
[SNAT private IP address ranges](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range).

## Firewall policy

The policy tier is **Standard**, matching the firewall SKU `AZFW_VNet` /
Standard. Threat intelligence mode is **Alert**. **Deny** is evaluated before
your allow rules and will drop flows you have not listed yet. Switch it after
you have logs. There is no management subnet. That subnet is required for
Basic, and for forced tunneling on the other SKUs. This design is not
forced-tunnel.

The policy denies until a rule allows. Two rule collection groups, serialized
so they do not write the policy at the same time:

- **Network rules**, priority 200. TCP 443 and ICMP between the two spoke
  prefixes only. A network rule for `0.0.0.0/0` on port 443 would hide every
  FQDN rule. Network rules run before application rules, and the first match
  stops processing. See
  [rule processing](https://learn.microsoft.com/en-us/azure/firewall/rule-processing).
- **Application rule**, priority 300. HTTPS to `www.microsoft.com` from the
  app spoke only. The data spoke can reach the app spoke on 443 and cannot
  browse the internet. That split is deliberate.

`disableBgpRoutePropagation` stays `false` because there is no gateway. When
you add VPN or ExpressRoute, set it to `true` on the spoke table. Otherwise
on-premises prefixes are more specific than `0.0.0.0/0` and skip the firewall.
On the gateway subnet, route each spoke prefix exactly. A summary loses to the
peering system routes. Both points are in the multi-hub article above. Do not
put the hub prefix itself in the spoke route table. That override loops return
traffic, including firewall SNAT, back into the firewall.

Child writes to the same virtual network are serialized in the template. Azure
returns 409 if a subnet update and a peering update land together.

## Deploy

Resource types use Microsoft.Network `2026-03-01`
([azureFirewalls](https://learn.microsoft.com/en-us/azure/templates/microsoft.network/2026-03-01/azurefirewalls)),
the newest version current Bicep type-checks. Save this as `main.bicep`.

```bicep
targetScope = 'resourceGroup'

@description('Region. Azure Firewall must be offered there.')
param location string = 'eastus2'

var spokeAppPrefix = '10.1.0.0/16'
var spokeDataPrefix = '10.2.0.0/16'

resource pip 'Microsoft.Network/publicIPAddresses@2026-03-01' = {
  name: 'pip-afw-hub'
  location: location
  sku: {
    name: 'Standard'
    tier: 'Regional'
  }
  properties: {
    publicIPAllocationMethod: 'Static'
    publicIPAddressVersion: 'IPv4'
  }
}

resource hub 'Microsoft.Network/virtualNetworks@2026-03-01' = {
  name: 'vnet-hub'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.0.0.0/16'
      ]
    }
  }
}

resource firewallSubnet 'Microsoft.Network/virtualNetworks/subnets@2026-03-01' = {
  parent: hub
  name: 'AzureFirewallSubnet'
  properties: {
    addressPrefix: '10.0.1.0/26'
    defaultOutboundAccess: false
  }
}

resource policy 'Microsoft.Network/firewallPolicies@2026-03-01' = {
  name: 'afwp-hub'
  location: location
  properties: {
    sku: {
      tier: 'Standard'
    }
    threatIntelMode: 'Alert'
  }
}

resource networkRules 'Microsoft.Network/firewallPolicies/ruleCollectionGroups@2026-03-01' = {
  parent: policy
  name: 'rcg-network'
  properties: {
    priority: 200
    ruleCollections: [
      {
        ruleCollectionType: 'FirewallPolicyFilterRuleCollection'
        name: 'east-west'
        priority: 200
        action: {
          type: 'Allow'
        }
        rules: [
          {
            ruleType: 'NetworkRule'
            name: 'spokes-tcp-443'
            ipProtocols: [
              'TCP'
            ]
            sourceAddresses: [
              spokeAppPrefix
              spokeDataPrefix
            ]
            destinationAddresses: [
              spokeAppPrefix
              spokeDataPrefix
            ]
            destinationPorts: [
              '443'
            ]
          }
          {
            ruleType: 'NetworkRule'
            name: 'spokes-icmp'
            ipProtocols: [
              'ICMP'
            ]
            sourceAddresses: [
              spokeAppPrefix
              spokeDataPrefix
            ]
            destinationAddresses: [
              spokeAppPrefix
              spokeDataPrefix
            ]
            destinationPorts: [
              '*'
            ]
          }
        ]
      }
    ]
  }
}

resource appRules 'Microsoft.Network/firewallPolicies/ruleCollectionGroups@2026-03-01' = {
  parent: policy
  name: 'rcg-application'
  dependsOn: [
    networkRules
  ]
  properties: {
    priority: 300
    ruleCollections: [
      {
        ruleCollectionType: 'FirewallPolicyFilterRuleCollection'
        name: 'app-egress-fqdn'
        priority: 300
        action: {
          type: 'Allow'
        }
        rules: [
          {
            ruleType: 'ApplicationRule'
            name: 'allow-microsoft-https'
            sourceAddresses: [
              spokeAppPrefix
            ]
            targetFqdns: [
              'www.microsoft.com'
            ]
            protocols: [
              {
                protocolType: 'Https'
                port: 443
              }
            ]
          }
        ]
      }
    ]
  }
}

resource firewall 'Microsoft.Network/azureFirewalls@2026-03-01' = {
  name: 'afw-hub'
  location: location
  dependsOn: [
    appRules
  ]
  properties: {
    sku: {
      name: 'AZFW_VNet'
      tier: 'Standard'
    }
    firewallPolicy: {
      id: policy.id
    }
    ipConfigurations: [
      {
        name: 'ipconfig-hub'
        properties: {
          subnet: {
            id: firewallSubnet.id
          }
          publicIPAddress: {
            id: pip.id
          }
        }
      }
    ]
  }
}

resource routeTable 'Microsoft.Network/routeTables@2026-03-01' = {
  name: 'rt-spokes'
  location: location
  properties: {
    disableBgpRoutePropagation: false
    routes: [
      {
        name: 'default-via-firewall'
        properties: {
          addressPrefix: '0.0.0.0/0'
          nextHopType: 'VirtualAppliance'
          nextHopIpAddress: firewall.properties.ipConfigurations[0].properties.privateIPAddress
        }
      }
    ]
  }
}

resource spokeApp 'Microsoft.Network/virtualNetworks@2026-03-01' = {
  name: 'vnet-spoke-app'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        spokeAppPrefix
      ]
    }
  }
}

resource spokeAppSubnet 'Microsoft.Network/virtualNetworks/subnets@2026-03-01' = {
  parent: spokeApp
  name: 'snet-app'
  properties: {
    addressPrefix: '10.1.1.0/24'
    defaultOutboundAccess: false
    routeTable: {
      id: routeTable.id
    }
  }
}

resource spokeData 'Microsoft.Network/virtualNetworks@2026-03-01' = {
  name: 'vnet-spoke-data'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        spokeDataPrefix
      ]
    }
  }
}

resource spokeDataSubnet 'Microsoft.Network/virtualNetworks/subnets@2026-03-01' = {
  parent: spokeData
  name: 'snet-data'
  properties: {
    addressPrefix: '10.2.1.0/24'
    defaultOutboundAccess: false
    routeTable: {
      id: routeTable.id
    }
  }
}

resource peerHubToApp 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2026-03-01' = {
  parent: hub
  name: 'peer-hub-to-spoke-app'
  dependsOn: [
    firewallSubnet
  ]
  properties: {
    remoteVirtualNetwork: {
      id: spokeApp.id
    }
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: false
  }
}

resource peerAppToHub 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2026-03-01' = {
  parent: spokeApp
  name: 'peer-spoke-app-to-hub'
  dependsOn: [
    spokeAppSubnet
  ]
  properties: {
    remoteVirtualNetwork: {
      id: hub.id
    }
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: false
    useRemoteGateways: false
  }
}

resource peerHubToData 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2026-03-01' = {
  parent: hub
  name: 'peer-hub-to-spoke-data'
  dependsOn: [
    peerHubToApp
  ]
  properties: {
    remoteVirtualNetwork: {
      id: spokeData.id
    }
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: false
  }
}

resource peerDataToHub 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2026-03-01' = {
  parent: spokeData
  name: 'peer-spoke-data-to-hub'
  dependsOn: [
    spokeDataSubnet
  ]
  properties: {
    remoteVirtualNetwork: {
      id: hub.id
    }
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: false
    useRemoteGateways: false
  }
}

output firewallPrivateIp string = firewall.properties.ipConfigurations[0].properties.privateIPAddress
```

```bash
az group create --name rg-hubspoke-demo --location eastus2

az deployment group what-if \
  --resource-group rg-hubspoke-demo \
  --template-file main.bicep

az deployment group create \
  --resource-group rg-hubspoke-demo \
  --template-file main.bicep
```

The firewall often takes 15 to 30 minutes. The template is non-zonal so it
deploys in regions without zones. Where the region has zones, add the same
`zones` array to `pip-afw-hub` and `afw-hub`:

```bicep
zones: [
  '1'
  '2'
  '3'
]
```

A zonal public IP paired with a non-zonal firewall fails deployment.

## Prove the data plane shape

```bash
az network vnet peering list \
  --resource-group rg-hubspoke-demo \
  --vnet-name vnet-hub \
  --query "[].{name:name, state:peeringState}" \
  -o table

az network firewall show \
  --resource-group rg-hubspoke-demo \
  --name afw-hub \
  --query "ipConfigurations[0].privateIPAddress" \
  -o tsv

az network firewall policy rule-collection-group list \
  --resource-group rg-hubspoke-demo \
  --policy-name afwp-hub \
  --query "[].name" \
  -o tsv
```

Peerings should read `Connected`. The private IP should fall inside
`10.0.1.0/26` and match the route next hop. The rule groups should be
`rcg-network` and `rcg-application`. A VM test is optional: one NIC in
`snet-app`, one in `snet-data`, no public IPs of their own. TCP 443 between
them should succeed. HTTPS from the data spoke to `www.microsoft.com` should
time out.

```bash
az group delete --name rg-hubspoke-demo --yes --no-wait
```

## Wrap-up / next steps

Keep workloads out of the hub. Spokes stay private, the firewall is the only
default route, and the policy stays deny-by-default. Azure Virtual Network
Manager can stamp the same route table later if the spoke count grows. It does
not replace the address plan or the rule-order rule above.

Ship firewall logs to Log Analytics before you flip threat intelligence to
Deny. Next on the backlog: what broke moving a workload from App Service to
Azure Container Apps.
