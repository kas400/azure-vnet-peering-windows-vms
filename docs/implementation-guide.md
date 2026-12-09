# Implementation Guide

## Before starting

Confirm the actual subscription, regions, resource names, address plan, available VM size, and evidence location before creating resources.

Review current Azure pricing and charges for compute, disks, public IPs, and optional administration services. Do not assume a free trial or subscription makes resources free.

## Phase 1 — Resource Groups

Create one or two Resource Groups based on the actual design.

Record:

- Subscription: `<CONFIRM>`
- Resource Group A: `<CONFIRM>`
- Resource Group B: `<CONFIRM>`

Capture a redacted Resource Groups overview only after resources exist.

## Phase 2 — VNet A

Create VNet A in `<REGION-A>`:

- Name: `<CONFIRM>`
- Address space: `<CONFIRM-NON-OVERLAPPING-CIDR>`
- Subnet: `<CONFIRM-NAME>` / `<CONFIRM-CIDR>`

Capture the VNet overview and address configuration.

## Phase 3 — VNet B

Create VNet B in `<REGION-B>`:

- Name: `<CONFIRM>`
- Address space: `<CONFIRM-NON-OVERLAPPING-CIDR>`
- Subnet: `<CONFIRM-NAME>` / `<CONFIRM-CIDR>`

Capture the VNet overview and address configuration.

## Phase 4 — Windows VMs

Deploy VM A into VNet A and VM B into VNet B.

For each VM record:

- VM name
- Exact Portal image and Windows Server version
- VM size
- Resource Group
- Region
- NIC private IP
- Attached VNet/subnet
- NSG association
- Public IP status, if any

Use Azure Bastion, VPN, or another private administration path where practical. If temporary public RDP is used, restrict it to the owner's current IP and remove it after testing.

## Phase 5 — Baseline

Before peering, confirm:

- The NIC private IP matches the Azure portal value.
- Each VM is attached to the intended VNet/subnet.
- NSG and Windows Firewall settings allow the planned test.
- No custom route or network appliance changes the expected path.

A baseline test is optional; record the source, destination, protocol/port, and result rather than assuming a result.

## Phase 6 — Reciprocal peering

Create the A-to-B peering from VNet A and verify or create the reverse peering from VNet B. Record peering names and both `Connected` statuses.

Do not enable gateway transit or forwarding settings unless the actual architecture requires them.

## Phase 7 — NSG review

Review the effective rules for each NIC/subnet. Permit only the traffic required for the confirmed test. For RDP, use TCP 3389 with a restricted source. Remove temporary rules after validation.

## Phase 8 — Validation

On both VMs run:

```powershell
ipconfig
```

From the authorized source VM test the destination port:

```powershell
Test-NetConnection -ComputerName <DESTINATION-PRIVATE-IP> -Port 3389
```

If RDP is performed over a private route, use the destination private IP and record the source VM, destination VM, date, and result.

## Phase 9 — Evidence

Save only genuine, readable, and redacted screenshots. Never record passwords or secret values.
