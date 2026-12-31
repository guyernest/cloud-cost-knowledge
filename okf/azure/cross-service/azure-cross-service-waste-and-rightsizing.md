---
type: "CrossServicePattern"
title: "Azure: Remove Waste and Rightsize Before Committing"
description: "Helps cut an Azure bill by removing unused resources and rightsizing machines before buying any commitment discount."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "cross-service", "prices-as-of-2026-12-31"]
sources:
  - {title: "Decide between a savings plan and a reservation", resource: "https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation"}
  - {title: "States and billing status of Azure Virtual Machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing"}
  - {title: "az vm (Azure CLI reference)", resource: "https://learn.microsoft.com/en-us/cli/azure/vm"}
  - {title: "Azure Linux Virtual Machines pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/"}
  - {title: "FinOps best practices for compute", resource: "https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/compute"}
  - {title: "FinOps best practices for storage", resource: "https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/storage"}
  - {title: "FinOps best practices for networking", resource: "https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/networking"}
  - {title: "Create a snapshot of an Azure managed disk", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/snapshot-copy-managed-disk"}
  - {title: "Cost recommendations in Azure Advisor", resource: "https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-cost-recommendations"}
  - {title: "Resize or shut down underutilized machines with Azure Advisor", resource: "https://learn.microsoft.com/en-us/azure/advisor/advisor-cost-recommendations"}
  - {title: "Auto-shutdown a VM", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/auto-shutdown-vm"}
tree_path: "cross-service/waste-and-rightsizing"
aliases: ["Azure waste removal", "Azure rightsizing"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure waste removal, Azure rightsizing

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## The order of work

1. Remove unused and oversized resources.
2. Rightsize what is left.
3. Then buy commitments that fit what is left.

Microsoft gives the reason for this order: discounts lower rates, not waste.

## Stopped is not the same as Deallocated

- A VM in the Stopped state is still allocated on a host, and you are billed for it.
- A VM that you shut down from inside the guest operating system is Stopped, not Deallocated.
- A Deallocated VM is not billed for compute.
- Other resources, such as disks and networking, continue to be charged.
- The command `az vm stop` leaves the VM billed.
- To stop the compute charge, run `az vm deallocate`, or delete the VM.
- Check the status: Stopped means you are still billed, and Stopped (Deallocated) means you are not.

## Common waste to look for

- Disks that are not attached to any VM still cost money, by their type and size.
- A snapshot is billed separately from its disk, on the size of the data in it.
- Static public IP addresses cost money whether or not they are associated with a resource.
- Standard load balancers cost money even when they are idle.
- A virtual network gateway with no connections still has hourly charges.
- Resources left over from a proof of concept are worth a search of their own.

## Rightsize

- Azure Advisor recommends shutting down or resizing virtual machines and scale sets with low use.
- For resizing, it looks at CPU, memory and outbound network use.
- Check disk throughput and your peak hours yourself before you choose a smaller size.
- Its savings figures use retail rates and take no account of your discounts, reservations or savings plans, so they can be too high.
- If you hold reservations, following a recommendation to move to another VM series can even raise your cost.
- For AKS, Advisor suggests the Vertical Pod Autoscaler recommendation mode to rightsize requests and limits.

## Schedule test machines

The example assumes a test machine that runs 50 of the 168 hours of a week.

It then has about 70% fewer compute hours than a machine that runs all week.

- Auto-shutdown shuts a VM down at a time that you set.
- The time zone of the schedule is UTC unless you change it.
- Plan how each machine starts again.
- After the first scheduled shutdown, check that the status says Stopped (Deallocated).

## Then commit

Buy commitment discounts only after the steps above, and size them to what is left.

## Sources

- [Decide between a savings plan and a reservation](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation)
- [States and billing status of Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
- [az vm (Azure CLI reference)](https://learn.microsoft.com/en-us/cli/azure/vm)
- [Azure Linux Virtual Machines pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/)
- [FinOps best practices for compute](https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/compute)
- [FinOps best practices for storage](https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/storage)
- [FinOps best practices for networking](https://learn.microsoft.com/en-us/cloud-computing/finops/best-practices/networking)
- [Create a snapshot of an Azure managed disk](https://learn.microsoft.com/en-us/azure/virtual-machines/snapshot-copy-managed-disk)
- [Cost recommendations in Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-cost-recommendations)
- [Resize or shut down underutilized machines with Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-cost-recommendations)
- [Auto-shutdown a VM](https://learn.microsoft.com/en-us/azure/virtual-machines/auto-shutdown-vm)

## See also

- [Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot](azure-cross-service-commitment-discounts.md) (Azure Reservations)
- [Right-Sizing: Cross-Service Compute Optimization, the AWS version of this pattern](../../aws/cross-service/aws-cross-service-right-sizing.md) (Right-sizing)
- [Instance Scheduling: Stop Paying for Idle Non-Production Resources, AWS](../../aws/cross-service/aws-cross-service-instance-scheduling.md) (Instance scheduling)
