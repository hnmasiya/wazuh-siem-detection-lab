# Wazuh SIEM Detection Engineering Environment

**SOC / SIEM / Detection Engineering**

Custom Wazuh SIEM detection rules for Active Directory threat events, with MITRE ATT&CK mapping and log-analysis workflows.

### Recruiter Quick View

- **Focus:** SOC operations, SIEM, detection engineering and Windows/Active Directory monitoring
- **Platform:** Wazuh
- **Framework:** MITRE ATT&CK — T1078 Valid Accounts
- **Workflow:** Windows/AD telemetry → detection rule → alert → analyst investigation
- **Evidence boundary:** Standalone companion lab; broader evidence is maintained in the main cybersecurity portfolio

> **Portfolio note:** This is a focused standalone companion repository. The authoritative recruiter-facing portfolio and broader Wazuh evidence are maintained in [hnmasiya/cybersecurity-portfolio](https://github.com/hnmasiya/cybersecurity-portfolio), particularly under `SIEM/Wazuh/` and `SOC/Flagship-Investigation/`.

## Scope

This repository is intentionally lightweight and focused on the original Wazuh detection-engineering concept. The main portfolio contains the expanded evidence, live endpoint integration, investigation work and newer detection-validation artifacts.

## Security Workflow

```text
Windows / AD Security Events
          ↓
      Wazuh SIEM
          ↓
 Custom Detection Rules
          ↓
     Alert Analysis
          ↓
 MITRE ATT&CK Mapping
          ↓
 Investigation / Response
```

## Core Skills Demonstrated

- SIEM monitoring
- Detection engineering
- Windows / Active Directory security
- MITRE ATT&CK mapping
- Security-event analysis
- SOC alert investigation

## Evidence Boundary

This repository documents a hands-on security lab and should not be interpreted as evidence of production SOC employment. Simulated or lab-generated activity is kept distinct from professional experience.

## Author

**Hazvinei Nomatter Masiya**  
Cybersecurity · SOC Operations · Detection Engineering

[Main cybersecurity portfolio](https://github.com/hnmasiya/cybersecurity-portfolio) · [GitHub profile](https://github.com/hnmasiya)

## Lab write-up

**What I tested:** a custom Wazuh rule for members added to Domain Admins, Enterprise Admins or Schema Admins (Windows events 4728 and 4756).

**What I found:** my first version used `if_sid` with a Windows event ID, which Wazuh reads as a parent rule number. The rule now matches on the event ID and group name fields. The earlier version is kept in the file as a comment.

**What I'd fix next:** test the corrected rule with `wazuh-logtest` and a lab event, then add the alert as evidence. It has not been tested yet.

## Tested evidence elsewhere

The corrected rule above is not yet tested. My tested Wazuh detections use different rules and are in the main portfolio:

- [LSASS memory access: Sysmon and Wazuh case study](https://github.com/hnmasiya/cybersecurity-portfolio/blob/main/SOC/Flagship-Investigation/LSASS-Sysmon-Wazuh-Case-Study.md)
- [Attack simulation and detection lab with captured alerts](https://github.com/hnmasiya/cybersecurity-portfolio/tree/main/Offensive-Security/Attack-Simulation-Detection-Lab)
