# [PROJECT NAME] -- Handoff brief

> **What this document is:** current state, pasted into a fresh session to
> resume with full context. Overwritten at every closeout, never accumulated.
> Replace every bracketed placeholder; `bin/scaffold-brief-check` must exit 0
> before the brief is committed.

**Written:** [YYYY-MM-DD], end of [project] session [NNN] <!-- required -->

**Stamped:** [short-sha] ([YYYY-MM-DD]) <!-- required -->

## Objective, quoted verbatim from master-plan.md <!-- required -->

> **OBJECTIVE:** [the OBJECTIVE paragraph from docs/planning/master-plan.md, copied verbatim]

This brief quotes; it never paraphrases. `bin/scaffold-brief-check` fails the
brief commit if this paragraph drifts from `docs/planning/master-plan.md`.

## Where things stand

Read from the repo, not asserted.

| Repo | Version | State |
|---|---|---|
| [repo] | [VERSION] | [last commit and what it holds] |

## What was settled

- [A decision made this session that should not be reopened without new information.]

## Open <!-- required -->

Item numbers are kept stable across sessions. A number leaves this list only
on the Closed line, and `bin/scaffold-brief-check` fails a closeout that drops
one any other way.

Closed this session: <numbers>, or none.

1. **[An open item.]** **Waits on:** [what resolves it].

## Single next step <!-- required -->

[The one next action, concrete enough to start cold.]

## Opening the next chat -- [project] session [NNN+1] <!-- required -->

**Route A -- Claude Code.** The launcher refuses a tree with uncommitted
changes (commit first), probes the project's model order (printed as
`order:`), one short turn each, and opens the session on the first that
answers; with none it exits 75 and the work waits. The screen shows the
probes, the model opened, the record's path, then the banner and an
empty prompt; the opening hook's output goes into the session, not onto
the screen. The gate refuses with a reason while the opening is blocked:
fix the cause in your terminal, `/exit`, and start again. End with
`/exit` after the closeout's last commit; the launcher then prints the
models that answered, from the transcript.

In your terminal:

    cd ~/[project] && bin/scaffold-launch

Type `start`.

**Route B -- a claude.ai chat.**

**Project:** [project]
**Session:** [NNN+1]

**1.** Print the three profiles and their digest:

    cd ~/[project] && if GIT_TERMINAL_PROMPT=0 GIT_SSH_COMMAND='ssh -o BatchMode=yes' timeout -k 5 120 git pull </dev/null; then cat PROJECT-INSTRUCTIONS.md OPERATOR-PROFILE.md PROJECT-PROFILE.md && printf '\ninstructions-digest: %s\n' "$(cat PROJECT-INSTRUCTIONS.md OPERATOR-PROFILE.md PROJECT-PROFILE.md | sha256sum | cut -d' ' -f1)"; else rc=$?; echo "pull exit: $rc (124 is a timeout, 137 a kill after it) -- stopped"; (exit "$rc"); fi

**2.** Paste that output into the **Instructions field**, replacing what is
there.

**3.** Print this brief and a fresh digest:

    cd ~/[project] && cat docs/planning/handoff-brief.md && cat PROJECT-INSTRUCTIONS.md OPERATOR-PROFILE.md PROJECT-PROFILE.md | sha256sum | cut -d' ' -f1

**4.** Open a new chat in the project. Paste that output as the **first chat
message**, followed by:

    Session [NNN+1]. Before anything else: echo the last line of the
    Instructions field verbatim -- the instructions-digest line -- and compare
    it to the digest above. Report both. A mismatch, or a missing digest line,
    stops the session: the Instructions field is stale.
