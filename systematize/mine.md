# Mine recent chats for repeated work

Finds tasks the user keeps asking for, things they keep having to tell Claude, and problems that keep getting in their way. Proposes at most three things to set up.

This workflow only proposes. It changes nothing except the log. The user decides, and Capture in `SKILL.md` does the building.

## 1. Know what already exists

Note the skills available in this conversation, the user's standing instructions, what memory holds (including the **Systematize log**), and their scheduled tasks if you can see them. A pattern one of these already covers is solved, not a candidate, unless the chats show it didn't work (step 4).

## 2. Read the recent chats

Use your past-chat tools to go through the user's conversations from the last 30 days, newest first. Stop at 40 conversations if that comes sooner. Read what the user wrote. Claude's replies matter only for telling what the user was reacting to.

Three things can limit what you see:

- **A project**: inside a project, past-chat search reaches only that project's chats. If this conversation is in one, say so and ask the user to start a new conversation outside it.
- **No access**: if you have no way to look at past chats, say so, and tell the user which setting turns it on (see "Where things live" in `SKILL.md`). Offer to go on with only memory and this conversation. Never report "nothing to propose" when the truth is that you couldn't look.
- **A partial view**: if the tools return less than the 30 days, work with what you got.

Two kinds of conversation are not the user's work:

- **Earlier runs of this skill.** They are the record of what was proposed and answered.
- **Runs a schedule started.** Nobody typed their opening message, so they are never a routine or a correction. Do read their results for a problem (step 3).

## 3. Classify

Look for three things:

- **Routine**: the user asks for a piece of work they would ask for again in the same shape. That is either several steps in the same order, such as turning meeting notes into a summary and then drafting the follow-up email, or the same request at a regular interval. The subject changes between instances; the shape doesn't.
- **Correction**: something the user has to tell Claude that it should already know. It can come after a mistake ("shorter, I've told you before") or up front as a standing rule ("always answer in Spanish"). The same instruction about how to do the work, given across different subjects, counts even when each subject is a one-off. Note whether it applies to every conversation or to one kind of task, because that decides where it goes.
- **Problem**: something that keeps going wrong without the user asking for it, such as a connected app that keeps needing a new sign-in, or a scheduled task whose results say it couldn't do its job.

What counts as an instance:

- A separate piece of work. A follow-up on the same piece of work is not a new instance, on the same day or a later one.
- Once per conversation per day, however often it came up that day.
- A correction given while doing a routine is part of that routine's instance. It is evidence for what the routine's skill should say. Count it separately only when the user gives the same instruction outside that routine too.

Skip these:

- Questions, one-off pieces of work, and follow-ups inside a task ("why did you do that", "ok, go ahead").
- Requests to set up or change a skill, an instruction or a scheduled task. That is systematizing already under way.
- Anything the log marks `declined`.

Don't stretch a message to fit a pattern. A wrong match leads to a skill nobody needed.

## 4. Count

A pattern is worth raising when it appears in at least two separate pieces of work on different days. Three cases differ:

- **Seen once, but it looks regular** (a month or a week in its name, or wording such as "again", "as usual", "like last time"): run one search for it, to see whether it also came up before the 30 days. Older instances count.
- **Already `proposed` in the log**: count only instances after the date on its line. One is enough to raise it again.
- **Already fixed** (marked `built` in the log, or covered by an existing skill or instruction): count only instances after the fix that show it didn't do its job. That means the user gave the instruction again, or had to explain or correct a routine its skill should have carried. One is enough. The user simply asking for a built routine again is the skill in use, not an instance.

## 5. Propose

Write the reply in this order:

1. **What you covered**, in one line: how many conversations from the 30 days you read and the date of the oldest. Mention separately anything older that a search turned up.
2. **The proposals**, at most three. If nothing reached the count, say so in one line instead.
3. **Anything else**, one line each: patterns that reached the count but aren't among the three, which the user can ask for now, and the two cases described below.
4. **The question**: which ones to set up. Say that nothing is made until they answer, and that you have noted these so they don't come up again unless the pattern does.

Choosing the three:

- Take first a fix that didn't hold, when you can say what to change.
- Then take what would save the user the most, weighing how often each pattern comes up against how much they have to explain each time.
- Sentences for the standing instructions count as one proposal however many there are, because the user pastes them in one go. So do corrections that belong in the same skill.

For each proposal, write:

- **What repeats**, in a sentence, with the dates, so the user recognizes it.
- **What you would set up**, chosen with the table in `SKILL.md`, in everyday words. Give the reason only when the choice isn't the obvious one. Changing something that exists is often the right answer.
- **What it would say**, in two or three lines.
- **Why it might not be worth it**, only when there is a real reason, such as the steps changing too much each time.

For a fix that didn't hold, read the fix first. Say what it was, why it didn't hold as far as the chats show, and what to change. A memory that wasn't applied may need to become a standing instruction or a line in a skill, and a skill may need one sentence changed.

Two cases get one line under "anything else", not a proposal:

- **A problem with no lasting fix to offer**, such as a sign-in that keeps expiring however often the user renews it. Say what keeps happening and what to do the next time.
- **A fix that slipped once with no visible cause.** When the instruction or skill is in place, says the right thing, and the chats don't show why it wasn't followed, say that plainly. Rewriting a sentence that is already clear, after one slip, adds nothing. A second slip is different: when the log line already says `slipped`, treat it as a fix that didn't hold and propose a change.

## 6. Update the log

Do this before sending the reply, since the reply says it is done. Record what you raised, as "The log" in `SKILL.md` describes:

- **Each pattern you proposed**: its line becomes `proposed` with today's date. Add the line if the pattern has none. A proposal that bundles several patterns gets a line for each.
- **A problem you gave one line**: the same, so it comes up again only if it happens again.
- **A fix reported as slipped**: keep its `built` line, put today's date on it and add `slipped`.
- **Patterns that reached the count but aren't among the three**: no line, so the next run finds them again.

The user replies in the conversation to build or decline. Follow Capture in `SKILL.md` for either, from step 4: show the full wording of anything they have only seen in summary, and wait for a yes to that. A sentence they have already seen in full needs no second approval.

## Running this on a schedule

If the user wants this to happen by itself, set up a weekly scheduled task with these instructions:

```
Use the systematize skill to look through my recent chats for work I keep repeating. Only propose. Change nothing except the Systematize log.
```

Run it once on demand before relying on it. A scheduled run that can't see past chats has to say so in its result.
