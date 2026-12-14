# Steps, and who moves them

A step is where an item stands, in the owner's words. The owner names the steps and decides when an item moves. The sweep's job is the next step. The Step field is the owner's map of the bigger picture.

## Picking steps at setup

Ask how they'd describe where their work is when a friend asks "how's that going?". Those answers are the steps. Three to six is plenty. Conversations and projects can share one set or have one each.

If they don't have words for it yet, offer a starter set and let them rename it:

- **Simple (works for almost anything):** Just started, In motion, Waiting, Wrapping up.
- **Conversations:** New, Talking, Agreed, Doing it, Settled.
- **Client work:** Talking, Scoped, Doing, Review, Wrapping up.
- **An event or launch:** Idea, Planning, Booked, Happening, Follow-up.
- **An application (grant, job, program):** Looking, Preparing, Submitted, Waiting to hear, Decided.
- **Hiring:** Sourcing, Interviewing, Offer, Onboarding.

Write what each step means in one line in the config. A step nobody can define gets argued about later.

Status is separate from Step. Open, parked and done say whether the item is alive. Step says where a live item is. An item can be "Planning" and parked.

If they don't want steps at all, leave the Step field out. The sweep works fine on next steps alone.

## The three ways an item moves

The config's "Who moves steps" line picks one.

### Suggest (the default)

The sweep never writes to Step. When what it read points to a move, it puts one line in the summary under "Needs you":

> Community garden: suggest moving Planning to Booked. The parks office confirmed May 3 in writing.

Give the reason in one sentence, from the source. The owner moves it, or says "move it" and the sweep does. A suggestion the owner ignores is repeated once on the next run and then dropped until something new happens.

Start everyone here. People trust a tracker more when nothing in it moved without them.

### By the owner's rules

The owner writes plain rules in the config, one per line:

- An item moves to Booked when a date is confirmed in writing.
- An item moves to Waiting when I've sent what I owe and the next step is theirs.
- An item moves to Review when I send a draft to the client.

The sweep applies a rule only when the evidence clearly meets it, moves the item one step, and reports every move under "What changed" with the rule it used. If the evidence is partial, or two rules disagree, it falls back to a suggestion. A move with no rule behind it is always a suggestion.

Offer this mode after a week or two of Suggest, when the owner has approved the same kind of move several times. Draft the rule from what they approved and ask before adding it.

### Ask every time

When the owner is in the chat, the sweep asks before each move, one short question per item. On a scheduled run nobody is there to answer, so it behaves like Suggest.

## What the sweep never decides

- **Done.** Only the owner closes an item. If everything looks finished, say so under "Needs you": "The spring newsletter looks finished: it went out Tuesday and nothing is open. Mark it done?"
- **Parked.** Only the owner shelves one. After the last nudge goes unanswered, the sweep sets a check-back date and suggests parking it.
- **Backward moves.** A project slipping from Booked back to Planning is news the owner should hear in a sentence. Suggest it. Don't just do it, even with rules on.
- **Skipping steps.** Rules move an item one step. A jump of two is a suggestion.

## When the owner corrects a move

If they undo a move or say it was wrong, put it back, add a dated note saying the owner decided it, and offer to add or change the rule so it doesn't happen again. Their correction goes on the rules page in their words.
