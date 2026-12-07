# Project 01: Cloud-Hosted Wazuh SIEM Home Lab

**Status:** Completed — initial deployment and configuration  
**Focus:** SIEM Deployment | Endpoint Monitoring | Security Configuration Assessment

## 1. Project Overview

This project involved deploying a cloud-hosted Security Information and Event Management (SIEM) environment using Wazuh.

The environment was designed to monitor a macOS endpoint through a Wazuh agent, collect endpoint security information and assess the endpoint's security configuration.

Wazuh was deployed on an Ubuntu cloud server, with Tailscale providing private connectivity between the server and the monitored endpoint.

The project provided practical experience in SIEM deployment, endpoint onboarding, Linux server administration and security configuration assessment.

## 2. Project Objectives

- Deploy a cloud-hosted Wazuh SIEM environment.
- Understand the architecture and components of Wazuh.
- Configure private connectivity between the server and endpoint.
- Install and register a Wazuh agent on macOS.
- Verify endpoint monitoring capabilities.
- Perform a Security Configuration Assessment.
- Identify configuration weaknesses and apply appropriate fixes.
- Document the deployment, results and technical challenges.

## 3. Architecture

The lab consists of three main components:

1. **Monitored endpoint:** MacBook Air running macOS Sequoia and the Wazuh agent.
2. **Private network:** Tailscale provides private connectivity.
3. **Cloud server:** Ubuntu hosting the Wazuh Manager, Indexer and Dashboard.

### Architecture diagram

![Wazuh SIEM Architecture](architecture/wazuh-siem-architecture.drawio.png)

[View or edit the diagram](architecture/wazuh-siem-architecture.drawio)

### Architecture explanation

**Wazuh Agent:** Installed on the MacBook to collect endpoint information and send relevant security data to the Wazuh Manager.

**Tailscale:** Provides private network connectivity between the monitored endpoint and cloud server.

**Wazuh Manager:** Receives and processes endpoint data and evaluates events against configured detection rules.

**Wazuh Indexer:** Stores and indexes security information for searching and analysis.

**Wazuh Dashboard:** Provides the graphical interface for managing the environment and viewing monitoring information.

**Administrator browser:** Used to access the Wazuh Dashboard through the private network.

## 4. Lab Environment and Technologies

| Component | Configuration |
|---|---|
| SIEM platform | Wazuh 4.14.11 |
| Server operating system | Ubuntu 24.04.5 LTS |
| Endpoint operating system | macOS Sequoia |
| Endpoint hardware | MacBook Air M1 |
| Wazuh agent | 4.14.11 |
| Private connectivity | Tailscale |
| Hosting | Cloud VPS |

## 5. Deployment and Configuration

Wazuh was deployed on a cloud-hosted Ubuntu server using the Wazuh installation process.

The deployment established the following core components:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

Tailscale was configured to provide private connectivity between the server and endpoint.

The Wazuh Dashboard was accessed through the private network to manage and monitor the environment.

## 6. Endpoint Onboarding

A Wazuh agent was installed and configured on the macOS endpoint.

The endpoint successfully registered with the Wazuh Manager and appeared as active in the dashboard.

### Endpoint details

| Property | Result |
|---|---|
| Endpoint name | macbook-air-m1 |
| Agent version | 4.14.11 |
| Agent ID | 001 |
| Connection status | Active |

The following agent components were confirmed as running:

- File Integrity Monitoring (FIM)
- Log Collector
- Rootcheck
- Security Configuration Assessment (SCA)
- System Collector

This confirmed successful communication between the endpoint and the central Wazuh environment.

## 7. Endpoint Monitoring Capabilities

The deployed agent provides several monitoring capabilities.

**File Integrity Monitoring (FIM)**

Monitors configured files and directories for changes, including file creation, modification and deletion.

**Log Collection**

Collects configured endpoint logs and forwards relevant security information to the Wazuh Manager.

**Rootcheck**

Performs checks for indicators associated with rootkits and suspicious system configurations.

**System Collector**

