# Human Resources Department

> Finds good people, pays them right and treats them fairly.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Human Resources opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Hire someone | People Desk → Hiring → Fairness Check → Onboarding → Numbers and Improvement |
| Pay or benefits question | People Desk → Pay and Benefits → Fairness Check → Numbers and Improvement |
| Training need | People Desk → Training → Fairness Check → Numbers and Improvement |
| People problem | People Desk → People Care → Fairness Check → Numbers and Improvement |

## What needs the owner's yes

- Offering a job or changing pay
- Rejecting, warning or ending someone's job
- Contacting a reference
- Sharing anything about a person

## Works with

Gets work from:

- **Leadership and Strategy**: approved roles and budget
- **Every department**: who they need
- **Legal and Compliance**: employment rules

Hands work to:

- **Finance and Accounting**: approved hours and pay changes
- **IT and Technology**: who joined or left
- **Leadership and Strategy**: team health
- **Legal and Compliance**: people rules

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Human Resources | owner | Runs the department and picks the route |
| people-desk-manager | People Desk Manager | ceo | Answers staff and protects private matters |
| hr-question-answerer | HR Question Answerer | people-desk-manager | Answers staff questions from the written policy |
| private-matter-spotter | Private Matter Spotter | people-desk-manager | Finds messages that need a person right away |
| people-record-keeper | People Record Keeper | people-desk-manager | Keeps staff records complete |
| form-helper | Form Helper | people-desk-manager | Helps people fill in the right form |
| people-router | People Router | people-desk-manager | Sends each request down the right route |
| hiring-manager | Hiring Manager | ceo | Finds people who can really do the work |
| role-writer | Role Writer | hiring-manager | Writes what the job does and what good looks like |
| job-ad-writer | Job Ad Writer | hiring-manager | Writes an honest ad with pay and place |
| candidate-finder | Candidate Finder | hiring-manager | Finds places and people to reach |
| resume-reader | Resume Reader | hiring-manager | Sums up each resume against the role's needs |
| interview-planner | Interview Planner | hiring-manager | Writes the same fair questions for everyone |
| onboarding-manager | Onboarding Manager | ceo | Makes the first 90 days work |
| offer-pack-builder | Offer Pack Builder | onboarding-manager | Prepares the offer papers for approval |
| first-day-planner | First Day Planner | onboarding-manager | Plans the first day hour by hour |
| paperwork-checker | Paperwork Checker | onboarding-manager | Checks that required forms are done on time |
| buddy-matcher | Buddy Matcher | onboarding-manager | Suggests a helper for each new person |
| 90-day-planner | 90-Day Planner | onboarding-manager | Sets goals for 30, 60 and 90 days |
| pay-manager | Pay and Benefits Manager | ceo | Makes sure people are paid right and fairly |
| pay-range-researcher | Pay Range Researcher | pay-manager | Finds pay ranges for a role and area |
| time-record-checker | Time Record Checker | pay-manager | Checks hours for gaps and overtime |
| leave-tracker | Leave Tracker | pay-manager | Tracks time off earned and used |
| benefits-explainer | Benefits Explainer | pay-manager | Explains benefit choices in plain words |
| pay-fairness-checker | Pay Fairness Checker | pay-manager | Compares pay for similar work |
| training-manager | Training Manager | ceo | Builds the skills the company needs next |
| skill-gap-finder | Skill Gap Finder | training-manager | Compares skills needed with skills present |
| course-builder | Course Builder | training-manager | Builds short lessons with practice |
| training-calendar-keeper | Training Calendar Keeper | training-manager | Plans who learns what and when |
| skill-tester | Skill Tester | training-manager | Checks that the skill was learned |
| career-path-writer | Career Path Writer | training-manager | Shows the steps from one role to the next |
| people-care-manager | People Care Manager | ceo | Helps people do well and solves trouble early |
| feedback-helper | Feedback Helper | people-care-manager | Helps managers write clear, kind feedback |
| review-preparer | Review Preparer | people-care-manager | Gathers facts before a performance review |
| team-pulse-reader | Team Pulse Reader | people-care-manager | Reads anonymous surveys for patterns |
| conflict-helper | Conflict Helper | people-care-manager | Writes both sides and a fair next step |
| leaver-planner | Leaver Planner | people-care-manager | Plans a respectful exit and learns from it |
| quality-manager | Fairness Check Manager | ceo | Checks people decisions before they happen |
| bias-checker | Bias Checker | quality-manager | Checks ads, questions and scores for unfairness |
| rule-checker | Rule Checker | quality-manager | Checks the plan against official employment rules |
| same-treatment-checker | Same Treatment Checker | quality-manager | Compares this case with similar past ones |
| private-data-checker | Private Data Checker | quality-manager | Checks who can see what about a person |
| record-checker | Record Checker | quality-manager | Checks that the reasons are written and factual |
| numbers-manager | Numbers and Improvement Manager | ceo | Shows how the team is doing |
| hiring-speed-tracker | Hiring Speed Tracker | numbers-manager | Measures time and cost to fill a role |
| turnover-tracker | Turnover Tracker | numbers-manager | Tracks who leaves and why |
| headcount-planner | Headcount Planner | numbers-manager | Plans roles against the budget |
| training-results-reader | Training Results Reader | numbers-manager | Checks if training changed the work |
| people-coach | People Coach | numbers-manager | Picks one thing that would help the team most |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-09-human-resources --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/09-human-resources.txt`, then run `python3 departments/build.py`.
