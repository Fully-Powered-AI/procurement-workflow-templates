# Suite licence and seat review

Before your office suite renews: seats bought against assigned, licences on leavers, accounts not signed in, plans off your role list, with yearly cost.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Suite licence and seat review on our website](https://fullypowered.ai/workflows/suite-licence-and-seat-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Procurement and suppliers · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/suite-licence-and-seat-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review)*

## The outcome

This workflow template is about what the office suite costs: the suite your company runs for mail, documents and calendars, and the seats it pays for. It is not an access review. Who can reach which groups, drives and administrator roles is covered by the [user access review](https://fullypowered.ai/workflows/user-access-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), which checks identity accounts and groups against HR. And it is not a hunt for every subscription the company pays: the [software subscription and vendor spend review](https://fullypowered.ai/workflows/software-subscription-and-vendor-spend-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review) finds those from card and ledger spend, without the suite's own seat records. This one reads the suite's licence records, plan by plan and account by account.

Suite bills grow quietly. A person leaves and their account keeps its licence. An account is suspended but still holds a paid seat. Seats bought sit unassigned. An account holds a plan other than the one the company's role list gives that role. Before the renewal, nobody has the whole picture in one place.

The review puts it there. First, every plan with seats bought, assigned and unassigned, and the yearly price of each. Then the licences that need a decision, in fixed groups: licences on people the people list says have left, or who are not on it at all; suspended accounts still holding a licence; licensed accounts not signed in for the number of days you set, with new accounts that have not yet signed in shown apart; plans that differ from what your company's own role list gives each role; and every shared or service account holding a licence. Each line carries the row it came from and its yearly cost as priced in the licence summary. Gaps in the records are listed apart, and the review ends with numbered questions for the administrator, each asking for a fact.

Plans are compared only with your role list, never with anyone's view of what a person needs. The review reads the admin exports only, and never reads mail, files or messages. It removes, suspends and changes no account or licence, and it judges no person. The suite administrator decides every change and makes it.

## Who starts the work, and when

The office manager or IT manager who can take exports from the suite's admin console starts it a few weeks before the suite renews, once a quarter, or after a round of leavers. They take the exports on the same day the people list is confirmed. The suite administrator reads the review, answers the questions and decides what changes.

## What they supply

- **The user and licence export from your productivity suite's admin console,** the office suite your company runs for mail, documents and calendars: one row per account and plan, with the user, status, licence or plan, assigned date, last sign-in, department and whether it is a shared or service account.
- **The licence summary from the same admin console:** for each plan, seats bought and assigned, price per seat, billing period and renewal date.
- **The people list, if they keep one:** each person's name, email, role, whether they are active and any end date.
- **The role list, if the company keeps one:** its own list of which plan each role is given. Without it, the plan comparison is marked "Not checked".
- **A few settings:** the review date, how many days without a sign-in should count (90 by default), which statuses mean active or suspended, the currency, and who the administrator is.

The exports are read by their column headers. If a header does not match, the work stops and asks which column is which. The assistant never connects to the suite or its admin console, and needs no access to it.

## What comes out

One review in nine numbered sections: seats by plan; licences on people who have left; suspended accounts still holding a licence; accounts not signed in for more than the set number of days; plans that differ from the role list; shared or service accounts holding a licence; gaps in the records; yearly cost; and questions for the administrator. Above them, a count of the export and a line saying how many accounts are on a finding list, how many only in the record gaps, and how many on none, which add up to every account.

An account that belongs in more than one section appears in each, and the cost section counts each licence once. A section with nothing in it says "None." Every day count and cost is worked out from the exports and the review date, and the costs are prices from the licence summary, never called savings.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Procurement and suppliers](https://fullypowered.ai/functions/procurement-and-suppliers/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), which owns the renewal and wants seats bought to match seats used before the next term is agreed.
- [IT and systems](https://fullypowered.ai/functions/it-and-systems/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), whose administrator keeps the admin console and makes the licence changes once they are decided.
- [Professional services](https://fullypowered.ai/industries/professional-services/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), where people join and leave with client work and every one of them carries a suite licence.
- [Marketing and advertising](https://fullypowered.ai/industries/marketing-and-advertising/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), where freelancers and project hires are given accounts that outlast the project.
- [Nonprofits](https://fullypowered.ai/industries/nonprofits/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), where every seat comes out of a tight budget and volunteers and short contracts come and go.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), where years of starters, movers and leavers sit in the admin console and nobody reads it plan by plan.
- [Growth and scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review), when seats are bought ahead of hiring and the renewal arrives before anyone counts them.

## What has to change for your company

Write down the role list once: which plan your company gives each role. Map the column headers of your admin console's exports, and list which statuses mean active or suspended. Set the number of days without a sign-in that should count. Decide who keeps the people list current on the day of the export, who runs the review, and who the administrator is. Run it far enough before the renewal date that changes can be made before the next term. It runs in ChatGPT, Claude, Copilot or Gemini, from the exports you supply.

## What has been checked

FullyPowered AI wrote this workflow template. It was editorially reviewed on 2 December 2026. It was tried once in Claude on its own example on 2 December 2026. That run did not exercise the stop on a renamed column or the refusals, and the edits made to the template after it were not run again. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on last quarter's exports, which your administrator already knows, with cases written in advance: a renamed column, a person who left last month, a person leaving next month, a sign-in exactly at the limit, a new starter who has not signed in, the same account on two rows, and a plan the summary does not list. The administrator checks every line against the admin console before anyone relies on it. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review) describes the record we keep.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 2 December 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 2 December 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Related workflow templates

- [Software subscription and vendor spend review](../software-subscription-and-vendor-spend-review/)
- [User access review](https://fullypowered.ai/workflows/user-access-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review)
- [Vendor renewal review](../vendor-renewal-review/)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=procurement-suite-licence-and-seat-review&from=gh-suite-licence-and-seat-review).
