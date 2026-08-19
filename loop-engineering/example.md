# "Daily Job Scout" — Loop Engineering

## What loop engineering actually is

Almost everyone uses AI one prompt at a time: ask, read the answer, close the tab. **Loop engineering is designing work that runs again without you** — on a schedule, unattended, remembering what it already did.

That's a different skill from writing a good prompt. A one-off prompt only has to be right once, with you sitting there to catch it. A loop has to survive tomorrow, when you're not watching, when the answer is slightly different, and when it has already seen 200 things it must not show you twice.

**Last session was Spec-Driven Development — getting one build right.** This session is the sequel: getting the same job done every day, correctly, without you in the chair for it.

## The four parts of a loop

Every durable loop has exactly these four. If you can't name all four for something you've built, you've built a prompt, not a loop.

| Part          | The question it answers                        | What happens if you skip it                                                 |
| ------------- | ---------------------------------------------- | --------------------------------------------------------------------------- |
| **HEARTBEAT** | What makes it run again?                       | You have a one-time answer. Nothing recurs.                                  |
| **ONE BEAT**  | What exactly happens in a single run?          | Every run does something slightly different and you can't tell why.          |
| **CHECKER**   | Who reviews the work before it reaches you?    | Mistakes ship daily, you stop trusting it, and the loop dies of neglect.     |
| **SPINE**     | What does it remember between runs?            | Every run starts from zero — you get shown the same jobs forever.            |

The **spine** is the one people forget. Each scheduled run wakes up with no memory of the last one. If nothing is written down to a real file, the loop is amnesiac by design.

Watch for all four in the prompt below — they're labelled.

## The scenario

You're job hunting. Every morning you'd otherwise open Indeed, scroll the same listings, re-dismiss the ones you already rejected yesterday, and lose twenty minutes to it. You'll do this diligently for four days and then stop.

That's the exact shape of a task that deserves a loop: **recurring, cheap per run, and something you'd realistically stop doing by hand.**

## What deserves a loop (and what doesn't)

**Good candidates:** recurring, low-stakes per run, and the value accumulates over time.

**Bad candidates:** one-time tasks (just do them), anything irreversible, and anything that sends something outward — an email, an application, a payment — without you reading it first.

Note where today's loop deliberately stops: it hands you a shortlist. **It does not apply to jobs on your behalf.** That boundary is the point, not a limitation.

---

## Setup — before you paste anything

1. **Claude Desktop app**, signed in.
2. **Indeed connector enabled** — this is what lets the loop actually search postings.
3. **Your resume uploaded as a PDF** — the loop matches against your real skills, not a description of them.
4. **A home for the spine file.** A file created inside one chat isn't automatically visible to tomorrow's scheduled run. Ask Claude where it will store `job-scout-progress.md`, and have it read the file back to prove it can.

> **If your app build doesn't offer scheduled tasks:** run the prompt on demand instead. Everything else works the same — you just become the heartbeat.

---

## The prompt

**Copy this whole block into Claude Desktop.**

```
I want to build a "Daily Job Scout" schedule.

THE BIG LOOP:

1. HEARTBEAT: Set this up as a recurring scheduled task that runs once a day at 9am PKT.

2. ONE BEAT: Each run, you should:
   - Search for new job postings matching my resume PDF on Indeed using the Indeed connector.
   - For any posting that looks like a plausible fit, pull the full job description before judging it — don't just go on the title.
   - Compare each promising posting against my actual skills and experience. Only shortlist ones that are a real match, not just a keyword match.
   - Check the spine file (see below) so you don't re-show me jobs I've already seen.

3. CHECKER: Before giving me the final shortlist, critically review your own shortlist with a separate subagent, as a separate step: for each job, ask "did I verify this actually matches their stated skills, or am I assuming from the title?" Drop anything that doesn't hold up, and tell me if you dropped something and why.

4. SPINE: Keep a running file called job-scout-progress.md that logs, for every job you've ever seen: job ID / title / company, the date you saw it, and your verdict (shortlisted / skipped / already applied). Read this file at the start of every beat, and update it at the end of every beat.

OUTPUT: At the end of each run, give me a short list (3-5 max) of new jobs worth applying to, with one sentence on why each one fits, and one sentence on anything you double-checked or rejected via the checker step.
```

**Then read the reply.** Two things to confirm before you walk away: that it actually created a scheduled task, and that `job-scout-progress.md` lives somewhere it can read again tomorrow. If it only *described* the loop, tell it to actually set the schedule.

**Don't wait until 9am to find out if it works.** Ask it to run one beat right now, and watch whether it really pulls full job descriptions or just shortlists from titles — that's the failure this loop is most likely to make.

**When you're done, shut it down on purpose.** Ask it to show you your scheduled tasks and pause the Daily Job Scout. Nobody should leave class with a daily job running that they've forgotten about.

---

## What goes wrong with loops

- **Silent failure.** It stops running and you never notice — a broken loop looks exactly like a quiet week.
- **Rubber-stamp checkers.** A checker that approves everything, every run, isn't checking.
- **Spine rot.** The memory file grows until reading it eats the whole run, or the format drifts and matching stops working.
- **Outward actions.** The moment a loop sends, posts, applies, or pays without you reading it first, the stakes change completely. Keep the first loop you own read-only.

---

## Resume line

> "Built autonomous agent loops — scheduled recurring runs with self-review and persistent state — converting a repetitive daily research task into a system that runs unattended and doesn't repeat itself."

---