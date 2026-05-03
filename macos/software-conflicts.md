# macOS software conflicts and app crashes

## Symptom

- App crashes immediately on launch
- App "quits unexpectedly" with crash report dialog
- Beach ball / spinning wait cursor that never resolves
- App opens but specific features don't work
- "[App] is damaged and can't be opened"
- "[App] cannot be opened because the developer cannot be verified"
- Performance degradation after installing new software
- Two apps refuse to coexist (especially security/AV tools)

## Likely causes

1. App incompatibility with current macOS version
2. Corrupted app preferences (`.plist`)
3. Damaged app cache
4. Conflicting kernel extensions or system extensions
5. Insufficient permissions (Privacy & Security)
6. Gatekeeper blocking unsigned/unnotarized apps
7. App quarantine flag still attached after download
8. Corrupted app installation

## Resolution steps

### Step 1: Check macOS compatibility [T1]

1. Note the user's macOS version (Apple menu → **About This Mac**)
2. Check the app's official site for minimum macOS requirements
3. If incompatible, options are:
   - Update macOS (if hardware supports it)
   - Use an older version of the app
   - Find an alternative

### Step 2: Force quit and relaunch [T1]

⌘ + ⌥ + Esc → select the app → **Force Quit**.

Or via terminal:

```
killall "AppName"
```

### Step 3: Check Privacy & Security permissions [T1]

Many crashes are silent permission denials:

1. **System Settings** → **Privacy & Security**
2. Check the app appears (and is enabled) in relevant categories:
   - **Full Disk Access** (apps that scan/back up files)
   - **Screen & System Audio Recording** (Zoom, Teams, screen recorders)
   - **Camera** / **Microphone**
   - **Accessibility** (apps that control UI like text expanders, automation)
   - **Files and Folders**
3. Toggle off and back on if already enabled — sometimes refreshes the grant

### Step 4: Reset app preferences [T1]

1. Quit the app
2. Open Finder → **Go** → **Go to Folder** (⌘ + ⇧ + G)
3. Navigate to:
   ```
   ~/Library/Preferences/
   ```
4. Locate the relevant `.plist` (e.g., `com.microsoft.Outlook.plist`)
5. Move to Desktop
6. Relaunch the app — it'll create a fresh preferences file
7. If issue resolves, delete the moved file. If not, restore it.

For sandboxed apps (most modern apps), preferences are inside:

```
~/Library/Containers/[bundle.id]/Data/Library/Preferences/
```

### Step 5: Clear app caches [T1]

```
~/Library/Caches/[bundle.id]/
```

Move the cache folder to Desktop, relaunch the app. macOS rebuilds the cache.

### Step 6: Remove app quarantine flag [T1]

For "[App] is damaged" errors on legitimate apps:

```
xattr -cr /Applications/AppName.app
```

This clears the quarantine attribute that macOS sometimes incorrectly applies. Only do this for trusted apps from known sources.

### Step 7: Gatekeeper override [T1]

For "developer cannot be verified" on apps the user trusts:

1. Try to open the app — get the error
2. **System Settings** → **Privacy & Security**
3. Scroll to bottom — there's an "[App] was blocked" message
4. Click **Open Anyway**

For command-line approval (not recommended unless necessary):

```
sudo spctl --master-disable
```

This disables Gatekeeper entirely — **re-enable** it after with:

```
sudo spctl --master-enable
```

### Step 8: Reinstall the app [T1]

1. Quit the app
2. Drag from `/Applications` to Trash
3. For thorough removal, also delete:
   - `~/Library/Application Support/[AppName]/`
   - `~/Library/Caches/[bundle.id]/`
   - `~/Library/Preferences/[bundle.id].plist`
   - `~/Library/Containers/[bundle.id]/`
4. Empty Trash
5. Download fresh from the App Store or official site
6. Reinstall

### Step 9: Read the crash report [T1/T2]

When an app crashes, macOS generates a crash report. Useful for escalation:

1. Open **Console** app (Spotlight: ⌘ + Space → "Console")
2. Sidebar → **Crash Reports**
3. Find the latest report for the affected app
4. The `Exception Type` and stack trace tell you where it crashed

Common exception types:
- `EXC_BAD_ACCESS` — memory issue, often a bug or compatibility problem
- `EXC_CRASH (Code Signature Invalid)` — corrupted or improperly signed app
- `EXC_RESOURCE` — hit a memory or CPU limit

### Step 10: System extension conflicts [T2]

Security software (AV, EDR) and VPNs install system extensions that can conflict:

1. **System Settings** → **Privacy & Security** → **Extensions**
2. Review installed extensions
3. If two security tools are both installed, one likely needs to go
4. Some extensions require Recovery Mode to fully remove

## Escalation criteria

Escalate to **[T2]** if:
- Crash persists after preference reset and reinstall
- Multiple apps from the same vendor failing
- Crash report points to system frameworks (suggests OS-level issue)
- System extension removal required and blocked

Escalate to **[ENG] / vendor support** if:
- Vendor-specific app crash with reproducible steps — open vendor ticket
- Suspected macOS bug — file Apple Feedback

## Preventive notes

- Avoid running multiple AV/EDR tools simultaneously
- Keep apps updated alongside macOS — vendors push compatibility patches with each major OS release
- For business-critical apps, test on a pilot Mac before broad macOS upgrades

## Related guides

- [System preferences and settings issues](./system-preferences.md)
- [Apple ID and iCloud problems](./apple-id-icloud.md)
