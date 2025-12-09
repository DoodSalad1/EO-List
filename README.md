## EO List (Chrome Extension)

Adds an "EO ASAP" button on the VR roster page and automatically joins the Early Out list at the earliest possible moment (2 hours before the shift start).

Portal: `https://vr.hollywoodcasinocolumbus.com/ess/Default.aspx?#/roster`

### Installation

#### 1. Load the Chrome Extension
- Open Chrome → `chrome://extensions` → enable Developer Mode → Load Unpacked → select this folder.
- Navigate to the roster page and open any shift. In the modal, click the injected "EO ASAP" button.

#### 2. Install Native Messaging Host (macOS) - Optional but Recommended
For system-level scheduling that works even when Chrome is closed:
```bash
cd native-host
./install.sh
```

**Why install the native host?**
- Scheduled EOs run even when Chrome is closed or your Mac was asleep
- Uses macOS launchd for reliable system-level scheduling
- Automatic job cleanup after execution
- Zero impact on existing extension functionality

Without the native host, scheduled EOs only work when Chrome is running.

### How it works
- The content script parses the selected shift's date and start time from the modal.
- If EO is already available, it immediately clicks "EO List" → "Submit".
- If EO opens in the future, it schedules both:
  - A Chrome alarm (works when Chrome is open)
  - A system-level launchd job (works when Chrome is closed) - *requires native host*
- When the alarm fires, a tab is opened on the roster and the automation locates the shift, opens it, and clicks "EO List" → "Submit".

### Features
- **Smart Detection**: Automatically detects if you're already on the EO list (prevents duplicate submissions)
- **Universal Status Panel**: Shows EO status on all VR pages including login screen
- **Success Verification**: 4-layer verification system confirms successful EO submission
- **Performance Optimized**: Sub-200ms submission times with intelligent button caching
- **Retry Logic**: Automatic retry on failures with infinite loop protection
- **System-Level Scheduling**: Works even when Chrome is closed (with native host installed)

### Notes
- If your session is signed out at alarm time, a notification will ask you to log in, then the extension will retry on the next minute.
- You can adjust text selectors in `src/clicker.js` and `src/content.js` if the portal markup differs.
- For detailed documentation and troubleshooting, see `CLAUDE.md`


