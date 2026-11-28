# Enterprise-SOC-Deployment
  Enterprise SOC home lab built with Splunk, Sysmon, OPNsense, Ubuntu Server and Windows 10. Full log ingestion, endpoint telemetry, firewall segmentation and threat detection pipeline. Zero budget. Full documentation included.
# Enterprise SOC Deployment

**Blue Team Home Lab 

> This project was built entirely in a home lab environment using 
> free and open-source tools. No enterprise licenses. No shortcuts.

---

## Overview

A full enterprise-grade Security Operations Centre (SOC) deployed 
from scratch to simulate a real-world blue team environment. The lab 
covers log ingestion, endpoint monitoring, network segmentation, 
centralized alerting and threat detection.

---

## Architecture

| Component | Role |
|-----------|------|
| Splunk | SIEM — log ingestion, correlation, alerting |
| Sysmon | Windows endpoint telemetry and process monitoring |
| OPNsense | Enterprise firewall and network segmentation |
| Ubuntu Server | Log forwarding and syslog configuration to Splunk |
| Windows 10 | Monitored endpoint generating Sysmon and Windows Event logs |
| Windows Event Forwarding | Centralised log collection from endpoints |

---

## What Was Built

### Phase 1 — Network Design
- Designed network topology with segmented VLANs
- Deployed OPNsense firewall to control inter-segment traffic
- Configured firewall rules and traffic filtering policies

### Phase 2 — Endpoint Monitoring
- Installed and configured Sysmon on Windows 10 endpoint
- Applied SwiftOnSecurity Sysmon config for optimized telemetry
- Confirmed 55 EventCode 1 (Process Creation) events captured
- Debugged and resolved Sysmon event forwarding issues

### Phase 3 — Log Forwarding
- Configured Windows Event Forwarding (WEF) to centralise logs
- Set up Ubuntu Server as syslog forwarder to Splunk
- Configured Splunk Universal Forwarder on Windows endpoint

### Phase 4 — SIEM Configuration
- Deployed Splunk as central SIEM platform
- Created indexes, data inputs and source configurations
- Built dashboards for real-time log monitoring and alerting
- Verified end-to-end log pipeline from endpoint to Splunk

---

## Key Findings

- **55 Sysmon EventCode 1** (Process Creation) events successfully 
  captured and visible in Splunk
- Identified and resolved source filter misconfiguration that was 
  blocking event forwarding
- Full log pipeline functional: Windows 10 → Sysmon → WEF → Splunk

---

## Tools Used

- Splunk Free
- Sysmon (Microsoft Sysinternals)
- OPNsense
- Ubuntu Server 22.04
- Windows 10
- VirtualBox

---

## Skills Demonstrated

- SIEM deployment and configuration
- Endpoint Detection and Response (EDR) telemetry
- Network segmentation and firewall management
- Log forwarding and centralised collection
- Windows Event ID analysis
- Troubleshooting and debugging in a live lab environment

---

## Lessons Learned

The build was not straightforward. Key challenges included:
- Sysmon events not forwarding due to source filter misconfiguration
- Disk space constraints requiring VM cleanup and partition management
- Debugging WEF subscription and collector service issues

Each challenge was documented and resolved — reflecting real SOC 
engineering work, not just a guided tutorial.

---

*Charles "Sig" Ebuka | Entry-Level Cybersecurity Professional | Lagos, Nigeria*
*GitHub: github.com/Sigmaxx459 | Portfolio: charles-sig.netlify.app*
