# Windows Update errors

## Symptom

Common variations:

- "There were some problems installing updates" with a hex error code (e.g., 0x80070002)
- Updates download to 100% then fail to install
- "Stuck" at a percentage during installation
- Updates appear installed but reappear in the list
- Feature update fails repeatedly (e.g., 22H2 → 23H2)

## Common error codes

| Code | Cause | Quick fix |
|------|-------|-----------|
| 0x80070002 / 0x80070003 | Missing or corrupted update file | Reset Windows Update components |
| 0x80073712 | Component store corruption | DISM /RestoreHealth |
| 0x80240020 | Update needs user logged in | Restart and sign in |
| 0x800F0922 | Connection to update servers failed | Check VPN, proxy, firewall |
| 0x800F081F | Source files missing | DISM with /Source: |
| 0xC1900208 | Compatibility check failed | Uninstall blocking app |
| 0x8024401C | Connection timeout | Retry, check WSUS connectivity |

## Resolution steps

### Step 1: Run the Windows Update troubleshooter [T1]

**Settings** → **System** → **Troubleshoot** → **Other troubleshooters** → **Windows Update** → **Run**.

Quick, safe, fixes the majority of basic issues.

### Step 2: Reset Windows Update components [T1]

Open **Command Prompt as Administrator** and run:

```
net stop wuauserv
net stop cryptSvc
net stop bits
net stop msiserver
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old
net start wuauserv
net start cryptSvc
net start bits
net start msiserver
```

Then retry the update from Settings.

### Step 3: Repair system image [T1]

If errors persist:

```
DISM /Online /Cleanup-Image /CheckHealth
DISM /Online /Cleanup-Image /ScanHealth
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

DISM may take 10–30 minutes. Don't kill it.

### Step 4: Check disk space [T1]

Feature updates need 20–30 GB free. Quick checks:

```
Get-PSDrive C
```

If under 25 GB free:
- Run **Disk Cleanup** → check **Previous Windows installations**, **Temporary files**, **Delivery Optimization Files**
- Move user data, OneDrive offline files, or old installers off the boot drive

### Step 5: Manual update install [T1]

If a specific KB keeps failing:

1. Note the KB number from the failed update
2. Search the **Microsoft Update Catalog** (catalog.update.microsoft.com)
3. Download the appropriate `.msu` for the user's architecture (x64 vs ARM64)
4. Right-click → **Install**

This bypasses the Windows Update agent entirely.

### Step 6: Feature update troubleshooting [T2]

If a major version upgrade is failing:

1. Check **Windows Setup logs** at `C:\$WINDOWS.~BT\Sources\Panther\setupact.log`
2. Search for `Error` and `Fatal`
3. Common blockers:
   - Outdated antivirus → temporarily disable third-party AV
   - Connected USB devices → disconnect everything except keyboard/mouse
   - VPN client → uninstall, retry, reinstall
   - Outdated drivers → update chipset/storage drivers first
4. Run the **Windows 11 Installation Assistant** as a fallback

### Step 7: In-place repair install [T2]

Last resort that preserves files and apps:

1. Download the latest Windows ISO from Microsoft
2. Mount the ISO
3. Run **setup.exe** from the mounted drive
4. Choose **Keep personal files and apps**

This rebuilds the OS without losing user data — typically resolves nearly all update issues.

## Escalation criteria

Escalate to **[T2]** if:
- Steps 1–5 fail
- Errors point to corrupted system image and DISM cannot repair
- Feature update fails with hardware compatibility errors

Escalate to **[ENG] / WSUS admin** if:
- Multiple endpoints failing the same update (likely WSUS issue)
- Updates blocked by Group Policy or Intune assignment
- Custom corporate image needs rebuild

## Preventive notes

- In managed environments, defer feature updates 30–90 days for stability
- Pilot major updates on a small group before general rollout
- Maintain at least 30 GB free space on the OS drive on all managed devices

## Related guides

- [Boot failures](./boot-failures.md)
- [Driver issues](./driver-issues.md)
