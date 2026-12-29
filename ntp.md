# Set the Windows time source to IBM Cloud NTP after migration

A migrated Windows Server may take its time from the local CMOS clock. Check the source, then point Windows Time at the IBM Cloud VPC NTP server.

By the end of this guide you will have:

- Found out which time source the migrated Windows Server uses.
- Confirmed that the server reaches the IBM Cloud NTP server `time.adn.networklayer.com` over UDP port 123.
- Set the server to use that NTP server and checked the result.

![The migrated Windows server sends NTP requests on UDP port 123 to the IBM Cloud NTP server. The security group must allow that traffic out.](images/ntp.drawio.svg)

[Download the diagram](images/ntp.drawio.svg) to open and edit it in draw.io. Bold marks the setting you change. Grey marks what already exists.

1. The Windows Time service on the migrated server, set to a manual peer list that names the IBM Cloud NTP server.

## Before you begin

- A migrated Windows Server VSI on IBM Cloud VPC, and an elevated Command Prompt or PowerShell on it.
- A security group on the VSI that allows outbound UDP port 123.
- For the licensing steps that go with this page, see [Activate Windows Server on IBM Cloud VPC after migration](activate-windows-after-migration.md).

The commands on this page follow Microsoft's documentation. They were not run on a migrated server.

## Terms used in this guide

- **NTP (Network Time Protocol):** the protocol that sets a computer clock from a time server. It uses UDP port 123.
- **Windows Time service (W32Time):** the Windows service that keeps the clock in step with a time source. The `w32tm` command configures and queries it.
- **CMOS clock:** the hardware clock on the motherboard. A virtual server has a virtual copy of it, which drifts and is not a network time source.
- **Manual peer list:** the list of NTP servers that `w32tm` is told to use, set with `/manualpeerlist`.

## Why the time source matters

IBM documents one NTP server for each infrastructure: `time.adn.networklayer.com` for IBM Cloud VPC and `time.service.networklayer.com` for classic infrastructure. IBM Cloud hosts take their time from internal NTP servers that are synchronised to Stratum 1 devices. A migrated disk carries the time settings of the source server. If those settings name a server the VPC cannot reach, the clock drifts.

## Step 1: Check the current time source

The `w32tm /query` command reports the state of the Windows Time service. Run both forms, because `/status` shows the source and `/peers` shows the configured peers and their state.

```cmd
w32tm /query /status
w32tm /query /peers
```

Read the `Source` field. If it shows `Local CMOS Clock`, the server has no network time source. If it shows a name you do not recognise, the server uses a source from the old environment.

## Step 2: Test that the NTP server answers

The `/stripchart` option asks a server for its time offset. `/dataonly` prints numbers without the graph, and `/samples:3` stops after three samples.

```cmd
w32tm /stripchart /computer:time.adn.networklayer.com /dataonly /samples:3
```

Three lines with time offsets mean the server is reachable. A timeout means UDP port 123 is blocked. Check the outbound rules of the security group and the network ACL of the subnet, because NTP uses UDP port 123 as its destination port.

## Step 3: Point Windows Time at IBM Cloud

The `w32tm /config` command sets the manual peer list, tells the client to use only that list (`/syncfromflags:manual`), and notifies the service of the change (`/update`). Restarting the service and forcing a resynchronisation applies it now.

```cmd
w32tm /config /manualpeerlist:"time.adn.networklayer.com" /syncfromflags:manual /update
net stop w32time
net start w32time
w32tm /resync /force
```

## Step 4: Verify the new source

```cmd
w32tm /query /status
```

The `Source` field names `time.adn.networklayer.com`. To read the configured peer list from the registry, run `reg query HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Parameters` and look at the `NtpServer` value.

## If the source does not change

Check these three things in this order.

1. Open the Services console and look at the Windows Time service. Its status must be `Running`.
2. Run `reg query HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Parameters` and read the `Type` value. Microsoft documents `NTP` as the value that uses the servers in `NtpServer`, and `NoSync` as the value that turns synchronisation off. Run the `w32tm /config` command from Step 3 again to set the value, because Microsoft advises against editing these registry values by hand.
3. If a Group Policy sets the NTP client, Microsoft states that W32Time ignores the `NtpServer` registry value. Run `w32tm /query /configuration` to see which settings apply.

## Next steps

To undo the change, run `w32tm /config /syncfromflags:domhier /update` on a domain-joined server, then restart the Windows Time service. Microsoft documents that command for returning a client to the domain hierarchy.

Return to [Fix a server after a RackWare migration to IBM Cloud VPC](index.md) for the other post-migration steps.

## Where these come from

- [Synchronizing app time to the IBM Cloud NTP service](https://cloud.ibm.com/docs/infrastructure-hub?topic=infrastructure-hub-ntp-service-overview), IBM Cloud docs.
- [Windows Time Service Tools and Settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings), Microsoft Learn.
