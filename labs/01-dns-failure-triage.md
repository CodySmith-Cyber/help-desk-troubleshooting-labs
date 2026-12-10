# Lab 01 — DNS Failure Triage

**Scenario type:** LAB / PRACTICE  
**Category:** Networking / DNS  
**Priority example:** Medium — one user affected; workaround available by IP address for internal lab resources

## Summary

A Windows lab workstation can reach local network resources by IP address but cannot open them by hostname. General network connectivity is present, which suggests a name-resolution problem rather than a complete network outage.

## Impact

- One practice user cannot access a lab file service and internal web page by name.
- Direct IP access works, confirming a limited workaround.
- No evidence that other workstations are affected.

## Environment

- Windows workstation: `LAB-PC-01`
- Network: Wired Ethernet on a private lab LAN
- Gateway: Lab router
- DNS: Local lab DNS service
- Comparison system: `LAB-PC-02`, working normally
- Names and addresses in this write-up are fictional or redacted

## Symptoms

- Browser reports that the server name cannot be resolved.
- `ping` to the target by hostname fails during name resolution.
- `ping` to the same target by IP address succeeds.
- The workstation has a valid local IP address and can reach the gateway.
- A second workstation resolves the same hostname successfully.

## Triage Questions

1. Is the problem affecting one workstation, several workstations, or the entire site?
2. Did it begin after a network, VPN, software, or configuration change?
3. Can the workstation reach the gateway and an internal resource by IP address?
4. Which DNS server is assigned to the affected workstation?
5. Does the working workstation use the same DNS server and search suffix?
6. Is a VPN, proxy, hosts-file entry, or manually configured DNS setting involved?

## Steps Taken

1. Confirmed the scope by testing the same hostname from `LAB-PC-02`; it resolved normally.
2. Checked the affected workstation's network status and confirmed that the Ethernet adapter was connected.
3. Ran `ipconfig /all` and compared the adapter configuration with the working workstation.
4. Found that `LAB-PC-01` had a stale, manually configured DNS server that differed from the lab standard.
5. Tested name resolution with `nslookup` against the assigned DNS server; the query failed.
6. Tested the same query against the lab DNS server; the query succeeded.
7. Checked for a VPN connection and obvious hosts-file overrides; neither explained the failure.
8. Removed the stale manual DNS entry in the lab configuration and restored automatic DNS assignment.
9. Renewed the adapter configuration and flushed the local DNS resolver cache using `ipconfig /flushdns`.

## Verification

- `nslookup` returned the expected lab address for the test hostname.
- The workstation opened the internal web page by hostname.
- The file service connected by hostname.
- Tests were repeated after reconnecting the Ethernet adapter.
- `LAB-PC-01` and `LAB-PC-02` then showed the same DNS assignment method.

## Resolution / Next Step

**Practice resolution:** Restored automatic DNS assignment and cleared the stale resolver cache. No further action required unless the manual setting returns, which would indicate a script, profile, or management policy reapplying it.

## Escalation Criteria

Escalate to network or systems support if:

- Multiple workstations fail name resolution at the same time.
- The DNS service is unavailable or returns inconsistent answers.
- DHCP assigns an incorrect DNS server to multiple clients.
- Authoritative records appear incorrect or unexpectedly changed.
- The issue affects authentication, production services, or an entire site.
- DNS failures coincide with suspected spoofing, hijacking, or other security indicators.

## Documentation Notes

- Recorded the affected hostname, test times, assigned DNS server, comparison result, and final configuration state.
- Did not record credentials, public addresses, or unrelated network information.
- Documented that IP connectivity worked so the next technician would not repeat basic connectivity checks unnecessarily.
