# "Request Watch" — Loop Engineering (Schedule / Routine)

## What this heartbeat is

This is a real **Routine** — the same feature `/schedule` creates and manages, the same one you'd see at `claude.ai/code/routines`. Laptop can be closed. It fires on a clock, not on an event.

This is also the FDE thread continuing. In the SDD session, you played the FDE who sat with Rosie and turned her rules into a spec. Real clients don't stop after the first build — they keep sending new requests. This loop is what an FDE would actually want running in the background: once a day, check for anything the client asked for, do the first draft of the work, and leave the final call to a human.

## The four parts of this loop

| Part          | What it is here                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HEARTBEAT** | A schedule — every morning at 9am, via `/schedule`. Nothing to install, no app, no workflow file.                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **ONE BEAT**  | Look for open issues labeled `client-request` with neither a `handled` nor a `needs-input` label. For each one, **make** the fix first: update `spec.md` (citing the exact line from the issue) and update the calculator code to match, committed to a `claude/` branch — no PR yet.                                                                                                                                                                                                                                                          |
| **CHECKER**   | A **separate step**, not the same pass that wrote the fix: it re-derives the actual numbers from `spec.md`'s acceptance criteria and the scenario in the issue, and confirms the new code really produces them. Only if this step confirms the fix does a PR to `main` get opened, with the verification written into the PR description. If it can't confirm — the numbers don't check out, or something's still ambiguous — no PR gets opened at all; it comments exactly what's unresolved on the issue instead, and applies `needs-input`. |
| **SPINE**     | Two labels, not a file: `handled` (done and verified) and `needs-input` (checker couldn't confirm it, parked for a human). GitHub's own issue state is the memory — each morning's run only looks at issues carrying neither, so nothing gets silently retried forever or processed twice.                                                                                                                                                                                                                                                     |

## The scenario

Rosie texts you a new rule: _"Can we add $10 for dogs marked as aggressive or reactive? Had a bad one last week."_ You (or Rosie, if she had GitHub access — in practice, you'd file this on her behalf) open it as a GitHub issue on her repo, labeled `client-request`. You don't do anything else. Tomorrow morning, it's handled.

## Why schedule instead of trigger, for this task

You could make this react the instant the issue is filed (that's the trigger heartbeat — a different lesson). Here, it deliberately waits for the clock instead. That's a real, defensible choice, not a lesser one: Rosie's requests aren't emergencies, so there's no reason to pay for an instant reaction. Batching them into one daily pass is cheaper, simpler to set up (no GitHub App to install, no workflow file to write), and just as useful for something that isn't urgent. The trade a schedule always makes: it's never late by more than a day, but it's also never faster than a day.

## Setup — before you paste anything

1. Rosie's project (from the SDD session), pushed to its own GitHub repo.
2. A **Claude Pro or Max plan**.
3. GitHub connected to your claude.ai account — **required if Rosie's repo is private** (public repos don't need this). The reason it's needed: the Routine runs on Anthropic's servers, not your laptop, so it needs its own proof it's allowed to read your code — your own local GitHub login doesn't carry over automatically. Three commands, run once, in this order:

   1. `winget install --id GitHub.cli` — installs GitHub's own command-line tool. **Run this in a plain terminal** (PowerShell or Command Prompt), not inside Claude Code. Open a fresh terminal afterward so it's recognized.
   2. `gh auth login` — logs that tool into your GitHub account. **Run this in Claude Code with a `!` in front** (`! gh auth login`), or in a plain terminal — either works. It opens a browser for you to approve; follow the prompts.
   3. `/web-setup` — hands that GitHub login over to your Claude account, so cloud Routines can use it too. **Run this inside Claude Code itself** — it's a Claude Code command, not a terminal one. Success looks like `Connected as <your-github-username>`.

   Do all three before you try `/schedule` below, or routine creation fails with a 403 ("You don't have access to a repository this routine uses") even though you can see the repo fine yourself.

4. Three labels created on the repo — the filter in the prompt below has nothing to match without them:
   1. On GitHub, open Rosie's repo.
   2. Click the **Issues** tab.
   3. Click **Labels** (top of the issue list, next to the search bar).
   4. Click **New label**.
   5. Name it `client-request`, pick any color, click **Create label**.
   6. Repeat steps 4-5 twice more for `handled` and `needs-input`.

## Create the routine

Open Claude Code inside Rosie's repo and run:

```
/schedule every morning at 9am, check this repo for open issues labeled
"client-request" that have neither a "handled" nor a "needs-input" label.
For each one: first update spec.md, citing the exact line from the issue
driving the change, and update the calculator code to match, committed to
a claude/ branch. Then, as a separate verification step, re-derive the
actual numbers spec.md's acceptance criteria and the issue's scenario
imply, and confirm the new code produces them. Only if that check passes,
open a PR to main with the verification written in the description,
comment a summary with a link on the issue, and add "handled". If the
check does not pass, or anything is still ambiguous, do not open a PR —
comment exactly what's unresolved on the issue instead, and add
"needs-input". Never merge anything yourself either way.
```

Claude will ask a couple of follow-up questions (which repo, confirm the timing) and then save the Routine to your account. Confirm it actually saved one — check `/schedule list`, or look at `claude.ai/code/routines`.

## Prove it before you trust it

A 9am schedule is slow to prove — you can't sit and watch tomorrow morning arrive. So rehearse it first, the same rule as every other unattended loop in this course. Do this only after the routine above already exists — there's nothing to fire it against otherwise.

1. **File a real test issue.**
   1. On GitHub, open Rosie's repo.
   2. Click the **Issues** tab, then **New issue**.
   3. Title: `Add aggressive-dog surcharge`.
   4. Body: `Can we add a $10 surcharge whenever at least one dog in the booking is marked aggressive or reactive? It's a flat $10 per booking no matter how many aggressive dogs are in it, not per dog — and it doesn't double on holidays, it just gets added on top after the holiday doubling. Had a bad one last week.`
   5. On the right-hand sidebar, click the gear icon next to **Labels**, select `client-request`.
   6. Click **Submit new issue**.
2. Fire a one-off right now instead of waiting: `/schedule run request watch now` (or `/schedule in 2 minutes, ...` if you want to watch it as a fresh countdown). One-offs don't count against the daily cap.
3. Watch the run. A PR should appear with a new functional requirement in `spec.md`, a matching code change, the checker's verification written into the PR description, a comment on the issue, and the `handled` label applied.

   :::note[Why the body spells out both edge cases]
   The first time this test was actually run, a shorter version of this request ("$10 for aggressive dogs") correctly landed in `needs-input` instead — the checker caught that "per dog vs. per booking" and "does it double on holidays" were both genuinely unstated. That's the checker working exactly as designed, and it's worth telling students as a real, unscripted proof of the SDD lesson: a request looks clear until you try to build it. But for this specific walkthrough step, the request now answers both questions up front, on purpose, so this run is the predictable "watch it succeed" moment — step 4 below is where you deliberately show the other path.
   :::

4. Then try the failure path once, on purpose: file a second test issue the same way, but with something genuinely unresolved (e.g. `Add a rush fee, but I'm not sure if it should apply to same-day bookings too`), labeled `client-request`. Fire a one-off again. This time, no PR should appear at all — just a comment naming exactly what's unclear, and `needs-input` applied instead of `handled`. If you see a PR here, the checker isn't actually gating anything, and the prompt needs tightening.
5. Only once both paths look right do you leave the 9am schedule running unattended.

## What happens when it runs

1. At 9am, Anthropic's servers wake a fresh Claude Code session — nothing of yours has to be on.
2. It clones the repo, reads the open issues, and filters for `client-request` with neither `handled` nor `needs-input`.
3. For each match, it **makes** the fix first: edits `spec.md` and the code, commits to a `claude/`-branch. No PR yet.
4. It then **checks** its own work as a separate step — re-derives the numbers the spec and the issue imply, and confirms the code actually produces them.
5. Only on a pass does a PR appear, with the verification written into it, a comment on the issue, and `handled` applied. On a fail, no PR — just a comment naming what's unresolved, and `needs-input` applied instead.
6. The session ends. Tomorrow's run starts completely fresh — it has no memory of today except what's now sitting in the repo: the new spec line, the code diff (if any), and the label.
7. If a PR exists, you read it. You merge it, or you don't.

## Gotchas

- **Forgetting the labels exist is the most common failure.** No `client-request` label on the repo means the filter matches nothing, every single day, silently.
- **A PR appearing means something now, not just "it ran."** Because the checker gates it, a PR existing is itself a claim: the numbers were re-derived and confirmed. Don't undo that guarantee by skipping the check-your-own-work step when you adapt this prompt.
- **`needs-input` is a parking lot, not a failure state.** An issue sitting there isn't broken — it's waiting for a human to add the missing detail (e.g. edit the issue to say whether the rush fee stacks with same-day). Once you do, remove `needs-input` and it's picked up again next run.
- **It will never merge on its own**, by design. The merge is the one step a human does on purpose, after reading the diff.
- **A quiet day is not a broken loop.** If no new, unlabeled `client-request` issues exist, the run does nothing and reports nothing worth surfacing — that's correct behaviour, not a failure to debug.
- **Daily cap.** Routines have a limited number of runs per account per day (check `claude.ai/settings/usage` for your current number — it changes). One run a day for this is nowhere close to it, but a habit of firing extra one-offs while testing does count, except the true one-off "fire now" runs, which don't.
- **Two requests filed the same day get handled together in one run**, not two — the schedule doesn't care how many are waiting, only that it's 9am.

## Why this is FDE work, concretely

A real FDE doesn't sit refreshing a client's inbox all day. They build a system that checks in on a sane cadence, does the mechanical first draft of the work, and surfaces only what actually needs a human decision. This Routine is that discipline, running for real: Rosie's request becomes a spec update and a proposed code change by the time you check your email — and the one thing it never does on its own is the one thing that actually matters, which is deciding what ships.

## Resume line

> "Built a scheduled Routine that turns a client's incoming requests into spec updates and proposed code changes automatically, with a human-reviewed merge gate — the same discipline used in production forward-deployed engineering work."