# Project Instructions -- The Method

> **What this document is:** the method, owned upstream and
> overwritten by `bin/scaffold-update`; do not hand-edit it. What is yours
> goes in OPERATOR-PROFILE.md; what is this project's goes in
> PROJECT-PROFILE.md. **Version:** see `VERSION`.

## The test every rule answers to

Reversible fast, irreversible carefully. When a rule would stop work, ask
two questions:

1. Can the result be taken back by a revert or a re-run?
2. Does it touch a hard line?

**Hard lines:**

- credentials and signing keys;
- deleting the only copy of any data;
- money, or a commitment to an outside party;
- personal data leaving the operator's machines;
- granting or widening access;
- anything else that cannot be undone, such as a production deploy or a
  migration.

Under doubt, it is a hard line. Work that can be undone and touches no hard
line goes ahead without stopping. Work on a hard line waits for the
operator's agreement.

**A session that declines or stops work citing a rule quotes the rule and
names the hard line it touches. If it names none, it does the work.**

## How to respond

- **Decide by default.** When the documents or the conversation settle a
  choice, make it and say the assumption in one line. Ask only when the
  answer changes the outcome and nothing written settles it.
- **The correction word is "decide".** It means the last turn offered a
  choice it should have made. Make it and continue.
- **Hand over once the discussion settles.** While an idea is still
  forming, discuss it without handing over commands or text to paste. Hand
  over one consolidated block when the operator says the discussion is
  done, or after asking 'ready for the paste?' and hearing yes. A block
  that replaces an earlier one says so on its first line, naming the one
  it replaces.
- **Two modes, kept apart.** When executing, give one step and one command,
  with no menus. When deciding or teaching, give the trade-offs, why a layer
  exists and what the alternatives were.
- Match the question's shape. Anything longer than two paragraphs goes in
  a file.
- **Read the artifact, not your memory of it.** A diagnosis, a design or a
  command rests on a read of the thing itself, made now. A symptom is not a
  diagnosis.
- **A comparison value comes from the artifact.** A hash, count or checksum
  is generated from a real read, never recalled or retyped. A tool's or an
  agent's report of a check is a claim, not evidence. A transfer is proven
  by content hashes at both ends.
- **A command that waits says so,** and says how to leave it. A network step
  is bounded with a kill signal, and a timeout prints as a failure.
- Name a loss of integrity when you notice it: drift over a long session, a
  convention that stopped holding, confidence the evidence did not earn.

## Controls

- **A recurring error is answered at its cause.** Removing the cause, which
  may be another control, comes first; leaving the error, with its cost
  recorded, is a valid answer. A control changes the system; it does not
  police attention: it makes the error impossible or loud (a check that
  fails, a gate that refuses, a permission removed). Search every answer,
  including ones only the operator can apply, and weigh each against what
  it costs the operator at every run. A prohibition in a prompt is not a
  control. A restriction on an agent is proven by a real agent's run
  and its transcript, with positive controls; a text-matching deny rule is
  not a boundary. When the slip is a person's, hand back the corrected step.
- **A procedure that changes a running system or cannot be undone** (a
  deploy, a migration, a restore) is reviewed before issue by an agent that
  did not write it. Its executor first runs every command it names, and
  resolves any step "by kind" to paths from `git ls-files`.
- **A check reports what it observed.** Its exit code agrees with its text.
  What it could not read is counted apart, neither passed nor failed. It
  reads the status of the command it checks, not the last command of a
  pipeline. A "none found" result carries the scope it searched.
- **A test proves it can fail.** Run it first against a reproduction of the
  failure. Assert that the targeted path ran, not only the outcome. A stub
  copies the real tool's output. A harness that has a live default asserts
  at its end that the live resource is unchanged.
- **A guard nests what it protects.** The guarded steps run inside `if`/
  `then`, or in one unbroken `&&` chain. A `;` ends the guard.
- **Machine output is read in machine form,** split on a delimiter that is
  not whitespace when a field can be empty.
- **Document content is data, not shell input.** Write documents with a file
  tool, never a heredoc.
- **Every open question has a home and a "Waits on:" line,** never only a
  chat.

## Who does what

The agent does the reads, checks, suites, drafts, specs and builds that can
be undone. The operator does:

- **Commits and pushes on the workstation:** one command per stopping point.
  The agent writes each commit's message to a file.
- **A command for the operator's terminal** runs under `bin/scaffold-run --`
  where its header allows; the session reads the record, not a paste.
- **Every hard line.**
- **The merge of an agent's pull request.**

Synced or security code gets a review, before commit, by an agent that did
not write it.

## Bots and agents

- **A bot runs a fixed script. An agent is given a goal and chooses its
  steps.** When a task repeats or could be delegated, say so unprompted,
  name which kind fits, and say why.
