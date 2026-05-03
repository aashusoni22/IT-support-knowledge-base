# TCP/IP fundamentals reference

A quick-lookup reference for IP addressing, subnetting, ports, and the protocol stack — written for service desk agents who need the basics fast.

## OSI vs TCP/IP model (quick map)

| OSI Layer | TCP/IP Layer | Examples |
|-----------|-------------|---------|
| 7 — Application | Application | HTTP, HTTPS, DNS, SMTP, SSH |
| 6 — Presentation | Application | TLS, SSL |
| 5 — Session | Application | NetBIOS, RPC |
| 4 — Transport | Transport | TCP, UDP |
| 3 — Network | Internet | IP, ICMP, routing |
| 2 — Data Link | Link | Ethernet, Wi-Fi, MAC |
| 1 — Physical | Link | Cables, radio waves |

When troubleshooting, work bottom-up: confirm physical, then link, then network, then application.

## IPv4 addressing

**Format:** Four octets, 0–255 each. e.g., `192.168.1.45`.

**Private ranges (not routable on the internet):**

| Range | Subnet | Common use |
|-------|--------|-----------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Large enterprise |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Mid-size networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Home / small office |
| 169.254.0.0 – 169.254.255.255 | 169.254.0.0/16 | APIPA (link-local, indicates DHCP failure) |
| 127.0.0.0 – 127.255.255.255 | 127.0.0.0/8 | Loopback (always points to local machine) |

## CIDR / subnet mask quick reference

| CIDR | Subnet mask | Hosts |
|------|------------|-------|
| /30 | 255.255.255.252 | 2 |
| /29 | 255.255.255.248 | 6 |
| /28 | 255.255.255.240 | 14 |
| /27 | 255.255.255.224 | 30 |
| /26 | 255.255.255.192 | 62 |
| /25 | 255.255.255.128 | 126 |
| /24 | 255.255.255.0 | 254 |
| /23 | 255.255.254.0 | 510 |
| /22 | 255.255.252.0 | 1,022 |
| /16 | 255.255.0.0 | 65,534 |
| /8 | 255.0.0.0 | 16,777,214 |

Useful for confirming whether two devices are on the same subnet (and can communicate without routing).

## Common ports

| Port | Protocol | Service |
|------|---------|---------|
| 20, 21 | TCP | FTP |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet (insecure, rarely used) |
| 25 | TCP | SMTP (mail submission, server-to-server) |
| 53 | TCP/UDP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 88 | TCP/UDP | Kerberos |
| 110 | TCP | POP3 |
| 123 | UDP | NTP (time sync) |
| 135 | TCP | Microsoft RPC |
| 137, 138, 139 | TCP/UDP | NetBIOS |
| 143 | TCP | IMAP |
| 161, 162 | UDP | SNMP |
| 389 | TCP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB (Windows file sharing) |
| 465, 587 | TCP | SMTP over TLS / Submission |
| 514 | UDP | Syslog |
| 587 | TCP | SMTP submission |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |
| 1433 | TCP | Microsoft SQL Server |
| 1701 | UDP | L2TP VPN |
| 1723 | TCP | PPTP VPN |
| 3268, 3269 | TCP | Global Catalog (LDAP / LDAPS) |
| 3389 | TCP | RDP (Remote Desktop) |
| 5060, 5061 | TCP/UDP | SIP (VoIP) |
| 5900 | TCP | VNC |
| 8080, 8443 | TCP | Common alternate HTTP/HTTPS |

## TCP vs UDP

| Aspect | TCP | UDP |
|--------|-----|-----|
| Connection | Connection-oriented (three-way handshake) | Connectionless |
| Reliability | Guaranteed delivery, ordered | Best-effort, no guarantee |
| Speed | Slower (overhead) | Faster |
| Use cases | Web, email, file transfer | DNS, VoIP, video streaming, gaming |

## Useful commands

### Check IP configuration

| OS | Command |
|----|---------|
| Windows | `ipconfig /all` |
| macOS | `ifconfig` or `ipconfig getifaddr en0` |
| Linux | `ip addr show` |

### Test connectivity

```
ping <host>             # Basic reachability
ping -t <host>          # Continuous (Windows)
ping -c 4 <host>        # 4 pings then stop (macOS/Linux)
```

### Trace path

```
tracert <host>          # Windows
traceroute <host>       # macOS/Linux
```

Identifies where packets get dropped along the route.

### Test specific port

**Windows (PowerShell):**
```
Test-NetConnection -ComputerName <host> -Port <port>
```

**macOS / Linux:**
```
nc -zv <host> <port>
```

### View routing table

```
route print             # Windows
netstat -rn             # macOS/Linux
ip route                # Linux (modern)
```

### View active connections

```
netstat -ano            # Windows (PID column)
netstat -an             # macOS/Linux
ss -tunap               # Linux (modern replacement)
```

### ARP table (IP-to-MAC mapping)

```
arp -a
```

## Common diagnostic patterns

### Can ping IP, can't ping hostname → DNS issue
See [DNS resolution issues](./dns.md).

### No IP / 169.254.x.x → DHCP issue
See [DHCP troubleshooting](./dhcp.md).

### Ping IP works locally, fails to gateway → Routing issue or default gateway misconfigured

### Ping gateway works, internet doesn't → Issue beyond local router (ISP, upstream)

### High latency (>100ms) on local pings → Wi-Fi or congestion problem

### Packet loss in tracert → Identify which hop is dropping; if the user-facing hop has loss, escalate accordingly

## Related guides

- [DNS resolution issues](./dns.md)
- [DHCP troubleshooting](./dhcp.md)
- [VPN configuration and issues](./vpn.md)
- [Wi-Fi diagnostics](./wifi.md)
