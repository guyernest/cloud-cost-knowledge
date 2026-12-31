---
type: "ServiceGuide"
title: "Azure Virtual Machines: Sizes, States and Schedules"
description: "Helps cut an Azure Virtual Machines bill through size and processor choice, deallocation and schedules for test systems."
status: "verified"
verified:
  - {by: "agent:claude", at: 2026-12-31}
tags: ["azure", "virtual-machines", "prices-as-of-2026-12-31"]
sources:
  - {title: "Plan to manage costs for virtual machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/cost-optimization-plan-to-manage-costs"}
  - {title: "Azure Linux Virtual Machines pricing", resource: "https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/"}
  - {title: "States and billing status of Azure Virtual Machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing"}
  - {title: "Hibernation for Azure virtual machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/hibernate-resume"}
  - {title: "az vm (Azure CLI reference)", resource: "https://learn.microsoft.com/en-us/cli/azure/vm"}
  - {title: "Azure VM sizes naming conventions", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/vm-naming-conventions"}
  - {title: "Virtual machine sizes overview", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/overview"}
  - {title: "B-series CPU credit model", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/b-series-cpu-credit-model/b-series-cpu-credit-model"}
  - {title: "Dsv5 size series", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series"}
  - {title: "Dasv5 size series", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dasv5-series"}
  - {title: "Dpsv6 size series", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dpsv6-series"}
  - {title: "Azure Reserved Virtual Machine Instances pricing", resource: "https://azure.microsoft.com/en-us/pricing/offers/reservations/vm-instances"}
  - {title: "Azure Retail Prices API", resource: "https://prices.azure.com/api/retail/prices"}
  - {title: "Auto-shutdown a VM", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/auto-shutdown-vm"}
  - {title: "Delete a VM and attached resources", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/delete"}
  - {title: "About Azure Spot Virtual Machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms"}
tree_path: "virtual-machines/sizes-and-states"
aliases: ["Azure Virtual Machines", "Azure VM sizes", "Azure VM power states"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-31"
---
**Also known as:** Azure Virtual Machines, Azure VM sizes, Azure VM power states

*Prices as of 2026-12-31; check the Azure pricing page.*

*Verified on 2026-12-31 by an AI agent (Claude) against the sources listed below.*

## What a machine's bill is made of

- Compute is charged by the hour for each VM, and the price depends on size, region and operating system.
- Azure bills the full minutes that a VM runs.
- Disks, network traffic and other services have their own meters, each on its own line of the bill.

## Which power states are billed

| Power state | Description | Billing |
|---|---|---|
| Creating | Virtual machine is allocating resources. | Not billed |
| Starting | Virtual machine is powering up. | Billed |
| Running | Virtual machine is fully up. | Billed |
| Stopping | Between running and stopped. | Billed |
| Stopped | Allocated on a host but not running. | Billed |
| Deallocating | Between running and deallocated. | Not billed |
| Deallocated | The hardware has been released. | Not billed |

- Not billed means no charge for the machine itself, while disks and networking continue to be charged.
- Shutting down from inside the guest operating system leaves the VM Stopped, so it is still billed.
- To stop the compute charge, deallocate the VM, for example with `az vm deallocate`.
- A hibernated VM is deallocated: you pay no compute, but you still pay for its disks and network resources.
- Hibernating from inside the guest operating system does not work this way, and the VM stays billed.

## Size names

- A size name gives the family, the number of vCPUs, lower-case feature letters and the version.
- The letter `a` means an AMD processor and `p` an ARM processor, and without either letter the processor is from Intel.
- The letter `d` means a local temporary disk, and `s` means that Premium SSD can be used.
- D sizes are general purpose, F sizes are compute optimized and E sizes are memory optimized.
- B sizes collect CPU credits while they work below their baseline, and are slowed to the baseline when the credits are used up.

## The same shape on three processors

East US, US dollars, Linux, pay-as-you-go price per hour, each size with 2 vCPUs and 8 GiB of memory.

| Size | Processor | Price per hour |
|---|---|---|
| Standard_D2s_v5 | Intel | $0.096 |
| Standard_D2as_v5 | AMD | $0.086 |
| Standard_D2ps_v6 | ARM | $0.0702 |

In East US, the same Standard_D2s_v5 with Windows costs $0.188 per hour in US dollars, license included.

Their processors differ, so compare performance on your own workload before you move. Software must run on ARM before you choose an ARM size.

## A test machine that runs only when needed

The example assumes a Standard_D2s_v5 with Linux in East US, priced in US dollars, that either runs all 168 hours of a week, or runs 50 of them and is deallocated for the rest.

| Schedule | Compute for one week |
|---|---|
| All 168 hours | $16.13 |
| Only 50 hours | $4.80 |

The disks cost the same in both rows.

## Schedules

- Auto-shutdown shuts a VM down at a time that you set, in UTC unless you change the time zone.
- Arrange how the VM starts again.
- After the first scheduled shutdown, check that the status says Stopped (Deallocated).

## What stays when a machine is gone

- A deallocated VM keeps its disks, and they are billed.
- Deleting a VM may delete only the machine and leave its disks and network resources.
- Disks that stay behind continue to be charged.

## When not to do it

- Spot VMs can be taken back at any time, so do not use them for work that must not stop.
- Do not move to a B size if the machine is busy most of the day.

## Cost Coach

Cost Coach reads your Azure costs by service, resource group and region, and does not look inside your machines.

## Sources

- [Plan to manage costs for virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/cost-optimization-plan-to-manage-costs)
- [Azure Linux Virtual Machines pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/)
- [States and billing status of Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
- [Hibernation for Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/hibernate-resume)
- [az vm (Azure CLI reference)](https://learn.microsoft.com/en-us/cli/azure/vm)
- [Azure VM sizes naming conventions](https://learn.microsoft.com/en-us/azure/virtual-machines/vm-naming-conventions)
- [Virtual machine sizes overview](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/overview)
- [B-series CPU credit model](https://learn.microsoft.com/en-us/azure/virtual-machines/b-series-cpu-credit-model/b-series-cpu-credit-model)
- [Dsv5 size series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series)
- [Dasv5 size series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dasv5-series)
- [Dpsv6 size series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dpsv6-series)
- [Azure Reserved Virtual Machine Instances pricing](https://azure.microsoft.com/en-us/pricing/offers/reservations/vm-instances)
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)
- [Auto-shutdown a VM](https://learn.microsoft.com/en-us/azure/virtual-machines/auto-shutdown-vm)
- [Delete a VM and attached resources](https://learn.microsoft.com/en-us/azure/virtual-machines/delete)
- [About Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)

## See also

- [Azure: Remove Waste and Rightsize Before Committing](../cross-service/azure-cross-service-waste-and-rightsizing.md) (Azure waste removal)
- [Azure: Choose Between Reservations, Savings Plans, Hybrid Benefit and Spot](../cross-service/azure-cross-service-commitment-discounts.md) (Azure Reservations)
