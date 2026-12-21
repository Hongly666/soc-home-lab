# SOC Home Lab Architecture

An isolated defensive lab on a single laptop. An attacker VM and a target VM sit on a sealed host-only network. I capture the traffic, investigate it from the packets and the host logs, and write each investigation up as a triage note. This is Project 1 of a 9-month plan toward a Tier 1 SOC analyst role.

**Status:** Month 1 (lab build and packet analysis) in progress. Windows Server 2022 (domain controller), Windows 11 and Wazuh are planned, not built yet.

## What the lab does

- Keeps attack practice off my home network and off the internet.
- Gives me two machines to attack and defend: Kali (attacker) and an Ubuntu server (target).
- Lets me capture all lab traffic with Wireshark on the host.
- Produces written triage notes, so each exercise ends in a documented decision.

## Host

| Item | Value |
|---|---|
| Laptop | Lenovo Legion 5 Gen 9 |
| CPU / RAM | Intel i9 / 32 GB |
| Storage | Two 512 GB NVMe drives. C: for Windows and daily use, D: for lab VMs, ISOs and captures |
| Host OS | Windows 11 |
| Hypervisor | VMware Workstation Pro <<FILL: version from Help > About>> |
| Sensor | Wireshark on the host's VMnet2 adapter |

## Network design

![Lab network diagram](images/lab-network.svg)

If the diagram does not render, see `images/lab-network.png`.

| Setting | Value |
|---|---|
| Virtual network | VMnet2 |
| Type | Host-only |
| Subnet | 192.168.50.0/24 |
| DHCP | Off. Every machine has a static IP |
| Host adapter | 192.168.50.1 |
| Default gateway | None. No internet by design |
| NAT | Temporary only, added to patch a VM and removed afterwards |

## Machines

| Machine | Role | OS | IP | Resources | Status |
|---|---|---|---|---|---|
| Host | Sensor and hypervisor | Windows 11 | 192.168.50.1 | n/a | Built |
| Kali | Attacker | Kali Linux (kernel 6.18.12) | 192.168.50.20 | <<FILL: vCPU / RAM>> | Built |
| wazuh-srv | Target now, SIEM later | Ubuntu Server 22.04.5 LTS | 192.168.50.10 | <<FILL: vCPU / RAM>>, 80 GB thin disk | Built |
| Windows Server 2022 | Domain controller | Windows Server 2022 | to be assigned | planned | Month 2 |
| Windows 11 | Endpoint | Windows 11 | to be assigned | planned | Month 2 |
| Wazuh + Sysmon | SIEM and endpoint telemetry | on wazuh-srv | n/a | planned | Month 3 |

ISOs were checked against SHA-256 hashes. See [hashes.md](hashes.md). The ISOs themselves are not in this repo.

## How it was built

1. **Create the network.** In the VMware Virtual Network Editor, add VMnet2 as Host-only, subnet 192.168.50.0 with mask 255.255.255.0, DHCP off, host virtual adapter connected.
2. **Patch while the VM still has internet.** On a temporary NAT adapter: `sudo apt update && sudo apt full-upgrade -y`, reboot, then take the snapshot `<vm>-base-patched`.
3. **Isolate.** Remove the NAT adapter (remove it, do not just disconnect it) and set the remaining adapter to Custom: VMnet2.
4. **Kali static IP.**
   ```
   sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.50.20/24
   sudo nmcli con up "Wired connection 1"
   ```
5. **Ubuntu static IP** in `/etc/netplan/01-lab.yaml`:
   ```yaml
   network:
     version: 2
     ethernets:
       ens33:
         dhcp4: false
         addresses: [192.168.50.10/24]
   ```
   Cloud-init kept rewriting the old generated file, so I disabled its network management and moved that file out of `/etc/netplan/` (see the troubleshooting log). <<FILL: say whether you also created /etc/cloud/cloud-init.disabled>>
6. **Host firewall rule.** The host adapter sits in the Public profile, which blocks inbound ping. One narrow rule allows only ICMP echo from the lab subnet on that adapter (check the adapter name with `Get-NetAdapter`):
   ```powershell
   New-NetFirewallRule -DisplayName "Lab: Allow ICMPv4 Echo from VMnet2" `
     -Direction Inbound -Protocol ICMPv4 -IcmpType 8 `
     -RemoteAddress 192.168.50.0/24 -InterfaceAlias "VMware Network Adapter VMnet2" `
     -Action Allow -Profile Public
   ```
7. **Verify isolation.** Ping to the host works. `ping 8.8.8.8` fails. `sudo apt update` fails. `ip route` shows no default route.
8. **Snapshot** `<vm>-lab-ready`.

## Snapshot and storage policy

- At most 2 snapshots per VM. Old ones are deleted on Sundays.
- Disks are thin provisioned, and all VMs live on D:.
- Patch first, isolate second. A snapshot is taken only after a change has survived a reboot.

## Security notes

- Host-only isolates the lab from the internet and my home network. It does not isolate the lab from the host. The adapter 192.168.50.1 is a door into the laptop, so the host firewall stays on and the only rule I added allows ping from the lab subnet.
- No credentials are stored in this repo. Screenshots are cropped to the tool window.

## Investigations

| Note | What happened | Result |
|---|---|---|
| [triage-01-port-scan.md](triage-01-port-scan.md) | SYN scan of ports 1 to 1000 from Kali against wazuh-srv | True positive, authorized. T1046 |
| [triage-02-multi-stage-activity.md](triage-02-multi-stage-activity.md) | Host sweep, SYN scan, failed SSH logins and an HTTP request from one source | Would escalate if the source were unknown. T1018, T1046, T1110.001 |

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| Ubuntu install stalled for 30+ minutes | The regional mirror delivered 12.1 kB/s, versus 95.4 kB/s from archive.ubuntu.com | Changed only the mirror. The download then ran near 113 Mbps |
| Kali could not ping the host (100% packet loss) | The host firewall's Public profile drops inbound ping | Added the scoped ICMP rule above |
| `netplan apply` rejected my config | Inconsistent YAML indentation, so the static IP was never applied | Aligned the lines and verified with `ip a` |
| Static IP vanished after a reboot | Cloud-init regenerated its own netplan file with DHCP and an invalid key | Disabled cloud-init network config, moved the generated file out, kept `01-lab.yaml`, and confirmed over three reboots |
| "VT-x/EPT not supported" popup | The VM requested nested virtualization that the host could not provide | Unticked the option in the VM's processor settings |

## What I learned

- Check what a number includes before trusting it. My first scan count included an unrelated request, and my first duration included my own typing time.
- "Did it happen?" and "is it malicious?" are two separate questions.
- One successful reboot does not prove a config persists.
- Host logs can miss activity that the network capture shows, so a SOC needs both views.

## Limits

- The lab is small and quiet, so thresholds that look good here may be too sensitive on a real network.
- The sensor sits on one host adapter, which only sees traffic on VMnet2.

## Roadmap

- Month 2: Windows Server 2022 domain controller, Windows 11, and critical Windows event IDs.
- Month 3: Wazuh and Sysmon on the lab.
- Month 4: Atomic Red Team simulations and custom detection rules.

## Repository layout

```
README.md
network-plan.md
hashes.md
triage-01-port-scan.md
triage-02-multi-stage-activity.md
images/
```
