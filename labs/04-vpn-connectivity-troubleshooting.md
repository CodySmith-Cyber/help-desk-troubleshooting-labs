# Lab 04 — VPN Connectivity Troubleshooting

**Scenario type:** LAB / PRACTICE  
**Category:** Networking / VPN  
**Priority example:** Medium — one lab user cannot reach private resources remotely

## Summary

A WireGuard client that previously worked in a home-lab environment begins timing out after the client device moves to a different network. The user has normal internet access but cannot establish a VPN handshake or reach lab resources through the tunnel.

## Impact

- One practice user cannot access private lab services remotely.
- Local internet browsing remains functional.
- No other lab VPN profiles are reported affected.
- Administrative access is still available locally for troubleshooting.

## Environment

- Client: Windows laptop with a lab WireGuard profile
- Server: WireGuard service running in a Docker-based home-lab environment on Ubuntu Server
- Remote network: Practice guest Wi-Fi network
- Private resources: Lab-only services identified by internal names
- Keys, endpoint addresses, ports, and configuration secrets are intentionally omitted

## Symptoms

- VPN activation appears to start, but no recent handshake is shown.
- Private lab names do not resolve while the tunnel is active.
- Private lab IP addresses are unreachable through the VPN.
- Normal websites load without the VPN.
- The same client profile worked from the previous network.

## Triage Questions

1. Does the client have normal internet access before starting the VPN?
2. Is the failure limited to one client, one remote network, or all remote users?
3. When was the last successful VPN handshake?
4. Has the server, router, firewall, endpoint address, or client configuration changed?
5. Can the client resolve the VPN endpoint name?
6. Is the system time correct on the client and server?
7. Does the problem persist on a different network, such as a phone hotspot used for testing?
8. Is the user trying to reach resources by name, by IP address, or both?

## Steps Taken

1. Confirmed that the client had normal internet access with the VPN disconnected.
2. Checked the WireGuard client status and confirmed that no new handshake had occurred since the network change.
3. Verified that the client system time was correct.
4. Confirmed that the endpoint hostname resolved, eliminating a basic public DNS failure.
5. Tested from a second network. The VPN handshake succeeded there, narrowing the problem to the practice guest network or its handling of the VPN traffic.
6. Checked the home-lab server locally:
   - Ubuntu Server was running.
   - The Docker container hosting the VPN service was up.
   - The WireGuard interface was present.
   - Recent service logs showed successful handshakes from the alternate test network.
7. Reviewed the router configuration at a high level and confirmed that the existing forwarding rule remained present; no configuration values are reproduced in this portfolio.
8. Returned to the guest network and confirmed that the handshake still timed out.
9. Documented the guest network as the likely restriction point rather than repeatedly regenerating keys or rebuilding the server.
10. Re-tested name resolution after connecting from the working network and confirmed that the lab DNS path functioned through the tunnel.

## Verification

- Successful WireGuard handshake observed from the alternate network.
- Private lab service reachable by its internal name through the tunnel.
- Private lab service reachable by its lab IP address.
- Disconnecting and reconnecting the VPN reproduced a successful handshake.
- No server rebuild or key replacement was required.

## Resolution / Next Step

**Practice resolution:** The VPN server and client profile were functioning. The practice guest network appeared to block or fail to pass the VPN traffic. The user-level resolution is to use an approved alternate network or request assistance from that network's administrator. If this were an organizational environment, the ticket would be updated with the network-specific finding and closed or routed according to policy rather than changing managed security controls without approval.

## Escalation Criteria

Escalate to network, systems, or security support if:

- No clients can establish a handshake.
- The VPN service or host is down.
- Endpoint, firewall, certificate, or routing changes are suspected.
- Logs indicate scanning, repeated unauthorized attempts, or a possible compromised key.
- A private key may have been shared, lost, or stored insecurely.
- Split-tunnel or DNS behavior exposes traffic outside approved policy.
- The issue affects a site-to-site tunnel or business-critical remote access.

## Documentation Notes

- Recorded handshake status and test-network comparisons without including private keys, full configuration files, public endpoint details, or peer identifiers.
- Distinguished three separate checks: internet access, tunnel establishment, and DNS through the tunnel.
- Avoided the common troubleshooting error of regenerating credentials before proving that the client configuration was at fault.
