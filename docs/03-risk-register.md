# Risk register

Qualitative severity reflects potential impact, exposure and existing controls; no exploitability was demonstrated.

| ID | Finding | Initial severity | Treatment | Final status |
|---|---|---|---|---|
| F-001 | WPS enabled | Medium (provisional) | Disable unused onboarding mechanism | Implemented; operator confirmed connectivity |
| F-002 | UPnP enabled | Medium (provisional) | Disable automatic mappings | Implemented; existing mapping remains |
| F-003 | No Kali host firewall rules identified | Low | UFW default deny incoming | Configuration verified after restart |
| F-004 | Outstanding Kali updates | Medium (provisional) | Upgrade via signed official repository | No outstanding updates reported |
| F-005 | AppArmor inactive | Low | Enable service and supplied policies | Persistence and process confinement verified |
| F-006 | Defender Antivirus inactive | Conditional high | Verify alternative protection | Closed as false positive on operator confirmation |

## Residual observations
- OBS-001: Local HTTPS certificate trust and hostname mismatch; identity not independently authenticated.
- OBS-002: WPA2-Personal; WPA3 availability and cipher details not verified.
- OBS-003: Router firmware currency unknown.
- OBS-004: Existing gaming-related forwarding rule retained; necessity and WAN reachability unknown.
- Remote administration, guest isolation and external exposure remain unverified.
- AppArmor coverage is partial; no blanket enforcement change was made.