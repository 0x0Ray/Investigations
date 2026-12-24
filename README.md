# Investigations

## Objective

This repository contains documented cybersecurity investigations completed through hands-on labs, community exercises, and practical case scenarios.

The objective is to demonstrate how I approach security investigations from initial alert or suspicious activity through evidence gathering, analysis, validation, and conclusion.

Where applicable, findings are mapped to **MITRE ATT&CK** techniques and updated based on feedback received from the **MyDFIR SOC Community**.

## Skills Demonstrated

- Security alert triage and incident investigation
- Log and endpoint analysis
- Evidence collection and correlation
- IOC analysis and enrichment
- Timeline reconstruction
- Network and PCAP analysis
- KQL / SPL query development
- MITRE ATT&CK mapping
- Incident documentation and reporting
- Root cause and impact analysis

## Investigation Methodology

Each investigation should follow the reporting structure below.

### Findings

Summarise the key findings identified during the investigation.

Focus on what was discovered, including suspicious activity, affected systems or users, indicators of compromise, and other relevant evidence.

### Investigation Summary

Provide a concise explanation of what happened based on the available evidence.

The summary should allow someone unfamiliar with the investigation to quickly understand the incident or activity being analysed.

### Who, What, When, Where, Why, How

Answer as many of the following questions as the available evidence allows:

- **Who** — Who was involved or affected?
- **What** — What happened?
- **When** — When did the activity occur, and is it still happening? Include the relevant timezone.
- **Where** — Where in the environment did the activity occur? For example, endpoint, server, account, network segment, application, or cloud environment.
- **Why** — Why did the activity occur? Include the likely objective or root cause where known.
- **How** — How did the activity happen? Describe the attack path, technique, vulnerability, credential compromise, or other method where identified.

If any of these cannot be determined from the available evidence, this should be clearly stated rather than assumed.

### Investigation & Evidence

Document the investigation steps and supporting evidence used to reach the findings.

This may include:

- SIEM queries
- Endpoint telemetry
- Authentication activity
- Process and command-line activity
- Network traffic
- PCAP analysis
- File or hash analysis
- Threat intelligence enrichment
- Screenshots
- Timeline analysis

Where relevant, suspicious behaviours should also be mapped to **MITRE ATT&CK** techniques and sub-techniques.

### Recommendations

Document the actions that should be taken to reduce risk, contain the activity, remediate affected systems, or prevent recurrence.

Recommendations may include:

- Containment actions
- Credential resets or revocation
- Endpoint remediation
- Vulnerability remediation
- Network or firewall changes
- Detection improvements
- Additional monitoring
- Security control improvements
- User or administrator follow-up

## Evidence & Screenshots

Screenshots, queries, logs, and other supporting evidence should be included throughout the investigation where relevant.

Each screenshot should include a short explanation describing what it shows and why it is relevant to the investigation.

Example:

*Ref 1: Suspicious process activity identified during endpoint investigation.*

---

> **Note:** All investigations in this repository are based on labs, simulated environments, or appropriately sanitised scenarios. Sensitive or proprietary information should not be included.
