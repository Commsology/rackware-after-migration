# Why cloud-init matters after a RackWare migration

A RackWare migration overwrites the boot volume and the agent that configures the server on IBM Cloud VPC. See what the agent does and what is lost.

By the end of this page you will know:

- What cloud-init and cloudbase-init do on an IBM Cloud VPC virtual server.
- Which parts of the server the migration overwrites and which it leaves alone.
- Why the three-file fix for Linux is needed and what each file does.

![The RackWare copy overwrites the boot volume of the migrated server. The IBM metadata drive at /dev/vdb is a separate disk and is unchanged, but nothing on the boot volume reads it.](images/why-cloud-init.drawio.svg)

[Download the diagram](images/why-cloud-init.drawio.svg) to open and edit it in draw.io. Bold marks what the migration leaves on the server. Grey marks the source and IBM Cloud.

1. The boot volume holds the source operating system. IBM's cloud-init or cloudbase-init is gone.
2. The metadata drive still holds the IBM metadata.

## Terms used in this page

- **VSI (virtual server instance):** a virtual server on IBM Cloud VPC.
- **cloud-init:** the boot-time agent that configures Linux VSIs.
- **cloudbase-init:** the Windows equivalent, from Cloudbase Solutions.
- **Datasource:** where cloud-init reads metadata from. IBM Cloud VPC uses `NoCloud`.
- **Module:** one task that cloud-init performs, such as `ssh` or `growpart`.
- **DHCP lease option:** a setting, such as a DNS server, that the DHCP server hands out with an IP address.

## What cloud-init and cloudbase-init do

When IBM Cloud provisions a virtual server instance (VSI), it needs a way to configure the operating system on first boot — inject SSH keys, activate the OS licence, set the hostname, tune the network. It does this using a boot-time agent that reads instance-specific metadata and applies it to the OS:

- **cloud-init** (Linux) — the industry-standard tool used by most cloud providers
- **cloudbase-init** (Windows) — the Windows equivalent, from Cloudbase Solutions

On a standard IBM Cloud VSI, these agents are pre-installed on the boot volume and run automatically. You never interact with them directly — they work in the background every time the instance boots.

---

## How IBM Delivers Metadata

IBM Cloud VPC provides instance metadata on a dedicated virtual disk that is **separate from the boot volume**:

- **Linux:** `/dev/vdb`, formatted as a NoCloud datasource with the volume label `cidata`
- **Windows:** A config drive presented as a virtual CD-ROM or FAT partition

This metadata drive contains three files (read on a RHEL 9.6 VSI):

| File | Contents |
|---|---|
| `meta-data` | Instance ID, local hostname |
| `user-data` | Empty by default (populated if user-data was specified at instance creation) |
| `vendor-data` | Multipart MIME document containing: cloud-config (SSH keys, root account settings), shell scripts (root unlock, ethtool/dhclient network tuning), and the RHEL activation script |

Notably, there is **no `network-config` file** on `/dev/vdb`. IBM does not provide explicit network configuration via the NoCloud datasource.

Because the metadata drive is managed by IBM's infrastructure and is **not** part of the boot volume, it survives a RackWare migration intact. The metadata is always available — the question is whether anything on the boot volume is configured to read it.

---

## How Networking, DNS, and NTP Work

A common assumption is that cloud-init manages IP addresses and DNS. In practice, these responsibilities are split between cloud-init and the VPC DHCP server:

| Component | How it is configured | Cloud-init involved? |
|---|---|---|
| **Interface config file** (e.g., `ifcfg-eth0`) | Cloud-init generates a fallback config: detects the NIC by MAC address and writes an ifcfg file with `BOOTPROTO=dhcp` | **Yes** |
| **IP address** | VPC DHCP server allocates a fixed IP to the virtual network interface; the OS DHCP client (dhclient) requests and receives it | No |
| **DNS servers** | Delivered as DHCP lease options (the test VSI had `161.26.0.7` and `161.26.0.8`); dhclient writes `/etc/resolv.conf` | No |
| **NTP server** | Expected as a DHCP lease option; the tests did not check this | No |
| **Network tuning** (ethtool queues, dhclient) | Vendor-data per-boot shell script on `/dev/vdb` | **Yes** — cloud-init executes the script |

Since IBM does not provide a `network-config` file on `/dev/vdb`, cloud-init uses its **fallback** mechanism: it detects the network interface by MAC address and writes a minimal DHCP configuration. The log confirms this:

```
Applying network configuration from fallback bringup=False
```

