# Understand OS licensing after a RackWare migration to VPC

A RackWare migration removes the agents that activate Windows Server and RHEL on IBM Cloud VPC. See what is lost and which page restores each licence.

By the end of this page you will know:

- Why a migrated server loses its IBM activation, and why you should check what IBM still charges for the licence.
- Which activation route Windows Server and RHEL each use on IBM Cloud VPC.
- Which page to follow for each operating system.

![Windows Server activates against the IBM KMS server and RHEL registers with the IBM Red Hat capsule server. Each route starts from a boot-time agent that the RackWare copy removes.](images/os-licensing.drawio.svg)

[Download the diagram](images/os-licensing.drawio.svg) to open and edit it in draw.io. Bold marks the two activation agents that you restore. Grey marks the IBM servers.

1. cloudbase-init on Windows Server, which activates against the IBM KMS server.
2. cloud-init on RHEL, which registers with the IBM Red Hat capsule server.

## Terms used in this page

- **RackWare RMM:** the replication software that copies a source server's disks to an IBM Cloud VPC virtual server (VSI).
- **cloud-init and cloudbase-init:** the boot-time agents, for Linux and Windows, that IBM images use to apply instance settings.
- **KMS:** the Microsoft Key Management Service. IBM runs one at `kms.adn.networklayer.com`, TCP port 1688.
- **Capsule server:** the IBM server that registers RHEL systems and serves their repositories.

## What RackWare does to the target

RackWare RMM discovers the source over SSH, starts a micro-kernel on the target VSI, and copies the source disks to the target volumes. A final delta sync follows before cutover. [RackWare states](https://www.rackwareinc.com/post/vmware-exits-as-a-catalyst-for-modernization) that during provisioning it injects the correct drivers for the target. The RackWare page does not name the drivers. For a Windows server, check that the VirtIO drivers that VPC needs are installed: IBM requires them in a [Windows custom image](https://cloud.ibm.com/docs/vpc?topic=vpc-create-windows-custom-image).

The copy is faithful. The target boot volume then holds the source operating system exactly as it was, and everything IBM wrote when it first created the VSI is gone. The IBM metadata drive is a separate disk. The migration leaves it alone, so it still holds the IBM settings.

## How IBM activates the operating system

An IBM stock image has an agent that runs at first boot. Windows uses cloudbase-init, set to activate against `kms.adn.networklayer.com:1688`. RHEL uses cloud-init, whose vendor-data script on the metadata drive registers the server with IBM's Red Hat subscription service. IBM includes the licence in the VSI price.

## What a migrated server lacks

| Item | Windows Server | RHEL |
|---|---|---|
| Activation agent | cloudbase-init is gone. | cloud-init is gone. |
| Activation target | No KMS pointer. | The server keeps the source registration, if any. IBM's subscription does not apply. |
| Status shown | `Licensed` can persist for 180 days on a KMS lease. | No repositories after the source registration is removed. |
| IBM licence charge | Plan for it to continue. Check the invoice. | Plan for it to continue. Check the invoice. |

Table 1. What the migration leaves behind.

IBM sets the licensing choice on the image. When you [import a custom image](https://cloud.ibm.com/docs/vpc?topic=vpc-importing-custom-images-vpc), you choose your own licence (an operating system name that ends in `-byol`) or a licence through IBM Cloud. VSIs that you create from a [bring your own license](https://cloud.ibm.com/docs/vpc?topic=vpc-byol-vpc-about) image have no extra licensing charge. These IBM pages do not say that removing the activation agent stops a charge. Plan for the charge to continue, and check your invoice.

## Pick your page

| Task | Page |
|---|---|
| Understand cloud-init and the metadata drive | [Why cloud-init matters after a RackWare migration](why_cloud_init.md) |
| Activate Windows Server | [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md) |
| Move from Datacenter to Standard | [Change Windows Server to Standard edition during migration](change-windows-edition-during-migration.md) |
| Register RHEL | [Restore RHEL subscriptions on VPC after a RackWare migration](restore-rhel-subscription-after-migration.md) |
| Fix the Windows clock | [Set the Windows time source to IBM Cloud NTP after migration](ntp.md) |

Table 2. Pages in this set.

## Checklist for each operating system

| Task | Windows Server | RHEL |
|---|---|---|
| Remove the source registration | `slmgr /upk` and `slmgr /cpky` | `subscription-manager unregister` |
| Install the IBM activation agent | cloudbase-init, or skip it and use `slmgr` | cloud-init, with three configuration files |
| Point at IBM | `slmgr /skms kms.adn.networklayer.com:1688` | The vendor-data script does it. |
| Verify | `slmgr /dli` | `subscription-manager list --consumed` |

Table 3. The tasks for each operating system.

## Where these come from

- "Migrate your physical workloads to IBM Cloud VPC using P2V solutions", IBM blog, no longer online (checked 28 December 2026).
- [RackWare RMM Getting Started for IBM Cloud](https://www.rackwareinc.com/rackware-rmm-getting-started-for-ibm-cloud), RackWare.
- [VMware exits as a catalyst for modernization](https://www.rackwareinc.com/post/vmware-exits-as-a-catalyst-for-modernization), RackWare.
- [Creating a Windows custom image](https://github.com/ibm-cloud-docs/vpc/blob/master/vsi_is_create_windows_custom_image.md), IBM Cloud docs.
- [Bring your own license](https://cloud.ibm.com/docs/vpc?topic=vpc-byol-vpc-about), IBM Cloud docs.
