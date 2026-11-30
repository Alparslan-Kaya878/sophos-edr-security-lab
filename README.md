# Sophos Central – Endpoint Detection and Response (EDR) Security Lab

## Project Overview

This project demonstrates hands-on experience with endpoint security management, security policy configuration, threat detection, incident response, and security event analysis using Sophos Central.

The project was conducted in an authorized and controlled laboratory environment as part of the OAK Academy Cybersecurity Bootcamp in October 2026.

The primary objective was to configure endpoint security policies, validate their effectiveness through controlled tests, investigate endpoint activity, and document security events.

## Project Objectives

- Configure and manage endpoint security policies.
- Restrict unauthorized applications and unwanted web content.
- Implement and test Data Loss Prevention (DLP) controls.
- Validate threat detection using the EICAR antivirus test file.
- Investigate security events and endpoint activity.
- Perform endpoint isolation as an incident response exercise.
- Execute predefined Sophos Live Discover queries.
- Generate and analyze security reports.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Sophos Central | Centralized endpoint security management |
| Sophos Intercept X | Endpoint protection and threat detection |
| EDR / XDR | Endpoint detection, investigation, and response |
| Windows 10 Pro | Laboratory endpoint |
| Application Control | Application detection and restriction |
| Web Control | Category-based website filtering |
| Data Loss Prevention (DLP) | Sensitive data transfer prevention |
| EICAR Test File | Controlled antivirus detection testing |
| Sophos Live Discover | Endpoint investigation and telemetry |
| Security Event Logs | Security monitoring and event analysis |

## Lab Environment

- Platform: Sophos Central
- Endpoint: Std6
- Operating System: Windows 10 Pro
- Environment: Authorized cybersecurity training laboratory
- Project Date: October 2026

## Project Implementation

### 1. Application Control Policy Configuration

Configured a custom Application Control policy to restrict unauthorized applications, including remote management and peer-to-peer file-sharing software.

Enabled application detection and blocking to prevent selected applications from being executed on the assigned endpoint.

![Application Control Blocking Enabled](screenshots/06_Application_Control_Blocking_Enabled.png)

### 2. Endpoint Security Policy Management

Assigned and reviewed endpoint security policies through the centralized Sophos management console.

The endpoint policy configuration included:

- Threat Protection
- Application Control
- Web Control
- Data Loss Prevention

![Endpoint Assigned Security Policies](screenshots/07_Endpoint_Assigned_Security_Policies.png)

### 3. Web Control and Policy Validation

Configured category-based web filtering to restrict access to unwanted websites.

Validated the policy by attempting to access restricted web content from the laboratory endpoint.

Sophos successfully displayed an access-denied notification.

![Web Control Facebook Blocking](screenshots/08_Web_Control_Facebook_Blocking.png)

### 4. Application Blocking Verification

Tested the Application Control policy by attempting to execute the TeamViewer installer on the protected endpoint.

The application execution was prevented, and the corresponding controlled application blocking event was recorded in Sophos Central.

![TeamViewer Blocking Test](screenshots/09_TeamViewer_Blocking_Test.png)

### 5. Threat Detection, DLP and Security Event Analysis

Performed controlled security tests and investigated the resulting endpoint events in Sophos Central.

The documented security events included:

- Detection and cleanup of the EICAR antivirus test file.
- Detection and cleanup of a Potentially Unwanted Application (PUA).
- Data Loss Prevention transfer-blocking events.
- Application Control blocking events.
- Web Control policy violations.

The EICAR file was used exclusively as a harmless antivirus test file, not as real malware.

![EICAR DLP and PUA Event Logs](screenshots/12_EICAR_DLP_and_PUA_Event_Logs.png)

### 6. Incident Response – Endpoint Isolation

Performed manual endpoint isolation through Sophos Central as part of a controlled incident response exercise.

Reviewed the endpoint isolation status and subsequently removed the device from isolation.

This exercise demonstrated the use of endpoint containment capabilities during security incident handling.

![Endpoint Admin Isolation](screenshots/13_Endpoint_Admin_Isolation.png)

### 7. Endpoint Investigation – Registry Startup Applications

Executed a predefined Sophos Live Discover query to identify applications configured to run automatically through Windows startup and registry mechanisms.

Reviewed the returned application paths, registry entries, and execution arguments.

This exercise provided practical exposure to endpoint investigation and potential persistence indicators.

![Live Discover Registry Startup Applications](screenshots/14_Live_Discover_Registry_Startup_Applications.png)

### 8. Endpoint Investigation – Open Network Connections

Executed a predefined Sophos Live Discover query to investigate processes with open network connections.

Reviewed the returned endpoint telemetry, including:

- Running processes
- Local and remote ports
- Remote network addresses
- File reputation information
- Process-related security indicators

![Live Discover Open Network Connections](screenshots/15_Live_Discover_Open_Network_Connections.png)

### 9. Security Reporting – Weekly Web Control

Generated a Weekly Web Control report to review blocked websites, security categories, and recorded access attempts within the shared laboratory environment.

The report provided visibility into policy enforcement and web security activity.

![Weekly Web Control Report](screenshots/16_Weekly_Web_Control_Report.png)

## Project Results

| Security Test / Activity | Observed Result |
|---|---|
| Web Control | Restricted website access blocked |
| TeamViewer Application Control | Application execution blocked and logged |
| uTorrent Installer | PUA detected and cleaned up |
| EICAR Test File | Detected and cleaned up |
| Data Loss Prevention | File transfer blocked and logged |
| Application Monitoring | 7-Zip application detection recorded |
| Endpoint Isolation | Administrative isolation applied and removed |
| Registry Startup Investigation | Live Discover query completed successfully |
| Network Connection Investigation | Live Discover query completed successfully |
| Weekly Web Control Reporting | Security report generated |

## Key Skills Demonstrated

- Endpoint Security Management
- Endpoint Detection and Response (EDR)
- Security Policy Configuration
- Application and Web Control
- Data Loss Prevention (DLP)
- Threat Detection and Event Analysis
- Incident Response and Endpoint Containment
- Endpoint Investigation
- Security Monitoring and Reporting
- Technical Documentation

## Key Learnings

Through this project, I developed a practical understanding of how centralized endpoint security solutions combine preventive security controls, threat detection, endpoint investigation, and incident response capabilities.

I also gained experience in validating security policies through controlled testing, distinguishing between different types of security events, and documenting observed results.

The project strengthened my understanding of endpoint security workflows relevant to Security Operations Center (SOC) environments and Cybersecurity Consulting.

## Project Report

The original project report provides additional details about the project objectives, implementation, security tests, and documented results.

[View the full Sophos EDR project report (PDF)](Sophos_EDR_Project_Report.pdf)

## Security and Privacy

All activities were performed exclusively within an authorized cybersecurity training laboratory.

The project documents educational laboratory experience and does not represent production infrastructure or professional incident response engagements.

## Author

**Mehmet Alparslan Kaya, M.A.**

Cybersecurity | Security Operations | IT Security

- [LinkedIn](https://www.linkedin.com/in/alparslan-kaya-cyber-security-engineer/)
- [GitHub Portfolio](https://github.com/Alparslan-Kaya878)

 

