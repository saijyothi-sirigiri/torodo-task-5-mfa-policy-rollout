# Task 5 – Step 4: What happened on the night of 24 November?

## Main incident

The main suspicious activity was against account **GCL140** in the **Mail** app.

- Time window: **24 November 2026, 01:30–03:53** (timestamps as recorded in `sign_ins.csv`)
- Attempts for GCL140 in this window: **336**
- Failed attempts: **336**
- Successful attempts: **0**
- Method: **password**
- Device: **unknown / unmanaged**
- Source addresses: several `192.0.2.x` addresses
- Country values: `India` and `Other`

The activity used many source addresses and repeated password attempts. It looks like a password-guessing or password-spraying pattern, but the log alone does not prove who operated it.

## Wider activity in the same window

Across 01:00–04:00 on 24 November, the log contains **962** sign-in events for **41 accounts**. There were **960 failures and 2 successes** overall. The two successes were not for GCL140; they should be checked separately.

## Decision

GCL140 should be treated as a high-priority security incident. Block or temporarily disable the account, revoke active sessions, reset its password through the approved recovery process, and review mailbox activity and the two successful sign-ins from the wider time window. Check whether the source addresses are related and confirm the `Other` country value because the dataset does not identify the actual country.

## Answer to the task question

- **Which account?** GCL140
- **How many tries?** 336
- **Did one work?** No. All 336 attempts failed.
