# ICMP Flood Attack – Incident Report Analysis

## Overview

This project involved analysing a simulated Denial-of-Service (DoS) incident affecting a multimedia company.

The organisation experienced an ICMP flood attack that disrupted normal internal network traffic and prevented users from accessing network resources.

The exercise focused on understanding ICMP flood attacks, identifying security weaknesses, and applying incident response principles to protect, detect, respond to and recover from network incidents.

This was a guided practical exercise completed as part of the Google Cybersecurity Professional Certificate.

## Incident Summary

The multimedia company experienced a DoS attack lasting approximately two hours.

During the incident:

- The network was flooded with ICMP packets.
- Normal internal network traffic could not access network resources.
- Business operations were disrupted.
- The investigation identified an unconfigured firewall as the weakness exploited in the scenario.

The incident demonstrated how inadequate network security configurations can affect service availability.

## 1. Identify

The cybersecurity team identified the incident as an **ICMP flood attack**.

An ICMP flood is a type of Denial-of-Service attack in which an attacker sends excessive ICMP traffic to overwhelm a target network or system.

The incident affected normal internal network communication and disrupted access to network resources.

The report identified the unconfigured firewall as the security weakness involved in the scenario.

## 2. Protect

The following security measures were proposed to reduce the risk of future ICMP flood attacks:

- Configure firewall rules to limit the rate of incoming ICMP packets.
- Verify source IP addresses to help identify potentially spoofed addresses.
- Introduce network monitoring software to identify abnormal traffic patterns.
- Implement Intrusion Detection and Prevention Systems (IDS/IPS) to identify and filter suspicious ICMP traffic.

## 3. Detect

The report recommended using:

- **Intrusion Detection Systems (IDS):** To alert the cybersecurity team to suspicious ICMP traffic.
- **Security Information and Event Management (SIEM):** To identify and notify analysts about suspicious activity.

These technologies can support earlier detection of unusual network behaviour.

## 4. Respond

The report proposed the following response actions for future incidents:

- Block incoming ICMP packets where appropriate.
- Take non-critical network services offline if necessary.
- Restore critical network services.
- Document the incident for future reference.
- Communicate with management and the legal team where required.

These actions were intended to help contain the incident and support an organised response.

## 5. Recover

The recovery process involved:

- Restoring critical network services.
- Bringing non-critical services back online.
- Monitoring network logs and traffic.
- Waiting for the attack traffic to stop.
- Returning the network to normal operations.

## Key Security Lessons

The incident highlighted the importance of:

- Proper firewall configuration.
- Monitoring network traffic for abnormal patterns.
- Rate-limiting potentially abusive traffic.
- Using IDS/IPS technologies.
- Centralised security monitoring through SIEM.
- Maintaining documented incident response and recovery procedures.

## Skills Demonstrated

- Understanding ICMP and network traffic.
- Recognising Denial-of-Service attack concepts.
- Identifying network security weaknesses.
- Understanding firewall configuration.
- Applying incident response principles.
- Understanding IDS, IPS and SIEM capabilities.
- Documenting incident response and recovery recommendations.

## Coursework Context

This project was completed as part of the Google Cybersecurity Professional Certificate. It documents a guided incident report analysis based on a simulated ICMP flood scenario. It is not presented as an independently conducted real-world incident investigation.
