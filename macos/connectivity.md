# macOS connectivity issues

## Symptom

- Wi-Fi shows connected but no internet
- Wi-Fi keeps dropping
- Cannot connect to a specific network
- "Connection timed out" in browser despite working Wi-Fi indicator
- Ethernet cable plugged in, no recognition
- VPN connects but breaks all other connectivity
- AirDrop / Handoff / Continuity features not working
- DNS appears to fail intermittently

## Likely causes

1. Stale DHCP lease
2. DNS misconfiguration (or hijacked DNS by old VPN)
3. Wi-Fi network configuration corrupted
4. Conflicting network locations
5. Outdated router firmware
6. macOS firewall blocking specific ports
7. Captive portal on guest networks not authenticated

## Resolution steps

### Step 1: Verify the basics [T1]

- Confirm Wi-Fi is on, correct network selected
- Other devices on the same network — also affected? (rules out Mac-specific)
- Has the user changed networks recently (work → home, coffee shop)?

### Step 2: Toggle Wi-Fi off and on [T1]

Sometimes that's all it takes. Click the Wi-Fi icon → toggle off → wait 10 seconds → toggle on.

If using Ethernet, unplug and reconnect the cable.

### Step 3: Renew DHCP lease [T1]

1. **System Settings** → **Network** → **Wi-Fi** (or **Ethernet**) → **Details**
2. **TCP/IP** tab → click **Renew DHCP Lease**

Or via terminal:

```
sudo ipconfig set en0 BOOTP
sudo ipconfig set en0 DHCP
```

(Replace `en0` with the actual interface — confirm with `ifconfig`.)

### Step 4: Forget and rejoin the network [T1]

1. **System Settings** → **Network** → **Wi-Fi** → **Advanced**
2. Find the network → click **−** to remove
3. Reconnect from the Wi-Fi menu and re-enter password

### Step 5: Reset DNS cache [T1]

```
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

If DNS is the suspected issue, manually set a known-good resolver:

1. **System Settings** → **Network** → interface → **Details** → **DNS**
2. Add `1.1.1.1` (Cloudflare) and `8.8.8.8` (Google)
3. Click **OK** and test

### Step 6: Remove conflicting network configurations [T1]

If issues started after a VPN install:

1. **System Settings** → **Network**
2. Look for "old" VPN entries or unused interfaces
3. Remove any that aren't in active use

For deeper cleanup:

1. Quit all network apps
2. Open Finder → **Go** → **Go to Folder** → `/Library/Preferences/SystemConfiguration/`
3. Move these files to the Desktop:
   - `com.apple.airport.preferences.plist`
   - `com.apple.network.eapolclient.configuration.plist`
   - `com.apple.wifi.message-tracer.plist`
   - `NetworkInterfaces.plist`
   - `preferences.plist`
4. Restart the Mac. macOS will rebuild these on boot.
5. Reconnect to networks.

This is a more aggressive fix — only do it if simpler steps failed and back up the moved files.

### Step 7: Test with a different network location [T1]

1. **System Settings** → **Network** → click the **...** menu → **Locations** → **Edit Locations**
2. Add a new location (e.g., "Test")
3. Switch to it — this gives macOS a fresh networking config without losing the original
4. Connect to Wi-Fi and test

If the new location works, the original location's config is corrupted.

### Step 8: Check captive portal [T1]

Some networks require browser-based sign-in:

- Try opening `http://captive.apple.com` manually
- macOS should auto-open the captive portal page; if not, this URL forces it

### Step 9: Run Wireless Diagnostics [T1]

1. Hold ⌥ → click the Wi-Fi icon → **Open Wireless Diagnostics**
2. Run the assistant
3. Review the report — look for low signal, channel congestion, or auth failures

## Escalation criteria

Escalate to **[T2]** if:
- Issue affects only one Mac on a network where everything else works
- Persists after network preference reset (Step 6)
- Suspected hardware issue (Wi-Fi card, Ethernet port)
- VPN-related issue requiring admin-side config

Escalate to **[ENG] / network team] if:
- Multiple users on same network/site experiencing same issue
- Suspected DHCP server / DNS server / router misconfiguration
- Site-to-site VPN or corporate Wi-Fi authentication failures

## Preventive notes

- Keep macOS updated — Wi-Fi stack improvements come in point releases
- For corporate environments, deploy network configurations via MDM profiles instead of manual setup
- Document SSID and 802.1X settings for office Wi-Fi

## Related guides

- [DNS resolution issues](../networking/dns.md)
- [DHCP troubleshooting](../networking/dhcp.md)
- [Wi-Fi diagnostics](../networking/wifi.md)
- [VPN configuration and issues](../networking/vpn.md)
