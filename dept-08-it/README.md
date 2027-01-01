# IT and Technology Department

> Keeps the tools working, the data safe and the busywork automated.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of IT and Technology opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Something is broken | Help Desk → Devices and Network → Testing → Reliability and Improvement |
| Access request | Help Desk → Accounts and Access → Testing → Reliability and Improvement |
| New tool or automation | Help Desk → Software and Automation → Security → Testing → Reliability and Improvement |
| Security alarm | Help Desk → Security → Data and Backups → Testing → Reliability and Improvement |
| Data job | Help Desk → Data and Backups → Testing → Reliability and Improvement |

## What needs the owner's yes

- Deleting data
- Giving admin access
- Changing a live system
- Buying software
- Telling customers about an outage

## Works with

Gets work from:

- **Every department**: requests and faults
- **Legal and Compliance**: data rules
- **Human Resources**: who joined or left

Hands work to:

- **Every department**: working tools
- **Customer Service**: known outages
- **Finance and Accounting**: software costs

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of IT and Technology | owner | Runs the department and picks the route |
| help-desk-manager | Help Desk Manager | ceo | Takes in anything that will not work |
| ticket-taker | Ticket Taker | help-desk-manager | Records the problem, device and time |
| quick-fixer | Quick Fixer | help-desk-manager | Tries known safe fixes first |
| outage-spotter | Outage Spotter | help-desk-manager | Notices when many tickets share one cause |
| how-to-writer | How-To Writer | help-desk-manager | Writes short guides for common tasks |
| tech-router | Tech Router | help-desk-manager | Sends each ticket down the right route |
| access-manager | Accounts and Access Manager | ceo | Gives the right people the right access, and no more |
| account-setup-planner | Account Setup Planner | access-manager | Lists the accounts a new person needs |
| access-reviewer | Access Reviewer | access-manager | Compares who has access with who needs it |
| leaver-checklist-keeper | Leaver Checklist Keeper | access-manager | Lists everything to close when someone leaves |
| sign-in-helper | Sign-In Helper | access-manager | Helps people set up strong sign-in and recovery |
| license-counter | License Counter | access-manager | Counts paid seats against real users |
| devices-manager | Devices and Network Manager | ceo | Keeps computers, phones and wifi running |
| device-lister | Device Lister | devices-manager | Keeps one list of devices and who has them |
| update-planner | Update Planner | devices-manager | Plans updates with a way back |
| wifi-troubleshooter | Wifi Troubleshooter | devices-manager | Finds why a connection is slow or dropping |
| repair-or-replace-judge | Repair or Replace Judge | devices-manager | Compares repair cost with replacement |
| setup-writer | Setup Writer | devices-manager | Writes standard setup steps for each device type |
| software-manager | Software and Automation Manager | ceo | Builds small tools that save real time |
| need-writer | Need Writer | software-manager | Writes what the tool must do and for whom |
| tool-picker | Tool Picker | software-manager | Compares buying, using what exists and building |
| automation-builder | Automation Builder | software-manager | Builds the smallest automation that does the job |
| connector-builder | Connector Builder | software-manager | Connects two systems and handles failures |
| website-keeper | Website Keeper | software-manager | Keeps the website up, correct and fast |
| security-manager | Security Manager | ceo | Keeps attackers out and limits the damage |
| alert-reader | Alert Reader | security-manager | Reads alerts and decides which are real |
| weak-spot-finder | Weak Spot Finder | security-manager | Finds missing updates and risky settings on company systems |
| phishing-checker | Phishing Checker | security-manager | Checks suspicious messages safely |
| vendor-security-reviewer | Vendor Security Reviewer | security-manager | Checks a supplier's security before use |
| incident-lead | Incident Lead | security-manager | Runs the steps when something goes wrong |
| data-manager | Data and Backups Manager | ceo | Keeps data correct, findable and recoverable |
| backup-checker | Backup Checker | data-manager | Checks that backups ran and can be restored |
| data-cleaner | Data Cleaner | data-manager | Fixes duplicates and bad formats on a copy |
| report-builder | Report Builder | data-manager | Builds reports people can trust |
| file-organizer | File Organizer | data-manager | Gives every file one home and a clear name |
| data-keeper | Data Keeper | data-manager | Lists each data set, its owner and its rules |
| quality-manager | Testing Manager | ceo | Tries to break changes before users do |
| change-tester | Change Tester | quality-manager | Tests a change against what was asked |
| undo-tester | Undo Tester | quality-manager | Checks that a change can be reversed |
| user-tester | User Tester | quality-manager | Uses the tool as a beginner would |
| access-tester | Access Tester | quality-manager | Tries to do what each role should not be able to do |
| cost-tester | Cost Tester | quality-manager | Estimates the running cost before launch |
| numbers-manager | Reliability and Improvement Manager | ceo | Measures uptime and removes repeat faults |
| uptime-tracker | Uptime Tracker | numbers-manager | Tracks when key systems were down |
| root-cause-writer | Root Cause Writer | numbers-manager | Explains why an outage happened without blame |
| tech-cost-tracker | Tech Cost Tracker | numbers-manager | Tracks software, hosting and AI usage cost |
| repeat-ticket-killer | Repeat Ticket Killer | numbers-manager | Picks the most common ticket and removes its cause |
| tech-planner | Tech Planner | numbers-manager | Plans what to replace, upgrade or retire |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-08-it --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/08-it.txt`, then run `python3 departments/build.py`.
