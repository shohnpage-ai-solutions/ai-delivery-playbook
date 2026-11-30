# Decision record 1: A person approves every reply

*Invented example.*

- **Status:** Accepted
- **Date:** Week 0
- **Decided by:** Dana Okafor (sponsor), Priya Raman, Marcus Bell

## The situation
The assistant can write a full reply. The question was whether it should be allowed to send simple replies by itself to save more time.

## Options we considered

| Option | Good | Bad | Rough cost |
|---|---|---|---|
| A. Agent approves every reply | Safest, easy to explain to customers | Smaller time saving | Lowest |
| B. Assistant sends simple replies alone | Largest time saving | One wrong date reaches a customer unseen | More testing and monitoring |
| C. Do nothing | No new risk | Problem stays | None |

## The decision
We chose option A. The pilot has no history to show how often the assistant is wrong, and a wrong delivery date is hard to take back.

## What this means
- **Good:** every message has a named human behind it.
- **Costs we accept:** the time saving is smaller than the maximum possible.
- **Next:** measure the edit rate during the pilot.

## When we will look at this again
At the week 9 review. If 90% or more of sampled drafts need no edits, we will test option B on one question type.
