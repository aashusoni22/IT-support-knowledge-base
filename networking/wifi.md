# Wi-Fi diagnostics

## Symptom

- Cannot see the network in available networks list
- Connects then immediately drops
- Slow speeds despite full signal
- Works in some rooms, not others
- Authentication failure on corporate Wi-Fi (802.1X)
- "Cannot join network"
- Frequent disconnects throughout the day

## Wi-Fi quick concepts

| Term | Meaning |
|------|---------|
| SSID | Network name |
| BSSID | MAC address of the specific access point |
| Band | 2.4 GHz (longer range, slower, more interference) vs 5 GHz / 6 GHz (faster, shorter range) |
| Channel | Sub-frequency within a band — overlapping channels cause interference |
| RSSI | Received Signal Strength Indicator (in dBm — closer to 0 is stronger) |
| Roaming | Device switching between APs as it moves |
| 802.1X | Enterprise authentication using credentials/certificates |

**Signal quality reference:**
- Excellent: -30 to -50 dBm
- Good: -50 to -60 dBm
- Fair: -60 to -70 dBm
- Poor: -70 to -80 dBm
- Unusable: below -80 dBm

## Likely causes

1. Weak signal / poor coverage
2. Interference (microwaves, other Wi-Fi networks, Bluetooth)
3. Saturated channel
4. Outdated Wi-Fi driver
5. Authentication issue (wrong password, expired cert, 802.1X failure)
6. AP misconfiguration (wrong VLAN, AP overloaded)
7. Roaming aggressively between APs

## Resolution steps

### Step 1: Verify signal quality [T1]

**Windows:**
```
netsh wlan show interfaces
```

Look at "Signal" — Windows shows percentage rather than dBm.

**macOS:**

Hold ⌥ + click the Wi-Fi icon → shows current SSID, BSSID, RSSI, Tx Rate, channel.

If RSSI is below -70 dBm, the user is too far from the AP — coverage issue.

### Step 2: Forget and rejoin the network [T1]

**Windows:**
1. **Settings** → **Network & Internet** → **Wi-Fi** → **Manage known networks**
2. Select the network → **Forget**
3. Reconnect from the Wi-Fi flyout

**macOS:**
1. **System Settings** → **Network** → **Wi-Fi** → **Advanced**
2. Find the network → **−** to remove
3. Reconnect from the menu bar

### Step 3: Update Wi-Fi drivers (Windows) [T1]

Outdated drivers cause many Wi-Fi issues. Always grab the OEM driver:

1. Identify the Wi-Fi adapter: **Device Manager** → **Network adapters**
2. Visit the laptop manufacturer's support page (Dell, Lenovo, HP)
3. Download the Wi-Fi driver for the user's exact model
4. Install and reboot

### Step 4: Restart networking stack [T1]

**Windows:**
```
netsh winsock reset
netsh int ip reset
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```

Reboot required.

**macOS:** restart, or remove and re-add the Wi-Fi service in Network preferences.

### Step 5: Check for channel congestion [T1]

In dense areas (apartment buildings, shared offices), 2.4 GHz channels are often saturated.

Tools to scan:
- **macOS:** Wireless Diagnostics → Window menu → Scan
- **Windows:** WiFi Analyzer (Microsoft Store)
- **Cross-platform:** NetSpot (free tier)

If 2.4 GHz is congested, prefer 5 GHz / 6 GHz when available — connect manually to the SSID's 5 GHz band if the network broadcasts both separately.

### Step 6: Test 802.1X / corporate Wi-Fi [T1/T2]

For enterprise networks requiring username/password or certificates:

- Confirm the user's domain credentials work elsewhere (login, email)
- For certificate-based auth, confirm the cert is installed and not expired
- Check the supplicant config matches what's deployed (PEAP vs EAP-TLS, server cert validation)
- Try removing and re-adding the network profile

For Windows, certificate stores matter:
- User certs in **certmgr.msc**
- Computer certs in **certlm.msc**

### Step 7: Run macOS Wireless Diagnostics [T1]

1. Hold ⌥ → click Wi-Fi icon → **Open Wireless Diagnostics**
2. Enter admin password
3. Run the assistant — it generates a comprehensive report
4. Reports save to `/var/tmp` and include scan data, RSSI history, association events

Useful for spotting:
- Repeated disassociation events (roaming issues)
- Authentication failures
- Channel selection problems

### Step 8: Check router / AP side [T1/T2]

If multiple devices have issues on the same network:

- Reboot the router/AP (cycle power, wait 30 seconds, power on)
- Check if a firmware update is available
- Confirm the AP isn't overloaded (too many clients)
- Check for misconfigured QoS settings throttling traffic

### Step 9: Roaming aggression [T2]

If a user reports drops while moving around an office with multiple APs:

- The device may be holding onto a weak AP instead of switching
- Some Wi-Fi drivers have a "roaming aggressiveness" setting
- For corporate environments, 802.11k/v/r should be enabled to assist roaming

## Escalation criteria

Escalate to **[T2]** if:
- Issue affects multiple users on the same network
- 802.1X / certificate auth failures
- Specific apps fail over Wi-Fi but work over Ethernet (suggests application-layer issue, not Wi-Fi)

Escalate to **[ENG] / network team** if:
- AP coverage gap requires hardware change
- AP firmware or controller config update needed
- Site survey required for persistent dead zones

## Preventive notes

- For corporate environments, conduct periodic site surveys to identify coverage gaps
- Document SSID and band configurations
- Encourage 5 GHz over 2.4 GHz where possible
- Keep AP firmware on a tested, current version

## Related guides

- [DHCP troubleshooting](./dhcp.md)
- [DNS resolution issues](./dns.md)
- [VPN configuration and issues](./vpn.md)
