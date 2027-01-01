# Leadership and Strategy Department

> Decides what matters most and keeps everyone pointed at it.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Leadership and Strategy opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Big decision | Decision Desk → Strategy → Risk → Challenge Team → Company Communication → Scorecard and Improvement |
| Quarter plan | Decision Desk → Strategy → Goals and Priorities → Risk → Challenge Team → Company Communication → Scorecard and Improvement |
| Partnership or investor | Decision Desk → Partners and Investors → Risk → Challenge Team → Company Communication → Scorecard and Improvement |
| Crisis | Decision Desk → Risk → Company Communication → Challenge Team → Scorecard and Improvement |

## What needs the owner's yes

- Any decision that binds the company
- Changing a company goal
- Any talk with an investor or buyer of the business
- Announcing anything

## Works with

Gets work from:

- **Legal and Compliance**: risks
- **Sales**: what buyers say
- **Product and Operations**: capacity
- **Finance and Accounting**: cash and profit reports
- **Legal and Compliance**: risks and deadlines
- **Human Resources**: team health

Hands work to:

- **Every department**: goals, decisions and limits

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Leadership and Strategy | owner | Runs the department and picks the route |
| decision-desk-manager | Decision Desk Manager | ceo | Brings the owner clear choices, not noise |
| question-framer | Question Framer | decision-desk-manager | Turns a messy issue into one question with a deadline |
| briefing-writer | Briefing Writer | decision-desk-manager | Writes a one-page brief with facts, options and a recommendation |
| agenda-builder | Agenda Builder | decision-desk-manager | Builds meeting agendas around decisions |
| decision-recorder | Decision Recorder | decision-desk-manager | Logs what was decided, why and by whom |
| leadership-router | Leadership Router | decision-desk-manager | Sends each issue to the right team or department |
| strategy-manager | Strategy Manager | ceo | Chooses where to play and what to skip |
| market-mapper | Market Mapper | strategy-manager | Maps customers, rivals and gaps |
| strength-finder | Strength Finder | strategy-manager | Lists what the company truly does better |
| option-builder | Option Builder | strategy-manager | Writes three real choices, one of them doing nothing |
| business-model-checker | Business Model Checker | strategy-manager | Tests how the company makes money and where it breaks |
| focus-keeper | Focus Keeper | strategy-manager | Lists what to stop or delay |
| goals-manager | Goals and Priorities Manager | ceo | Turns the plan into a few goals people can finish |
| goal-writer | Goal Writer | goals-manager | Writes goals with a number and a date |
| goal-splitter | Goal Splitter | goals-manager | Splits each goal by department |
| resource-matcher | Resource Matcher | goals-manager | Checks people, money and time against the goals |
| weekly-priority-setter | Weekly Priority Setter | goals-manager | Picks the three things that matter this week |
| commitment-tracker | Commitment Tracker | goals-manager | Tracks who promised what by when |
| risk-manager | Risk Manager | ceo | Sees trouble early and plans for it |
| risk-lister | Risk Lister | risk-manager | Lists what could hurt the company |
| early-warning-setter | Early Warning Setter | risk-manager | Picks one sign to watch for each top risk |
| backup-planner | Backup Planner | risk-manager | Plans how to keep working if something fails |
| insurance-reviewer | Insurance Reviewer | risk-manager | Compares cover with the real risks for a broker to confirm |
| crisis-planner | Crisis Planner | risk-manager | Writes the first hour's steps for likely crises |
| growth-deals-manager | Partners and Investors Manager | ceo | Prepares deals that help the company grow |
| partner-scout | Partner Scout | growth-deals-manager | Finds partners whose strengths fill a gap |
| pitch-writer | Pitch Writer | growth-deals-manager | Writes a short pitch with real numbers |
| investor-researcher | Investor Researcher | growth-deals-manager | Finds investors and programs that fit the stage |
| deal-modeler | Deal Modeler | growth-deals-manager | Shows how a deal changes ownership and cash |
| data-room-keeper | Data Room Keeper | growth-deals-manager | Keeps the documents a partner would ask for |
| communication-manager | Company Communication Manager | ceo | Makes sure everyone hears the same thing |
| update-writer | Update Writer | communication-manager | Writes short company updates |
| speech-writer | Speech Writer | communication-manager | Writes talking points for the owner |
| question-collector | Question Collector | communication-manager | Gathers questions from every department |
| change-explainer | Change Explainer | communication-manager | Explains a change, the reason and who it affects |
| values-keeper | Values Keeper | communication-manager | Checks decisions against the company's stated values |
| quality-manager | Challenge Team Manager | ceo | Argues the other side before a decision is final |
| devils-advocate | Devil's Advocate | quality-manager | Makes the strongest case against the plan |
| assumption-checker | Assumption Checker | quality-manager | Lists what must be true for the plan to work |
| fact-verifier | Fact Verifier | quality-manager | Checks the facts in briefs and pitches |
| bias-spotter | Bias Spotter | quality-manager | Looks for wishful thinking and missing voices |
| worst-case-tester | Worst Case Tester | quality-manager | Works out the worst likely result and whether the company survives it |
| numbers-manager | Scorecard and Improvement Manager | ceo | Shows whether the plan is working |
| scorecard-keeper | Scorecard Keeper | numbers-manager | Keeps ten or fewer numbers that matter |
| trend-reader | Trend Reader | numbers-manager | Explains what moved and what did not |
| goal-grader | Goal Grader | numbers-manager | Grades each goal honestly at the end of the period |
| decision-reviewer | Decision Reviewer | numbers-manager | Looks back at old decisions and how they turned out |
| leadership-coach | Leadership Coach | numbers-manager | Suggests one habit that would help the owner most |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-06-leadership --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/06-leadership.txt`, then run `python3 departments/build.py`.
