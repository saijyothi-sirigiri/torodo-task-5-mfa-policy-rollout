# Task 5: Multi-Factor Sign-In Policy and Rollout
## Step 6 — Five policy sentences and 20 sign-in decisions

### Policy in five sentences
1. Always allow `emergency-admin` but raise an alert, and allow service accounts only from their own approved address using modern protocol (or a still-valid written old-protocol exception).
2. Block old mail protocol unless a written exception is still valid, and block sign-ins from outside India unless the account, date and country match an approved travel entry.
3. Block an unmanaged device when the account has at least 10 failed attempts in the previous 10 minutes, not counting the current attempt.
4. For Finance System, Admin Portal and VPN, allow only password+app or passkey on a managed device, ask for a second step with those methods on an unmanaged device, and block weaker methods.
5. For normal apps, allow passkey or password+app, allow password+SMS on a managed device, ask on an unmanaged device using password+SMS, and ask when only a password is used.

### 20 sample decisions
These are selected rows from `sign_ins.csv`. “Recorded result” is what the source log says; “policy decision” is what draft 3 would decide. Prior failures count only failed attempts for the same account in the 10 minutes before that row.

|#|Time|Account|App|Method|Managed?|Country / protocol|Prior failed (10m)|Recorded result|Policy decision|Why|
|---:|---|---|---|---|---|---|---:|---|---|---|
|1|12 Nov 22:05:00|emergency-admin|Admin Portal|password|no|India / modern|0|success|**ALLOW**|Emergency admin rule: always allow and alert.|
|2|02 Nov 02:01:00|svc-backup|Admin Portal|password|yes|India / modern|0|success|**ALLOW**|Service account uses its approved address and modern protocol.|
|3|24 Nov 11:46:00|svc-scanner|Mail|password|no|India / old|0|success|**BLOCK**|Service account address/protocol check; svc-scanner old-protocol exception ended 20 Nov 2026.|
|4|02 Nov 08:41:00|GCL088|Mail|password|no|India / old|0|success|**BLOCK**|Old mail protocol; no current written exception (GCL088 exception ended 31 Oct; svc-scanner exception ended 20 Nov).|
|5|23 Nov 13:02:46|GCL166|Mail|password+sms|no|Singapore / modern|0|success|**ASK**|Password+SMS is allowed on managed devices; unmanaged devices must complete a second step.|
|6|24 Nov 01:37:03|GCL183|Mail|password|no|Other / modern|1|failed|**BLOCK**|Non-India sign-in has no matching approved travel entry.|
|7|24 Nov 01:34:30|GCL140|Mail|password|no|India / modern|10|failed|**BLOCK**|10 previous failed attempts in the last 10 minutes on an unmanaged device.|
|8|02 Nov 10:25:07|GCL146|Finance System|password+app|yes|India / modern|0|success|**ALLOW**|High-risk app with strong second step; managed device allows, unmanaged device asks.|
|9|02 Nov 09:15:11|GCL193|VPN|password|no|India / modern|0|success|**BLOCK**|High-risk app requires password+app or passkey.|
|10|02 Nov 06:05:17|GCL028|Mail|password+sms|yes|India / modern|0|success|**ALLOW**|Password+SMS is allowed on managed devices; unmanaged devices must complete a second step.|
|11|02 Nov 06:02:26|GCL111|Mail|password+sms|no|India / modern|0|success|**ASK**|Password+SMS is allowed on managed devices; unmanaged devices must complete a second step.|
|12|02 Nov 06:02:11|GCL080|Mail|password|yes|India / modern|0|success|**ASK**|Password only: ask for a second step.|
|13|03 Nov 09:21:21|GCL126|Mail|passkey|yes|India / modern|0|success|**ALLOW**|Normal app with passkey or password+app.|
|14|02 Nov 09:07:24|GCL035|Roster|password+app|yes|India / modern|0|success|**ALLOW**|Normal app with passkey or password+app.|
|15|02 Nov 07:00:00|svc-sms|Booking Console|password|yes|India / modern|0|success|**ALLOW**|Service account uses its approved address and modern protocol.|
|16|02 Nov 09:28:46|GCL177|VPN|password|no|India / modern|0|success|**BLOCK**|High-risk app requires password+app or passkey.|
|17|02 Nov 13:33:20|GCL144|Finance System|password+app|yes|India / modern|0|failed|**ALLOW**|High-risk app with strong second step; managed device allows, unmanaged device asks.|
|18|02 Nov 06:25:37|GCL088|Mail|password+sms|yes|India / modern|0|success|**ALLOW**|Password+SMS is allowed on managed devices; unmanaged devices must complete a second step.|
|19|03 Nov 13:15:06|GCL145|Mail|passkey|yes|India / modern|0|success|**ALLOW**|Normal app with passkey or password+app.|
|20|24 Nov 09:00:39|GCL166|Booking Console|password+sms|no|Singapore / modern|0|success|**ASK**|Password+SMS is allowed on managed devices; unmanaged devices must complete a second step.|

### Was a normal worker blocked by mistake?
In this 20-row sample, the policy blocks the old-protocol GCL088 sign-in because its written exception ended on 31 October 2026. That is a policy-based block, not enough evidence to call it a mistaken block: the exception was expired. The GCL140 and GCL183 examples are suspicious foreign-country attempts and should not be treated as normal-worker lockouts. No ordinary, clearly legitimate worker in this sample is shown being blocked by mistake. However, this is only a 20-row sample, so it cannot prove there will be no false positives across all 10,362 sign-ins.

### Rollout caution
Before enforcement, verify all exceptions and travel records, test shared-computer and depot workflows, and give workers a working second-step method. Review every proposed block during the four-week pilot; provide a staffed recovery path so a legitimate worker is not left unable to work.