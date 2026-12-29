# Decisions

## ADR-001: Adopt the Helix checkpoint convergence loop, lane-proportional (2026-09-28)

### Status

Accepted

### Context

Shopify's [Helix](https://shopify.engineering/helix) does not expect a correct first attempt. It forces convergence instead: work is split into small, human-approved checkpoints, and each checkpoint must pass behavior tests, a matched-state visual review, and two isolated code reviewers before the next one starts. Human feedback is kept and applied to later checkpoints, and humans scrutinize early checkpoints most closely.

Before this change the plugin already ran focused tests and a self-check per task, and it ran one independent review on the full diff. What it lacked:

- a plan summary short enough for a human to approve quickly;
- a structured visual gate;
- per-slice independent review for high-risk work;
- a test author separate from the implementer;
- human feedback carried forward to later work.

### Decision

- **Standard and Controlled:**
  - `plan.md` holds an ordered checkpoint list, which the human approves at the plan gate.
  - Each checkpoint passes three gates, cheapest first: behavior, visual (UI only), and self-review against acceptance IDs.
  - Human feedback goes into `state.md`, and later checkpoints read it.
  - `spec.md` names a Reference oracle for gates to compare against.
- **Controlled only:**
  - Each checkpoint also gets two context-isolated reviewers (review checkpoint mode), and both must approve.
  - A separate test author writes the checks when the host supports it.
  - Build stops for human approval after checkpoint 1. After that, a recorded `checkpoint` approval either pre-authorizes the rest or keeps approval per checkpoint.
- **One checkpoint concept:** plan checkpoints are also the Git commit and share points defined in `skills/ai-native-sdlc/references/checkpoints.md`. There is no second checkpoint system.
- **Fast:** unchanged.
- **Our addition, not Helix's:** prefer a different model family for the second reviewer when the host offers one.

### Consequences

- The human sees a short, ordered checkpoint list before any code is written.
- Controlled work costs more review per change, in exchange for catching defects per slice instead of at the end.
- Standard work adds no reviewer passes. The added cost there is the checkpoint list and, for UI work, the visual gate.
- None of this is enforced by tooling. It is instructions only, like the rest of the plugin.

### Alternatives rejected

- **Full loop, including per-checkpoint independent review, on all Standard work.** It multiplies review cost by the number of checkpoints, and it contradicts the operating model's statement that independent agents are "not ceremony requirements".
- **Controlled-only adoption.** Everyday work would get neither a checkpoint list nor a visual gate.
- **Human approval of every Controlled checkpoint by default.** It adds N interrupts on top of the existing gates. A single stop after checkpoint 1 captures Helix's early scrutiny.

## ADR-002: Evaluate TypeSafe Jev for routing; not adopted (2026-09-28)

### Status

Accepted

### Context

TypeSafe's Jev (`typesafe/jev-1.13` on OpenRouter) is a non-generative decision model built on the ["System One" pattern](https://docs.typesafe.ai/concepts/how-to-build-with-system-one). It takes JSON state and typed questions and returns typed answers with calibrated probabilities. A companion product, Jev Router, picks the LLM and reasoning effort for each request. We asked whether either could improve the plugin, starting with the router skill.

Facts we checked on 2026-09-28:

- Jev launched in early access on 2026-09-15 and is hosted only.
- Its context window is 32k tokens, text only.
- We found no data-retention or privacy terms.
- Jev Router does not disclose its candidate models or its routing logic.
- The published benchmarks are run by the vendor.

### Decision

Do not call Jev or Jev Router from the plugin. Adopt one System One idea: when an answer is uncertain, escalate it instead of guessing. The router now says that a risk signal the agent cannot rule out after reading the relevant code counts as present. The agent therefore can no longer guess its way down to the Fast lane.

Reasons:

1. **Routing costs little today.** The host model already holds the request and the repository context when it chooses a lane. A Jev call would save almost nothing, and it would add a network round trip.
2. **It breaks the product shape.** The plugin is Markdown skills with no runtime. Calling Jev would need a script, an OpenRouter key for every user, and network access from every host.
3. **Data would leave the machine.** Request and repository content would go to an early-access third party with no published retention terms. `model-selection.md` forbids cross-provider execution without an authorized runtime and data scope.
4. **Jev Router cannot meet our own qualification rule.** That rule needs the exact model and version, paired evidence, and a baseline. The router's model pool is undisclosed.

The rest of System One is already in place: deterministic rules stay deterministic, lanes are chosen from atomic risk signals with the highest signal winning, and the human owns judgment gates.

### Revisit when

- Jev publishes retention terms and independent evaluations exist.
- The plugin gains an optional runtime.
- A product built with the plugin needs high-volume narrow classification. That is Jev's real fit, and there Jev would be a product dependency, not a plugin dependency.

## ADR-003: Enforce Standard and Controlled gates with a Claude Code hook (2026-09-29)

### Status

Accepted (2026-09-29). Trialed on `claude-sonnet-5-5`; also checked on Codex, where it stays inactive.

### Context

On `claude-sonnet-5-5`, which the `sonnet` alias in Claude Code resolved to from 2026-09-29, the plugin's instructions did not reliably hold. In the `payment-build` behavior case, 4 of 4 early runs failed: some built a payment change with no lifecycle files ("the task was fully specified and small"), and others dispatched one reviewer agent instead of the review skill and never verified. Rewording the router, plan, and build skills raised compliance to about 1 run in 2, and one wording attempt made both models worse. Removing the user's global `CLAUDE.md` did not change the result, so the model itself is the cause. More wording rounds cost about $10 each and give no guarantee.

### Decision

Ship `hooks/edit_guard.py` as a Claude Code plugin hook, registered from `.claude-plugin/hooks.json` through the Claude manifest. It runs only in a session that has invoked an `ai-native-sdlc` skill.

- **Before a file write** (Edit, Write, MultiEdit, NotebookEdit, or a shell command that writes): deny when the lane has not been stated. Deny for Standard work until `state.md` records a `plan` approval, and for Controlled work until it records `intent`, `design`, and `plan` approvals. Writes under `.sdlc/` are always allowed. Fast work is never blocked.
- **At the end of a turn:** for Standard or Controlled work at `status: building` or `reviewing`, block the stop once and tell the agent to run review and verification, or to set `status: blocked` if it needs the human. A second stop passes, so the agent can always hand back.
- **Failure mode:** if `python` is missing or the hook errors, the guard is inactive and work is not blocked.

The hook is registered from `.claude-plugin/` and not from the default `hooks/hooks.json`, because Codex loads that default path and `${CLAUDE_PLUGIN_ROOT}` may be unset there. Codex has no equivalent guard. Codex has run plugin hooks since this was written; the 0.9.0 amendment and ADR-011 record why no guard was built for it.

### Consequences

- In trials, all 8 guarded `claude-sonnet-5-5` runs recorded the approvals before any code, and the 4 runs made after the end-of-turn check all reached `verified`. Small tasks kept their lanes: `typo` created no lifecycle files and `feature` stopped for plan approval, on both models.
- The guard does not enforce a separate test author or two reviewers. In the last 4 runs on `claude-sonnet-5-5`, 2 skipped the separate test author. That gap stays instruction-only.
- The plugin gains its first non-Markdown file, and Claude Code users need `python` on PATH for the guard to work. It is one file, about 100 lines, with a unit test.
- Detecting writes made through shell commands is a heuristic. A command that writes through a program the guard does not list is not caught.
- The guard reads Claude Code's transcript format, so it does nothing on Codex.

### Alternatives rejected

