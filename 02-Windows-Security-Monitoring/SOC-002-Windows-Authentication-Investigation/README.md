# SOC-002: Windows Authentication Monitoring & SIEM Investigation

## 1. Project Overview

This project involved deploying Wazuh SIEM and investigating suspicious Windows authentication activity within a controlled home lab environment.

The investigation simulated repeated remote authentication failures followed by a successful network logon, representing a potential account compromise scenario.

The objective was to investigate security alerts, correlate authentication events, assess potential security risks and evaluate SIEM detection logic from an L1 SOC Analyst perspective.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualisation | VMware Workstation |
| Monitored Endpoint | Windows 10 |
| SIEM Server | Ubuntu Server |
| SIEM Platform | Wazuh |
| Agent Name | LAB-PC |
| Endpoint IP | 192.168.145.131 |
| Ubuntu Server IP | 192.168.145.133 |
| Authentication Protocol | SMB |

## 3. Tools and Technologies

- Wazuh SIEM
- Windows Event Viewer
- Windows Security Auditing
- Ubuntu Server
- PowerShell
- SMBclient
- Windows Defender Firewall

## 4. Environment Configuration

Wazuh was deployed on Ubuntu Server, and a Wazuh agent was installed on the Windows endpoint to enable centralised security monitoring.

Windows Security Auditing was verified to ensure successful and failed authentication events were recorded.

A restricted inbound firewall rule was configured to permit SMB connections from the Ubuntu server to the Windows endpoint.

## 5. Investigation Scenario

A simulated employee workstation experienced multiple failed remote authentication attempts followed by a successful network logon.

The investigation focused on establishing:

- The affected user account.
- The source of the authentication attempts.
- The frequency and sequence of authentication failures.
- Whether authentication was ultimately successful.
- Whether Wazuh generated a correlation alert.
- Whether the activity would warrant escalation in a real SOC environment.

## 6. Investigation Methodology

### 6.1 Local Authentication Baseline

Local authentication activity was investigated to establish a baseline and verify that Windows Security Events were reaching Wazuh.

| Field | Observation |
|---|---|
| Failed Logon Event ID | 4625 |
| Successful Logon Event ID | 4624 |
| Logon Type | 2 |
| Source IP | 127.0.0.1 |
| Failure Rule ID | 60122 |
| Failure Rule Level | 5 |

The activity was consistent with a legitimate user entering an incorrect password before successfully authenticating.

### 6.2 Remote Authentication Baseline

A legitimate SMB authentication was performed from the Ubuntu server to the Windows endpoint.

The resulting authentication activity demonstrated the difference between interactive and network logons.

| Field | Observation |
|---|---|
| Event ID | 4624 |
| Logon Type | 3 |
| Source IP | 192.168.145.133 |
| Authentication Method | SMB |

Remote authentication alone was not considered evidence of malicious activity.

### 6.3 Suspicious Authentication Simulation

Multiple unsuccessful SMB authentication attempts were generated within the controlled lab, followed by successful authentication.

The resulting alerts were investigated using Wazuh.

| Field | Observation |
|---|---|
| Target Account | SOCAnalyst |
| Source IP | 192.168.145.133 |
| Logon Type | 3 |
| Failed Attempts | 6 |
| Failure Substatus | 0xc000006a |
| Failure Rule ID | 60122 |
| Failure Rule Level | 5 |
| Successful Authentication | Yes |
| Success Alert Rule ID | 92657 |
| Success Alert Rule Level | 6 |

The failure substatus indicated an incorrect password.

The repeated authentication failures originated from the same source IP and were followed by a successful network logon.

## 7. Investigation Timeline

Date: 11 December 2026

| Alert Timestamp | Activity | Rule ID | Rule Level |
|---|---|---|---|
| 14:45:16.773 | Failed authentication | 60122 | 5 |
| 14:45:37.027 | Failed authentication | 60122 | 5 |
| 14:45:41.000 | Failed authentication | 60122 | 5 |
| 14:45:47.872 | Failed authentication | 60122 | 5 |
| 14:45:51.885 | Failed authentication | 60122 | 5 |
| 14:45:58.946 | Failed authentication | 60122 | 5 |
| 14:46:07.660 | Successful remote authentication | 92657 | 6 |

The complete sequence lasted approximately 51 seconds, based on the exported Wazuh alert timestamps.

## 8. Detection Rule Analysis