**What this means for migration:** If the source server's existing interface configuration already uses DHCP (typical for virtualised workloads), networking will work after migration without cloud-init — the OS DHCP client will obtain an IP address and DNS servers from the VPC DHCP server. For the clock, see [Set the Windows time source to IBM Cloud NTP after migration](ntp.md). However, if the source had **static IP configuration** or **different NIC names**, the migrated config may not work against the VPC DHCP server, and there would be no cloud-init fallback to generate a working config.

---

## What Happens on a Normal First Boot

On a standard IBM Cloud VSI (no migration involved), the first boot looks like this:

1. VSI starts, the boot volume contains IBM's stock OS image with cloud-init/cloudbase-init pre-installed
2. The agent reads the metadata drive and applies the configuration:
   - Writes the network interface config file (fallback: detects NIC by MAC, sets DHCP) — the OS then obtains its IP address and DNS servers from the VPC DHCP server
   - Activates the OS licence (RHEL subscription or Windows KMS)
   - Injects the SSH public key specified at instance creation
   - Tunes network settings for the VPC environment (ethtool queues, dhclient)
   - Extends the root partition to fill the boot volume
   - Sets the hostname from metadata
   - Executes any user-data scripts
3. The agent records that it has already configured this instance (caches the instance ID to `/var/lib/cloud/data/instance-id`)
4. On subsequent reboots, the agent only runs per-boot tasks — it does not repeat the first-boot configuration

This all happens transparently. You SSH in, the OS is licensed, your key works, everything is configured.

### First Boot vs Subsequent Boots

Cloud-init decides which tasks to run based on its own cached state, **not** on whether the hypervisor has booted the VSI before. On each boot it compares the instance ID from the metadata drive against the cached ID in `/var/lib/cloud/data/instance-id`:

- **No cached state or different ID** → first boot → run all modules
- **Cached ID matches** → subsequent boot → run only per-boot modules

Cloud-init classifies every module as one of three frequencies:

| Frequency | When it runs | IBM Cloud examples |
|---|---|---|
| **per-instance** (once) | First boot only — never again while the instance ID remains the same | Licence activation (`scripts_vendor`), SSH key injection (`ssh`), partition extension (`growpart`), hostname (`set_hostname`) |
| **per-boot** (every boot) | Every time the instance starts | Network tuning script (`scripts_per_boot`), interface config |
| **per-once** | Once ever, regardless of instance ID changes | Rarely used on IBM Cloud |

After migration, the cached state does not exist (the boot volume was overwritten), so cloud-init treats the next boot as a **new instance first boot** and runs all modules — including the per-instance ones. This is the wanted behaviour for licence activation. It also lets modules such as `ssh` and `users_groups` run, and they change keys and accounts on the migrated server.

---

## Migration Lifecycle — What RackWare Changes

RackWare RMM performs block-level disk replication: it copies the source server's disk byte-for-byte onto the target VSI's boot volume. This is what makes it powerful — and what creates the cloud-init problem.

The full sequence:

1. Target VSI boots into IBM stock image
2. cloud-init runs — activates licence, injects SSH keys, tunes network
3. cloud-init caches instance-id to `/var/lib/cloud/`
4. VSI operates normally (cloud-init runs per-boot modules on each reboot)
5. RackWare RMM installs its microkernel on the target VSI
6. **RMM replicates source disk block-by-block — overwrites entire boot volume**
7. Target reboots into the source OS — cloud-init is gone, `/var/lib/cloud/` is gone
8. VSI runs but with no licence activation, no key injection, no IBM integration
9. Engineer installs cloud-init and applies the three-file fix
10. Reboot — cloud-init finds no cached state, treats it as a **new instance first boot**
11. Safe modules run — licence activated, network tuned
12. instance-id cached — subsequent reboots run per-boot modules only

Steps 1–4 are completely erased by step 6. Steps 9–12 effectively replay steps 1–3 against the migrated disk.

> **Step 10 matters most.** The source server's credentials are the only means of access, so cloud-init must not alter SSH keys, passwords or user accounts on the migrated disk. In the tests, default cloud-init regenerated the SSH host keys and added the IBM key to `authorized_keys`, and root login still worked, because IBM's vendor-data keeps it enabled. Engineers have reported lockouts, which the tests did not reproduce. This is why the three-file fix (described under "The Three-File Fix") restricts cloud-init to only the modules that are safe: licence activation and network tuning. The source server's authentication state is preserved exactly as migrated. The section "First Boot vs Subsequent Boots" explains why cloud-init treats this as a first boot.

---

## What the Migrated Disk Is Missing

After step 6 of the lifecycle, the boot volume is an exact copy of the source server. Everything IBM originally configured — including the cloud-init agent and all its configuration — has been replaced. The metadata drive (`/dev/vdb`) still has all the IBM configuration data, but nothing on the boot volume reads it.