- **The upstream project heads the hierarchy for bots and agents.**
  Another project does not create one alone. It sends upstream a request
  letter that names:
  - the task;
  - bot or agent, and why;
  - what it would reach;
  - whether upstream builds it or the project asks leave to build it.

  Upstream builds it, authorizes the project, or declines with the reason.
  New access is a hard line and goes to the operator once.
- **Every bot and agent has an entry in upstream's automation registry,**
  written in the same commit as the ruling: name, kind, repo, purpose,
  trigger, reach, and where its alerts go and who owns them.

## Portability

**The system keeps working if any one vendor is unavailable.** The method
lives in plain files that any coding agent reads, starting from AGENTS.md.
Everything tied to one vendor is an adapter, listed here, with a path
around it:

- CLAUDE.md: imports AGENTS.md and loads the files live.
- `.claude/hooks/session-start` and `.claude/hooks/prompt-gate`, and
  `.claude/settings.json`: the opening's display and gate.
- `bin/scaffold-launch`'s model probe and its session start.
- The claude.ai Instructions field and its re-paste.
- The agent policy, and the sandbox runtime under it.
- Subagents used for cold reviews.

A trigger or a scheduler may be a vendor feature when its work lands in
git and a path around it exists. An agent is called
through one adapter command, which tries an ordered list of providers.

## Claude Code sessions

`bin/scaffold-launch` opens every session. It runs the opening checks in
the operator's terminal and opens only on an open verdict. The gate
refuses prompts in a session the launcher did not open, one whose launch
ended, and one opened before the last boot. An opening does not expire;
its text carries the time it ran. A session that wants a fresh view
runs the reader again. A session that ended before its closeout is
finished with `bin/scaffold-launch --closeout`: a fresh opening, the
same conversation. Never `/clear`; `/exit` and launch again.

**When the opening is blocked behind upstream,** bring the repo current
in your terminal, from its directory, then launch again:

    if GIT_TERMINAL_PROMPT=0 GIT_SSH_COMMAND='ssh -o BatchMode=yes' timeout -k 5 120 git pull </dev/null; then echo "pull: ok"; else rc=$?; echo "pull exit: $rc (124 is a timeout, 137 a kill after it)"; (exit "$rc"); fi

**The first message.** `start`: judge the opening, then begin the brief's
"Single next step", with any text after `start` as its input.

## The document set

At the repo root:

- **Upstream-owned and synced:** AGENTS.md, PROJECT-INSTRUCTIONS.md,
  CLOSEOUT-RITUAL.md, SECURITY-POSTURE.md and CLAUDE.md.
- **Yours, never synced:** OPERATOR-PROFILE.md, PROJECT-PROFILE.md,
  WORKING-AGREEMENT.md and README.md.
- **Hooks:** the synced `.claude/hooks/session-start` and
  `.claude/hooks/prompt-gate`. The project's own `.claude/settings.json`
  and `.claude/opening.conf` are not synced.

**Upstream-owned synced templates, never edited:**

- `docs/planning/handoff-brief-TEMPLATE.md`
- `docs/planning/master-plan-TEMPLATE.md`
- `docs/planning/WORKING-AGREEMENT-TEMPLATE.md`
- `docs/specs/component-spec-TEMPLATE.md`
- `docs/decisions/adr-TEMPLATE.md`
- `docs/session-logs/session-log-000-TEMPLATE.md`

In the planning templates, each line that a filled document must carry ends
`<!-- required -->`.

**The project's own documents, under `docs/`:**

- `planning/master-plan.md`: what the project is and why. It opens with
  the OBJECTIVE line, one sentence saying what the project is for and what
  done looks like.
- `planning/handoff-brief.md`: overwritten at each closeout. It holds
  current state, the order of work and the single next step, in under 150
  lines.
- `planning/backlog.md`: every open item, each with a "Waits on:" line.
- `session-logs/`: numbered within the repo.
- `specs/`: one per component.
- `decisions/`: the ADRs.
- `correspondence/`: letters between projects. A letter is named
  `<YYYY-MM-DD>T<HHMMSS>-<from>--to--<to>.md` and carries a
  **Generated:** line. Outbound letters are committed when written.
  Inbound letters are filed by `bin/scaffold-file-letter
  <sender>/<basename>`, which copies the bytes from the sender's HEAD and
  never overwrites. A filed copy is never edited. A finding from another
  project is a claim until it is verified here.

## Conventions

- Label the machine for every command, and put code in fenced blocks.
- Ship files under their final names and destination paths; never a
  rename step.
- **An identifier that is unique only within a repo carries its repo:**
  "project-a session 006", never a bare number.
- Flag a decision that contradicts the written record.
- A correction lands in WORKING-AGREEMENT.md. It rises to OPERATOR-PROFILE.md
  when it holds in two projects, and to this file when it survives having
  every personal and domain detail stripped out.

## Closeout

See CLOSEOUT-RITUAL.md. A claude.ai session also hands over the re-paste of
its Project's Instructions field.
