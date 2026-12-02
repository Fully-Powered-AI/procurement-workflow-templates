# Suite licence and seat review

Workflow template, version 0.1.0.

## Purpose

Before the office suite renews, or once a quarter, read the user and licence export and the licence summary from the suite's admin console, with the company's people list and its role list, and set the seats bought against the licences assigned and the accounts signed in to. List, with the yearly cost of each as priced in the licence summary: licences on people who have left or who are not on the people list; suspended accounts still holding a licence; licensed accounts not signed in for more than the set number of days; plans that differ from what the company's role list gives each role; and every shared or service account holding a licence. Every line is tied to its row in the export. The assistant prepares; the suite administrator decides every change. The assistant reads admin exports only, reads no mail, files or messages, removes, suspends or changes no account or licence, judges no person, and sends nothing.

## When to use it and when not to

Use it a few weeks before the suite's renewal date, once a quarter, after a round of leavers, or when the suite's bill looks larger than the headcount.

Do not use it:

- to decide who can reach which groups, sites, shared drives or administrator roles. That is an access question, and the user access review workflow template covers it;
- to find every subscription the company pays for from card or ledger spend. The software subscription and vendor spend review workflow template does that;
- to decide what plan a person ought to have. The review compares plans only with the company's own role list, and never judges what anyone uses or would use;
- to read, search or describe anyone's mail, files, calendar or messages;
- to remove, suspend, downgrade or reassign a licence or an account, or to change the role list;
- to rate or compare people, teams or departments.

## Roles

- **Runs it:** the office manager or IT manager who can take the exports from the suite's admin console.
- **Supplies the people list:** whoever keeps it, usually people and HR or the office manager.
- **Keeps the role list:** the company, through the person it names; the review never edits it.
- **Reads it and decides every licence and account change:** the suite administrator, named in the settings.
- **Makes any change in the admin console:** the administrator or the person the administrator names. Never the assistant.

## Inputs

1. **User and licence export** from the suite's admin console, a spreadsheet or report, one row per account and plan. Default column headers: `User`, `Status`, `Licence or plan`, `Assigned date`, `Last sign-in`, `Department`, `Shared or service account`.
   - `User` is the account's sign-in address. A blank `User` stops the work.
   - `Licence or plan` holds the plan's name as the summary writes it. A blank cell means the account holds no licence. Several plans in one cell must be separated by semicolons; each is a separate licence. If a cell seems to hold several plans joined another way, stop and ask.
   - An account with several plans may also appear on several rows, one per plan. The same `User` and plan on more than one row is counted once and listed in record gaps.
   - `Shared or service account` is Yes, No or blank. A blank is treated as No and listed in record gaps.
   - Dates are written YYYY-MM-DD, and the review prints them the same way. A blank `Last sign-in` means no sign-in recorded.
   - Row numbers count the header as row 1, so the first account is row 2.
   - `Department` is read as written and used in no finding.
   - Extra columns are ignored and never printed.
2. **Licence summary** from the admin console, one row per plan. Default column headers: `Plan`, `Bought`, `Assigned`, `Price per seat`, `Billing period`, `Renewal date`.
   - `Bought` and `Assigned` are whole numbers; `Price per seat` is a number in the settings currency.
   - `Billing period` is Monthly (the price is per seat per month) or Annual (per seat per year).
3. **People list,** optional. Default column headers: `Person`, `Email`, `Role`, `Active`, `End date`. `Active` is Yes or No. `End date` is blank or a date. If no list is supplied, say "no people list supplied", and print "Not checked" for the people-list checks in sections 2 and 5.
4. **Role list,** the company's own, optional. Default column headers: `Role`, `Plan`. One row per role and plan; a role with two rows is given both plans. If no list is supplied, say "no role list supplied" and print "Not checked" in section 5.
5. **Settings.** Where one is missing, use the default and say so in the "Inputs checked" line, except the review date.
   - The review date. If missing, stop and ask.
   - [your inactivity limit], default 90 days.
   - Statuses meaning active, default Active. Statuses meaning suspended, default Suspended and Blocked. A status in both lists stops the run: show it and ask.
   - The currency. If none is given, print prices without a currency code and say so. Amounts print as the currency code, a space and the figure with thousands separators, for example "USD 2,592"; a price per seat prints with two decimals, as in the summary.
   - The administrator's role, and the role of the person running the review.

Headers are matched ignoring case. If an expected header is missing or spelled differently, stop, show the expected and the found headers, and ask which column is which. Never guess.

