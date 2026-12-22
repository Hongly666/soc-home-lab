# Baseline 01: DNS and TLS 1.3 (lab)

## Date and time (UTC)

2026-12-22

| Time | Packet | Event |
|---|---|---|
| 07:35:31.640692 | 30 | DNS query |
| 07:35:31.640996 | 31 | DNS response |
| 07:42:36.766564 | 731 | TLS Client Hello |
| 07:42:36.774089 | 733 | TLS Server Hello |

## Hosts

- Client: 192.168.50.20 (Kali)
- Server: 192.168.50.10 (wazuh-srv, Ubuntu)

## DNS

- Query name: web.home.arpa
- Type: A
- Transport: UDP
- Answer: 192.168.50.10

## TLS

- Version: TLS 1.3
- SNI: web.home.arpa (readable in the Client Hello)
- Certificate visible: No. It is sent encrypted, and Wireshark shows it as Application Data.

## Expected admin traffic

SSH from 192.168.50.1 (Windows host) to 192.168.50.10 (TCP 22) during setup.
The test itself is one DNS lookup and one TLS session from Kali.

## What would make this suspicious

- Repeated TXT queries or high-entropy query names
- Bursts of NXDOMAIN responses
- SNI that does not match the destination IP
- Unexpected external IPs
- Unencrypted fallback (HTTP where HTTPS is expected)

## Limits

Lab traffic only, with a self-signed certificate. Real networks have far more background noise.
