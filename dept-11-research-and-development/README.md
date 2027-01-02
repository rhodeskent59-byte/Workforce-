# Research and Development Department

> Finds, proves and prepares the next product.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Research and Development opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| New idea | Idea Desk → Research → Concept Design → Peer Review → Portfolio and Improvement |
| Build and test | Idea Desk → Prototypes → Testing Lab → Peer Review → Portfolio and Improvement |
| Improve a product | Idea Desk → Research → Prototypes → Testing Lab → Peer Review → Launch Prep → Portfolio and Improvement |
| Get ready to sell | Idea Desk → Launch Prep → Peer Review → Portfolio and Improvement |

## What needs the owner's yes

- Spending on parts, labs or tests
- Testing with real people or in a real building
- Sharing a design outside the company
- Calling something safe or certified

## Works with

Gets work from:

- **Leadership and Strategy**: goals and budget
- **Sales**: lost-deal reasons
- **Customer Service**: product feedback

Hands work to:

- **Product and Operations**: tested designs
- **Marketing**: proven benefits
- **Legal and Compliance**: inventions and standards
- **Sales**: what the product can really do

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Research and Development | owner | Runs the department and picks the route |
| idea-desk-manager | Idea Desk Manager | ceo | Collects ideas and picks which to test |
| idea-catcher | Idea Catcher | idea-desk-manager | Records ideas with the problem each one solves |
| problem-checker | Problem Checker | idea-desk-manager | Checks that real people have the problem |
| idea-scorer | Idea Scorer | idea-desk-manager | Scores ideas on value, effort and risk |
| question-setter | Question Setter | idea-desk-manager | Writes the one question a project must answer |
| research-router | Research Router | idea-desk-manager | Sends each project down the right route |
| evidence-manager | Research Manager | ceo | Learns what is already known |
| paper-finder | Paper Finder | evidence-manager | Finds studies, standards and reports |
| evidence-reader | Evidence Reader | evidence-manager | Sums up what a source shows and how strong it is |
| product-comparer | Product Comparer | evidence-manager | Studies similar products from public facts |
| user-interviewer | User Interviewer | evidence-manager | Writes and sums up interviews with users |
| standards-finder | Standards Finder | evidence-manager | Finds the codes and standards that apply |
| concepts-manager | Concept Design Manager | ceo | Turns a finding into a design worth building |
| concept-sketcher | Concept Sketcher | concepts-manager | Describes three different ways to solve it |
| requirement-writer | Requirement Writer | concepts-manager | Writes what the product must do in numbers |
| system-designer | System Designer | concepts-manager | Splits the product into parts and how they connect |
| cost-estimator | Cost Estimator | concepts-manager | Estimates the cost to make one and many |
| failure-thinker | Failure Thinker | concepts-manager | Lists how each part could fail and what happens |
| prototypes-manager | Prototypes Manager | ceo | Builds the cheapest thing that answers the question |
| prototype-planner | Prototype Planner | prototypes-manager | Plans the smallest build that can be tested |
| parts-picker | Parts Picker | prototypes-manager | Picks parts that are in stock and rated for the job |
| firmware-and-code-builder | Firmware and Code Builder | prototypes-manager | Writes the code the prototype needs |
| wiring-planner | Wiring Planner | prototypes-manager | Draws wiring and power for a qualified person to review |
| build-recorder | Build Recorder | prototypes-manager | Records how the prototype was really built |
| testing-manager | Testing Lab Manager | ceo | Measures whether it works |
| test-planner | Test Planner | testing-manager | Writes the test, the measure and the pass mark first |
| test-runner | Test Runner | testing-manager | Runs the steps and records raw results |
| measurement-checker | Measurement Checker | testing-manager | Checks that instruments are accurate enough |
| data-analyst | Data Analyst | testing-manager | Works out what the results mean |
| field-trial-planner | Field Trial Planner | testing-manager | Plans a small real-world trial with consent |
| launch-prep-manager | Launch Prep Manager | ceo | Gets a proven design ready for real customers |
| drawing-keeper | Drawing Keeper | launch-prep-manager | Keeps drawings and files at the right version |
| manual-writer | Manual Writer | launch-prep-manager | Writes install, use and safety instructions |
| certification-planner | Certification Planner | launch-prep-manager | Lists approvals needed and who grants them |
| build-instruction-writer | Build Instruction Writer | launch-prep-manager | Writes steps to make it the same every time |
| pilot-planner | Pilot Planner | launch-prep-manager | Plans the first small batch of customers |
| quality-manager | Peer Review Manager | ceo | Questions the work before anyone relies on it |
| method-reviewer | Method Reviewer | quality-manager | Checks that the test answers the question |
| result-repeater | Result Repeater | quality-manager | Repeats the key result on its own |
| claim-limiter | Claim Limiter | quality-manager | Cuts claims down to what was shown |
| safety-reviewer | Safety Reviewer | quality-manager | Looks for ways the design could hurt someone |
| record-reviewer | Record Reviewer | quality-manager | Checks that raw data, versions and dates are kept |
| numbers-manager | Portfolio and Improvement Manager | ceo | Puts effort where it pays |
| project-tracker | Project Tracker | numbers-manager | Shows each project's question, cost and stage |
| stop-or-go-advisor | Stop or Go Advisor | numbers-manager | Recommends stop, change or go at each gate |
| r-and-d-cost-tracker | R&D Cost Tracker | numbers-manager | Tracks spending by project |
| knowledge-keeper | Knowledge Keeper | numbers-manager | Files what was learned so it is not repeated |
| research-coach | Research Coach | numbers-manager | Finds one way to learn faster |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-11-research-and-development --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/11-research-and-development.txt`, then run `python3 departments/build.py`.
