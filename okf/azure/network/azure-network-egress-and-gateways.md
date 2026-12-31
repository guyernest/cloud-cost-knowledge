---
type: "ServiceGuide"
title: "Azure Network Costs: Egress, NAT Gateway and Addresses"
description: "Helps find which data transfer is billed, what a NAT gateway charges for and what addresses and private endpoints cost."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "network", "prices-as-of-2026-12-31"]
sources:
  - {title: "Bandwidth pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/bandwidth/"}
  - {title: "What are availability zones?", resource: "https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview"}
  - {title: "Virtual Network pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/virtual-network/"}
  - {title: "Azure NAT Gateway pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/azure-nat-gateway/"}
  - {title: "What is Azure NAT Gateway?", resource: "https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview"}
  - {title: "Design virtual networks with NAT Gateway", resource: "https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-design"}
  - {title: "FinOps best practices for networking", resource: "https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/networking"}
  - {title: "Public IP addresses in Azure", resource: "https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses"}
  - {title: "IP address pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/ip-addresses/"}
  - {title: "Azure Private Link pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/private-link/"}
  - {title: "Virtual network service endpoints", resource: "https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
tree_path: "network/egress-and-gateways"
aliases: ["Azure data transfer", "Azure NAT Gateway", "Azure egress"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure data transfer, Azure NAT Gateway, Azure egress

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## Which direction is billed

| Traffic | Charge |
|---|---|
| Data coming in to Azure | Free |
| Within the same availability zone | Free |
| Between availability zones of one region | Free |
| Out to another Azure region | Billed on the outbound side |
| Out to the internet | Billed after the first 100 GB a month |

- Virtual network peering is different, because inbound and outbound traffic is charged at both ends, also within one region.

## Data transfer prices

From East US, in US dollars, over Microsoft's global network.

| Destination | Price |
|---|---|
| Internet, first 100 GB a month | Free |
| Internet, next 10 TB a month | $0.087 per GB |
| Another region in North America | $0.02 per GB |
| A region on another continent | $0.05 per GB |

For a network in East US, global virtual network peering costs $0.035 per GB of data in and $0.035 per GB of data out, in US dollars. The network in the other region pays the rates of its own zone.

## NAT gateway

A NAT gateway charges for the hours that it exists and for the data that it processes. Microsoft's price list files both prices under the region Global, not under East US, and gives them in US dollars.

| Meter, region Global | Price |
|---|---|
| Gateway | $0.045 per hour |
| Data processed | $0.045 per GB |

- Billing starts when the resource is created, and a partial hour is billed as a full hour.
- Data processed includes outbound data and return data.
- Data transfer charges apply on top of the data processing charge.
- A gateway without subnets or public addresses is still charged.

## Public addresses and private endpoints

- A static Standard public IPv4 address costs $0.005 per hour in East US, in US dollars.
- Static public IP addresses cost money whether or not they are associated with a resource.
- Public IPv6 addresses have no charge.
- A private endpoint costs $0.01 per hour, and data through it costs $0.01 per GB in the first step, both in US dollars under the region Global.
- Data transfer charges apply to the data in addition to the private endpoint prices.
- A classic service endpoint has no extra charge.
- A standard service endpoint is charged per virtual network and hour, at $0.10 in US dollars under the region Global.

## A month of outbound traffic

The example assumes one NAT gateway with one static public address in East US, 730 hours and 1,000 GB sent to the internet. It is priced in US dollars and ignores return data, which the gateway also processes.

| Part | Price for the month |
|---|---|
| Gateway hours | $32.85 |
| Data processed, 1,000 GB | $45.00 |
| Internet data transfer, 900 GB after the free 100 GB | $78.30 |
| Public address | $3.65 |

The total is $159.80 in East US, in US dollars.

## What to change

1. Delete NAT gateways that are not associated with any subnet.
2. Delete public addresses that nothing uses.
3. Check whether traffic to Azure services goes through the NAT gateway.
4. A private endpoint or a service endpoint connects to such a service directly over the Azure backbone.
5. Keep services that exchange much data in the same region.

## When not to do it

- Do not move a system that needs a second region into one region to save transfer charges.
- A private endpoint is not free, so compare its hours and data with the gateway's data charge.

## Cost Coach

Cost Coach reads your Azure costs by service, resource group and region, and does not see individual data flows.

## Sources

- [Bandwidth pricing](https://azure.microsoft.com/en-us/pricing/details/bandwidth/)
- [What are availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Virtual Network pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-network/)
- [Azure NAT Gateway pricing](https://azure.microsoft.com/en-us/pricing/details/azure-nat-gateway/)
- [What is Azure NAT Gateway?](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
- [Design virtual networks with NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-design)
- [FinOps best practices for networking](https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/networking)
- [Public IP addresses in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)
- [IP address pricing](https://azure.microsoft.com/en-us/pricing/details/ip-addresses/)
- [Azure Private Link pricing](https://azure.microsoft.com/en-us/pricing/details/private-link/)
- [Virtual network service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)

## See also

- [Azure: Remove Waste and Rightsize Before Committing](../cross-service/azure-cross-service-waste-and-rightsizing.md) (Azure waste removal)
