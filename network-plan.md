# Network Plan

## 1. Why I chose host-only networking

I use host-only networking because it is safer for this lab than bridged or NAT. It gives no direct internet access, but devices in the same subnet can still talk to each other. If a VM is compromised or infected, the risk to devices outside the lab is lower.

A small risk is still a risk. The VMs can talk directly to the host-only adapter on my host, so an attacker or malware could try to reach services on the host through it.

- **NAT** lets a VM reach external networks through the host's connection. It normally blocks unsolicited incoming connections, but an infected VM can still connect out, including to malicious servers.
- **Bridged** puts the VM directly on my home network, like another physical device. If it is compromised, other devices at home could become targets.

## 2. Why I turned off DHCP

I assign a fixed IP to each machine, so I can tell which machine made the traffic in Wireshark, PCAP files and logs. For example, an address ending in .20 is Kali. DHCP does not necessarily change addresses every time, but static IPs make this easier.

The downside is that I must configure every new VM by hand (IP address, subnet mask and other settings) and make sure its IP does not conflict with another device.

## 3. Why I chose a specific firewall rule

My host-only adapter uses the **Public** network profile. Instead of opening up a whole profile, I added one narrow rule that limits three things:

1. **Protocol:** ICMPv4 Echo Request (ping) only
2. **Source:** 192.168.50.0/24
3. **Adapter:** the host-only (VMnet2) adapter on my Windows host

This allows only the traffic I need.

## 4. What the .1 address exposes

192.168.50.1 is the host-only adapter on my Windows host. It is not a gateway, because my lab has none.

Kali and other VMs can try to talk to the host through this address. They can ping it, or try to connect to services that listen on that interface if the firewall permits it. So the host is still a potential target if a VM is compromised.

## 5. What the ping problem taught me

Communication can fail even when two devices use the same virtual network and subnet. Firewall settings and network profiles also matter. In my lab, the host-only adapter was in the Public profile, and the firewall blocked the ping.

Next time I will check the profile first:

```powershell
Get-NetConnectionProfile
```

## 6. IP address plan

Subnet: 192.168.50.0/24 (VMnet2, DHCP off, no default gateway)

| IP | Device | Role |
|---|---|---|
| 192.168.50.1 | Windows host, VMnet2 adapter | Sensor (Wireshark), not a gateway |
| 192.168.50.10 | wazuh-srv (Ubuntu Server) | Target, lab DNS and HTTPS test server, Wazuh later |
| 192.168.50.20 | Kali Linux | Attacker and test client |

The addresses are fixed, unique and easy to remember.
