# duo-mfa-windows-servers
Deployed Duo two-factor authentication (MFA) for Windows Logon and RDP across 42 Windows Server 2022 instances and 6 Windows 11 dev VMs. Extended existing Duo tenant to secure interactive logins with fail-closed policy, offline access, and Group Policy deployment. January 2025.

# Duo Two-Factor Authentication Implementation for Windows Servers and Workstations

## Project Overview
This project involved deploying and configuring **Duo Authentication for Windows Logon and RDP** across **42 Windows Server 2022** instances and **6 Windows 11 virtual machines** used for development and testing. The primary goal was to enhance security by requiring **two-factor authentication (2FA/MFA)** for interactive logins, including both local console access and Remote Desktop Protocol (RDP) sessions. After implementation, users must enter their Windows credentials followed by a Duo secondary authentication (e.g., Duo Push, phone call, or passcode) to successfully log in.

This setup protects against credential theft by adding a second verification step, significantly reducing the risk of unauthorized access even if passwords are compromised.

**Date Completed:** 2nd week of January 2025  
**Scope:** 
- 42 production Windows Server 2022 instances
- 6 Windows 11 VMs (development and testing environments)  

**Key Benefits:**
- Enforces MFA for RDP and console logons across the entire targeted fleet.
- Supports automatic Duo Push for seamless user experience.
- Supports secure offline access via activated Duo Mobile passcodes or compatible security keys.
- Leverages existing Duo tenant (previously used for VPN authentication), avoiding the need for a new account and simplifying user enrollment.

