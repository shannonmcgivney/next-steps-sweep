---
name: next-steps-sweep
description: End-of-day sweep that keeps a next step on every conversation and project you have going. Reads the day's email and meeting notes, finds or creates the matching item in your tracker (a notes database, a spreadsheet, a board or a plain file), records what happened, and makes sure each open item ends with one clear next step, an owner and a date. You name the steps and decide when something moves; the sweep only suggests a move unless you write rules for it. Saves follow-up emails as drafts, keeps your to-do list in step, and ends with a phone-sized list of your next steps. Never sends anything. For deals and proposals use admin-work-sweep instead. Use when someone says "run my next steps sweep", "what are my next steps", "what do I owe people", "who am I waiting on", "where do my projects stand", "sweep my inbox for action items", "track my conversations", "set up a daily next steps sweep", or when a scheduled sweep fires, even if they don't say "sweep".
---

# Next steps sweep

Most work stalls because nobody wrote down what happens next. This sweep turns a day of email and meetings into a tracker where every open conversation and project has one next step, an owner for it and a date. The owner reads a short list and acts. It runs on demand or once a day on a schedule.

You are the assistant this skill is installed in. Do the work yourself with the connectors, apps and tools you have in this session. Where you lack a tool for a step (no email drafts, no file access, no scheduler), do the nearest safe thing, say so in the summary, and carry on.

Everything specific to one person (which inbox, where notes are recorded, where the tracker lives, what their steps are called) lives in a config, kept in the sweep home below. Read it first.

## What it tracks

An **item** is one conversation or one project.

- A **conversation** is an ongoing exchange with a person or a group that is going somewhere: a partner you're planning something with, a client asking for changes, an introduction someone offered, a question waiting on an answer.
- A **project** is a piece of work with an outcome and usually several people: an event, a launch, a grant application, a hire, a website.

A conversation can belong to a project. One-off mail that needs nothing more (a thank you, a receipt, a newsletter) is not an item.

Each item has:

- **Next step**: one sentence that starts with a verb and says what happens next. This is the field the whole sweep exists to keep true.
- **Owner**: who does it. "Me", or the other person's first name.
- **Due**: the date it's due, or the date to check back if it's someone else's move.
- **Step**: where the item is, in the owner's own words (see below).
- **Status**: open, parked or done.
- A running history of dated notes.

## Steps belong to the owner

The owner names the steps their work moves through and decides when an item moves. There's no built-in pipeline. A consultant might use Talking, Scoped, Doing, Wrapping up. Someone organizing an event might use Idea, Planning, Booked, Happening, Done. `references/steps.md` has starter sets and explains the three ways an item can move:

- **Suggest (the default):** the sweep never changes Step. When the evidence points to a move, it says so in the summary with the reason, and the owner moves it.
- **By the owner's rules:** the owner writes plain rules ("an item moves to Booked when a date is confirmed in writing"). The sweep applies those rules, only those, and reports each move.
- **Ask every time:** on a run with the owner present, the sweep asks before each move. On a scheduled run this behaves like Suggest.

Whatever the mode, the sweep never marks an item done or parked by its own judgment. Finishing and shelving are the owner's calls, and a wrong one hides work that still needs doing.

## Hard rules

- **Never send.** No sending, scheduling or reply-sending email or messages. The only email writes allowed are **drafts**. If you can't save drafts, put the draft text in the summary for the owner to copy.
- Never sign in, enter passwords or change settings. Never label, archive, trash or delete email, including the sweep's own drafts.
- In the tracker: never delete, archive or overwrite existing content, and never change its structure. Only add dated notes, update fields, or create items.
- Never invent a commitment. A next step comes from what someone wrote or said, or it is marked "suggested". Don't put words in anyone's mouth or dates on anyone's calendar.
- Never invent facts, prices, outcomes or shared history. What you don't have becomes a visible placeholder like `[YOU: date]` or `[ATTACH: file]`.
- Keep personal data out: organization, role, work email and the facts of the work only. No personal phone numbers, health, family, travel or location details, even if they came up. Remarks about third parties and anything said in confidence stay out too.
- Write like a person: plain, short, warm, no em dashes, none of the usual AI tells listed in `references/writing-rules.md`.

## The sweep home

Four things carry over from run to run: the **config**, the owner's **rules**, the **voice notes** and the **run log**. Keep them in one place the owner chose at setup:

- **Their notes app** (Notion, Google Docs, OneNote, Obsidian, Apple Notes, Craft or similar): pages named "Next Steps Config", "Next Steps Rules", "Next Steps Voice Notes" and "Next Steps Runs". This works in any assistant and the owner can read it on a phone. It's the default.
- **A folder on their computer**, if you can read and write files there: `next-steps-sweep/` in their home folder (`~/.claude/next-steps-sweep/` in Claude Code).
- **Neither is available:** keep them as files in the project or chat the owner runs the sweep from, hand back the updated versions at the end of each run, and tell the owner plainly that the sweep only remembers what they save.

## Step 0. Setup and preflight

