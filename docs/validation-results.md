# Validation Results

## Status legend

- `PASS` — Evidence exists and the result matches the expected condition.
- `FAIL` — Evidence exists and the condition was not met.
- `NOT TESTED` — No valid test has been performed or recorded.
- `NOT APPLICABLE` — The check does not apply to the confirmed deployment.

## Validation matrix

| ID | Validation | Expected result | Actual result | Date/evidence |
|---|---|---|---|---|
| T01 | VNet A exists | Present | `<PENDING>` | `<PENDING>` |
| T02 | VNet B exists | Present | `<PENDING>` | `<PENDING>` |
| T03 | Address spaces do not overlap | No overlap | `<PENDING>` | `<PENDING>` |
| T04 | VM A uses VNet A/subnet A | Correct attachment | `<PENDING>` | `<PENDING>` |
| T05 | VM B uses VNet B/subnet B | Correct attachment | `<PENDING>` | `<PENDING>` |
| T06 | A-to-B peering is Connected | Connected | `<PENDING>` | `<PENDING>` |
| T07 | B-to-A peering is Connected | Connected | `<PENDING>` | `<PENDING>` |
| T08 | NSG rules are restricted | Only required traffic | `<PENDING>` | `<PENDING>` |
| T09 | NIC private IPs match Azure | Match Portal | `<PENDING>` | `<PENDING>` |
| T10 | Required TCP port responds | Confirmed allowed port | `<PENDING>` | `<PENDING>` |
| T11 | RDP test succeeds, if performed | Private or accurately documented path | `<PENDING>` | `<PENDING>` |
| T12 | Cleanup/cost review completes | Completed | `<PENDING>` | `<PENDING>` |

## Resource details

| Item | Confirmed value |
|---|---|
| VNet A | `<PENDING>` |
| VNet A address space | `<PENDING>` |
| Subnet A | `<PENDING>` |
| VNet B | `<PENDING>` |
| VNet B address space | `<PENDING>` |
| Subnet B | `<PENDING>` |
| VM A private IP | `<PENDING / redact publicly>` |
| VM B private IP | `<PENDING / redact publicly>` |
| Peering status | `<PENDING>` |
| Tested protocol/port | `<PENDING>` |
| Test date | `<PENDING>` |

## Evidence references

Record evidence filename, what it proves, and whether secrets were removed:

| File | Purpose | Redacted | Result |
|---|---|---|---|
| `screenshots/06-peering-a-to-b.png` | `<PENDING>` | `<PENDING>` | `<PENDING>` |
| `screenshots/07-peering-b-to-a.png` | `<PENDING>` | `<PENDING>` | `<PENDING>` |
| `screenshots/09-connectivity-test.png` | `<PENDING>` | `<PENDING>` | `<PENDING>` |
| `screenshots/10-rdp-validation.png` | `<PENDING>` | `<PENDING>` | `<PENDING>` |
