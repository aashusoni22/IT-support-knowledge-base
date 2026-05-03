# Windows user profile corruption

## Symptom

- "We can't sign in to your account" or "You've been signed in with a temporary profile"
- Desktop appears blank — missing files, default wallpaper, no taskbar customizations
- "User Profile Service service failed the sign-in"
- Loading the profile takes 5+ minutes
- App settings reset on every login
- Outlook profile, OneDrive, or Teams sign-in repeatedly broken

## Likely causes

1. Improper shutdown during sign-in/sign-out
2. Antivirus quarantining profile files
3. Disk errors on the user's profile folder
4. Corrupted `NTUSER.DAT` registry hive
5. Profile path misconfigured in registry (especially after migration)
6. Roaming profile sync failure (in domain environments)

## Resolution steps

### Step 1: Confirm it's a profile issue [T1]

Sign in as a different user (or local admin). If that account works fine, the issue is profile-specific.

If no other account fails to sign in, the issue is likely system-wide — investigate Windows update, antivirus, or OS corruption first.

### Step 2: Check for temporary profile [T1]

If Windows says "Signed in with temporary profile":

1. Sign out, **don't make changes** under the temp profile (they'll be lost)
2. Sign in again — sometimes a single retry fixes it
3. If still temp, proceed to Step 3

### Step 3: Repair the profile via registry [T1]

Sign in as **local administrator** (not the affected user).

1. Open `regedit`
2. Navigate to:
   ```
   HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList
   ```
3. Look for two entries with the same SID — one ends in `.bak`
4. Rename:
   - The entry **without** `.bak` → add `.old` (or any suffix)
   - The entry **with** `.bak` → remove the `.bak` suffix
5. On the now-restored entry, check:
   - `RefCount` = `0`
   - `State` = `0`
6. Sign out, have the user sign back in

### Step 4: Run system file checks [T1]

If profile issues persist:

```
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
chkdsk C: /f
```

`chkdsk` will require a reboot to run.

### Step 5: Profile rebuild (data migration) [T1/T2]

If the profile cannot be repaired:

1. **Back up data first**:
   - `C:\Users\[username]\Documents`
   - `C:\Users\[username]\Desktop`
   - `C:\Users\[username]\Downloads`
   - `C:\Users\[username]\Pictures`
   - `C:\Users\[username]\AppData\Roaming` (Outlook signatures, browser bookmarks, app configs)
2. Sign in as local admin
3. Open **System Properties** → **Advanced** → **User Profiles** → **Settings**
4. Select the corrupt profile → **Delete**
5. In `regedit`, confirm the SID entry was removed from `ProfileList`
6. Have the user sign in again — Windows creates a fresh profile
7. Restore data from backup
8. Reconfigure: Outlook signatures, browser sync, OneDrive, Teams sign-in, printer mappings

### Step 6: Domain/AAD-joined considerations [T2]

For domain-joined or Entra ID (Azure AD) joined devices:

- Roaming profiles: check the file server share for sync errors
- Entra ID: confirm the user can still authenticate — Settings → Accounts → Access work or school
- Consider re-joining the device if profile rebuild doesn't stick

## Escalation criteria

Escalate to **[T2]** if:
- Registry repair (Step 3) fails or no `.bak` entry exists
- Disk errors detected by `chkdsk` that don't auto-repair
- Profile is roaming/managed and rebuild requires server-side action
- Multiple users on the same device experiencing profile corruption (suggests disk failure)

Escalate to **[ENG]** if:
- Disk diagnostics show imminent drive failure
- Domain controller or AD-side issue suspected (e.g., FSP / SID mismatch)

## Preventive notes

- Encourage users to sign out properly rather than force-shutdown
- Check antivirus exclusions: ensure `C:\Users\[username]\AppData\Local\Microsoft\OneDrive` and Outlook `.ost` files are excluded
- For shared/kiosk machines, consider mandatory profiles or non-persistent VDI

## Related guides

- [Boot failures](./boot-failures.md)
- [Permission and access problems](./permissions.md)
