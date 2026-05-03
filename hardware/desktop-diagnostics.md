# Desktop and laptop hardware diagnostics

## Symptom categories

This guide covers diagnostic flow for the most common hardware issues:

- Won't power on
- Power on but no display
- Random shutdowns / freezes
- Performance issues
- Battery / charging problems (laptops)
- Storage issues (slow boot, disk errors)
- Memory issues (crashes, BSOD)
- Overheating

## General diagnostic principles

1. **Reproduce before troubleshooting** — confirm the symptom yourself if possible
2. **Bottom-up** — start at power, work upward (power → POST → boot → OS → app)
3. **Eliminate variables** — change one thing at a time so you know what fixed it
4. **Look at logs** — Event Viewer (Windows), Console (macOS), `dmesg` (Linux)
5. **Check warranty before disassembly** — opening some devices voids coverage

## Won't power on

### Quick checks

- Is the power adapter plugged in (laptop)? Try a different outlet.
- Try a different power cable / adapter if available.
- For desktops: confirm PSU switch on the back is on.
- Battery only: try with adapter only (battery removed if removable).

### Static discharge / hard reset

For laptops that won't power on:

1. Disconnect adapter and battery (if removable)
2. Hold power button for 30 seconds
3. Reconnect adapter (no battery yet)
4. Try to power on
5. If successful, reinsert battery

This drains residual capacitor charge and clears some hardware lockup states.

### Look for signs of life

- LED indicators (power, battery, caps lock)
- Fan spin
- Beep codes (older systems)
- Display backlight flicker

If the device shows no response at all (no LEDs, no fan), it's likely PSU or motherboard. Escalate to hardware repair / vendor.

## Powers on but no display

### Try external display

- Connect via HDMI / DisplayPort / USB-C to an external monitor
- If external works → laptop screen / cable / GPU output to internal display is the issue
- If external also doesn't work → GPU or motherboard problem

### Check brightness

Sounds obvious, but: hit brightness up keys. Some Windows updates have reset brightness to 0.

### Reseat RAM (desktops)

If the system POSTs but no display:

1. Power off, unplug
2. Open case
3. Remove RAM modules
4. Clean contacts (eraser, gently)
5. Reinstall — listen for the click
6. Try with one stick at a time to isolate a faulty module

### Reset BIOS

Clear CMOS to default settings:

- Some boards have a clear-CMOS jumper
- Or remove the coin battery for 30 seconds, reinstall

## Random shutdowns and freezes

### Check thermals

Most random shutdowns are thermal protection kicking in.

**Windows:** Use HWMonitor, HWInfo, or Open Hardware Monitor to read CPU/GPU temps.
**macOS:** `sudo powermetrics --samplers smc` or third-party apps like iStat Menus.

Acceptable temps under load:
- CPU idle: 30–50 °C
- CPU under load: 60–85 °C (sustained above 90 °C is a problem)
- GPU under load: 65–85 °C

If overheating:
- Clean dust from intake/exhaust vents (compressed air)
- Check fan operation
- Replace thermal paste (typically a Tier 2 task)
- For laptops: laptop cooling pad as a temporary measure

### Check power supply (desktops)

Underspec or failing PSU causes intermittent shutdowns under load.

- Use a PSU tester
- Or swap with a known-good PSU
- Check capacitors visually for bulging (older units)

### Check Windows Event Viewer

```
eventvwr.msc
```

Look at:
- **System** log → events around the time of crash
- Look for **Kernel-Power** event ID 41 (unexpected shutdown)
- Look for **WHEA-Logger** events (hardware errors)

WHEA errors with "Machine Check Exception" point to CPU or memory.

### Check macOS panic logs

**Console** → **Reports** → **System Reports**. Look for `panic` files.

The first few lines of a panic log show what subsystem caused it (graphics, networking, kernel extension, etc.).

## Performance issues

### Triage — software or hardware?

Boot a live USB (Linux) or use Activity Monitor / Task Manager:

- High CPU on idle desktop → software issue (malware, runaway process)
- Slow when reading/writing → likely storage
- Slow when launching apps → could be RAM or storage
- Slow only on specific apps → app-specific or driver

### Check storage health

**Windows:**
```
wmic diskdrive get model,status
```

For deeper diagnostics, use CrystalDiskInfo to read SMART data.

**macOS:**

Disk Utility → First Aid → Run.
Or:
```
diskutil verifyDisk /dev/disk0
smartctl -a /dev/disk0    # if installed
```

SMART warnings usually mean: replace the drive proactively. Don't wait for failure.

### Check RAM

**Windows:**

Built-in: search for "Windows Memory Diagnostic" → reboot to test.

For thorough testing: download MemTest86 to USB → boot from it → run for at least one full pass (30+ min for 16 GB).

**macOS:**

Apple Diagnostics — restart while holding **D**.

Bad RAM symptoms: BSOD/panic, file corruption, app crashes that don't follow patterns.

### Check storage type

If a user is on a spinning HDD in 2024+, slow performance is expected. Recommend SSD upgrade — best single performance investment for older hardware.

## Battery and charging (laptops)

### Battery health

**Windows:**
```
powercfg /batteryreport
```

Generates an HTML report at `C:\Windows\System32\battery-report.html`. Shows:
- Full charge capacity vs. design capacity
- Cycle count
- Recent usage

If full charge capacity is below 60% of design capacity, recommend replacement.

**macOS:**

System Settings → Battery → Battery Health → shows current capacity and condition.

### Not charging

- Try a different known-good charger of correct wattage
- Inspect the charge port for debris or bent pins
- Drain the battery fully, then charge for 30 min before powering on
- Update BIOS/firmware (sometimes fixes battery management bugs)

### Battery swelling

If the battery is visibly swollen (laptop won't sit flat, trackpad raised, case bulging):

- **Stop using the device immediately**
- Do not puncture or apply pressure
- Schedule replacement, not "next time we get to it"

Lithium swelling is a fire hazard.

## Overheating

### Quick wins

- Compressed air through intake/exhaust vents
- Confirm device sits on a hard, flat surface (not a bed or couch)
- Update BIOS — sometimes contains thermal management improvements
- Update GPU drivers

### Check fan operation

- Listen for fan ramp-up under load
- For desktops, open the case and confirm all fans spin
- Look for blades not spinning at expected RPM (HWMonitor shows fan RPMs)

### Repaste

Thermal paste degrades over time (3–5 years). For persistent thermal issues on older devices:

- Disassemble (manufacturer guides + iFixit are good references)
- Clean old paste with isopropyl alcohol
- Apply fresh paste (small grain-of-rice amount in center for most CPUs)
- Reassemble carefully

This is typically a Tier 2 task — Tier 1 should escalate.

## Escalation criteria

Escalate to **[T2]** if:
- Hardware replacement needed and you don't have replacement stock
- Disassembly required beyond standard user-replaceable parts
- BSOD or kernel panic without clear cause after standard diagnostics

Escalate to **[ENG] / vendor** if:
- Device under warranty — initiate vendor RMA per asset records
- Out-of-warranty repair requires parts ordering
- Suspected motherboard / GPU / CPU failure

## Related guides

- [Peripheral troubleshooting](./peripherals.md)
- [Boot failures](../windows/boot-failures.md)
