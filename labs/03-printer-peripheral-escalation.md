# Lab 03 — Printer and Peripheral Escalation Example

**Scenario type:** LAB / PRACTICE  
**Category:** Peripherals / Printing  
**Priority example:** Medium — one department workflow is delayed; alternate printer available

## Summary

A practice user cannot print to a shared network printer. The printer appears offline on the user's workstation, several jobs are stuck in the queue, and other lab users can print successfully. Initial troubleshooting isolates the problem to the workstation's queue and port configuration, but a recurring driver fault requires an organized escalation.

## Impact

- One practice user cannot print time-sensitive training handouts.
- Other users can print to the same device.
- An alternate printer is available as a workaround.
- No confidential documents are included in the practice queue.

## Environment

- User workstation: `LAB-PC-04`
- Peripheral: Shared lab network printer, `LAB-PRN-01`
- Connection: Ethernet-connected printer; workstation prints through a standard TCP/IP port
- Print method: Shared lab printing configuration
- Names, queues, and addresses are fictional or redacted

## Symptoms

- Printer status shows **Offline** on `LAB-PC-04`.
- Three jobs remain in the local queue with an error state.
- The printer's ready light is on and its built-in status page shows it is connected to the lab network.
- Another workstation prints a test page successfully.
- Restarting the application does not clear the failed jobs.

## Triage Questions

1. Can anyone print to the device, or is the outage limited to one workstation or user?
2. Does the printer display a hardware, paper, toner, or network error?
3. Are jobs stuck locally, on a print server, or at the device?
4. Did the printer's address, driver, queue, or workstation configuration recently change?
5. Can the user print to another printer?
6. Does the workstation reach the printer's lab address?
7. Are the documents confidential, requiring special handling before queue contents are inspected or cleared?

## Steps Taken

1. Confirmed scope: another workstation printed successfully, and the device itself reported ready.
2. Checked the printer for paper, toner, open trays, and visible hardware errors; none were present.
3. Verified that `LAB-PC-04` could reach the printer on the lab network.
4. Reviewed the local print queue and identified three failed jobs blocking later output.
5. With the practice user's approval, cancelled the failed jobs rather than repeatedly resubmitting them.
6. Restarted the Windows Print Spooler service and confirmed that the queue returned to an empty state.
7. Compared the workstation's printer port with the known-good lab configuration and found that it pointed to an obsolete lab port.
8. Reconnected the workstation to the correct standard TCP/IP port configuration.
9. Printed a Windows test page successfully.
10. Asked the practice user to print the original non-sensitive lab document; it completed successfully.
11. Observed the original driver warning recur after the workstation restarted, indicating that the immediate fault was corrected but the underlying driver package remained unstable.

## Verification

- Printer status changed from offline to ready.
- Windows test page printed successfully.
- Practice document printed completely and in the correct order.
- Queue remained empty after the successful job.
- A second workstation continued to print normally.
- Driver warning recurrence was documented rather than treating the ticket as fully resolved.

## Resolution / Next Step

**Immediate practice resolution:** Restored printing by clearing failed jobs, restarting the spooler, and correcting the port configuration.

**Next step:** Escalate the recurring driver warning to Level 2 desktop support with the workstation model, driver version, event timestamps, and the steps already completed. Recommend testing an approved current driver package during a maintenance window rather than repeatedly reinstalling drivers during the user's work period.

## Escalation Criteria

Escalate immediately or sooner if:

- No users can print and the device or print server is unavailable.
- The printer reports a hardware fault, repeated jam, fuser problem, or electrical issue.
- The approved driver repeatedly crashes the spooler or workstation.
- Secure-release or badge printing fails for multiple users.
- A queue contains sensitive documents and cannot be cleared safely by authorized staff.
- The problem affects a business-critical deadline and no workaround is available.
- Vendor service, parts replacement, or print-server administration is required.

## Documentation Notes

- Documented scope first: device operational, one workstation affected.
- Listed the failed-job count without recording document contents or filenames containing personal information.
- Separated the immediate workaround/resolution from the unresolved recurring driver issue.
- Included the exact evidence Level 2 would need: affected workstation, printer label, driver version, timestamps, port finding, and verification results.