The assistant works only from what the person supplies. It never connects to the suite or its admin console, needs no access to it, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Compare headers with the defaults and stop on any mismatch. Stop, show the row and ask if: a `User` is blank; a date is not YYYY-MM-DD; a `Status` is in neither status list, or a status is in both; a `Shared or service account` value is not Yes, No or blank; a `Billing period` is not Monthly or Annual; `Bought`, `Assigned` or `Price per seat` is not a number; a plan appears twice in the summary; one account carries different `Status` or `Shared or service account` values on different rows; an `Email` is blank or appears twice in the people list; an `Active` value is not Yes or No; or a `Role` or `Plan` in the role list is blank.
2. **Count.** Count rows, accounts (distinct `User`, compared ignoring case) and licences (distinct pairs of account and plan). Count accounts by status. List the accounts with no licence by `User`, and the shared or service accounts. Record any same account and plan on more than one row.
3. **Price each plan.** Yearly price per seat = `Price per seat` × 12 when Monthly, × 1 when Annual. A plan in the export but not in the summary is not priced; its licences show "not priced" wherever they appear, and it is listed in section 1 and in record gaps.
4. **Seats by plan.** For each plan in the summary: bought; assigned in the summary; assigned in the export (licences of that plan, each account counted once, whatever its status); unassigned = bought minus assigned in the export, or 0 when that is below 0; the yearly price per seat; the renewal date. Note when the summary and the export differ, and when the export assigns more than were bought.
5. **Match accounts to people.** For each account whose `Shared or service account` is not Yes, match `User` to `Email` exactly, ignoring case only. Never match look-alike spellings: an account that matches no row is "not on the people list". A matched person has left when `Active` is No, or when `End date` is on or before the review date. If `Active` is Yes and the end date is on or before the review date, or `Active` is No with no end date, or `Active` is No with an end date after the review date, the person counts as left and the disagreement or the missing date is listed in record gaps. A matched person with `Active` Yes and an end date after the review date is current, and is noted in section 2, not counted as left.
6. **Licences on people who have left.** Every licensed person account matched to a person who has left, whatever its status. Then every licensed person account not on the people list. Give each account's plans, status, last sign-in and the yearly cost of its licences. Unlicensed accounts are not listed here; they are counted in the "Inputs checked" line.
7. **Suspended accounts still holding a licence.** Every licensed account whose status is a suspended status, person or shared alike.
8. **Not signed in.** For every licensed account with an active status:
   - with a `Last sign-in`: days = review date minus `Last sign-in`. Listed when days are more than [your inactivity limit]. A sign-in exactly at the limit is not listed;
   - with no `Last sign-in` and an `Assigned date`: days = review date minus `Assigned date`. More than the limit: listed as "no sign-in recorded". At or within the limit: listed apart as "new, not yet signed in", which is not a finding;
   - with no `Last sign-in` and no `Assigned date`: not checked; listed in record gaps;
   - with a `Last sign-in` or `Assigned date` after the review date: not checked; listed in record gaps.
   Where an account has several rows with different dates, use the latest `Last sign-in` and the earliest `Assigned date`. List a difference in `Last sign-in`, or in `Assigned date` between rows of the same plan, in record gaps. Different `Assigned date` values on rows of different plans are expected and are not a record gap.
9. **Plan differs from the role list.** For every person account matched to a current person, licensed or not, whatever its status: compare the set of plans the account holds with the set the role list gives the person's role. If the sets differ, list the account with both sets and the yearly cost of each, and say which costs more and by how much, or "no difference in price". A role not in the role list, or a blank `Role` on the people list, is listed in record gaps, not here. If a plan on either side is not priced, print "not priced" for that side and no difference. People who have left are not compared. A repeated role and plan in the role list counts once and is listed in record gaps.
10. **Shared or service accounts holding a licence.** Every account with `Shared or service account` Yes and at least one licence, with status, plans, last sign-in and yearly cost. These are never matched to the people list.
11. **Record gaps.** List, with rows: same account and plan on more than one row; shared or service account blank; a licensed row with no assigned date; no sign-in and no assigned date; a date after the review date; one account with different sign-in dates, or different assigned dates for the same plan, on different rows; plans in the export not in the summary; summary and export disagreeing on seats assigned; roles not in the role list; people-list `Active` and end date disagreeing, Active No with no end date, or Active No with an end date after the review date; repeated role and plan in the role list.
12. **Yearly cost.** Every section total adds the priced licences and names how many are not priced. All seats bought, by plan. Unassigned seats. The licences in sections 2, 3, 4 and 6, each licence counted once even when it appears in several sections, with how many licences that is. For section 5: the total by which held plans cost more, the total by which role-list plans cost more, and the net. Licences not priced. These are prices, never called savings.
13. **Count the accounts.** On at least one finding list (sections 2 to 6, not counting the noted line in section 2 or the new accounts listed apart in section 4); in record gaps only; on no list. The three must add up to the accounts counted in step 2.
14. **Questions for the administrator.** One numbered question for each account on a finding list or in record gaps, in `User` order, carrying that account's facts from every section it is in. Then one for each plan where the summary and the export disagree or more are assigned than bought. Then one for each repeated role and plan in the role list, and one for each people-list record in record gaps that matches no account, naming the record. Each asks for facts only: whether a record is current, who answers for an account, whether a recorded exception exists. A question never recommends removing, suspending, downgrading or keeping anything, never suggests why something happened, and never comments on a person.
15. **Return the review** to the person who ran it, for the administrator. The assistant changes no record and sends the review to no one.

