# Screenshot Evidence Index

Place genuine, readable, and redacted portal screenshots in this folder. Do not add screenshots that contain secrets or sensitive identifiers.

Suggested filenames:

| Filename | Required evidence |
|---|---|
| `01-resource-groups.png` | Confirmed lab Resource Groups |
| `02-vnet-a-overview.png` | VNet A, region, resource group, address space |
| `03-vnet-b-overview.png` | VNet B, region, resource group, address space |
| `04-vm-a-networking.png` | VM A VNet, subnet, NIC private IP |
| `05-vm-b-networking.png` | VM B VNet, subnet, NIC private IP |
| `06-peering-a-to-b.png` | A-to-B peering and status |
| `07-peering-b-to-a.png` | B-to-A peering and status |
| `08-nsg-rules.png` | Relevant inbound/outbound rules |
| `09-connectivity-test.png` | Exact TCP test result |
| `10-rdp-validation.png` | Redacted RDP result, if performed |

For each image, redact:

- Subscription and tenant IDs
- Public IP addresses, unless intentionally documented and approved
- Usernames and email addresses
- Hostnames or resource identifiers that should remain private
- Passwords, keys, tokens, and connection strings

Update `../docs/validation-results.md` with the evidence filename, date, and result. If evidence is unavailable, omit the screenshot and mark the test `NOT TESTED` rather than fabricating one.
