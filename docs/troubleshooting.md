# Troubleshooting

## Peering is not Connected

Check:

1. Both reciprocal peering objects exist.
2. The peering operation completed successfully.
3. The address spaces do not overlap.
4. The account has permissions on both VNets.
5. Portal-relevant peering settings match the intended cross-region or same-region design.

## Connected but connectivity fails

Work from the source outward:

1. Confirm source and destination private IP addresses.
2. Confirm both VMs are running.
3. Verify the NIC, VNet, and subnet assignments.
4. Review NSG inbound and outbound rules and effective security rules.
5. Review Windows Defender Firewall rules.
6. Confirm the destination service is running and listening.
7. Test the exact TCP port with `Test-NetConnection`.
8. Review effective routes and any custom route table/NVA/firewall.

## Ping fails

ICMP must be explicitly allowed in both the NSG and Windows Firewall. A ping failure is not sufficient evidence that peering is broken. Test the actual management or application TCP port instead.

## RDP fails

Check:

- Remote Desktop is enabled on the destination.
- TCP 3389 is listening.
- The destination Windows Firewall permits the source.
- The NSG permits the source, destination, and port.
- The client has a valid private route; public internet alone cannot reach a private IP.
- Credentials are correct.

Do not widen RDP to `0.0.0.0/0` to troubleshoot unless required by an authorized, temporary, and immediately controlled lab scenario.

## Private connectivity works one direction only

Check the reverse peering, NSGs, Windows Firewall, effective routes, and listening service. Peering relationships and security controls must permit both directions for bidirectional testing.

## Useful commands

```powershell
ipconfig
Test-NetConnection -ComputerName <PRIVATE-IP> -Port <PORT>
Get-NetTCPConnection -LocalPort <PORT> -State Listen
Get-NetFirewallRule -DisplayName '*Remote Desktop*'
```
