# Task 5 – Step 3: Sign-ins from countries without an approved trip

Compared `sign_ins.csv` with `travel.csv` using account, country, and sign-in date.

## Result

- Foreign-country sign-ins checked: **666**
- Covered by an approved travel entry: **15** (GCL166 in Singapore: 7; GCL172 in Nepal: 8)
- Not covered by the travel list: **651**
- Accounts with at least one unapproved foreign-country sign-in: **40**
- Successful sign-ins among the unapproved records: **1** (GCL183)

## Accounts to investigate

| Account | Unapproved sign-ins | Successful sign-ins |
|---|---:|---:|
| GCL007 | 10 | 0 |
| GCL015 | 11 | 0 |
| GCL017 | 12 | 0 |
| GCL033 | 12 | 0 |
| GCL036 | 13 | 0 |
| GCL037 | 9 | 0 |
| GCL041 | 10 | 0 |
| GCL048 | 12 | 0 |
| GCL049 | 14 | 0 |
| GCL054 | 11 | 0 |
| GCL055 | 11 | 0 |
| GCL067 | 10 | 0 |
| GCL075 | 12 | 0 |
| GCL078 | 9 | 0 |
| GCL080 | 10 | 0 |
| GCL086 | 10 | 0 |
| GCL087 | 9 | 0 |
| GCL097 | 14 | 0 |
| GCL103 | 9 | 0 |
| GCL109 | 14 | 0 |
| GCL112 | 12 | 0 |
| GCL125 | 11 | 0 |
| GCL129 | 8 | 0 |
| GCL130 | 9 | 0 |
| GCL132 | 8 | 0 |
| GCL135 | 10 | 0 |
| GCL140 | 221 | 0 |
| GCL162 | 12 | 0 |
| GCL163 | 13 | 0 |
| GCL164 | 10 | 0 |
| GCL167 | 8 | 0 |
| GCL168 | 12 | 0 |
| GCL173 | 10 | 0 |
| GCL174 | 15 | 0 |
| GCL179 | 12 | 0 |
| GCL180 | 15 | 0 |
| GCL181 | 13 | 0 |
| GCL183 | 11 | 1 |
| GCL184 | 9 | 0 |
| GCL190 | 10 | 0 |

## Conclusion

The 40 accounts above signed in from the country value `Other` on 24 November 2026, and none had a matching account/date/country entry in `travel.csv`. GCL183 is the most urgent account to investigate because one of its 11 unapproved sign-ins succeeded. GCL140 also stands out with 221 unapproved attempts, although none succeeded.

Do not label the `Other` value as a specific country: the source file does not identify which country it represents. Confirm the source/IP and contact the account owners. Under policy rule 4, these sign-ins would be blocked unless a matching travel entry exists.

Approved travel exceptions: GCL166 – Singapore, 23–27 November 2026; GCL172 – Nepal, 16–20 November 2026.