# Windows boot failures

## Symptom

User reports the computer won't boot to Windows. Common variations:

- Black screen with blinking cursor
- "No bootable device found"
- Stuck on Windows logo / spinning dots
- Automatic Repair loop ("Preparing Automatic Repair")
- Blue screen during boot (BSOD)
- BitLocker recovery key prompt at startup

## Likely causes (ranked)

1. Corrupted boot configuration data (BCD)
2. Failed Windows Update mid-installation
3. Corrupted system files
4. Damaged or disconnected boot drive
5. Recent hardware change triggering BitLocker
6. Failing storage drive (SSD/HDD)

## Resolution steps

### Step 1: Identify the failure point [T1]

Ask the user:
- What was the last thing done before this started? (Update? New hardware? Power loss?)
- Does the BIOS/UEFI splash screen appear?
- Is there an error message? Get the exact text or photo.

### Step 2: Try Windows Recovery Environment (WinRE) [T1]

If the system reaches the recovery screen automatically:

1. Click **Troubleshoot** → **Advanced options**
2. Try **Startup Repair** first (15–30 mins, fully automated)
3. If Startup Repair fails, move to Step 3

If WinRE doesn't load automatically, force it:
- Power on → at Windows logo, hold power button to force shutdown
- Repeat 3 times. Windows will boot to WinRE on the 4th attempt.

### Step 3: Rebuild boot configuration [T1]

From WinRE → **Advanced options** → **Command Prompt**:

```
bootrec /fixmbr
bootrec /fixboot
bootrec /scanos
bootrec /rebuildbcd
```

If `bootrec /fixboot` returns "Access Denied":

```
bcdboot C:\Windows /s C: /f ALL
```

Reboot and test.

### Step 4: Run system file checks [T1]

If boot succeeds but issues persist, or if Step 3 didn't help:

```
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

Note: from WinRE, target the offline drive:

```
sfc /scannow /offbootdir=C:\ /offwindir=C:\Windows
DISM /Image:C:\ /Cleanup-Image /RestoreHealth /Source:C:\Windows
```

### Step 5: Check disk health [T1]

```
chkdsk C: /f /r
```

Allow it to schedule on next boot if the drive is in use. `/r` will take 1–4 hours depending on drive size.

### Step 6: BitLocker recovery key prompt [T1]

If the system prompts for a BitLocker recovery key:

1. Verify the user — never give recovery keys to anyone you can't authenticate
2. Retrieve the key from:
   - **Microsoft 365 / Azure AD**: Azure portal → Devices → user's device → BitLocker keys
   - **Active Directory**: ADUC → user/computer object → BitLocker tab
   - **User's Microsoft account**: account.microsoft.com/devices/recoverykey
3. Enter the 48-digit key
4. Once booted, investigate why BitLocker triggered (firmware update, hardware change, secure boot toggle)

## Escalation criteria

Escalate to **[T2]** if:
- Steps 1–5 fail to resolve and no obvious hardware fault
- BSOD with consistent stop code (capture the code and bug check parameters)
- BitLocker key not found in any expected store

Escalate to **[ENG] / vendor** if:
- Drive health diagnostics fail (SMART errors, repeated read failures)
- Hardware replacement needed
- Suspected firmware/BIOS corruption

## Preventive notes

- Always confirm BitLocker keys are escrowed before deploying encrypted devices
- Ensure Windows Update is configured with proper deferral policies to avoid mid-update boot loops on patch days
- Encourage users to shut down properly rather than force-power-off

## Related guides

- [User profile corruption](./user-profile-corruption.md)
- [Windows Update errors](./update-errors.md)
- [Desktop hardware diagnostics](../hardware/desktop-diagnostics.md)