Collects endpoint inventory information, including operating system and installed software details.

**Security Configuration Assessment**

Evaluates endpoint security settings against defined security policies.

## 8. Security Configuration Assessment

A Security Configuration Assessment was performed against the macOS endpoint using the CIS Apple macOS 15.0 Sequoia Benchmark v1.0.0 policy.

The initial assessment identified configuration settings that did not meet the selected policy checks.

Configuration changes were subsequently made, followed by another assessment to evaluate the results.

### Before and after assessment

| Assessment result | Before fixes | After fixes |
|---|---:|---:|
| Passed | 34 | 47 |
| Failed | 23 | 10 |
| Not applicable | 2 | 2 |
| Total checks | 59 | 59 |
| Displayed compliance score | 59% | 82% |

The displayed assessment score improved by 23 percentage points.

The reassessment showed an increase in passed checks from 34 to 47 and a reduction in failed checks from 23 to 10.

Some checks remained unsuccessful because of macOS configuration differences, policy detection limitations and settings that were deliberately not changed due to compatibility considerations.

**Important:** The assessment results represent the outcome of the selected Wazuh policy checks. An 82% score should not be interpreted as proof of full CIS compliance.

## 9. Challenges and Troubleshooting

During the project, several challenges were encountered while configuring and assessing the macOS endpoint.

These included:

- Configuring private connectivity between the cloud server and endpoint.
- Registering and verifying the Wazuh agent.
- Understanding the different Wazuh monitoring components.
- Investigating failed Security Configuration Assessment checks.
- Understanding differences between macOS security settings and the checks performed by the selected benchmark.

The assessment results were reviewed and configuration changes were applied where appropriate.

Some failed checks remained and were documented rather than applying changes that could negatively affect system functionality.

## 10. Evidence and Screenshots

Screenshots are included to demonstrate the deployment, endpoint onboarding, monitoring activity and Security Configuration Assessment results.

The evidence directory contains:

- Wazuh Dashboard and connected endpoint overview.
- Wazuh agent registration and active status.
- Agent monitoring activity from Wazuh logs.
- Initial Security Configuration Assessment results.
- Final Security Configuration Assessment results following configuration changes.

The screenshots provide supporting evidence of the deployment and assessment process.

Sensitive information, including IP addresses, usernames, credentials, tokens and private infrastructure details, has been redacted before publication.

### 1. Wazuh Dashboard and Active Endpoint

![Wazuh Dashboard](evidence/28-wazuh-dashboard-active-macos-endpoint.png)

### 2. Wazuh Agent Status

![Wazuh Agent Active](evidence/27-wazuh-macos-agent-active.png)

### 3. Endpoint Monitoring Activity

![Wazuh Monitoring Activity](evidence/29-wazuh-macos-monitoring-services.png)

### 4. Initial Security Configuration Assessment

![Initial SCA Assessment](evidence/30-macos-cis-security-assessment-overview.png)

### 5. Final Security Configuration Assessment

![Final SCA Assessment](evidence/52-sca-final-assessment-after-remediation.png.png)

## 11. Skills Demonstrated

This project provided practical experience in:

- SIEM deployment and configuration using Wazuh.
- Wazuh Manager and agent administration.
- Endpoint onboarding and monitoring.
- Ubuntu Linux server administration.
- Private network connectivity using Tailscale.
- Understanding and monitoring File Integrity Monitoring (FIM).
- Security Configuration Assessment using Wazuh.
- CIS benchmark assessment and interpretation.
- Troubleshooting and technical documentation.
Troubleshooting and technical documentation.

## 12. Conclusion and Further Development

The project successfully established a cloud-hosted Wazuh SIEM environment with a connected macOS endpoint.

The deployment, endpoint onboarding and initial security configuration assessment were completed.

The assessment score improved from 59% to 82% following configuration changes, with remaining failed checks documented.

This project established the foundation for further practical blue-team learning, including Windows endpoint monitoring, security event analysis, alert investigation and incident response.

These capabilities will be developed in subsequent portfolio projects.
