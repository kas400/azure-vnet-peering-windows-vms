# Azure VNet Peering with Two Windows Server VMs

[![Azure](https://img.shields.io/badge/Azure-Virtual%20Network-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/services/virtual-network/)
[![Windows Server](https://img.shields.io/badge/Windows%20Server-Virtual%20Machine-0078D4)](https://learn.microsoft.com/azure/virtual-machines/windows/)
[![Status](https://img.shields.io/badge/status-template-orange)](./docs/validation-results.md)

## Project Overview

This Azure lab demonstrates private network connectivity between two Windows Server virtual machines deployed in separate Azure Virtual Networks (VNets). Azure VNet Peering establishes the private routing relationship, while Network Security Groups (NSGs) and Windows Defender Firewall continue to control permitted traffic.

> **Project status:** Template / evidence pending. Resource names, regions, address ranges, test results, and screenshots must be confirmed before publication. The project is not represented as deployed or tested unless its validation evidence is completed.

## Business Problem

By default, workloads in separate VNets do not communicate through private IP connectivity. An organization may need isolated network segments to communicate without exposing traffic to the public internet or deploying a VPN gateway for a simple same-region or supported cross-region topology.

This project demonstrates an Azure Administrator's ability to plan CIDR ranges, deploy Windows Server VMs, configure reciprocal VNet peering, validate private TCP connectivity, apply least-privilege network controls, troubleshoot failures, and document supporting evidence.

## Architecture

[View the Azure VNet Peering architecture diagram](Architecture.drawio)

The editable source is [`Architecture.drawio`](Architecture.drawio). Replace every `<PLACEHOLDER>` with confirmed deployment values.

```text
VNet A                              VNet Peering                              VNet B
<CIDR-A>                            <CONNECTED STATUS>                         <CIDR-B>
Subnet A ── VM A                    Reciprocal peering                        Subnet B ── VM B
<PRIVATE-IP-A>                                                               <PRIVATE-IP-B>
```

## Azure Resources

| Component | Confirmed value |
|---|---|
| Subscription | `<CONFIRM; do not publish identifiers>` |
| Resource Group A | `<CONFIRM>` |
| Resource Group B | `<CONFIRM>` |
| VNet A | `<NAME>` / `<CIDR>` / `<REGION>` |
| Subnet A | `<NAME>` / `<CIDR>` |
| VNet B | `<NAME>` / `<CIDR>` / `<REGION>` |
| Subnet B | `<NAME>` / `<CIDR>` |
| VM A | `<NAME>` / `<PRIVATE-IP>` |
| VM B | `<NAME>` / `<PRIVATE-IP>` |
| Peering A-to-B | `<NAME>` / `<STATUS>` |
| Peering B-to-A | `<NAME>` / `<STATUS>` |
| Windows Server image | `<EXACT PORTAL IMAGE>` |
| VM size | `<CONFIRM>` |

## Implementation Summary

1. Create the lab Resource Groups.
2. Create VNet A and VNet B with non-overlapping address spaces.
3. Create a subnet in each VNet.
4. Deploy one Windows Server VM in each VNet and record the NIC private IP.
5. Create the A-to-B and B-to-A peering relationships.
6. Review NSG and Windows Defender Firewall rules.
7. Test a specific TCP port from an authorized source VM.
8. If RDP is tested, confirm the secure private or public access path accurately.
9. Capture redacted evidence and complete cleanup.

Detailed Portal steps are provided in [`docs/implementation-guide.md`](docs/implementation-guide.md).

## Network and Security Design

- VNet address spaces must not overlap for ordinary VNet Peering.
- Peering is configured as reciprocal relationships; both objects should show `Connected`.
- Peering provides private routing and does not automatically allow traffic through NSGs or guest firewalls.
- Remote administration should use Azure Bastion, VPN/private routing, or another controlled path where practical.
- Inbound RDP (TCP 3389) must not be exposed to `0.0.0.0/0` or `Any`.
- Temporary test rules and public IP exposure should be removed after testing.
- Credentials, public IPs, subscription and tenant IDs, usernames, keys, and tokens must not be committed to GitHub.

## Validation

Use the evidence-backed matrix in [`docs/validation-results.md`](docs/validation-results.md). Record only `PASS`, `FAIL`, `NOT TESTED`, or `NOT APPLICABLE` after inspecting confirmed evidence.

Example TCP port test:

```powershell
Test-NetConnection -ComputerName <DESTINATION-PRIVATE-IP> -Port 3389
```

A successful RDP or TCP test validates the tested path and does not prove that every protocol or port is permitted.

## Evidence

Genuine screenshots should be placed in [`screenshots/`](screenshots/) and indexed in [`screenshots/README.md`](screenshots/README.md). Suggested evidence includes:

- Resource Groups and VNet address plans
- VM networking pages with private IPs
- Both peering objects showing `Connected`
- Redacted NSG rules
- `Test-NetConnection` output
- Successful RDP evidence, if actually performed

Do not fabricate screenshots or publication results. Public screenshots must hide sensitive portal details and credentials.

## Troubleshooting

Common checks are documented in [`docs/troubleshooting.md`](docs/troubleshooting.md):

- Confirm reciprocal peering and peering status.
- Verify non-overlapping address spaces.
- Check VM state and NIC/subnet assignments.
- Review effective routes and effective security rules.
- Check NSG, Windows Firewall, destination service, and listener status.
- Test the exact application or management TCP port.

A failed ping does not by itself prove that VNet Peering is broken because ICMP may be blocked.

## Cost and Cleanup

VM compute, disks, public IP addresses, Bastion, VPN, monitoring, and any optional services may incur charges. Confirm current Azure pricing and review Cost Management before deployment and after cleanup.

Stop/deallocate retained VMs or delete verified lab resources when the project is finished. Deleting a Resource Group permanently removes every resource inside it. Follow [`docs/cleanup.md`](docs/cleanup.md).

## Limitations

- Azure or VM resources may not exist until the placeholder evidence is replaced with actual deployment results.
- This lab proves private connectivity only for the tested path and configuration.
- VNet Peering does not provide transitive routing or guarantee connectivity across every protocol.
- Bastion, VPN Gateway, Azure Firewall, DNS, Network Watcher, monitoring, Infrastructure-as-Code, and cross-region peering are not claimed unless separately implemented.

## Skills Demonstrated

- Azure Resource Group and network organization
- IPv4 and CIDR address planning
- Windows Server VM deployment
- VNet and subnet configuration
- Bidirectional VNet Peering
- NSG and Windows Firewall troubleshooting
- Private connectivity validation with PowerShell
- Least-privilege network security
- Evidence-based Azure project documentation

## Repository Documentation

- [`docs/implementation-guide.md`](docs/implementation-guide.md) — Azure Portal implementation steps
- [`docs/validation-results.md`](docs/validation-results.md) — validation matrix and evidence
- [`docs/troubleshooting.md`](docs/troubleshooting.md) — network troubleshooting
- [`docs/cleanup.md`](docs/cleanup.md) — cost and resource cleanup
- [`screenshots/README.md`](screenshots/README.md) — screenshot capture and redaction guide

