# Changelog

Versions are stamped in `VERSION`. Downstream projects check with
`bin/scaffold-update --check` and pull with `bin/scaffold-update`.

Each entry names the rule **and the cost that produced it**. A rule without its
cost gets deleted later by someone who doesn't know why it's there.

## 1.24.0

**Upgrade note:** `/exit` every open session in the repo first, then
`bin/scaffold-update` in your own terminal, commit, then launch. Synced
files changed: `bin/scaffold-launch`, `bin/scaffold-agent`. No hook and
no document of the method changed, so no Instructions field wants a
re-paste for this release. A session opened before the sync keeps the
level it was opened with. After the sync a level given as a variable on
the launch command no longer reaches the session: give it as
`bin/scaffold-launch --effort <level>`. A launch record written before
this release is read as before; whatever reads records meets the new
lines listed below.

**Every session runs at one effort level, and its record says what
ran.** Ruled by the operator: diligence outranks speed. Designed in
scaffolding 073, built in 074 (`docs/specs/scaffold-launch-effort.md`).

- **`bin/scaffold-launch` starts every session at `xhigh`,** in every
  repo and for every kind of session, a closeout included.
  `--effort <level>` gives another level for one launch: `low`,
  `medium`, `high`, `xhigh` or `max`. The level is set by
  `CLAUDE_CODE_EFFORT_LEVEL` for the session's command alone. Read by
  runs on Claude Code 2.1.330: the variable outranks a `--effort` flag,
  and it reaches a subagent on another model, which the flag does not.
  So `--effort` after `--` is refused, with the launcher's own option
  named. By the vendor's documents the variable also overrides
  `/effort` inside the session; that is not yet read by a run.
  `CLAUDE_CODE_SUBAGENT_EFFORT` is removed from the session's
  environment, so nothing the terminal holds sets a second level.
- **Fast mode is disabled in every launched session,** by
  `CLAUDE_CODE_DISABLE_FAST_MODE=1`: on a subscription fast mode bills
  usage credits. `--fast-mode` after `--` is refused; it is an option
  the 2.1.330 binary hides from its help text. The variable's effect
  is read in the binary's text and not yet by a run; the record's
  `fast-mode:` line says what was set, and its `ran-speed:` lines what
  speed each line ran at.
- **A probe is started without the two effort variables,** so a level
  in the terminal's environment does not outrank the probe's own
  `--effort low`.
- **The launch record gains lines.** Before the session, after
  `order:`:

      effort: <level> <default|option> CLAUDE_CODE_EFFORT_LEVEL
      fast-mode: disabled CLAUDE_CODE_DISABLE_FAST_MODE=1

  After it, from the session's own transcripts:

      ran-effort: <model> <level> <count>        (one line for each pair; the model is - where a line has none)
      ran-effort: <count> without effort          (lines that name no level)
      ran-effort-turn: <model> <level or -> <per-turn level> <count>
      ran-speed: <speed> <count>
      ran-speed: <count> without speed
      ran-subagents-effort: <model> <level> <count>
      ran-subagents-effort: <count> without effort
      ran-closeout: the transcript repeats the conversation of <id>; the ran lines count its turns too   (a closeout only)
      effort-check: same | differs: asked <level>; ran <pairs>[; per-turn <pairs>] | not read: <why>

  The `ran:` lines keep their form, and `ran-source:` is still the last
  line. `ran-effort-turn:` counts a line whose `perTurnEffort` is
  another level than its `effort`, or, where the line has no `effort`,
  another level than the one asked. `effort-check:` is printed in the
  terminal too. It reads the main session only: `same` when at least
  one line names a level on `effort` and every level named, on either
  field, is the level asked; `not read` when the transcript is absent,
  unreadable or names none on `effort`, never `same`. A value is cleaned and
  cut as a model's name is; on these lines a space inside a value is
  written `_`, so the fields never shift.
- **The transcript read replaces two more code points,** U+2028 and
  U+2029, the line and paragraph separators, in every value it carries
  into the record: some readers split a text at them.
- **A difference is loud and changes no exit.** A model that lacks a
  level runs the highest it has at or below it, so on a fallback model
  a `differs` line can be correct.
- **`bin/scaffold-agent` runs a claude entry at the same level,** by the
  same two variables, whatever the caller's environment holds, and takes
  `--effort <level>` too: a cold review runs at the level of the work it
  reads. Its probe is started without the two effort variables.
  Standard error names the level asked and, after a run that ended
  well, one `effort-check:` line. The level that ran is read only from
  a `--transcript`, and the real streams read for this carry a speed
  and no level, so today that check says `not read`.

**What this accepts.** Each turn is slower and spends more of the plan's
usage than at the vendor's default, so exit 75 (no model available) can
come sooner in a heavy week. `max` is not the default: the vendor's own
page says to test it before adopting it broadly, and no such test has
been made. The level that ran is the session's own claim: it is read
from transcript fields the vendor does not document, and a version that
drops them gives `effort-check: not read`. A closeout of a session that
ran at another level reads `differs`, for the old turns its transcript
repeats. **Not covered:** other options and variables that, by their
names, set how much a session thinks. `--thinking` and
`--max-thinking-tokens` pass after `--`, and
`CLAUDE_CODE_DISABLE_THINKING`, `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING`
and `MAX_THINKING_TOKENS` reach a session from the terminal's
environment. What each does is unread, and no record line names them.

*Cost: every session in every repo ran at a level nobody had chosen,
`medium` on the current model by its own transcripts, and no record
said so; the sessions that built and reviewed the method's own security
code were among them.*

## 1.23.0

**Upgrade note:** `/exit` every open session in the repo first, then
`bin/scaffold-update` in your own terminal (a session cannot write the
gate), commit, then launch. **Re-paste the Instructions field** of each
claude.ai Project: `PROJECT-INSTRUCTIONS.md` changed, and
`OPERATOR-PROFILE.md` with it (each downstream copy wants
`bin/scaffold-profile-sync <its directory>`, run from upstream). Synced
files changed: `.claude/hooks/prompt-gate`, `bin/scaffold-launch`,
`bin/scaffold-run`, `PROJECT-INSTRUCTIONS.md`,
`docs/planning/handoff-brief-TEMPLATE.md`. `bin/scaffold-agent` is
unchanged, byte for byte. A brief written from the old template still
says "Go by its `good until` time"; there is none to go by. A launch
record written before this release is read as before; an old closeout
record that carries `bound-seconds: 3600` is still held to its hour.

