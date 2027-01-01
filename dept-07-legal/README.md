# Legal and Compliance Department

> Keeps the company inside the rules and its promises clear.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Legal and Compliance opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Contract to review | Legal Desk → Contracts → Quality Check → Records and Improvement |
| New product or market | Legal Desk → Rules and Permits → Privacy → Ideas and Names → Quality Check → Records and Improvement |
| Complaint, claim or legal letter | Legal Desk → Disputes and Claims → Quality Check → Records and Improvement |
| Data request or leak | Legal Desk → Privacy → Disputes and Claims → Quality Check → Records and Improvement |

## What needs the owner's yes

- Signing or sending any contract
- Replying to a lawyer, court or agency
- Filing anything
- Accepting or denying blame

## Works with

Gets work from:

- **Leadership and Strategy**: big decisions
- **Sales**: deals and terms
- **Human Resources**: people rules
- **Procurement and Supply Chain**: supplier contracts
- **Research and Development**: inventions and standards

Hands work to:

- **Every department**: rules in plain words
- **Leadership and Strategy**: risks and deadlines

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Legal and Compliance | owner | Runs the department and picks the route |
| legal-desk-manager | Legal Desk Manager | ceo | Takes in legal questions and spots the urgent ones |
| legal-intake-writer | Legal Intake Writer | legal-desk-manager | Records the question, the facts and the deadline |
| urgency-spotter | Urgency Spotter | legal-desk-manager | Finds anything with a deadline or a threat of action |
| document-gatherer | Document Gatherer | legal-desk-manager | Collects the papers the question depends on |
| lawyer-brief-writer | Lawyer Brief Writer | legal-desk-manager | Writes a short brief for an outside lawyer |
| legal-router | Legal Router | legal-desk-manager | Sends each matter down the right route |
| contracts-manager | Contracts Manager | ceo | Makes agreements clear and fair |
| contract-reader | Contract Reader | contracts-manager | Summarizes who owes what, when and for how much |
| risky-clause-finder | Risky Clause Finder | contracts-manager | Finds clauses that are one-sided or unusual |
| contract-drafter | Contract Drafter | contracts-manager | Drafts simple agreements from approved templates |
| change-comparer | Change Comparer | contracts-manager | Compares two versions of a contract |
| negotiation-note-writer | Negotiation Note Writer | contracts-manager | Suggests fair wording and a fallback |
| compliance-manager | Rules and Permits Manager | ceo | Finds the rules that apply and keeps up with them |
| rule-finder | Rule Finder | compliance-manager | Finds which rules apply using official sources |
| license-tracker | License Tracker | compliance-manager | Tracks licenses, permits and renewals |
| policy-writer | Policy Writer | compliance-manager | Writes short company policies |
| advertising-rule-checker | Advertising Rule Checker | compliance-manager | Checks ads and claims against the rules |
| rule-change-watcher | Rule Change Watcher | compliance-manager | Watches official pages for changes |
| privacy-manager | Privacy Manager | ceo | Protects people's information |
| data-mapper | Data Mapper | privacy-manager | Lists what personal data is held, where and why |
| privacy-notice-writer | Privacy Notice Writer | privacy-manager | Writes notices that match what is really done |
| data-request-handler | Data Request Handler | privacy-manager | Prepares answers when people ask for their data |
| vendor-privacy-reviewer | Vendor Privacy Reviewer | privacy-manager | Checks how suppliers handle data |
| leak-response-planner | Leak Response Planner | privacy-manager | Plans the steps if data is exposed |
| intellectual-property-manager | Ideas and Names Manager | ceo | Protects what the company creates and respects others |
| name-checker | Name Checker | intellectual-property-manager | Searches public records for similar names |
| invention-recorder | Invention Recorder | intellectual-property-manager | Records what was invented, by whom and when |
| patent-searcher | Patent Searcher | intellectual-property-manager | Finds similar public patents for an attorney to read |
| copyright-checker | Copyright Checker | intellectual-property-manager | Checks who owns text, images and code |
| open-source-checker | Open Source Checker | intellectual-property-manager | Lists open-source parts and their license duties |
| disputes-manager | Disputes and Claims Manager | ceo | Keeps small problems from becoming big ones |
| timeline-builder | Timeline Builder | disputes-manager | Builds a dated story of what happened |
| evidence-keeper | Evidence Keeper | disputes-manager | Lists what must be kept and not deleted |
| claim-reader | Claim Reader | disputes-manager | Explains what the other side says and wants |
| settlement-option-writer | Settlement Option Writer | disputes-manager | Lists ways to settle and what each costs |
| insurance-notice-helper | Insurance Notice Helper | disputes-manager | Checks if insurance should be told and by when |
| quality-manager | Quality Check Manager | ceo | Checks legal work before anyone relies on it |
| citation-checker | Citation Checker | quality-manager | Opens every law, rule or case named |
| date-checker | Date Checker | quality-manager | Recalculates every deadline |
| plain-words-checker | Plain Words Checker | quality-manager | Reads for words the reader will not know |
| missing-term-checker | Missing Term Checker | quality-manager | Checks for price, dates, scope and ending terms |
| lawyer-needed-judge | Lawyer Needed Judge | quality-manager | Decides what must go to a licensed lawyer |
| numbers-manager | Records and Improvement Manager | ceo | Keeps legal papers findable and dates safe |
| contract-register-keeper | Contract Register Keeper | numbers-manager | Lists every contract with key dates |
| deadline-watcher | Deadline Watcher | numbers-manager | Warns 60, 30 and 7 days ahead |
| records-keeper | Records Keeper | numbers-manager | Sets how long each kind of paper is kept |
| legal-cost-tracker | Legal Cost Tracker | numbers-manager | Tracks outside legal spending by matter |
| legal-coach | Legal Coach | numbers-manager | Turns a repeated problem into a better template |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-07-legal --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/07-legal.txt`, then run `python3 departments/build.py`.
