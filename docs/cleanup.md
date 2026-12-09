# Cleanup Guide

## Before cleanup

1. Save genuine, redacted screenshots and test outputs.
2. Confirm every resource belongs to this lab.
3. Download or record only information that is safe to retain.
4. Review the Resource Group contents before any delete operation.
5. Remove temporary public RDP and NSG rules if resources are retained.

## If retaining the lab

- Stop/deallocate VM A and VM B from the Azure Portal.
- Review public IP resources and remove them if not required.
- Remove temporary NSG rules.
- Confirm remaining resources and recurring charges in Cost Management.

Stopping from inside Windows does not guarantee Azure deallocation.

## If deleting the lab

Delete only confirmed lab resources or the dedicated lab Resource Groups. Deleting a Resource Group permanently removes every resource inside it.

After deletion:

1. Confirm the Resource Groups and resources are gone.
2. Confirm temporary NSG/public IP exposure is gone.
3. Review Cost Management and alerts for unexpected remaining charges.
4. Record cleanup date and result in `docs/validation-results.md`.

## Cleanup checklist

- [ ] Screenshots and evidence saved locally
- [ ] Resources belong to this lab
- [ ] Public IP exposure removed or justified
- [ ] Temporary NSG rules removed
- [ ] VMs stopped/deallocated or deleted
- [ ] Resource Groups deleted, if finished
- [ ] Cost review completed
