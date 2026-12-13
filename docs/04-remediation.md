# Remediation and change log

| Change | Action | Outcome |
|---|---|---|
| CHG-001 | VirtualBox pre-hardening recovery snapshot | Operator confirmed creation |
| CHG-002 | Initial full upgrade | Download failure, HTTP 404 |
| CHG-003 | Correct repository URI; use official HTTPS mirror; preserve signing key | Upgrade completed; zero pending updates |
| CHG-004 | Install and configure UFW | Active, logging low, persistent |
| CHG-005 | Enable AppArmor | 172 profiles loaded |
| CHG-006 | Disable WPS | Operator confirmed |
| CHG-007 | Disable UPnP | Operator confirmed normal connectivity; gaming rule remains |

## Patch troubleshooting
APT initially reported 288 upgrades and four new dependencies. Multiple downloads failed from a mirror that endpoint web protection flagged. The cause of the flag was not independently established. Repository configuration was corrected after a duplicate URI entry was discovered; a backup was created. The official HTTPS source and existing archive signing key were retained. Subsequent APT refresh reported all packages up to date. No antivirus exclusions or disabling were required.

## Firewall implementation
Installed UFW; set default deny incoming and allow outgoing; enabled low logging and startup activation. Confirmed outbound DNS, ICMP and package repository connectivity.

## AppArmor
Enabled the service with systemctl. Retained supplied profile modes to avoid unnecessary compatibility risk. Restart confirmed active confinement for one running process.

## Rollback
VM snapshot provides recovery point; repository configuration backup retained. Router settings can be restored individually if needed, after reviewing operational and security impact. No rollback was required in reported testing.