# Baseline 02: ARP and TCP handshake (lab)

## Date and time (UTC)

2026-12-23. Two separate captures: port 443 at 06:58, port 8443 at 07:54.

## Hosts

| Host | IP | MAC |
|---|---|---|
| Kali (client) | 192.168.50.20 | 00:0c:29:3f:94:d5 |
| wazuh-srv (server) | 192.168.50.10 | 00:0c:29:9b:71:81 |

## ARP

- Initial lookup (06:58:26.653893): Kali asks by broadcast for 192.168.50.10. Ubuntu replies by unicast.
- Later cache check (06:58:31.687802): Ubuntu asks Kali's MAC directly (unicast) about 192.168.50.20, and Kali replies.

## Open port (443)

Client port 41734. Sequence and ACK numbers are relative.

| Time | Direction | Flags | Seq | Ack |
|---|---|---|---|---|
| 06:58:26.654264 | Kali to server | SYN | 0 | - |
| 06:58:26.654562 | Server to Kali | SYN, ACK | 0 | 1 |
| 06:58:26.654825 | Kali to server | ACK | 1 | 1 |

- Close: FIN, ACK from each side, then a final ACK from each side (06:58:26.659222 to .659313).
- The Client Hello is split over two packets (1448 + 251 bytes). The server ACKs 1700.

## Closed port (8443)

Client port 44740.

- 07:54:13.727483: Kali sends SYN (Seq 0).
- 07:54:13.727849: Server replies RST, ACK (Ack 1).
- No handshake and no Client Hello.
- No ARP lookup came before the SYN. The MAC was most likely already cached.

## What would make this suspicious

- One source sending SYNs to many ports on a host in a short time, with mostly RST replies or no reply.
- One source trying the same port on many hosts.
- ATT&CK: T1046 (Network Service Discovery).

A single RST on its own is normal, for example when a service is stopped.

## Limits

Small lab with two hosts and no background traffic.