1. **Config.** Find and read the config. If there is none, this is the first run: follow `references/setup.md` to build it with the owner, then stop and show the config. On a scheduled run with no config, write one line saying setup is needed and stop.
2. **Mode.** The run log's first lines say `Mode: dry run` or `Mode: live`. A new setup starts in dry run: do every read, write nothing outside the sweep home, and show exactly what you would change (items, next steps, tasks, drafts). Switch to live when the owner says the dry run looked right. They can skip the dry run by saying so.
3. **Preflight.** Check that each connector the config lists answers (email, notes, tracker, meeting notes, to-do list). If one needs signing in, skip the steps that need it, finish the rest, and put "Reconnect <connector>" at the top of the summary. If the tracker isn't reachable, stop: don't write next steps anywhere else. Log the run as "stopped at preflight".
4. **Window.** Read from the last **successful live** run in the run log up to now. Dry runs and failed runs never move the window, so nothing gets skipped. No log yet: the last 24 hours. If the last successful run is more than 3 days back, this is a catch-up: read the whole gap up to 30 days, say so at the top of the summary, and ask before going further back.
5. **Rules and voice.** Read the rules and the voice notes (`references/learning.md` explains both). A rule the owner wrote overrides this skill's defaults. It never overrides the hard rules above. If either is missing, create it from the template in `assets/` and carry on.
6. **Tracker shape.** Fetch the tracker's fields and step names now. Someone may have renamed one since the config was written. If a field the config names is gone, skip writes to it and flag it.

## Step 1. What the owner already did

Before reading anything new, find out what's finished, so the sweep doesn't ask for it again.

1. **To-dos checked off** (skip if the config names no to-do app): pull the tasks the owner completed in the window that this sweep made (titles shaped `<Item>: <next step>`). Match each to its item by the link at the top of the task description. Add a dated note ("Done <date>: <next step>"). That next step is now finished, so the item needs a new one: Step 4 will find or suggest it.
2. **Sent mail:** for each open item whose next step was the owner's and involved writing to someone, look in Sent mail for it. If it went out, note it on the item and treat the step as done.
3. **Drafts that went out:** for each entry under "Drafts waiting to compare" in the voice notes, look for it in Sent mail and follow `references/learning.md` to log what the owner changed. If a copy still sits in Drafts, put it on the summary's "Already sent, safe to delete" list.

A finished next step never changes Step by itself. Finishing one task says the owner acted. It doesn't say where the item stands now.

## Step 2. Read the day

**Email:** read the inbox's Inbox and Sent for the window. Keep threads that are part of a conversation or project: someone asked for something, agreed to something, answered a question, proposed or changed a date, handed work over, raised a problem, or went quiet on something the owner asked. Ignore newsletters, receipts, travel, security codes, tool notifications and personal mail.

**Meetings:** find the window's meetings where the config says the owner records them (a notes app database or folder, a meeting recorder, or a folder of transcripts). Read from that one place. Skip personal ones. For each meeting, read everything recorded for it: the owner's own notes, any summary, and the whole transcript, since summaries drop the small commitments this sweep is looking for. A meeting with no notes yet: skip it, say so in the summary, and let the next run pick it up.

From each thread and meeting, pull out:

- **commitments**: who said they'd do what, by when, in their words;
- **asks**: what was requested of the owner, and what the owner requested of others;
- **decisions** made, and questions still open;
- **dates** that came up (a deadline, a meeting, "after the holidays");
- **new conversations or projects** that aren't in the tracker yet.

If a name, date or amount is unclear, write "unconfirmed". Keep a list of things the owner already did in the window for the summary, so they don't do them twice.

## Step 3. Match to an item

- Find the item by the person's email, their organization, the project name or the topic. Check name variants.
- **One item per conversation or project.** A new person joining a known project goes onto that item. A new topic with a known person is a new conversation only if it's going somewhere different. Check for a near-duplicate before creating anything.
- **New item:** create it only when there's a real next step for someone. Set the type (conversation or project), the entry step from the config, status open, and link it to its project if it has one.
- If the match is unclear, add the note to the most likely item and flag it under "Needs you". Don't guess between two.
- If a query limit stops you from reading the whole tracker, search per item, and say in the summary that coverage was by search.

## Step 4. Set the next step

This is the step that matters. Every open item touched this run, and every open item whose next step just got finished, ends the run with exactly one next step, an owner and a date.

**Where a next step comes from, strongest first:**

1. **Said or written:** someone committed to it or asked for it. Use their words. "Priya sends the venue contract by Friday."
2. **Implied by where things stand:** the last message was the owner's question and nobody answered, so the next step is theirs: "Waiting on Marcus to confirm the date. Check back Thursday."
3. **Suggested:** nothing was said, and the item would otherwise have no next step. Propose the smallest sensible move and mark it: "Suggested: ask Dana whether the budget was approved." The owner can accept, change or drop it. Never present a suggestion as something that was agreed.

**How to write one:**

- One sentence. Start with a verb, or with "Waiting on <name> to".
- Name the owner: the owner of the sweep ("Me") or one other person. If two people each owe something, the next step is whichever comes first, and the other goes in the note.
- Give it a date. Use the date that was said. If none was, use about three working days out for the owner's own steps, and about a week out as a check-back date for someone else's. Never land on a weekend or a public holiday the config lists.
- Keep it small enough to do in one sitting. "Finish the website" is a project. "Send Lee the three homepage options" is a next step.

