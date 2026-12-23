# Multi-channel nurture automation

An AI-assisted build of email and WhatsApp journeys that prompt students to take their next step toward a university application. I directed and reviewed the work; an AI assistant did the hands-on setup.

## The problem

Students move through several stages, from first connecting with a university to applying. Each stage needs its own timely message, on two products, without rebuilding every journey by hand.

## What was built

- 11 emails and 9 WhatsApp messages
- 20 behaviour-triggered workflows, adapted from existing templates
- One campaign grouping the emails for reporting

## Journey design

Each message has one job: move the student to the next stage.

```mermaid
flowchart LR
    A[Connect] --> B[Long list] --> C[Shortlist] --> D[Applying] --> E[Submitted]
```

This is a simplified view. Stages and channels differ between the two products.

## Reusable process

1. Draft the copy for each stage.
2. Clone a proven journey.
3. Replace the institution's identifiers in every trigger.
4. Attach the matching message.
5. Read every trigger and template back before launch.
6. Leave activation to a human reviewer.

## What I learned

- Cloned workflows carry their source's mistakes. Checking triggers first showed that some had the long list and shortlist conditions swapped.
- A missing status filter can send a message at the wrong stage.
- Links copied from drafts can point to a demo site, so check them before launch.

## In this repository

- [SKILL.md](SKILL.md): a generic version of the process for an AI assistant. This public version has not been tested.
- [CHECKLIST.md](CHECKLIST.md): a blank launch checklist.

## Note

Company names, identifiers, links and message copy are deliberately left out. No performance results are claimed.
