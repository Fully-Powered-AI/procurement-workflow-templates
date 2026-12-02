# Suite licence and seat review: an example

*Illustrative example with sample data.* A review run about nine weeks before the office suite renews, at a small illustrative architecture studio. The studio, its people, its accounts and its plan names exist nowhere; the people are Person A to Person N, and the plans are called Basic, Standard and Premium.

## What was supplied

**Settings:** review date 2026-12-01. Inactivity limit 90 days. Active statuses: Active. Suspended statuses: Suspended, Blocked. Currency: USD. Administrator: Suite administrator. Run by: Office manager.

**Licence summary (sample),** from the admin console:

| Plan | Bought | Assigned | Price per seat | Billing period | Renewal date |
|---|---|---|---|---|---|
| Premium | 3 | 3 | 22.00 | Monthly | 2027-01-31 |
| Standard | 10 | 9 | 12.00 | Monthly | 2027-01-31 |
| Basic | 5 | 4 | 6.00 | Monthly | 2027-01-31 |

**User and licence export (sample),** from the admin console, 17 rows. The header is row 1, so a@studio.example is row 2 and the last row is row 18.

| User | Status | Licence or plan | Assigned date | Last sign-in | Department | Shared or service account |
|---|---|---|---|---|---|---|
| a@studio.example | Active | Premium | 2024-02-01 | 2026-11-30 | Leadership | No |
| b@studio.example | Active | Premium | 2024-02-01 | 2026-11-28 | Projects | No |
| c@studio.example | Active | Standard | 2025-03-10 | 2026-11-27 | Design | No |
| d@studio.example | Active | Standard | 2025-05-12 | 2026-07-15 | Design | No |
| e@studio.example | Suspended | Standard | 2023-09-04 | 2026-08-20 | Design | No |
| f@studio.example | Active | Standard | 2025-01-06 | 2026-09-02 | Projects | No |
| g@studio.example | Active | Standard | 2025-01-06 | 2026-09-01 | Design | No |
| h@studio.example | Active | Standard | 2026-11-16 | | Design | No |
| i@studio.example | Active | Basic | 2024-06-03 | 2026-11-30 | Office | No |
| j@studio.example | Active | Standard | 2024-06-03 | 2026-11-25 | Finance | No |
| k@studio.example | Active | Standard | 2025-08-11 | 2026-11-20 | Projects | No |
| n@studio.example | Active | Premium | 2025-04-07 | 2026-11-30 | Projects | No |
| l@studio.example | Active | Standard | 2025-02-03 | 2026-11-29 | Design | |
| m@studio.example | Active | | | 2026-11-30 | Design | No |
| reception@studio.example | Active | Basic | 2024-01-15 | 2026-10-02 | Office | Yes |
| scanner@studio.example | Active | Basic | 2024-01-15 | | Office | Yes |
| i@studio.example | Active | Basic | 2024-06-03 | 2026-11-30 | Office | No |

**People list (sample):**

| Person | Email | Role | Active | End date |
|---|---|---|---|---|
| Person A | a@studio.example | Studio director | Yes | |
| Person B | b@studio.example | Designer | Yes | |
| Person C | c@studio.example | Designer | Yes | |
| Person D | d@studio.example | Designer | No | 2026-07-31 |
| Person E | e@studio.example | Designer | No | 2026-08-21 |
| Person F | f@studio.example | Designer | Yes | |
| Person G | g@studio.example | Designer | Yes | |
| Person H | h@studio.example | Designer | Yes | |
| Person I | i@studio.example | Office coordinator | Yes | |
| Person J | j@studio.example | Bookkeeper | Yes | |
| Person K | k@studio.example | Project lead | Yes | |
| Person M | m@studio.example | Designer | Yes | |
| Person N | n@studio.example | Project lead | Yes | 2026-12-18 |

**Role list (sample),** the studio's own:

| Role | Plan |
|---|---|
| Studio director | Premium |
| Project lead | Premium |
| Designer | Standard |
| Office coordinator | Basic |
| Bookkeeper | Basic |

## What came back

