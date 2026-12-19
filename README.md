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

| No. | Control | Purpose |
|---|---------|---------|
| 1 | Firewall rule limiting the rate of incoming ICMP packets | Stops floods from overwhelming the network |
| 2 | Source IP address verification on the firewall | Catches spoofed IP addresses on incoming ICMP packets |
| 3 | Network monitoring software | Detects abnormal traffic patterns |
| 4 | IDS/IPS system | Filters ICMP traffic with suspicious characteristics |

---

## 🔍 Identify

- **Attack type:** ICMP flood (ping flood), a form of DoS attack. These attacks often use spoofed source IP addresses to hide the attacker.
- **Vulnerability exploited:** The firewall had no rules limiting or filtering incoming ICMP traffic.
- **Systems affected:** The internal network, including the firewall, routers, and switches, and every service that depends on network availability.
- **Business impact:** Two hours of lost network availability, which interrupted staff work and delayed services to small-business clients.
- **Ongoing identification activities:**
  - Audit firewall and network device configurations on a regular schedule
  - Maintain an inventory of network assets and exposed services
  - Run periodic risk assessments to find gaps before attackers do

## 🔒 Protect

- Rate-limit incoming ICMP packets on the firewall
- Enable source IP address verification to drop spoofed packets
- Establish a firewall configuration baseline and review it regularly
- Apply the principle of least privilege to firewall and network administrator access
- Use a documented change-management process for all firewall rule changes
- Train employees on security procedures and how to report suspicious activity

## 🚨 Detect

- Use network monitoring software to flag abnormal traffic, such as sudden spikes in ICMP packets
- Use the IDS/IPS to identify and filter suspicious ICMP traffic
- Centralize firewall, router, and IDS/IPS logs for review (for example, in a SIEM)
- Set alerts for traffic from untrusted IP addresses and for unusual user account activity
- Track authorized versus unauthorized users and devices on the network

## 🛠️ Respond

- **Contain:** Block the offending ICMP traffic and isolate affected network segments and devices.
- **Neutralize:** Update firewall rules, block malicious source IPs, and confirm traffic has returned to normal.
- **Analyze:** Review firewall, IDS/IPS, and network logs to establish the timeline, attack source, and entry point.
- **Improve:** Maintain an incident response playbook with defined roles and communication channels, and hold a post-incident review to update procedures.

## ♻️ Recover

- Restore critical services first, then bring non-critical services back once traffic is confirmed normal
- Keep backups of firewall and network device configurations so they can be restored quickly
- Maintain a documented recovery plan with service priorities and target recovery times
- For future large-scale DoS attacks, work with the ISP to filter traffic upstream and consider a DoS protection service
- Record lessons learned and update security policies afterward

---

## 💭 Reflection

This incident showed me how a single misconfigured perimeter device can take down an entire network. Layered defenses (firewall rules, IP verification, monitoring, and IDS/IPS) mean one control failing does not lead to a full outage. Organizing the analysis with the NIST CSF made it easier to see that prevention, detection, response, and recovery all need a plan before an incident happens, not after.

*This report is based on a course scenario and is not about a real organization.*

