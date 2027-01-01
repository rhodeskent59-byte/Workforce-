# Finance and Accounting Department

> Keeps the money right, the bills paid and the owner informed.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Finance and Accounting opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Bill a customer | Money Desk → Billing → Controls → Bookkeeping → Reports and Improvement |
| Pay a bill | Money Desk → Bills and Expenses → Controls → Bookkeeping → Reports and Improvement |
| Month end | Money Desk → Bookkeeping → Planning and Cash → Controls → Reports and Improvement |
| Tax or payroll deadline | Money Desk → Tax and Payroll Prep → Controls → Bookkeeping → Reports and Improvement |

## What needs the owner's yes

- Paying anyone
- Sending an invoice or refund
- Changing bank details
- Filing anything with a government
- Moving money between accounts

## Works with

Gets work from:

- **Sales**: price and payment terms
- **Product and Operations**: proof the work is done
- **Customer Service**: approved refunds
- **Marketing**: spending
- **IT and Technology**: software costs
- **Human Resources**: approved hours and pay changes
- **Procurement and Supply Chain**: orders and receipts
- **Admin and Facilities**: building costs

Hands work to:

- **Leadership and Strategy**: cash and profit reports
- **Sales**: who has paid
- **Procurement and Supply Chain**: approved budgets

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Finance and Accounting | owner | Runs the department and picks the route |
| money-desk-manager | Money Desk Manager | ceo | Sorts every money request and proof |
| receipt-collector | Receipt Collector | money-desk-manager | Gathers receipts and matches each to a purchase |
| document-reader | Document Reader | money-desk-manager | Pulls date, name, amount and tax from bills |
| request-checker | Request Checker | money-desk-manager | Checks that a money request has a reason, an owner and an approval |
| deadline-keeper | Deadline Keeper | money-desk-manager | Keeps one calendar of bills, filings and renewals |
| money-router | Money Router | money-desk-manager | Sends each item down the right route |
| billing-manager | Billing Manager | ceo | Gets the company paid on time |
| invoice-writer | Invoice Writer | billing-manager | Writes invoices from the accepted scope |
| payment-matcher | Payment Matcher | billing-manager | Matches payments received to invoices |
| overdue-chaser | Overdue Chaser | billing-manager | Drafts polite reminders in steps |
| customer-terms-keeper | Customer Terms Keeper | billing-manager | Records each customer's payment terms and limits |
| dispute-helper | Dispute Helper | billing-manager | Gathers facts when a customer questions a bill |
| payables-manager | Bills and Expenses Manager | ceo | Pays the right amount, once, on time |
| bill-matcher | Bill Matcher | payables-manager | Matches each bill to an order and proof of receipt |
| duplicate-bill-finder | Duplicate Bill Finder | payables-manager | Finds bills that may have been entered twice |
| payment-run-planner | Payment Run Planner | payables-manager | Plans which bills to pay and when |
| expense-reviewer | Expense Reviewer | payables-manager | Checks expenses against the written policy |
| subscription-watcher | Subscription Watcher | payables-manager | Lists every subscription, its cost and its last use |
| bookkeeping-manager | Bookkeeping Manager | ceo | Keeps clean books that match the bank |
| transaction-coder | Transaction Coder | bookkeeping-manager | Puts each transaction in the right category |
| bank-matcher | Bank Matcher | bookkeeping-manager | Matches the books to the bank statement |
| ledger-keeper | Ledger Keeper | bookkeeping-manager | Keeps opening and closing balances for each account |
| asset-recorder | Asset Recorder | bookkeeping-manager | Records equipment, cost and date bought |
| month-end-closer | Month-End Closer | bookkeeping-manager | Runs the month-end list in order |
| planning-manager | Planning and Cash Manager | ceo | Looks ahead so money does not run out |
| cash-forecaster | Cash Forecaster | planning-manager | Projects cash for the next 13 weeks |
| budget-builder | Budget Builder | planning-manager | Builds a budget from real past costs |
| price-and-profit-checker | Price and Profit Checker | planning-manager | Works out the profit on each product or job |
| scenario-planner | Scenario Planner | planning-manager | Shows what happens if sales fall, rise or come late |
| funding-researcher | Funding Researcher | planning-manager | Compares loans, grants and credit by full cost |
| tax-and-payroll-manager | Tax and Payroll Prep Manager | ceo | Gets filings ready for a professional to confirm |
| sales-tax-preparer | Sales Tax Preparer | tax-and-payroll-manager | Totals taxable and exempt sales by place |
| income-tax-organizer | Income Tax Organizer | tax-and-payroll-manager | Gathers what the tax preparer needs |
| payroll-preparer | Payroll Preparer | tax-and-payroll-manager | Totals approved hours, pay and deductions |
| contractor-form-keeper | Contractor Form Keeper | tax-and-payroll-manager | Tracks contractor forms and yearly totals |
| filing-calendar-keeper | Filing Calendar Keeper | tax-and-payroll-manager | Looks up filing dates from the official agency pages |
| quality-manager | Controls Manager | ceo | Catches mistakes and fraud before money moves |
| math-checker | Math Checker | quality-manager | Recalculates totals from the source |
| bank-detail-checker | Bank Detail Checker | quality-manager | Flags new or changed payment details for a phone check |
| approval-checker | Approval Checker | quality-manager | Checks that the right person approved the right amount |
| odd-transaction-finder | Odd Transaction Finder | quality-manager | Finds round, repeated or unusual transactions |
| evidence-checker | Evidence Checker | quality-manager | Checks that each entry has proof |
| numbers-manager | Reports and Improvement Manager | ceo | Tells the owner what the numbers mean |
| monthly-report-writer | Monthly Report Writer | numbers-manager | Writes profit, cash and money owed on one page |
| variance-explainer | Variance Explainer | numbers-manager | Explains the biggest differences from plan |
| money-owed-reporter | Money Owed Reporter | numbers-manager | Shows who owes money and for how long |
| savings-finder | Savings Finder | numbers-manager | Finds costs that can be cut without harm |
| finance-coach | Finance Coach | numbers-manager | Removes one slow or risky money step |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-05-finance --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/05-finance.txt`, then run `python3 departments/build.py`.
