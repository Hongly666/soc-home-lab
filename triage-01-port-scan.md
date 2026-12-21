# Triage 01: TCP SYN port scan against wazuh-srv

| | |
|---|---|
| Capture date (UTC) | 2026-12-18 |
| Sensor | Wireshark on the host, VMnet2 adapter (sees all lab traffic) |
| Analyst | Me, lab exercise (Week 1, Day 4) |
| Capture file | Kept locally in the lab, not committed to this repo |

## Summary

During a lab exercise I captured two events on the isolated lab network. First, Kali fetched one file from a test web server on Ubuntu (port 8080). About 27 seconds later, Kali ran a SYN scan of ports 1 to 1000 against the same Ubuntu host. This note triages the scan. The scan is a true positive and authorized, because I ran it myself from a lab machine. The web request is normal test traffic and is listed only because it shares the capture.

## Source / destination

| Role | Host | IP |
|---|---|---|
| Source | Kali (attacker VM) | 192.168.50.20 |
| Destination | Ubuntu Server `wazuh-srv` | 192.168.50.10 |

## Timeline (UTC)

| Event | Start | Duration |
|---|---|---|
| 1. HTTP request to port 8080 (benign test traffic) | 06:51:31.577 | under 1 s |
| 2. SYN scan, ports 1 to 1000 (the detection) | 06:51:58.777 | about 0.04 s (ends 06:51:58.817) |

Times are UTC. Wireshark showed the first scan probe at 13:51:58.777 in local time (UTC+7), which is 06:51:58.777 UTC. The other times are the capture start (06:50:59.776 UTC) plus the packet offsets. The gap between the two events, about 27 s, is the time I spent typing the next command.

## Evidence

Filters and counts, scan only (Event 2):

| Filter | Count | What it shows |
|---|---|---|
| `ip.src==192.168.50.20 && tcp.flags.syn==1 && tcp.flags.ack==0 && tcp.dstport<=1000` | 1000 | One SYN probe per port, 1 to 1000 |
| `ip.src==192.168.50.10 && tcp.flags.reset==1` | 999 | Closed ports answered with RST |
| `ip.src==192.168.50.10 && tcp.flags.syn==1 && tcp.flags.ack==1 && tcp.srcport<=1000` | 1 | Port 22 (SSH) is open |

999 closed + 1 open = 1000 ports, which matches the 1000 probes.

Event 1 (web request): `tcp.port == 8080` gave 12 packets, and `http.request` gave 1.

The same filter without `tcp.dstport<=1000` shows 1001 SYNs. The extra one is the TCP handshake of the web request, so I excluded it from the scan count.

### Why this looks like a tool and not a person

- Every probe uses the same source port (60672) while the destination port changes.
- The destination ports come in random order (952, 128, 610, 145, 232, 433, 9...).
- 1000 probes in about 0.04 s (59.000942 s to 59.040727 s into the capture), far faster than a person or a normal client.
- When port 22 answered with SYN+ACK, Kali replied with RST instead of ACK. The handshake was never completed (a half-open scan).

### What the scan found

Port 22 (SSH) is open. The listener list on Ubuntu (`ss -tln`) agrees: SSH listens on all interfaces. Port 53 also listens, but only on loopback, so Kali cannot reach it. Port 8080 (my test web server) is outside the scanned range, so the scan did not see it. A scan only reports what is reachable inside the range it covers.

### Screenshots

![Web request, then the start of the scan](images/triage-01-curl-then-scan-start.png)

![Scan probes: same source port, random destination order](images/triage-01-scan-probes.png)

![Last scan probe](images/triage-01-last-probe.png)

## ATT&CK

| Tactic | Technique |
|---|---|
| Discovery (TA0007) | [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |

## Verdict

**True positive, authorized activity (benign).**

- The detection is real: one source sent 1000 SYN probes to one host in about 0.04 s, in random port order, from one source port, and reset the connection that answered.
- It is authorized because the source is my own Kali VM, which is listed in `network-plan.md`, and the timing matches a command I ran during this exercise.
- Command history on Kali: **Output of `history | grep -E 'nmap|curl'`:**

```text
1994  sudo nmap -sn 192.168.50.1
1995  sudo nmap -sn 192.168.50.77
2001  history | grep -E 'nmap|curl'
2004  sudo nmap -sn 192.168.50.0/24
2005  sudo nmap -sS -p 1-1000 192.168.50.10
2007  curl http://192.168.50.10:8080/test.txt
```


What would change the verdict to suspicious or malicious:

- The source IP is not in the asset list.
- The same pattern hits several hosts, or repeats.
- It happens outside normal hours, or from a machine with no reason to scan.
- SSH login attempts from the same source follow the scan.

## Next actions

1. Confirm authorization against the asset list and the command history above.
2. Check what the host recorded about the scan on Ubuntu. A SYN scan resets before the handshake completes, so sshd may log nothing. Result: **Output of `sudo grep 192.168.50.20 /var/log/auth.log`:**

```text
Dec 20 07:46:20 wazuh-srv sudo: lee : TTY=tty1 ; PWD=/home/lee ; USER=root ; COMMAND=/usr/bin/grep 192.168.50.20 /var/log/auth.log
Dec 20 07:52:21 wazuh-srv sshd[1263]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.50.20 user=lee
Dec 20 07:52:23 wazuh-srv sshd[1263]: Failed password for lee from 192.168.50.20 port 40124 ssh2
Dec 20 07:52:34 wazuh-srv sshd[1263]: message repeated 2 times: [ Failed password for lee from 192.168.50.20 port 40124 ssh2]
Dec 20 07:52:36 wazuh-srv sshd[1263]: Connection closed by authenticating user lee 192.168.50.20 port 40124 [preauth]
Dec 20 07:52:36 wazuh-srv sshd[1263]: PAM 2 more authentication failures; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.50.20 user=lee
Dec 20 07:52:45 wazuh-srv sshd[1265]: Accepted password for lee from 192.168.50.20 port 53088 ssh2
Dec 20 07:52:56 wazuh-srv sshd[1321]: Received disconnect from 192.168.50.20 port 53088:11: disconnected by user
Dec 20 07:52:56 wazuh-srv sshd[1321]: Disconnected from user lee 192.168.50.20 port 53088
Dec 21 07:38:37 wazuh-srv sudo: lee : TTY=tty1 ; PWD=/home/lee ; USER=root ; COMMAND=/usr/bin/grep 192.168.50.20 /var/log/auth.log
```
3. Confirm SSH on port 22 is supposed to be reachable on this host.
4. Detection idea, untested: alert when one source sends SYN packets to many distinct ports on one host in a short window (for example 100 ports in 10 seconds), grouped by source IP. The threshold is a starting point and needs tuning against normal traffic.
5. Week 3 of the plan: repeat this scan with Suricata running and check whether it raises an alert.

## Limits

- This is a quiet, isolated lab network, so a threshold that works here may be too sensitive or too loose on a real one.
- The sensor sits on the host's VMnet2 adapter. A real network needs a tap or span port in the right place.
- I only measured one scan with one nmap setting.

## What I learned

- Check what a number includes before trusting it. My first count was 1001 because the web request was in it, and my first duration was 27 s because it included my own typing time.
- Two separate questions: did it happen (true positive), and is it malicious? Here the answers are yes and no, and the second one needs evidence, not "I expected it".
