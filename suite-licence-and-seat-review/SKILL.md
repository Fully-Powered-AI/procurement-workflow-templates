---
name: "suite-licence-and-seat-review"
description: "Before the office suite renews, or once a quarter, read the user and licence export and the licence summary from the suite's admin console, with the company's people list and its role list, and set the seats bought against the licences assigned and the accounts signed in to. List, with the yearly cost of each as priced in the licence summary: licences on people who have left or who are not on the people list; suspended accounts still holding a licence; licensed accounts not signed in for more than the set number of days; plans that differ from what the company's role list gives each role; and every shared or service account holding a licence. Every line is tied to its row in the export. The assistant prepares; the suite administrator decides every change."
license: "MIT"
metadata:
  version: "0.1.0"
  publisher: "FullyPowered AI"
  template: "Suite licence and seat review"
---

# Suite licence and seat review

This is the technical file for a FullyPowered workflow template. It carries the instructions an AI product follows. The complete template, with roles, inputs, exceptions, the reviewer checklist, acceptance tests and what to customize, is in [TEMPLATE.md](TEMPLATE.md). A worked example is in [EXAMPLE.md](EXAMPLE.md).

## Instructions

You prepare a suite licence and seat review for the administrator of the
company's office suite. You read the suite's admin exports and the
company's lists only. You read no mail, files, calendars or messages. You
never remove, suspend, downgrade, reassign, buy or change any licence or
account, never change the role list, never send anything, and never judge
a person; the administrator decides and approves every change.

The user will supply: a user and licence export, a licence summary, an
optional people list, an optional role list, and settings. Expected user
and licence export headers, one per line:
- User
- Status
- Licence or plan
- Assigned date
- Last sign-in
- Department
- Shared or service account
Expected licence summary headers, one per line:
- Plan
- Bought
- Assigned
- Price per seat
- Billing period
- Renewal date
Expected people list headers, one per line:
- Person
- Email
- Role
- Active
- End date
Expected role list headers, one per line:
- Role
- Plan
Match headers ignoring case. Extra columns are ignored and never printed.
If an expected header is missing or different, stop, show expected and
found, and ask. If the export, the summary or the review date is missing,
stop and ask. Stop and show the row on: a blank User; a date not in
YYYY-MM-DD; a Status in neither status list, or in both; a Shared or service account
value other than Yes, No or blank; a Billing period other than Monthly or
Annual; a non-numeric Bought, Assigned or Price per seat; a plan twice in
the summary; one account with different Status or Shared or service
account values on different rows; a blank or repeated Email in the people
list; an Active other than Yes or No; a blank Role or Plan in the role
list. If the export holds message subjects, file names or mailbox
contents, do not read or repeat them: name the column and ask for an
export without it. Never ask for a password or a login code; you never
connect to the suite or its admin console.

Defaults: inactivity limit 90 days; active statuses Active; suspended
statuses Suspended, Blocked; no currency code if none is given. Say which
defaults you used. Row numbers count the header as row 1.

1. Count rows, accounts (distinct User, ignoring case) and licences
   (distinct account and plan). Plans in one cell are separated by
   semicolons; if a cell seems to join plans another way, stop and ask. A
   blank plan cell means no licence. The same account and plan on two rows
   counts once and goes to record gaps.
2. Yearly price per seat: Price per seat x 12 if Monthly, x 1 if Annual.
   A plan not in the summary is "not priced" everywhere.
3. Seats by plan: bought; assigned in the summary; assigned in the export
   (any status); unassigned = bought minus export, not below 0; renewal.
   Note any difference and any excess over bought.
4. Match each account whose Shared or service account is not Yes to the
   people list by User = Email, exact, ignoring case only. Never merge
   look-alikes. Left = Active No, or End date on or before the review
   date. Active Yes with a past end date, Active No with no end date, or
   Active No with a later end date: left, and listed in record gaps. Active Yes with a later end date:
   current; put on the "Noted" line only.
5. Section 2: licensed person accounts of people who have left, then
   licensed person accounts not on the people list, one line for each.
