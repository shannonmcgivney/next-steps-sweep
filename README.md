# Next Steps Sweep: a skill for your AI assistant

Say **"run my next steps sweep"** after your last call and your assistant reads your email and meeting notes, then makes sure every conversation and project you have going has one clear next step, who owns it and a date. You get a short list of what's yours to do, who you're waiting on, and anything that has no next step at all.

**[⬇️ Download next-steps-sweep.zip](https://github.com/shannonmcgivney/next-steps-sweep/releases/latest/download/next-steps-sweep.zip)**

Use this link. GitHub's green Code button zips the whole repo instead of just the skill.

Most work stalls because nobody wrote down what happens next. A call ends with "let's keep talking", an email asks a question that never gets answered, a project sits for three weeks because each person thought it was the other's move. This skill keeps the "what happens next" line true on everything you're working on. It never sends anything: you review the drafts and hit send.

This isn't a sales CRM. There are no deals, stages or quotes. You name the steps your work moves through, and you decide when something moves. If you're tracking deals, use [Admin Work Sweep](https://github.com/shannonmcgivney/admin-work-sweep).

It runs inside whichever assistant you install it in (Claude, ChatGPT or another one that takes skills or project files) and uses the apps you've connected there.

## What it does

| Step | What happens |
|---|---|
| **0. Setup** | First run only: asks where you record your notes, finds your inbox and any tracker you already keep, offers to list the conversations and projects from your last two weeks, and helps you name your steps. The first run is a dry run that shows what it would change. |
| **1. Already done** | Reads the to-dos you checked off and the email you sent since the last run, so it doesn't ask you for something you already did. |
| **2. Read the day** | Reads Inbox and Sent, plus your notes and the full transcript of each meeting. Pulls out who committed to what, what was asked, what was decided and every date that came up. |
| **3. Match** | Finds the conversation or project each one belongs to. One item per conversation or project, and a new one only when there's a real next step for someone. |
| **4. Next step** | Every open item ends the run with one sentence that says what happens next, an owner and a date. It uses what people said or wrote. If nothing was said, it proposes the smallest sensible move and marks it "suggested". |
| **5. Follow-ups** | Saves a draft when your next step is an email, a short recap after a meeting, and one nudge when someone else's step is overdue. Checks Sent mail first so it never drafts a note you already sent. Drafts only. |
| **6. To-dos** | Optional: one task per next step that's yours, in Todoist, Asana or similar. Steps that belong to someone else stay on the "Waiting on" list. |
| **7. Summary** | Your next steps first, soonest on top. Then who you're waiting on, anything with no next step, the moves it suggests, drafts ready to send, and what went quiet. |

## You own the steps

A step is where something stands, in your words: Talking, Planning, Booked, Wrapping up, or whatever you'd say if a friend asked how it's going. The skill offers starter sets and you rename them. Then you pick how things move:

- **Suggest (the default).** The sweep never moves anything. It tells you "Community garden: suggest moving Planning to Booked. The parks office confirmed May 3 in writing", and you decide.
- **By your rules.** You write plain rules ("an item moves to Booked when a date is confirmed in writing"). It applies those, only those, and tells you each time.
- **Ask every time.** It asks before each move when you're in the chat.

Only you mark something done or parked.

## Ask it any time

You don't have to wait for a sweep. Ask "what are my next steps?", "who am I waiting on?" or "where does the spring fair stand?" and it answers from the tracker. Answer back with "done", "push Lee to next week" or "park the podcast" and it makes the change.

## It learns as it goes

- **Voice notes.** The sweep keeps a copy of every draft it saves. On the next run it finds the ones you sent, compares them with what it wrote, and logs what you changed. The next drafts sound more like you.
- **Rules.** When it gets something wrong, add one sentence ("Anything from the school board is part of the Spring Fair project") and it follows that from the next run on.

Both live where you record your notes, next to the config and the run log, so you can read and edit them on your phone.

## What you need

- **Email** your assistant can read and save drafts in (Gmail or Outlook).
- **A tracker** it can reach: a Notion database, an Airtable base, a spreadsheet, a Trello or Asana board, or a plain file. Don't have one? It offers to make a simple table for you.
- **A notes app (recommended):** where the sweep keeps its config, rules, voice notes and run log.
- **Meeting notes (optional):** your notes app, or a recorder like Granola, Fireflies, Otter, Fathom or Zoom.
- **A to-do app (optional):** Todoist, Asana or similar.

## Install

**Claude.ai or the Claude desktop app:** download `next-steps-sweep.zip` (don't unzip it), then go to **Customize → Skills → + Add → Upload skill** and pick the zip.

**Claude Code:**

```
/plugin install shannonmcgivney/next-steps-sweep
```

That needs Claude Code 2.1.337 or later. On an older version:

```bash
git clone https://github.com/shannonmcgivney/next-steps-sweep.git
cp -R next-steps-sweep/skills/next-steps-sweep ~/.claude/skills/
```

**ChatGPT or another assistant:** if it has a skills upload, upload the zip there. If it doesn't, unzip it, add the files to a project (or a custom assistant's knowledge), and put this in the instructions: "When I say run my next steps sweep, follow SKILL.md and the files it points to."

Then say "set up my next steps sweep."

## Run it every day

Ask your assistant: "schedule my next steps sweep every weekday at 4 PM." If it has no scheduler, run it by hand after your last call. A missed day catches up by itself, because each run reads everything since the last successful one. Details are in [`references/schedule.md`](skills/next-steps-sweep/references/schedule.md).

## Try it

- "Set up my next steps sweep."
- "Run my next steps sweep for today."
- "What are my next steps, and who am I waiting on?"

## What it won't do

- Send, schedule or reply-send any email. Drafts only.
- Delete, archive or overwrite anything in your inbox or tracker. It adds dated notes and updates fields.
- Mark anything done or parked. Those are your calls.
- Move a step on its own judgment. It suggests, or it follows a rule you wrote.
- Make up a commitment. A next step nobody agreed to is marked "suggested".
- Write personal details into your tracker or emails (health, family, where someone lives or travels), even if they came up on a call.

## Works well with

- [Admin Work Sweep](https://github.com/shannonmcgivney/admin-work-sweep) does the same daily run for deals, with stages, a CRM and first drafts of proposals.
- [Create a 2nd Brain](https://github.com/shannonmcgivney/create-2nd-brain) sets up the AI team this sweep belongs to.
- [Human](https://github.com/shannonmcgivney/human-writing) checks every draft for AI-writing tells before it's saved.
- [Plan Board](https://github.com/shannonmcgivney/plan-board) turns a messy plan into a board with owners and dates, which makes a good starting tracker.

## Credit

Built from the end-of-day admin run McGivney Media uses every day, reworked for conversations and projects. The skill text and templates are original material by McGivney Media.

By McGivney Media.