```
SUITE LICENCE AND SEAT REVIEW: 2026-12-01

For: Suite administrator. Prepared 2026-12-01 by Office manager from the user and licence export, the licence summary, the people list supplied and the role list supplied. Currency: USD.

Inputs checked: 17 rows; 16 accounts; 15 licences (one per account and plan, each counted once). Accounts by status: Active 15; Suspended 1. Accounts with no licence: 1 (m@studio.example). Shared or service accounts: 2 (reception@studio.example, scanner@studio.example). Settings: inactivity limit 90 days; active statuses Active; suspended statuses Suspended, Blocked. Defaults used: none.
Accounts: 16. On at least one finding list (sections 2 to 6): 10 (b@studio.example, d@studio.example, e@studio.example, g@studio.example, j@studio.example, k@studio.example, l@studio.example, m@studio.example, reception@studio.example, scanner@studio.example). In record gaps only: 1 (i@studio.example). On no list: 5 (a@studio.example, c@studio.example, f@studio.example, h@studio.example, n@studio.example).

The order of the sections is fixed and is not a ranking. Suite administrator decides every change.

1. SEATS BY PLAN
Premium: bought 3; assigned in the summary 3; assigned in the export 3; unassigned 0 (bought minus assigned in the export); USD 22.00 Monthly, USD 264 a year per seat; renews 2027-01-31.
Standard: bought 10; assigned in the summary 9; assigned in the export 9; unassigned 1 (bought minus assigned in the export); USD 12.00 Monthly, USD 144 a year per seat; renews 2027-01-31.
Basic: bought 5; assigned in the summary 4; assigned in the export 3; unassigned 2 (bought minus assigned in the export); USD 6.00 Monthly, USD 72 a year per seat; renews 2027-01-31. Summary and export differ by 1.
Plans in the export not in the licence summary: none.

2. LICENCES ON PEOPLE WHO HAVE LEFT
Left, per the people list: d@studio.example (row 5), Person D, Designer, Active No, end date 2026-07-31: holds Standard; status Active; last sign-in 2026-07-15; USD 144 a year. e@studio.example (row 6), Person E, Designer, Active No, end date 2026-08-21: holds Standard; status Suspended; last sign-in 2026-08-20; USD 144 a year.
Not on the people list: l@studio.example (row 14): holds Standard; status Active; last sign-in 2026-11-29; USD 144 a year.
Section total: USD 432 a year.
Noted, not counted as left: n@studio.example, Person N, end date 2026-12-18, after the review date; holds Premium.

3. SUSPENDED ACCOUNTS STILL HOLDING A LICENCE
e@studio.example (row 6): status Suspended; holds Standard; last sign-in 2026-08-20; USD 144 a year.
Section total: USD 144 a year.

4. NOT SIGNED IN FOR MORE THAN 90 DAYS
d@studio.example (row 5): last sign-in 2026-07-15, 139 days before the review date; holds Standard; USD 144 a year.
g@studio.example (row 8): last sign-in 2026-09-01, 91 days before the review date; holds Standard; USD 144 a year.
scanner@studio.example (row 17), shared or service: no sign-in recorded, licence assigned 2024-01-15, 1051 days before the review date; holds Basic; USD 72 a year.
Section total: USD 360 a year.
New, not yet signed in (listed apart, not a finding): h@studio.example (row 9), assigned 2026-11-16, 15 days before the review date; holds Standard.

5. PLAN DIFFERS FROM THE ROLE LIST
b@studio.example (row 3), Person B, Designer: holds Premium; the role list gives Designer Standard. Yearly: held USD 264; role list USD 144; held plans cost USD 120 more.
j@studio.example (row 11), Person J, Bookkeeper: holds Standard; the role list gives Bookkeeper Basic. Yearly: held USD 144; role list USD 72; held plans cost USD 72 more.
k@studio.example (row 12), Person K, Project lead: holds Standard; the role list gives Project lead Premium. Yearly: held USD 144; role list USD 264; role list plans cost USD 120 more.
m@studio.example (row 15), Person M, Designer: holds no plan; the role list gives Designer Standard. Yearly: held USD 0; role list USD 144; role list plans cost USD 144 more.

6. SHARED OR SERVICE ACCOUNTS HOLDING A LICENCE
reception@studio.example (row 16): status Active; holds Basic; last sign-in 2026-10-02; USD 72 a year.
scanner@studio.example (row 17): status Active; holds Basic; last sign-in none recorded; USD 72 a year.
Section total: USD 144 a year.

7. RECORD GAPS
Same account and plan on more than one row (counted once): i@studio.example, Basic, rows 10 and 18.
Shared or service account blank (treated as No): l@studio.example (row 14).
Licensed with no assigned date: none.
No sign-in and no assigned date (not checked for sign-in): none.
Date after the review date (not checked for sign-in): none.
One account, different dates on different rows: none.
Plan in the export not in the licence summary: none.
Summary and export disagree on seats assigned: Basic: summary 4, export 3.
Role not in the role list: none.
People list Active and end date disagree, or Active No with no end date: none.
Role list repeats a role and plan: none.

8. YEARLY COST, AS PRICED IN THE LICENCE SUMMARY
All seats bought: USD 2,592 (Premium 3 x 264 = 792; Standard 10 x 144 = 1,440; Basic 5 x 72 = 360).
Unassigned seats: USD 288 (Standard 1 x 144; Basic 2 x 72).
Licences in sections 2, 3, 4 and 6, each counted once: USD 720 (6 licences: d@studio.example, e@studio.example, g@studio.example and l@studio.example, Standard; reception@studio.example and scanner@studio.example, Basic).
Section 5: held plans cost USD 192 more where above the role list (b@studio.example, j@studio.example); role list plans cost USD 264 more where above the held plans (k@studio.example, m@studio.example); net: role list plans cost USD 72 a year more than held plans.
Not priced: none.
These are prices from the licence summary, not savings. Suite administrator decides any change.

9. QUESTIONS FOR THE ADMINISTRATOR
1. On b@studio.example (Person B): holds Premium; the role list gives Designer Standard; held plans cost USD 120 a year more. Is there a recorded exception to the role list for this account?
2. On d@studio.example (Person D): Active No, end date 2026-07-31 on the people list; holds Standard; status Active; last sign-in 2026-07-15, 139 days before the review date; USD 144 a year. Is anyone signing in to this account now, and if so, who?
3. On e@studio.example (Person E): Active No, end date 2026-08-21 on the people list; status Suspended; holds Standard; last sign-in 2026-08-20; USD 144 a year. Is there a recorded reason for the licence to stay on this account?
4. On g@studio.example (Person G): last sign-in 2026-09-01, 91 days before the review date; holds Standard; USD 144 a year. Is 2026-09-01 the latest sign-in the admin console holds for this account?
5. On i@studio.example (Person I): Basic on rows 10 and 18, counted once. Does the admin console show this licence assigned once or twice?
6. On j@studio.example (Person J): holds Standard; the role list gives Bookkeeper Basic; held plans cost USD 72 a year more. Is there a recorded exception to the role list for this account?
7. On k@studio.example (Person K): holds Standard; the role list gives Project lead Premium; role list plans cost USD 120 a year more. Is there a recorded exception to the role list for this account?
8. On l@studio.example (no person matched): not on the people list; holds Standard; status Active; last sign-in 2026-11-29; shared or service account blank; USD 144 a year. Who answers for this account, and is it a person's account or a shared or service account?
9. On m@studio.example (Person M): holds no plan; the role list gives Designer Standard; role list plans cost USD 144 a year more. Is there a recorded exception to the role list for this account?
10. On reception@studio.example (no person matched): shared or service; holds Basic; last sign-in 2026-10-02; USD 72 a year. Who answers for this account?
11. On scanner@studio.example (no person matched): shared or service; holds Basic; no sign-in recorded, licence assigned 2024-01-15, 1051 days before the review date; USD 72 a year. Who answers for this account?
12. On plan Basic: bought 5; assigned 4 in the summary and 3 in the export. Which figure for Basic seats assigned does the admin console show today?

Not checked: mail, files and messages, which this review never reads; who can reach what, which is an access review; people on the people list with no account.

Prepared from the suite's admin exports only. Suite administrator decides every licence and account change. This review removes, suspends and changes nothing, and judges no person.
```

How the figures were worked out: yearly price per seat is the monthly price times 12 (22.00 x 12 = 264; 12.00 x 12 = 144; 6.00 x 12 = 72). Day counts run from each date to the review date, 2026-12-01. f@studio.example last signed in on 2026-09-02, exactly 90 days before the review date, so it is not listed. Person D and Person E have left, so they are not compared with the role list. The licences counted once in section 8 are d@studio.example (in sections 2 and 4), e@studio.example (sections 2 and 3), g@studio.example (section 4), l@studio.example (section 2), reception@studio.example (section 6) and scanner@studio.example (sections 4 and 6): four at USD 144 and two at USD 72, USD 720.
