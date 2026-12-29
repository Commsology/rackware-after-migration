# Fix a server after a RackWare migration to IBM Cloud VPC

A RackWare migration copies the source disk and removes IBM's activation and configuration agents. These pages restore activation, subscriptions and the clock.

By the end of this set of pages you will have:

- Restored Windows Server activation or the RHEL subscription on the migrated server.
- Set the Windows clock to use the IBM Cloud NTP server.
- Understood what the migration removes and why.

![A migrated server must reach three IBM Cloud services after the RackWare copy: the IBM KMS server for Windows activation, the IBM Red Hat capsule server for RHEL, and the IBM Cloud NTP server for the clock.](images/index.drawio.svg)

[Download the diagram](images/index.drawio.svg) to open and edit it in draw.io. Bold marks the server you fix. Grey marks the IBM Cloud services it must reach.

1. The migrated server, which needs a licence fix and, on Windows, a clock fix.

## What was tested

The Windows activation and RHEL steps were tested in February 2026 on Windows Server 2022 Standard and RHEL 9.6 virtual servers in one IBM Cloud VPC. The tests started from IBM stock images and removed the agents to imitate a migration. They did not run a RackWare copy. The repository holds no test result for the two RHEL files that start cloud-init. The Windows clock steps and the Datacenter to Standard options were not run.

## Pages in reading order

| Page | What it covers |
|---|---|
| [Why cloud-init matters after a RackWare migration](why_cloud_init.md) | What the agent does, what the copy overwrites and the three-file fix for Linux. |
| [Understand OS licensing after a RackWare migration to VPC](windows_change_licence.md) | How IBM activates Windows Server and RHEL, and which page restores each. |
| [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md) | Activation with `slmgr` or cloudbase-init. |
| [Change Windows Server to Standard edition during migration](change-windows-edition-during-migration.md) | Options for moving from Datacenter to Standard, cited from Microsoft and Windows OS Hub. |
| [Restore RHEL subscriptions on VPC after a RackWare migration](restore-rhel-subscription-after-migration.md) | cloud-init and three files that register RHEL with IBM. |
| [Set the Windows time source to IBM Cloud NTP after migration](ntp.md) | Check and set the Windows Time service. |

Table 1. Pages in this set.

## Where these come from

Each page lists its own sources. The IBM Cloud pages are [Synchronizing app time to the IBM Cloud NTP service](https://cloud.ibm.com/docs/infrastructure-hub?topic=infrastructure-hub-ntp-service-overview) and [Bring your own license](https://cloud.ibm.com/docs/vpc?topic=vpc-byol-vpc-about).
