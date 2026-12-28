# Task 5: Multi-Factor Sign-In Policy and Rollout
## Step 1 – Sign-in policy flowchart

Apply the rules from top to bottom. The first matching rule decides the result.

```text
                         START: Sign-in attempt
                                   |
                     Is the account emergency-admin?
                         /                    \
                       YES                    NO
                        |                      |
                ALLOW + raise alert      Is it a service account?
                                          /                \
                                        YES                NO
                                         |                  |
                             Own approved IP address?    Is old mail protocol used?
                                  /       \                 /        \
                                NO        YES             YES         NO
                                |          |               |           |
                              BLOCK   Modern protocol?  Valid, unexpired
                                         /    \          written exception?
                                       YES    NO           /       \
                                        |      |          YES       NO
                                      ALLOW  Check old      |         |
                                             protocol    Continue   BLOCK
                                             exception
                                                |
                                   Valid, unexpired exception?
                                         /             \
                                       YES             NO
                                        |               |
                                     ALLOW            BLOCK

                         For non-service accounts:
                                   |
                         Is country outside India?
                              /            \
                            YES            NO
                             |              |
                  Is account + day +      Continue
                  country in travel list?
                       /       \
                     YES       NO
                      |         |
                   Continue   BLOCK
                      |
          10+ failed tries in previous 10 minutes
          (excluding this sign-in) AND device unmanaged?
                       /              \
                     YES              NO
                      |                |
                    BLOCK          Is app high-risk?
                              (Finance System, Admin Portal, VPN)
                                      /       \
                                    YES       NO
                                     |         |
                          Is method password+app or passkey?
                                  /       \
                                NO        YES
                                |          |
                              BLOCK   Is device managed?
                                       /       \
                                     YES       NO
                                      |         |
                                    ALLOW      ASK
                                               (second step)

                     NORMAL APP:
                     passkey or password+app -> ALLOW
                     password+sms on managed device -> ALLOW
                     password+sms on other device -> ASK
                     password only -> ASK
```

### Important notes
- Old mail protocol is blocked unless a written exception is still valid. The exception end date is the last allowed day.
- Service accounts are allowed only from their own listed IP address and with a modern protocol, except for a valid written old-protocol exception.
- The travel exception must match the account, date, and country.
- The failed-attempt rule counts the previous 10 minutes, not the current attempt.
- The policy applies to both successful and failed sign-in events.
