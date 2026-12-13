# Final security assessment report

**Date:** 13 December 2026  
**Assessment type:** Defensive configuration review and hardening

## Executive summary
A residential router, Windows host and Kali Linux VM were assessed. Five planned security improvements were implemented without reported disruption to ordinary network functionality. Outstanding Kali updates decreased from 288 to zero, UFW was activated with default-deny inbound policy, and AppArmor loaded 172 profiles. WPS and UPnP were disabled.

## Scope and approach
Authorised personal infrastructure only. Configuration inspection, local diagnostics, operator verification, qualitative risk classification, controlled changes and post-restart validation. No exploitation or comprehensive penetration testing.

## Findings and treatment
Three findings were provisionally rated medium (WPS, UPnP, outstanding updates) and two low (missing host firewall, inactive AppArmor). All five planned treatments were implemented. An apparent antivirus deficiency was closed after alternative protection was identified and confirmed by the operator.

## Operational results
Windows effective firewall policies already blocked unsolicited inbound connections by default. The Kali firewall and AppArmor configuration persisted after restart, APT reported no pending updates, no listening sockets were reported and four ICMP requests succeeded. Normal router connectivity was operator-confirmed.

## Limitations and residual risk
Router firmware currency, WPA3 support, remote administration, guest isolation, actual WAN exposure and gaming port forwarding necessity were not verified. Inbound firewall efficacy was inspected rather than traffic-tested. AppArmor coverage is partial. Windows patch completeness and alternative antivirus efficacy were not independently tested. Evidence is sanitised and self-reported.

## Recommendations
Periodically review router updates, authorised devices, firewall settings, patch status and forwarding rules. Verify remaining router controls and assess gaming mapping necessity. Review AppArmor profiles individually before changing modes. Keep backups and security controls enabled during maintenance.

## Conclusion
The assessment demonstrates practical security auditing, defensive configuration, patch troubleshooting, change control, validation and transparent reporting. Results support measurable configuration improvements, not a guarantee of network security.

See the accompanying investigation, risk register, remediation log and validation records for supporting evidence.