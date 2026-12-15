# Security Incident Report: Suspected Brute-Force Attack Against Domain Controller

## Findings


| Field | Details
|---|---|
**Incident Date** |	December 13, 2026
| **Alert Severity** | High
| **Compromised Host** | mts-dc.mts.local
| **Internal IP Address** |  192.168.10.8
**Source IP (IOC)** | 94[.]26[.]88[.]52
**IOC Domain** | rdap[.]db[.]ripe[.]net
| **Attack Type** |	Brute-force attack / Unauthorized access
| **Affected Account** | Administrator

## Investigation

On December 13, 2026, at approximately 03:21 UTC, Microsoft Defender XDR generated a high-severity alert indicating a possible account compromise.

During the investigation, we identified evidence that a threat actor had gained unauthorized access to the corporate domain controller, mts-dc.mts.local, using an administrator account.

Prior to the successful login, the attacker performed 58 failed logon attempts against the domain controller. These attempts were recorded on December 12, 2026, between 19:34:00 and 20:06:16 UTC, originating from the suspicious IP address 94[.]26[.]88[.]52. The attacker attempted authentication using multiple account names, including pc, user, and admin.

The sequence of repeated failed authentication attempts followed by a successful administrator login suggests a possible brute-force attack that resulted in unauthorized access to the domain controller.

Further investigation was conducted to identify potential post-compromise activities. However, no evidence of subsequent lateral movement or malicious payload execution was identified on the compromised host during the investigation.

### Who 

An unidentified threat actor operating from the suspicious IP address 94[.]26[.]88[.]52.
### What

A suspected brute-force attack followed by a successful login using an administrator account.

### When 

The first recorded activity associated with the investigation was on December 12, 2026, at 19:34:00 UTC. A successful login was subsequently identified, with a high-severity alert generated on December 13, 2026, at approximately 03:21 UTC.

### Where 
 The targeted system was the corporate domain controller, mts-dc.mts.local, with the internal IP address 192.168.10.8.
### Why

The source IP address was identified as suspicious based on threat intelligence indicating a history of similar activity targeting multiple organizations. This suggests potentially malicious intent and an attempt to gain unauthorized access to the organization's infrastructure.


## Recommendations

Based on the investigation findings, the following remediation actions are recommended:

- **Block the malicious IP address**: Restrict network access from 94[.]26[.]88[.]52 across the organization's perimeter firewall and relevant security controls.

- **Reset compromised credentials**: Immediately reset the password of the compromised administrator account and revoke active sessions or authentication tokens associated with the account. Assess whether additional accounts require password resets based on the investigation findings.

- **Isolate the compromised host**: Isolate the affected domain controller from the network where operationally feasible to prevent further unauthorized access and potential lateral movement. Coordinate isolation with the infrastructure team to avoid disrupting critical domain services.

- **Review privileged account activity**: Audit administrator accounts and investigate suspicious authentication events, privilege changes, and unauthorized account modifications.


## Evidence and Screenshots

The following screenshots and investigation evidence support the findings presented in this report:

Successful Unauthorized Login: KQL query results from Microsoft Defender XDR confirming the successful administrator login from the suspicious source IP address.

![unauthrized successfull logon ](./screenshots/unauthorized-successfull-logons.png)

Threat Intelligence Validation: VirusTotal screenshots showing the reputation and threat intelligence findings associated with the suspicious IP address.

![IP Reputation Threat Intelligence](./screenshots/threat-intelligence-validation.png)

Brute-Force Activity: KQL query results identifying the 58 failed authentication attempts originating from 94[.]26[.]88[.]52.

![Failed Logon Attempts](./screenshots/failed-logon-attempts.png)

Lateral Movement Investigation: KQL query results used to investigate potential lateral movement and subsequent suspicious activity involving the compromised host.

![Lateral Movement Investigation](./screenshots/lateral-movement-investigations.png)