**Project Owner/Author:** Charlie Hofner  
**LinkedIn Profile:** [https://www.linkedin.com/in/charlie-hofner/](https://www.linkedin.com/in/charlie-hofner/)

## Prerequisites
Since an existing Duo tenant was already in use for VPN authentication:

1. **Duo Admin Panel Setup:**
   - Created a new protected application in the existing Duo Admin Panel: Selected "Microsoft RDP" (which also covers Windows Logon integration).
   - Enabled Offline Access in the application settings.
   - Noted the new application's **Integration Key**, **Secret Key**, and **API Hostname**.
   - Users were already enrolled in Duo from prior VPN usage, minimizing enrollment efforts.

2. **System Requirements:**
   - All systems: Windows Server 2022 or Windows 11 (fully supported by Duo versions 4.2.0+).
   - Administrative access to each system.
   - Internet connectivity for Duo cloud service (or configure proxy if needed).
   - Backup each server/VM (strongly recommended in case of lockout).
   - Have BitLocker recovery key available (for potential Safe Mode recovery).

3. **User Preparation:**
   - Leveraged existing Duo enrollments; users activated offline access on their devices post-deployment.
   - Tested with a pilot group/system first.

4. **Download Installer:**
   - Obtained the latest **Duo Authentication for Windows Logon** installer (MSI, version 4.2.0 or later) from the Duo Admin Panel (ensuring full support for Windows Server 2022 and Windows 11).

## Installation and Configuration Steps
Installation was performed across all 48 systems (42 servers + 6 Windows 11 VMs). For efficiency, a combination of manual installation on critical systems and Group Policy-based deployment was used where feasible. Server restarts were scheduled after hours, following the completion of daily backups to minimize disruption.

### Step 1: Run the Installer
- Log in as a local/domain administrator.
- Run the Duo Windows Logon MSI with elevated privileges.

### Step 2: Enter Duo Integration Details
- **Integration Key:** [New Integration Key for Windows Logon/RDP]
- **Secret Key:** [Corresponding Secret Key]
- **API Hostname:** [e.g., api-xxxxxxxx.duosecurity.com] (same as existing tenant)

### Step 3: Configure Options
Key settings applied consistently across all systems:
- **Bypass Duo authentication when offline (FailOpen):** Disabled (fail closed for higher security; users rely on activated offline access for disconnected scenarios).
- **Use auto push to authenticate if available:** Enabled (sends automatic Duo Push after primary credentials).
- **Only prompt for Duo authentication when logging in via RDP:** Disabled (requires MFA for both RDP and local console logons on servers and workstations).
- **Enable Smart card support:** [Optional – Disabled unless needed].
- Other options (e.g., UAC elevation protection): Configured as needed.

For bulk deployment:
- MSI deployed via Group Policy Software Installation.
- Configuration enforced using Duo Administrative Template (ADMX) files in Group Policy under **Computer Configuration > Policies > Administrative Templates > Duo Authentication for Windows Logon**.

### Step 4: Post-Installation
- Reboot required on some systems for full effect (conducted after-hours post-backup).
- Verified registry settings under `HKLM\Software\Duo Security\DuoCredProv`.
- Users prompted to activate offline access on first successful online login.

## Testing
1. **RDP Login Test:** Performed on multiple servers and Windows 11 VMs.
   - Connect via RDP.
   - Enter Windows credentials → Approve Duo Push → Successful login.

2. **Local Console Test:** Verified on physical servers and VM consoles.

3. **Offline Behavior:** Tested fail-closed with offline access activated.
   - Simulated offline mode.
   - Generated passcode in Duo Mobile app (from activated account entry) → Entered passcode → Successful login.

4. **Edge Cases:** Password changes, locked accounts, multiple concurrent sessions, UAC prompts.

## User Experience
- **Online:** After primary credentials, Duo prompt appears with automatic Push to enrolled devices.
- **Offline:** After primary credentials, prompt for offline passcode (generated from Duo Mobile) or security key.
- Fallback options: Phone call, passcode, etc. (online only).
- Consistent experience across Server 2022 and Windows 11 systems, with minimal disruption due to pre-existing Duo enrollments.
- Offline access activation: Prompted automatically after successful online login; users scan QR code with Duo Mobile or insert security key.

## Important Notes and Best Practices
- **Access Context:** Access to these servers and development VMs is restricted exclusively to IT staff, who are fully aware of the implications of the fail-closed configuration and the recovery procedures.
- **Fail Mode Rationale:** FailOpen was intentionally disabled to maintain high security. In the event of Duo service unavailability or connectivity issues preventing authentication (which did not occur during rollout), IT staff can recover access via Safe Mode boot (bypassing Duo) to troubleshoot or temporarily adjust configuration. Given the controlled access and that any such outage would likely indicate broader infrastructure issues, the risk of temporary lockout was deemed acceptable and lower priority than potential security exposure.
- **Offline Access:** Enabled and activated for users. Provides secure login via Duo Mobile passcodes or compatible security keys when systems cannot reach Duo cloud service. Refreshes automatically on online authentications.
- **Existing Tenant Advantage:** Reusing the current Duo tenant ensured seamless user experience and centralized management/policy application.
- **Safe Mode Bypass:** MFA bypassed in Safe Mode – physical/security controls and IT-only access mitigate risks.
- **Recovery:** Safe Mode boot available for uninstall/config changes if needed.
- **Updates:** Plan regular updates to latest Duo client for security and feature improvements.
- **Policy Alignment:** Duo Admin Panel policies (e.g., allowed factors, remembered devices, offline access groups) applied uniformly across VPN and Windows Logon protections.
- **Troubleshooting:** Event Viewer logs, Duo debug logging when needed.

## References
- Official Duo Documentation: [Duo Authentication for Windows Logon & RDP](https://duo.com/docs/rdp)
- Offline Access Guide: [Duo Offline Access](https://duo.com/docs/rdp-offline)
- Windows 11 / Server 2022 Notes: Confirmed compatibility in latest Duo release notes.
- Group Policy Deployment: [Duo WinLogon GPO Guide](https://duo.com/docs/winlogon-gpo)

---

*This project successfully extended existing Duo MFA protection from VPN logins to interactive logons on all targeted Windows systems, with secure offline authentication support and a deliberate fail-closed posture appropriate for the IT-only access model.*
