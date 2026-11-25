# SOC Analyst Portfolio

Welcome to my SOC Analyst Portfolio.

This repository documents my journey towards becoming a Security Operations Centre (SOC) Analyst. It contains practical cybersecurity projects, security investigations and technical exercises completed within my personal home lab.

My primary goal is to develop the foundational technical knowledge and practical investigation skills required for an entry-level SOC Analyst position.

I focus on understanding how security tools are used in real-world environments to monitor systems, detect suspicious activity, investigate alerts and respond to potential security incidents.

## Objectives

- Develop practical Windows endpoint and security monitoring skills.
- Understand how to investigate suspicious processes and system activity.
- Learn how SIEM platforms collect, analyse and correlate security logs.
- Develop foundational network monitoring and traffic analysis skills.
- Understand threat intelligence and indicators of compromise.
- Practise security alert investigation, triage and escalation.
- Develop basic scripting and automation skills.
- Build practical projects that demonstrate my understanding of SOC operations.

## Technical Skills & Tools

The following tools and technologies form my learning roadmap. Some are already being used in projects, while others will be introduced as my knowledge develops.

### 01. Windows Endpoint Monitoring

**Tools:**
- Sysmon
- Windows Event Viewer
- PowerShell
- Microsoft Defender

**Areas of focus:**
- Process creation and parent-child relationships.
- Suspicious command-line and PowerShell execution.
- DNS queries and network connections.
- File activity and endpoint telemetry.
- Investigating potentially suspicious endpoint behaviour.

### 02. Windows Security Monitoring

**Tools:**
- Windows Event Viewer
- Windows Security Logs
- PowerShell

**Areas of focus:**
- Successful and failed authentication attempts.
- Windows Security Event IDs.
- Account activity and login monitoring.
- Identifying suspicious authentication behaviour.
- Understanding Windows security events.

### 03. SIEM and Log Analysis

**Tools:**
- Wazuh
- Splunk

**Areas of focus:**
- Centralised log collection and monitoring.
- SIEM deployment and configuration.
- Security alert generation and investigation.
- Log searching and correlation.
- Alert triage and false positive identification.
- Understanding SIEM detection rules.

### 04. Network Traffic Analysis

**Tools:**
- Wireshark
- Nmap

**Areas of focus:**
- TCP/IP and common network protocols.
- DNS, HTTP and HTTPS traffic.
- Packet capture and analysis.
- Host discovery and port scanning.
- Identifying unusual network activity.

### 05. Threat Intelligence

**Tools:**
- VirusTotal

**Areas of focus:**
- Investigating suspicious IP addresses and domains.
- Analysing file hashes.
- Understanding indicators of compromise (IOCs).
- Assessing threat intelligence findings.
- Supporting investigations with external intelligence.

### 06. Incident Response

**Tools and technologies:**
- Wazuh
- Microsoft Defender
- Sysmon
- Windows Event Viewer

**Areas of focus:**
- Security alert triage.
- Investigating suspicious activity.
- Gathering and correlating evidence.
- Assessing potential impact and severity.
- Documenting investigation findings.
- Understanding incident escalation and response procedures.

### 07. Vulnerability Management

**Tools:**
- Nmap
- Nessus or Greenbone OpenVAS

**Areas of focus:**
- Network and service discovery.
- Vulnerability scanning.
- Identifying outdated or vulnerable services.
- Understanding CVEs and CVSS scores.
- Assessing vulnerability severity and risk.
- Documenting findings and remediation recommendations.

### 08. Security Automation and Scripting

**Languages:**
- Python
- PowerShell

**Areas of focus:**
- Basic log analysis and processing.
- Automating repetitive investigation tasks.
- Extracting security indicators.
- Developing simple security utilities.

## Projects

This section contains practical investigations and projects completed within my home lab.

| Project | Description | Status |
|---|---|---|
| SOC-001: Windows Endpoint Investigation | Simulated suspicious PowerShell execution and investigated endpoint telemetry using Sysmon and Windows Event Viewer. | In progress |
| Windows Authentication Investigation | Investigating successful and failed login attempts using Windows Security Logs. | Planned |
| Wazuh SIEM Deployment | Deploying Wazuh to collect endpoint telemetry, generate security alerts and investigate suspicious activity. | Planned |
| Endpoint Threat Investigation | Investigating endpoint detections and suspicious activity using Microsoft Defender. | Planned |
| Network Traffic Investigation | Capturing and analysing network traffic using Wireshark. | Planned |
| Network Discovery and Scanning | Using Nmap to identify hosts, open ports and services within a controlled lab network. | Planned |
| Threat Intelligence Investigation | Investigating suspicious IP addresses, domains and file hashes using VirusTotal. | Planned |
| Vulnerability Assessment | Scanning a controlled lab environment and documenting identified vulnerabilities and remediation recommendations. | Planned |
| Security Automation | Developing basic Python and PowerShell scripts to assist with security investigations. | Planned |

Project statuses will be updated as work progresses.

## Home Lab Environment

My home lab provides an isolated environment for practising security monitoring, investigation and detection techniques.

**Environment:**
- Host Operating System: Windows 11
- Virtualisation: VMware Workstation
- Virtual Machine: Windows 10
- Endpoint Monitoring: Sysmon
- Log Analysis: Windows Event Viewer
- Scripting: PowerShell and Python

Additional tools and virtual machines will be introduced as future projects require them.

All security testing and attack simulations are conducted within controlled lab environments.

## Learning Roadmap

My learning progression focuses on developing the foundational skills expected of an entry-level SOC Analyst.

1. Windows Endpoint Monitoring
2. Windows Security Monitoring
3. SIEM Deployment and Log Analysis
4. Endpoint Threat Detection
5. Network Traffic Analysis
6. Threat Intelligence
7. Incident Investigation and Response
8. Vulnerability Management
9. Security Automation and Scripting

The roadmap will evolve as I gain experience and identify additional areas worth exploring.

## Disclaimer

All projects and simulations are conducted for educational purposes within controlled lab environments.

Simulated activity uses harmless scripts and test data. Projects will clearly distinguish between simulated attacks, suspicious activity and confirmed malicious behaviour.

This repository represents my personal learning and practical experience. Tools and technologies listed as learning objectives should not be interpreted as professional experience.

## Author

Computer Science graduate developing practical cybersecurity skills with the goal of pursuing a career in Security Operations and Cybersecurity.
