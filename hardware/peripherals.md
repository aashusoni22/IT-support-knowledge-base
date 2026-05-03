# Peripheral troubleshooting

Covers the most common issues with externally connected hardware: monitors, keyboards, mice, headsets, webcams, printers, docks, and external storage.

## General principles

For any peripheral issue:

1. **Test the peripheral on another device** — does it work elsewhere? Isolates whether it's the peripheral or the host.
2. **Test a different peripheral on this device** — does another mouse/headset/etc. work? Isolates whether it's the host port/driver.
3. **Try different ports** — USB ports can fail individually.
4. **Check Device Manager / System Information** — is the device even being detected?
5. **Driver before hardware** — most "broken peripheral" tickets are driver issues.

## External monitors

### Symptom: monitor not detected

- Try a different cable (HDMI, DisplayPort, USB-C — cables fail surprisingly often)
- Try a different port on the laptop or dock
- Power-cycle the monitor (not just sleep)
- Check input source on the monitor
- Update GPU driver

For docks, see the [Docks](#docks-and-port-replicators) section below.

### Symptom: wrong resolution

- Right-click desktop → **Display settings** → set to recommended resolution
- If recommended is wrong, check that GPU drivers are current
- For dual monitors with different scaling needs: per-display scaling in Windows display settings

### Symptom: flickering

- Cable issue: try a different cable
- Refresh rate mismatch: set to monitor's native refresh rate
- GPU driver: update or roll back
- For laptops on battery: check power management settings — GPU may be downclocking

### Symptom: monitor blanks intermittently

- HDMI handshake issue (HDCP)
- Cable too long or cheap (HDMI over 25 ft / DisplayPort over 15 ft often have signal issues)
- USB-C alt-mode bandwidth — multiple high-res monitors over a single USB-C may exceed bandwidth

## Keyboards and mice

### Wired

- Try different USB port (different controller — front vs. back of desktop, or hub vs. direct)
- Test on another machine
- Inspect cable for damage near connector
- Check Device Manager → HID devices for errors

### Wireless

- Replace batteries (or charge if rechargeable)
- Re-pair the receiver/Bluetooth
- Move closer to the receiver (interference test)
- Check for USB 3.0 interference — USB 3.0 ports/cables can cause 2.4 GHz wireless peripherals (logitech unifying receivers) to drop. Try a USB 2.0 port instead.

### Stuck keys / unresponsive

- Software: check for keyboard remapper apps, accessibility settings (Sticky Keys)
- Hardware: clean under keys (compressed air); for membrane keyboards, replacement is usually cheaper than repair
- For mechanical keyboards, individual switch replacement is possible

## Headsets and audio devices

### Symptom: headset not recognized

- Confirm it's selected as default device:
  - **Windows:** Sound settings → Output / Input device dropdown
  - **macOS:** System Settings → Sound → Output / Input
- Check Device Manager → Sound, video and game controllers
- Try a different USB port (or 3.5mm jack if applicable)

### Symptom: heard in some apps, not others

Apps often have their own audio device selection (Zoom, Teams, browser):

- Open the app's audio settings
- Set explicitly to the desired device
- Some apps require a restart after changing system default

### Symptom: mic not working

- Privacy settings:
  - **Windows:** Settings → Privacy & security → Microphone → confirm app permissions
  - **macOS:** System Settings → Privacy & Security → Microphone
- Check Sound settings → Input → confirm correct device and input level
- Test in Voice Recorder (Windows) or QuickTime (macOS) to isolate from a specific app

### Symptom: poor audio quality / static

- USB cable / port issue
- Bluetooth: switch from "Hands-Free" / "HSP" profile (low quality, mic-enabled) to "Stereo" / "A2DP" (high quality, no mic) when not in calls
- Sample rate mismatch: in advanced sound settings, match the device sample rate to the source (typically 48000 Hz for calls)

## Webcams

### Symptom: not detected

- Privacy settings:
  - **Windows:** Settings → Privacy & security → Camera
  - **macOS:** System Settings → Privacy & Security → Camera
- Device Manager → Cameras / Imaging devices → check for errors
- For laptop integrated cameras, check for a physical privacy shutter or kill switch (some Lenovo, HP, Dell models)

### Symptom: black image

- Confirm cover/shutter is open
- Test in Camera app to isolate from specific application
- Check if another app is holding the camera (Teams running in background, etc.)
- Update camera driver

### Symptom: poor quality / pixelated

- Lighting (most common cause — webcams need good light)
- Bandwidth: in calls, sometimes auto-adjusted down due to network conditions
- Driver settings: some cameras have brightness/exposure controls in vendor software

## Printers

### Symptom: won't print

Standard troubleshooting flow:

1. **Restart the print spooler (Windows):**
   ```
   net stop spooler
   net start spooler
   ```
2. **Clear the print queue** — sometimes a stuck job blocks the queue
3. **Confirm printer is online** — physical buttons, network connection, paper, ink/toner
4. **Print a test page from the printer itself** (control panel) — confirms hardware works
5. **Print a test page from the OS:**
   - **Windows:** Settings → Bluetooth & devices → Printers → printer → Properties → Print Test Page
   - **macOS:** System Settings → Printers & Scanners → printer → Open Print Queue → printer menu → Print Test Page
6. **Reinstall the printer:**
   - Remove the printer from the OS
   - Restart
   - Re-add via standard print dialog (network printer) or vendor software

### Symptom: prints garbled or wrong format

- Wrong driver version — install the OEM driver, not the generic
- For network printers: PCL vs PostScript driver mismatch
- Page size/orientation mismatch in app vs. printer settings

### Network printer issues

- Confirm the printer's IP hasn't changed (DHCP without reservation can cause this)
- Best practice: assign a DHCP reservation or static IP for printers
- Confirm the user is on the same VLAN/subnet (or that printing across subnets is permitted)
- Some corporate printers require domain authentication — confirm credentials cached

### Print server issues (Windows environments)

For environments using a Windows print server:

- Confirm the print server itself is reachable
- Check `net use \\printserver` resolves and connects
- Reinstall the printer using the UNC path: `\\printserver\printername`

## Docks and port replicators

Docks (Dell WD19, HP USB-C G5, Lenovo ThinkPad Hybrid, generic USB-C hubs) often cause:

- Monitors not detected
- Slow USB devices
- Random disconnects
- Audio cutting out

### Standard troubleshooting

1. **Power cycle the dock:** unplug power, unplug from laptop, wait 30 seconds, reconnect power, then reconnect to laptop
2. **Update dock firmware:** check vendor site — Dell, HP, Lenovo all release dock firmware updates
3. **Update USB-C / Thunderbolt drivers** on the laptop
4. **Try a different USB-C cable** between dock and laptop — these fail often
5. **Confirm laptop USB-C port supports the dock features** — some ports are USB-C data only, not Thunderbolt or DisplayPort alt-mode

### Bandwidth limits

USB-C / Thunderbolt has finite bandwidth. Common limits:

- USB-C with DisplayPort alt-mode: typically supports 1 × 4K @ 60Hz or 2 × 1080p
- Thunderbolt 3/4: 2 × 4K @ 60Hz typically possible
- USB 3.0/3.1 dock without DP alt-mode: often limited to 1 × 1080p @ 60Hz via DisplayLink

If a user is asking why their dock can't drive three 4K monitors, this is often the answer.

## External storage

### Symptom: not recognized

- Try a different USB port (especially: try USB 2.0 port if USB 3.0 isn't working — controller issues happen)
- Try a different cable
- Check Disk Management (Windows) / Disk Utility (macOS) — drive may be detected but unmounted
- For external SSDs/HDDs: confirm sufficient power (some bus-powered drives need a dual-USB cable)

### Symptom: read-only on macOS

The drive is likely formatted as NTFS:

- macOS reads NTFS but can't write to it without third-party software
- Reformat to exFAT for cross-platform read/write
- Or install Microsoft NTFS for Mac (Paragon) for full NTFS support

### Symptom: drive appears full but shouldn't be

- Hidden system files (especially `.Trashes`, `.Spotlight-V100` on cross-platform drives)
- Filesystem corruption — run chkdsk (Windows) or Disk Utility First Aid (macOS)

## Escalation criteria

Escalate to **[T2]** if:
- Peripheral works on another machine but not the user's, after driver reinstall
- Printer issue affects multiple users (likely server or queue issue)
- Dock firmware update fails or device unrecognized after firmware reset

Escalate to **[ENG] / vendor** if:
- Confirmed peripheral failure under warranty — RMA
- Printer requires service contract attention
- Repeated failures of the same peripheral model — possible batch defect, document for procurement

## Preventive notes

- Maintain a small inventory of standard replacements (mice, keyboards, headsets, dongles)
- Standardize on supported peripheral models — avoids one-off driver issues
- For docks, keep firmware update procedures documented
- Educate users on safe-disconnecting external storage to avoid corruption

## Related guides

- [Driver issues](../windows/driver-issues.md)
- [Desktop and laptop hardware diagnostics](./desktop-diagnostics.md)
