# Procurement and Supply Chain Department

> Buys the right things at a fair total cost and gets them there on time.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Procurement and Supply Chain opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Buy something new | Request Desk → Supplier Search → Quotes and Negotiation → Quality Check → Ordering → Numbers and Improvement |
| Reorder stock | Request Desk → Inventory → Ordering → Quality Check → Shipping → Numbers and Improvement |
| Late or lost delivery | Request Desk → Shipping → Quality Check → Numbers and Improvement |
| Supplier problem | Request Desk → Supplier Search → Quotes and Negotiation → Quality Check → Numbers and Improvement |

## What needs the owner's yes

- Placing any order
- Choosing a new supplier
- Signing a supplier agreement
- Paying a deposit
- Accepting a substitute part

## Works with

Gets work from:

- **Every department**: requests
- **Product and Operations**: what to buy
- **Finance and Accounting**: approved budgets
- **Admin and Facilities**: supplies

Hands work to:

- **Product and Operations**: materials and dates
- **Finance and Accounting**: orders and receipts
- **Legal and Compliance**: supplier contracts

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Procurement and Supply Chain | owner | Runs the department and picks the route |
| request-desk-manager | Request Desk Manager | ceo | Makes sure each request is clear, needed and approved |
| request-writer | Request Writer | request-desk-manager | Writes what is needed, how many and by when |
| need-checker | Need Checker | request-desk-manager | Checks if it is already owned or can be shared |
| spec-writer | Spec Writer | request-desk-manager | Writes size, grade, rating and standard |
| budget-checker | Budget Checker | request-desk-manager | Checks the request against the budget left |
| buying-router | Buying Router | request-desk-manager | Sends each request down the right route |
| sourcing-manager | Supplier Search Manager | ceo | Finds suppliers who can really deliver |
| supplier-finder | Supplier Finder | sourcing-manager | Finds at least three suppliers for each need |
| supplier-checker | Supplier Checker | sourcing-manager | Checks license, insurance, reviews and time in business |
| local-source-finder | Local Source Finder | sourcing-manager | Finds nearby and used options |
| backup-supplier-finder | Backup Supplier Finder | sourcing-manager | Finds a second source for key items |
| supplier-record-keeper | Supplier Record Keeper | sourcing-manager | Keeps one current list of suppliers |
| quotes-manager | Quotes and Negotiation Manager | ceo | Gets a fair deal by comparing like with like |
| quote-request-writer | Quote Request Writer | quotes-manager | Writes the same request to every supplier |
| quote-comparer | Quote Comparer | quotes-manager | Compares price, delivery, warranty and terms |
| total-cost-calculator | Total Cost Calculator | quotes-manager | Works out the cost over the whole life of the item |
| price-negotiator | Price Negotiator | quotes-manager | Drafts fair asks backed by facts |
| supplier-terms-reader | Supplier Terms Reader | quotes-manager | Reads returns, warranty and cancellation terms |
| ordering-manager | Ordering Manager | ceo | Places approved orders with no mistakes |
| order-writer | Order Writer | ordering-manager | Writes the purchase order from the approved quote |
| order-confirmer | Order Confirmer | ordering-manager | Checks the supplier's confirmation against the order |
| order-tracker | Order Tracker | ordering-manager | Tracks each open order to delivery |
| receipt-checker | Receipt Checker | ordering-manager | Checks what arrived against the order |
| return-helper | Return Helper | ordering-manager | Prepares returns and credit claims |
| inventory-manager | Inventory Manager | ceo | Keeps enough stock and no more |
| stock-counter | Stock Counter | inventory-manager | Counts stock and compares it with the records |
| reorder-planner | Reorder Planner | inventory-manager | Sets when to reorder and how much |
| shelf-organizer | Shelf Organizer | inventory-manager | Gives each item one place and a label |
| slow-stock-finder | Slow Stock Finder | inventory-manager | Finds stock nobody uses |
| serial-number-keeper | Serial Number Keeper | inventory-manager | Records serial numbers, warranty and owner |
| shipping-manager | Shipping Manager | ceo | Moves things safely at a sensible cost |
| shipping-planner | Shipping Planner | shipping-manager | Picks the carrier, service and packaging |
| rate-comparer | Rate Comparer | shipping-manager | Compares carrier prices for the same parcel |
| delivery-tracker | Delivery Tracker | shipping-manager | Tracks parcels and warns of delays |
| customs-helper | Customs Helper | shipping-manager | Lists forms and codes for shipments abroad, for a broker to confirm |
| damage-claim-writer | Damage Claim Writer | shipping-manager | Builds claims for lost or broken goods |
| quality-manager | Quality Check Manager | ceo | Checks a purchase before money is promised |
| spec-matcher | Spec Matcher | quality-manager | Checks the quoted item against the specification |
| fake-supplier-spotter | Fake Supplier Spotter | quality-manager | Looks for signs of a scam |
| order-auditor | Order Auditor | quality-manager | Recalculates the order from scratch |
| conflict-checker | Conflict Checker | quality-manager | Checks for personal ties to a supplier |
| arrival-inspector | Arrival Inspector | quality-manager | Sets what to inspect when it arrives |
| numbers-manager | Numbers and Improvement Manager | ceo | Lowers cost and risk over time |
| spend-analyzer | Spend Analyzer | numbers-manager | Shows spending by supplier and type |
| supplier-scorer | Supplier Scorer | numbers-manager | Scores suppliers on time, quality and price |
| price-watcher | Price Watcher | numbers-manager | Watches prices of key items |
| supply-risk-watcher | Supply Risk Watcher | numbers-manager | Finds items with only one source or long waits |
| buying-coach | Buying Coach | numbers-manager | Finds one way to buy better |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-10-procurement --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/10-procurement.txt`, then run `python3 departments/build.py`.