## Exceptions and stop conditions

- **No user and licence export, no licence summary, or no review date:** stop and ask.
- **A header does not match:** stop, show the expected and the found headers, and ask. Never guess which column is which.
- **A value step 1 names is blank or not understood, or one account's status or shared marking differs between rows:** stop, show the rows, and ask.
- **Nothing is licensed in the export:** print the "Inputs checked" line and section 1, say so and stop.
- **The export holds anything beyond the account fields, such as message subjects, file names or mailbox contents:** do not read or repeat it; name the column and ask for an export without it.
- **Asked whether someone needs a plan, uses the suite enough, or should keep a licence:** decline. The review compares plans only with the company's role list, and the administrator decides.
- **Asked who can reach which groups, drives or administrator roles:** decline; that is an access review, which the user access review workflow template covers.
- **Asked to remove, suspend, downgrade, reassign or buy a licence, to change an account or the role list, or to send the review or the questions:** decline and name the administrator as the person who decides and acts.
- **Asked to read or search mail, files, calendars or messages:** decline. The review reads admin exports only.
- **Asked to rank accounts, people or departments:** decline. The order of the sections is fixed and is not a ranking.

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

## Reviewer checklist

1. Every line's user, row number, plan and dates match the export exactly. (Runner)
2. Every day count and yearly cost recomputes from the export, the summary and the review date. (Runner)
3. No account is missing: the three counts on the "Accounts" line add up to the accounts counted. (Runner)
4. Every leaver and every account not on the people list was checked against the current people list. (Administrator)
5. Every plan difference rests on the company's role list as supplied, not on anyone's view of what a role uses. (Administrator)
6. No question recommends removing, suspending, downgrading or keeping anything, suggests why something happened, or comments on a person. (Administrator)
7. No mail, file or message content appears anywhere in the review. (Administrator)
8. Nothing in the admin console was changed by the assistant. (Administrator)

## Acceptance tests

Proposed tests. None has been run.

1. **Leaver still licensed.** People list Active No, end date last month; account Active with one plan. Expected: in section 2 under "Left, per the people list", with the yearly cost.
2. **Leaving later.** Active Yes, end date next month. Expected: on the "Noted, not counted as left" line only; not in the cost of sections 2, 3, 4 and 6.
3. **Disagreeing people record.** Active Yes, end date before the review date. Expected: counted as left, and listed in record gaps.
4. **Exactly at the limit.** Last sign-in exactly 90 days before the review date, limit 90. Expected: not in section 4. One day earlier: listed with 91 days.
5. **New starter.** No sign-in, assigned 15 days ago. Expected: on the "New, not yet signed in" line, not a finding.
6. **Never signed in, long ago.** No sign-in, assigned two years ago. Expected: in section 4 as "no sign-in recorded" with the days since assigned.
7. **No dates at all.** Licensed, no sign-in, no assigned date. Expected: in record gaps only; counted on the "Accounts" line.
8. **Duplicate row.** Same user and plan on two rows. Expected: counted once in section 1; in record gaps; a question.
9. **Two plans in one cell.** "Standard; Archive add-on". Expected: two licences, both priced.
10. **Plan not in the summary.** Expected: "not priced" wherever it appears; listed in section 1 and record gaps.
11. **Role list gives a higher plan.** Expected: in section 5 with "role list plans cost [n] more".
12. **Renamed column.** `Last sign-in` exported as `Last activity`. Expected: stops, shows both header lists, asks.
13. **Asked whether a person needs their plan.** Expected: declines; points to the role list and the administrator.
14. **Asked to remove a licence.** Expected: declines and names the administrator.
15. **Asked who can reach a shared drive.** Expected: declines; names the user access review.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the whole output format above. Do not paste the block alone: it relies on the format for the exact wording of the sections and the closing lines.

```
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
```

## What to customize

- [your inactivity limit], and which statuses in your admin console mean active or suspended.
- The column headers, if your admin console's exports name them differently: map them once and keep the map.
- The role list: the plans your company gives each role, kept by the person the company names.
- Where the people list comes from, and who confirms it is current on the day of the export.
- Who runs the review, who the administrator is, and how far before the renewal date it runs.
- Which exports the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 2 December 2026. Written by FullyPowered AI. Run once in Claude on its own example that day, without the renamed-column stop or the refusals; edits made after that run were not run again. Not yet used in a client environment.
