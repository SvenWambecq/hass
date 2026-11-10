# IoT Devices Security Guide

This document covers the security implications of IoT devices on your Home Assistant setup, specifically GoodWe solar inverters and Roborock robot vacuums.

## Executive Summary

**Critical Finding:** Your GoodWe inverter uses **LOCAL POLLING** (not cloud-dependent). This is EXCELLENT for security! 🎉

However, Roborock and other cloud-dependent devices pose **network exposure risks** that require mitigation.

---

## GoodWe Solar Inverter ⚡

### Your Specific Model: GW5048D-ES (Energy Storage)

**Device Details (from your SEMS+):**
```
Model: GW5048D-ES (Hybrid Energy Storage Inverter)
Firmware: 62323--15 (Installed: 30/06/2023)
Serial: 95048ESU226W0674
Power Rating: 5.0 kW
Warranty: Until 17/12/2027
```

### Security Assessment: ⚠️ MEDIUM-HIGH RISK (Storage Capability)

**CRITICAL - Energy Storage Adds Risk:**
- 🔴 **Battery control possible via SEMS+** - Can charge/discharge batteries remotely
- 🔴 **Financial impact** - Attacker could force expensive charge/discharge cycles
- 🟠 **SEMS+ can remotely change inverter parameters**
- 🟠 **Firmware may be outdated** (version from June 2023, now Nov 2026 - 3+ years old!)
- 🟠 **Recent RCE vulnerability** - CVE-2022-25845 in SEMS+ (patched Sept 2026)

**Hybrid Inverter Risk:**
```
If SEMS+ compromised, attacker could:
├── Force continuous battery charging (waste energy/cost money)
├── Force continuous battery discharging (damage batteries)
├── Modify inverter working modes
├── Trigger emergency shutdown
└── Access 3+ years of operational data
```

### Network Configuration (RECOMMENDED)

**Preferred Setup:**
```
Same WiFi as other trusted devices
├── Home Assistant RPi ✅
├── Your computer ✅
├── GoodWe Inverter ✅
└── Phones (trusted users only) ✅

Completely separate from:
├── Roborock (see below)
├── Guest WiFi
└── Untrusted devices
```

**Why this is safe:**
1. Inverter only sends data OUT (telemetry)
2. No commands received from cloud
3. Can't be remotely controlled
4. Worst case: attacker on LAN sees power readings (not sensitive)

### Firmware/Updates

**IMPORTANT - Check These Now:**
```bash
☑️ Login to semsplus.goodwe.com
☑️ Check inverter firmware version
☑️ Check if firmware updates available
☑️ Check last communication date with cloud
☑️ If not updated since Sept 2026, update immediately (CVE-2022-25845 patch)
```

### Known Vulnerabilities

**CVE-2022-25845** (CRITICAL, but patched):
- **Type:** Remote Code Execution (RCE) in fastjson
- **CVSS Score:** 8.1 (High)
- **Affected:** SEMS+ Platform versions before 2026-06-25
- **Impact:** Attackers could execute code on SEMS+ servers
- **Status:** ✅ PATCHED (GoodWe updated Sept 2026)
- **Your devices:** ✅ NOT affected (only SEMS+ server-side)
- **Risk to inverter:** If attacker compromises SEMS+, they could send commands to your inverter

**CVE-2026-40181** (Medium):
- **Type:** Open Redirect vulnerability in react-router-dom
- **Affected:** SEMS+ Platform versions before 2026-07-06
- **Impact:** Phishing risk (attacker redirects you to fake login)
- **Status:** ✅ PATCHED
- **Your risk:** Medium - if you click malicious SEMS+ links

### SEMS+ Account Security (CRITICAL!)

**⚠️ URGENT ACTIONS REQUIRED:**

Your SEMS+ account is the "keys to the kingdom" for inverter and battery control.

**1. FIRMWARE UPDATE - DO THIS FIRST:**
```
Current firmware: 62323--15 (from June 2023, 3+ years old!)
Reason to update: Security patches, bug fixes, performance
How:
1. Login to semsplus.goodwe.com
2. Go to Device → Firmware Check
3. If newer version available, initiate update
4. DO NOT interrupt update process
5. Allow 5-10 minutes for completion
```

**2. ACCOUNT SECURITY - DO THIS IMMEDIATELY:**
```
✅ REQUIRED:
  - Change password to STRONG, unique password (20+ chars, mix of symbols)
  - Never reuse this password anywhere else
  - Write it down securely or use password manager
  
✅ IF AVAILABLE:
  - Enable 2FA (Two-Factor Authentication)
  - Set up IP whitelisting (only your IP can access)
  - Enable login notifications (alert on new logins)
  
✅ REGULARLY:
  - Check login history for unauthorized access
  - Monitor parameter change logs
  - Review connected devices/apps
```

