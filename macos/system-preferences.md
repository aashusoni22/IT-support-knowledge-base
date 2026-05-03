# macOS system preferences and settings issues

## Symptom

- System Settings (or System Preferences) won't open
- Specific preference panes are missing or grayed out
- Settings revert after restart
- "Operation not permitted" errors when changing settings
- Display, sound, or keyboard preferences not applying
- Profiles installed by MDM cannot be removed

## Likely causes

1. Corrupted preference (`.plist`) files
2. macOS service not responding (`cfprefsd`)
3. SIP (System Integrity Protection) blocking changes
4. MDM-enforced configuration profile (intentional restriction)
5. User account permissions issue
6. App Store / iCloud sync conflict

## Resolution steps

### Step 1: Identify what's restricted vs. broken [T1]

Ask:
- Is the device managed (work-issued, enrolled in MDM)?
- Was this working before? What changed?
- Does the issue affect one app, one preference pane, or everything?

If the device is MDM-managed and the setting is grayed out, check **System Settings → Privacy & Security → Profiles** — many "broken" settings are actually policy-enforced.

### Step 2: Restart cfprefsd [T1]

The preferences daemon caches settings and occasionally hangs:

```
killall cfprefsd
```

This forces it to reload. Safe to run on a live system.

### Step 3: Force-quit and relaunch System Settings [T1]

1. ⌘ + ⌥ + Esc → select **System Settings** → **Force Quit**
2. Relaunch from Spotlight (⌘ + Space → "System Settings")

### Step 4: Repair preference files for a specific app/pane [T1]

If a single preference area is broken:

1. Quit the affected app
2. Open Finder → **Go** → **Go to Folder** (⌘ + ⇧ + G)
3. Navigate to:
   ```
   ~/Library/Preferences/
   ```
4. Locate the relevant `.plist` (e.g., `com.apple.systempreferences.plist`)
5. Move it to the Desktop (don't delete yet)
6. Reopen the app or pane — macOS recreates a fresh `.plist`
7. If issue resolves, delete the moved file. If not, restore it.

### Step 5: Check disk permissions [T1]

```
diskutil verifyVolume /
```

If errors are reported, run:

```
diskutil repairVolume /
```

Note: on modern macOS, you may need to boot into Recovery Mode to repair the boot volume.

### Step 6: Reset NVRAM (Intel Macs) [T1]

For display, sound, and startup-related settings:

1. Shut down
2. Power on while holding ⌥ + ⌘ + P + R
3. Hold for ~20 seconds
4. Release and let macOS boot normally

Note: Apple Silicon Macs handle this automatically — manual NVRAM reset is not needed.

### Step 7: Boot into Safe Mode [T1]

Safe Mode disables third-party startup items and clears caches:

**Apple Silicon:**
1. Shut down
2. Press and hold power until "Loading startup options" appears
3. Select startup disk → hold ⇧ → click **Continue in Safe Mode**

**Intel:**
1. Shut down
2. Power on → immediately hold ⇧
3. Release at login screen

If preferences work in Safe Mode, a third-party app or kernel extension is interfering.

### Step 8: Create a test user account [T1]

To isolate user-specific vs. system-wide issues:

1. **System Settings** → **Users & Groups** → **Add Account**
2. Create a standard test user
3. Sign in as test user
4. Check if the same preferences issue occurs

If the test user works, the original profile has a configuration issue — focus on `~/Library/Preferences` and `~/Library/Containers`.

If the test user has the same issue, it's system-wide.

### Step 9: MDM profile conflicts [T1/T2]

If grayed-out settings are MDM-enforced:

1. **System Settings** → **General** → **Device Management** (or **Privacy & Security** → **Profiles**)
2. Note which profile is enforcing the restriction
3. Confirm with the user this is intentional org policy
4. If removal is required, escalate to MDM admin (Jamf, Intune, Kandji, etc.)

## Escalation criteria

Escalate to **[T2]** if:
- Issue persists in Safe Mode AND on a fresh user account
- System Settings refuses to launch even after killing `cfprefsd`
- Suspected kernel-level issue (system extensions, third-party kexts)

Escalate to **[ENG] / MDM admin** if:
- MDM profile needs adjustment or removal
- Device requires re-enrollment
- Suspected corruption of system files (consider macOS reinstall via Recovery)

## Preventive notes

- Keep macOS updated — many preference issues stem from outdated subsystems
- Avoid running `sudo` commands in `~/Library` — can cause ownership corruption
- For managed environments, document MDM-enforced restrictions in a user-facing FAQ to reduce confusion

## Related guides

- [Software conflicts and app crashes](./software-conflicts.md)
- [Connectivity issues](./connectivity.md)