**An opening does not expire.** Ruled by the operator on
`docs/planning/controls-review-070.md`; built in scaffolding 071
(`docs/specs/opening-before-the-session.md`, section 16; ADR-012's and
ADR-014's amendments).

- **The gate's 8-hour bound is gone,** with everything built to soften
  it: the gate's last-hour warning; the launcher's two desktop timers;
  the `good until` line in the opening, the record and the terminal; the
  closeout's one hour and its ten-minute warning; `bin/scaffold-run`'s
  `good until` and `PAST THE BOUND` lines.
- **Kept, every refusal that is not about a session's age:** no launch
  record, an ended launch, an opening from before the last boot, a
  record dated ahead of the clock, an opening that is not open, and
  `onFailure: block`. A wrapped command's record still names a bound of
  its own (`bound-seconds:`, 8 hours at most) and is refused past it.
- **`bin/scaffold-launch --closeout` stays, without its hour.** It is the
  way back into a conversation whose launch ended before its closeout: a
  closed tab, a crash, a restart. The session it opens is an ordinary
  one. Exit 66 is unchanged.
- **The launcher commits the inbound letters it files,** and **exit 77 is
  gone.** After `bin/scaffold-file-letter` returns, the launcher reads
  each filed file's sha256 from disk, compares it with the hash the tool
  printed (the bytes at the sender's `HEAD`), stages that one path, and
  makes one commit limited to those paths, `file N inbound letters`,
  signed as the repo's git settings say. The opening then goes on to its
  verdict. A link that fails blocks the opening at exit 76 with the lines
  to run by hand. Letters filed beside one that was refused are committed
  too, and the refusal still blocks. The record gains one line,
  `letters-commit: <commit or ->`. The commit is local until the next
  push, so a sweep from another repo reads this one as ahead by one.
- **The method's text:** "Claude Code sessions" says an opening does not
  expire and that a session wanting a fresh view runs the reader again;
  the first bullet of "Controls" now puts removing the cause first and
  allows leaving an error with its cost recorded.

**What this accepts, with no new mechanism.** A session can run for days
on one sweep. A record left by a launcher that was killed outright passes
a plain resume until the next boot, not for 8 hours (backlog item 243
stays open). Nothing forces a closeout.

*Cost: the bound answered a predicted problem, a session acting on a
stale opening, of which the record holds no instance. The review counts
nine launches cut before their closeout and names eight (two upstream
and six in two downstream projects), each one waiting on the operator
when the bound passed, and six further controls
existed only to soften it. Exit 77 stopped two launches in one evening
(2026-12-29), and a filed letter whose commit was never made sat
untracked until a later launch's commit (`04d715b`).*

## 1.22.0

**Upgrade note:** `bin/scaffold-update`, commit, then launch. No
re-paste: no instruction file changed. Synced file changed:
`bin/scaffold-agent`, and nothing else. On a machine with no gate in
its managed settings (every machine today) no call goes through the
launcher, **but three things change for every caller:** a `claude`
that times out, is not logged in, or prints anything but an answer or
an HTTP error now stops the walk with exit 76 instead of falling to the
next entry; `claude`'s run asks for JSON, not text; and `jq` is
required when the order names `claude`. **Until every copy of
`bin/scaffold-agent` on a machine is at this release, install neither
`codex` nor `gemini` there.** The adapter's exit 76 and its `--wrap`
are new.

**A `claude` entry that a gate on the machine refused stops the
adapter's walk, exit 76; from a terminal the adapter then asks again
through `bin/scaffold-launch --wrap`** (backlog item 240;
`docs/specs/automation.md`, 4.1 item 5a).

- A probe that comes back with no error, no API status and no model's
  usage was stopped on the machine before any model was asked. It is
  printed `REFUSED`, not `UNAVAILABLE`, and no later entry in the order
  is tried, `claude` or not.
- Outside a session, with the launcher beside it, the adapter repeats a
  refused probe (never an unread one) as `scaffold-launch --wrap scaffold-agent -- claude
  ...` and makes every later `claude` call of that run the same way,
  each under a record of its own, good for the call's bound and 30
  seconds. A wrapped call's prompt is on standard input. Refused again,
  or stopped by the launcher itself, the entry is `REFUSED`. Inside a
  session the launcher does not run, and the message says to run the
  adapter from the operator's terminal. `--wrap` goes through the
  launcher from the first probe.
- **A `claude` entry is unavailable on positive evidence only:** no
  executable, or an API error with its HTTP status (a 429, a 401). Any
  other answer that is not an answer, no answer within the bound
  included, is `UNREAD`, and the walk stops there too, exit 76: a gate
  that stalls looks the same as a slow model. A launcher that did not
  start the command refused it, whatever its exit.
- **The run is held as the probe is.** `claude`'s output is always JSON
  now, with or without `--transcript`. A result with no error and no
  model's usage, or a launcher that did not start the command, is
  `REFUSED at the run`, exit 76, and nothing it printed is given as the
  answer. A launcher that started the run and did not end with its exit
  is a failed run, exit 70, and the message says files may have
  changed.
- **`jq` is required when the order names `claude`,** exit 69 before
  any call.

*Cost: under a managed gate the adapter's `claude` probe read as a
provider that was away, and in read mode the prompt would have gone to
the first of `codex` and `gemini` installed and answering: a vendor
nobody chose, with whatever the prompt carried. A downstream cold review
found it by reading the walk; our own release notice had said the
adapter "is refused". Neither tool was installed, so nothing left the
machine. The release's first cold review then found four more ways out
in the first fix: a stalled launcher read as a timeout; four answer
shapes nobody had read; a refused run's text printed as the answer;
and no `jq`. Its second found a fifth: a gate that stalls past the
probe's bound read as a provider that is away.*

**For a caller of `--wrap` that passes its prompt as an argument:** the
launcher reads that argument like any other word, and refuses one that
begins with a dash and a letter or is a session's word (exit 64). Give
the prompt on standard input. The launcher is unchanged; the spec's
15.6 says so from this release.

## 1.21.0

**Upgrade note:** `bin/scaffold-update`, commit, then launch. No
re-paste: no instruction file changed. Synced files changed:
`bin/scaffold-launch`, `bin/scaffold-update`,
`.claude/hooks/session-start`. On a machine with no managed settings
directory (every machine today) a launch gains one line, `== managed:
none`, and its record a `managed:` line. **A project whose
`.claude/opening.conf` declares a check and whose launches carry
`--allow-dirty`:** that check now runs at every launch where its own
file equals `HEAD`'s, and its `check-blocks` exits block.

**Three changes to the launcher for a machine whose gate is in Claude
Code's managed settings** (backlog items 164, 232 and 231;
`docs/specs/opening-before-the-session.md`, section 15):

- **A declared check runs at a tree that is not clean** when the
  check's own file is a regular, executable file whose bytes equal
  `HEAD`'s. Its listed exits block as at a clean tree. The opening and
  the record say that only that file is vouched for. An edited check is
  still not run, and the opening says which it was.
- **The managed directory is read against a manifest** at every launch
  and every wrapped command, before the opening: each file's sha256,
  mode and owner, each directory's mode and owner, and nothing unlisted.
  A difference is exit 76. A managed `session-start` or `prompt-gate`
  that differs from the repository's own at `HEAD` is a finding that
  names both, and does not block.
- **`bin/scaffold-launch --wrap <caller> -- <command>`** runs one
  command that starts a session of its own under a launch record: no
  opening and no probe; `--session-id <id>` after the command's first
  word, which must be an executable file; the record good for an hour,
  or `--wrap-bound`'s seconds, and removed when the command returns;
  the command's standard output untouched and its exit kept.
  `session-start` names such a session for what it is. It is for a
  caller's command, not for a working session. **Left open:** a
  launcher killed outright (a caller's `timeout -k` on a command that
  ignores TERM) leaves its record standing, for its bound at most or
  until the next launcher start, while the command runs on.

*Cost: a downstream project's amendment for its managed gate was
reviewed twice and could not be put for agreement: under the gate every
cold review, the agent adapter and the policy suite's real-agent runs
would have been refused; a blocking check could not run in a repository
whose tree is never clean; and nothing read whether the root-owned
copies were the ones installed.*

**`bin/scaffold-update --help` prints the usage and changes nothing;
an unknown argument is exit 64 before anything is fetched** (backlog
item 238). Until now every argument but `--check` ran a full update.
*Cost: a session ran `--help` to read the usage and the tool attempted
a real update; only its sandbox's network refusal stopped it.*

**The spec's managed hook registration is given in exec form**
(`/usr/bin/env` with `args`; backlog item 233). In the shell form given
before, the session's `PATH` chose which `env` ran. *Cost: none yet;
found by a downstream read of the hooks page before the form was
installed.*

## 1.20.0

**Upgrade note:** `bin/scaffold-update`, commit, then launch. **Re-paste
the Instructions field:** `PROJECT-INSTRUCTIONS.md` changed ("Claude
Code sessions"). Synced files changed: `bin/scaffold-launch`,
`bin/scaffold-run`, `.claude/hooks/prompt-gate`,
`PROJECT-INSTRUCTIONS.md`. A session open across the update goes on
under the new gate: a record with no `bound-seconds:` line is read as
before. The launcher's exit 66 is new.

**The 8-hour bound warns without a prompt, and a session it cut can be
finished** (backlog item 166; `docs/specs/opening-before-the-session.md`,
section 14). Three controls:

- **Two timers.** At launch `bin/scaffold-launch` sets two transient
  timers in the user's systemd, an hour before the bound and at it; each
  sends a desktop notification that stays until dismissed. They are
  stopped when the session ends. Where `systemd-run`, `systemctl` or
  `notify-send` is missing, or a timer cannot be set, the launcher says
  so, writes a `timer:` line in the record and opens the session all the
  same.
- **`bin/scaffold-run` names the bound** of the session that handed its
  command over: good until when, or `PAST THE BOUND`, said again at the
  end. It never refuses and never changes the exit.
- **`bin/scaffold-launch --closeout`.** After `/exit`, it runs a fresh
  opening and resumes the cut session's conversation as a fork under a
  new session id and a one-hour bound (`bound-seconds: 3600` in its
  record; the gate's new rule 7a). A closeout is not closed out again; a
  session that has not ended is refused.

*Cost: four closeouts lost (scaffolding 056; three sessions of a
downstream project).
The gate's only warning rode on a prompt in the session's last hour, and
none of the four sessions received one: a session idle before its last
hour, a run waiting at a question, a hand-over run two hours past the
bound with the operator away, and a wait on a background task. Each
then met the refusal with its closeout unwritten, and the conversation
could not be carried into a new launch. A fifth came during the build:
scaffolding 066's first launch, under 1.19.6's launcher, passed its
bound waiting at an interrupted approval.* The alternatives weighed and
not taken: the bound in the terminal's title (seen only while that
window is in view); a longer bound (the opening it vouches for is then
staler); `bin/scaffold-run` refusing past the bound (the command may be
the one that closes the work out); resuming under the old session id
(its ended record would have to be rewritten, and an ended record stays
ended).

**The gate's rule 7a: a record can shorten its bound and cannot lengthen
it.** One line `bound-seconds: <digits>`, no greater than 28,800; two
such lines or any other value refuse. Rule 7, the 8 hours, is unchanged
and comes first. Read by the cold review: 2,862 records through the old
gate and the new, and none passes the new that the old refused.

**From the cold review, applied before this release.** A closeout
requires the old session to have ended: the bound stops a session's
prompts, not a turn already running. A closeout whose session never
started is retried on the session it named. A timer recorded as not set
is stopped at the end all the same. `tests/test-run` case 11 no longer
depends on the machine's uptime, and a nested mutant run of
`tests/test-launch` no longer calls the outer run's stub.

*Read before the push:* a launch's timers listed and stopped (L8), and
a real closeout launch, the first run of the interactive fork (L9).
*Left open:* a real last hour's notification seen (L10); a closeout's
`ran:` counts include the session it closes out and do not say so.

## 1.19.6

**Upgrade note:** `bin/scaffold-update`, commit. No re-paste: no
instruction file changed. One synced file changed,
`CLOSEOUT-RITUAL.md`.

**A project created during a session has a current brief and an opening
block before the session ends; anything more goes to it as a founding
letter** (`CLOSEOUT-RITUAL.md`, step 7; backlog item 217). Where the
creating tool wrote the brief it stands; where nothing did, the session
writes it. The letter is written and committed in the founding repo
before the new project's first launch, and that project's entry in the
order of work names it in the text to type after `start`. Where a
session may write only in its own repo, the letter is the whole route. *Cost: the step asked the founding session to bring the
new project's brief current itself. On a machine whose agent policy
keeps a session's writes inside its own repo, three writes were
refused; the input went by letter, and the ritual still named the
refused route.* The alternative weighed and not taken: the founding
tool taking the letter as an argument. It would make a second way to
file a letter beside `bin/scaffold-file-letter`, and a founding letter
is often written after the founding, from what the founding showed.

**Upstream only, not synced: `bin/scaffold-init` writes a `.gitignore`**
(backlog item 216) naming Claude Code's local settings file and the
eleven empty placeholders an agent sandbox mounts at the root of a
session's tree. *Cost: a project born of init had no ignore file, so
its first `git add -A` in or beside a sandboxed session would stage
eleven empty files, `.mcp.json` and `.gitmodules` among them; the first
project founded this way was asked to write its own by letter.*
`tests/test-scaffold-init-opening` case 20 failed on the old init,
passes on the new one, and its mutant (the heredoc deleted: the old
init but for a blank line) is killed on the assertions that name the
file and the placeholders, not on the case's fixture. The names are read from upstream's own
`.gitignore` and the created file's list is compared with them whole.
Git's user-level excludes are switched off for the case, since one on
the build machine hid a file the case reads. *Left open (backlog item
230): the public export's template carries no `.gitignore`, so a
project made from the template button is not covered.*

## 1.19.5

**Upgrade note:** `bin/scaffold-update`, commit. No re-paste: no
instruction file changed. A project gains `bin/scaffold-agent`; it
creates no agent by having it (a new bot or agent is still a request to
upstream).

**`bin/scaffold-agent` is synced: the one command an agent is called
through.** It walks an ordered list of providers, probes each, and runs
the prompt on the first that answers, in read mode or write mode. *Cost
that held it back since 1.19.0: its write mode had made no real call and
its deny of `.claude/`, `.githooks/`, `.github/` and `.git/` was
asserted on flags only. Both are now shown by real runs, the second on a
GitHub-hosted runner where no user settings stand behind the deny: seven
writes refused on record, nothing watched changed.*

**Write mode runs only from the top directory of a git work tree**
(exit 64 otherwise, before any provider is called). *Cost: the allow and
the deny are written relative to the current directory. Started one
directory down, the deny named `sub/.claude` and the repository's own
four were kept only by whatever the user's settings said; started above
a repository, its `.git` was open. The release's cold review read it;
no run had hit it.*

**The transcript is never the prompt file** (exit 73, by any name or a
hard link). *Cost: the transcript's file is removed and made again so
its mode is 0600, and the prompt had already been read, so naming one
file for both deleted the prompt and ran. Read by the same review.*

**The header says what the deny does not cover:** a `.git` that is a
file, the four directories below the top, files that steer tools from
outside them, anything a person later runs, reading (which is not
confined to the directory), and a wider allow in the user's own
settings.

Also: `README.md`'s listing had `docs/` joined to the line above it.

## 1.19.4

**Upgrade note:** `bin/scaffold-update`, commit. No re-paste: no
instruction file changed.

**A filed letter the tree does not show as new still has its `to commit:`
line printed** (`bin/scaffold-launch`; backlog item 214). The launcher
now counts the new entries under `docs/correspondence` before it prints
the filing tool's output. Above zero it prints as 1.19.3 does: the
output without its `to commit:` lines, then those lines once and its own
`then:` line. At zero it prints the output whole and adds nothing. When
the second `git status` fails it prints the output whole before it
exits 65. *Cost: after 1.19.3 two paths printed the staging command
nowhere: a `docs/correspondence` that is ignored, and a tracked letter
deleted in the working tree and refiled with the same bytes. 062's cold
review read it from the code; no opening had hit it.*

**This change was made by a cloud work agent on a GitHub runner**
(`agent-work.yml`, its first run; pull request 1), and merged unchanged.
The agent could run no command. The run's own check passed the suite on
the base and on its branch; on Kara the new assertions of
`tests/test-launch` case 30 fail on the 1.19.3 launcher, the new mutant
`o9-zero-filtered` and the two rewritten ones are killed, and a cold
review found no blocking defect. *Cost of the review's two low findings,
left open in backlog item 215: the failed-`git status` branch has no
test, and "printed whole" is asserted for three kinds of line only.*

## 1.19.3

**Upgrade note:** `bin/scaffold-update`, commit. No re-paste: no
instruction file changed.

**The launcher prints each `to commit:` line once** (`bin/scaffold-launch`;
backlog item 168, reported by a downstream project).
When the opening files letters, the launcher prints the filing tool's
output without its `to commit:` lines, and prints those lines once, with
its own `then:` line, just above the verdict, when the tree shows a
filing. An interrupted launch still prints them again as it stops; that
is the spec's design. *Cost: every filing showed each staging command
twice, some lines apart, and the operator had to work out that the two
were the same command.*

**The filter keeps a line that holds a byte the locale cannot read**
(`grep -a`). *Cost: the first form of this fix, written by an agent
through `bin/scaffold-agent`, filtered with a plain `grep -v`. In a UTF-8
locale that drops, without a failing exit, every line holding such a
byte, and the tool prints paths as they are. The suite passed; the cold
review found it. `tests/test-launch` case 30 now feeds such a line, and
two mutants (`o9-whole`, `o9-no-a`) hold both halves of the fix.*

**Known and left:** when the tool files a letter that `git status` does
not show as new (a `docs/correspondence` that is ignored), its
`to commit:` line is now printed nowhere; the tool's `filed:` and
`result:` lines still are (backlog item 214).

## 1.19.2

**Upgrade note:** `bin/scaffold-update`, commit, then re-paste the
claude.ai Instructions field: `PROJECT-INSTRUCTIONS.md` changed.

**A trigger or a scheduler may be a vendor feature when its work lands in
git and a path around it exists** (`PROJECT-INSTRUCTIONS.md`,
"Portability"; the operator, scaffolding 061). It replaces "A trigger or
a scheduler is never a vendor feature."

**The cost that produced it.** Scaffolding 061 built the cloud work agent
by hand under the old sentence: a workflow, two fixed scripts and a
real-agent proof. Two cold reviews each found a defect that mattered (an
agent whose writes were approved outside its checkout; a `bin/` path
allowed by any mention in a backlog item's prose; a step that would run
a hook the agent had written). That is the running cost of owning a
security pipeline, for one person. A vendor's scheduler does the same
job with no build, and what it produces is a branch and a pull request,
which are in git whoever triggered them.

**The two conditions are the rule.** The work lands in git, so nothing
is held by the vendor. And a path around exists: here, the workflow
built in 061 (`.github/workflows/agent-work.yml`), kept switched off.
The rest of the paragraph stands: everything tied to one vendor is an
adapter, listed, with a path around it, and an agent is called through
one adapter command.

## 1.19.1

**Upgrade note:** `bin/scaffold-update`, commit. No re-paste: no
instruction file changed.

**`bin/scaffold-run --echo -- <command>`, for a command with an ordinary
typed prompt.** 1.19.0 ran `script(1)` with `-E never`, which turns echo
off on the command's terminal, and said nothing about it. Every typed
prompt was blind. Echo stays off by default, because echo is the only way
typed text reaches the record: while it is off, no password, no keys
typed ahead of a prompt and no password retyped after a wrong one is
recorded. (A command that turns echo on itself, with `stty echo` or
`stty sane`, is echoed and recorded: `script(1)` sets the starting state
and cannot hold it.) Two things change:

- The tool says, as it starts at a terminal, that what is typed is not
  shown and not recorded.
- `--echo` turns echo on for one command. What is typed is then shown and
  recorded beside its prompt. The tool says so as it starts, refuses
  `--echo` for a command whose text names `sudo`, `sudoedit` or `doas`
  (a net, not a boundary), and ignores it when its own standard input is
  a pipe.

A session hands a command over with `--echo` only when it has an ordinary
typed prompt and asks for no secret. *Cost: the operator typed `y` at an
export's `[y/N]`, saw nothing, and an unseen Enter declined it; the
release was one hour old. 1.19.0's suite typed at no terminal, so no case
could see it; case 10 now types at one. The first fix turned echo on at
every terminal, and its cold review showed that a password retyped in the
gap after a wrong one would then be recorded.*

**A hole in the suite, closed.** In `tests/test-run`, a case whose record
was missing printed PASS: the failure was raised inside a command
substitution and lost. All 23 places now fail the case. *Cost: case 10
passed against a tool that had refused its arguments and run nothing.*

## 1.19.0

**Upgrade note:** `bin/scaffold-update`, commit, then re-paste any claude.ai
Project's Instructions field. One tool arrives, `bin/scaffold-run`. It
needs `script(1)` from util-linux, `perl`, `mkfifo`, and an `mv` that
takes `-T` (GNU or uutils): Linux, not macOS or BSD.

**The run log: `bin/scaffold-run -- <command>`** (ADR-018, decision 5).
A command for the operator's terminal runs under it, where the tool's
header allows. It records the command line, the times, the exit and the
output in one file under `~/.local/state/scaffolding/runs/<repo>/`, and
the session reads that record instead of a paste.
`PROJECT-INSTRUCTIONS.md`, "Who does what", carries the rule in one line;
the header carries the rest:

- a compound command goes inside `bash -c '...'`, or only its first part
  is recorded;
- it is used on the machine whose state directory the session can read;
- full-screen programs and `bin/scaffold-launch` are not wrapped.

Stray text joined, with no space, in front of a pasted `bin/scaffold-run`
makes a path that does not exist, which the shell refuses. *Cost: pasted
output was the only way a session saw the operator's terminal, and a
paste with leftover text on the shell line ran as something else.*

**A prompt line is cut at its prompt.** What a program prints about hidden
input is output. On its first real run of `sudo -v` the raw log held one
star for each key of the password, so the record gave the password's
length. A line that holds "password", "passphrase" or "passcode" and then
a colon is now recorded up to that colon and a fixed note, and nothing
after it. On every line, backspace-space-backspace removes the character
before it. The limits are in the tool's header: a prompt worded otherwise
is not known to the first rule. *Cost: a length disclosed to a record and
to a session's transcript, found only because the proof was a real run;
and four cold reviews to reach a rule that does not trust the program to
erase its own feedback.*

**"The agent stages each commit" is gone** from "Who does what". Under an
agent policy that holds `.git` read-only the agent cannot stage; the
operator's one command names the files. *Cost: the line said what the
sandbox refuses.*

**Not in this release: `bin/scaffold-agent`.** It stays in the upstream
repo. The release's cold review read that its write mode loads the user's
settings alone, so a project's own deny rules on its hooks and gate do not
bind an agent called through it; and no real provider call has been made
through it. It syncs after both are answered by a real run.

To stay under the 3,000-word budget, seven lines were tightened with no
change of rule: the blocked-opening line, the document set's first
bullet, the portability sentence, "two paragraphs", "The operator does:",
"the method" in the header, and "goes ahead without stopping".

## 1.18.1

**Upgrade note:** `bin/scaffold-update`, commit, then re-paste any claude.ai
Project's Instructions field. A project that has not yet applied 1.18.0
applies both in one sync and follows 1.18.0's note.

**Hand over once the discussion settles** (`PROJECT-INSTRUCTIONS.md`, "How
to respond"; the operator's wording). While an idea is still forming, the
session discusses it and hands over no commands or text to paste. It hands
over one consolidated block when the operator says the discussion is done,
or after asking 'ready for the paste?' and hearing yes. A block that
replaces an earlier one says so on its first line. *Cost: commands handed
over while an idea was still forming were replaced, and the operator had
to work out which block was current.*

To stay under the 3,000-word budget, five lines were tightened with no
change of rule: the launcher's opening, the "Waits on:" rule, the registry
entry's fields, the final-names convention and the contradiction flag.

**Upgrade note: what a project does on receiving this release.**

1. Sync: `bin/scaffold-update`. It delivers the new `AGENTS.md`, a rebuilt
   `PROJECT-INSTRUCTIONS.md`, a new `CLAUDE.md` and the new brief template.
2. Move any project-specific lines out of `CLAUDE.md` into
   `PROJECT-PROFILE.md`.
3. Rewrite `PROJECT-PROFILE.md` and the brief to the budget:
   - the three instruction files under 3,000 words together;
   - the brief under 150 lines;
   - every open item moved to `docs/planning/backlog.md`, each number once
     on the brief's Closed line.
4. Commit; then re-paste any claude.ai Project's Instructions field.

**The rules rebuilt around hard lines.** `PROJECT-INSTRUCTIONS.md` now opens
with a two-question test. Can the result be taken back? Does it touch a hard
line? The hard lines:

- credentials and signing keys;
- deleting the only copy of data;
- money or outside commitments;
- personal data leaving the operator's machines;
- widening access;
- anything else that cannot be undone.

Work that can be undone goes ahead without stopping for the operator. A
session that declines work quotes the rule and names its hard line. *Cost:*
months of careful-path stops on work that a revert would have undone. The
instruction files had reached about 10,700 words, past the size the agent
warns at, and the operator's attention went to reversible steps.

**Bots and agents.** The two are defined; the upstream project heads them;
another project asks for one by letter; and each has an entry in a
registry. *Cost:* automation that each project created alone, and could not
be seen as a whole.

**Portability.** `AGENTS.md` is the root file most coding agents read, and
`CLAUDE.md` imports it. Every vendor-specific piece is listed as an
adapter. *Cost:* a method that would stop if its one vendor were
unavailable.

**The brief holds state, order and next step only.** Open items live in
`docs/planning/backlog.md`, and a new project's init writes that file.
*Cost:* briefs of over 1,000 lines, mostly open items that no scheduled
session acted on.

## 1.17.0

**Upgrade note: what a project does on receiving this release.** Three
steps, in your terminal, between sessions (the migration; your receipt
carries each as a command):

1. Sync: `bin/scaffold-update`. It delivers the new `bin/scaffold-launch`
   and both hooks.
2. Write `.claude/opening.conf` (one line, `reader: <path>` or `reader:
   none`; add `check: <path>` for a check of your own), and replace the
   `hooks` block in `.claude/settings.json` with the block below.
3. Commit the sync, the declaration and the block together; then open the
   next session with `bin/scaffold-launch`.

Until step 3 the launcher exits 78 and says which file it refused. A
session the earlier launcher opened may stay open through the sync and
goes on to its closeout, while its launch is under 8 hours old. A session
started with plain `claude` is refused at its next prompt: `/exit` it
before the sync. PROJECT-INSTRUCTIONS.md changed, so a claude.ai Project's
Instructions field is re-pasted.

The block:

    "hooks": {
      "SessionStart": [
        {
          "matcher": "startup|resume|clear|fork",
          "hooks": [
            {
              "type": "command",
              "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/session-start",
              "timeout": 30
            }
          ]
        }
      ],
      "UserPromptSubmit": [
        {
          "hooks": [
            {
              "type": "command",
              "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/prompt-gate",
              "timeout": 30,
              "onFailure": "block"
            }
          ]
        }
      ]
    }

- **The opening runs before the session, in your terminal.**
  `bin/scaffold-launch` runs the repo read, a bounded fetch, the reader's
  sweep, one check the project may declare, and the filing of inbound
  letters, and opens a session only on an open verdict. Exit 76: the
  opening is blocked, with its reason as the last line. Exit 77: letters
  were filed; commit them with the lines printed and run it again. Exit
  78: the registration, a settings file read with it, or
  `.claude/opening.conf` is unusable.
  *Cost: the opening ran inside the session, where a sandboxed agent has
  no SSH key, no network and no socket; there the fetch and the sweep
  fail, and the gate then enforced whatever verdict an earlier session
  left.*
- **`.claude/hooks/session-start` prints and writes nothing.** It prints
  the opening the launcher saved for its own session id, checked by hash
  against the launch record. It takes no arguments; the reader is declared
  in `.claude/opening.conf`.
- **`.claude/hooks/prompt-gate` reads the session's own launch record.**
  It refuses a session with no record (one started with plain `claude`),
  one whose launch has ended (a plain resume), one whose opening is more
  than 8 hours old, and one from before the machine's last boot. In an
  opening's last hour it passes each prompt and warns you and the session
  to begin the closeout. Registered with `"onFailure": "block"`, a gate
  that cannot start refuses the prompt too; that needs Claude Code 2.1.295
  or later, and the launcher refuses an earlier version.
  *Cost: one verdict file per repo let one session's unfinished opening
  shut another's gate; a gate that failed to start let the prompt through;
  and two sessions ran with no launch record and nothing said so.*
- **`.claude/opening.conf`,** the project's own, never synced, read from
  `HEAD`: `reader:` (a path, or `none`), and optionally `check:`,
  `check-bound:` and `check-blocks:` for one check of the project's own,
  run bounded at a clean tree. A check exit of 124 or above always blocks.
- **The launch record gains the opening's lines** (`opening:`,
  `opening-epoch:`, `fetch:`, `reader-exit:`, `check-exit:`, `letters:`,
  `opening-file:` and more), **and the subagents' models,** counted apart
  (`ran-subagents:`), with `ran-source:` naming every `ran:` line as the
  session's claim.
- **Refused after `--`:** `--bare`, `--safe-mode`, `--restricted`,
  `--setting-sources`, `--settings` and `--init-only`, each of which can
  open a session with a record and no gate. `SCAFFOLD_LAUNCH_STATE` is
  retired; the state directory is
  `${XDG_STATE_HOME:-$HOME/.local/state}/scaffolding` for the launcher and
  both hooks.
- `bin/scaffold-init` writes the block above and `.claude/opening.conf` in
  a new project's first commit.
- `PROJECT-INSTRUCTIONS.md`, "Claude Code sessions": the opening as it now
  runs; a first message of `start` followed by text (the text is what the
  brief's entry told the operator to type); the header's version line and
  `CLOSEOUT-RITUAL.md` both say `bin/scaffold-update --check`, and to apply
  a sync in your terminal, between sessions.
- `docs/planning/handoff-brief-TEMPLATE.md`, route A: what the launcher
  now does before the session, and the 8 hours.

Not in this release: carrying one conversation past 8 hours; refusing a
second session in the same tree; a wrapper for network calls that are not
git's. The gate's transition rule (a record from before this release
passes until it ends) is removed in the first release after every project
has migrated.

## 1.16.3

**Upgrade note: what a project does on receiving this release.** Its next
closeout rewrites its brief's route A from
`docs/planning/handoff-brief-TEMPLATE.md` (`CLOSEOUT-RITUAL.md` step 7), and
writes each entry of its order of work, and its closing message, to end with
the step itself. No tool changed. PROJECT-INSTRUCTIONS.md did not change, so
this release asks for no extra paste of the Instructions field.

- `CLOSEOUT-RITUAL.md`, step 7: what is next is handed over as the commands
  and text themselves. Every entry in the order of work, and route A of the
  brief's opening block, ends with a line that names the machine and says
  where the command runs, that session's launch command, then "Type
  `start`" and the exact text to type after it, if any. For a claude.ai
  session the step is route B's commands and first message. The closing
  message ends with the same step for the next session; in a claude.ai
  session it is a message of its own, sent after the operator reports step
  8's paste done.
- `docs/planning/handoff-brief-TEMPLATE.md`, route A: the same sentences,
  the first with its subject named, the explanation first; "In your
  terminal:", the command and "Type `start`" are its last lines, each on
  its own.
  *Cost: an order of work gave two steps as descriptions ("carry the
  letter", "open from the brief's block"); neither named a command, and the
  operator was misdirected by both.*

Not in this release: a check. Nothing refuses a brief whose order-of-work
entry ends without a command; that waits on the fixed form for the order of
work.

## 1.16.2

**Upgrade note: what a project does on receiving this release.** Its next
closeout rewrites its brief's route B step 1 from
`docs/planning/handoff-brief-TEMPLATE.md` (`CLOSEOUT-RITUAL.md` step 7). Its
own texts that hand over a `git push`, `pull`, `fetch`, `ls-remote` or
`clone` take the bounded form below. Its own pre-push hook now runs inside
the closeout push's 120 s bound: a hook that runs for minutes reads as a
timeout. PROJECT-INSTRUCTIONS.md changed, so a claude.ai Project's
Instructions field is re-pasted; a Claude Code session reads the files live
and needs no paste.

The form, for every network git step a method text runs or hands over:

    if GIT_TERMINAL_PROMPT=0 GIT_SSH_COMMAND='ssh -o BatchMode=yes' timeout -k 5 120 git push </dev/null; then echo "push: ok"; else rc=$?; echo "push exit: $rc (124 is a timeout, 137 a kill after it)"; (exit "$rc"); fi

- `CLOSEOUT-RITUAL.md`: the commit pattern's push is in the form, inside the
  commit's guard, with a paragraph on what each part does.
- `PROJECT-INSTRUCTIONS.md`, "Claude Code sessions": one bounded pull line
  for an opening blocked behind upstream, which the hook's verdict points to.
- `docs/planning/handoff-brief-TEMPLATE.md`: route B step 1's pull in the
  form; its exit code is kept, not flattened to 1.
- `.claude/hooks/session-start`: the fetch gains the kill and leaves the
  terminal; its two verdicts no longer hand over an unbounded pull.
- `bin/scaffold-init`: its fetch and its `ls-remote` in the form.
- `bin/scaffold-docset-check` rule 5, run by the pre-push hook and the
  version-check workflow: a method text that runs or hands over a network
  git command without the bound prefix and `</dev/null` is refused. The
  prefix passes only at a closed set of written command starts, which the
  refusal prints; every other form is refused by contract, so a correct but
  unlisted form is rewritten into a listed one.
  *Cost: the ritual's `&& git push` was unbounded, in every project's
  closeout; downstream sessions wrote the push by hand, and one form lost the
  exit code. The method's own rule (a network step is bounded, off the
  terminal, and proven by a run that hits the bound) was broken by five of
  its own commands. Proven on a live machine: the ritual's line against a
  listener that never answers printed `push exit: 124` after 120.007 s.*

## 1.16.1

**Upgrade note: 1.16.0 was never published, so this is the first release a
project receives with the launcher, and 1.16.0's upgrade note below is this
release's.** No document changed after 1.16.0.

- `bin/scaffold-launch`, the fixes of the second and third cold reads, made
  after the 1.16.0 bump:
  - after `--`, a long option that abbreviates a refused one is refused with
    it, and `--environment` and `--tmux` are refused; a number (`-5`) is not a
    cluster of short options; a refused word that is really another option's
    value is given as `--option=value`;
  - `SCAFFOLD_CLAUDE` set and empty is an error (exit 127), never the default;
  - `timeout` is checked with `jq` and `setsid` (exit 69);
  - a relative `CLAUDE_CONFIG_DIR` is exported in its absolute form, so the
    session writes its transcript where the launcher reads it;
  - a transcript path that is not a regular file is recorded as not read, and
    never opened;
  - control characters are replaced by byte and by code point, whatever the
    locale, and a model name or an unparsable line is cut at 200 characters
    before it is cleaned, and says so.
  *Cost: the 1.16.0 bump was committed as "the last synced change" before the
  cold reads of the launcher's fixes had stopped, and three more rounds changed
  the script after it. The push to `main` was refused by the version check; no
  check had run on the release branch, where the change was made.*

## 1.16.0

**Upgrade note: each project rewrites its brief's route A from
`docs/planning/handoff-brief-TEMPLATE.md` at its next closeout.** Route A is
now `cd ~/<project> && bin/scaffold-launch`. Until a brief is rewritten its old
block still opens a session, on one model, with the fallback run by hand.
`bin/scaffold-launch` needs `jq`, and `setsid` and `uuidgen` from util-linux
(`uuidgen` falls back to `/proc/sys/kernel/random/uuid`). PROJECT-INSTRUCTIONS.md
changed, so a claude.ai Project's Instructions field is re-pasted; a Claude Code
session reads the files live and needs no paste.

- `bin/scaffold-launch`, new and synced: opens a Claude Code session on the
  first available model of the project's order. It refuses a tree with
  uncommitted changes, probes each model with one bounded print-mode turn and
  classifies the answer from its machine fields, writes a record and its
  pointer before the session starts, and appends the models that answered,
  read from the transcript, after it ends. With no model available it exits 75
  and the work waits. It refuses to run inside a session.
  *Cost: the fallback's own flag does not fire on a spent allowance, so three
  sessions tried the first model, read the refusal by eye and restarted on the
  second; the model that ran was then recorded from a banner or from recall,
  and settling which model one session had run cost a session's worth of
  reads. A route that names one model is wrong whenever that model is out.*
- `docs/planning/handoff-brief-TEMPLATE.md`: route A runs the launcher and
  names no model; the `[model]` placeholder is gone. `bin/scaffold-init` no
  longer substitutes it and prints the launcher's command as the first
  session's opening.
  *Cost: a release id written into every brief was wrong from the day the next
  release shipped, and nothing said so.*
- `PROJECT-INSTRUCTIONS.md`, "Claude Code sessions": the session is opened by
  the launcher, and the session log quotes its record, never recall. "How to
  respond": a bound carries a signal the bounded command cannot ignore, a
  command that does not need the terminal is taken off it, and a bound is
  proven by a run that hits it.
  *Cost: a bounded command that ignored the bound's first signal ran on past
  it, and a command still attached to the terminal took its interrupt from the
  keyboard instead of from its bound.*
- `docs/specs/component-spec-TEMPLATE.md`: the Executor model line names the
  order the builder's session opens on, not one model.

## 1.15.1

No upgrade note: no document changed, so no Instructions field needs a re-paste.

- `bin/scaffold-brief-check`: a stamp that does not resolve is called "no such
  commit" only when the absence is proven: the object does not read, the read
  failed with no noise, the history is not shallow, and every ref's history
  reads. A tree or a blob stays a defect. Anything else is could-not-run, exit 2,
  and prints each read's own error. Replace refs are not read: the question is
  what the store holds.
  *Cost: 1.15.0 judged the stamp by a read of `HEAD`, which proves `HEAD`'s object
  and nothing else. A commit that existed and could not be read was reported as
  never having existed, and the test clause that would have caught it had been
  deleted in the same change. Found by a cold read of the release's last fix, the
  one change that shipped without one.*

## 1.15.0

**Upgrade note: the next closeout where an open item leaves the brief must name
it on one line in `## Open`:** `Closed this session: <numbers>, or none.`, in
that form, with or without bold. Any other wording closes nothing, and the
number is reported MISSING. Open item numbers are identifiers: they stay stable,
with gaps, and order lives in the brief's order of work, not in the numerals. A
list renumbered by position fails. An ADR added after this sync carries
`**Review by:** YYYY-MM-DD`, and a date past it fails closeout. ADRs from before
it are exempt. PROJECT-INSTRUCTIONS.md and CLOSEOUT-RITUAL.md changed, so a
claude.ai Project's Instructions field is re-pasted; a Claude Code session reads
the files live and needs no paste.

- `bin/scaffold-brief-check`: a fifth block compares the brief's numbered open
  items with the newest commit holding different content, so the verdict is the
  same before the closeout's commit and after it. A number that left without
  being on the Closed line is MISSING; a number twice is DUPLICATE; a `Waits on:`
  naming nothing is EMPTY. A git read that fails after the preflight is now
  could-not-run, exit 2, reported apart from a defect.
  *Cost: item numbers were stable by convention only, and an overwritten brief
  leaves no trace of an item it dropped.*
- `bin/scaffold-doc-check`: a fourth block judges review dates: past, more than
  730 days out, or unreadable is a defect, and an ACCEPTED ADR added after the
  template gained the field must carry one. Upstream, the operator profile's
  `(review by YYYY-MM-DD)` lines are judged the same way.
  *Cost: both outside-practice reviews on record happened only because the
  operator asked.*
- `bin/scaffold-doc-check --repo <path> <file>...`: checks a component repo's
  spec from the governing repo's root, with the governing templates and the
  target's index and waivers, so a component repo carries no template copies.
  *Cost: a scratch-repo hand procedure, run twice.*
- Both tools: a path after `<name>'s `, `<name> ` or `~/<name> && `, where
  `<name>` is a directory beside this repo holding `.git`, resolves in that
  repo's index and prints ELSEWHERE. A match holding `...` is prose and prints
  PROSE. Each is counted apart, and neither is a defect. Both tools stop
  `core.fsmonitor`, so reading a sibling runs none of its configuration.
  *Cost: three letters' paths dangled or resolved falsely, and two waivers named
  no file.*
- `bin/scaffold-doc-check`: a Status saying `commit to follow` is a defect, and a
  required heading's leading number is not its identity, so `## 9. Open questions
  queue` satisfies `## 8. Open questions queue`.
  *Cost: three such Status lines reached the default branch; a project renumbered
  a master plan to pass.*
- `docs/decisions/adr-TEMPLATE.md`: `**Review by:**`.
  `docs/planning/handoff-brief-TEMPLATE.md`: the Closed line's form.
  `CLOSEOUT-RITUAL.md`: both checks' new work.
- `PROJECT-INSTRUCTIONS.md`: a search that found nothing reports its scope with
  the result; a harness with a live default asserts at its end that the live
  resource is unchanged.
  *Cost: a restore test's narrow search nearly recorded "no record written"; a
  unit test wrote into a live alert directory while every case passed.*

## 1.14.0

**Upgrade note: after the sync, each letter the reader lists under "Letters
to file here" is filed at the next opening by
`bin/scaffold-file-letter <sender>/<basename>`, the token as the report
prints it, before any ruling; the operator commits the file.** Add
`Bash(bin/scaffold-file-letter *)` to the `allow` list of the project's
`.claude/settings.json` (the file is each project's own and is not synced),
so the filing step prompts for nothing: it writes only under
`docs/correspondence/`, never overwrites, and checks every byte it writes.
PROJECT-INSTRUCTIONS.md changed, so a claude.ai Project's Instructions field
is re-pasted; a Claude Code session reads the file live and needs no paste.

- `bin/scaffold-file-letter` (new, synced): files an inbound letter from a
  sibling repository's HEAD, byte for byte, under the sender's filename.
  It refuses a letter not yet committed at the sender, a sender whose
  working copy or index of the letter differs from its HEAD, a letter
  addressed elsewhere, and a different file already under that name here
  (filing never overwrites); a letter already here under this or another
  name is reported, not rewritten. It prints the sender's commit and two
  hashes, one of the sender's HEAD bytes and one read back from the file
  written, then a `to commit:` line the operator's shell checks before
  `git add`. Exit 0 filed or already filed, 1 refused, 2 could not read,
  counted apart in a summary line. The sender is only read; it does not
  stage, commit, fetch or pull. `tests/test-file-letter`: 15 cases and a
  mutation check with four mutants.
  *Cost: the copy was a courier step by hand or by an agent's `cp`, and
  the record shows it failing in exactly the two ways the command now
  refuses: a letter filed before it existed at the sender's HEAD, and a
  same-name collision. Fifteen unfiled letters stood in one opening's
  report when the spec was written.*
- `bin/scaffold-update`: `SYNCED` lists the new script; the executable-bit
  loop already covers `bin/*`. `tests/test-template-delivery` case 16: a
  downstream at v1.13.0 receives the script, executable, through the
  self-update re-exec.
- `PROJECT-INSTRUCTIONS.md`, "The document set", the `correspondence/`
  bullet: inbound filing names the command and what it refuses; the rest
  of the bullet is unchanged. `README.md` and the export's README name the
  script under `bin/`.
- `bin/scaffold-init`: the `.claude/settings.json` it writes allows
  `Bash(bin/scaffold-file-letter *)`; `tests/test-scaffold-init-opening`
  case 16 reads the entry.
  *Cost: filing happens at every opening before any ruling, and a prompt
  per letter would be a prompt for a step with no judgment in it. Cost
  accepted: an agent can file a letter unasked; the operator's commit
  remains the gate.*

## 1.13.0

**Upgrade note: after the sync, write `.claude/settings.json` by hand.**
The sync delivers two hook scripts and `CLAUDE.md`; the settings file
registers the hooks and is each project's own, never synced, because it
names the reader the operator runs. Copy the block from the header of
`.claude/hooks/session-start`, with `--reader "<path to your reader>"` or
`--no-reader` for a project with none, into `.claude/settings.json`, and
start the next session with `claude` in the repo and the one word `start`.
Until the file exists the hooks are present and unregistered, and a session
opens as before this release, with no report. A claude.ai Project's
Instructions field is re-pasted as before, since PROJECT-INSTRUCTIONS.md
changed; a Claude Code session reads the file live and needs no paste.

- `.claude/hooks/session-start` and `.claude/hooks/prompt-gate` (new, synced):
  a `SessionStart` hook prints the repo state, a bounded fetch and the
  reader's report into the session before the first prompt, and writes a
  verdict; a `UserPromptSubmit` gate refuses every prompt while that verdict
  is not open. The repo name is the directory's basename, from
  `CLAUDE_PROJECT_DIR`; the reader is an argument in the project's own
  settings file (`--reader <path>` or `--no-reader`), never an environment
  variable. A hook registered with neither, both, or a path-less `--reader`
  blocks the gate: a gate that cannot decide stays shut.
  *Cost: the first hook named one repo and its reader by hand, so it could
  be neither synced nor exported, and every other project opened with no
  report; a variable naming the reader could redirect the opening from
  outside the repo.*
- `CLAUDE.md` (new, synced): Claude Code's instructions file. It imports
  PROJECT-INSTRUCTIONS.md, PROJECT-PROFILE.md and the handoff brief, so a
  session in the repo reads them live; the operator profile is imported by
  the user-level `~/.claude/CLAUDE.md` on the machine that carries it.
  *Cost: a per-repo copy of a file with nothing repo-specific in it is a
  hand step in every project at every change.*
- `bin/scaffold-update`: `SYNCED` lists the two hooks and `CLAUDE.md`; the
  executable-bit loop covers `.claude/hooks/*` as well as `bin/*`; the
  reminder printed when PROJECT-INSTRUCTIONS.md changed addresses a
  claude.ai Project and says a Claude Code session needs no paste.
  *Cost: a synced script that arrives without its executable bit exits 126
  from every hook registration, and nothing said which sessions the paste
  is for.*
- `docs/planning/handoff-brief-TEMPLATE.md`: the opening block carries route
  A, the Claude Code opening (`cd ~/<project> && claude --model <model>`,
  then `start`), and route B, the claude.ai chat, with the step 1 and step 4
  text unchanged.
  *Cost: a brief that described only the chat route sent a Claude Code
  session to run a paste that has no field.*
- `PROJECT-INSTRUCTIONS.md`: "The document set" names `CLAUDE.md` and the
  two hooks; a "Claude Code sessions" section carries what a session does
  at its opening and on a first message of `start`; the re-paste step is
  scoped to a claude.ai session. Two rules promoted to tier 3: "A guard
  nests what it protects" (a `;` after a guarded step ends the guard), and,
  under "A check reports what it observed", a run proves its output is its
  own by a mark written last and dated inside the run, not by its exit
  code.
  *Cost: a hand-over command whose guard would have printed its stop line
  and pushed anyway, caught by a reader before it ran; a supervisor's
  timeout exit read as a normal result, so an earlier report passed as the
  run's own.*
- `CLOSEOUT-RITUAL.md`: step 7 writes both routes from the template; step 8
  and "The required last step" are scoped to a claude.ai session.
  `SECURITY-POSTURE.md`: the unattended-reader rule names "a hook that fires
  with no person at the keyboard", so the session-opening hook, started by
  the operator, is read as attended.
- `bin/scaffold-doc-check`: a line of a filled planning document that still
  ends with `<!-- required -->` is a defect, one finding per line, naming the
  file and line; the field and section judgments still run on the line with
  the marker removed. `bin/scaffold-brief-check`: the objective comparison
  strips a trailing marker from each line of the OBJECTIVE paragraph on both
  sides, so a marker is reported once, by doc-check, and never as a
  paraphrase.
  *Cost: one project's brief commit failed on a marker left on the OBJECTIVE
  line, which brief-check read as part of the OBJECTIVE while doc-check
  said nothing.*
- `README.md`: "What's inside" lists `CLAUDE.md` and `.claude/hooks/`; quick
  start step 4 says a Claude Code session reads the three files through
  `CLAUDE.md` and needs no paste.

## 1.12.2

- `bin/scaffold-update`: two comment lines no longer name a downstream
  project; no behavior changes. `bin/scaffold-export`'s leak guard now
  refuses that name and the business name, with a positive control for
  each in its suite; two older lines of this file no longer carry the
  business name.
  *Cost: v1.12.1 named the project whose sync exposed the defect, in a
  synced script and in this file, both of which ship to the public export,
  and the leak guard did not cover the name (scaffolding item 21). It was
  read before the export ran, so that name never shipped; the bump is the
  price of changing synced content. The cold review of this entry then
  found the business name in two 1.8.0 lines of this file, shipped in
  every export since.*

## 1.12.1

**Upgrade note: a project whose v1.12.0 sync ended with exit 3 naming
`bin/scaffold-doc-check` and the three `docs/planning/` templates runs
`bin/scaffold-update` once more.** That run applies six files at one
prompt: `VERSION`, `bin/scaffold-update` and the four it was refused; the
other five the first run applied are already current, and `--check` then
reads up to date.

- `bin/scaffold-update`: the equal-VERSION refusal (exit 3) counts only
  synced files that exist locally and differ. A file missing locally is new
  and is applied at any VERSION; the refusal's message names only the
  differing files. The refusal does not run on the self-update re-exec,
  whose first pass already saw the bump: a newly listed path a project
  held in another form is shown, prompted for and applied there.
  *Cost: the self-update re-exec runs after the first pass has brought
  VERSION level with upstream. When a release lengthens `SYNCED`, the new
  copy saw equal VERSIONs and the added paths as "differing", exited 3 and
  applied nothing, leaving the project between two versions: one project's
  sync to v1.12.0 applied seven files and never received `bin/scaffold-doc-check`
  or the three planning templates, and every project syncing from v1.11.0
  would have met the same. The migration path, an existing project at the
  previous release, had no test; `tests/test-template-delivery` case 13 is
  that test, recorded failing before the fix in
  `tests/fixtures/scaffold-update-reexec-before-fix.txt`.*

## 1.12.0

**Upgrade note: after this sync, the next closeout's checks report every
required line your planning documents lack.** The three templates now sit
in `docs/planning/`. Open each beside its filled document, add the lines
marked `<!-- required -->`, and add a `## Session <NNN> -- <date>`
section to `WORKING-AGREEMENT.md` for the closing session.

**Upgrade note: the closeout gains a check, and the opening block changes.**
`bin/scaffold-doc-check` (new, synced) must exit 0 before the closeout's
first commit, and `bin/scaffold-brief-check` before the second; the commit
pattern in `CLOSEOUT-RITUAL.md` chains each. Rewrite your brief's "Opening
the next chat" block from `docs/planning/handoff-brief-TEMPLATE.md`: step
1's pull is bounded and prints a failure instead of printing profiles from
a stale tree, and the command that prints the brief starts the sweep under
a bound and joins the reader with `;`, so the reader's exit is its own.
Letters take the name form `<YYYY-MM-DD>T<HHMMSS>-<from>--to--<to>.md`
with a **Generated:** line; letters already sent keep their names.

- `bin/scaffold-freshness`: a `git log` or `git merge-base` failure in the
  decision-history block reads as UNKNOWN, with git's exit code and stderr
  printed, never as "no decisions" or as STALE. `tests/test-freshness`
  proves both paths with a mutant each.
  *Cost: both calls ran under `2>/dev/null || true`, so a broken repo read
  as a brief that was up to date.* Every other suppression in the script
  was read and kept, each on a failure mode that is handled: an absent
  stamp, an empty sync list, `gh` not installed or not authenticated, an
  unset `core.hooksPath`, not a git repository. One is carried as an open
  item: the `gh api` read of upstream still discards stderr, so a 404, an
  auth error and a network error print the same line.
- `bin/scaffold-brief-check`: a fourth block requires `WORKING-AGREEMENT.md`
  to hold a `## Session <NNN>` section for the session on the brief's
  `**Written:**` line. `bin/scaffold-init` writes `Session 000`. The suite
  first checks that the script is executable, and fails naming it if not.
  *Cost: a session's working-agreement section is the evidence the harvest
  was done, and nothing checked it was written. The execute bit: a write
  over a desktop link dropped it, every case then exited 126, and the
  mutation run stayed green.*
- `bin/scaffold-doc-check`, new and synced: three gates over a repo's
  living documents, exit 0 sound, 1 defect, 2 could not run, a defect
  winning over could-not-run. The header gate holds a new document, and a
  spec revised after the tool arrived, to its template's fields and
  sections, read from the template, with the tool's own commit as the
  cutoff and an ADR gated only when new. The reference check resolves every
  repo-relative path a living document names; a path legitimately absent is
  waived in `.briefcheckignore`, one per line with a comment. The
  required-line gate reads the `<!-- required -->` markers from the three
  planning templates and fails on each line a filled document lacks. Git
  path lists are read with `-z`, so a name with a space, a non-ASCII name
  and a staged rename are all gated. Downstream, a synced copy of the
  method is listed as resolving upstream, not scanned; lines inside fenced
  blocks are never fields or headings. It runs at closeout before the
  first commit, before a spec is issued, and in `bin/scaffold-init`.
  *Cost: a spec's header drifted from its template with nothing comparing
  them; a path dangled in a document other than the brief and nobody
  looked; and, mid-build, the check as first written would have failed
  every downstream closeout, because every copy of the method cites tools
  that exist only upstream.*
- `docs/planning/handoff-brief-TEMPLATE.md`: the opening block's step 1
  bounds its pull with `timeout 120` and prints `pull exit:` and stops on
  failure. *Cost: a pull hung for twelve minutes inside an opening command
  and nothing ended it. Cost accepted: a pull slower than the bound stops
  the opening, and the step is re-run.*
- `PROJECT-INSTRUCTIONS.md`, promotions, each a line in an existing family:
  - a handed-over command that waits says so; a network step is bounded,
    and a bound covers what a step waits on, a started service included.
    *Cost: the twelve-minute pull above; a sweep started synchronously with
    no bound of its own.*
  - a completed transfer is confirmed by content hashes compared as sets of
    distinct contents; a tool's report that it wrote a file is a claim,
    confirmed by the file's hash on the target. *Cost: an uploader said
    160, the server showed 154, and only hashes settled it; a write tool
    reported success and delivered stale bytes, five times in one session.*
  - a report's age bounds what it can say; an acknowledgement names its
    event and expires with it. *Cost: a day-old sweep missed three letters
    a fresh read found; an acknowledgement keyed to a unit would have
    hidden the next failure from the same place.*
  - a check reads the status of the command it checks, never a pipeline's
    last; a freshness check bounds age on both sides. *Cost: a `&&` chain
    printed an earlier command's exit under a check's label; a future
    timestamp read as fresh in two readers in two repos.*
  - a stub is copied in the exact form the code runs the tool; a test's
    expectation is written from the mechanism; a negative assertion is
    proven able to fire. *Cost: a tool formats errors differently on bare
    stdin and on `-f -`; a suite helper reported "absent" on output it never
    finished reading, thirty times in thirty.*
  - a prohibition in an agent's prompt is not a control; a restriction is
    proven by a real agent run with positive controls. *Cost: an agent
    obeyed a prompt until it did not; only a deny rule and a transcript
    proved the boundary.*
  - under "Read what governs": every machine format a spec defines is
    checked against the delimiter rule; `bin/scaffold-doc-check` runs
    before a spec is issued; a spec for a procedure that changes a running
    system or cannot be undone gets a cold review by an agent that did not
    write it; a step that acts on files "by kind" is resolved to paths from
    `git ls-files` first. *Cost: a spec defined a TSV whose empty field
    collapsed under whitespace splitting; a self-checked production spec
    passed and a reviewer then found nine defects; a "remove by kind" step
    took a path a README named and the tree did not.*
  - "The document set" names the six synced templates by path, states that
    a template reaches every project a check holds to its form, and takes
    the letter-name form above. *Cost: four projects were failed for a form
    they never received; two letters shared a name with different content.*
- `CLOSEOUT-RITUAL.md`: step 5 runs `bin/scaffold-doc-check` before the
  first commit; step 7's order of work is a decision with its reasons, each
  entry naming what that session does and why it holds its position.
  *Cost: as for the doc-check entry; an order offered without reasons was
  re-argued in the next chat.*
- `SECURITY-POSTURE.md`: a reader that runs unattended runs under its own
  least-privilege credential and reports its expiry before it fails, with
  its scope read from the reader's code, never from a description of it.
  *Cost: a scope was drafted from a letter that named two permissions, and
  the reader's code made a third call.*
- `docs/planning/handoff-brief-TEMPLATE.md`, `docs/planning/master-plan-TEMPLATE.md`,
  `docs/planning/WORKING-AGREEMENT-TEMPLATE.md`: the three planning templates
  are synced, at the same path in every project. Each line a filled document
  must carry ends with `<!-- required -->`, which renders as nothing: the
  brief's `**Written:**`, `**Stamped:**`, Objective, Open, Single next step
  and Opening headings; the master plan's `**OBJECTIVE:**` and open questions
  queue; the working agreement's `## Session <NNN> -- <date>` section, which
  the template now carries as its last section. Everything unmarked is
  guidance, free to keep, change or drop.
  *Cost: the templates were copied once, by `bin/scaffold-init`, and never
  again. Four projects predate that tool and never received them, and the
  checks of v1.9.0 and this release enforce a stamp line, a `**Written:**`
  line and a session heading those projects were never shown. Their briefs
  carry `**Last updated:**` instead, and the session check could not read a
  session number from any of them.*
- `bin/scaffold-update`: `SYNCED` gains the three paths, and a
  `docs/planning/*-TEMPLATE.md` is no longer protected. The filled
  `docs/planning/*.md` and the root `WORKING-AGREEMENT.md` stay protected, and
  the script still refuses to run if either is ever listed.
  *Cost: `docs/planning/*` was protected outright, so a synced template there
  was unrepresentable, and the templates lived only in the upstream repo's
  `export/`.*

Upstream tooling, not synced: `bin/scaffold-init` reads the three templates
from `docs/planning/`, strips the markers as it fills, and removes the
template's placeholder session section so a new project carries one
`## Session` section, for 000; its step 8 runs the doc-check beside the
brief check, so a project is sound at birth; the opening it writes joins
the sweep and the reader to the brief command with `;`, starts the sweep
under `timeout 300`, and says a non-zero start exit stops the session,
with its suite replaying a real `gh` 404 captured from the tool.
`bin/scaffold-export` ships the planning templates through `SYNCED` at
`docs/planning/`, so the public export's working-agreement template moves
from its root to `docs/planning/`. `bin/scaffold-docset-check`, new, refuses
a push to `main` in which the method's document set and the sync list
disagree: every name the method declares is tracked and synced or
protected, every synced root document is declared, every tracked template
under `docs/` is synced; a misspelled template name is a finding, not a
silent drop. `.githooks/pre-push` and the workflow run it beside the
version check, both always, each printing its own refusal, and an exit of
2 refuses too. A push to `main` of any commit that lacks the check is
refused, so a hotfix cut from history before this release must carry it.
*Cost: the method named a file as synced that nothing fetched, and every
downstream copy of the instructions declared a document no project
received.* Every test suite's negative assertion now reads through a
here-string, with a 128 KB positive control that fails against the old
helper. *Cost: `printf | grep -q` under `pipefail` let a forbidden string
pass whenever the output outran the pipe.*

## 1.11.0

**Upgrade note: a change to a synced file without a VERSION bump is now
refused downstream.** `bin/scaffold-update` exits 3 and applies nothing when
VERSION matches upstream but synced content differs, and
`bin/scaffold-freshness` reports it. Upstream, a `pre-push` hook refuses the
push, and a CI workflow reports any push that bypassed the hook.
*Cost: a synced script changed between two releases with no bump, and no
downstream project could tell it had moved.*

- `bin/scaffold-freshness`: template ADRs (`*-TEMPLATE.md`) no longer count
  as decisions, so they no longer make a fresh brief read stale.
  *Cost: downstream briefs read stale after a sync that touched only a
  template.*
- `bin/scaffold-freshness`, `bin/scaffold-brief-check`: run with
  `GIT_OPTIONAL_LOCKS=0`. Neither takes a lock today; the line keeps a future
  edit from adding a `git status` that leaves `index.lock` behind where the
  process cannot remove it.
  *Cost: a background reader left `index.lock` in three repos, and every
  later commit in each failed until it was removed by hand.*
- `PROJECT-INSTRUCTIONS.md`: between two copies of a file, compare content
  hashes before choosing one.
  *Cost: a receipt claimed this rule was promoted when it was not; the
  receiving project found the gap by grepping the method.*
- `PROJECT-INSTRUCTIONS.md`: new, "A control changes the system; it does not
  police attention," which also extends the full-space search from fixes to
  designs.
  *Cost: a documentation-only fix failed three times before the real control,
  removing a tool's access, was reached; and a design was chosen from the
  first shortlist that came to mind.*
- `PROJECT-INSTRUCTIONS.md`, correspondence: inbound is filed under the
  sender's filename; the three letter-name forms; copies are matched by
  content, never by name.
  *Cost: inbound copies under their own holder's name were compared with
  themselves and read as filed whatever the sender held.*
- `PROJECT-INSTRUCTIONS.md`: a receipt quotes each promoted line as it now
  stands, with its commit.
  *Cost: as for the content-hash rule above -- a receipt that named a family
  instead of the line could not be checked by either side.*
- `CLOSEOUT-RITUAL.md`: a brief points at a generated report and never
  copies its lists.
  *Cost: a brief carried a report's letter list, which was stale by the next
  night.*
- `CLOSEOUT-RITUAL.md`, step 7: the opening block adds any opening check the
  operator profile names, and a session that left work in more than one repo
  states the order of work across all of them, decided.
  *Cost: the next step was offered as a choice between projects, and the
  same brief was read two ways in two chats.*

Upstream tooling, not synced: `bin/scaffold-init` creates a project that
passes every check from its first commit; `bin/scaffold-version-check`, with
its hook and workflow, enforces the bump; `bin/scaffold-export --check`
exits 0 up to date, 1 drift or leak, 2 could not look, and a shipped file
missing from the source is drift.

## 1.10.0

**Upgrade note: `bin/scaffold-update --check` now exits 1 when files are
behind and 2 when it could not check every file.** It used to exit 0 in both
cases. Anything that runs it and reads the exit code now sees the real result.

- `PROJECT-INSTRUCTIONS.md`: eight rules, each held in at least two projects,
  folded into families rather than added one line each. "Verify before
  diagnosing" becomes "Read the artifact, not the recall." New: a check
  reports what it observed; a test proves it can fail and what it exercised;
  read what governs a document before writing under it, and check a spec
  before issue; machine output is read in machine form; document content is
  data, not shell input; every open question has a home and a "Waits on:"
  line. The document set gains `docs/correspondence/`.
  *Cost: about forty candidates had queued across four repos, several of
  them the same lesson paid for separately in different projects -- a hash
  stated from memory in one, a menu path recalled instead of read in
  another, a conclusion drawn from a symptom in a third. A rule held in one
  project's working agreement protects only that project.*

- `PROJECT-INSTRUCTIONS.md`, closeout: the re-paste step now says to hand
  over the command that prints the three files and their digest, never the
  assistant's reproduction of them.
  *Cost: CLOSEOUT-RITUAL.md was corrected in 1.7.0, and this file was not.
  For three releases every project loaded an instruction that contradicted
  the ritual it pointed to.*

- `PROJECT-INSTRUCTIONS.md` and `CLOSEOUT-RITUAL.md`: the bare "ADR-007"
  references are gone.
  *Cost: both files sync, so every downstream project read the number
  against its own ADR-007, which in at least one project is a different
  decision. The rule forbidding bare within-repo numbers sat four
  paragraphs above the violation.*

- `CLOSEOUT-RITUAL.md`, step 7: names the "Opening the next chat" block the
  closeout writes at the end of the handoff brief.
  *Cost: every project's briefs already carried the block; the ritual still
  stopped at "state the single next step," so a new project would not learn
  it from the method.*

- `export/master-plan-TEMPLATE.md` opens with an OBJECTIVE line; the spec,
  ADR, and master plan templates give each open question a "Waits on:" line;
  the spec template gains a `**Session:**` field.
  *Cost: the method requires an OBJECTIVE to open the master plan and
  `bin/scaffold-brief-check` checks the brief's quote of it, but the
  template had none -- a new project failed both from its first file. Open
  questions without a stated dependency were carried for sessions with no
  way to tell which were blocked and on what.*

- `bin/scaffold-update`: `--check` exits 0 up to date, 1 behind, 2 when any
  file could not be fetched; it never prints "up to date" past a failed
  fetch, and a full run refuses to apply a partial set. When it updates
  itself it re-runs the new copy, so a file added to its sync list arrives
  in one run. The re-paste reminder prints only when PROJECT-INSTRUCTIONS.md
  changed, and gives the digest command. It says so when run inside the
  upstream repo. The remote-URL line no longer discards errors.
  *Cost: a downstream project reported that a governance document its own
  instructions declared had never arrived, though the sync list had carried
  it for releases. The likeliest cause is this defect: a first run fetches
  the new script but iterates the old list, and says nothing. A check that exits 0 when behind cannot gate a closeout. A
  reminder that fires on every run trains people to skip it.*

- `bin/scaffold-profile-sync` (upstream only): fails when the upstream
  repo has no origin remote, instead of stamping "copied from upstream."
  *Cost: the fallback hid the failure and wrote a stamp naming no source.*

## 1.9.0

**Upgrade note: the first closeout after this sync will block until the brief passes `bin/scaffold-brief-check`.** Run it once right after syncing. The brief needs exactly one `**Stamped:** <short-sha> (<YYYY-MM-DD>)` line, the OBJECTIVE paragraph quoted verbatim from `master-plan.md` (or `PROJECT-PROFILE.md` when there is no master plan), and every repo path it cites tracked -- or waived, one path per line with a comment saying why, in `.briefcheckignore`.

- `bin/scaffold-brief-check`: new, and synced. Checks the handoff brief against its repo: every cited repo path is tracked or explicitly waived; the OBJECTIVE is quoted verbatim, compared word for word; and the stamp is in the one parseable form and names a commit that exists.
  *Cost, three failures of one document. A session closed with its brief citing, as done, a file that had been written only in chat and never saved; the next session's first act was "No such file or directory." A brief compressed its project's objective to a shorter phrase, and three sessions scored themselves as drifting against the compression instead of the objective. A closeout wrote the stamp as prose; `bin/scaffold-freshness` could not parse it and exited 2, and the next opening's check chain skipped the checks after it. The stamp form existed only in the brief template, and nothing compared a brief to anything.*

- `CLOSEOUT-RITUAL.md`, step 5 and the commit pattern: states the stamp form, and chains `bin/scaffold-brief-check &&` in front of the brief commit.
  *Cost: a rule written in the ritual must be recalled at the right moment; a check chained in front of the commit it guards runs whether anyone remembers it or not.*

- `bin/scaffold-update`: syncs `bin/scaffold-brief-check`, and sets the execute bit on every synced `bin/` script by pattern, with no error suppression.
  *Cost: the ritual change above first landed without the script in `SYNCED`, so the next sync would have delivered a closeout step calling a script the project did not have -- or an older local copy lacking two of the three checks. The execute bit was set on a hand-named list of two scripts, which went stale the moment a third was added.*

- `bin/scaffold-freshness`: no longer discards stderr when reading a stamp or fetching the upstream profile.
  *Cost: an unreadable file read as "no stamp found," and an auth failure read the same as a ref that does not exist. Same rule, and same shape, as the `fetch()` defect fixed in 1.8.0.*

- `PROJECT-INSTRUCTIONS.md`: an alert is part of a control only when its delivery is proven and its acknowledgement is owned.
  *Cost: a daily check flagged a server's own checkout as behind, three mornings running, and each run logged that its report was mailed. Nothing acted on it. The checkout fell about eight sessions behind and was found by accident. Whether the mail was never delivered or never read is still unknown -- and either way, every other check that mails on failure through the same path was no control either.*

## 1.8.0

- `bin/scaffold-update`: new files are diffed against `/dev/null` so their full content prints during review; `fetch()` keeps stderr instead of discarding it, and a failed fetch no longer claims the file is "not present upstream"; the script prints its **target** directory and remote URL before anything else.
  *Cost, three defects in one file. One project's first install printed seven empty `=== ` sections and then asked `[y/N]` -- seven files approved with none of their content on screen, because `diff -u "$f"` against a file that does not exist yet errors and `2>/dev/null || true` swallowed both the error and the silence. `fetch()` had the same suppression on both the gh and curl paths, so an auth failure printed an assertion about upstream's contents that the script had no evidence for. And a stray shell prompt in a paste sent this script into an unidentified repo, where it listed six governance files and offered to overwrite them; what stopped it was a version number in scrollback disagreeing, not any control. The script had announced only where it read from since it was written.*

- `PROJECT-INSTRUCTIONS.md`, How to respond: the verification-comparison rule now covers a tool's or an agent's **summary** of a check, not only a recalled value.
  *Cost: a verification `grep` typed at the Claude Code prompt instead of the plain shell. An agent ran it and reported a summary containing a truncating ellipsis; the summary read as confirmation and verified nothing (that project's session 001). The same shape appeared twice more in the session that shipped this: `/memory` output was read as proving an import re-reads live when it proves only that the import resolves, and a hand-written patch was checked by re-reading it rather than by running a counter over it -- the re-reading missed what the counter caught in one run.*

- `PROJECT-INSTRUCTIONS.md`, The document set: names `SECURITY-POSTURE.md` and corrects the count.
  *Cost: the section said "four governance documents at repo root" and then listed five, omitting a sixth that `SYNCED` installs. Its ownership -- upstream-owned and overwritten, or project-local -- was determinable only by reading the sync script, while every other installed file's ownership was stated.*

- `docs/specs/component-spec-TEMPLATE.md`: adds `**Executor model:**`.
  *Cost: a bare `claude` command handed over for a site-wide content change; the stronger model was selected only because Claude Code's startup banner suggested it. The operator rule landed at that closeout -- a field in the artifact is a control, a rule in a profile is a reminder.*

- `docs/session-logs/session-log-000-TEMPLATE.md`: adds `**Repo:**` under the title.
  *Cost: session logs are numbered within a repo, and a log that ends up in the wrong repo carried nothing inside it saying where it belonged. An operator preference directing all session logs to one repo made that concrete. With the line, `git grep -n '^\*\*Repo:\*\*' docs/session-logs/` finds misfiled logs from any repo.*

## 1.7.0

- `CLOSEOUT-RITUAL.md`, The required last step / item 1: the closeout now hands over the command that prints the three Instructions files **and appends a sha256 digest of exactly those three**, rather than the assistant's own reproduction of their text. The next session echoes that digest line verbatim and the operator compares it to one generated fresh in one command.
  *Cost: the Instructions field is the one hop no tool can check, and the session-open check added in 1.6.0's era could only ever pass on one of the three files -- PROJECT-INSTRUCTIONS.md defers its version to `VERSION` and carries no value, PROJECT-PROFILE.md has no version line at all. It caught a reported mismatch only because the third file happens to carry a dated line. Separately and worse: that reported mismatch was itself produced without reading the loaded file, and cannot now be confirmed or refuted, because the field was re-pasted before anyone looked at the old text. This is the second recorded cost of the 1.4.0 rule (a verification comparison value must come from the artifact, not memory) -- the rule was loaded, and was broken in the session's second turn. A rule that must be recalled at the right moment is not a control. A digest is: a stale field carries a stale digest, and 64 hex characters cannot be produced from memory.*

- `CLOSEOUT-RITUAL.md`, Then/step 6: the closeout now runs the export check, when the project has an export, and generates the export if it differs. The re-paste step moves to 8.
  *Cost: a release that stops at the source repo has shipped nothing, because downstream projects read the export. A synced file sat a version behind in the export for a day and was found by accident; the release before this one was caught by the export's own leak guard only because the check was run by hand. The check works every time it is run, and nothing runs it.*

## 1.6.0

- `bin/scaffold-freshness`, OPERATOR-PROFILE.md check: compares content three-way with the stamp as merge base, instead of comparing the stamp alone. Reports fresh, stale (re-copy safe), or diverged (re-copy not safe -- promote local edits upstream first). The stamp line is stripped before hashing, since upstream never carries one.
  *Cost: a stamp cannot distinguish "upstream moved" from "local copy was edited" from "both moved." The tool reported an edited copy as fresh, and for the both-moved case prescribed a re-copy that would silently discard local edits. One project's copy carried a stamp comment asserting its contents were identical to upstream; they were not, and the tool agreed with the false claim.*

## 1.5.0

- `CLOSEOUT-RITUAL.md`, Then/step 5 and The commit pattern: the closeout now commits in two commits -- WORKING-AGREEMENT.md, ADRs, and session logs first; the handoff brief second, stamped with the hash of the first commit. The stamp is bumped as part of writing the brief, never by hand afterward.
  *Cost: a single-commit closeout requires the brief to be stamped before the commit carrying it exists, so the stamp names the parent while bin/scaffold-freshness compares against the child, and the ancestry test can never pass. One project left the check red for six consecutive sessions, twice attempting to fix it by amending the commit and re-stamping, and drafted two code changes to the tool before the ritual was identified as the actual defect.*

## 1.4.0

- `PROJECT-INSTRUCTIONS.md`, Standing conventions: added a verification-comparison rule requiring an expected hash, count, or checksum to be generated from a real read, never recalled or retyped.
  *Cost: two comparisons in the same session were checked against a fabricated expected value rather than one computed from the actual file; both apparent "mismatches" were the fabrication, not a real error, but the pattern is indistinguishable from a genuine verification failure until traced back.*
- `PROJECT-INSTRUCTIONS.md`, added near the OBJECTIVE-drift check: a project should periodically check its own settled methods against current outside practice, not only its own internal consistency.
  *Cost: nineteen sessions of internally consistent reasoning about backup strategy, secrets handling, and provisioning tooling had never been checked against what practitioners currently do; one of the four items checked was confirmed as the most serious open risk in the project.*

## 1.3.0

- `PROJECT-INSTRUCTIONS.md`, Standing conventions: the session-numbering rule
  is widened to any identifier that is unique only within a repo, with ADR
  numbers named explicitly; a citation to either must now carry its repo.
  *Cost: two different decisions in two different repos carried the same ADR
  number, and a reader in one repo who looked the other one up found either
  nothing or a confident wrong answer -- the same defect the session-number
  rule was written to prevent, on a second kind of identifier nobody had
  extended it to.*
- `PROJECT-INSTRUCTIONS.md` and `CLOSEOUT-RITUAL.md`: the OBJECTIVE-line
  drift check now reads the line wherever it lives -- `master-plan.md` by
  default, `PROJECT-PROFILE.md` when a project carries no master plan by
  design -- instead of a filename hard-coded to one file. *Cost: a project
  with a legitimately absent master plan carried its OBJECTIVE line in
  `PROJECT-PROFILE.md` instead, and the closeout ritual's drift check had no
  branch for that case -- it silently didn't run for two sessions running.*

## 1.2.0

- `CLOSEOUT-RITUAL.md`: re-pasting the Instructions field is now a **required
  last step**, not an open item -- output the current text of all three
  pasted files and state plainly the session isn't closed until they're
  pasted. *Cost: identified and skipped across multiple consecutive
  sessions, because logging it as a carryover made it feel optional. It is
  the one step no tool can perform; demoting it to a list item is how it
  kept not happening.*
- `PROJECT-INSTRUCTIONS.md`: closeout summary now states the same rule, so
  it loads every session without requiring a read of `CLOSEOUT-RITUAL.md`
  itself.

## 1.1.0

- `SECURITY-POSTURE.md` added: what a public export may and may not carry, the
  "rewrite, don't copy" rule for `UPSTREAM` lines, the no-org-features rule,
  and the GitHub-Apps-are-browser-only-visible rule. *Cost: these rules
  existed only as prose scattered across ADR-003, ADR-005, and two session
  logs, with no single synced home.*
- `bin/scaffold-freshness` added: checks a commit-hash stamp against the
  upstream `OPERATOR-PROFILE.md` and against this repo's own newest decision,
  so a stale copy or a stale brief is one command away instead of five turns
  of inference. *Cost: a knowledge base served a two-session-stale brief
  (session log 007), and separately, a brief kept pointing at a task ADR-005
  had already closed (session log 008) -- the same defect, twice, with
  nothing that would have caught either.*
- `bin/scaffold-export` shipped in the private root (not synced -- private-repo
  tooling): generates the public export from this repo instead of the export
  being hand-maintained. *Cost: an org-placeholder fix landed as an
  uncommitted patch directly in the public clone, with no source for it in
  this repo -- exactly the defect class this script exists to close.*

## 1.0.2

No change to synced files. Version bumped alongside the promotion-loop
closeout (scaffolding session log 004) for consistency with the repo's
release cadence.

## 1.0.1

- Removed dangling `CONTRIBUTING.md` references left in `CLOSEOUT-RITUAL.md`,
  `PROJECT-INSTRUCTIONS.md`, and `README.md` after the file itself was deleted
  as premature. *Cost: deleting a file is cheap; deleting a file other files
  still point at is not.*

## 1.0.0

First public version.

- Four governance documents split into five: the method (upstream-owned) is now
  separate from the operator profile (yours, carried between projects) and the
  project profile (this project only). *Cost: a single instructions file cannot
  be both synced from upstream and hand-edited locally -- one of the two always
  loses.*
- `bin/scaffold-update` added: overwrites only files no project edits. *Cost: a
  GitHub template repo shares no history with projects made from it, so
  `git pull upstream` is unavailable and the sync unit has to be a file.*
- Correction harvest extended from two tiers to three, with an "Upstream
  candidates" table in `WORKING-AGREEMENT.md`. *Cost: a rule that stops at the
  project boundary gets rediscovered, at full price, by the next project.*
- `handoff-brief.md` template added -- the README had promised it without
  shipping one.
- `-TEMPLATE` suffix defined as meaning upstream-owned and never edited, so the
  sync set is legible from the filename alone.