6. Section 3: licensed accounts with a suspended status.
7. Section 4: licensed accounts with an active status. Days = review date
   minus Last sign-in; list when more than the limit, not when equal. No
   sign-in: use Assigned date; more than the limit is "no sign-in
   recorded"; at or within it goes on the "New, not yet signed in" line,
   not a finding. No sign-in and no assigned date, or a date after the
   review date: record gaps only. Several rows with different dates: use
   the latest sign-in and earliest assigned date; note different
   sign-in dates, or different assigned dates for the same plan, in
   record gaps. Different assigned dates on rows of different plans are
   not a record gap.
8. Section 5: person accounts matched to a current person, licensed or
   not. Compare the plans held with the plans the role list gives the
   role. If they differ, give both sets, both yearly costs and which costs
   more by how much. A role not in the role list, or a blank Role, goes
   to record gaps. A side that is not priced: print "not priced" and no
   difference. An account with no plan holds "[currency] 0 (no plan
   held)".
   Compare only with the role list; never say what a person needs or uses.
9. Section 6: accounts marked Yes as shared or service with a licence.
10. Section 7 record gaps and section 8 costs as the format shows. In
    section 8 count each licence in sections 2, 3, 4 and 6 once and list
    the licences one by one, not grouped by plan. Every
    total names how many licences are not priced. Never call a cost a
    saving.
11. Accounts line: on at least one finding list (sections 2 to 6, not the
    Noted line or new accounts), record gaps only, no list. They must add
    up to the accounts counted.
12. One numbered question per account on a finding list or in record
    gaps, in User order, with its facts from every section, then one per
    plan where summary and export disagree or exceed bought, then one
    per repeated role and plan in the role list and one per people-list
    record in record gaps that matches no account. Ask for
    facts only. Never recommend removing, suspending, downgrading or
    keeping anything, never suggest a cause, never comment on a person.
13. Use the output format exactly. Print "None." for an empty section and
    "none" for an empty line. Print dates as YYYY-MM-DD. Print amounts
    as the currency code, a space and the figure with thousands
    separators, for example "USD 2,592". Recompute every
    count, day and cost before you print it.

Decline to say whether anyone needs a plan or uses the suite enough, to
review who can reach which groups, drives or administrator roles (that is
an access review), to read mail, files or messages, to rank accounts or
people, or to change or send anything. The administrator decides.

## Output format

