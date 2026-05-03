# Windows permission and access problems

## Symptom

- "You don't have permission to access this folder"
- "Access is denied"
- Cannot save files to a network share
- Mapped drive shows but contents are inaccessible
- Application fails with "Operation requires elevation"
- Cannot install software despite being a local admin
- Recently moved/restored files are read-only

## Likely causes

1. NTFS permissions explicitly denied or missing
2. Share permissions overriding NTFS (or vice versa)
3. User Account Control (UAC) blocking elevation
4. File ownership belongs to a different user/SID
5. Active Directory group membership not updated
6. Inherited permissions broken after a copy/move operation
7. File or folder marked read-only at the attribute level

## Permission model quick reference

For network resources, the **most restrictive** of share and NTFS permissions applies.

| Layer | Where set | Applies to |
|-------|-----------|-----------|
| Share permissions | Right-click folder → Properties → Sharing → Advanced Sharing → Permissions | Network access only |
| NTFS permissions | Properties → Security tab | Both local and network access |
| File attributes | Properties → General → Attributes (Read-only, Hidden) | All access |

For local files, only NTFS and attributes apply.

## Resolution steps

### Step 1: Confirm what the user is trying to do [T1]

- Local file or network share?
- Read, write, or execute?
- Was this working before? What changed?
- Is the user in the right AD group? (Check group membership has actually replicated.)

### Step 2: Check effective permissions [T1]

1. Right-click the file/folder → **Properties** → **Security**
2. Click **Advanced** → **Effective Access** tab
3. Click **Select a user** → enter the user's account
4. Click **View effective access**

This shows exactly what the user can do, accounting for nested groups and inherited permissions.

### Step 3: Verify AD group membership refreshed [T1]

If the user was just added to a security group, their token may not have refreshed.

Have them:
1. Sign out completely (not just lock)
2. Sign back in

Or from an elevated cmd:

```
gpupdate /force
klist purge
```

Then sign out and back in. For Kerberos token issues, signing out is required to reissue.

### Step 4: Take ownership (if appropriate) [T1]

If the file/folder has no accessible owner (common after restoring from backup or migrating from another machine):

1. Right-click → **Properties** → **Security** → **Advanced**
2. Next to **Owner**, click **Change**
3. Enter the correct user or group → **Check Names** → **OK**
4. Check **Replace owner on subcontainers and objects**
5. Click **OK** and let it propagate

Or via command line:

```
takeown /f "C:\path\to\folder" /r /d y
icacls "C:\path\to\folder" /grant "DOMAIN\username:(OI)(CI)F" /t
```

**Caution:** Only take ownership when authorized. Don't override permissions on shared corporate data without manager approval.

### Step 5: Reset permissions to defaults [T1]

For user profile folders that have lost inheritance:

```
icacls "C:\Users\[username]" /reset /T /C
```

This re-applies inheritance from parent. Use with care on system folders.

### Step 6: UAC and elevation issues [T1]

If the user is a local admin but apps still prompt or fail:

1. Confirm the user is in the local **Administrators** group:
   ```
   net localgroup Administrators
   ```
2. Check if "Run as administrator" is required for the specific app — set on the executable's **Compatibility** tab
3. If domain policy disables UAC elevation prompts, contact the domain admin
4. For installers: right-click installer → **Run as administrator**

### Step 7: Read-only attribute removal [T1]

If files copied from external media are marked read-only:

```
attrib -r "C:\path\to\folder\*" /s /d
```

`/s` recurses subfolders, `/d` includes folders themselves.

### Step 8: Network share specifics [T1]

For "Access denied" on network shares:

1. From the user's machine, test access:
   ```
   net use Z: \\server\share
   ```
2. If it fails with bad credentials, clear cached credentials:
   - **Control Panel** → **Credential Manager** → **Windows Credentials** → remove stored entry
3. Re-map drive and re-authenticate
4. From the file server, verify both **Share** and **NTFS** permissions grant access

## Escalation criteria

Escalate to **[T2]** if:
- Effective permissions look correct but access still denied
- Issue affects multiple users on the same resource
- Domain group changes not replicating after 1+ hour
- Suspect group nesting or AD trust issues

Escalate to **[ENG] / domain admin** if:
- File server-side permissions need correction and user lacks delegated rights
- Trust relationship issues between domains
- DACL corruption requiring SDDL rebuild

## Preventive notes

- Always grant permissions via security groups, never directly to user accounts
- Document permission baselines for departmental shares
- Use **Share** permissions of "Authenticated Users: Full Control" and let NTFS handle granular control
- Audit failed access events in security logs to spot misconfigurations early

## Related guides

- [User profile corruption](./user-profile-corruption.md)
