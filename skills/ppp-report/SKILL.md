---
name: ppp-report
description: Write or fix work status reports in PPP (Progress, Plans, Problems) form for meeting notes, weekly updates, and leadership reports. Each workstream gets a status, progress, issues, next actions with owner and date, and asks. Use it whenever the user says things like "status update", "weekly report", "write my update", "PPP", "progress report", "업무 보고 써줘", "주간 보고 정리해줘", "PPP로 바꿔줘", "회의록 액션 정리", "위클리 보고", or pastes notes, email, or chat and asks for a report. Do not use for feedback on people, persuasive proposals, or a single urgent decision.
---

# PPP status report

A reader should get three things for each workstream in 30 seconds.

1. Where is it now
2. Who does what, by when
3. Is there anything I need to decide or help with

## Language

Write the report in the language the user is writing in, or the language of the source notes.

- Korean : read `references/korean.md` first. It holds the Korean labels, sentence endings, and Korean examples for every rule here.

## Structure

PPP is Progress, Plans, Problems. This skill adds a status line at the top and an ask line at the bottom so it works in meeting notes.

| Line | Question it answers | Required |
|---|---|---|
| Status | Which stage is it in, in one line? | Always |
| Progress | What changed since the last report? | Always |
| Issues (Problems) | What is blocking it, and what does that affect? | Only if any |
| Next actions (Plans) | Who does what, by when? | Always |
| Ask | Whose decision or support is needed? | Only if any |

## Status values

Status shows the stage of the work, not a health score. Traffic lights (green, amber, red) tend to stay green until it is too late, so this skill does not use them.

- `Not started` (gray) : planned but no work has begun
- `In progress` (blue) : someone is actively working on it
- `Done` (green) : the owner's deliverable is shipped, shared, decided, or handed over

Write the stage, then a short reason on the same line : `In progress : landing page live, measuring checkout lift`.

A blocked workstream stays `In progress`. Put the blocker in Issues, and if someone above has to unblock it, move the Ask line up right under Status.

If the output tool supports colored labels (Confluence status, Google Docs dropdown chips, Notion select), use them with the colors above. Otherwise write the label as plain text.

## Rules per line

### Progress
- Write results, not activity. Not "held a meeting" but "agreed on 15% commission in the meeting".
- Give every number a baseline : vs target, vs last week, or x out of total.
- Write only what changed since the last report.

### Issues
- Write cause → impact.
- Put the response in Next actions.
- A problem that is already solved goes in Progress.

### Next actions
- Format : task (owner, MM/DD)
- Do not write lines you cannot check off, like "continue discussing", "to review", or "follow up".
- Use a date, not "next week".

### Ask
- Write it so it can be answered yes/no or by picking an option.
- Name who decides and by when.

## Output format

```
**[Workstream]**
- **Status**: In progress : one-line reason
- **Progress**: result and number with baseline
- **Issues**: cause → impact
- **Next actions**: task (owner, MM/DD)
- **Ask**: what to decide (decider, by MM/DD)
```

- Keep each line to one or two lines.
- Use a consistent terse style : noun phrases or clipped sentences.
- Order workstreams : those with an Ask first, then In progress, Not started, Done.
- If there is no issue or ask, drop the line. Do not write "none".

## Workflow

1. Split the input (notes, email, chat) into workstreams.
2. Sort each piece into Progress, Issues, Next actions, or Ask.
3. Set the stage. If the evidence is thin, ask the user.
4. Write it in the format above.
5. Check it against the checklist below and fix it.

## When information is missing

- Never invent numbers, owners, or dates.
- Mark the gap like `[to confirm: owner]`.
- Deliver the draft first, then ask for all missing items once, at the end.

## Examples

The content and numbers below are made up.

**Bad**

> Had a meeting with hotel chain A. Discussed commission and the mood was positive. Cancellation policy to be discussed further.

Problems : no result or number, no stage, no owner or date.

**Good**

> **[Hotel chain A direct contract]**
> - **Status**: In progress : rate agreed, signing likely a week late over the cancellation clause
> - **Ask**: OK to concede free cancellation to 3 days? (team lead, by 12/23)
> - **Progress**: 15% commission agreed, 32 of 40 target hotels confirmed (80%)
> - **Issues**: disagreement on the cancellation clause delays legal review → affects January promotion timing
> - **Next actions**: send revised clause (Gildong Hong, 12/24)

**Finished work**

> **[Hotel B promotion]**
> - **Status**: Done : recruitment closed
> - **Progress**: 20 participating hotels recruited (target 20)
> - **Next actions**: open promotion page (Chulsoo Kim, 12/28)

## Checklist

- [ ] Does the Status line alone tell the reader where it stands?
- [ ] Does Progress hold results, not activity?
- [ ] Does every number have a baseline?
- [ ] Does every issue state its impact?
- [ ] Does every action have an owner and a date?
- [ ] Can the person asked decide right away?
- [ ] Is every fact traceable to the input?

## When not to use it

- Feedback on a person : SBI (Situation, Behavior, Impact)
- A proposal or plan that argues a case : the Pyramid Principle
- One urgent decision on a single issue : SBAR (Situation, Background, Assessment, Recommendation)
