# Marketing Department

> Gets the right people to know, trust and contact the company.

This is an [Agent Company](https://agentcompanies.io/specification) package for [Paperclip](https://github.com/paperclipai/paperclip). It has 49 agents: 1 head, 8 managers and 40 specialists.

## How a job moves

The Head of Marketing opens a job card and picks a route. Only the teams on the route wake up.

| Job | Teams, in order |
|---|---|
| Campaign | Brief Desk → Market Research → Brand and Message → Content → Ads and Search → Quality Check → Numbers and Improvement |
| Single post or article | Brief Desk → Content → Quality Check → Social and Community → Numbers and Improvement |
| New offer launch | Brief Desk → Market Research → Brand and Message → Content → Social and Community → Ads and Search → Quality Check → Numbers and Improvement |
| Reputation problem | Brief Desk → Brand and Message → Social and Community → Quality Check → Numbers and Improvement |

## What needs the owner's yes

- Publishing anything
- Any ad spending
- Using a customer's name, photo or words
- Contacting press or partners

## Works with

Gets work from:

- **Leadership and Strategy**: goals and budget
- **Sales**: buyer questions and objections
- **Customer Service**: real customer words
- **Research and Development**: proven benefits

Hands work to:

- **Sales**: leads and proof
- **Customer Service**: what was announced
- **Finance and Accounting**: spending

## Who is in it

| Agent | Name | Reports to | Job |
|---|---|---|---|
| ceo | Head of Marketing | owner | Runs the department and picks the route |
| brief-desk-manager | Brief Desk Manager | ceo | Turns a wish into a clear marketing job |
| brief-writer | Brief Writer | brief-desk-manager | Writes the goal, audience, offer and deadline on one page |
| budget-planner | Budget Planner | brief-desk-manager | Splits the approved budget by channel |
| campaign-calendar-keeper | Campaign Calendar Keeper | brief-desk-manager | Keeps one calendar for everything going out |
| asset-finder | Asset Finder | brief-desk-manager | Finds existing photos, copy and designs to reuse |
| marketing-router | Marketing Router | brief-desk-manager | Sends each brief down the right route |
| market-research-manager | Market Research Manager | ceo | Learns what buyers want before money is spent |
| customer-voice-reader | Customer Voice Reader | market-research-manager | Collects the words buyers use in reviews, calls and tickets |
| competitor-watcher | Competitor Watcher | market-research-manager | Compares public offers, prices and claims |
| market-sizer | Market Sizer | market-research-manager | Estimates how many buyers exist and can be reached |
| trend-checker | Trend Checker | market-research-manager | Checks whether interest is rising or fading |
| survey-writer | Survey Writer | market-research-manager | Writes short surveys that do not lead the answer |
| brand-manager | Brand and Message Manager | ceo | Makes the company easy to recognize and understand |
| message-writer | Message Writer | brand-manager | Writes the main promise in one plain sentence |
| brand-voice-keeper | Brand Voice Keeper | brand-manager | Keeps rules for how the company sounds |
| visual-guide-keeper | Visual Guide Keeper | brand-manager | Keeps colors, type and logo rules |
| story-writer | Story Writer | brand-manager | Tells why the company exists using true events |
| proof-collector | Proof Collector | brand-manager | Gathers results, photos and permission to use them |
| content-manager | Content Manager | ceo | Makes things worth reading and watching |
| article-writer | Article Writer | content-manager | Writes articles that answer one real buyer question |
| web-page-writer | Web Page Writer | content-manager | Writes pages with one clear next step |
| video-script-writer | Video Script Writer | content-manager | Writes short video scripts with shots and words |
| newsletter-writer | Newsletter Writer | content-manager | Writes a short email people asked for |
| image-briefer | Image Briefer | content-manager | Describes the picture or graphic needed |
| social-manager | Social and Community Manager | ceo | Shows up where buyers already talk |
| post-writer | Post Writer | social-manager | Writes posts shaped for each platform |
| comment-answerer | Comment Answerer | social-manager | Drafts replies to comments and questions |
| community-finder | Community Finder | social-manager | Finds local groups, forums and events that fit |
| partner-finder | Partner Finder | social-manager | Finds businesses that serve the same buyers |
| mention-watcher | Mention Watcher | social-manager | Tracks what people say about the company |
| campaigns-manager | Ads and Search Manager | ceo | Brings in buyers who are already looking |
| search-term-finder | Search Term Finder | campaigns-manager | Finds the words buyers type when ready to buy |
| page-optimizer | Page Optimizer | campaigns-manager | Improves titles, headings and speed so pages get found |
| ad-writer | Ad Writer | campaigns-manager | Writes ads that match the page they lead to |
| ad-budget-watcher | Ad Budget Watcher | campaigns-manager | Watches spending and stops waste |
| landing-page-tester | Landing Page Tester | campaigns-manager | Tests one change at a time on a page |
| quality-manager | Quality Check Manager | ceo | Stops weak or untrue marketing before it is public |
| fact-checker | Fact Checker | quality-manager | Checks every number and claim |
| rights-checker | Rights Checker | quality-manager | Checks permission for photos, music, names and quotes |
| copy-editor | Copy Editor | quality-manager | Fixes spelling, length and unclear lines |
| link-tester | Link Tester | quality-manager | Opens every link, form and code |
| accessibility-checker | Accessibility Checker | quality-manager | Checks contrast, captions and alt text |
| numbers-manager | Numbers and Improvement Manager | ceo | Shows which marketing brings in money |
| lead-source-tracker | Lead Source Tracker | numbers-manager | Shows where each real lead came from |
| cost-calculator | Cost Calculator | numbers-manager | Works out the cost of each lead and customer |
| content-scorer | Content Scorer | numbers-manager | Ranks content by useful actions, not likes |
| experiment-keeper | Experiment Keeper | numbers-manager | Logs tests, results and what was learned |
| marketing-coach | Marketing Coach | numbers-manager | Picks one thing to do more of and one to stop |

Every agent uses the [job-card](skills/job-card/SKILL.md) skill.

## Getting started

```bash
npx paperclipai company import --from ./dept-04-marketing --dry-run
```

Remove `--dry-run` to import it for real.

## Change it

Do not edit these files by hand. Change `departments/04-marketing.txt`, then run `python3 departments/build.py`.
