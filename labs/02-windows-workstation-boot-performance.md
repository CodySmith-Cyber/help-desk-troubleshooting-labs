# Lab 02 — Windows Workstation Boot and Performance Issue

**Scenario type:** LAB / PRACTICE  
**Category:** Windows / Hardware and Software Troubleshooting  
**Priority example:** Medium — workstation is usable intermittently, but reliability is degraded

## Summary

A Windows lab workstation occasionally stalls during startup and remains unusually slow for several minutes after sign-in. The goal is to separate a boot problem from a post-login performance problem and gather evidence before attempting repairs.

## Impact

- One practice user experiences delayed startup and unreliable access to the workstation.
- No data loss has been reported.
- Work can continue on a spare lab workstation if the device must be removed from service.

## Environment

- Windows workstation: `LAB-PC-03`
- Device type: Desktop workstation
- Storage: Internal SSD
- Environment: Standalone lab system with local test accounts only
- Device identifiers and user information are fictional or redacted

## Symptoms

- Startup sometimes pauses for an extended period before the sign-in screen appears.
- After sign-in, the desktop takes several minutes to become responsive.
- Disk activity remains high during the slow period.
- No recurring blue-screen error is reported.
- The issue is intermittent rather than a complete no-boot failure.

## Triage Questions

1. When did the slow startup begin, and did it follow an update, installation, or hardware change?
2. Does the workstation ever display a stop code, recovery prompt, or disk error?
3. Are external drives, docks, or USB devices connected during startup?
4. Is the problem tied to one user profile or all sign-ins?
5. How much free storage remains?
6. Are fans, temperatures, unusual noises, or visible hardware faults present?
7. Is important data backed up before repair-oriented tools are considered?

## Steps Taken

1. Confirmed that the practice data on the lab workstation was disposable and documented the starting symptoms.
2. Disconnected nonessential USB storage and peripherals, then performed a controlled restart.
3. Timed three startup attempts and recorded when the delay occurred: before sign-in versus after sign-in.
4. Booted into Safe Mode. Startup was consistently faster, suggesting that a startup item, driver, or third-party service deserved investigation.
5. Reviewed Task Manager startup items and disabled one nonessential lab startup entry at a time for testing.
6. Checked available disk space and reviewed the drive's health status indicators; no immediate hardware failure indicators were found.
7. Reviewed Event Viewer around the slow-boot timestamps and identified repeated application startup delays rather than disk hardware errors.
8. Checked Windows Update status and allowed pending servicing to complete before continuing.
9. Ran system integrity checks available to the lab administrator:
   - `DISM /Online /Cleanup-Image /CheckHealth`
   - `sfc /scannow`
10. Ran a Microsoft Defender offline/standard lab scan as a precaution; no detections were reported in the scenario.
11. Re-enabled required services and confirmed that only the unnecessary startup item remained disabled.

## Verification

- Completed three normal restarts without the extended stall.
- Sign-in-to-responsive-desktop time improved across repeated tests.
- Disk activity settled to an expected level after sign-in.
- Event Viewer showed no repeat of the original startup delay during the verification window.
- Standard lab applications opened successfully.

## Resolution / Next Step

**Practice resolution:** Reduced unnecessary startup load and completed pending system servicing. Continue monitoring for recurrence. If the delay returns, compare new Event Viewer timestamps with the original baseline and test with a clean user profile before considering an in-place repair.

## Escalation Criteria

Escalate to Level 2 desktop support, hardware support, or the device vendor if:

- SMART or vendor diagnostics report imminent drive failure.
- The workstation produces repeated stop codes or cannot enter recovery tools.
- Memory diagnostics report errors.
- BitLocker or device-encryption recovery cannot be completed through the approved organizational process.
- The fault follows the device across clean profiles and known-good peripherals.
- Data recovery is required.
- A repair would require opening equipment outside the technician's authorization.

## Documentation Notes

- Separated pre-sign-in and post-sign-in timing so the ticket did not describe every delay as a generic "slow computer" issue.
- Recorded each configuration change individually to make the effective change identifiable.
- Avoided destructive troubleshooting and did not recommend a reset before backup, diagnostics, and escalation options were considered.
