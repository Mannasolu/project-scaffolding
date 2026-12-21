# The Closeout Ritual

> The end-of-session discipline that keeps progress durable. This is the reusable
> pattern -- it works for any project, in any domain. Its substance also lives
> inside PROJECT-INSTRUCTIONS.md so it loads every session.

## The principle

Continuity across sessions is preserved by the repo documents, not by any tool's
memory. The documents ARE the memory. There is no background automation for the
thinking half -- deciding what changed and writing it down needs a brain in the
loop. So the ritual is manual by necessity, and it works exactly as well as the
discipline behind it.

This applies to the collaboration as much as the project. A correction about how
the work goes is state too, and it evaporates the same way if nobody writes it
down.

## Trigger

When you say "let's close out," OR when the chat is getting long. The assistant
should offer it proactively in the second case -- not wait to be asked.

## The four things produced

1. **Updated handoff brief** -- rewrite only what changed; say plainly when
   something didn't. A brief points at a generated report and never copies
   its lists: the report is rewritten on its own schedule, and a copy goes
   stale at its next run while still reading as current.
2. **Session log additions** for the layer or workstream worked on.
3. **Working-agreement entries** -- any correction about *how the work goes* that
   came up this session. If one has recurred or is clearly general, promote it
   into PROJECT-INSTRUCTIONS.md so it loads automatically next time. This is the
   step that stops the same correction being rediscovered every few sessions.
4. **A one-line summary** of what changed and what's still open.

   Before writing the session log, read the OBJECTIVE line wherever it lives
   -- `master-plan.md` by default, or `PROJECT-PROFILE.md` if the project
   carries no master plan by design -- and ask whether this session served
   it. If it did not, the log says so in one sentence. A session spent on the
   scaffolding rather than the subject is legitimate; a run of them unnoticed
   is not.

## The fifth thing: upstream candidates

The four outputs above keep *this* project's progress durable. They stop at the
project boundary. A rule that would be true of any project, for any operator, is
worth more than one project's worth of use -- and if it only ever lands in this
repo, the next project starts by rediscovering it.

So at closeout, ask one more question: **did anything this session survive having
every personal and domain detail stripped out of it?** If yes, log it under
"Upstream candidates" in WORKING-AGREEMENT.md then edit the root repo and push.

The bar is high on purpose. Most corrections are operator habits, not universal
method -- those belong in OPERATOR-PROFILE.md, where they follow you between
projects without bloating the file everyone downstream loads. A rule earns tier 3
only when the cost that produced it would have been paid by a stranger too.

Also cheap and worth doing here: run `bin/scaffold-update --check`, which
applies nothing, to see whether the method files have moved upstream since
the last session. Apply a sync in your terminal, between sessions: a sync
that changes the opening's hooks changes the gate under a session that is
running.

## Where a correction goes

Not everything that comes up is a working preference. Route by kind:

- **How the work goes, here** -> WORKING-AGREEMENT.md.
- **How this operator works, anywhere** -> OPERATOR-PROFILE.md, once it has held
  in more than one project.
- **How anyone should work, anywhere** -> upstream, into PROJECT-INSTRUCTIONS.md.
- **A domain rule for this project** -> PROJECT-PROFILE.md.
- **A project fact** -> handoff brief.
- **A decision with alternatives** -> ADR.
- **A teaching moment** -> session log.

Two failure modes to watch:

**Silent repetition.** The same correction three sessions running means the
harvest isn't happening. Three occurrences is the threshold -- write it down or
stop calling it a preference.

**Instruction bloat.** A one-off doesn't earn a line in the instructions file.
That's what the working agreement's correction log is for. If the instructions
grow past what loads usefully at the start of every session, consolidate --
several specific corrections usually collapse into one general principle.

## Then

