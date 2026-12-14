
# Multi-Stage Domain Controller Compromise: Hands-on-Keyboard Intrusion and Malicious Payload Deployment

##  Findings

| Field | Details |
|---|---|
| **Reporting Date** | December 14, 2026 |
| **Incident Date** | December 3, 2026 |
| **Affected Endpoint** | `mts-dc.mts.local` |
| **Malicious Source IP** | `41[.]209[.]126[.]101` |
| **Suspicious Files** | `WgzOfHko.exe`, `svchost.exe`, `IRPsTqNf.exe` |
| **Severity** | High |
| **Security Platform** | Microsoft Defender XDR |

##  Investigation 

On December 3, 2026, Microsoft Defender XDR generated a high-severity, multi-stage incident classified as a hands-on-keyboard intrusion.

Analysis of `DeviceLogonEvents` confirmed that at **11:52:30 UTC**, an external IP address, `41[.]209[.]126[.]101`, successfully authenticated to the `mts-dc.mts.local` domain controller using the NTLM authentication protocol and an administrator account.

Further investigation revealed additional suspicious activity. At approximately **14:44 UTC**, the threat actor authenticated again and created a randomly named executable, `IRPsTqNf.exe`, directly under `C:\Windows\`.

Approximately 50 seconds later, another suspicious executable named `svchost.exe` was created in `C:\Windows\Temp\`. This is particularly concerning because the legitimate Windows Service Host executable normally resides in `C:\Windows\System32\`. The use of a legitimate Windows process name in an unusual directory may indicate an attempt to masquerade as a trusted system component.

At **14:57:01 UTC**, the previously created `IRPsTqNf.exe` was deleted, potentially indicating an attempt to remove traces of malicious activity.

Microsoft Defender XDR automatically responded to the incident by containing the affected endpoint and disrupting the observed malicious activity.

##  Incident Breakdown (5Ws)

### Who

An unidentified threat actor successfully accessed the domain controller using compromised privileged administrator credentials.

### What

A multi-stage, hands-on-keyboard intrusion involving suspected Impacket-based remote execution, suspicious executable deployment, and potential malicious service registration.

### When

December 3, 2026, beginning at 11:52:30 UTC, with additional suspicious activity observed through 14:57:01 UTC.

### Where

The intrusion targeted the `mts-dc.mts.local` domain controller, originating from the external IP address `41[.]209[.]126[.]101`.

### Why

The observed activity is consistent with an attempt to gain unauthorized access to the corporate environment, potentially enabling lateral movement, further payload deployment, and eventual execution of additional malware. The attacker's ultimate objective has not yet been conclusively established.

##  Recommendations 

- **Block the malicious IP address:** Add `41[.]209[.]126[.]101` to the organization's firewall and network security blocklists to prevent further unauthorized connections.

- **Restrict external access to sensitive services:** Limit unauthorized access to SMB (TCP/445), RPC (TCP/135), and WinRM (TCP/5985 and TCP/5986). Ensure these services are accessible only from trusted administrative networks.

- **Reset compromised credentials:** Immediately reset the affected administrator account's password, revoke active sessions, and investigate potential credential exposure. Assess whether a broader domain-wide credential reset is necessary based on the scope of compromise.

- **Remove malicious artifacts:** Identify and remove any remaining malicious executables, services, scheduled tasks, or other persistence mechanisms from the affected endpoint after preserving relevant forensic evidence.

- **Investigate potential lateral movement:** Review authentication logs, remote process execution events, and network connections across the domain to identify other potentially compromised systems.

- **Conduct a comprehensive security assessment:** Verify the integrity of the domain controller and investigate whether additional payloads or persistence mechanisms remain within the environment.

