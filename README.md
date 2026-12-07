## Project Overview

I built an Active Directory home lab to simulate a corporate network environment, practice Windows domain administration, and develop hands-on skills in threat detection and security monitoring.

The lab integrates Active Directory, Splunk, Sysmon, Kali Linux, and Atomic Red Team to simulate attacks, collect security telemetry, and investigate suspicious activities.

![Lab Architecture](./screenshots/LabArchitecture.png)

# The environment consists of four virtual machines distributed across two laptops:

Windows Server 2022 (Domain Controller): Manages domain authentication, users, and organizational units.
Windows 10 (Workstation): Joined to the domain to simulate an employee workstation.
Ubuntu Server 2022 (Splunk Server): Collects, indexes, and analyzes security logs and network telemetry.
Kali Linux: Used to perform network reconnaissance and controlled attack simulations.

All virtual machines were configured with bridged networking to enable communication across the lab and provide internet connectivity.

Implementation
1. Splunk Server Setup
Installed Ubuntu Server 2022 and deployed Splunk Enterprise.
Installed the Splunk Add-on for Sysmon.
Created a dedicated index for storing and analyzing endpoint security logs.
2. Active Directory Configuration
Installed Windows Server 2022 and configured Active Directory Domain Services (AD DS).
Created a new forest with the domain name mydfir.local and promoted the server to a domain controller.
Created two Organizational Units (OUs): IT and HR.
Created two domain user accounts, John Smith and Terry Smith, under each Organizational Unit.
3. Endpoint Configuration
Joined the Windows 10 workstation to the mydfir.local domain.
Enabled Remote Desktop access for the designated domain users.
Installed Sysmon and Splunk Universal Forwarder on both Windows machines.
Configured log forwarding to centralize endpoint security telemetry in Splunk.
4. Attack Simulation

# Brute-Force Attack

Used Kali Linux and Crowbar to simulate a brute-force attack against the tsmith account on the Windows workstation.
Successfully obtained access to the account after multiple failed authentication attempts.
Investigated the resulting authentication events in Splunk to identify failed login attempts and the subsequent successful authentication from the attacker's source IP.

# Account Creation Simulation

Installed Atomic Red Team on the Windows workstation.
Executed Atomic Red Team test T1136.001 – Create Account: Local Account to simulate unauthorized account creation activity.
Generated endpoint telemetry and investigated the resulting events in Splunk to evaluate detection visibility.
Skills & Knowledge Gained

# Through this project, I gained practical experience in:

Active Directory Administration: Deploying domain controllers, configuring forests, managing Organizational Units, creating users, and joining domain workstations.
Security Monitoring: Deploying Splunk, configuring Universal Forwarders, collecting Sysmon telemetry, and building SPL queries.
Threat Detection & Investigation: Identifying brute-force activity, correlating failed and successful authentication events, and investigating suspicious account creation.
Attack Simulation: Using Kali Linux, Crowbar, and Atomic Red Team to generate security events in a controlled environment.
Blue Team & Red Team Fundamentals: Understanding how attack techniques translate into endpoint telemetry and how security monitoring can identify suspicious behavior.
Project Evidence

## Screenshots & Project Evidence

Active Directory OUs: Created IT and HR Organizational Units.

![Aative Directory OUs](./screenshots/active-directory-organizational-units.png)

Domain Verification: Verified the mydfir.local domain.

![Domain Verification](./screenshots/active-directory-organizational-units.png)

Domain Joining: Successfully joined the Windows 10 workstation to the domain.

![Domain Joining](./screenshots/domain-joining.png)

Brute-Force Simulation: Conducted a brute-force attack using Crowbar from Kali Linux.

![Crowbar Brute Force](./screenshots/crowbar-brute-force.png)

Brute-Force Detection: Splunk query identifying failed authentication attempts.

![Splunk Brute Force Detection](./screenshots/splunk-brute-force-detection.png)

Successful Login Detection: Splunk query identifying successful logins from the attacker's source IP.

![Splunk Successful Login Detection](./screenshots/splunk-successful-login-detection.png)