| What is lost | Consequence |
|---|---|
| **OS licence activation** | Source activation expires; RHEL has no repo access for patching; **you may still be paying IBM for the licence** |
| **SSH key injection** | Keys specified at instance creation are not applied; access depends on source server's keys |
| **Network interface config** | No cloud-init fallback to generate a DHCP ifcfg file — relies on whatever interface config the source server had (usually fine if source used DHCP; problematic if source had static IPs or different NIC names) |
| **Network tuning** | Potential MTU mismatches causing packet fragmentation on the VPC network |
| **NTP configuration** | Source NTP servers may be unreachable; risk of time drift and Kerberos failures |
| **Volume extension** | If IBM boot volume is larger than source disk, extra space is unusable |
| **Hostname** | Instance retains the source server's hostname |
| **User data** | Bootstrap scripts passed at instance creation silently fail |

### The Licensing Gap

The most operationally significant consequence is **OS licensing** — it is the only item that affects what you pay for:

- **Windows:** Without cloudbase-init's `WindowsLicensingPlugin`, the migrated boot volume has no KMS pointer. The source server's activation may initially appear licensed (180-day KMS lease), but will eventually expire. The OS enters reduced functionality mode.
- **RHEL:** Without cloud-init's vendor scripts, the migrated system is not registered with IBM's Red Hat capsule server. No subscription, no repo access, no security patches. You may be paying IBM for a RHEL licence that the server does not use.

