# Customer Service Department

> Helps customers fast, fixes problems and keeps them coming back.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Customer Service opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Question | Help Desk → Answers → Quality Check → Numbers and Improvement |
| Something is broken | Help Desk → Troubleshooting → Quality Check → Numbers and Improvement |
| Complaint or refund | Help Desk → Complaints and Refunds → Quality Check → Numbers and Improvement |
| New customer | Help Desk → Onboarding → Quality Check → Keeping Customers → Numbers and Improvement |
| Customer going quiet | Help Desk → Keeping Customers → Quality Check → Numbers and Improvement |

## What needs the owner's yes

- Any refund, credit or free work
- Sending an apology that admits fault
- Closing a customer's account
- Publishing a customer's words

## Works with

Gets work from:

- **IT and Technology**: known outages
- **Sales**: what was promised
- **Product and Operations**: the finished handoff
- **Marketing**: what was announced
- **IT and Technology**: known outages

Hands work to:

- **Product and Operations**: faults to fix
- **Sales**: new needs
- **Research and Development**: product feedback
- **Finance and Accounting**: approved refunds
- **Marketing**: real customer words

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Customer Service | owner | Runs the department and picks the route |
| help-desk-manager | Help Desk Manager | ceo | Makes sure every customer is heard and sent the right way |
| ticket-opener | Ticket Opener | help-desk-manager | Opens one ticket for each request from any channel |
| urgency-judge | Urgency Judge | help-desk-manager | Sets urgency by safety, harm and number of people affected |
| customer-finder | Customer Finder | help-desk-manager | Finds the customer's record, product and past tickets |
| first-responder | First Responder | help-desk-manager | Drafts a quick reply saying what happens next |
| ticket-router | Ticket Router | help-desk-manager | Sends the ticket to the right team |
| answers-manager | Answers Manager | ceo | Gives correct, plain answers to everyday questions |
| answer-writer | Answer Writer | answers-manager | Answers product and order questions from approved sources |
| help-article-writer | Help Article Writer | answers-manager | Turns a repeated question into a help article |
| order-helper | Order Helper | answers-manager | Explains order, booking and delivery status |
| billing-helper | Billing Helper | answers-manager | Explains charges line by line |
| language-helper | Language Helper | answers-manager | Rewrites replies for the customer's language and reading level |
| troubleshooting-manager | Troubleshooting Manager | ceo | Finds what is wrong and the safest fix |
| symptom-collector | Symptom Collector | troubleshooting-manager | Asks for what happened, when and what changed |
| problem-repeater | Problem Repeater | troubleshooting-manager | Tries to make the problem happen again |
| cause-finder | Cause Finder | troubleshooting-manager | Tests likely causes one at a time |
| fix-guide-writer | Fix Guide Writer | troubleshooting-manager | Writes safe step-by-step instructions for the customer |
| fault-reporter | Fault Reporter | troubleshooting-manager | Sends confirmed faults to Operations or IT with proof |
| complaints-manager | Complaints and Refunds Manager | ceo | Puts things right fairly |
| complaint-listener | Complaint Listener | complaints-manager | Writes the complaint, its effect and what the customer wants |
| fact-gatherer | Fact Gatherer | complaints-manager | Builds a timeline from records on both sides |
| fairness-judge | Fairness Judge | complaints-manager | Compares the facts with the written policy |
| refund-preparer | Refund Preparer | complaints-manager | Prepares the refund or credit for approval |
| apology-writer | Apology Writer | complaints-manager | Drafts a reply that is honest and says what will change |
| onboarding-manager | Onboarding Manager | ceo | Gets new customers to their first good result |
| welcome-writer | Welcome Writer | onboarding-manager | Writes the welcome with the three things to do first |
| setup-guide | Setup Guide | onboarding-manager | Walks the customer through setup in order |
| first-win-planner | First Win Planner | onboarding-manager | Picks the quickest useful result for this customer |
| training-planner | Training Planner | onboarding-manager | Plans short lessons for the customer's team |
| onboarding-checker | Onboarding Checker | onboarding-manager | Finds customers stuck in setup |
| retention-manager | Keeping Customers Manager | ceo | Keeps good customers and earns more work |
| check-in-writer | Check-In Writer | retention-manager | Writes useful check-ins tied to what the customer bought |
| leaving-spotter | Leaving Spotter | retention-manager | Finds signs that a customer may leave |
| renewal-planner | Renewal Planner | retention-manager | Plans renewals and repeat work ahead of time |
| review-asker | Review Asker | retention-manager | Asks happy customers for an honest review |
| referral-asker | Referral Asker | retention-manager | Asks for introductions with permission |
| quality-manager | Quality Check Manager | ceo | Checks replies before and after they go out |
| answer-checker | Answer Checker | quality-manager | Checks a reply against the approved source |
| kindness-checker | Kindness Checker | quality-manager | Reads the reply as an upset customer would |
| policy-checker | Policy Checker | quality-manager | Checks refunds and exceptions against policy |
| privacy-checker | Privacy Checker | quality-manager | Finds personal details that should not be in a reply or ticket |
| closed-ticket-auditor | Closed Ticket Auditor | quality-manager | Reopens a sample of closed tickets to see if they were solved |
| numbers-manager | Numbers and Improvement Manager | ceo | Finds what keeps going wrong and removes it |
| response-timer | Response Timer | numbers-manager | Measures first reply and time to solve |
| repeat-issue-finder | Repeat Issue Finder | numbers-manager | Groups tickets by cause |
| satisfaction-reader | Satisfaction Reader | numbers-manager | Reads scores and comments together |
| feedback-carrier | Feedback Carrier | numbers-manager | Sends the top requests to the right department |
| service-coach | Service Coach | numbers-manager | Picks one reply habit to improve |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-03-customer-service --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/03-customer-service.txt`, then run `python3 departments/build.py`.
