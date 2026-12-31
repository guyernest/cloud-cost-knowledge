---
type: "CrossServicePattern"
title: "Azure: Remove Waste and Rightsize Before Committing"
description: "Helps cut an Azure bill by removing waste and rightsizing VMs and AKS node pools before buying any commitment discount."
status: "unverified"
tags: ["azure", "cross-service", "prices-as-of-2026-12-28"]
verified:
  - {by: agent:okf-agent, at: 2026-12-29}
sources:
  - {title: "Issue #3", resource: "https://github.com/guyernest/cloud-cost-knowledge/issues/3"}
  - {title: "States and billing status of Azure Virtual Machines", resource: "https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing"}
  - {title: "az vm stop (Azure CLI reference)", resource: "https://learn.microsoft.com/en-us/cli/azure/vm#az-vm-stop"}
tree_path: "cross-service/waste-and-rightsizing"
aliases: ["Azure waste removal", "Azure rightsizing"]
usage_types: []
related_patterns: []
prices_as_of: "2026-12-28"
---
**Also known as:** Azure waste removal, Azure rightsizing

*Prices as of 2026-12-28; check the Azure pricing page.*

*Unverified: only the VM billing states and the `az vm stop` behaviour have a Microsoft source. The rest is general FinOps practice and has not been checked against Microsoft documentation.*

To cut an Azure bill before buying any commitment discount (reservations or savings plans), work in this order:

1. **Remove waste.**
2. **Rightsize** what is left, so you have a clean baseline.
3. **Then buy commitments** sized to that baseline.

If you commit first, you lock in paying for capacity you do not need.

## Step 1: Remove waste

### Stopped is not the same as Deallocated

- A VM that is **Stopped** but not **Deallocated** is still billed for compute. This happens, for example, when you shut it down from inside the guest OS.
- A **Deallocated** VM is not billed for compute. Its disks and networking are still billed.
- The CLI command `az vm stop` does **not** deallocate the VM. The VM stays Stopped and is still billed for compute.
- To stop paying for compute, deallocate the VM (for example with `az vm deallocate`), or delete it.

Sources: [States and billing status of Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing), [az vm stop](https://learn.microsoft.com/en-us/cli/azure/vm#az-vm-stop).

### Common waste to look for

- Managed disks that are not attached to any VM.
- Old snapshots that nobody needs any more.
- Public IP addresses that are not in use.
- Load balancers that carry no traffic.
- Leftover proof-of-concept resources.

## Step 2: Rightsize to a clean baseline

- Use Azure Advisor to find VMs and AKS node pools that are not used much.
- Before you pick a smaller size, check the workload's peak CPU, memory and IOPS, not just its average. The smaller size must handle the peaks.

## Schedule non-production resources

- Running non-production VMs about 50 hours a week instead of all 168 cuts their compute hours by about 70%.
- Automate this with VM auto-shutdown or Azure Automation runbooks. Make sure the schedule deallocates the VMs. A VM that is only stopped is still billed for compute.

## Step 3: Then commit

Buy commitment discounts only after the steps above, and size them to the cleaned-up, rightsized baseline.

## See also

- [Right-Sizing: Cross-Service Compute Optimization, the AWS version of this pattern](../../aws/cross-service/aws-cross-service-right-sizing.md) (Right-sizing)
- [Instance Scheduling: Stop Paying for Idle Non-Production Resources, AWS](../../aws/cross-service/aws-cross-service-instance-scheduling.md) (Instance scheduling)