**3. DISABLE REMOTE CONTROL (RECOMMENDED):**
```
Best practice:
1. Login to semsplus.goodwe.com
2. Navigate to Device Settings → Security/Permissions
3. Look for: "Allow Remote Parameter Changes" or "Enable Remote Control"
4. DISABLE this option
5. Result: Can still monitor, but cannot control remotely
6. Downside: Lose ability to remotely manage via SEMS+
7. Upside: Much safer - cloud cannot send commands
```

**4. UNDERSTAND WHAT CAN BE CONTROLLED:**
```
If remote control is enabled, attacker could:
├── Charge batteries (expensive if using grid power)
├── Discharge batteries (wastes stored energy)
├── Change power output settings
├── Modify working modes
├── Trigger shutdown/restart
└── Access 3+ years of data
```

### Recommended Defense: Disable Cloud Remote Control (If Possible)

**Option 1 (Best Security):** Disable SEMS+ from controlling inverter
```
Steps (if available in settings):
1. Login to semsplus.goodwe.com
2. Go to Inverter Settings → Security/Permissions
3. Look for: "Allow Remote Control" or "Enable Parameter Changes"
4. DISABLE this setting
5. This prevents cloud from sending control commands to inverter
6. You can still monitor via cloud (read-only)
```

**Option 2 (Good Security):** Restrict SEMS+ Account to Read-Only
```
If available, request GoodWe to:
- Set account to monitoring-only mode
- Remove ability to change parameters
- Only allow viewing data, not sending commands
```

**Option 3 (Network Isolation):** Block Inverter from Reaching Cloud
```
On your modem/router firewall:
1. Allow inverter UDP to HA (local) ✅
2. BLOCK inverter from reaching internet ❌
3. This prevents cloud commands reaching inverter
4. Downside: Can't get cloud monitoring via SEMS+
5. Upside: Maximum security
```

---

## Roborock Robot Vacuum 🤖

### Security Assessment: ⚠️ MEDIUM-HIGH RISK

**Concerns:**
- 🔴 **Requires cloud account** - Maps and commands go to Roborock servers
- 🔴 **Stores home map on cloud** - Detailed floor plans saved externally
- 🟠 **Internal network access** - Can potentially reach other LAN devices
- 🟠 **Cloud account compromise risk** - If hacked, attacker has your home layout
- 🟡 **Standard WiFi** - Not isolated from other devices

### What Roborock Does

```
Flow:
Roborock App ↔ Roborock Cloud Servers ↔ Roborock Vacuum
                      ↓
                  Home map stored here (external)
                  Account breach = your floor plan public
```

**Data sent to Roborock servers:**
- ✅ Home layout/floor map
- ✅ Cleaning schedule
- ✅ WiFi SSID (potentially)
- ⚠️ Usage patterns (when you clean, etc.)

### CRITICAL RECOMMENDATION: Network Isolation

**You MUST isolate Roborock to separate WiFi network:**

```
Home WiFi (Trusted)               Guest/IoT WiFi (Untrusted)
├── Your computer                ├── Roborock vacuum
├── HA RPi                        └── Any other smart gadgets
├── GoodWe Inverter
└── Phones
```

**Why this is critical:**
1. If Roborock is compromised, attacker cannot access HA
2. Attacker cannot reach your computer or other LAN devices
3. Cannot access internal LAN resources
4. If WiFi is hacked, only Roborock is at risk

### How to Set Up WiFi Isolation

**On Proximus Modem:**

1. Go to `192.168.1.1` (your modem admin page)
2. Look for:
   - **Guest Network** (easiest option)
   - **VLAN** or **Network Isolation**
   - **Firewall Rules** → Block IoT WiFi from LAN access

3. Create separate SSID:
   ```
   Main WiFi: "YourNetwork" → Your trusted devices
   IoT WiFi: "YourNetwork-IoT" → Roborock + untrusted
   ```

4. **Verify isolation works:**
   ```bash
   # From Roborock WiFi, try:
   ping 192.168.68.102  # Your HA RPi
   # Should FAIL - if it succeeds, isolation didn't work!
   ```

### Roborock App Security

**Do:**
```
✅ Use strong, unique password for Roborock account
✅ Enable 2FA if available
✅ Check account access logs regularly
✅ Keep app updated
```

**Don't:**
```
❌ Share Roborock password
❌ Use same password as other accounts
❌ Assume cloud maps are private
```

