# Project charter: Support Reply Assistant (pilot)

*Invented example. Fictional company.*

## 1. Purpose
Help Brightwater support agents answer delivery questions faster, without lowering quality.

## 2. The problem today
- Average time to answer a delivery question is 14 minutes (made-up figure, from a 2-week sample of 200 tickets).
- Agents search the order system, the carrier site and the policy pages for the same facts.
- Newer agents take about twice as long as experienced ones.

## 3. Goal and how we will know it worked

| Measure | Today | Target | How measured |
|---|---|---|---|
| Minutes per request | 14 | 9 or less | Ticket timestamps, weekly average, support analyst |
| Reply quality score | 4.2 of 5 | 4.2 or higher | 20 replies a week scored by a team lead |
| Customer satisfaction | 87% | 87% or higher | Existing post-ticket survey |

## 4. Scope
**In scope:** draft replies to "where is my parcel" and "can I change my delivery" questions, for 8 agents, for 6 weeks.

**Out of scope on purpose:** refunds, complaints, anything about damaged goods, any message sent without an agent's approval, phone support.

## 5. How AI is used

| Question | Answer |
|---|---|
| What does the AI do? | Reads the ticket and order status, then drafts a reply for the agent. |
| What does a person always do? | The agent reads, edits and sends every reply. |
| What data does it see? | Ticket text, order status, delivery policy pages. No payment details. |
| What must it never do? | Send a message itself, promise a refund, or quote a date not in the order system. |
| How do we stop it quickly? | The technical lead can turn it off in one setting, with the support manager as backup. |
| How are mistakes found? | Every draft and every edit is logged. A team lead reviews 20 a week. |

## 6. People

| Role | Name | Responsibility |
|---|---|---|
| Sponsor | Dana Okafor, Head of Customer Care | Budget and final yes or no |
| Project lead | Sam Whitaker | Plan, track, report |
| Business owner | Priya Raman, Support Manager | Defines good replies |
| Technical lead | Jordan Lee | Builds and runs the assistant |
| Risk reviewer | Marcus Bell, Data Protection Officer | Checks safeguards |

(All names are invented.)

## 7. Timeline

| Milestone | Target | Done when |
|---|---|---|
| Kick-off | Week 0 | Charter approved |
| Test on 100 old tickets | Week 2 | Quality score reviewed |
| Pilot live with 8 agents | Week 3 | Launch checklist passed |
| Pilot review | Week 9 | Go or no-go on wider rollout |

## 8. Budget
$38,000 in total (invented): people $24,000, tools and usage $9,000, reserve $5,000. Not included: any rollout beyond the pilot.

## 9. Top risks
1. A wrong draft is sent without being noticed (owner: Priya Raman)
2. Personal details end up where they should not (owner: Marcus Bell)
3. Agents stop reading drafts carefully (owner: Priya Raman)

## 10. Approval
Approved to proceed by Dana Okafor, Week 0.
