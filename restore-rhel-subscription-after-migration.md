# Restore RHEL subscriptions on VPC after a RackWare migration

Install cloud-init on a RackWare-migrated RHEL server and add three files, so the IBM metadata drive registers the server with IBM's Red Hat service.

By the end of this guide you will have:

- Installed cloud-init on the migrated RHEL server from an RPM you copied to it.
- Written three configuration files that start cloud-init and keep it away from the server's SSH keys, host keys, hostname and user accounts.
- Cleared the source server's Red Hat registration and rebooted so that cloud-init registers the server with IBM.
- Verified that cloud-init finished and that the server has repository access.

![The migrated RHEL server has cloud-init and three files on its boot volume. At boot, cloud-init reads the vendor-data script on the IBM metadata drive, and the script registers the server with the IBM Red Hat capsule server.](images/restore-rhel.drawio.svg)

[Download the diagram](images/restore-rhel.drawio.svg) to open and edit it in draw.io. Bold marks what you add on the boot volume. Grey marks the IBM metadata drive and the IBM Red Hat capsule server.

1. cloud-init and the three configuration files on the boot volume.

## Before you begin

- A RHEL VSI on IBM Cloud VPC, created from an IBM RHEL image and then overwritten by RackWare RMM, with root access over SSH.
- The `cloud-init` RPM and its dependencies for your RHEL version, copied to the server. The migrated server has no Red Hat registration and no repositories, so `dnf install cloud-init` cannot download it. [Why cloud-init matters after a RackWare migration](why_cloud_init.md) explains why.
- The metadata drive `/dev/vdb` still attached. It is a separate disk that the migration does not overwrite.

## Terms used in this guide

- **cloud-init:** the boot-time agent that reads instance metadata and configures the operating system.
- **Datasource:** the place cloud-init reads metadata from. IBM Cloud VPC uses `NoCloud`, a drive with the volume label `cidata`.
- **ds-identify:** a script that the systemd generator runs before cloud-init starts. If it finds no datasource, it disables cloud-init.
- **Vendor-data:** the part of the metadata that IBM supplies. It holds the RHEL activation script.
- **Capsule server:** the IBM server that registers RHEL systems and serves their repositories.
- **Module:** one task cloud-init performs, such as `ssh` or `set_hostname`.

## Step 1: Copy and install cloud-init

On a RHEL system that has repository access, download the RPMs with their dependencies. Copy the folder to the migrated server and install from it.

```bash
dnf download cloud-init --resolve --destdir /tmp/cloud-init-rpms
sudo dnf install /tmp/cloud-init-rpms/*.rpm -y
```

Run the first command on the registered system and the second on the migrated server. In the test, an unregistered VSI answered `dnf install cloud-init` with "No package available", and the cached RPM installed.

## Step 2: Write the two files that start cloud-init

Without the first file, `ds-identify` can find no datasource on the migrated disk. The log then shows `ds-identify rc=1`, `cloud-init is enabled but no datasource found, disabling`, and `cloud-init status --long` reports `disabled-by-generator`. The first file makes the generator enable cloud-init whatever `ds-identify` finds. The second file names the datasource list, `NoCloud` first.

```bash
sudo bash -c 'echo "policy: enabled" > /etc/cloud/ds-identify.cfg'
sudo bash -c 'echo "datasource_list: [ NoCloud, ConfigDrive, None ]" > /etc/cloud/cloud.cfg.d/01-datasource.cfg'
```

Remove any `datasource_list` setting that came from the source server from `/etc/cloud/cloud.cfg.d/`. A list of `VMware`, `Ec2` or `Azure` entries leaves cloud-init with no metadata to read.

The repository holds no test result for these two files. The log messages above come from the original guide.

## Step 3: Write the safe configuration

A fresh cloud-init RPM carries default settings that turn off root SSH login, lock the root password, regenerate SSH host keys and set the hostname. The file `99-post-migration.cfg` sorts last, so its settings override those defaults. It limits cloud-init to the modules that register the server and tune the network.

```bash
sudo tee /etc/cloud/cloud.cfg.d/99-post-migration.cfg > /dev/null << 'EOF'
preserve_hostname: true
manage_etc_hosts: false
ssh_deletekeys: false
disable_root: false
users: []

cloud_init_modules:
  - migrator
  - seed_random
  - write-files

cloud_config_modules:
  - rh_subscription
  - yum-add-repo

cloud_final_modules:
  - scripts_vendor
  - scripts_per_boot
EOF
```

