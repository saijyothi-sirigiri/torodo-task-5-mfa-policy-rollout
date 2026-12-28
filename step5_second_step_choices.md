# Task 5: Multi-Factor Sign-In Policy and Rollout
## Step 5 – Choose a second step for three groups

I checked `people.csv` and `second_step_options.csv`.

### What the people file shows

- **34 people have no smartphone** (22 do not share a computer; 12 do).
- **39 people use a shared computer** (27 have a smartphone; 12 do not).
- **26 people work in Finance or IT** (14 Finance and 12 IT).

These groups overlap, so the counts must not be added together.

## Recommended choices

| Group | Who is included | Recommended second step | Reason |
|---|---|---|---|
| 1. Staff without a smartphone | All 34 people with `has_smartphone = no` | Security key | Does not need a smartphone and works on a shared computer. It is not easily tricked out of a person. Cost: ₹1,900 per person. |
| 2. Staff using shared computers who have a smartphone | 27 people with `uses_shared_computer = yes` and `has_smartphone = yes` | Passkey on own phone | The option supports a QR code on a shared computer. The passkey stays on the worker's own phone and is not given to the shared computer. Cost: ₹0 per person. |
| 3. Finance and IT staff | 26 people in Finance or IT | Security key | These teams use sensitive systems. The security key cannot be tricked out of a person according to the options table, and it works on shared computers. Cost: ₹1,900 per person. |

## Rollout notes

- Do not require SMS or app codes as the main protection for Finance and IT: both can be tricked out of a person.
- Give each worker their own security key; do not share keys between staff.
- Enrol and test the second step with each worker before enforcing it.
- Keep a safe recovery process: verify identity using the company's approved in-person or supervisor-assisted process. Never reset a second step only because someone called and asked.
- Because Group 1 and Group 3 overlap, issue one security key to each person who belongs to both groups, not two keys.
