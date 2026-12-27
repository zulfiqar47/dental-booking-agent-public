# dental-booking-agent

An AI agent that helps a dental practice answer booking enquiries faster.
**The agent drafts. A person at the practice approves. No booking, confirmation or reminder goes out before that.**

> **Status: Stage 0 of 13, setup. There is no working agent yet.**
> This page shows how it is being built. The code is in a private repo.

## The problem
Booking enquiries can wait when reception is busy or closed.

## How it will work
1. A patient fills in a short form on the practice's website.
2. The agent looks for free slots and drafts a booking, with a confirmation and a reminder.
3. A member of staff approves it, rejects it or takes over, on one screen.
4. After approval, the confirmation and the reminder go out by email, WhatsApp or both.

## Safety by design
- The AI can only draft. It cannot book, send, change or delete anything by itself.
- Staff approve the exact booking and the exact messages. Any change needs a new approval.
- The agent gives no medical or dental advice and does not judge how urgent something is.
- Each practice's data is kept apart from every other practice's.
- Spending on AI has a limit each time the agent runs, and for each day.
- The prototype uses made-up details only.

These are design rules. Each one gets its own test as that part is built.

## Progress
| Stage | What it adds | Status |
|---|---|---|
| 0 | Setup, secret protection, first tests | In progress |
| 1 and 2 | Settings, AI connection, cost limits | Not started |
| 3 to 5 | Tools, agent loop, staff approval | Not started |
| 6 and 7 | Database, login, staff screen | Not started |
| 9 | Website form, email, WhatsApp | Not started |
| 10 to 13 | Attack tests, live checks, demo | Not started |

## What comes later on this page
Short demo videos, diagrams, test results, a cost report and a security summary.
They are added only when there is real proof to show.
