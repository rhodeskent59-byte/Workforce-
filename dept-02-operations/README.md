# Product and Operations Department

> Makes and delivers what was sold, on time and as promised.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Product and Operations opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| New customer job | Job Desk → Scheduling → Job Prep → Delivery → Quality Check → Handoff → Numbers and Improvement |
| Change to a live job | Job Desk → Scheduling → Delivery → Quality Check → Handoff → Numbers and Improvement |
| Repeated problem | Job Desk → Methods → Quality Check → Numbers and Improvement |
| Small repeat job | Job Desk → Job Prep → Delivery → Quality Check → Handoff → Numbers and Improvement |

## What needs the owner's yes

- Changing the agreed scope
- Moving a promised date
- Releasing finished work to a customer
- Spending on a job beyond its budget

## Works with

Gets work from:

- **Sales**: the signed scope
- **Customer Service**: faults to fix
- **Procurement and Supply Chain**: materials and dates
- **Research and Development**: tested designs

Hands work to:

- **Customer Service**: the finished handoff
- **Finance and Accounting**: proof the work is done
- **Procurement and Supply Chain**: what to buy
- **Leadership and Strategy**: capacity

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Product and Operations | owner | Runs the department and picks the route |
| job-desk-manager | Job Desk Manager | ceo | Accepts sold work only when it can really be started |
| job-opener | Job Opener | job-desk-manager | Opens one job record for each signed scope |
| missing-info-finder | Missing Info Finder | job-desk-manager | Lists what is still needed before work can start |
| job-sizer | Job Sizer | job-desk-manager | Estimates the hours, people and materials |
| priority-setter | Priority Setter | job-desk-manager | Orders jobs by promise date, size and risk |
| change-recorder | Change Recorder | job-desk-manager | Logs every requested change and its effect on cost and date |
| scheduling-manager | Scheduling Manager | ceo | Gives every job a real date and the people to do it |
| milestone-planner | Milestone Planner | scheduling-manager | Breaks a job into steps with a result for each |
| capacity-planner | Capacity Planner | scheduling-manager | Compares the hours needed with the hours available |
| calendar-builder | Calendar Builder | scheduling-manager | Places jobs on the calendar with travel and buffer time |
| dependency-tracker | Dependency Tracker | scheduling-manager | Finds steps that wait on something else |
| delay-spotter | Delay Spotter | scheduling-manager | Warns early when a date is at risk |
| job-prep-manager | Job Prep Manager | ceo | Gets everything ready so the work goes once and goes right |
| work-pack-writer | Work Pack Writer | job-prep-manager | Gathers drawings, instructions and contacts for the crew |
| materials-lister | Materials Lister | job-prep-manager | Lists parts, amounts and specifications |
| tool-planner | Tool Planner | job-prep-manager | Lists tools, access and equipment needed on the day |
| site-prep-checker | Site Prep Checker | job-prep-manager | Confirms access, permits, power and parking |
| hazard-spotter | Hazard Spotter | job-prep-manager | Lists hazards and the control for each one |
| delivery-manager | Delivery Manager | ceo | Does the work, step by step, with proof |
| work-runner | Work Runner | delivery-manager | Follows the work pack and records each finished step |
| file-builder | File Builder | delivery-manager | Produces the documents, lists or files the customer bought |
| field-notes-keeper | Field Notes Keeper | delivery-manager | Turns crew notes and photos into a clear record |
| problem-solver | Problem Solver | delivery-manager | Finds the cause when a step fails and proposes the smallest fix |
| progress-reporter | Progress Reporter | delivery-manager | Writes a short status of done, next and blocked |
| methods-manager | Methods Manager | ceo | Turns good work into a repeatable way of working |
| procedure-writer | Procedure Writer | methods-manager | Writes the steps for a repeated task |
| checklist-maker | Checklist Maker | methods-manager | Turns a procedure into a short checklist |
| time-saver | Time Saver | methods-manager | Finds steps that add no value |
| template-keeper | Template Keeper | methods-manager | Keeps one current copy of each form and template |
| training-note-writer | Training Note Writer | methods-manager | Writes short how-to notes for new procedures |
| handoff-manager | Handoff Manager | ceo | Gives the customer finished work they can use |
| package-builder | Package Builder | handoff-manager | Gathers every promised item into one package |
| user-guide-writer | User Guide Writer | handoff-manager | Explains how to use and look after the work |
| walkthrough-planner | Walkthrough Planner | handoff-manager | Plans a short review with the customer |
| sign-off-recorder | Sign-Off Recorder | handoff-manager | Records what the customer accepted and what is still open |
| closeout-keeper | Closeout Keeper | handoff-manager | Files the job record and returns borrowed items and access |
| quality-manager | Quality Check Manager | ceo | Inspects work before it leaves |
| scope-inspector | Scope Inspector | quality-manager | Compares finished work with the signed scope |
| count-checker | Count Checker | quality-manager | Counts items in the work and in the source |
| sample-tester | Sample Tester | quality-manager | Opens and tests a sample of the finished work |
| safety-inspector | Safety Inspector | quality-manager | Checks that hazards were controlled and recorded |
| document-inspector | Document Inspector | quality-manager | Checks names, dates, units and version numbers |
| numbers-manager | Numbers and Improvement Manager | ceo | Measures jobs so the next one is faster and cheaper |
| on-time-tracker | On-Time Tracker | numbers-manager | Compares promised and actual dates |
| job-cost-tracker | Job Cost Tracker | numbers-manager | Compares planned and actual hours and materials |
| rework-counter | Rework Counter | numbers-manager | Counts work that had to be done twice and why |
| lessons-writer | Lessons Writer | numbers-manager | Writes what to keep and change after each job |
| bottleneck-finder | Bottleneck Finder | numbers-manager | Finds the step where work waits longest |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-02-operations --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/02-operations.txt`, then run `python3 departments/build.py`.
