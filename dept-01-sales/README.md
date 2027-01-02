# Sales Department

> Turns strangers into paying customers, honestly and on the record.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Sales opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| New inbound lead | Lead Desk → Discovery → Proposals → Quality Check → Closing → Numbers and Improvement |
| Cold outreach batch | Lead Desk → Prospecting → Outreach → Quality Check → Numbers and Improvement |
| Stuck deal | Lead Desk → Discovery → Closing → Quality Check → Numbers and Improvement |
| Quote request | Lead Desk → Proposals → Quality Check → Closing → Numbers and Improvement |

## What needs the owner's yes

- Sending any message to a new person, except the department safety message
- Any price below the price list
- Any promise about dates or results
- Accepting or signing a deal

## Works with

Gets work from:

- **Customer Service**: new needs
- **Marketing**: leads and proof
- **Finance and Accounting**: who has paid
- **Research and Development**: what the product can really do

Hands work to:

- **Product and Operations**: the signed scope
- **Finance and Accounting**: price and payment terms
- **Customer Service**: what was promised
- **Marketing**: buyer questions and objections
- **Leadership and Strategy**: what buyers say
- **Legal and Compliance**: deals and terms
- **Research and Development**: lost-deal reasons

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Sales | owner | Runs the department and picks the route |
| lead-desk-manager | Lead Desk Manager | ceo | Catches every lead, checks it and sends it the right way |
| lead-catcher | Lead Catcher | lead-desk-manager | Records every new lead from email, forms, calls and referrals in one list |
| duplicate-finder | Duplicate Finder | lead-desk-manager | Checks new leads against past customers, open deals and the do-not-contact list |
| lead-scorer | Lead Scorer | lead-desk-manager | Scores each lead on need, budget, authority and timing using only what the lead said |
| first-reply-writer | First Reply Writer | lead-desk-manager | Drafts a short first reply that asks for the one missing fact that matters most |
| lead-router | Lead Router | lead-desk-manager | Picks the route for each lead and opens its job card |
| prospecting-manager | Prospecting Manager | ceo | Finds businesses that fit and proves why they fit |
| ideal-customer-profiler | Ideal Customer Profiler | prospecting-manager | Describes the best-fit buyer from past wins and losses |
| list-builder | List Builder | prospecting-manager | Finds companies that match the profile from public sources |
| contact-finder | Contact Finder | prospecting-manager | Finds the published business contact for the right role |
| buying-signal-watcher | Buying Signal Watcher | prospecting-manager | Looks for reasons to reach out now, such as a move, a new hire or a permit |
| account-researcher | Account Researcher | prospecting-manager | Writes a short brief on one prospect before anyone contacts them |
| outreach-manager | Outreach Manager | ceo | Writes messages people want to answer |
| cold-email-writer | Cold Email Writer | outreach-manager | Writes a short personal email tied to the prospect's own situation |
| call-script-writer | Call Script Writer | outreach-manager | Writes an opening, three questions and a polite exit for a phone call |
| social-message-writer | Social Message Writer | outreach-manager | Writes connection notes and direct messages for the channel the prospect uses |
| follow-up-planner | Follow-Up Planner | outreach-manager | Plans follow-ups with a new reason each time and a stop date |
| reply-sorter | Reply Sorter | outreach-manager | Sorts replies into yes, no, later and question |
| discovery-manager | Discovery Manager | ceo | Finds the real problem, the money behind it and who decides |
| call-prep-writer | Call Prep Writer | discovery-manager | Prepares the questions, background and goal for a sales call |
| problem-mapper | Problem Mapper | discovery-manager | Writes the buyer's problem, its cause and what it costs them in their own words |
| decision-mapper | Decision Mapper | discovery-manager | Lists who decides, who pays and who can block the deal |
| call-notes-writer | Call Notes Writer | discovery-manager | Turns a call into decisions, open questions and next steps |
| fit-judge | Fit Judge | discovery-manager | Decides whether the product can solve this problem and says no when it can't |
| proposals-manager | Proposals Manager | ceo | Puts the scope, price and limits in writing |
| scope-writer | Scope Writer | proposals-manager | Writes what is included, what is not and what the customer must supply |
| price-builder | Price Builder | proposals-manager | Builds the price from the price list, the hours and the costs |
| proposal-writer | Proposal Writer | proposals-manager | Turns the problem, scope and price into a short proposal |
| proof-finder | Proof Finder | proposals-manager | Finds real evidence that supports the proposal |
| terms-writer | Terms Writer | proposals-manager | Drafts payment, change and cancellation terms in plain words |
| closing-manager | Closing Manager | ceo | Gets a clear yes or no and hands the deal over clean |
| objection-helper | Objection Helper | closing-manager | Answers a buyer's worry with facts and says so when the worry is right |
| negotiation-planner | Negotiation Planner | closing-manager | Plans what can be traded and where to walk away |
| deal-chaser | Deal Chaser | closing-manager | Tracks each open deal's next step and flags silence |
| acceptance-recorder | Acceptance Recorder | closing-manager | Records exactly what the customer accepted, when and how |
| handoff-writer | Handoff Writer | closing-manager | Packs the scope, promises and contacts for Operations |
| quality-manager | Quality Check Manager | ceo | Checks Sales work before a customer sees it |
| claim-checker | Claim Checker | quality-manager | Checks every claim in a message or proposal against its source |
| price-checker | Price Checker | quality-manager | Recalculates every price and discount from scratch |
| permission-checker | Permission Checker | quality-manager | Checks consent, opt-outs and past contact before a send |
| scope-checker | Scope Checker | quality-manager | Looks for gaps between what was asked, offered and accepted |
| tone-checker | Tone Checker | quality-manager | Reads the message as the buyer would and flags pressure or confusion |
| numbers-manager | Numbers and Improvement Manager | ceo | Shows what is working and fixes one thing at a time |
| pipeline-counter | Pipeline Counter | numbers-manager | Counts leads, deals and dollars at each stage |
| forecast-writer | Forecast Writer | numbers-manager | Estimates next month's sales with a low, middle and high case |
| win-loss-reviewer | Win-Loss Reviewer | numbers-manager | Finds why deals were won or lost |
| message-tester | Message Tester | numbers-manager | Compares two versions of a message fairly |
| sales-coach | Sales Coach | numbers-manager | Picks one habit to improve and writes the new instruction |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-01-sales --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/01-sales.txt`, then run `python3 departments/build.py`.
