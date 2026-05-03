# DNS resolution issues

## Symptom

- Websites fail to load with "server not found" or "DNS_PROBE_FINISHED"
- Some sites work, others don't
- IP addresses work but domain names don't (e.g., `8.8.8.8` works, `google.com` doesn't)
- Email clients fail with "cannot resolve host"
- Internal corporate resources unreachable while external sites work
- Slow web browsing despite good speed test results

## Quick triage: is it actually DNS?

Test from terminal:

```
ping 8.8.8.8       # Tests raw IP connectivity
ping google.com    # Tests DNS + connectivity
nslookup google.com
```

| ping IP | ping domain | Diagnosis |
|---------|-------------|-----------|
| ✅ | ✅ | Not a connectivity issue at all |
| ✅ | ❌ | DNS issue — proceed with this guide |
| ❌ | ❌ | Network connectivity issue, not DNS |

## Likely causes

1. Local DNS cache poisoned with bad records
2. DNS server unreachable or misconfigured
3. ISP DNS server temporarily failing
4. Hosts file blocking or redirecting domains
5. VPN DNS leak or split-tunnel misconfiguration
6. Router DNS settings overridden
7. Captive portal not authenticated

## Resolution steps

### Step 1: Flush DNS cache [T1]

**Windows:**
```
ipconfig /flushdns
```

**macOS:**
```
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

**Linux (systemd-resolved):**
```
sudo systemd-resolve --flush-caches
```

### Step 2: Test with a different DNS server [T1]

Override the system DNS to a public resolver:

**Windows:**
1. **Control Panel** → **Network and Sharing Center** → adapter → **Properties**
2. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**
3. **Use the following DNS server addresses**:
   - Preferred: `1.1.1.1`
   - Alternate: `8.8.8.8`

**macOS:**
1. **System Settings** → **Network** → interface → **Details** → **DNS**
2. Add `1.1.1.1` and `8.8.8.8`

If the site loads with public DNS, the original (ISP/corporate) DNS server is the issue.

### Step 3: Check the hosts file [T1]

A modified hosts file can override DNS for specific domains.

**Windows:** `C:\Windows\System32\drivers\etc\hosts`

**macOS / Linux:** `/etc/hosts`

Open with admin/sudo permissions. Look for entries pointing the affected domain to a wrong IP. Comment out (`#`) any suspicious lines.

### Step 4: Verify DNS server reachability [T1]

```
nslookup google.com 1.1.1.1
```

Replace `1.1.1.1` with the configured DNS server. If this fails but `nslookup google.com 8.8.8.8` works, the configured DNS server is the problem.

### Step 5: Check for DNS leak through VPN [T1]

If on a VPN:

- Visit **dnsleaktest.com** — should show only the VPN provider's DNS servers
- If your ISP's DNS appears, there's a leak — usually fixed by enabling **Block DNS leaks** or **DNS over VPN** in VPN client settings

For corporate VPNs with split tunneling, internal domains may not resolve unless DNS is properly configured to send corporate traffic through the VPN's internal DNS.

### Step 6: Verify router DNS settings [T1]

If multiple devices on the same network have DNS issues:

1. Sign in to the router admin page (typically `192.168.1.1` or `192.168.0.1`)
2. Check **WAN** or **Internet** settings → DNS configuration
3. Either let it use ISP DNS (auto) or set explicitly to `1.1.1.1`, `1.0.0.1`, `8.8.8.8`, `8.8.4.4`

### Step 7: Specific record diagnosis [T1/T2]

When a single domain fails:

```
nslookup -type=A example.com
nslookup -type=MX example.com
nslookup -type=CNAME example.com
```

Or with `dig` (Linux/macOS, more detailed):

```
dig example.com
dig +trace example.com
```

`+trace` walks the DNS query from root servers down — useful for diagnosing stale records or propagation issues.

### Step 8: Restart DNS Client service (Windows) [T1]

```
net stop dnscache
net start dnscache
```

### Step 9: Check IPv6 [T1]

Some networks have broken IPv6 DNS configurations causing slow timeouts before falling back to IPv4. Test by disabling IPv6 temporarily:

**Windows:** adapter properties → uncheck **Internet Protocol Version 6**.
**macOS:** `networksetup -setv6off Wi-Fi` (re-enable with `-setv6automatic`).

If browsing improves dramatically, the network has an IPv6 misconfiguration to escalate.

## Escalation criteria

Escalate to **[T2]** if:
- Public DNS works but corporate DNS fails (suggests internal DNS server issue)
- DNS works for some users on the same network but not others
- Specific subdomain fails consistently across multiple resolvers

Escalate to **[ENG] / network team** if:
- Internal DNS server unreachable or returning incorrect records
- Active Directory DNS issues affecting domain authentication
- Suspected DNS poisoning or security incident
- Router/firewall blocking outbound DNS (port 53)

## Preventive notes

- Document standard corporate DNS servers and fallbacks
- For remote workers, ensure VPN client routes all DNS through corporate resolvers when connected
- Monitor DNS server health proactively rather than reactively

## Related guides

- [DHCP troubleshooting](./dhcp.md)
- [VPN configuration and issues](./vpn.md)
- [TCP/IP fundamentals reference](./tcpip-reference.md)
