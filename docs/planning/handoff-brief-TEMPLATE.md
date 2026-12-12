# [PROJECT NAME] -- Handoff brief

> **What this document is:** current state, the order of work and the single
> next step, under 150 lines. Overwritten at every closeout. Open items live
> in `docs/planning/backlog.md`, decisions in ADRs, narrative in session logs.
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

## Open <!-- required -->

Every open item is in `docs/planning/backlog.md`, with its **Waits on:**
line. A number that leaves this list goes on the Closed line;
`bin/scaffold-brief-check` fails a closeout that drops one any other way.

Closed this session: none.

## Order of work

[Numbered steps. Each says what it does and why it holds its place, then gives its launch command under its machine label, then what to type.]

## Single next step <!-- required -->

[The one next action, concrete enough to start cold.]

## Opening the next chat -- [project] session [NNN+1] <!-- required -->

**Route A -- Claude Code.** The launcher runs the opening in your terminal.
A blocked opening, or one that filed letters, stops with the lines to run;
run the launcher again after them. It opens on the first model that answers.
Go by its `good until` time. End with `/exit` after the closeout's commit.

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
