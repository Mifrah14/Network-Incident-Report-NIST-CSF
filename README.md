# 🛡️ Network Incident Report Analysis: ICMP Flood DoS Attack

> **Scenario:** A multimedia company's internal network went down for two hours after an ICMP flood (a type of denial of service attack) got through an unconfigured firewall. This report analyzes the incident using the NIST Cybersecurity Framework (CSF) and lays out a plan to prevent, detect, respond to, and recover from similar attacks.

**Role:** Cybersecurity Analyst
**Framework:** NIST Cybersecurity Framework (CSF)
**Incident type:** Denial of Service (ICMP flood / ping flood)
**Skills demonstrated:** Incident analysis, network security, firewall configuration, IDS/IPS, traffic monitoring, incident response planning

---

## 📋 Summary

A multimedia company that offers web design, graphic design, and social media marketing to small businesses experienced a DoS attack that disrupted its internal network for two hours. Network services stopped responding because of a flood of incoming ICMP packets, and normal internal traffic could not reach network resources.

The cybersecurity team found that a malicious actor sent a flood of ICMP pings through a firewall that had not been configured to limit or filter ICMP traffic. The incident management team responded by blocking incoming ICMP packets, taking non-critical network services offline, and restoring critical services.

| # | Control | Purpose |
|---|---------|---------|
| 1 | Firewall rule limiting the rate of incoming ICMP packets | Stops floods from overwhelming the network |
| 2 | Source IP address verification on the firewall | Catches spoofed IP addresses on incoming ICMP packets |
| 3 | Network monitoring software | Detects abnormal traffic patterns |
| 4 | IDS/IPS system | Filters ICMP traffic with suspicious characteristics |

