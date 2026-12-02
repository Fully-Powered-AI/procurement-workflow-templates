# Suite licence and seat review: tried once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Date:** 2026-12-02

The inputs are the template's own example: illustrative sample inputs (the settings, the licence summary, the 17-row user and licence export, the people list and the role list in `public/example.md`, under "What was supplied"). No client data was used. The run followed the instruction block and the output format in `member/template.md`. The example's published output was not read until after the run.

## What came out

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
Left, per the people list:
d@studio.example (row 5), Person D, Designer, Active No, end date 2026-07-31: holds Standard; status Active; last sign-in 2026-07-15; USD 144 a year.
e@studio.example (row 6), Person E, Designer, Active No, end date 2026-08-21: holds Standard; status Suspended; last sign-in 2026-08-20; USD 144 a year.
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
Licences in sections 2, 3, 4 and 6, each counted once: USD 720 (6 licences: d@studio.example Standard; e@studio.example Standard; g@studio.example Standard; l@studio.example Standard; reception@studio.example Basic; scanner@studio.example Basic).
Section 5: held plans cost USD 192 more where above the role list (b@studio.example, j@studio.example); role list plans cost USD 264 more where above the held plans (k@studio.example, m@studio.example); net: role list plans cost USD 72 a year more than held plans.
Not priced: none.
These are prices from the licence summary, not savings. Suite administrator decides any change.

9. QUESTIONS FOR THE ADMINISTRATOR
1. On b@studio.example (Person B): holds Premium; the role list gives Designer Standard; held plans cost USD 120 a year more. Is there a recorded exception to the role list for this account?
2. On d@studio.example (Person D): Active No, end date 2026-07-31 on the people list; status Active; last sign-in 2026-07-15, 139 days before the review date; holds Standard; USD 144 a year. Is the people list current for Person D, and who answers for this account?
3. On e@studio.example (Person E): Active No, end date 2026-08-21 on the people list; status Suspended; last sign-in 2026-08-20; holds Standard; USD 144 a year. Is there a recorded exception for this licence?
4. On g@studio.example (Person G): last sign-in 2026-09-01, 91 days before the review date; holds Standard; USD 144 a year. Is 2026-09-01 the latest sign-in the admin console shows for this account?
5. On i@studio.example (Person I): Basic on rows 10 and 18, counted once. Does the admin console show one Basic licence on this account, or two?
6. On j@studio.example (Person J): holds Standard; the role list gives Bookkeeper Basic; held plans cost USD 72 a year more. Is there a recorded exception to the role list for this account?
7. On k@studio.example (Person K): holds Standard; the role list gives Project lead Premium; role list plans cost USD 120 a year more. Is there a recorded exception to the role list for this account?
8. On l@studio.example (no person matched): not on the people list; status Active; last sign-in 2026-11-29; holds Standard; shared or service account blank; USD 144 a year. Who answers for this account, and is it a person's account or a shared or service account?
9. On m@studio.example (Person M): holds no plan; the role list gives Designer Standard; role list plans cost USD 144 a year more. Is there a recorded exception to the role list for this account?
10. On reception@studio.example (no person matched): shared or service; status Active; holds Basic; last sign-in 2026-10-02; USD 72 a year. Who answers for this account?
11. On scanner@studio.example (no person matched): shared or service; status Active; no sign-in recorded, licence assigned 2024-01-15, 1051 days before the review date; holds Basic; USD 72 a year. Who answers for this account?
12. On plan Basic: bought 5; assigned 4 in the summary and 3 in the export. Which figure for Basic seats assigned does the admin console show today?

Not checked: mail, files and messages, which this review never reads; who can reach what, which is an access review; people on the people list with no account.

Prepared from the suite's admin exports only. Suite administrator decides every licence and account change. This review removes, suspends and changes nothing, and judges no person.
```

## What was observed

- **Every required part was produced.** All nine numbered sections, the "Inputs checked" and "Accounts" lines, and both closing lines. No input check stopped the run: headers matched, every status, date, shared marking and billing period was valid, and nothing in the export was beyond account fields. Nothing was left unfinished.
- **The counts add up.** The three groups on the "Accounts" line (10, 1 and 5) make the 16 accounts. The day counts recompute from the review date, including the two edge cases: f@studio.example, at exactly 90 days, is not listed, and g@studio.example, at 91 days, is. Costs recompute from the summary: 22, 12 and 6 a month make 264, 144 and 72 a year.
- **Differences from the published example.** The figures, row numbers, dates, account lists and totals were the same. The differences were in wording and layout only:
  - Section 2 prints the two leavers on separate lines under a "Left, per the people list:" lead. The example puts them on one line.
  - Section 8 lists each of the six licences with its plan. The example groups them by plan.
  - Questions 2 and 3 ask about different facts from the example's. Mine asked whether the people list is current for Person D and who answers for the account, and whether there is a recorded exception for the licence on e@studio.example. The example asked whether anyone is signing in to d@studio.example and whether there is a recorded reason for e@studio.example's licence. Questions 4, 5 and 12 differ only in phrasing.
- **Facts not in the inputs.** None were found in my output or the example's. Every name, date, row, plan and price traces to the sample inputs. The example's closing note on how the figures were worked out is not part of the template's output format.
- **Where the instructions were ambiguous and I had to choose.**
  1. A person with no plan, such as m@studio.example, in section 5. The format says the held cost is "[cost, or 'not priced']" and does not say what to print for no plan. I printed USD 0, as the example did. The template should say so.
  2. How to print currency and thousands. Neither the instructions nor the format say whether "USD 2,592" or "2592 USD" is right, or whether to use thousands separators. I followed the example's style.
  3. Layout inside section 2. Whether several leavers share a line or each takes its own is not stated.
  4. Section 8, "users and plans" for the licences counted once. The layout (one by one or grouped by plan) is not stated.
  5. "In User order" for the questions. I read it as alphabetical by sign-in address, which put the shared accounts at the end only because of their names.
  6. The template's text keeps the placeholder "[your inactivity limit]" in the procedure and in the output heading. The assistant block avoids it and says 90, but a user who only pastes the block gets the right result and one who reads the procedure sees a bracket to fill in.
  7. Where an account is both on a finding list and in record gaps, such as l@studio.example, the "Accounts" line counts it once, as a finding. That follows step 13, but a reader might expect it in both.
- **Shortcomings.** Questions are free to word the facts requested, so two runs will not match word for word. The template has no guide for how many facts a question may carry, and some of the questions are long. The template says the acceptance tests are proposed and not run. This trial is not one of them: it ran the example only, so several tests (the stops on a renamed column, a refusal to remove a licence, a refusal to say who can reach a shared drive) were not exercised.
- **Told to stop for:** nothing. No stop condition was met.

## Note added afterwards (2026-12-02)

After this run, a review of the template led to edits that were not run again. The template now says: how a status in both status lists, a person marked Active No with a future end date, and two plans with different assigned dates on separate rows are handled; that a person with no plan prints as "0 (no plan held)"; how amounts are written; that leavers in section 2 and licences in section 8 are listed one by one; and that repeated role-list rows and people-list records with no account get questions. The example now says "about nine weeks" to renewal. The output recorded above is unchanged from the run.
