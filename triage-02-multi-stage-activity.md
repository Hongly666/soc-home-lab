# Triage Note: Multi-Stage Activity on VMnet2

**Incident ID:** TRIAGE-02  
**Date (UTC):** 2026-12-20 21:50:20.525766500  
**Analyst:** [Your Name]  
**Environment:** Isolated VMnet2 Lab (192.168.50.0/24)

---

## 1. Summary
A single host on the VMnet2 subnet ran a host sweep, a TCP SYN scan, two rounds of failed SSH logins, and an HTTP request against the Ubuntu target. All activity came from one source IP over a short window. No successful authentication was observed.

## 2. Source & Targets
* **Source IP:** Kali IP, e.g., 192.168.50.20
* **Target IP:** Ubuntu IP, 192.168.50.10
* **Other Targeted Hosts/Ports:**
  * Subnet sweep: 192.168.50.0/24 (or 192.168.100.0/24 if kept as written)
  * Open/probed port 22 (SSH) and port 8080 (HTTP)
  * Optional DNS probe: 192.168.50.1 (UDP/53)

## 3. Timeline (UTC)
| Time (UTC) | Event | Details | Wireshark Filter |
| :--- | :--- | :--- | :--- |
| 21:51:41.463154200 | ARP flush / Ping sweep | Discovery requests across subnet | `arp` |
| 21:51:57.731799000 | TCP SYN scan | Ports 1-1000 probed (includes 1 SYN to port 22) | `tcp.flags.syn==1 && tcp.flags.ack==0` |
| 21:52:14.899667400 | SSH session 1 | 3 failed password attempts, disconnect | `tcp.stream eq 1000` |
| 21:52:39.718243100 | SSH session 2 | 3 failed password attempts, disconnect | `tcp.stream eq 1001` |
| 21:53:01.467643100 | HTTP GET | Request for `/test.txt` on port 8080 | `http && tcp.port==8080` |
| 21:54:03.547528200 | DNS query (optional) | Query for `example.com` to `.50.1` | `dns` |

## 4. Evidence (PCAP + Host Logs)
* **Capture file:** `triage-02-multi-stage-activity.pcapng`
* **TCP connections to port 22:** [Total count]
  * Scan probe: stream `4` (single SYN, no banner exchange, part of sequential port sweep)
  * Real SSH sessions: streams `1000` and `1001` (full handshake, `SSH-` banner visible, encrypted payload after key exchange)
* **What I could read in SSH:** Protocol version banners, timing, packet sizes, connection teardown.
* **What I could not read:** Passwords, commands, or decrypted payload.
* **Ubuntu auth.log check (`sudo grep -E "Failed|Invalid" /var/log/auth.log`):**
  * Failed attempts recorded: **[6]**
  * Steps with host log traces: SSH failed logins only.
  * Steps missing from `auth.log`: ARP flush, ping sweep, SYN scan, HTTP fetch (lives in web server logs if enabled), DNS probe.

## 5. MITRE ATT&CK Mapping
* **T1595.002 / T1046** (Active Scanning / Network Service Discovery): Subnet sweep and port 1-1000 SYN scan.
* **T1110.001** (Brute Force: Password Guessing): 6 failed SSH attempts across 2 connections. Closer to low-volume password guessing than a high-rate spray or automated brute force.
* **T1071.001** (Application Layer Protocol: Web Protocols): HTTP GET to port 8080. *(Optional note if treating it as post-scan enumeration.)*

## 6. Disposition & Escalation
* **Verdict:** True Positive (Lab Simulation) / Suspicious if seen in production.
* **If source IP were unknown, escalate?** **Yes.**
* **Why:** An unknown source chaining discovery, port scanning, and repeated failed SSH logins shows clear intent to find and access services. Needs Tier 2/IR review to check asset ownership, firewall rules, and whether any account succeeded elsewhere.
* **Next steps:**
  1. Confirm source IP ownership and asset inventory.
  2. Check other hosts for successful logins from the same source.
  3. Block or isolate source IP if unauthorized.