Although Wazuh generated individual authentication failure alerts, no higher-severity alert correlating the six repeated failures was observed.

The built-in Wazuh correlation rule was examined to understand this behaviour.

### Rule 60204 — Multiple Windows Logon Failures

| Detection Condition | Configured Value |
|---|---|
| Rule ID | 60204 |
| Rule Level | 10 |
| Frequency Threshold | 8 |
| Timeframe | 240 seconds |
| Matching Condition | Same source IP address |
| Rule Group | authentication_failed |

The simulation generated six failed authentication attempts, which was below the configured threshold of eight.

This provided a likely explanation for why the correlation rule did not trigger.

No detection rules were modified during the investigation.

### Detection Tuning Considerations

Lowering the detection threshold could identify suspicious authentication patterns earlier but could also increase unnecessary alerts caused by legitimate user behaviour.

Detection thresholds should be evaluated against normal organisational activity before modifications are introduced.

## 9. Alert Assessment

Wazuh Rule 92657 flagged the successful remote authentication as potentially associated with pass-the-hash or RDP activity.

However, the controlled simulation used SMB authentication with a password rather than RDP or pass-the-hash.

The alert therefore did not establish that either attack technique had occurred.

This demonstrated the importance of validating detection results against actual evidence rather than relying solely on alert descriptions.

## 10. Incident Assessment and Recommended Response

In a real enterprise environment, repeated authentication failures followed by a successful network logon could indicate attempted password guessing and potential unauthorised account access.

The activity would warrant further investigation.

Recommended investigation and response actions include:

- Verify whether the source device is recognised and authorised.
- Confirm whether the authentication activity was expected.
- Review additional authentication activity involving the affected account.
- Investigate endpoint activity following the successful logon.
- Assess whether other accounts or systems were affected.
- Document findings and escalate according to organisational procedures if unauthorised access is suspected.

## 11. Conclusion

The investigation successfully demonstrated centralised Windows authentication monitoring and security alert analysis using Wazuh.

Authentication events were correlated to reconstruct a sequence of repeated remote logon failures followed by successful authentication.

The investigation also identified a likely explanation for the missing correlation alert by examining the configured Wazuh detection threshold.

Although the observed authentication pattern would warrant investigation in a real environment, the activity was authorised and deliberately generated within the home lab.

No actual account compromise was established.

## 12. Skills Demonstrated

- Wazuh SIEM deployment and configuration.
- Windows endpoint integration.
- Centralised security log collection.
- Windows authentication monitoring.
- SIEM alert investigation and triage.
- Authentication event correlation.
- Detection rule and threshold analysis.
- False positive assessment.
- Incident assessment and escalation.
- Evidence collection and technical documentation.

## 13. Supporting Evidence

### Screenshots

| Evidence | Screenshot |
|---|---|
| Wazuh agent status | [View](screenshots/01-agent-status.png) |
| Local authentication failure | [View](screenshots/02-local-authentication-failure.png) |
| Remote authentication baseline | [View](screenshots/03-remote-authentication-baseline.png) |
| Repeated network logon failures | [View](screenshots/04-repeated-network-logon-failures.png) |
| Network logon failure details | [View](screenshots/05-network-logon-failure-details.png) |
| Successful network logon | [View](screenshots/06-successful-network-logon.png) |
| Wazuh correlation rule | [View](screenshots/07-correlation-rule.png) |
| Detection threshold | [View](screenshots/08-detection-threshold.png) |

### Event Evidence

| Evidence | File |
|---|---|
| Local authentication failure | [JSON](evidence/01-local-authentication-failure.json) |
| Remote authentication baseline | [JSON](evidence/02-remote-authentication-baseline.json) |
| Network logon failure | [JSON](evidence/03-network-logon-failure.json) |
| Successful network logon | [JSON](evidence/04-successful-network-logon.json) |
| Authentication timeline | [CSV](evidence/05-authentication-timeline.csv) |
| Correlation rule and threshold | [XML](evidence/06-correlation-rule.xml) |

## 14. Limitations

- The investigation was conducted within a controlled virtualised home lab.
- The authentication activity was intentionally generated.
- No actual account compromise occurred.
- The correlation rule's configured threshold was examined but was not experimentally validated by meeting all its detection conditions.
- The investigation did not establish any malicious post-authentication activity.
- The absence of a correlation alert does not necessarily indicate that activity is benign.
