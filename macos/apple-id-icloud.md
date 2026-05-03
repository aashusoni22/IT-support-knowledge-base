# Apple ID and iCloud problems

## Symptom

- Repeated prompts to sign in to Apple ID / iCloud
- "This Apple ID has not yet been used with the App Store" loop
- iCloud Drive not syncing or showing outdated files
- "Verification failed" or "Cannot connect to Apple ID server"
- Two-factor authentication codes not arriving
- Apps purchased on another device not appearing
- Photos / Notes / Mail showing on iPhone but not Mac (or vice versa)
- Locked out of Apple ID after too many failed attempts

## Likely causes

1. Network or DNS issue blocking Apple authentication servers
2. System date/time incorrect (auth fails on time skew)
3. Two-factor authentication trust expired
4. iCloud sync paused or quota exceeded
5. Multiple Apple IDs in use across services
6. macOS Keychain corruption
7. Apple system status outage

## First check: Apple system status

Before deep troubleshooting, check **apple.com/support/systemstatus**. iCloud, App Store, and Apple ID services occasionally have outages — saves time chasing a non-issue.

## Resolution steps

### Step 1: Verify date and time [T1]

Apple authentication is time-sensitive. If the clock is off:

1. **System Settings** → **General** → **Date & Time**
2. Enable **Set time and date automatically**
3. Confirm timezone is correct

### Step 2: Sign out and back in [T1]

Often resolves persistent sign-in prompts:

1. **System Settings** → **Apple ID** → scroll to bottom → **Sign Out**
2. When prompted, choose to **keep a copy** of iCloud data on this Mac
3. After sign-out completes, sign back in

For App Store specifically:

1. Open **App Store** → menu → **Account**
2. **Sign Out**, then sign back in

### Step 3: Trust the device again [T1]

If two-factor codes aren't arriving:

1. Confirm the user has access to a trusted device (iPhone, iPad, another Mac)
2. On a trusted device: **Settings** → **[Apple ID]** → **Password & Security** → **Get Verification Code**
3. Use this code to sign in on the Mac
4. After signing in, the Mac will be added as trusted

If no trusted device available, use **appleid.apple.com** → **Sign In** → **Didn't get a verification code** → use SMS to the trusted phone number.

### Step 4: Reset Apple ID password [T1]

If the user has forgotten their password or believes it's compromised:

- On the Mac: **System Settings** → **Apple ID** → **Sign-In & Security** → **Change Password**
- On the web: **iforgot.apple.com**

### Step 5: iCloud sync troubleshooting [T1]

If specific apps aren't syncing:

1. **System Settings** → **Apple ID** → **iCloud** → **iCloud Drive** → confirm enabled
2. Check **Apps Using iCloud** — toggle off the affected app, wait 30 seconds, toggle back on
3. Check storage at the bottom — if iCloud quota is full, sync silently fails

For iCloud Drive specifically:

```
killall bird
```

`bird` is the iCloud sync daemon. Killing it forces a restart of sync.

For Photos:

1. Open **Photos** → menu → **Settings** → **iCloud**
2. Toggle **iCloud Photos** off, wait, toggle on
3. Note: this triggers a re-sync that can be slow

### Step 6: Keychain repair [T1]

Persistent password prompts often stem from Keychain:

1. Open **Keychain Access** (Spotlight: ⌘ + Space → "Keychain")
2. Menu: **Keychain Access** → **Settings** → **Reset My Default Keychain**

**Caution:** This creates a new login keychain. The old one remains as a backup but stored credentials in the old keychain won't auto-fill until manually unlocked.

### Step 7: DNS and connectivity check [T1]

If "Cannot connect to Apple ID server":

- Confirm internet works in general
- Test access to `appleid.apple.com` in a browser
- Switch DNS to `1.1.1.1` or `8.8.8.8` temporarily ([see connectivity guide](./connectivity.md))
- Some corporate firewalls block Apple's authentication endpoints — check with network admin

### Step 8: Locked out of Apple ID [T1/T2]

If "Apple ID is locked":

1. Visit **iforgot.apple.com**
2. Enter the Apple ID
3. Follow recovery — typically requires the trusted phone number or trusted device
4. If account recovery is needed, Apple may take 24+ hours to verify identity

For corporate-managed Apple IDs (Managed Apple ID via Apple Business Manager): escalate to the Apple Business Manager admin.

## Escalation criteria

Escalate to **[T2]** if:
- User is locked out and cannot recover via standard self-service
- Sync issues persist across multiple apps after standard resets
- Suspected MDM profile interfering with iCloud (e.g., iCloud disabled by policy)

Escalate to **[ENG] / Apple Business Manager admin** if:
- Managed Apple ID requires admin reset
- Federated authentication issue (Microsoft Entra ID + ABM)
- Suspected Apple service-side issue beyond simple outage

## Preventive notes

- Encourage users to keep two trusted devices configured
- Document corporate Apple ID conventions (which apps use personal vs. Managed Apple IDs)
- Verify iCloud quota proactively for users with large libraries

## Related guides

- [System preferences and settings issues](./system-preferences.md)
- [Connectivity issues](./connectivity.md)
