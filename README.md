# Weekly AI-spend report

Every Monday this reads a team's AI usage log and emails a short summary: what was spent, on what, by whom and with which
model, how close the team is to its monthly cap, and anything that looks like waste.

All data in this repo is fake.

![Sample report](screenshots/email.png)

## Demo video

[Watch the demo (34 seconds)](video/demo.mp4)

<details><summary>Transcript (the video has captions and no sound)</summary>

- 0:00 A weekly AI-spend report built in n8n. All data is fake
- 0:04 The input: a log of AI usage, one row per batch run
- 0:08 Settings holds the budget and the rules
- 0:11 Change them here, with no code edits
- 0:14 One run reads 92 rows, totals them and sends an email
- 0:22 Two warnings: a likely loop, and a costly model on a cheap task
- 0:29 Then spend by task, person and model

</details>

## The problem
When a team pays for AI by the token, a stuck script or the wrong model can run for weeks before anyone sees the bill.

## How it works
![Workflow](screenshots/workflow.png)

1. A Schedule Trigger (Monday 8:00) or a manual run starts the workflow.
2. `Settings` holds everything you might change: the cap, the warning level and the rules.
3. The usage log is read from an n8n data table.
4. `Totals` adds up last week (the 7 days before the run) and the calendar month, then checks for problems.
5. `Write email` builds the report and `Send an Email` sends it (SMTP).

| Warning | When it fires |
|---|---|
| Possible loop | Same day, person, task, model and input size, 5 or more times |
| Expensive model on a cheap task | Lead scoring, summaries or support replies ran on the expensive model |
| Near the cap | Month so far is at 80% of $40 or more |

There is no AI step. The report only adds and compares numbers, so plain code gets it exactly right at no extra cost.

## Results on test data
92 rows covering 8 weeks, with two planted problems (a looping script and a person who switched to the expensive model)
and one trap (a busy day that is not a loop).

| Report run dated | Week's spend | Month so far | Warnings |
|---|---|---|---|
| Nov 9 | $3.80 | 9.5% | none |
| Nov 30 (loop limit lowered to 4) | $8.13 | 54.7% | expensive model only: the busy day is not flagged |
| Dec 7 | $6.14 | 9.1% | expensive model (the month has just reset) |
| Dec 14 | $23.42 | 67.7% | loop (18 runs, $18.27), expensive model |
| Dec 21 | $6.10 | 82.9% | expensive model, near the cap |

## Run it yourself
1. Self-hosted n8n.
2. Create a data table named `ai_usage` from `ai-usage-log.csv`. Make `input_tokens`, `output_tokens` and `cost_usd`
   numbers and leave the rest as text.
3. Import `workflows/ai-spend-report.json` and pick your table in the `Get row(s)` node.
4. Add an SMTP credential and set the From and To addresses in `Send an Email`.
5. Click Execute workflow.

## Changing it
Everything is in the `Settings` node.

| Setting | What it does |
|---|---|
| `as_of` | The date the report treats as today. Set for the demo; **clear it for real use** |
| `monthly_cap` | Team budget in dollars |
| `warn_at_percent` | When the near-cap warning starts |
| `loop_runs` | How many identical runs in a day count as a loop |
| `cheap_tasks` | Tasks that should use the cheap model |
| `expensive_model` | The model those tasks should not use |

## Limits
- It reads a log table, not the provider's usage API, which individual accounts can't use. A company would swap the API
  into the `Get row(s)` step.
- A loop whose input size changes each time, or that is split across two days, is not flagged.
- It runs weekly, so passing 80% of the cap is reported the following Monday, not the same day.
- Costs come from the log. The sample assumes $0.10 / $0.50 per million input / output tokens for Claude Haiku 5.5
  (prompts up to 100,000 tokens) and $4 / $20 for Claude Opus 5.5.