| Setting | What it does |
|---|---|
| `preserve_hostname: true` | Keeps the source server's hostname. |
| `ssh_deletekeys: false` | Keeps the SSH host keys, so clients see no host key warning. |
| `disable_root: false` | Keeps root SSH login enabled. |
| `users: []` | Stops cloud-init creating or changing user accounts. |
| `cloud_init_modules` | Excludes `ssh`, `users_groups`, `set_hostname` and `growpart`. |
| `cloud_config_modules` | Keeps only `rh_subscription` and `yum-add-repo`. |
| `cloud_final_modules` | Keeps `scripts_vendor`, which runs IBM's activation script from `/dev/vdb`, and `scripts_per_boot`, which tunes the interface. |

Table 1. Settings in `99-post-migration.cfg`.

Without file 3 in the tests, cloud-init ran its default modules. They regenerated the SSH host keys and rewrote `authorized_keys`. Root SSH login kept working in every test, because IBM's vendor-data sets `disable_root: false` and adds the IBM key. With file 3, the host keys, `authorized_keys` and the hostname stayed unchanged.

## Step 4: Clear the source registration and old state

```bash
sudo subscription-manager remove --all
sudo subscription-manager unregister
sudo subscription-manager clean
sudo rm -f /etc/rhsm/facts/uuid_override.facts
sudo cloud-init clean --logs
sudo systemctl enable cloud-init
```

The first three commands remove the source server's Red Hat registration. The `uuid_override.facts` file, if the source used one, would give the server a system UUID that does not match IBM's records. `cloud-init clean --logs` deletes the cached instance ID, so the next boot counts as a first boot and runs the per-instance modules.

## Step 5: Reboot

```bash
sudo reboot
```

At boot the systemd generator reads `ds-identify.cfg` and enables cloud-init. cloud-init reads `01-datasource.cfg` and finds the metadata on `/dev/vdb`. It runs only the modules in `99-post-migration.cfg`. The vendor-data script installs IBM's katello consumer RPM, registers the server with the IBM capsule server and configures the repositories. In the test, this script took about 45 seconds.

## Step 6: Verify

```bash
sudo cloud-init status --long
cat /run/cloud-init/cloud-init-generator.log
sudo subscription-manager status
sudo subscription-manager list --consumed
sudo dnf repolist
```

`cloud-init status` shows `status: done`. The generator log shows cloud-init enabled. `subscription-manager status` shows `Current`, `Valid` or `Disabled`, and `Disabled` is the Simple Content Access state that the IBM image showed. `dnf repolist` lists RHEL repositories. If `cloud-init status` shows `disabled` or `disabled-by-generator`, check that `/etc/cloud/ds-identify.cfg` holds `policy: enabled`, then run `cloud-init clean --logs` and reboot.

## If SSH and the console both refuse you

In the recorded tests the server stayed reachable, so this guidance was not tested. Engineers reported lockouts after a fresh cloud-init install on migrated servers, and the cause is the default `disable_root: true` and `lock_passwd: true`. IBM documents access to a VSI through a [VNC or serial console](https://cloud.ibm.com/docs/vpc?topic=vpc-vsi_is_connecting_console). Check whether the console gives you a login. If not, attach the boot volume to a second instance as a data volume, mount it, and write the three files from steps 2 and 3 into its `/etc/cloud/` directory.

## Next steps

Check the network settings. If the source used a static IP address or different NIC names, set the interface to DHCP or to the VPC-assigned address, because the VSI has a new MAC address. To tidy up the copied RPMs, delete `/tmp/cloud-init-rpms`.

Set the Windows clock with [Set the Windows time source to IBM Cloud NTP after migration](ntp.md) on Windows servers. Return to [Fix a server after a RackWare migration to IBM Cloud VPC](index.md) for the other steps.

## Where these come from

- [Bring your own license](https://cloud.ibm.com/docs/vpc?topic=vpc-byol-vpc-about), IBM Cloud docs.
- [Accessing virtual server instances by using VNC or serial consoles](https://cloud.ibm.com/docs/vpc?topic=vpc-vsi_is_connecting_console), IBM Cloud docs.
- [cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/).
- [IBM VPC BYOL overview](https://github.com/ibm-cloud-docs/vpc/blob/master/vsi_is_byol_about.md) and [Migrating Virtual Machines](https://fullvalence.com/2025/11/10/from-vmware-to-ibm-cloud-vpc-vsi-part-3-migrating-virtual-machines/), cited by the original guide.
