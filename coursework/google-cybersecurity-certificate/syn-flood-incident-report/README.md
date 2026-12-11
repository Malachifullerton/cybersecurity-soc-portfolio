# SYN Flood Attack – Cybersecurity Incident Report

## Overview

This project involved analysing a simulated network interruption affecting an organisation's website.

The investigation identified a potential TCP SYN flood attack as the cause of connection timeouts and reduced website availability.

The exercise focused on understanding the TCP three-way handshake, interpreting network traffic evidence and explaining how excessive SYN traffic can affect a web server.

This was a guided practical exercise completed as part of the Google Cybersecurity Professional Certificate.

## Incident Summary

Website visitors experienced connection timeouts when attempting to access the organisation's website.

The incident report identified a large volume of SYN packets directed towards the company's web server.

The suspected attack was classified as a **Denial-of-Service (DoS) attack**, potentially preventing the server from responding to legitimate connection requests.

## Understanding the TCP Three-Way Handshake

The TCP three-way handshake establishes a connection between a client and a server.

It consists of three stages:

1. **SYN:** The client sends a SYN packet to request a connection.
2. **SYN-ACK:** The server responds with a SYN-ACK packet.
3. **ACK:** The client sends an ACK packet to acknowledge the response and complete the handshake.

This exchange allows the client and server to establish a TCP connection before communicating.

## Attack Analysis

The report identified a large volume of SYN packets being sent towards the company's web server.

The suspected SYN flood activity was associated with the following effects:

- The server received excessive connection requests.
- The server became increasingly unable to respond to requests.
- Normal TCP connections began to fail.
- Connection reset responses were observed.
- HTTP 504 Gateway Timeout errors appeared.
- The web server eventually became unresponsive in the simulated scenario.

The report associated the traffic with a single source IP address and identified the activity as a likely DoS attack.

## Evidence Observed

| Evidence | Significance |
|---|---|
| Large volumes of SYN packets | Indicated an unusual volume of TCP connection requests. |
| RST, ACK responses | Indicated that TCP connections were being reset. |
| HTTP 504 Gateway Timeout | Indicated that the gateway did not receive a timely response from the web server. |
| Website connection timeouts | Demonstrated the impact on website availability. |
| Server unresponsiveness | Indicated a significant disruption to the service. |

## Business Impact

The incident could affect the organisation through:

- Website downtime and service disruption.
- Loss of access for legitimate customers.
- Potential loss of revenue.
- Damage to customer confidence and reputation.

## Recommended Security Measures

The report recommended:

- Implementing Intrusion Detection Systems (IDS).
- Implementing Intrusion Prevention Systems (IPS).
- Keeping systems and software up to date.
- Improving monitoring to help identify suspicious network activity.

## Security Relevance

Understanding SYN flood attacks is useful for SOC analysts because it develops the ability to recognise suspicious network behaviour and investigate potential availability attacks.

This exercise demonstrates foundational knowledge of:

- TCP/IP networking.
- The TCP three-way handshake.
- SYN flood and Denial-of-Service concepts.
- Network traffic analysis.
- TCP reset responses.
- HTTP gateway timeout errors.
- Incident impact and mitigation recommendations.

## Skills Demonstrated

- Analysing simulated network traffic.
- Understanding TCP connection establishment.
- Identifying indicators of possible DoS activity.
- Interpreting network and application-level errors.
- Documenting security incidents.
- Recommending defensive security measures.

## Coursework Context

This report was completed as part of the Google Cybersecurity Professional Certificate. It documents a guided simulated incident investigation and is not presented as an independently conducted real-world attack investigation.
