# Investigation and network topology

## Logical topology (sanitised)

```mermaid
flowchart TD
 Internet --> Router[Residential router / firewall / Wi-Fi]
 Router --> Windows[Windows 11 host]
 Router --> Console[Gaming console]
 Router --> Other[Other recognised devices]
 Windows --> NAT[VirtualBox NAT]
 NAT --> Kali[Kali Linux VM]
 Windows -.-> VPN[VPN adapter]
 Windows -.-> HostOnly[VirtualBox host-only adapter]
```

Physical LAN, NAT, host-only and VPN interfaces were identified; actual VPN routing was not independently verified.

## Baseline evidence
| Evidence | Observation |
|---|---|
| EV-001/002 | Kali interface and routes; Windows adapter configuration; separate physical and virtual networks |
| EV-003 | Residential router firewall enabled; firmware update date unavailable |
| EV-004 | Both wireless bands WPA2-Personal; strong password rating; WPS on |
| EV-005/006 | Gaming-related UDP forwarding entry; UPnP on; DMZ off |
| Asset review | Operator recognised listed devices; no detailed inventory retained |
| EV-007 | No listening sockets reported by ss |
| EV-008 | Empty nftables ruleset; IPv4 iptables filter chains ACCEPT |
| EV-009 | 288 package updates available |
| EV-010/011 | AppArmor module loaded; no policies; service disabled |
| EV-012/013 | Windows firewall enabled; effective inbound Block and outbound Allow for all profiles |
| EV-014/015 | Defender Antivirus inactive; alternative antivirus registered and protection confirmed by operator |

## TLS certificate observation
Router offered HTTPS. Firefox reported SEC_ERROR_UNKNOWN_ISSUER. Certificate subject named a local hub hostname, not its numeric address; issuer identified a vendor intermediate CA. RSA 2048-bit, SHA-256 with RSA, valid on assessment date. Identity and certificate chain were not independently authenticated. No compromise was established.

## Diagnostic commands
Linux: ip -br a; ip route; sudo ss -tulnp; sudo nft list ruleset; sudo iptables -L -n -v; sudo apt update; apt list --upgradable; sudo aa-status; systemctl status apparmor --no-pager.

Windows: ipconfig; Get-NetFirewallProfile (including ActiveStore); Get-MpComputerStatus; Get-CimInstance (AntivirusProduct); Get-HotFix.

Recent Windows security update recorded on 12 December 2026; complete update currency not independently established.