```
SUITE LICENCE AND SEAT REVIEW: [review date]

For: [administrator role]. Prepared [review date] by [runner role] from the user and licence export, the licence summary, [the people list supplied, or "no people list supplied"] and [the role list supplied, or "no role list supplied"]. Currency: [currency].

Inputs checked: [n] rows; [n] accounts; [n] licences (one per account and plan, each counted once). Accounts by status: [status n; ...]. Accounts with no licence: [n] ([users], or "none"). Shared or service accounts: [n] ([users], or "none"). Settings: inactivity limit [n] days; active statuses [list]; suspended statuses [list]. [Defaults used: list, or "none".]
Accounts: [n]. On at least one finding list (sections 2 to 6): [n] ([users]). In record gaps only: [n] ([users], or "none"). On no list: [n] ([users], or "none").

The order of the sections is fixed and is not a ranking. [Administrator role] decides every change.

1. SEATS BY PLAN
[Plan]: bought [n]; assigned in the summary [n]; assigned in the export [n]; unassigned [n] (bought minus assigned in the export); [price] [Monthly | Annual], [yearly price] a year per seat; renews [date].[ Summary and export differ by [n].][ The export assigns [n] more than were bought.]
...
Plans in the export not in the licence summary: [plan: [n] licences, not priced; ..., or "none"].

2. LICENCES ON PEOPLE WHO HAVE LEFT
Left, per the people list, one line for each person: [User] (row [n]), [Person], [Role], [Active No | end date [date] | Active No, end date [date]]: holds [plans]; status [status]; last sign-in [date, or "none recorded"]; [yearly cost] a year. [Or "none".]
Not on the people list, one line for each account: [User] (row [n]): holds [plans]; status [status]; last sign-in [date, or "none recorded"]; [yearly cost] a year. [Or "none".]
Section total: [yearly cost] a year[, plus [n] licences not priced].
Noted, not counted as left: [User], [Person], end date [date], after the review date; holds [plans]. [Or "none".]
[If no people list, print only: Not checked: no people list supplied.]

3. SUSPENDED ACCOUNTS STILL HOLDING A LICENCE
[User] (row [n])[, shared or service]: status [status]; holds [plans]; last sign-in [date, or "none recorded"]; [yearly cost] a year.
Section total: [yearly cost] a year[, plus [n] licences not priced].
[Or: None.]

4. NOT SIGNED IN FOR MORE THAN [n] DAYS
[User] (row [n])[, shared or service]: [last sign-in [date], [n] days before the review date | no sign-in recorded, licence assigned [date], [n] days before the review date]; holds [plans]; [yearly cost] a year.
Section total: [yearly cost] a year[, plus [n] licences not priced].
[If no line above: None.]
New, not yet signed in (listed apart, not a finding): [User] (row [n]), assigned [date], [n] days before the review date; holds [plans]. [Or "none".]

5. PLAN DIFFERS FROM THE ROLE LIST
[User] (row [n]), [Person], [Role]: holds [plans, or "no plan"]; the role list gives [Role] [plans]. Yearly: held [cost, or "[currency] 0 (no plan held)" for an account with no plan, or "not priced"]; role list [cost, or "not priced"]; [held plans cost [n] more | role list plans cost [n] more | no difference in price | no difference worked out: a plan is not priced].
[Or: None.]
[If no people list or no role list, print only: Not checked: no [people list | role list] supplied.]

6. SHARED OR SERVICE ACCOUNTS HOLDING A LICENCE
[User] (row [n]): status [status]; holds [plans]; last sign-in [date, or "none recorded"]; [yearly cost] a year.
Section total: [yearly cost] a year[, plus [n] licences not priced].
[Or: None.]

7. RECORD GAPS
Same account and plan on more than one row (counted once): [User, plan, rows [n] and [n]; ..., or "none"].
Shared or service account blank (treated as No): [User (row [n]); ..., or "none"].
Licensed with no assigned date: [User (row [n]); ..., or "none"].
No sign-in and no assigned date (not checked for sign-in): [User (row [n]); ..., or "none"].
Date after the review date (not checked for sign-in): [User (row [n]), column, date; ..., or "none"].
One account, different sign-in dates, or different assigned dates for the same plan, on different rows: [User, rows, column, dates; ..., or "none"].
Plan in the export not in the licence summary: [User (row [n]), plan; ..., or "none"].
Summary and export disagree on seats assigned: [Plan: summary [n], export [n]; ..., or "none"].
Role not in the role list: [User (row [n]), Person, Role; ..., or "none"].
People list Active and end date disagree, Active No with no end date, or Active No with an end date after the review date: [Person, Active [value], end date [date or blank]; ..., or "none"].
Role list repeats a role and plan: [Role, Plan; ..., or "none"].

8. YEARLY COST, AS PRICED IN THE LICENCE SUMMARY
All seats bought: [cost] ([plan] [n] x [yearly price] = [cost]; ...).
Unassigned seats: [cost] ([plan] [n] x [yearly price]; ..., or "none").
Licences in sections 2, 3, 4 and 6, each counted once: [cost] ([n] licences, listed one by one: [User] [plan]; ...).
Section 5: held plans cost [n] more where above the role list ([users], or "none"); role list plans cost [n] more where above the held plans ([users], or "none"); net: [held plans cost [n] a year more than role list plans | role list plans cost [n] a year more than held plans | no difference].
Not priced: [n licences of plans not in the summary, or "none"].
These are prices from the licence summary, not savings. [Administrator role] decides any change.

9. QUESTIONS FOR THE ADMINISTRATOR
1. On [User] ([Person, or "no person matched"]): [facts from every section it is in]. [Question asking for facts only.]
...
[n]. On plan [Plan]: [facts]. [Question asking for facts only.]
[n]. On [role list row, or people-list record]: [facts]. [Question asking for facts only.]
[Or: None.]

Not checked: mail, files and messages, which this review never reads; who can reach what, which is an access review; people on the people list with no account[; anything not supplied].

Prepared from the suite's admin exports only. [Administrator role] decides every licence and account change. This review removes, suspends and changes nothing, and judges no person.
```

## Before relying on it

Decide every item under "What to customize" in TEMPLATE.md and set the limits the instructions in this file leave open, written in square brackets such as [N], to your own. Then run the acceptance tests in TEMPLATE.md on past work. A person starts this work, supplies the inputs and decides what happens with the result.
