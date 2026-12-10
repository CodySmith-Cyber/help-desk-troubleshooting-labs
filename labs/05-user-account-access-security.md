# Lab 05 — User Account and Access Issue with Security-Safe Handling

**Scenario type:** LAB / PRACTICE  
**Category:** Accounts / Access / Security Awareness  
**Priority example:** Medium — one practice user cannot sign in; no confirmed compromise indicators

## Summary

A practice user reports repeated sign-in failures and asks support to "just give me a temporary password" through chat. The support task is to restore access only through an approved identity-verification process while checking for simple causes such as Caps Lock, an expired password, or an account lockout.

## Impact

- One practice user cannot access a lab workstation and training materials.
- No other users report sign-in failures.
- No privileged or administrator account is involved.
- The user is frustrated, making clear communication and firm security boundaries important.

## Environment

- Workstation: Shared Windows lab workstation, `LAB-PC-05`
- Account type: Standard practice user account
- Authentication: Lab-managed sign-in process
- Support channel: Simulated chat and ticket workflow
- No real credentials, identity documents, recovery codes, or account identifiers are included

## Symptoms

- User receives a message stating that the account is locked or the password is incorrect.
- The user believes the password was entered correctly.
- Sign-in failures began after a recent password change in the simulated scenario.
- The user requests a temporary password through an unverified chat channel.

## Triage Questions

1. What exact error message appears, without asking the user to disclose a password?
2. Is Caps Lock, Num Lock, keyboard language, or a stuck key affecting entry?
3. Is the user signing in to the correct workstation, account, and environment?
4. Did the password recently expire or change?
5. Has the user successfully signed in from another approved device or location?
6. Are repeated failures still occurring, suggesting an old device or saved credential is retrying?
7. Can identity be verified through the organization's approved process?
8. Are there indicators of compromise, such as unfamiliar prompts, unexpected MFA requests, or sign-ins the user does not recognize?

## Steps Taken

1. Explained that passwords and temporary credentials must never be sent through ordinary chat or email.
2. Declined to bypass identity verification or MFA and explained the approved account-recovery route in plain language.
3. Confirmed the exact error text and checked basic entry issues: Caps Lock, keyboard layout, username spelling, and workstation selection.
4. Asked the user to stop repeated attempts temporarily to avoid extending a lockout while the account state was checked.
5. Reviewed the simulated account status through the practice administrator checklist and found the account locked after repeated failed attempts.
6. Checked whether a second lab device might be retrying with an outdated saved credential; the practice user identified an old test session that was then signed out.
7. Directed the account unlock and reset through the approved identity-verification workflow. The support technician did not view, receive, or set a shared password.
8. Had the user create a new password privately at the secure prompt and confirm only that the process completed.
9. Cleared the outdated saved credential on the lab device to prevent another automatic lockout.
10. Documented the outcome without recording any secret or personal identity-verification details.

## Verification

- Practice user signed in successfully with the new credential.
- A second sign-in after a workstation restart also succeeded.
- No additional lockout occurred during the observation period.
- User confirmed access to the lab training folder.
- MFA prompts, where used in the practice workflow, were approved only by the account owner through the normal prompt.

## Resolution / Next Step

**Practice resolution:** Account was unlocked and reset through the approved verification process. An outdated saved credential that could have caused repeated failures was removed. User was reminded not to share passwords or MFA codes with support personnel.

## Escalation Criteria

Escalate to identity, systems, or security support immediately if:

- The user reports MFA prompts they did not initiate.
- Successful sign-ins appear from unfamiliar locations or devices.
- Repeated lockouts continue after saved credentials are cleared.
- A privileged, service, executive, or emergency-access account is involved.
- Identity cannot be verified through an approved method.
- The user requests an exception to MFA, password, or access policy.
- Mailbox rules, password changes, or account settings appear altered without the user's knowledge.
- There is any indication of phishing, credential theft, or active compromise.

## Documentation Notes

- Documented observable facts: error type, lockout state, old-session finding, verification method category, and successful sign-in.
- Did not document the password, MFA code, recovery answers, identity-document numbers, or private verification details.
- Recorded the user's unsafe temporary-password request neutrally and noted that secure handling guidance was provided.
- Kept the tone factual; the goal is safe access restoration, not blaming the user.