5. **Commit in two commits, in this order.** First: WORKING-AGREEMENT.md, any new or changed ADRs, and the session logs. Second: the handoff brief, stamped with the hash of the first commit. Writing the brief and the thing the brief cites into one commit makes the brief unable to name a hash that exists yet, and bin/scaffold-freshness then reports the brief stale at every closeout -- a red check the operator learns to ignore. The stamp is bumped as part of writing the brief, never by hand afterward.
   The stamp line has exactly one form, the one `bin/scaffold-freshness` parses:
   `**Stamped:** <short-sha> (<YYYY-MM-DD>)`, optionally followed by
   ` -- <note>`. **Before the first commit, `bin/scaffold-doc-check` must
   exit 0.** It holds each new document's header, and each revised spec's,
   to its template; checks that every repo-relative path a living document
   names resolves; fails on each required line a planning document lacks;
   and fails on an ADR's `**Review by:**` date that is past, unreadable, or
   more than 730 days out. A non-zero exit means fix the document, not the check. **Before the second commit,
   `bin/scaffold-brief-check` must exit 0.** It checks that every path the brief cites is tracked, that the
   OBJECTIVE is quoted verbatim, that the stamp is well-formed and names a
   real commit, and that every numbered open item of the earlier brief is still
   listed or named on the `Closed this session:` line. A non-zero exit means fix
   the brief, not the check. The commit
   pattern below chains each check to its commit, so neither commit can land
   without its check.
   *Cost: a downstream closeout wrote its stamp as prose; freshness exited 2 at
   the next opening and the check chain skipped the checks after it. The form
   lived only in the brief template, and nothing compared the brief to it.*
6. **Run the export check, when the project has an export.** A release that
   stops at the source repo has shipped nothing -- downstream projects read the
   export, not the source. Run it in the same breath as the freshness check,
   and generate the export if it differs. *Cost: a synced file sat a version
   behind in the export for a day and was found by accident; a later release
   was caught by the export's own leak guard only because someone ran the check
   by hand. Nothing triggers it.*
7. **Before ending, write the "Opening the next chat" block at the end of the
   handoff brief, from the template:** route A, the Claude Code opening, and
   route B, the claude.ai chat with the commands that print the profiles, the
   digest and the brief, and the first message to paste.
   Add any opening check the operator profile names. The next session opens
   from that block with no guessing. A start-of-session step belongs at the
   end of the document the closeout already writes.

   **When the session left work in more than one repo, the brief also states
   the order of work across all of them** -- a decision, never a choice
   offered: each entry names what that session does and why it holds its
   position. The operator cannot weigh one project against another from
   inside one of them. *Cost: a closeout named its own next session, then
   added that another project would serve the objective better; the same
   brief was read two ways in two chats.*

   **A project created during the session has a current brief and an
   opening block before this session ends.** Where the tool that created
   it wrote them, they stand as written; where nothing wrote them, this
   session does. Whatever more its first session needs goes to it as a
   founding letter: a letter between projects like any other, written
   and committed here before that project's first launch. That project's
   entry in the order of work names the letter in the text to type after
   `start`. Where a session may write only in its own repo, the letter is
   the whole route, and the session writes nothing in the new project's
   tree. *Cost: this step once asked the founding session to bring the
   new project's brief current itself. Where a session may write only in
   its own repo, each of those writes was refused; the input went by
   letter, and the step still named the refused route.*

   **What is next is handed over as the commands and text themselves.**
   Every entry in the order of work, and route A of the brief's opening
   block, ends with the step: a line of its own that names the machine
   and says where the command runs (the template's "In your terminal:",
   with the machine added), that session's launch command, then the
   line "Type `start`" and, under it in a block of its own, the exact
   text to type after `start`, if any. Where the session is a claude.ai
   chat, the step is route B's: its commands and the first message to
   paste, as the template has them. The closeout's closing message ends
   with the same step for the next session, and nothing follows it. In
   a claude.ai session that message is one of its own, sent after the
   operator reports step 8's paste done: the re-paste stays the last
   thing this session asks for, and the next session's step is the
   first thing of the next. A description is not a step: "carry the
   letter" or "open from the brief's block" names no command.
   *Cost: an order of work gave two steps as descriptions; neither
   named a command, and the operator was misdirected by both.*
