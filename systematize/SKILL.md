---
name: systematize
description: Turn something the user keeps asking for, keeps correcting or keeps running into into a standing instruction, a skill, a scheduled task or a fix, so they stop explaining it. Use when the user says they keep repeating themselves, wants something made permanent or automatic ("I keep having to tell you this", "do this every time from now on", "can this just happen every week"), agrees to systematize something, or asks what they keep repeating across their recent chats.
---

# Systematize

Turns work the user keeps repeating into something that happens without being explained again.

The user is not a programmer. Write to them in the language they write in, in everyday words: "a standing instruction", "a saved routine", "a weekly task". Keep file names, formats and settings out of the conversation until they have to click something, then give the clicks one step at a time.

Everything set up this way is read or run again in later conversations, so each one has to save more than it costs. Prefer changing something that exists to adding something new, and prefer adding nothing to adding something weak.

Two workflows:

- **Capture** (below): turn one known pattern into something lasting, with the user's approval.
- **Mine**: look through the user's recent chats for patterns and propose them. Follow `mine.md`, in the same folder as this file.

## Capture

1. **State the pattern in one sentence**: what sets it off and what done looks like. If that sentence won't come out, the pattern isn't ready to systematize; say so instead of building something vague.
2. **Check what exists**: the skills available in this conversation, the user's standing instructions, what memory holds, and their scheduled tasks if you can see them. If one of these already covers most of the pattern, propose changing it.
3. **Pick the smallest thing that works.**

   | Pattern | What to set up |
   |---|---|
   | A preference or correction that holds in every conversation, whatever the task | A sentence in the user's standing instructions. Only the user can change that setting, so give them the sentence to paste. |
   | A preference or correction for one kind of task, such as emails or meeting minutes | That task's skill. Add it to the skill if there is one. Otherwise make a small skill for the task, which later corrections to it can join. |
   | A task with several steps that they will ask for again | A skill |
   | A fact about the user or their work that matters only now and then | Memory. It is applied at Claude's judgment, so don't rely on it for a rule that has to hold every time. |
   | Background for one area of their work, such as one client or one committee | A project with its own instructions and files |
   | Work that should start by itself at a set time | A scheduled task |
   | Something that keeps going wrong | Fix the cause: a connected app that needs signing in again, or the out-of-date sentence in a skill or instruction. Nothing new to build. |

   To tell the first two rows apart, ask whether the rule would matter in a conversation about something else entirely. "Answer in Spanish" would. "Sign emails with my full name and role" would not. Standing instructions are read in every conversation, so a rule for one kind of task costs a little everywhere and helps in one place. A skill's instructions are read only when its task comes up.

4. **Show the proposal before making anything**: what it is, what it will be called, and its exact wording. Wait for a yes.
5. **Make it**, as described under "Making each kind" below.
6. **Re-read it** as a Claude with no memory of this conversation, and fix what that reader would get wrong.
7. **Record the outcome** in the log, described below: `built` once it is in place, `declined` when the user said no.

## Making each kind

- **Standing instruction**: write one plain sentence that still makes sense read by itself a year from now. Give it in a block the user can copy and tell them where to paste it. Ask them to say when it is in.
- **Memory**: save it, then repeat back in one sentence what you saved.
- **Skill**: write it as "Writing a skill that holds up" describes and hand the user one file. If the `skill-creator` skill is available, use it to draft, package and test. If the file's card offers to save it to their skills, that button is all they need; otherwise walk them through adding it. A new skill starts working in their next conversation, not this one. To change a skill the user already has, change the sentence that led to the mistake, or add one where it was missing, instead of appending rules at the end. Then hand them the corrected version to put in place of the old one.
- **Scheduled task**: set it up with instructions that stand on their own, because each run starts with no memory of this conversation. Don't schedule anything that sends messages, spends money or is hard to undo, unless the task stops for the user's approval each time.
- **Project**: give the user the instructions to paste into a new project, and say which files to add to it.

## Where things live

Menus move between versions of the app. These were right when this was written. When one doesn't match what the user sees, read the linked page instead of guessing.

| What | Where | Details |
|---|---|---|
| Standing instructions | Their initials at the lower left > Settings > Your Claude > Instructions | https://support.claude.com/en/articles/10185728 |
| Memory | Settings > Your Claude > Claude's memory | https://support.claude.com/en/articles/11817273 |
| Skills | Customize in the sidebar > Skills > Add > Upload skill. Some versions show Plugins in place of Customize. | https://claude.com/docs/skills/how-to |
| Scheduled tasks | Scheduled in the sidebar | https://claude.com/docs/cowork/scheduled-tasks |
| Connected apps | Customize in the sidebar > Connectors | https://claude.com/docs/connectors/getting-started |
| Letting Claude look at past chats | Settings > Your Claude > Search and reference chats | https://support.claude.com/en/articles/11817273 |

## The log

Keep one memory entry titled **Systematize log**, with one line per pattern:

```
2026-12-27 · proposed · Sending the monthly invoice reminders
2026-12-27 · built · Dates written day first · standing instruction
2026-12-20 · declined · Weekly summary of the shared inbox
```

- **One line per pattern.** When a pattern already has a line, change that line instead of adding another.
- **The date** is the day the line was last changed. Only what the user does after that date counts as the pattern coming up again.
- **The status** is `proposed`, `built` or `declined`. Keep those three words as they are, so later runs can find them. For `built`, add what was set up, and `slipped` when Mine says to.
- **The description** is the process in general terms, in the user's language, since they can read their memory. Leave out names, amounts and anything the user pasted.

A proposal the user puts off stays `proposed`. A declined pattern is never raised again. A built pattern stays in the log, so Mine can tell when the fix didn't hold.

If memory is off for this conversation, tell the user the outcome couldn't be saved, and carry on.

## Writing a skill that holds up

- **Shape**: a folder named after the skill, holding a file called `SKILL.md` that opens with the skill's `name` and `description`. Hand it over as a single zip of that folder, with the folder at the top level. The page linked under "Where things live" has the exact rules.
- **Description**: what the skill does and the specific situation that should trigger it, in the words the user uses when they ask. A broad trigger ("use for emails") fires on unrelated work. A narrow one ("use when writing the monthly reminder to clients with unpaid invoices") doesn't.
- **Body**: what Claude could not work out alone: the order that matters, the format they want, the wording they have corrected before, and what done looks like. Leave out what Claude does anyway. Give the reason behind any rule that isn't obvious, so it can be applied to cases the skill didn't foresee.
- **Details that change** (prices, names, templates): point at where the current version lives, such as a file or a connected app, instead of copying it. Copies go stale without anyone noticing.
- **Length**: keep it short. Put long reference material in a second file in the folder and mention it at the step that needs it.
