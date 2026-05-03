# DHCP troubleshooting

## Symptom

- Computer connected to network but no internet
- IP address shows `169.254.x.x` (APIPA — Automatic Private IP Addressing)
- "Limited or no connectivity" warning
- IP address looks valid but conflicts with another device
- DHCP lease expires and renewal fails
- New devices on the network can't get an address while existing devices work

## What DHCP does (quick reference)

DHCP automatically assigns IP addresses, subnet masks, default gateways, and DNS servers to devices joining a network. The 4-step process:

1. **Discover** — client broadcasts looking for a DHCP server
2. **Offer** — server offers an IP
3. **Request** — client formally requests the offered IP
4. **Acknowledge** — server confirms; lease is active

Failures at any of these steps result in no IP or APIPA fallback.

## Likely causes

1. DHCP server unreachable (server down, port blocked, VLAN misconfigured)
2. DHCP scope exhausted (no available addresses to lease)
3. Network cable / Wi-Fi connectivity issue blocking DHCP packets
4. IP address conflict (static IP on the network matches a DHCP-assigned one)
5. Rogue DHCP server on the network handing out wrong addresses
6. MAC address filtering blocking the client
7. Switch port misconfiguration (wrong VLAN, port disabled)

## Resolution steps

### Step 1: Verify symptom [T1]

Check current IP configuration.

**Windows:**
```
ipconfig /all
```

**macOS / Linux:**
```
ifconfig
ipconfig getpacket en0    # macOS only — shows DHCP packet details
```

Look for:
- IP starting with `169.254` → DHCP failed (APIPA)
- No IP at all → physical connection issue
- Valid IP but no gateway → partial DHCP success

### Step 2: Release and renew the lease [T1]

**Windows:**
```
ipconfig /release
ipconfig /renew
```

**macOS:**
1. **System Settings** → **Network** → interface → **Details** → **TCP/IP** → **Renew DHCP Lease**

Or:

```
sudo ipconfig set en0 BOOTP
sudo ipconfig set en0 DHCP
```

**Linux:**
```
sudo dhclient -r
sudo dhclient
```

### Step 3: Test physical connectivity [T1]

For wired:
- Try a different cable
- Try a different switch port (some switches disable ports after errors)
- Confirm port LEDs are active

For wireless:
- Check signal strength
- Confirm the network is broadcasting (not just remembered)
- Try forgetting and rejoining

### Step 4: Check for IP conflict [T1]

```
arp -a
```

Look for duplicate IPs (same IP listed twice) or a MAC address that doesn't match expectations.

To force-detect a conflict, ping the assigned IP from another device while the affected device is offline. If you get a reply, another device is using that IP.

### Step 5: Restart networking stack [T1]

**Windows:**
```
netsh winsock reset
netsh int ip reset
ipconfig /flushdns
```

Restart required after `winsock reset`.

**macOS:** restart the Mac, or re-add the interface in Network preferences.

### Step 6: Verify DHCP server reachability [T1]

If the user is on a corporate network and you have visibility:

- Confirm the DHCP server is online
- Check the scope — is it exhausted?
- Look at the DHCP server logs for the client's MAC address — was a request received?

For self-managed networks (home/SMB), check the router's DHCP status page.

### Step 7: Static fallback (temporary) [T1]

If DHCP can't be fixed immediately and the user needs network access:

1. Get the network's gateway, subnet mask, and DNS from another working device
2. Pick an IP outside the DHCP scope (or one known to be unused)
3. Configure manually as a temporary workaround
4. **Document this and remove the static config once DHCP is fixed** — static IPs left in place cause future conflicts

### Step 8: Check for rogue DHCP server [T2]

Rogue DHCP servers (often a misconfigured router plugged into a corporate network) hand out wrong addresses. Symptoms:

- Some users get correct IPs, others get wildly different ranges
- IPs come from an unexpected subnet
- DNS pointing to unfamiliar servers

**Windows tool:** `dhcploc.exe` (older Resource Kit utility) or PowerShell scripts to detect DHCP offers on the wire.

Modern enterprise switches support DHCP snooping to block rogue servers — coordinate with network team if suspected.

### Step 9: Check switch port configuration [T2]

For wired devices on managed switches:

- Confirm the port isn't err-disabled
- Confirm the correct VLAN assignment
- Confirm port security isn't blocking the device's MAC

These usually require network admin access.

## Escalation criteria

Escalate to **[T2]** if:
- DHCP works for other devices on the same network/VLAN but not this one
- Issue affects multiple users in the same area
- Suspected rogue DHCP or scope exhaustion

Escalate to **[ENG] / network team** if:
- DHCP server itself is misbehaving
- VLAN, switch, or routing changes needed
- Persistent IP conflicts due to overlapping ranges

## Preventive notes

- Reserve known-static IPs (printers, servers) outside the DHCP scope to prevent conflicts
- Document MAC address reservations centrally
- Monitor DHCP scope utilization — alert at 75–80% to plan expansion

## Related guides

- [DNS resolution issues](./dns.md)
- [TCP/IP fundamentals reference](./tcpip-reference.md)
- [Wi-Fi diagnostics](./wifi.md)