8. **Last, for a claude.ai session: re-paste the Instructions field.**
   Required, not an open item -- see below. A Claude Code session has no
   field; its closeout says so in one line.

## The commit pattern

```bash
git add WORKING-AGREEMENT.md docs/decisions/ docs/session-logs/
bin/scaffold-doc-check && git commit -m "session NNN: short description"
git log -1 --format=%h   # stamp the brief with this

git add docs/planning/handoff-brief.md
bin/scaffold-brief-check && git commit -m "session NNN: handoff brief" && if GIT_TERMINAL_PROMPT=0 GIT_SSH_COMMAND='ssh -o BatchMode=yes' timeout -k 5 120 git push </dev/null; then echo "push: ok"; else rc=$?; echo "push exit: $rc (124 is a timeout, 137 a kill after it)"; (exit "$rc"); fi
```

**The push is a network step.** It is bounded (`timeout -k 5 120`) and
taken off the terminal (`</dev/null`, `GIT_TERMINAL_PROMPT=0`,
`BatchMode=yes`), so a credential or host-key prompt fails at once
instead of holding the terminal. `push: ok` is the success line; `push
exit: N` carries git's code, 124 for a timeout, 137 for a kill after
it. The project's own pre-push hook runs inside the bound, so a hook
that runs for minutes reads as a timeout. Hand the push over in this
form, whole.

## The required last step: re-paste the Instructions field

This step belongs to a claude.ai session, whose Instructions field is a copy.
A Claude Code session reads the three files live through `CLAUDE.md` and has
no field to paste; its closeout says so in one line.

**This is not an open item, and it does not get logged for later.** It has
already been identified and skipped across multiple consecutive sessions --
not because it's hard, but because it always sat last in a list of
carryovers that felt optional. It isn't optional. It is the last thing this
ritual asks for, on purpose, so nothing that follows it in a session can
bury it again.

**No tool performs this step.** `PROJECT-INSTRUCTIONS.md`, `OPERATOR-PROFILE.md`,
and `PROJECT-PROFILE.md` live in git; the AI project's Instructions field has
no API. Nothing on any machine you own can read or write it. The only
transport is a human pasting. `bin/scaffold-freshness` checks the other two
hand-moved documents in this practice; it cannot check this one.

So the assistant's part of this step is not "do it." It is:

1. **Hand over the command that prints all three files, plus a digest** --
   never the assistant's own reproduction of their text. The assistant has
   read those files; retyping them from that reading puts model output into
   the Instructions field in place of what git holds, and a paste that came
   from the model cannot afterward be checked against the model. A partial
   paste is one way to get this wrong; a fluent, complete, subtly wrong one
   is worse, because it looks right.

       cat PROJECT-INSTRUCTIONS.md OPERATOR-PROFILE.md PROJECT-PROFILE.md && printf '\ninstructions-digest: %s\n' "$(cat PROJECT-INSTRUCTIONS.md OPERATOR-PROFILE.md PROJECT-PROFILE.md | sha256sum | cut -d' ' -f1)"

   The digest is the last line pasted and covers the three files only, not
   itself. The next session's load check echoes that line verbatim and the
   operator compares it to one generated fresh:

       cat PROJECT-INSTRUCTIONS.md OPERATOR-PROFILE.md PROJECT-PROFILE.md | sha256sum | cut -d' ' -f1

   A stale field carries a stale digest and fails loudly. An assistant
   reporting from memory instead of reading cannot produce 64 matching hex
   characters. This also closes what version markers could not: two of the
   three files carry no version line at all, so the marker check can only
   ever pass on one of them. The digest does not care what is inside them.
2. **State plainly: the session is not closed until these are pasted.** Not
   "when convenient." Not carried forward as an open item -- naming it as an
   open item is exactly how it has been skipped before. It is named as the
   literal last thing standing between this session and done.
