# Post-remediation validation and evidence

Sanitised transcriptions of terminal results, not raw logs or screenshots.

## EV-017 / EV-020: UFW after restart

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
```

## EV-019 / EV-020: AppArmor after restart
172 loaded profiles: 22 enforce, 78 complain, 72 unconfined. Three running processes with defined profiles: one enforce and two complain. Before remediation no profiles were loaded.

## EV-020: APT
Official HTTPS repository reached successfully; All packages are up to date.

## EV-020: Listening services
sudo ss -tulnp returned column headings only. No listening sockets were reported.

## EV-020: Connectivity
Four ICMP requests transmitted and received; 0% packet loss; mean round-trip time 13.022 ms. This is a limited connectivity check, not a performance benchmark.

## Router validation
Operator confirmed WPS and UPnP disabled and normal device connectivity. Existing gaming-related forwarding entry remains. No router restart persistence or independent external accessibility test was recorded.

## Acceptance
Five planned actions implemented. Kali persistence verified after restart. Router configuration changes and functionality operator-confirmed. Independent inbound firewall traffic testing not performed.