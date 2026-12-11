# Network Traffic Analysis – DNS and ICMP Incident Report

## Overview

This project involved analysing a simulated network connectivity incident affecting the website `www.yummyrecipesforme.com`.

Customers and the IT team were unable to access the website and received a **"Destination port unreachable"** error.

The investigation used `tcpdump` to examine network traffic and identify the communication issue affecting DNS resolution.

This was a guided practical exercise completed as part of the Google Cybersecurity Professional Certificate.

## Incident Summary

The network analysis identified that DNS queries were not reaching the DNS service successfully.

The investigation found that:

- DNS uses UDP port 53 for standard queries.
- An ICMP error message indicated that the destination port was unreachable.
- The DNS server could not provide the IP address required to access the website.
- The website remained inaccessible to customers and the IT team.

The report recorded the DNS server address as `203.0.113.2`.

## Tools and Protocols

| Tool / Protocol | Purpose |
|---|---|
| `tcpdump` | Captures and analyses network packets. |
| DNS | Resolves domain names into IP addresses. |
| UDP | Transport protocol commonly used for DNS queries. |
| ICMP | Carries network error and diagnostic messages. |
| Port 53 | Standard port used by DNS. |

## Analysis and Findings

The investigation identified an ICMP error reporting that UDP port 53 was unreachable.

This indicated that DNS communication was failing, preventing the client systems from resolving the website's domain name.

The report considered three possible explanations:

1. **Denial-of-Service (DoS) activity:** A malicious actor may have disrupted DNS availability.
2. **Firewall misconfiguration:** A firewall rule may have blocked traffic to UDP port 53.
3. **Server-side issue:** The DNS or web server infrastructure may have experienced a technical problem.

The available evidence identified a DNS connectivity problem but did not establish which of these explanations was responsible.

## Recommended Next Steps

The report recommended:

- Reviewing firewall configurations to determine whether UDP port 53 was being blocked.
- Contacting the system administrator to investigate the affected server.
- Checking the server for indicators of a potential attack.
- Continuing network monitoring to understand the cause of the disruption.

## Security Relevance

This exercise demonstrates foundational skills used in SOC network investigations:

- Recognising DNS communication failures.
- Understanding the relationship between UDP and ICMP.
- Interpreting network error messages.
- Using packet-capture tools to investigate connectivity issues.
- Considering multiple possible causes rather than immediately assuming malicious activity.
- Recommending further investigation based on available evidence.

## Skills Demonstrated

- Network traffic analysis.
- Basic packet investigation using `tcpdump`.
- DNS and ICMP fundamentals.
- Understanding UDP port 53.
- Incident analysis and documentation.
- Initial troubleshooting and escalation recommendations.

## Coursework Context

This report was completed as part of the Google Cybersecurity Professional Certificate. It documents a guided network traffic analysis exercise and is not presented as an independently conducted real-world incident investigation.
