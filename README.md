# Home Network Security Assessment & Hardening

**Project 02 | Defensive cybersecurity portfolio | 13 December 2026**

## Overview
I conducted a configuration-based assessment of my residential network, Windows 11 host and Kali Linux virtual machine. I established a baseline, classified risks, implemented defensive controls and validated the results.

## Results

| Control | Before | After |
|---|---|---|
| WPS | Enabled | Disabled |
| UPnP | Enabled | Disabled |
| Kali host firewall | No rules identified | UFW active; default deny inbound |
| Firewall logging | None | Enabled (low) |
| Outstanding Kali updates | 288 | 0 |
| Repository transport | HTTP | HTTPS |
| AppArmor profiles loaded | 0 | 172 |
| Profiles in enforce mode | 0 | 22 |
| Running processes in enforce mode | 0 | 1 |
| Listening sockets reported | None | None |

All five planned remediation actions were implemented. Post-restart checks confirmed Kali security control persistence and normal outbound connectivity (0% packet loss over four ICMP requests). Normal home network functionality was confirmed by the operator.

## Environment
Windows 11, Oracle VirtualBox (NAT), Kali Linux, residential router, Surfshark Antivirus, Windows Defender Firewall, UFW, AppArmor, APT, Bash and PowerShell.

## Project documentation
- [Project brief and scope](docs/01-project-brief.md)
- [Investigation and network topology](docs/02-investigation.md)
- [Risk register](docs/03-risk-register.md)
- [Remediation and change log](docs/04-remediation.md)
- [Validation and evidence](docs/05-validation.md)
- [Final assessment report](docs/06-final-report.md)

## Skills demonstrated
Network architecture, TCP/IP, TLS certificate interpretation, security configuration auditing, Windows and Linux administration, risk classification, patch management, firewall implementation, application confinement, troubleshooting, rollback planning and technical reporting.

## Troubleshooting
During patch management, web protection blocked a download mirror. I investigated the failures, corrected the repository configuration to use an official HTTPS mirror, retained package signature verification and endpoint protection, and verified that no upgrades remained.

## Limitations and ethics
This was a defensive configuration assessment of personally controlled infrastructure, not a comprehensive penetration test. External reachability, router firmware currency, remote administration, guest isolation and WPA3 availability were not independently verified. An existing gaming-related port forwarding rule remains for review. Inbound firewall behaviour was assessed by configuration inspection, not independent traffic testing. Public documentation excludes personal network identifiers, credentials and raw certificate fingerprints. Evidence consists of sanitised transcriptions and operator observations.

## Previous project
[Project 01 – Building an Isolated Penetration Testing Lab](https://github.com/dannymps88/penetration-testing-home-lab) documents the virtual lab deployment, network configuration and troubleshooting that established the foundation for this assessment.

## Project 03 – Android Mobile Security Assessment

[Android Mobile Security Assessment & Hardening](https://github.com/dannymps88/android-mobile-security-assessment) extends the portfolio into Android security architecture, application permissions, privacy, account protection and validated configuration hardening.
