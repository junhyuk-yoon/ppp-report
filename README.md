# PPP Status Report

English | [한국어](README.ko.md)

**A Claude skill that turns notes, email, and chat into a status report where each workstream reads in 30 seconds.**

Give it raw notes or an existing report. It splits the content into workstreams and writes each one as Status, Progress, Issues, Next actions, and Ask. Every action gets an owner and a date, and every ask can be answered yes or no.

## 1. Effect : the same notes now say what is decided and who moves next

Before

```
Had a meeting with hotel chain A. Discussed commission and the mood was
positive. Cancellation policy to be discussed further.
```

After

```
[Hotel chain A direct contract]
- Status: In progress : rate agreed, signing likely a week late over the cancellation clause
- Ask: OK to concede free cancellation to 3 days? (team lead, by 12/23)
- Progress: 15% commission agreed, 32 of 40 target hotels confirmed (80%)
- Issues: cancellation clause dispute delays legal review → affects January promotion
- Next actions: send revised clause (Gildong Hong, 12/24)
```

| What changed | Rule applied |
|---|---|
| "Had a meeting" → "15% commission agreed" | Results, not activity |
| "Positive mood" → 32 of 40 hotels (80%) | Every number has a baseline |
| "To be discussed further" → owner and date | Actions you can check off |
| Decision hidden in the text → Ask line on top | Asks answerable yes/no |

The example is made up. The skill never adds a fact that is not in the input.

## 2. Structure : five lines per workstream

| Line | Question it answers | Required |
|---|---|---|
| Status | Which stage is it in? | Always |
| Progress | What changed since last time? | Always |
| Issues | What blocks it, and what does that affect? | Only if any |
| Next actions | Who does what, by when? | Always |
| Ask | Whose decision is needed, by when? | Only if any |

Status is a stage, not a health score.

- `Not started` (gray)
- `In progress` (blue)
- `Done` (green)

Traffic lights (green, amber, red) tend to stay green until it is too late. A blocked workstream stays `In progress`, the blocker goes in Issues, and the Ask moves up under Status.

## 3. Scope : recurring status reports, not persuasion

- Use it for
  - Weekly team updates and meeting notes
  - Leadership weekly reports
  - Project check-ins with several workstreams
- Do not use it for
  - Feedback on a person : use SBI
  - A proposal that argues a case : use the Pyramid Principle ([pyramid-writing](https://github.com/junhyuk-yoon/pyramid-writing))
  - One urgent decision : use SBAR

## 4. How it works : draft first, one round of questions

1. Split : it breaks the input into workstreams.
2. Sort : each piece goes to Progress, Issues, Next actions, or Ask.
3. Stage : it sets the status. If the evidence is thin, it asks.
4. Check : it runs a seven-item checklist before returning the draft.

It holds three lines.

- Numbers, owners, and dates are never invented : gaps are marked `[to confirm]`
- Missing items are asked once, at the end, after the draft
- Facts not in the input are never added

## 5. Install : two commands, entered one at a time

Install as a plugin in Claude Code. Enter the commands one at a time. Pasting both lines together runs them as one command and fails.

```
/plugin marketplace add junhyuk-yoon/ppp-report
```

Then install the plugin.

```
/plugin install ppp-report@ppp-report
```

Or copy the folder without the plugin system.

```bash
git clone https://github.com/junhyuk-yoon/ppp-report.git
cp -r ppp-report/skills/ppp-report ~/.claude/skills/
```

For the Claude apps (claude.ai, desktop), upload a zip.

1. Download this repository.
2. Zip the `skills/ppp-report` folder.
3. Upload the zip in the Skills menu under Settings.

## 6. Usage : paste notes or name the source

```
Write this week's status report in PPP from these notes : <paste>
```

```
Turn the action items from this meeting into PPP. Owners are Kim and Lee.
```

## License

MIT
