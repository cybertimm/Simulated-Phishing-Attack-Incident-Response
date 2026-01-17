# Simulated-Phishing-Attack-Incident-Response
Phishing-to-malware scenario with log-based investigation, IOC extraction, and response documentation.

## Overview
This project documents a simulated phishing attack that led to malware execution on a Windows endpoint.  
I handled the incident end-to-end — from detection and alert triage to investigation, IOC extraction, and response documentation — using Splunk and generated log data.

The purpose of this project is to demonstrate how I approach real SOC incidents, not just tool setup.

## Scenario Summary
In this simulation, an employee received a phishing email containing a malicious attachment disguised as a legitimate business document.  
After the attachment was opened, suspicious process execution and outbound network activity were observed on the user’s workstation.

Splunk alerts triggered based on this behavior, which initiated my investigation.


## Objectives
- Detect phishing-related malware activity using SIEM alerts
- Investigate endpoint, email, and network logs
- Correlate events across multiple data sources
- Extract and document indicators of compromise (IOCs)
- Apply and document incident response actions
- Identify detection gaps and improvement opportunities


## Tools & Technologies Used
- **Splunk Enterprise**
- Windows Security Logs
- Sysmon Logs
- Simulated Email Gateway Logs
- Generated CSV and JSON datasets


## Log Sources
I ingested and analyzed the following log sources in Splunk:

- Email logs (sender, recipient, attachment name, delivery status)
- Windows Security logs (authentication and process activity)
- Sysmon logs (process creation and network connections)
- Network metadata (destination IP addresses and ports)

All logs used in this project were **synthetically generated** to closely mimic real enterprise environments.


## Detection & Alerting
I created and tuned Splunk searches to detect:

- Suspicious email attachments
- Uncommon or unsigned process execution
- Child processes spawned from user download directories
- Outbound connections to unknown external IPs
- User activity deviating from baseline behavior

A **high-severity alert** was triggered after correlating endpoint and network activity.


## Investigation Process
Once the alert fired, I followed a standard SOC investigation workflow:

1. **Alert Triage**
   - Reviewed alert details, affected user, and host
   - Confirmed severity based on activity context

2. **Email Analysis**
   - Identified phishing indicators in the sender and attachment
   - Confirmed the attachment as the initial infection vector

3. **Endpoint Analysis**
   - Observed execution of a suspicious binary from the Downloads directory
   - Analyzed the process tree to confirm abnormal behavior
   - Verified execution timing aligned with email delivery

4. **Network Analysis**
   - Identified outbound connections to an unfamiliar external IP
   - Confirmed network activity occurred shortly after execution

5. **Timeline Construction**
   - Built a timeline covering email delivery, execution, and network communication


## Indicators of Compromise (IOCs)
During the investigation, I extracted and documented the following IOCs:

- Malicious file hash (SHA256)
- Suspicious sender email address
- External IP address contacted by the endpoint
- Malicious process name
- Affected hostname and user account

These IOCs were prepared for blocking and future detection use.

## Incident Response Actions
Based on the findings, I documented and applied the following response actions:

- Isolated the affected endpoint
- Disabled the compromised user account
- Blocked the malicious IP address and sender
- Removed the malicious file from the system
- Initiated a credential reset for the affected user


## Post-Incident Review
### Root Cause
The incident was caused by a phishing email that bypassed initial filtering and relied on user interaction to execute the payload.

### Impact Assessment
- Single endpoint affected
- No lateral movement observed
- No evidence of data exfiltration

### Improvements Identified
- Improve detection of uncommon process execution
- Strengthen email attachment inspection
- Add correlation between email and endpoint events
- Enhance user phishing awareness training



