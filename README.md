# Task 1: Scan Your Local Network for Open Ports

## Objective
Discover open ports on devices in my local network to understand network exposure.

## Tools Used
- Nmap 7.99
- Wireshark
- Kali Linux running in VirtualBox (bridged adapter)

## Network Details
- My IP (Kali VM): 10.141.171.204/24 on eth0
- Range scanned: 10.141.171.0/24
- Default gateway: 10.141.171.86 (confirmed with `ip route`)

## Commands Used
```
ip a
ip route
sudo nmap -sS 10.141.171.0/24 -oN scan_results.txt
sudo nmap -sS -sV -p 53 10.141.171.86 -oN version_scan.txt
sudo nmap -sS -p 1-100 10.141.171.86      (run while capturing in Wireshark)
```
`-sS` is a TCP SYN (half-open) scan. Result of the main scan: 256 IP addresses scanned, 3 hosts up, 215.70 seconds.

## Results
| IP | Open Port | Service | Notes |
|---|---|---|---|
| 10.141.171.86 | 53/tcp | DNS (dnsmasq 2.51) | Default gateway, 999 other ports closed |
| 10.141.171.121 | none | n/a | All 1000 ports filtered (firewall dropping packets) |
| 10.141.171.204 | none | n/a | My Kali VM, all 1000 ports filtered |

## Service Research
Port 53 is DNS, which resolves domain names to IP addresses. Version detection identified it as
**dnsmasq 2.51**, a lightweight DNS/DHCP forwarder commonly built into routers and mobile hotspots.

## Security Risks
- dnsmasq 2.51 is very old (around 2010). Later versions fixed several vulnerabilities, for example
  CVE-2017-14491 and the 2021 "DNSpooq" set, including memory corruption and DNS cache poisoning issues.
- The version comes from the service banner. Vendors sometimes backport fixes without changing it,
  so real exposure may differ. I did not attempt any exploitation.
- Exposure is limited to devices on the same local network.
- Hosts with all ports filtered show a firewall silently dropping unsolicited traffic, which is good practice.

## Mitigations
- Update the gateway firmware/OS so dnsmasq is patched.
- Use a strong WPA2/WPA3 password to limit who can join the network.
- Restrict DNS to local clients and disable zone transfers.
- Keep host firewalls enabled and close unused ports and services.

## Wireshark Analysis
I captured traffic on eth0 while running a SYN scan against the gateway.
- Closed ports reply with RST/ACK.
- Open ports reply with SYN/ACK and Nmap answers with RST, so the handshake is never completed.

## Files
- `scan_results.txt`: Nmap SYN scan of 10.141.171.0/24
- `version_scan.txt`: service version scan of the gateway
## Key Concepts
- **Port scanning:** probing a host to find which ports are open, closed or filtered.
- **TCP SYN scan (`-sS`):** sends a SYN packet and reads the reply. SYN/ACK means open, RST means closed, and no reply means filtered. Nmap then sends RST, so the handshake is never completed (a "half-open" scan).
- **IP ranges:** a CIDR range such as `10.141.171.0/24` covers 256 addresses (the first 24 bits identify the network, the last 8 identify devices).
- **Network reconnaissance:** collecting information about a network (live hosts, open ports, services) before assessing its security.
- **Open ports:** ports where a service is listening for connections. Each one is a possible entry point and should only be open if needed.
- **Network security basics:** close unused ports, keep software patched, use firewalls and strong credentials, and prefer encrypted protocols.
