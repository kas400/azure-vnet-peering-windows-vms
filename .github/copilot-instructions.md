# Copilot instructions

## Project purpose

This is an Azure documentation template for an Azure VNet Peering lab. It is not evidence that Azure resources currently exist. Preserve placeholder values until the owner confirms deployment details and provides redacted screenshots.

## Accuracy rules

- Never invent subscription IDs, tenant IDs, region names, resource names, CIDRs, private/public IPs, usernames, credentials, dates, or test results.
- Distinguish planned, configured, tested successfully, failed, and not tested.
- If documenting a previous lab, treat owner statements as reported history until supported by evidence.
- Keep private RFC1918 addresses redacted if the owner does not want them public.

## Documentation structure

Maintain these core files:

- `README.md` for the public project summary and status.
- `Architecture.drawio` for the deployment diagram.
- `docs/implementation-guide.md` for the Azure Portal workflow.
- `docs/validation-results.md` for the evidence-backed test matrix.
- `docs/troubleshooting.md` for network diagnostics.
- `docs/cleanup.md` for resource deletion and cost review.
- `screenshots/README.md` for evidence naming and redaction requirements.

## Azure conventions

- Use the Azure Portal unless CLI, PowerShell, Terraform, or another method is explicitly requested.
- VNets must have non-overlapping address spaces for ordinary peering.
- Document reciprocal peering objects and both `Connected` statuses separately.
- VNet Peering does not bypass NSGs or Windows Firewall.
- A failed ping is not proof that peering is broken; ICMP behavior and the target TCP service must be considered.
- Use `Test-NetConnection -ComputerName <PRIVATE-IP> -Port <PORT>` for specific TCP validation.

## Security conventions

- Prefer least-privilege NSG rules and private administration through Bastion, VPN, or an existing trusted network.
- Never recommend unrestricted RDP to `0.0.0.0/0` or `Any`.
- Remove temporary RDP rules after testing.
- Do not commit secrets or unredacted portal screenshots.

## Editing expectations

- Use confirmed values across the README, architecture, validation matrix, and screenshots.
- Do not add optional services to the implemented architecture unless actually deployed.
- Do not create fabricated screenshots or claims of Azure portal access.
- Before publishing, verify links, image paths, secret redaction, and cleanup guidance.