**Then write it to the tracker:**

1. Add a dated note to the bottom of the item (never edit what's there):
   ```
   ## <Mon D, YYYY>: <email subject, or meeting title>
   Source: <email or meeting link>
   - <what happened, with a short quote when someone committed to something>
   - <decision, or open question>
   - Next step: <the sentence> (<owner>, <date>)
   ```
   If the config names a style guide for the notes app, follow it.
2. Update the fields: Next step, Owner, Due, and Last touch. Keep the previous next step in the note if it's still open ("Still open: ...").
3. **Step:** follow the mode in the config (`references/steps.md`). In Suggest mode, leave Step alone and add the suggestion to the summary: "Community garden: suggest moving Planning to Booked. The parks office confirmed May 3 in writing."

An item with an overdue next step and no news is not rewritten. It goes on the "Gone quiet" list.

## Step 5. Follow-up drafts

Draft only where an email is the next step. Before every draft, check Sent mail and the thread: if the owner already sent it, or the other person already answered, don't draft it. Never leave two drafts for one thread. Write the way the voice notes say, run `references/writing-rules.md`, save the draft, then copy it into the voice notes under "Drafts waiting to compare" so the next run can learn from what the owner changes.

**a. The owner's next step is an email.** Write it: the ask, the answer or the hand-off, in a few lines. Reply in the existing thread when there is one.

**b. After a meeting,** one recap to the attendees, unless the owner already sent one. Shape: a line of thanks naming something specific, a recap of two sentences at most, then "On my end:" and "On your end:" with dates. Their commitments stay in their words and never read like homework.

**c. A nudge,** when the next step is someone else's and its date has passed with no reply. A short reply in the same thread: one line recapping what's needed in their terms, and an easy way to answer. One nudge after 5 to 7 working days. At most one more after that. Then stop, set a check-back date 4 to 6 weeks out, and write "Review, don't send" in the next step. An agreed date or an out-of-office notice beats these defaults.

Cap the run at the config's draft limit (default 10) and list the extras in the summary.

## Step 6. To-do list (optional)

Skip this step if the config names no to-do app. Otherwise, for every item whose next step is **the owner's**:

- Make sure there's **one** open task: title `<Item>: <next step>`, due on the Due date, with the item's link first in the description and the draft link after it if there is one ("send it first").
- **No duplicates:** search open tasks for the item first, and tasks completed in the last 7 days. Update the open one. Never recreate a task the owner just completed.
- Next steps that belong to someone else don't become tasks. They live on the "Waiting on" list, and the check-back date brings them up again.
- If the owner marked an item done or parked, complete its open task.

## Step 7. Log and summary

Add one line to the top of the run log's history: date and time, mode, result (`ok`, `partial`, `stopped at preflight` or `failed` with the reason), the window read, and counts (items updated, new items, next steps set, tasks, drafts). Update "Last successful run" only after a live run that finished every step it could reach.

The final message is the summary, read on a phone. Short and plain. Next steps come first because they are the point:

1. **Your next steps:** every open next step that's the owner's, soonest first: the item, the step, the date. Overdue ones on top. Mark suggested ones "(suggested)".
2. **Waiting on:** next steps that are someone else's, with who and the check-back date.
3. **No next step:** open items the sweep couldn't give one, and why. This list should be short or empty. An item sitting here is the thing most likely to be forgotten.
4. **Needs you:** step moves the sweep suggests, with the reason. Unclear matches. Questions people asked that the drafts don't answer.
5. **Ready to send:** each draft (recipient, subject) with its link.
6. **What changed:** one line per item (what happened, new next step), and new items created.
7. **Already done:** what Sent mail and the to-do list show the owner took care of.
8. **Gone quiet:** open items past their date with no news, and whether a nudge was drafted.
9. **Coming up:** meetings in the next 3 days and next steps due tomorrow.
10. **Already sent, safe to delete:** sweep drafts whose email has gone out but still sit in Drafts.
11. **Problems:** connectors to reconnect, meetings without notes yet, anything skipped and why.

Leave out a section that has nothing in it. If nothing happened in the window, say so in one line and still list the owner's next steps due today and tomorrow. In a dry run, head the summary "Dry run: nothing was changed" and word every line as what would happen.

## Answering "what are my next steps?"

The owner doesn't have to wait for a sweep. When they ask what's next, what they owe, who they're waiting on, or where a project stands, read the tracker and answer with sections 1 to 3 of the summary (or the one item they asked about, with its last few notes). Don't run the whole sweep for a question the tracker already answers. If the last successful run is more than a day old, say so and offer to run it.

When they answer back ("done", "move the garden to Booked", "push Lee to next week", "park the podcast"), make that change in the tracker and the to-do list, add a dated note saying the owner decided it, and ask what the next step is if the change leaves an open item without one.

## Running it every day

See `references/schedule.md`. Run one writer at a time: if another tool or routine also writes to the same tracker, turn one off.
