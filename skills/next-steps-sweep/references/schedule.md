# Running it every day

Pick a time near the end of the workday, after the last call. The sweep reads everything since its last successful run, so a missed day catches up by itself.

The prompt for any scheduler is the same:

> Run the next-steps-sweep skill. Nobody is watching, so write the changes directly instead of showing a plan first. Never send anything.

Only schedule it once the run log says `Mode: live`.

## If this assistant has scheduled tasks

Most do under some name (scheduled tasks, routines, automations). Ask it: "schedule my next steps sweep every weekday at 3 PM." Then check two things:

- **It can reach your connectors without you there.** Email, notes, tracker and to-do list must be connected on the account the schedule runs under, with permission to use them unattended.
- **It can reach the sweep home.** A schedule that runs in the cloud can't see files on your computer. That's one more reason to keep the sweep home in your notes app.

In Claude Code, a desktop scheduled task runs on your computer while the app is open, and a cloud routine (`/schedule`) runs with the laptop closed.

## If it doesn't

Run it by hand after your last call: "run my next steps sweep." A calendar reminder at the same time each day does the job.

## Check it actually ran

A schedule can stop firing without telling anyone. The run log shows the last successful run. If the next run finds a gap of more than 3 days, it reads the whole gap and says so at the top of the summary.

## One writer at a time

If another tool also updates the same tracker from your email (a project tool's inbox sync, another agent), turn one of them off. Two writers make duplicate items and double drafts.
