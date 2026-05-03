# VPN configuration and issues

## Symptom

- Cannot connect to VPN
- VPN connects but no internal resources accessible
- VPN connects but breaks general internet access
- VPN drops repeatedly
- Authentication fails with valid credentials
- Slow performance once connected
- Specific apps don't work over VPN
- "Certificate error" or "trust failure" during connection

## Common VPN types in IT support

| Type | Common implementations | Use case |
|------|----------------------|----------|
| SSL/TLS VPN | Cisco AnyConnect, Pulse Secure, GlobalProtect | Most common corporate remote access |
| IPSec VPN | Strong client integrations, mobile-friendly | Site-to-site or device-level |
| WireGuard | Modern, fast, simple | Increasingly used in SMB and dev environments |
| Built-in OS VPN | Windows / macOS native L2TP, IKEv2 | Smaller deployments |

## Likely causes

1. Network connectivity issue (VPN can't reach server)
2. Authentication issue (wrong credentials, expired account, MFA)
3. Certificate expired or untrusted
4. Split tunneling misconfiguration
5. DNS not configured for internal resolution
6. Firewall blocking VPN protocols (UDP 500, 4500, 1701, TCP 443)
7. Conflicting VPN clients installed
8. Time skew (some VPNs are very strict about clock accuracy)

## Resolution steps

### Step 1: Confirm the basics [T1]

- Can the user reach the internet without VPN? (If not, fix that first.)
- Is this a new install or previously working? What changed?
- Can the VPN server be reached at all? (Try `ping` to the gateway, or `tnc` on Windows.)
- Is the user's account active in AD/Entra ID? Password recently changed?

### Step 2: Restart the VPN client [T1]

Quit fully (not just disconnect) and relaunch. Many clients hang on lingering sessions.

For Windows, also restart the relevant service:

```
net stop "Cisco AnyConnect Secure Mobility Agent"
net start "Cisco AnyConnect Secure Mobility Agent"
```

Service name varies by client.

### Step 3: Check authentication [T1]

- Confirm the user's password is correct (test against another corporate service)
- If MFA is required, confirm push notifications / token codes are working
- Has the account locked from too many failed attempts?
- Has the account expired (common with contractors)?

### Step 4: Test reachability to the VPN server [T1]

```
ping vpn.company.com
```

If the VPN server is reachable but connections fail, it's an auth or protocol issue. If it's not reachable, it's a network issue.

For SSL VPN (HTTPS), test:

```
curl -v https://vpn.company.com
```

Or open the URL in a browser — many SSL VPN portals show a login page.

### Step 5: Check certificate validity [T1]

For certificate errors:

- Confirm system date/time is correct (cert validation requires accurate time)
- Check whether the VPN cert has expired (browse to the portal URL, view cert details)
- For client certs: confirm the cert is installed in the correct store (User vs Computer)

### Step 6: Reinstall the VPN client [T1]

If issues persist:

1. Note the user's existing connection profile/settings
2. Fully uninstall the VPN client (some require a special uninstaller — e.g., Cisco DART)
3. Restart the device
4. Reinstall fresh from the official download
5. Reconfigure the connection

### Step 7: Verify DNS and routing once connected [T1]

If VPN connects but internal resources fail:

```
ipconfig /all       # Windows
ifconfig            # macOS / Linux
```

Look for the VPN adapter — it should have an IP from the corporate range and corporate DNS servers.

```
nslookup intranet.company.com
```

Should resolve to an internal IP. If it resolves to a public IP or fails, DNS isn't routing through the VPN.

### Step 8: Split tunnel troubleshooting [T1/T2]

Split tunneling sends some traffic through the VPN and the rest direct. Misconfigurations cause:

- Internal sites unreachable (split tunnel routing wrong)
- All traffic going through VPN slow (full tunnel when split was intended)

Check the routing table:

```
route print          # Windows
netstat -rn          # macOS / Linux
```

Look for routes pointing to the VPN adapter. Internal subnets should route through VPN; everything else should route through the local gateway.

### Step 9: Firewall and protocol checks [T1/T2]

If VPN won't connect on certain networks (especially hotels, airports, café Wi-Fi):

- These networks often block UDP 500/4500 (IPSec) but allow TCP 443 (SSL VPN)
- Try a different VPN protocol if the client supports it
- TCP/443 (SSL VPN) is the most likely to succeed on restrictive networks

### Step 10: Conflicting VPN clients [T1/T2]

Multiple VPN clients can fight over the network stack. If the user has both Cisco AnyConnect and a personal VPN (e.g., NordVPN), uninstall the unused one or ensure they're never running simultaneously.

## Escalation criteria

Escalate to **[T2]** if:
- Authentication fails despite valid credentials and MFA
- VPN connects but specific internal resources unreachable
- Performance issues persist after standard troubleshooting

Escalate to **[ENG] / VPN admin** if:
- VPN gateway showing as down/degraded
- License or capacity issues at the VPN gateway
- Certificate renewal needed
- Routing or split-tunnel policy changes required

## Preventive notes

- Document supported VPN protocols and ports for end users (helps when on restrictive networks)
- Keep VPN clients updated — many issues are fixed in newer versions
- Test VPN access from external networks regularly, not just from the office

## Related guides

- [DNS resolution issues](./dns.md)
- [Wi-Fi diagnostics](./wifi.md)
- [TCP/IP fundamentals reference](./tcpip-reference.md)
