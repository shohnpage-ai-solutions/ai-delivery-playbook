# RAID log: Support Reply Assistant (pilot), week 3

*Invented example.*

## Risks

| ID | What could go wrong | Likelihood | Impact | Score | Owner | What we are doing | Status |
|---|---|---|---|---|---|---|---|
| R1 | A wrong draft is sent without being noticed | 2 | 3 | 6 | Priya Raman | Agent approves every reply, 20 replies reviewed weekly | Accepted by the sponsor, week 2 |
| R2 | Personal details used where they should not be | 2 | 3 | 6 | Marcus Bell | Payment data excluded, sample checked in week 2 | Mitigated |
| R3 | Agents approve drafts without reading | 2 | 2 | 4 | Priya Raman | Spot checks, edit rate tracked | Open |
| R4 | Usage costs run above budget | 1 | 2 | 2 | Sam Whitaker | Daily limit set, weekly cost line in update | Open |

## Assumptions

| ID | Assumption | Check | Owner | Status |
|---|---|---|---|---|
| A1 | Order status data is accurate enough to quote | Compare 50 drafts to the order system | Jordan Lee | Confirmed, week 2 (47 of 50 matched) |
| A2 | Agents will use it for most eligible tickets | Usage report, week 4 | Priya Raman | Unchecked |

## Issues

| ID | What is wrong now | Impact | Owner | Fix | Status |
|---|---|---|---|---|---|
| I1 | Drafts for "change my delivery" quote an old policy | 3 of 20 replies in the week 2 test were edited | Jordan Lee | Update the policy page and retest, due week 4 | Open |

## Dependencies

| ID | What we need | From | Needed by | Status |
|---|---|---|---|---|
| D1 | Read access to order status | IT Operations | Week 2 | Done |
| D2 | Updated delivery policy page | Policy team | Week 4 | Requested |
