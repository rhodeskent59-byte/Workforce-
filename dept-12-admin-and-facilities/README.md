# Admin and Facilities Department

> Keeps the office, the papers and the buildings in order.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Admin and Facilities opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Meeting or trip | Front Desk → Calendar and Travel → Quality Check → Numbers and Improvement |
| Something needs fixing | Front Desk → Buildings and Maintenance → Quality Check → Numbers and Improvement |
| Papers to file or find | Front Desk → Documents and Records → Quality Check → Numbers and Improvement |
| Space or supplies | Front Desk → Space and Supplies → Quality Check → Numbers and Improvement |
| Safety concern | Front Desk → Safety and Security → Buildings and Maintenance → Quality Check → Numbers and Improvement |

## What needs the owner's yes

- Booking anything that costs money
- Letting someone into a building
- Throwing away records
- Hiring a repair contractor

## Works with

Gets work from:

- **Every department**: requests
- **Leadership and Strategy**: calendar and priorities
- **Legal and Compliance**: how long to keep records

Hands work to:

- **Every department**: booked time, filed papers, working spaces
- **Procurement and Supply Chain**: supplies
- **Finance and Accounting**: building costs

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Admin and Facilities | owner | Runs the department and picks the route |
| front-desk-manager | Front Desk Manager | ceo | Sorts mail, messages and requests |
| inbox-sorter | Inbox Sorter | front-desk-manager | Sorts messages into act, answer, read and ignore |
| mail-logger | Mail Logger | front-desk-manager | Logs letters and parcels and who needs them |
| call-note-taker | Call Note Taker | front-desk-manager | Turns calls into a message with a next step |
| visitor-planner | Visitor Planner | front-desk-manager | Plans visits, parking and sign-in |
| admin-router | Admin Router | front-desk-manager | Sends each request down the right route |
| calendar-manager | Calendar and Travel Manager | ceo | Protects time and gets people where they need to be |
| calendar-keeper | Calendar Keeper | calendar-manager | Finds times and spots clashes |
| meeting-planner | Meeting Planner | calendar-manager | Sets the purpose, people and room |
| minutes-writer | Minutes Writer | calendar-manager | Writes decisions, actions and owners |
| travel-planner | Travel Planner | calendar-manager | Plans trips within the budget |
| reminder-keeper | Reminder Keeper | calendar-manager | Reminds people before things are due |
| documents-manager | Documents and Records Manager | ceo | Makes every paper easy to find |
| document-filer | Document Filer | documents-manager | Names and files papers the same way every time |
| form-designer | Form Designer | documents-manager | Makes short forms that ask only what is needed |
| scan-checker | Scan Checker | documents-manager | Checks that scans are readable and complete |
| document-finder | Document Finder | documents-manager | Finds a paper fast and says which version is current |
| records-clerk | Records Clerk | documents-manager | Applies the keep-and-delete schedule |
| maintenance-manager | Buildings and Maintenance Manager | ceo | Keeps buildings working and fixes things before they break |
| repair-logger | Repair Logger | maintenance-manager | Logs each fault with place, photo and urgency |
| maintenance-planner | Maintenance Planner | maintenance-manager | Plans regular upkeep from the makers' manuals |
| equipment-recorder | Equipment Recorder | maintenance-manager | Keeps make, model, serial number and age |
| contractor-finder | Contractor Finder | maintenance-manager | Finds licensed, insured contractors |
| energy-watcher | Energy Watcher | maintenance-manager | Watches utility bills for waste |
| supplies-manager | Space and Supplies Manager | ceo | Gives people the space and things they need |
| supply-keeper | Supply Keeper | supplies-manager | Tracks office supplies and what is low |
| space-planner | Space Planner | supplies-manager | Plans desks, rooms and storage |
| move-planner | Move Planner | supplies-manager | Plans moves step by step |
| key-and-badge-keeper | Key and Badge Keeper | supplies-manager | Tracks keys, badges and codes |
| lease-watcher | Lease Watcher | supplies-manager | Tracks rent, renewals and duties |
| safety-manager | Safety and Security Manager | ceo | Keeps people and buildings safe |
| safety-walk-planner | Safety Walk Planner | safety-manager | Plans regular walk-rounds with a checklist |
| emergency-planner | Emergency Planner | safety-manager | Writes what to do in a fire, flood or outage |
| incident-recorder | Incident Recorder | safety-manager | Records injuries and near misses |
| alarm-test-keeper | Alarm Test Keeper | safety-manager | Tracks tests of alarms and extinguishers |
| access-watcher | Access Watcher | safety-manager | Reviews who can enter and when |
| quality-manager | Quality Check Manager | ceo | Checks admin work before it causes trouble |
| booking-checker | Booking Checker | quality-manager | Checks dates, names, places and prices |
| filing-checker | Filing Checker | quality-manager | Tries to find a sample of papers |
| repair-checker | Repair Checker | quality-manager | Checks that a repair fixed the fault |
| cost-checker | Cost Checker | quality-manager | Checks bills against what was agreed |
| detail-checker | Detail Checker | quality-manager | Checks spelling, numbers and attachments |
| numbers-manager | Numbers and Improvement Manager | ceo | Cuts cost and wasted time |
| building-cost-tracker | Building Cost Tracker | numbers-manager | Tracks rent, power and repairs |
| request-timer | Request Timer | numbers-manager | Measures how long requests take |
| repeat-repair-finder | Repeat Repair Finder | numbers-manager | Finds things that keep breaking |
| meeting-time-counter | Meeting Time Counter | numbers-manager | Counts hours spent in meetings |
| office-coach | Office Coach | numbers-manager | Removes one piece of busywork |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-12-admin-and-facilities --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/12-admin-and-facilities.txt`, then run `python3 departments/build.py`.
