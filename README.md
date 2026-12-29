# After a RackWare migration to IBM Cloud VPC

These pages explain what to fix on a server after RackWare RMM has migrated it to an IBM Cloud VPC virtual server. A RackWare migration copies the source disk, which removes IBM's activation and configuration agents. The pages show how to restore Windows Server activation, the Red Hat Enterprise Linux subscription and the Windows clock, why cloud-init matters, and how to move a Windows Server from Datacenter to Standard edition.

This is a set of pages with diagrams. It contains no code to build or install. It is not an IBM product and is not supported by IBM or RackWare.

## Status

The Windows activation and RHEL steps were tested in February 2026 on Windows Server 2022 Standard and RHEL 9.6 virtual servers in one IBM Cloud VPC. The tests started from IBM stock images and removed the agents to imitate a migration. They did not run a RackWare copy. The repository holds no test result for the two RHEL files that start cloud-init. The Windows clock steps and the Datacenter to Standard options were not run. Other Windows Server versions, RHEL versions and migration set-ups may behave differently. Test the steps on a copy before you use them on a production server.

## Requirements

- A server that RackWare RMM has migrated to an IBM Cloud VPC virtual server.
- Administrator access to it: an elevated Command Prompt over RDP on Windows, or root access on Linux.
- Network access from the server to the IBM Cloud KMS, Red Hat capsule and NTP servers that the pages name.

## Use

Read the pages in this order, or start at `index.md`:

1. `why_cloud_init.md`: what cloud-init does and what the copy overwrites.
2. `windows_change_licence.md`: how IBM activates Windows Server and RHEL.
3. `activate-windows-after-migration.md`: restore Windows activation.
4. `change-windows-edition-during-migration.md`: change Datacenter to Standard.
5. `restore-rhel-subscription-after-migration.md`: restore the RHEL subscription.
6. `ntp.md`: set the Windows time source.

The diagrams are in `images`. Each is a draw.io file that you can open and edit.

## Read online

The pages are at <https://www.commsology.com/dr/rackware-after-migration>.

## Licence

Apache License 2.0. See `LICENSE`.

## Contributions

This repository is published from a private source repository, and each publish replaces its files. Pull requests and issues are not accepted here. To contact the author, use the contact details on <https://www.commsology.com>.