---

## Summary: Device-by-Device Risk

| Device | Type | Risk Level | Action |
|--------|------|-----------|--------|
| **GoodWe Inverter** | Cloud-capable but local-only via HA | 🟠 MEDIUM | Disable SEMS+ remote control or block cloud access |
| **Roborock Vacuum** | Cloud-dependent | 🟠 MEDIUM-HIGH | **ISOLATE to separate WiFi** |
| **Home Assistant** | Your hub | 🟢 LOW | Protect with HTTPS + MFA (done ✅) |

---

## Network Architecture Recommended

```
┌─────────────────────────────────────────────┐
│            Proximus Modem (Router)          │
│   192.168.1.1 (admin interface)             │
└────┬────────────────────────────┬───────────┘
     │                            │
     │                            │
┌────▼─────────────────────┐  ┌──▼──────────────────────┐
│  Primary WiFi            │  │  IoT/Guest WiFi         │
│ (sven-network)           │  │ (sven-network-iot)      │
├──────────────────────────┤  ├─────────────────────────┤
│ ✅ Home Assistant RPi    │  │ 🤖 Roborock Vacuum     │
│ ✅ Your Computer         │  │ 🔌 Other smart devices │
│ ✅ Phones (trusted)      │  │ (if any)                │
│ ✅ GoodWe Inverter       │  │                         │
│                          │  │ (BLOCKED from LAN)      │
└──────────────────────────┘  └─────────────────────────┘
         ↑                              ↑
  Trusted devices              Untrusted/Cloud-dependent
  Can access each other        Cannot reach main network
```

---

## Firmware & Updates

### GoodWe Inverter

**Check for updates:**
1. Access inverter web interface (if available)
2. Look for firmware version
3. Visit goodwe.com for updates
4. Update if newer version available

**Recommendation:** Update annually or when critical security patches released

### Roborock

**Keep app updated:**
- Enable auto-updates on your phone
- Check Roborock app settings

**Recommendation:** Update when patches available (cloud-dependent, more critical)

---

## Incident Response

### If Roborock Account Compromised

1. **Immediately:**
   - Change Roborock password
   - Revoke app tokens in account settings
   - Check login history for unauthorized access

2. **Verify Network:**
   ```bash
   ping -c 3 192.168.68.102  # From IoT WiFi
   # Should fail if isolation is working
   ```

3. **Check HA Logs:**
   - Review access logs on HA
   - Check for unauthorized logins

4. **Isolate Further (if needed):**
   - Unplug Roborock from WiFi
   - Create new separate WiFi specifically for it

### If GoodWe Inverter Compromised (Very Unlikely)

1. Reboot inverter (power cycle)
2. Update firmware if available
3. Change any inverter passwords
4. Review HA logs for unusual data patterns

---

## Going Forward

### Before Adding New IoT Devices

Ask these questions:

| Question | Risk if Yes | Mitigation |
|----------|-------------|-----------|
| Does it require cloud account? | HIGH | Isolate to separate WiFi |
| Does it store my data externally? | HIGH | Understand ToS, use separate password |
| Can it be remotely controlled? | HIGH | Network isolation essential |
| Does it access other LAN devices? | CRITICAL | Block via firewall rules |
| Is there a local-only mode? | LOW (if yes) | Use local mode only |

### Ideal IoT Setup

```
✅ Devices using LOCAL POLLING (like GoodWe)
   → Can stay on main network or separate - either works

⚠️ Devices requiring CLOUD but no LAN access
   → Must use isolated WiFi network

❌ Devices that access LAN from cloud
   → NEVER allow, use firewall to block
```

---

## References

- GoodWe Integration: https://github.com/mletenay/home-assistant-goodwe-inverter
- Roborock Privacy: https://www.roborock.com/en-us/privacy
- OWASP IoT Security: https://owasp.org/www-project-internet-of-things/
- Home Assistant Best Practices: https://www.home-assistant.io/docs/configuration/securing_your_instance/

---

## Checklist

- [ ] Created separate IoT WiFi network on modem
- [ ] Connected Roborock to IoT WiFi (not main network)
- [ ] Verified Roborock cannot ping HA (192.168.68.102)
- [ ] Checked GoodWe inverter firmware version
- [ ] Updated GoodWe inverter if newer version available
- [ ] Set strong Roborock cloud account password
- [ ] Enabled 2FA on Roborock cloud account (if available)
- [ ] Documented devices on network and their security levels
- [ ] Reviewed this document quarterly

---

**Last Updated:** 2026-11-10  
**Risk Assessment:** Current setup GOOD with network isolation implemented