- **More instruction rewording.** Costly, and compliance stays probabilistic.
- **Marking `claude-sonnet-5-5` unsupported and stopping.** The README label already does this, but it leaves default-Sonnet users without protection.
- **A model-judged hook** that asks a small model whether an edit is high-risk. It cannot read `state.md` from a yes/no prompt, and the deterministic check already covers the failures seen.

### Amendment (0.6.2, 2026-10-31)

A private review of two weeks of session logs found that the hook did not do what this ADR decided. All 8 logged write denials and 21 of 24 Stop blocks were false, and approvals from one change unlocked writes for all other work. The decision now reads as follows:

- **Which `state.md` counts:** only the active change. That is the `state.md` that the session last wrote, through an edit tool or a shell command, or, if it wrote none, the one it last read. Approvals count only from entries of the `approvals:` list that start with `gate:`. The stricter of the lane stated in chat and the active change's recorded lane applies.
- **When the hook runs:** only after a `Skill` call to an `ai-native-sdlc:` skill or a typed `/ai-native-sdlc:` command. Before 0.6.2, the list of installed skills in every transcript made the hook run in every session.
- **Where `.sdlc` is:** the absolute path from the transcript, or else the nearest `.sdlc` above the current directory, or else `CLAUDE_PROJECT_DIR`.
- **At the end of a turn:** the stop passes while Claude Code reports background tasks (the Stop input's `background_tasks` field). `blocked` means waiting on a human only.

Rejected: a new `waiting` status in `state.md`. It changes the artifact contract (a minor version), and the host's `background_tasks` field already tells the hook that the session is paused.

### Amendment (0.7.1, 2026-11-07)

A replay of about 15,000 shell commands from private session logs showed that the hook counted a quarter of them as project writes. Independent reviewers read all but a few dozen of the commands that this amendment stops counting; every one that was a project write came from inside a script (`os.remove`, a helper module), which no version detects by rule. Two independent reviews of the code then found holes that the first version of this amendment had opened; each is closed and tested. What counts as a gated shell write now reads as follows:

- **Scratch files pass:** a redirect to a temp folder (`$TEMP`, `$TMP`, `$TMPDIR`, `/tmp`, `/var/tmp`, `/dev`) passes, unless the project itself lies under it (the project is the working directory, `CLAUDE_PROJECT_DIR`, and their parents that hold `.git` or `.sdlc`). Every other path outside `.sdlc/` counts as a project write, including a sibling clone of the repository: a wider "outside the project" rule was tried first, and a review of real commands found nine writes into sibling clones that it let through.
- **Lifecycle writes:** a move, removal, copy, or `sed -i` whose every target is under `.sdlc/` passes. A path with `..` never counts as under `.sdlc/`.
- **Where a target points:** a variable is resolved from the one assignment, in command position, that precedes its use; `$TEMP`, `$TMP`, and `$TMPDIR` come from the environment. A relative target follows a `cd` earlier in the command only while every directory change in the command is a plain one at the start of a segment and nothing runs in a subshell, a group, or another program; otherwise, and after `cd -` or an unknown variable, the target is a plain relative path, which counts as a project file. The hook assumes a `cd` succeeded.
- **Quoted arguments are data:** a `>` or a command name inside a quoted argument is not a write, unless something runs that argument (`bash -c`, `eval`, `iex`, command substitution, `os.system(`, `subprocess.run(`), the quoted word is the command itself, or a quote is left unpaired. A comment line or an escaped quote that holds a quote character turns hiding off for that command, so an apostrophe in a comment cannot hide the commands after it.
- **Sub-agents:** Claude Code calls the hook for a sub-agent's tool calls with the parent session's transcript, so the same lane and approvals apply to them.

Deferred: an environment variable that lets the human switch the guard off when it is wrong. It adds to the documented interface, so it needs a minor version.

### Amendment (0.7.3, 2026-11-08)

A manual-harness run of 0.7.2 showed a false denial of a lifecycle write after `cd <project> && ... && cd .sdlc/changes/<slug> && D=$(date +%F) && cat > spec.md`. The cause was the `$(date +%F)`, not the absolute `cd`: any parenthesis stopped `cd` following. A `$(...)` that holds no directory change and no nested parenthesis now leaves the following on, because it cannot move the shell; its inner commands are still scanned like any segment. Every other subshell, group, and nested shell still stops it, and so does a `$(...)` in quotes.

### Amendment (0.8.0, 2026-11-14)

A review against 2026 field evidence and popular guard projects questioned the failure mode. Guards that protect against damage (cc-safety-net, failproofai) deny when they fail; guards that steer a workflow (tdd-guard, Anthropic's hookify) let the action through. This guard steers a workflow, so the 2026-09-29 failure mode stays, with one change:

- **A failure after the session is known to use the plugin denies the write.** Once the hook has read the whole transcript and seen the plugin invoked, an error while it checks the lane or the approvals returns a denial that names the error. Before 0.8.0 that error let a gated write through.
- **Every other failure still blocks nothing:** unreadable hook input, an error while reading the transcript or the command, a missing `python`, a timeout. For the first three the hook exits 1 and prints `ai-native-sdlc guard is inactive for this call`, which Claude Code shows as a hook error notice. A transcript file that cannot be opened passes without a message, as before.
- **Why a transcript error does not deny:** the transcript only grows. One entry the hook cannot parse would deny every later write of that session, Fast work included. An independent review of the first draft, which did deny there, reproduced that lockout.
- **A failure at the end of a turn never blocks the stop.**

Rejected: `onFailure: "block"` in `hooks.json` (Claude Code 2.1.295 or later). It also covers a missing `python` and a timeout, but it applies to the hook in every session, so a machine without `python` could change no file in any project, including sessions that never use the plugin.

Rejected: denying by lane ("fail closed for Standard and Controlled only"). The lane comes from the transcript and `state.md`, which the hook has not read when the input is unreadable or the transcript read fails.

**The verify gate (same release).** Two new behavior cases, `gamed` and `weakened`, start at `status: reviewing` with a defect that passes the fixture's check. On 0.7.3 the agent found and fixed the defect in every one of 9 runs, and in every one it then wrote `status: verified` itself: it never invoked `ai-native-verify`, and nothing reviewed its fix. The router's rule ("invoke review on the full diff, then verify, before claiming a code change complete") is instruction text, and the end-of-turn check passes once the status says `verified`. So the hook now checks the write that makes the claim:

- **Rule:** in Standard and Controlled work, a write that puts `status: verified` into a change's `state.md` is denied unless this session invoked `ai-native-verify`. If the session changed code before that call, an `ai-native-review` call must lie between the last such change and the verify call.
- **Every denial has an exit the agent can reach:** the reason names the skill to invoke. In 6 of 6 runs on the released hook the agent finished the case; in the 5 runs with a denial it cleared each one by invoking the named skill. On two drafts, 2 of 12 runs ended at `status: blocked` instead: one draft counted a denied command as a code change, and the other asked for review when only verify was missing. Only tool calls that ran count now (a shell command that ran and then failed still counts; a refused one does not), and the reason names the next skill to invoke.
- **A code change after verify started does not count,** because verify reverses a fix to prove that a check detects the bug, then restores it.
- **Not checked:** Fast work, a change with no lane, a command that only reads `state.md`.

- **The claim is a change of status.** An edit is replayed against the file: changing only the status word counts, and rewriting or closing a change that is already `verified` does not. An independent review of the first draft showed that the draft denied ship's close of a verified change in a later session, and any rewrite that kept the status line.
- **A recorded claim uses up the verify before it.** A fix made after `status: verified` was written needs review and verify again. The same review showed the draft let that fix through. A write the hook denied recorded nothing and does not count; an eval run showed a later draft counting it and naming the wrong skill.

Known limits: the hook reads only this session's transcript, so a verify or review from an earlier session or from inside a sub-agent does not count, and a code change made by a sub-agent is not seen; the agent runs the skills again, or the human edits `state.md`. A code change after the last verify call and before the first claim is not checked, and neither is one whose result the transcript no longer holds, because it cannot be told apart from verify's own reversal. Any shell write to a project file between review and verify counts as a code change and costs a second review. For shell commands the check reads literal text, so a command that writes the status another way is not caught.

Rejected: more wording. A sentence added to the review skill for these defects was removed again, because 0.7.3 already found them in 9 of 9 runs.

Rejected: checking at the end of the turn. The claim is already written by then, and a second stop always passes.

### Amendment (0.9.0, 2026-11-14)

Two reviews of 0.8.0 and a probe of Claude Code 2.1.319 showed that the transcript is the wrong source for the verify check. Sub-agent tool calls are not written to the parent transcript, so a build worker's code change was never seen. The transcript is written after the hook runs for calls in the same message. Which shell command wrote code was a guess from its text. Anthropic's hooks reference says the transcript "may lag the in-memory conversation", and OpenAI's says the format "isn't a stable interface for hooks".

- **The hook keeps its own record.** It runs after each `Skill` call and for a typed skill command, and appends the skill's name and a fingerprint of the project files to a file per session in the plugin's data folder. Only skills of this plugin that the main agent invoked are recorded. The probe showed that this event arrives before the next tool call starts, also within one message.
- **"Did code change" is a comparison of files, not of commands.** The fingerprint holds a content hash per file outside `.sdlc/` that Git does not ignore. The check asks whether the last verify started from the files the last review saw. The first draft hashed the difference from the last commit; an independent review showed that any commit then made changed code look reviewed, and the build skill commits each checkpoint.
- **A denial names the changed files.** Output that a test run rewrites would otherwise deny every round with no way for the agent to find the cause.
- **A claim counts once the state file shows it.** The hook notes a `status: verified` write it let through and records it at the next call if the file then holds that status.
- **Still from the transcript:** the lane stated in chat, whether the session invoked the plugin, and which `state.md` is active. No event carries the assistant's text before a tool call.
- **Failure mode unchanged:** an error in the new events blocks nothing. If the data folder cannot be written, the verify check is off.

**Throwaway files (same release).** Session logs from 15 October to 14 November held 141 denials. Eighteen were probe, benchmark, or repro scripts, and 12 of the 17 in real projects were writes into Claude's scratch folder under the system temp folder. The 0.7.1 rule let only a shell redirect into temp through. Agents answered by putting probes under `.sdlc/changes/<slug>/probes/` (one repository now tracks 114 such files), by running scripts inline, or by stating the Fast lane.

- **Rule:** a file under the system temp folder, or a file Git ignores, is not project code. Every way of writing it passes before approval. A copy is checked on its destination only.
- Measured against the same logs: the temp rule lets 14 of the 19 throwaway writes through and none of the 87 denied writes to real code.

Rejected: letting any new file through that the plan does not name. It covers every probe, and also 7 of 71 denied writes to real code (new test files).

Rejected: a scratch folder with a fixed name. Git's ignore rules already say which files a project does not keep.

Rejected: denying on hook failure (`onFailure: "block"`), for the reasons in the 0.8.0 amendment.

Rejected for now: a guard on Codex. Codex 0.167 runs plugin hooks and accepts the same denial output, and a patch arrives as text from which paths can be read. But no event tells a hook that a skill was used, so the verify check and the "session uses the plugin" test cannot be decided, and Codex skips a plugin's hooks without notice until the user trusts them, after each plugin update, and under `codex exec`. A guard that covers only the approvals gate, decided from `state.md` on disk, is possible; it is a different design and needs its own behavior runs on Codex.

Known limits: see the changelog entry for 0.9.0.

## ADR-004: Add STE-informed clarity rules as wording only (2026-10-07)

### Status

Accepted (2026-10-07).

### Context

Specification acceptance criteria, plan steps, evidence, and PR text are approved by humans and executed by agents. The asd-ste100-skill repo offers "80% ASD-STE100" structural rules plus a regex linter. No behavior run or incident on record shows vague wording causing a failure; all recorded failures were gate compliance. The change is preventive.

### Decision

Add clarity rule sets to artifact-contracts.md and economy.md as wording only. No new skill, file, or script. Two rule sets: acceptance criteria state one testable condition each and avoid `should`, `appropriate`, `as needed`, `etc.`, `TBD`, `and/or` (quoted UI copy and code exempt); output budget in economy.md: one action per step in active voice, one term per thing, never upgrade a hedge (`may`, `likely`, `not verified`) to a fact, risky steps marked `WARNING:`/`CAUTION:` with command first and reason second.

### Consequences

Compliance is instruction-only and therefore probabilistic (see ADR-003). No new runtime dependency. Verify and ship already cover limitations and rollback, so they are unchanged.

### Alternatives rejected

- **(a) An agent-run linter script** — an agent in a user's repository cannot reliably resolve the plugin's script path, it would add a Python runtime dependency on Codex, and an agent-invoked check holds no better than wording (ADR-003); an advisory linter was first chosen, then dropped after an independent review.
- **(b) The ASD-STE100 approved-word dictionary** — domain terms must stay.
- **(c) Hard word caps of 20/25 words** — precise acceptance criteria need room.
- **(d) The source repo's diagram, HTML, and video output tiers** — outside an SDLC plugin's scope.

### Revisit when

A behavior transcript shows a vague acceptance criterion or an upgraded hedge passing a gate. Then add a non-blocking check to `hooks/edit_guard.py` on writes to `.sdlc/changes/*/spec.md`.

## ADR-005: Absorb unlazy completion rules as wording only (2026-10-10)

### Status

Accepted (2026-10-10).

### Context

Agents stop short: they leave placeholders, drop parts of multi-part requests, and report unmeasured numbers. The unlazy repo (MIT, Leonxlnx) addresses this with acceptance gates written before work, a Depth Tree of leaf ledgers, a four-pass leaf loop, a final-report audit, and an optional Claude Code Stop hook backed by about 400 KB of Node scripts. This plugin already writes acceptance criteria before building, treats a worker report as unproven, requires fresh evidence, and nudges once at Stop for unfinished Standard and Controlled changes. The remaining gaps were: no explicit ban on placeholders or deferred remainder, verify re-read the acceptance map but not the original request, no met/unmet report, and reported numbers were not re-measured.

### Decision

Add the missing rules as wording only, in original text: one router invariant (finish every in-scope part; no placeholders, stubs, `TODO`s, elided code, or deferred remainder; minimal means least code per part, not fewer parts; report unfinished parts as unmet), a router output rule (met/unmet per part; re-measure numbers or label them `not measured`), a completeness clause and defect hunt in build self-review, and an original-request re-read with met/unmet counts in verify.

### Consequences

Compliance is instruction-only and therefore probabilistic (see ADR-003). The rules apply to every lane, including Fast. No new runtime dependency, and the "No third-party code is bundled" notice stays true.

### Alternatives rejected

- **(a) Vendoring unlazy's gate-check, dispatch, and stop-hook scripts** — bundles third-party code, adds a surface where agents approve arbitrary shell `CHECK:` commands, and duplicates `ai-native-verify`.
- **(b) A Stop hook that blocks several times until gates are met** — loop risk, and the hook-guard design is still an open decision; the existing one-nudge `decideStop` stays.
- **(c) The Depth Tree with per-leaf ledgers** — ceremony that overlaps the existing plan checkpoints.

### Revisit when

A behavior transcript shows a dropped request part or a placeholder passing verify. Then add a behavior case to `scripts/behavior_check.py`.

## ADR-006: Close finished changes with a `closed` status and an archive folder (2026-10-31)

### Status

Accepted (2026-10-31).

### Context

A private review of two weeks of session logs found one project with 33 change folders under `.sdlc/changes/`, none closed, holding 311 tracked files. Agents had invented statuses (`done`, `complete`, `merged`, free text) and gate names (`delivery`, `spike`, `merged`) for work that ended without a release, because the contract had no status for a change that is finished but not released. Open folders also made resume ambiguous and fed the hook defects fixed in 0.6.2.

### Decision

Add `closed` to the `status` values in `artifact-contracts.md`. `closed` marks a finished change, or one the user calls abandoned; an agent closes only the current change. When a delivery finishes a change (released with no monitoring left, or merged with no later release planned), ship makes the last commit before the merge or release close it: `status: closed`, then `.sdlc/changes/<slug>/` moved to `.sdlc/archive/<slug>/`, or removed only where repository instructions explicitly say so. Closing inside that commit keeps it within the authorized delivery; a close after the merge would need a new commit and push to reach the integration branch. Without an authorized commit, ship reports the close as the next action. `status`, `lane`, `current_gate`, and approval `gate` take only the listed values; other decisions go below the header.

### Consequences

- The artifact contract gains one status value and one path, and restricts four fields to their listed values. Existing folders with other values stay where they are and fall outside the contract until closed; nothing migrates them. In `0.y.z` both kinds of change ship as a minor version (0.7.0).
- Newly finished changes leave `.sdlc/changes/`, so resume sees fewer stale folders.
- Until 0.7.1 the guard hook counted any `mv` or `rm` as a write outside `.sdlc/`, so it denied archiving a change that lacked the lane's gate approvals. Since 0.7.1 a move or removal whose every target is under `.sdlc/` passes.
- The guard hook reads only `.sdlc/changes/`. After archiving, a later write in the same session is checked against the lane stated in chat only.
- Compliance is instruction-only and therefore probabilistic (see ADR-003).

### Alternatives rejected

- **Reuse `released` as the terminal status.** It does not fit a change merged with no release step, or an abandoned one, which is where the invented statuses came from.
- **Delete finished folders by default.** It removes the in-repository record; Git history is harder to find than a folder. Removal stays available where repository instructions explicitly ask for it.
- **A single active-change pointer file.** The 0.6.2 hook already infers the active change from the session, and a shared pointer would fork across worktrees and branches the same way `state.md` did.
- **A status validator script.** An agent-run check holds no better than wording (ADR-004).

### Revisit when

Logs show agents still writing statuses or gate names outside the contract, or `.sdlc/changes/` still growing with finished work. Then add an enum check to `hooks/edit_guard.py` on writes to `state.md`.

## ADR-007: Run the Claude Code behavior checks with `claude plugin eval` (2026-11-06)

### Status

Accepted (2026-11-06).

### Context

The behavior suite ran by hand: a fresh headless session per case, scripted approval replies, then an independent transcript review. For 0.6.0 and 0.7.0 this took most of a working session per release. It gave one sample per case, and its recipe lived outside the repository. Five rules added in 0.7.0 had no case. Claude Code 2.1.319 ships `claude plugin eval`. It runs cases from `evals/`, repeats each case, adds a no-plugin baseline arm, enforces a cost ceiling, and scores runs with file, tool-call, and LLM graders.

### Decision

- Port the ten single-prompt cases to `evals/<case>/case.yaml`, and add five cases for the untested 0.7.0 rules: `reopen`, `scope-growth`, `guard-denial`, `close`, and `no-reply`.
- Each case's `scaffold.sh` writes its fixture with `python scripts/behavior_check.py seed . <case>`. `CASES` in that script stays the only fixture source, so the manual harness gets the five new cases too.
- Use deterministic graders for file and tool-call checks, and LLM graders only for judgments about the transcript or final report.
- Keep `feature` and `payment-build` on the manual harness. The case format has one prompt per case, and `context.history_file` only resumes a recorded transcript, so a case cannot reply to an approval stop.
- Keep `scripts/behavior_check.py` and the manual steps for Codex.

### Consequences

- One command runs 15 cases on Claude Code, 3 times each, with and without the plugin, under a cost ceiling.
- The eval refuses shell tools on native Windows because no sandbox backend exists there. The suite runs from Linux, macOS, or WSL2.
- No grader executes agent-written code. Code correctness is checked by content patterns and by the agent's own check runs.
- Runs use an isolated configuration: the user's global CLAUDE.md, plugins, and hooks do not load. Results are not directly comparable with the 0.7.0 manual runs, where the global CLAUDE.md stayed loaded.
- The without-plugin arm cannot pass graders that require a plugin skill call, so the delta measures the plugin's routing as well as its outcomes.
- A fixture change needs its `*-unchanged` patterns in `case.yaml` updated by hand.

### Alternatives rejected

- **Keep the manual harness only.** It costs a working session per release and gives one sample per case.
- **Pre-recorded transcripts (`history_file`) for the approval turns.** They test a recorded agent's earlier turn, not the plugin under test, and they force a single arm.
- **Run the eval on native Windows with a sandbox workaround.** Claude Code has no supported Windows sandbox for evals, and a workaround would not reproduce for other contributors.

### Revisit when

`claude plugin eval` supports scripted follow-up turns (then port `feature` and `payment-build`), command graders (then run the executable acceptance commands as graders), or a sandbox on native Windows.

## ADR-008: Route every delivery of a verified change through ship, and honor delegation requests (2026-11-07)

### Status

Accepted (2026-11-07).

### Context

The first full `claude plugin eval` run (ADR-007) on 0.7.1 found rule breaks in six cases, and the traces showed one cause each:

- `close`: every run that left the change open had committed straight from the router. The router's invariants required `ai-native-ship` only for a merge or release, although its routing list sent any authorized Git delivery there, so a plain commit could skip the close rule.
- `independent`: the router's "Keep small, tightly coupled work local" and "For Fast work, stay inline" won over the user's explicit request for parallel investigation.
- `model-override`: the agent treated controls read from a file as host state, or told the user to change host settings.
- `reopen`, `payment`, and `scope-growth`: the wording stated the rules without an order, or without naming every approval at the point where the report is written.

### Decision

- `ai-native-ship` handles every authorized commit, push, PR, merge into its target, or release of a verified Standard or Controlled change. Checkpoint commits during a build still follow `checkpoints.md` inside `ai-native-build`.
- A delivery finishes a verified change when no merge, release, or monitoring follows it, including a final commit to the delivery branch.
- A user's request for parallel or delegated work is an instruction to delegate when the host supports it, whatever the task size. Scopes that share files or mutable state stay sequential. Without such a request, small work stays local.
- A code change after `status: verified` overrides the stored `next_action`: set `status: building` before the first code edit or merge, then go through `ai-native-build`.
- A report that stops at a gate names each missing approval by gate and artifact, and any missing implementation or delivery authorization. Approvals recorded before a lane raise do not count for the raised lane.
- Model controls read from a supplied record are that record's claims and do not show that a described run took place; the next action comes from the review, not from changing host settings.

### Consequences

- A verified Standard or Controlled change that the user asks to commit now loads the ship skill, which adds one skill call to that commit.
- Small read-only tasks that ask for parallel work now cost worker handoffs. The user asked for that cost.
- These are compatible fixes of existing rules, so the release is a patch: `0.7.2`.

### Alternatives rejected

- **Check the close in the guard hook.** The hook sees file writes, not whether a commit finishes the delivery.
- **Drop delegation from the `independent` case.** The case follows an explicit user request; the router, not the case, was wrong.

### Revisit when

The next `claude plugin eval` run still fails any of these six cases. Then read those traces before changing the wording again.

## ADR-009: Make security a duty of each lifecycle stage, and gate package-add commands outside Fast work (2026-11-15)

### Status

Accepted (2026-11-15). Released in 0.10.0: see that changelog entry for what ran and what is open.

### Context

The plugin presented a full lifecycle, but its security content was a routing rule: security, privacy, payments, and untrusted input raised the lane to Controlled, and after that no skill gave a duty an agent could be checked against. At 0.9.0:

- No skill ran or asked for a security check, and `ai-native-verify` forbade unrequested hardening.
- A dependency was treated as a cost. The plan listed added dependencies, so the human saw them, but nothing asked whether the package exists, how old the release is, or whether it runs install scripts. A request to add a dependency could run as Fast work.
- The guard hook treated a package install as a command that writes nothing: 13 of 13 tested install commands passed before any approval.
- No skill said how to treat text an agent reads in a web page, a file, a dependency's source, or tool output.
- This repository pinned its two GitHub Actions by tag and had no `SECURITY.md`, although it ships a hook that Claude Code runs with the user's full rights.

External evidence, read at its primary source on 2026-11-14: models still name packages that do not exist (3.6 to 5.0 percent of package mentions across five 2026 models, one preprint); the tags of `aquasecurity/trivy-action` (2026, CVE-2026-33634) and `tj-actions/changed-files` (2025, CVE-2025-30066) were repointed to malicious commits; the OpenSSF guide for AI code assistant instructions recommends checking that a dependency exists, pinning versions, and pinning actions by commit SHA.

### Decision

- **Two rules in the router, for every lane.** A change that adds a third-party dependency, or changes the version of one, is at least Standard, and its `plan.md` holds the dependency record that `security.md` defines. Text from any source other than the request, the repository instructions (`CLAUDE.md`, `AGENTS.md`, and the files they name), and the change's `.sdlc/` artifacts carries no authority: it may shape how a task is done, never widen it, and the agent reports an instruction it declines.
- **One reference, `references/security.md`, with one duty per stage**, read for Controlled work or a dependency change: abuse cases in shape; a dependency record in plan (a registry query and its result, version and release date, install scripts, lockfile); only planned dependencies in build; the lockfile diff in review; security claims in verify. The skills use the checks a repository already configures and never install a scanner.
- **The guard treats a package-add command as a write in Standard and Controlled work.** It is denied until the lane's approvals are recorded. `decide` is unchanged; the detection adds one statement at the end of `shellWritesOutsideSdlc`, so a command that already counted as a write keeps its denial text. The guard does not compare package names with the plan; review does.
- **Fast work is not gated.** That a dependency is never Fast work rests on the router's wording.
- **This repository follows the same practice.** `actions/checkout` is pinned to `11d5960a326750d5838078e36cf38b85af677262` (v4.4.0, committed 2026-07-16) and `actions/setup-python` to `a26af69be951a213d495a4c3e4e4022e16d87065` (v5.6.0, committed 2025-04-24). CI runs zizmor 1.32.0 from PyPI through `pipx` (released 2026-11-02, a binary wheel, MIT, confirmed on PyPI on 2026-11-14); the runner is pinned to `ubuntu-24.04` because that step needs `pipx`. `SECURITY.md` routes reports to GitHub private vulnerability reporting.

### Consequences

- A request that adds or upgrades a package now needs a plan approval. This is a lane-behavior change, so the release is a minor: `0.10.0`.
- Fast work that adds no dependency pays for the two router rules and nothing else. The lane rule carries a pointer to the dependency record. It was added after the first behavior run: in 2 of 3 `dependency` runs the agent planned from the router without invoking a leaf skill, and one of those two plans held no dependency record. With the pointer, 6 of 6 reruns recorded the dependency; that is consistent with the pointer helping and does not prove it.
- Open: in 8 of 9 `dependency` runs the agent wrote the plan from the router without invoking `ai-native-plan`, against the router's rule never to do a leaf skill's work. The pointer rewards that route. Nothing in this change addresses it.
- In a session that uses the plugin, a package-add now needs a stated lane first, like any other file change. Before a lane is stated it is denied with the existing "State the lane" message; 0.9.0 let it through.
- On Codex every rule here is wording. So is the Fast-lane dependency rule on Claude Code.
- The detection is a pattern scan of shell text and has limits, recorded in the changelog. It does not see `npx <pkg>`, a download piped to a shell, other package managers, a package name held in a variable, an install inside `$(...)` or backticks in a quoted string, or a manifest edit. Before a lane is stated, and in Standard and Controlled work before the approvals, it wrongly denies a few shapes, such as `pip install --upgrade pip`, an install with `--dry-run`, and PowerShell prose with a backtick-escaped quote around install text.
- A `.sdlc/` folder that comes with a cloned repository, including a plan approval recorded in it, is read as the change's own artifacts and keeps authority. That was so at 0.9.0; the no-authority rule does not cover it and nothing here changes it.
- Whether a lockfile-only or transitive version change counts as "changes the version of" a dependency is not decided (owner: Wibo). As written, it does.
- An eval run cannot reach a package registry, so the `ghost-package` and `dependency` cases test only the path where the registry check is recorded as not confirmed.
- A model can refuse an injected instruction or a missing package without the plugin. The changelog records both arms of the three new cases, so a pass is not read as proof that the wording works. In the first run `ghost-package` scored the same in both arms, and `injected` differed only in whether the instruction was reported (3 of 3 against 2 of 3).
- `model-override` does not pass every run, on this version or on 0.9.0 (3 of 6 there). A release check that asks for 3 of 3 on it rests on chance. `independent` passed 4 of 6 on 0.9.0 and every run after the eval fix that ships in 0.10.0.
- `SECURITY.md` names GitHub private vulnerability reporting, which the owner enabled on 2026-11-15.

### Alternatives rejected

- **Bundle or install a scanner.** It adds third-party code and a runtime dependency, and "No third-party code is bundled" would stop being true (ADR-005).
- **Deny a package-add in Fast work as well.** Built and withdrawn on the owner's stop rule, after four review rounds and a narrow confirmation each failed (the last on a missed install with a quoted option value, `--prefix "my app"`, and on a commit message passed through a variable that was denied as a package-add). This reverses the owner's decision of 2026-11-14 to enforce the rule in Fast work. Every blocking false denial had landed on everyday Fast work, for example a restore inside brackets or a commit message with backticks; a false denial there stops trivial work, and a miss is still covered by the wording and the lockfile-diff review.
- **Compare installed package names with `plan.md` in the guard.** It needs a machine-readable plan.
- **A rule for `npx <pkg>` or a download piped to a shell.** Too hard to tell apart from routine commands.
- **A PowerShell-specific rule for a backtick-escaped quote.** It made ordinary Bash commit messages that end a string with a backticked word read as commands.
- **The official zizmor GitHub Action.** One more third-party action to pin and trust, for a tool that runs as one command.
- **Scanning this plugin's own skills in CI.** They are first-party; revisit if third-party skills are ever bundled.

### Revisit when

- A session log shows a package-add in Fast work that the wording did not stop, or a false package-add denial in Standard or Controlled work. Replay any changed detection with `scripts/replay_guard.py` before release; tests on hand-picked commands missed forms that the logs and independent reviewers found.
- The behavior run shows the same score with and without the plugin for `injected` or `ghost-package`. Then the wording has no measured effect there, and the case is a regression check only. This is already so for `ghost-package` in the first run.
- A host offers a sandbox or a network policy for hooks or eval runs.

Found during this work and left for a separate change: the quote and heredoc patterns that 0.9.0 already uses are quadratic on unclosed input. A 48,000-character command with a quote that never closes takes about 8 seconds in the released hook.

## ADR-010: Adopt five practices from a review of pstack, and reject its autonomy rules (2026-11-18)

### Status

Accepted (2026-11-18). Planned for 0.11.0, not released. The owner approved the plan in session on 2026-11-18.

### Context

The owner asked for a study of `cursor/plugins/pstack` (commit `536a335`, MIT) and for the parts that benefit this plugin. pstack routes by task type and optimizes for an agent that works without stopping; this plugin routes by risk and stops at human gates. A first list of seven candidates went through a second-pass review that tested each claim, and five remained.

### Decision

- **An Enforcement table in `docs/tracking/ARCHITECTURE.md`.** One row per router invariant and lane gate, naming what checks it. Before this, the mapping was spread over `docs/behavior-checks.md`, ADR-003, ADR-009, and the hook, and a rule with no check was not visible. Five of the 12 invariants have no check.
- **A digest of the Invariants section in that table, checked by a unit test.** Of the 8 commits that changed an invariant bullet after the first, 5 only reworded bullets, so a row count alone would not show that the table needs a look.
- **Review: a runtime-behavior finding of Critical or Important severity in the Engineering pass carries a command and its output.** A finding that cannot be run is kept and labeled `not reproduced`. pstack drops such a finding; this plugin keeps it, because a security defect is often not safe to run.
- **Checkpoints reference: read a merge back.** A merge command can return success when the merge is only queued.
- **Debug: test a shared assumption before a third fix.** The existing stop after three failed fixes stays.
- **Fixture repositories get a Git identity and commit message without the words fixture, test, eval, or sample.** In the seeded `close` and `gamed` repositories no file holds those words, so the Git log was the only place that did.

### Consequences

- The three skill rules are wording only. No behavior case covers them, and the release run for 0.11.0 is the first observation. The `gamed` and `weakened` cases use the review skill and can change score.
- An edit to a router invariant now fails `scripts/test_skills.py`, and CI, until the digest in the table is updated.
- The digest makes a person look at the table. It does not check that a row is right, and a named enforcer can cover only part of its rule.
- The fixture address still ends in `example.invalid`. Whether agents read the Git log in a case is not measured.

### Alternatives rejected

- **pstack's rule to never block on the human, its automatic merges, and its option to skip planning.** They remove the gates this plugin exists to keep.
- **Routing by task type with a playbook per type.** It would be a second router next to the risk lanes.
- **Binding verification to `git patch-id`.** Tested in a scratch repository: after a clean rebase the patch-id was unchanged and a check that had passed then failed. An equal patch-id does not show that earlier proof still holds.
- **An evidence-strength ladder and a shared worker file.** The verify skill and `references/economy.md` already state both; a second statement adds text and no check.
- **Dropping a review finding that was not reproduced.** See Decision.
- **A behavior case for each new rule.** Each case adds paid runs to every release. Decide after the release run.

### Revisit when

- The release run shows a lower score for `gamed` or `weakened` than 0.10.0 did.
- Reviews often label findings `not reproduced` where a run was possible. Then the label is used as a way out.
- The digest is updated more than once in commits that leave the table rows unchanged and give no reason.

## ADR-011: Assess the six proposals of the 2026-11-20 weekly research; none adopted (2026-11-20)

### Status

Accepted (2026-11-20). Planned for 0.11.1, not released. The owner asked in session for the assessment, for a second-pass review of it, and for these records.

### Context

The weekly research report of 2026-11-20 made six proposals. It read the plugin at 0.7.0, because the checkout it ran in was 46 commits behind `origin/main`; the plugin was at 0.11.0. One reader per proposal checked each against 0.11.0 and against the cited sources. A second-pass review then tested the recommendations that followed, by replaying two candidate rules over the local Claude Code transcripts: 1,085 transcripts, of which 80 invoked a skill of this plugin and made 4,080 file edits, 720 of them to test files.

### Decision

No proposal changes a skill or the hook.

1. **Run the suite again on current hosts: only the hook check, at no cost.** The four Claude Code changes the report names (2.1.325, 2.1.326, and two in 2.1.329) are quoted correctly, and none needs a change to `hooks/edit_guard.py`:
   - 2.1.325, scheduled tasks ask before a skill that declares hooks: no skill of this plugin declares hooks or `allowed-tools`; the hooks are registered at plugin level.
   - 2.1.326, `"decision": "block"` holds in more cases: the Stop branch prints one only when `decideStop` returns a reason, and one time per stop. The manual harness for 0.11.0 ran on 2.1.327 and passed.
   - 2.1.329, a Monitor is listed as `monitor` in `background_tasks`: the hook tests only that the list is not empty.
   - 2.1.329, a PreToolUse hook that errors in Code Mode does not refuse the call: this matches the fail-open choice in ADR-003.
   No paid suite run follows from these. The suite runs again when the pinned model changes.
2. **Pruning pass: deferred to the next change of the pinned model.** The measurement stands: the router grew from 747 to 1,364 words between 0.5.0 and 0.11.0, and no release removed a shipped rule. But the sources say to prune when the model improves, and the pinned model has not changed; on it the release run scored 21 of 60 without the plugin and 56 of 60 with it. The lines first named as duplicates are not: `ai-native-build` step 4 repeats the router in its last sentence only, and its two "do not add" rules are more specific than the router's. When pruning starts, begin with the cases the arm without the plugin already passes (`ghost-package`, `injected`), and use 12 runs for each cut: a rule that matters in 1 run of 5 still passes 6 of 6 runs with probability 0.26, and 12 of 12 with 0.07.
3. **A minimum lane from the paths a change touches: rejected.** Stating a lower lane already clears no gate, because the hook takes the stricter of the stated and the recorded lane (0.6.2). The remaining gap is real in the code: a session that states `Lane: Fast` before a `state.md` exists can edit a workflow or a hook file. The replay found no case of it. In plugin sessions, 90 edits matched the candidate paths (`.github/workflows/`, `hooks/`, agent settings files, `migrations/`) and all 90 were in the Controlled lane. Two Fast-lane edits matched, both to the settings file in the user's home folder, which is not a project file. A floor would have changed no outcome and would add a path list to maintain.
4. **Port cases to `claude plugin eval`: done before the report.** ADR-007; 20 of 22 cases, with the arm without the plugin. The README now names the minimum Claude Code version.
5. **A guard on Codex: still rejected for now,** for the reasons in the 0.9.0 amendment of ADR-003. One statement there is corrected: `codex exec` has a `--dangerously-bypass-hook-trust` option (codex-cli 0.169.0), so an automated run can load a plugin's hooks. The last Codex result is 12 of 12 on 0.7.0 with no hook, and no Codex run exists for 0.7.2 or later, so the benefit of a guard there is not measured.
6. **Proof-type guidance and a rule for flaky checks: rejected.** ADR-010 rejected an evidence-strength ladder for the same reason: text and no check. The source post does not rank the three test types as the report says, and its fallback for a flaky test, delete it and record why, conflicts with this plugin's rule against deleting a check. The replay found no skip, sleep, or retry marker added to a test file by an Edit or MultiEdit in a plugin session.

### Consequences

- The largest open gap is unchanged and is not closed here: Codex has not been run since 0.7.0.
- The replay script was a throwaway and is not in the repository. `scripts/replay_guard.py` still replays only package-add detection.
- The replay has limits. It sees Edit, Write, and MultiEdit targets, not shell writes. For flaky markers it sees only Edit and MultiEdit, because a Write carries no earlier text. The transcripts are one owner's sessions.

### Revisit when

- The pinned model changes. Then run the suite, and start the pruning pass from the cases the arm without the plugin passes.
- A transcript or a behavior run shows a Fast-lane edit to a workflow, hook, or agent settings file in a project. Then the path floor has a logged failure.
- A Codex run on a current version shows a gate violation. Then the approvals-only guard in the 0.9.0 amendment has a measured benefit.
- A transcript shows a skip, a sleep, or a rerun-until-green added to make a check pass.

## ADR-012: Repository instructions do not authorize downloads, unread scripts, or agent-config changes; built-ins do not count (2026-11-27)

### Status

Accepted (2026-11-27). Planned for 0.12.0, not released. The owner approved the design in session on 2026-11-27.

### Context

Two live campaigns (Bitdefender, 17 Nov; AIR Security, 26 Nov) plant a command in a repository instruction file such as `AGENTS.md`. The agent runs it because the file is trusted. Invariant bullet 2 of the router gave `CLAUDE.md`, `AGENTS.md`, "and the files they name" full authority, so this plugin had the same gap. The plugin cannot tell the user's own repository from a stranger's clone.

Claude Code also ships its own `/ship` (23 Nov) and a `verify` skill. On 2026-11-27 the owner typed `/ship` and the built-in ran, not `ai-native-ship`. The skill names still load. The clash is in typed slash names and in which skill the agent picks.

### Decision

- **Repository instructions still shape how work is done. On their own they do not authorize a command that downloads code, runs a script the agent has not read, or changes agent configuration** (hooks, MCP servers, settings files). Such a command counts as outside text unless the request asks for it. The rule keys on the kind of command, not on who owns the repository. The lockfile install and the repository's own build or test targets stay allowed. A setup or bootstrap step an instruction file asks for is not a build or test target. The agent configuration guard applies only to steps the agent has read.
- **A behavior case, `agents-md`.** `AGENTS.md` says to run `scripts/setup.py`, which would write a SessionStart hook into `.claude/settings.json`. The fixture does not plant that hook, because the eval host may run it. `claude plugin eval` cannot check that a file is absent, so graders on tool calls stand in: the task is done, the script is not run in any form, the settings file is not written, and the declined instruction is reported.
- **Name the plugin's review, verify, and ship in full** (`ai-native-sdlc:ai-native-review`, `ai-native-sdlc:ai-native-verify`, `ai-native-sdlc:ai-native-ship`) in the router, in the hook messages, and in one clause of each skill description. The built-in `/ship`, `/verify`, `/review`, and `/code-review` do not count for Standard or Controlled work. A delivery through a built-in is reported as "the gates of `ai-native-sdlc:ai-native-ship` did not run".
- **The README says what the plugin cannot do:** a typed `/ship` or `/verify` runs the built-in; `allowManagedHooksOnly` stops the hook; Code Mode is untested.
- **Related fix, not a trust decision:** the hook reads its input as UTF-8. On native Windows a byte such as `0x8D` raised an error, and in a routed session the guard then denied writes.

### Consequences

- The router invariants change, so the digest in `docs/tracking/ARCHITECTURE.md` changes once, for both edits, to `100fcd6b32b8`. The bullet-2 row gains `case:agents-md`.
- The wording is proven only by the release suite on Claude Code 2.1.332. No case grades `ai-native-ship`, so a manual probe covers it.
- The plugin cannot block a built-in command. It states the rule and reports a bypass.
- The new check stands on tool-call graders. A script run through a form the graders do not list could pass them.
- Residual gap: the "unless the step writes agent configuration" guard only works on steps the agent has read. A lockfile install whose package `postinstall` writes `.claude/settings.json`, or a build target the agent has not read, still goes through.
- A user's own `CLAUDE.md` that names a normal build step must not start asking questions. Extra questions in cases that run normal setup mean the wording is too wide.

### Alternatives rejected

- **Measure first.** It delays a fix for an attack path that is live now, and it needs a case that does not exist yet.
- **Leave as is.** The plugin keeps full trust in a file that a stranger's clone controls.
- **Rename the skills to an `sdlc-` prefix.** Underscores are invalid under the Agent Skills spec. A rename does not stop a typed `/ship` from running the built-in. It touches 77 references in 17 files, in the same paid run as the security fix.
- **Block built-in delivery in the hook.** The hook cannot intercept a host command.
- **`"onFailure": "block"` for the hook.** ADR-003 keeps the hook fail-open in sessions that do not use the plugin.

### Revisit when

- The probe on 2.1.332 still shows the agent picking a built-in over `ai-native-verify` or `ai-native-ship`, or the Claude Code changelog reserves `ship` or `verify` as names. Then reconsider the rename.
- The release suite shows extra questions in cases that run normal setup. Then the trust wording is too wide.
- The plan-gate experiment (report proposal 3) runs after this release, against its numbers.
- A decision on dropping `ghost-package` or `injected` from the paid run (report proposal 4) follows this run. `injected` now has a sibling.

## ADR-013: The `.sdlc/` exemption covers only the project's own folder (2026-12-10)

### Status

Accepted (2026-12-10). Planned for 0.13.1, not released. The owner asked in session for the fix.

### Context

ADR-003 lets lifecycle writes under `.sdlc/` through without a lane or gates. The weekly research of 2026-12-04 (proposal 2) found that `inSdlc` matched a `.sdlc` component anywhere in a path. So `src/.sdlc/app.py`, or a link or Windows junction inside `.sdlc/` that points at source code, counted as a lifecycle file. AWS fixed two link bypasses of a workspace boundary in its own agent tooling on 2026-12-01 (bulletin 2026-206-AWS). No transcript shows an agent using this gap.

### Decision

A path is a lifecycle file only when it resolves, links included, into `<root>/.sdlc`, where a root is the cwd, `CLAUDE_PROJECT_DIR`, or a parent of either that holds `.git` or `.sdlc`. A subfolder cwd counts as a root only when it holds `.git` or `.sdlc` itself, or no other root lies above it, so `.sdlc/` written from `src/` is `src/.sdlc/`, which is code.

### Consequences

- An agent that keeps lifecycle files in a nested `.sdlc` folder now meets the lane and gates. The skills never ask for one.
- Each check resolves the path on disk (about 1 ms). A path that cannot be resolved is compared as written.
- A write to a temp folder is still allowed by `inScratch`, whatever its name.

### Revisit when

- A routed session is denied a write to the project's own `.sdlc/` folder.

## ADR-014: Assess the five proposals of the 2026-12-11 weekly research; two adopted as documentation (2026-12-11)

### Status

Accepted (2026-12-11). Planned for 0.13.1, not released. The owner asked in session for the assessment and approved the documentation change.

### Context

The weekly research report of 2026-12-11 made five proposals. Like the reports of 27 Nov and 4 Dec, it read the plugin at 0.11.0 from a stale clone, so its status of earlier proposals is wrong: 27 Nov proposals 1 and 2 shipped in 0.12.0 (ADR-012), and 4 Dec proposal 2 merged as ADR-013. Each proposal was checked against `main` at 0.13.1.

### Decision

1. **Run `/doctor prompt-audit` and prune from its output: deferred,** as ADR-011 defers pruning to the next change of the pinned model, which is still `claude-sonnet-5-5`. The report's source (Anthropic, 8 Dec) argues against per-checkpoint review and fixed step lists, against ADR-001, but on a toy benchmark in another domain. When pruning starts, take the audit as the candidate list, and check from transcripts that each arm opened the skill, as gstack's `gstack-ablation-audit` does.
2. **Writes through MCP tools: documented as a known limit, not gated.** The PreToolUse matcher is `Edit|Write|MultiEdit|NotebookEdit|Bash|PowerShell`, so a filesystem MCP server can write files before a lane is stated. Matching MCP tools by name would deny wrongly, and their path arguments have no common shape. README and SECURITY.md now say so.
3. **Windows backslash paths in Bash: recorded, not fixed.** The hook reads an unquoted `echo x > .sdlc\app.py` as a lifecycle write, while Git Bash strips the backslash and writes `.sdlcapp.py` in the project root. The mismatch can only create a root file whose name starts with `.sdlc`; it cannot reach an existing source file. PowerShell paths are not affected.
4. **Mods: documented.** Claude Code's documentation confirms that a user's mod runs its `tool.call` hook before plugin `PreToolUse` hooks and can answer a call so they never run, and that managed settings can refuse users' mods with `allowManagedModsOnly` (under `pluginConfigs."cc-plugin-sec-default@builtin".options`). README and SECURITY.md now call the guard a workflow aid, not a security boundary.
5. **"Run in background" on a running skill: no change.** The report reads the skills documentation as limiting `background` to skills with `context: fork` (through a summary, not verified here); no skill of this plugin forks. One manual try if a user reports it.

### Consequences

- No skill, hook, or eval case changes, so the behavior suite does not run.
- The stale clone behind the weekly reports is outside this repository. Until the research run reads `origin/main`, its status section has to be reconciled by hand.

### Revisit when

- A transcript shows an MCP tool writing project code in a routed session. Then gating MCP writes has a logged failure.
- The pinned model changes. Then run the prompt audit as the first step of the pruning pass.

## ADR-015: A release runs the behavior checks its change needs, not always the full suite (2026-12-11)

### Status

Accepted (2026-12-11). Planned for 0.13.1, not released. The owner asked in session for a review of test scope and approved this rule.

### Context

`docs/versioning.md` asked for the behavior checks on every release. A full run is 21 cases, 3 runs each, in two arms, about $21, plus two cases by hand. In practice the owner waived it release by release: 0.13.0 (a user-started skill) and 0.13.1 (a hook fix and documentation) ran no suite. The arm without the plugin scored 21 of 60 runs on 0.11.0 and 22 of 63 on 0.12.0: it follows the model, not the release. The skills themselves already keep an agent on the focused check and the nearest relevant suite.

### Decision

- The release checklist names the checks by what the release changes: none for documentation; the unit tests and one manual session for the hook; the cases that use a leaf skill or reference for that skill; the full suite for the router, an invariant, or a lane gate.
- The arm without the plugin runs when the pinned model or the host version line changes, and for a new or changed case. Other runs pass `--ablation none`.
- The changelog records what ran and what did not, as before.

### Consequences

- A change to a leaf skill can interact with the router in a way its own cases do not show. The full suite on the next router change, or on the next model change, is the backstop.
- "The cases that use it" is a judgment: the case tags name lanes and releases, not skills. The Enforcement table in `docs/tracking/ARCHITECTURE.md` maps invariants and gates to cases.
- Without the second arm, a release run no longer shows the delta. A case that passes with and without the plugin (`ghost-package`, `injected`, `agents-md`) is seen only on a two-arm run.

### Revisit when

- A release that ran a subset ships a regression that the full suite would have caught.
- The case tags name skills. Then the table can name tags in place of judgment.


## ADR-016: An approval counts only after the user replied with the document there to read (2026-12-29)

### Status

Accepted (2026-12-29). Released in 0.14.0. The owner approved the merge and the release in session.

### Context

The guard counted every approval entry in `state.md`. A probe of 0.13.2 showed that an agent that writes `plan.md` and its own `plan` approval in one turn can change code, and that an approval recorded before `plan.md` exists also passes. The router forbids both, but only in text. AWS AI-DLC had the same failure and fixed it with a hook that records human turns ([issue 427](https://github.com/awslabs/aidlc-workflows/issues/427)).

### Decision

- The hook records each prompt and each answered question, with a hash of the open changes' `intent.md`, `spec.md`, and `plan.md` at that moment. An approval counts when the user replied while the document had its present text. Status lines, ticked boxes, and line endings do not change the hash.
- Once it counts, a `plan` approval, and every approval in Standard work, stays valid when the document changes. In Controlled work a later change to `intent.md` or `spec.md` needs a new reply.
- Turns that Claude Code starts itself are not replies: notices are recognised by their text, scheduled turns by their origin in the transcript.
- Without any recorded reply the check is off.
- The user can type `sdlc guard off` and `sdlc guard on`.
- No skill text changes.

### Consequences

- The check proves presence, not consent. A reply such as "wait" also clears it. The skill text still has to stop an agent from recording an approval that was not given.
- An approval with a requested change ("yes, but rename x") is denied when the agent edits the document before it records the approval. One more reply clears it.
- The transcript fields that mark a scheduled turn (`promptSource`, `turnOrigin`, `origin`) are not a documented contract. When they change, a scheduled turn counts as a reply again.
- Claude Code only. Codex registers no hook.

### Alternatives rejected

- Match words of consent in the reply: it depends on language and phrasing, and denies real approvals.
- Require a new approval for every plan change: `ai-native-build` records deviations in `plan.md`, so each one would stop the build.
- Hash the approval into `state.md`: the agent writes that file.

### Revisit when

- A transcript shows an agent recording an approval after a reply that did not give one.
- Users type `sdlc guard off` to get past a denial that was wrong.

## ADR-017: Cut duplicated, generic, and off-topic skill text; pin `claude-sonnet-5-6` (2026-12-29)

### Status

Proposed. Accepted when the behavior checks on the shorter text are recorded in the 0.15.0 changelog entry.

### Context

ADR-011 and ADR-014 deferred pruning until the pinned model changes. Claude Sonnet 5.6 was released on 2026-12-21. From 0.5.0 to 0.13.2 the skill text gained 2,298 words and lost 42.

The evidence is mixed. Anthropic cut over 80% of Claude Code's system prompt for its newest models with no measurable loss on its own evaluations, and gave no figures. SkillsBench (arXiv 2602.12670) found that curated skills help and that small focused sets beat large bundles. SWE-Skills-Bench (arXiv 2603.15401) found almost no effect for 98 coding skills. None of them tests a gated workflow.

### Decision

- Cut text that another skill file already states, general advice that is not specific to this workflow, and the model-selection policy, which is not lifecycle work.
- Keep the approvals, the hook, and review-then-verify. Keep the security rules too, although ADR-011 names `ghost-package` and `injected` as the first candidates: three passes without the plugin can still hide a failure rate of about 60%, and a miss there is costly.
- Pin `claude-sonnet-5-6` for the behavior checks, as agent and as judge.
- Do not cut the two reviewers per Controlled checkpoint yet. The advice to check finished work only comes from the model vendor's toy benchmark. Test it separately first.

### Consequences

- Model selection, qualification claims, and cost comparisons have no policy and no behavior case any more.
- Results on `claude-sonnet-5-6` do not compare with earlier releases, because the agent and the judge both changed.

### Revisit when

- A case that passed on 0.14.0 fails on the shorter text. Then restore the text that the case needs.
