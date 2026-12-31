# Activate Windows Server on IBM Cloud VPC after migration

Point a RackWare-migrated Windows Server at the IBM Cloud KMS server and activate it, either with slmgr or by installing cloudbase-init on the migrated disk.

By the end of this guide you will have:

- Read the licence state of the migrated server, including the KMS server it points at.
- Activated Windows Server 2022 Standard against the IBM KMS server `kms.adn.networklayer.com`, with `slmgr` or with cloudbase-init.
- Confirmed that the activation holds after a reboot.

![A migrated Windows Server runs slmgr or cloudbase-init and activates against the IBM KMS server on TCP port 1688.](images/activate-windows.drawio.svg)

[Download the diagram](images/activate-windows.drawio.svg) to open and edit it in draw.io. Bold marks the server you fix. Grey marks your session and the IBM KMS server.

1. The migrated Windows Server, pointed at the IBM KMS server and activated.

## Before you begin

- A Windows Server VSI on IBM Cloud VPC that RackWare RMM has migrated, and an RDP session with an elevated Command Prompt on it. Read [Why cloud-init matters after a RackWare migration](why_cloud_init.md) for what the migration removed.
- The VSI was created from an IBM Windows Server image of the same edition as the migrated OS, so that the licence you pay for matches the edition you run. See [Change Windows Server to Standard edition during migration](change-windows-edition-during-migration.md) if the editions differ.
- Outbound TCP port 1688 open to `kms.adn.networklayer.com` in the security group and the network ACL.

## Terms used in this guide

- **KMS (Key Management Service):** a Microsoft service that activates volume-licensed Windows. IBM runs one on its private network for VPC virtual servers.
- **GVLK (Generic Volume License Key):** a public key from Microsoft that tells Windows to activate against a KMS server. Each edition and version has its own.
- **slmgr:** the Windows licensing script. `slmgr /dli` shows the licence state, `/ipk` installs a key, `/skms` sets the KMS server, `/ato` activates.
- **cloudbase-init:** the Windows boot-time agent from Cloudbase Solutions that IBM images use to activate Windows. It is the Windows counterpart of cloud-init.
- **KMS lease:** the 180-day activation that a KMS server grants. It keeps Windows reporting `Licensed` until it runs out.

## Why activation needs a fix

RackWare copies the source disk block by block. The copy replaces the IBM stock image, so cloudbase-init and its KMS setting are gone. Plan for IBM to keep charging for the Windows licence of the image that the VSI was created from, and check your invoice.

The licence state alone does not show the problem. A KMS activation lasts 180 days. In a test, removing the product key with `slmgr /upk` on one VSI left the status at `Licensed`, and on another VSI the status dropped to deactivated after a reboot. The status therefore does not tell you whether the server points at IBM. The registered KMS machine name does.

## Step 1: Read the current licence state

The `/dlv` option prints the detailed licence information. Read the `Name:` line for the edition and the `Registered KMS machine name` line for the KMS server.

```cmd
slmgr /dlv
```

Match the edition on the `Name:` line to a key in step 2. A Datacenter key fails on a Standard build.

## Step 2: Choose a method

Method A sets the key and the KMS server by hand and has the fewest parts. Method B installs cloudbase-init, which activates Windows on every boot and also tunes the MTU, sets NTP and extends volumes. Both methods were run on Windows Server 2022 Standard and both ended in `Licensed`.

## Step 3, method A: Activate with slmgr

If the source was activated with a MAK key or with your own KMS server, remove that activation first. `slmgr /upk` removes the product key and `slmgr /cpky` clears it from the registry. Then install the GVLK for the edition, point Windows at IBM and activate.

```cmd
slmgr /upk
slmgr /cpky
slmgr /ipk VDYBN-27WPP-V4HQT-9VMD4-VMK7H
slmgr /skms kms.adn.networklayer.com:1688
slmgr /ato
slmgr /dli
```

The key shown is the Microsoft GVLK for Windows Server 2022 Standard. Microsoft publishes the keys for other versions and editions in [KMS client activation and product keys](https://learn.microsoft.com/en-us/windows-server/get-started/kms-client-activation-keys). The test used `cscript //NoLogo` before each `slmgr` command so that no dialog box blocked a remote session. The final `slmgr /dli` shows `License Status: Licensed`, and after a reboot the status is still `Licensed`.

## Step 3, method B: Install cloudbase-init

Download the [cloudbase-init installer](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi) from Cloudbase Solutions and install it. Then write `C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init.conf`. The `activate_windows` and `kms_host` lines make the licensing plugin activate against IBM. `config_drive_types` and `config_drive_locations` tell cloudbase-init to read the IBM metadata drive. The `plugins` list is the list IBM stock Windows images use.

```ini
[DEFAULT]
config_drive_types=vfat,iso
config_drive_locations=hdd,partition
activate_windows=true
kms_host=kms.adn.networklayer.com:1688
mtu_use_dhcp_config=false
real_time_clock_utc=false
bsdtar_path=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\bin\bsdtar.exe
mtools_path=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\bin\
debug=true
log_dir=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\log\
log_file=cloudbase-init.log
metadata_services=cloudbaseinit.metadata.services.configdrive.ConfigDriveService,
plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,
    cloudbaseinit.plugins.windows.ntpclient.NTPClientPlugin,
    cloudbaseinit.plugins.windows.licensing.WindowsLicensingPlugin,
    cloudbaseinit.plugins.windows.extendvolumes.ExtendVolumesPlugin,
```

## Step 4, method B: Clear old plugin state and reboot

cloudbase-init records the plugins it has run in the registry. If the disk once held cloudbase-init, for example from an IBM image, the licensing plugin counts as done and the next boot skips it. In the test, activation did not run until the registry key in this command was deleted.

```cmd
reg delete "HKLM\SOFTWARE\Cloudbase Solutions\Cloudbase-Init" /f
```

Set the cloudbase-init service, whose service name is `cloudbase-init`, to start automatically, then reboot. The licensing plugin runs during the boot sequence. It did not run when the service was started in a live session.

```cmd
sc config cloudbase-init start= auto
shutdown /r /t 0
```

The space after `start=` is required. To read the start type back, run `sc qc cloudbase-init`. The `START_TYPE` line shows `AUTO_START`. The test set and checked the start type with Ansible, so these two `sc` commands were not run.

## Step 5: Verify the activation

```cmd
slmgr /dli
```

The output shows `License Status: Licensed` and the registered KMS machine name `kms.adn.networklayer.com`. Reboot and run the command again. In the test, the status stayed `Licensed` and, for method B, the service stayed set to automatic start.

## Next steps

Set the clock source with [Set the Windows time source to IBM Cloud NTP after migration](ntp.md). For RHEL servers use [Restore RHEL subscriptions on VPC after a RackWare migration](restore-rhel-subscription-after-migration.md).

## Where these come from

- [Creating a Windows custom image](https://github.com/ibm-cloud-docs/vpc/blob/master/vsi_is_create_windows_custom_image.md), IBM Cloud docs, for the cloudbase-init settings.
- [Migrating from Classic Infrastructure](https://github.com/ibm-cloud-docs/vpc/blob/master/vsi_is_migrate_from_classic_infra.md), IBM Cloud docs.
- [KMS client activation and product keys](https://learn.microsoft.com/en-us/windows-server/get-started/kms-client-activation-keys), Microsoft Learn.
