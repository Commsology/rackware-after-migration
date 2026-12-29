# Change Windows Server to Standard edition during migration

Microsoft documents no in-place Datacenter to Standard conversion. This page compares three options for a RackWare migration and cites the source for each.

By the end of this guide you will have:

- Compared three options for moving a Datacenter server to a Standard licence on IBM Cloud VPC.
- Seen the steps of the community registry method, as its authors describe them, with the support position stated.
- Matched the IBM image edition to the OS edition that runs after the migration.

![A Datacenter source server has its edition changed to Standard by a registry edit and setup.exe, RackWare copies it in a final sync to a VSI created from a Standard image, and the VSI activates against the IBM KMS server.](images/change-windows-edition.drawio.svg)

[Download the diagram](images/change-windows-edition.drawio.svg) to open and edit it in draw.io. Bold marks the edition change and its result. Grey marks the source and the IBM KMS server.

1. The registry edit and `setup.exe` upgrade on the source, run before the final sync.
2. The target VSI, created from a Windows Server Standard image.

## This page is a cited design

No step on this page was run, because the registry method needs an interactive session with a licensed ISO. Each statement in the sections that follow names the source that makes it.

## Before you begin

- A Windows Server Datacenter source server that RackWare RMM can migrate, and a full backup of it.
- A licensed Windows Server Standard ISO. Windows OS Hub states that an evaluation ISO greys out "Keep files and settings".
- Read [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md).

## Terms used in this guide

- **Datacenter and Standard:** two editions of Windows Server. IBM bills them at different rates.
- **DISM:** the Windows tool that servicing and edition changes use.
- **In-place upgrade:** running Windows setup over an installed system and keeping files, settings and applications.
- **EditionID:** the registry value that tells Windows setup which edition is installed.

## What Microsoft supports

Microsoft's [upgrade and conversion options](https://learn.microsoft.com/en-us/windows-server/get-started/upgrade-conversion-options) list edition conversions in the upgrade direction only. Windows OS Hub reports that `DISM /online /Get-TargetEditions` on Datacenter does not list Standard, and that `DISM /Online /Set-Edition:ServerStandard` fails with error 50. The supported way to reach Standard is a clean installation.

## The three options

| Option | What you do | Support | Effort |
|---|---|---|---|
| 1. Fresh Standard install | Create the VSI from a Standard image, migrate application data, reinstall applications. | Supported by Microsoft. | High |
| 2. Registry method | Change the edition on the source, run setup in upgrade mode, then migrate. | Not supported by Microsoft. | Medium |
| 3. Migrate as is | Migrate Datacenter to a VSI created from a Datacenter image. | Supported. | None |

Table 1. Options for the edition change.

## Option 2: the registry method, as Windows OS Hub describes it

Windows OS Hub describes this method in [How to downgrade Windows Server Datacenter to Standard](http://woshub.com/downgrade-windows-server-datacenter-standard-edition/). It is not supported by Microsoft and it can affect roles, installed software and activation. Do not use it on an Active Directory domain controller without first moving the FSMO roles and demoting the controller.

1. Take a full backup of the source.
2. In `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion`, change `EditionID` from `ServerDatacenter` to `ServerStandard` and `ProductName` from `Windows Server 20XX Datacenter` to `Windows Server 20XX Standard`.
3. Mount the Standard ISO, run `setup.exe` and choose the upgrade that keeps files, settings and applications.
4. After the reboots, run `DISM /online /Get-CurrentEdition` and `slmgr /dlv` and read the edition.
5. Run the final RackWare sync, so that the migrated disk arrives as Standard.
6. On the target, follow method A in [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md) with the GVLK for the Standard edition.

Do the edit on the source before the final sync, so that you can confirm the source boots as Standard before you cut over.

## Match the IBM image to the edition

Check on your IBM Cloud invoice whether IBM bills by the image type used to create the VSI or by the edition the OS reports. Create the target VSI from a Standard image if the migrated OS is Standard, and from a Datacenter image if it is Datacenter. A mismatch means you pay for one edition and run the other.

## Next steps

Activate the server with [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md). Return to [Fix a server after a RackWare migration to IBM Cloud VPC](index.md) for the other steps.

## Where these come from

- [Upgrade and conversion options for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/upgrade-conversion-options), Microsoft Learn.
- [How to downgrade Windows Server Datacenter to Standard](http://woshub.com/downgrade-windows-server-datacenter-standard-edition/), Windows OS Hub.
- [Datacenter to Standard edition change](https://learn.microsoft.com/en-us/answers/questions/2187904/can-we-change-windows-os-from-datacenter-version-t), Microsoft Q&A.
- [KMS client activation and product keys](https://learn.microsoft.com/en-us/windows-server/get-started/kms-client-activation-keys), Microsoft Learn.
