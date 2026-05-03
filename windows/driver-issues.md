# Windows driver issues

## Symptom

Common driver-related reports:

- "My [printer / camera / external monitor / Bluetooth] isn't working"
- Yellow exclamation mark in Device Manager
- "Code 10: This device cannot start"
- "Code 28: The drivers for this device are not installed"
- "Code 43: Windows has stopped this device because it has reported problems"
- Hardware works intermittently or stops after a Windows Update
- BSOD with `DRIVER_IRQL_NOT_LESS_OR_EQUAL` or similar driver-related stop codes

## Likely causes

1. Driver not installed or wrong driver version
2. Driver corrupted by a Windows Update
3. Driver-OS incompatibility (e.g., Win10 driver on Win11)
4. Windows Update auto-replaced a working OEM driver
5. Conflicting drivers from previously installed devices
6. Hardware fault masquerading as a driver issue

## Resolution steps

### Step 1: Identify the device and current driver [T1]

1. Right-click Start → **Device Manager**
2. Locate the device (it'll usually have a yellow ⚠ icon)
3. Right-click → **Properties** → **Driver** tab
4. Note: Driver Provider, Driver Date, Driver Version, Digital Signer

### Step 2: Read the error code [T1]

In Device Manager → device Properties → **General** tab → "Device status" shows the error code.

Common codes and quick actions:

| Code | Meaning | First action |
|------|---------|-------------|
| Code 10 | Device cannot start | Update or roll back driver |
| Code 19 | Registry corruption | DISM + SFC, then reinstall driver |
| Code 28 | No driver installed | Install from OEM site |
| Code 31 | Failed to load | Reinstall driver |
| Code 43 | Hardware reported a problem | Reseat hardware, then driver |
| Code 45 | Device not connected | Check cable/connection |

### Step 3: Try driver actions in this order [T1]

Right-click the device → **Properties** → **Driver** tab:

1. **Update driver** → Search automatically — fast and safe
2. If recently broken: **Roll Back Driver**
3. If still failing: **Uninstall device** → reboot → Windows reinstalls automatically

For network adapters, GPUs, and chipset drivers, **always grab the OEM version** (Dell, HP, Lenovo, Intel, NVIDIA, AMD) rather than relying on Windows Update.

### Step 4: Clean install of OEM driver [T1]

For graphics cards specifically, use **DDU (Display Driver Uninstaller)** in Safe Mode before reinstalling — it cleanly removes leftover registry entries.

For other devices:

1. Download the OEM driver first
2. Device Manager → right-click device → **Uninstall device** → check **Delete the driver software**
3. Reboot
4. Run the OEM installer

### Step 5: Block problematic Windows Update drivers [T1]

If a Windows Update keeps replacing a working driver:

1. Download the **Show or hide updates troubleshooter** from Microsoft
2. Run it → select the problematic driver update → hide it

Alternative via Group Policy (managed environments):
- `Computer Configuration → Administrative Templates → Windows Components → Windows Update → Do not include drivers with Windows Updates`

### Step 6: Verify with driver verifier (caution) [T2]

If suspecting a driver is causing BSODs but you can't tell which:

```
verifier
```

Choose **Standard settings** → select **Automatically select unsigned drivers** or **third-party drivers**. **Warning:** This will likely cause BSODs intentionally to identify the bad driver. Only use in a controlled session, and disable with:

```
verifier /reset
```

## Escalation criteria

Escalate to **[T2]** if:
- Driver issue persists after clean install + reboot
- BSOD recurs after driver update or rollback
- Multiple devices showing driver errors after a single update
- Custom-built or domain-joined device with managed driver policy

Escalate to **[ENG] / vendor** if:
- OEM driver doesn't exist for the user's Windows version
- Hardware is out of support and no compatible driver available
- Suspected hardware failure (e.g., Code 43 persists after driver work)

## Preventive notes

- For business fleets: standardize on OEM driver baselines via Intune, SCCM, or Lenovo/Dell management tools
- Test driver updates on a pilot group before broad rollout
- Keep a list of "known-good" driver versions per device model

## Related guides

- [Windows Update errors](./update-errors.md)
- [Boot failures](./boot-failures.md)
- [Peripheral troubleshooting](../hardware/peripherals.md)