IBM sets the licensing choice on the image that a VSI is created from: your own licence, or a [licence through IBM Cloud](https://cloud.ibm.com/docs/vpc?topic=vpc-importing-custom-images-vpc). The IBM page does not say that removing the activation agent stops a charge. Plan for the charge to continue, and check your invoice.

---

## The Three-File Fix (Linux Only)

After installing cloud-init on a migrated Linux disk, three configuration files must be created **before rebooting**. Together they solve two problems: ensuring cloud-init actually starts (files 1 and 2), and ensuring it does not destroy the migrated server's credentials when it does (file 3).

> **This fix applies to Linux (cloud-init) only.** Windows uses cloudbase-init, which has a different architecture — it reads an explicit plugin list from an INI-format `.conf` file and does not have the ds-identify gate or module override mechanism. The Windows equivalent is simply installing cloudbase-init with the correct plugin list (see [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md)).

### File 1 — `/etc/cloud/ds-identify.cfg`

```
policy: enabled
```

**Problem it solves:** Before cloud-init starts, a systemd generator runs a script called `ds-identify` to detect whether a valid metadata source exists. On a migrated disk, the source server's cloud config may list metadata sources that don't exist on IBM Cloud (e.g., VMware, Amazon EC2, Azure), or the detection heuristics may simply fail on the unfamiliar disk layout. When `ds-identify` fails, cloud-init is **completely disabled** — it never starts at all.

**What it does:** `policy: enabled` tells the generator to unconditionally enable cloud-init, bypassing metadata source detection. Cloud-init's runtime will find the correct source in the next step.

### File 2 — `/etc/cloud/cloud.cfg.d/01-datasource.cfg`

```yaml
datasource_list: [ NoCloud, ConfigDrive, None ]
```

**Problem it solves:** Even with cloud-init enabled, it needs to know where to find the metadata. IBM Cloud VPC uses the **NoCloud** datasource — the metadata drive at `/dev/vdb` with the volume label `cidata`. If the datasource list contains only non-IBM entries (carried over from the source server), cloud-init will start but find no metadata to process.

**What it does:** Tells cloud-init to look for NoCloud first (the IBM standard), ConfigDrive as a fallback, and None as the empty fallback. The `01-` prefix ensures this is processed before other drop-in configs.

### File 3 — `/etc/cloud/cloud.cfg.d/99-post-migration.cfg`

```yaml
# Post-migration safe cloud-init config
# Restricts cloud-init to only safe modules that will not lock out SSH access
# or reset passwords/keys, while still allowing IBM vendor scripts to run
# (subscription activation, interface config)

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
```

**Problem it solves:** A fresh cloud-init install uses the RPM default configuration, which includes modules that change `authorized_keys`, regenerate SSH host keys, set passwords and can lock the root account. On a migrated server, the source credentials are the **only** means of access, so a module that changes them risks locking you out.

**What it does:** The `99-` prefix ensures this file is merged last, overriding the defaults. It restricts cloud-init to only the modules needed for IBM integration while preserving the source server's authentication state:

| Setting | Why it matters |
|---|---|
| `preserve_hostname: true` | Keeps the source server's hostname instead of resetting it from metadata |
| `ssh_deletekeys: false` | Prevents SSH host key regeneration (clients connecting to the migrated server won't get host key mismatch warnings) |
| `disable_root: false` | Keeps root SSH login enabled (the RPM default would disable it) |
| `users: []` | Prevents cloud-init from creating or modifying user accounts |
| `cloud_init_modules` (restricted) | Only `migrator`, `seed_random`, `write-files` — excludes `ssh`, `users_groups`, `set_hostname`, `growpart` |
| `cloud_config_modules` (restricted) | Only `rh_subscription` (IBM RHEL licence activation) and `yum-add-repo` (repo access) |
| `cloud_final_modules` (restricted) | Only `scripts_vendor` (IBM activation script from `/dev/vdb`) and `scripts_per_boot` (interface tuning) |

The modules that the file excludes: `ssh`, `users_groups`, `set_passwords`, `set_hostname`, `update_hostname`, `growpart`, `resizefs`, `disk_setup`, and `mounts`.

### Why All Three Files Are Required

| Missing file | What happens |
|---|---|
| **Without file 1** | `ds-identify` fails → cloud-init is disabled at the systemd level and never starts |
| **Without file 2** | cloud-init starts but cannot find a metadata source → no IBM configuration is applied |
| **Without file 3** | cloud-init starts and finds metadata, but runs **all** default modules. In the tests these regenerated the SSH host keys and added the IBM key to `authorized_keys`; root SSH login kept working. The defaults would also disable root login and lock the root password if IBM's vendor-data did not override them |

---

## Running Without Cloud-Init

If you choose not to restore cloud-init or cloudbase-init on the migrated boot volume, the VSI effectively operates like an IBM Cloud **Generic OS** (BYOL) instance. This is a valid choice — IBM offers Generic OS as an option for custom images that cannot run these agents.

In practice, this means:

- SSH keys specified at instance creation are **not injected** — you must manage keys manually
- User data is **not processed** — no bootstrap scripts or cloud-config automation
- No automatic volume extension, NTP configuration, or network tuning
- You are responsible for all post-boot configuration

However, there is a billing difference. If the target VSI was created from an image that is licensed through IBM Cloud (for example, RHEL or Windows Server), the VSI behaves like a Generic OS instance, but **you may still be paying for the licence**. Check your invoice. To use the licence that you pay for, restore the licensing agent. To bring your own licence instead, create the VSI from a [Generic OS or BYOL image](https://cloud.ibm.com/docs/vpc?topic=vpc-importing-custom-images-vpc).

---

## Remediation Steps

For the steps that restore the agents after migration, go to:

- [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md), for KMS activation and cloudbase-init.
- [Restore RHEL subscriptions on VPC after a RackWare migration](restore-rhel-subscription-after-migration.md), for cloud-init and the three files.
- [Set the Windows time source to IBM Cloud NTP after migration](ntp.md), for the Windows Time service.

---

## Reference

### cloud-init Module Stages (Linux)

cloud-init organises its work into three processing stages, each containing multiple modules:

| Stage | When It Runs | Key Modules |
|---|---|---|
| `cloud_init_modules` | Network stage, after configured networking is up | `migrator`, `seed_random`, `set_hostname`, `update_hostname`, `users_groups`, `ssh`, `write-files`, `growpart`, `resizefs` |
| `cloud_config_modules` | After network is up | `rh_subscription`, `yum-add-repo`, `set_passwords`, `ntp` |
| `cloud_final_modules` | Late boot (final stage) | `scripts_vendor`, `scripts_per_boot`, `scripts_user` |

The `scripts_vendor` module in the final stage is what executes IBM's RHEL activation script from the `/dev/vdb` metadata drive.

### cloudbase-init Plugin List (Windows)

IBM's stock Windows boot volumes include the following plugins in `C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init.conf`:

```ini
plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,
    cloudbaseinit.plugins.windows.ntpclient.NTPClientPlugin,
    cloudbaseinit.plugins.windows.licensing.WindowsLicensingPlugin,
    cloudbaseinit.plugins.windows.extendvolumes.ExtendVolumesPlugin,
```

## Where these come from

| Source | URL |
|---|---|
| cloud-init Documentation | https://cloudinit.readthedocs.io/en/latest/ |
| cloudbase-init Documentation | https://cloudbase-init.readthedocs.io/en/latest/ |
| IBM VPC Docs — Creating a Linux Custom Image | https://cloud.ibm.com/docs/vpc?topic=vpc-create-linux-custom-image |
| IBM VPC Docs — Creating a Windows Custom Image (GitHub) | https://github.com/ibm-cloud-docs/vpc/blob/master/vsi_is_create_windows_custom_image.md |
| IBM VPC BYOL Overview (GitHub) | https://github.com/ibm-cloud-docs/vpc/blob/master/vsi_is_byol_about.md |
| RackWare P2V Migration to IBM Cloud VPC — IBM Blog | No longer online (checked 28 December 2026) |
