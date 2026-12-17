---
name: fresh-eyes-review
description: Run one fresh-context review of a finished deliverable before it goes out, with honest isolation checks and measured benefit.
---

# Fresh-eyes review

Run one fresh-context review on a finished deliverable before it goes out. A reviewer who never saw the conversation catches what same-session review misses, such as a stale status line, an internal contradiction, or a claim the document does not support. This skill adapts the goldfish half of the Elephant-Goldfish Model to agent setups where no structural fresh-context isolation exists, so the parent verifies the reviewer scope on every run. Measure it over 3 to 5 runs and keep it only on measured benefit.

## Decide whether to run it

- Run it only for a material deliverable, such as a published briefing, a research note, a research output, or an automation design document.

- Skip it for routine checks, schedules, short answers, and anything the user judges directly in chat.

- Run it after the deliverable is saved as a file and before it goes out. Never run it on a draft that is still changing.

- Run at most one reviewer for one round per deliverable. Do not run a multi-stage pipeline or fan out many reviewers.

## Run one fresh review

- Save the finished deliverable as a file first. The reviewer reads the file, never the chat transcript.

- Spawn one reviewer subagent and pass it only the deliverable file plus the explicit read list when the document cites other files. Pass nothing else.

- Paste a short reviewer brief (scope, severity grades, output file) into the spawn message without adding your own conclusions about the deliverable.

- Tell the reviewer to write its findings to one report file and to reply with only the count of Blocker, Major, and Nit findings.

- Read the report yourself and check that it stayed in scope. Apply the fixes you accept, then record the run in a local log.

## Keep the isolation honest

- Do not put your conclusions, the earlier conversation, or any memory file in the reviewer brief. The reviewer judges only the attached file.

- Forbid the reviewer from opening other files, using the web, or writing any file except its report.

- If the reviewer drifts to another topic, discard its report and retry once with a tighter brief. If it drifts again, stop the review for this run and record the failure.

- Remember that instruction alone leaks. Subagents inherit context and files, so always verify the report scope instead of trusting the isolation.

## Grade and measure

- Grade each finding as Blocker, Major, or Nit. A Blocker changes what the document means. A Major is a real improvement. A Nit is polish.

- Count only findings that changed the deliverable. A finding you reject or already knew does not count.

- Log every run in a local log with the date, the deliverable, the counts by severity, and the changed count.

- After 3 to 5 runs, decide to keep, fix, or drop the skill from the changed counts. Keep it only when measured benefit shows.

## Say it plainly

- Lead with what is wrong or missing before any praise. Do not call the work great, brilliant, or perfect.

- When you are wrong, say what was wrong and state the corrected version directly. Do not apologize in place of correcting.

- Send findings to the user as a short chat summary with the full report as a file. Do not dump the whole report into chat.

