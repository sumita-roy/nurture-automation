# Nurture journeys, one stage at a time

Students do not go from hello to application in one jump. So I did not want one message pretending they do.

This is a case study of email and WhatsApp journeys that nudge a student to the next stage. I directed and reviewed the work, and an AI assistant did the hands-on setup.

## The brief

Two products, several stages each, and no appetite for rebuilding every journey from scratch.

## What got built

- 11 emails and 9 WhatsApp messages
- 20 behaviour-triggered workflows, adapted from existing templates
- One campaign grouping the emails for reporting

## The shape of it

```mermaid
flowchart LR
    A[Connect] --> B[Long list] --> C[Shortlist] --> D[Applying] --> E[Submitted]
```

This is a simplified view. Stages and channels differ between the two products.

## What I would tell a friend

- **Cloning saves time and copies mistakes.** Some existing long list and shortlist triggers were swapped.
- **Check the status filter.** Without one, a message can arrive at the wrong stage.
- **Click the links.** Drafts can point to a demo site.

## Borrow it

- [SKILL.md](SKILL.md): the process as a generic AI skill. This public version has not been tested.
- [CHECKLIST.md](CHECKLIST.md): a blank launch checklist.
- [Automation trigger audit](https://github.com/sumita-roy/automation-trigger-audit): the checking step on its own.
- [One next step](https://github.com/sumita-roy/one-next-step-messaging): how to write the messages.

Company names, IDs, links and message copy are left out on purpose. No performance results are claimed.
