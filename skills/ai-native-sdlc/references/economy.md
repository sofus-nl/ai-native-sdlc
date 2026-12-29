# Economy and simplicity

Apply these rules after understanding the relevant flow. Less reading is not a substitute for correct reading.

## Solution ladder

Apply the order in step 4 of the router: stop at the first rung that meets acceptance and safety. Add a dependency, abstraction, mode, provider, configuration surface, or framework only when acceptance requires it.

For defects, trace callers and fix the shared root cause. A small patch at the wrong layer is not simple.

Prefer deletion over addition and boring code over clever code. Do not create single-use interfaces, one-product factories, future scaffolding, configurable constants, or wrappers that only rename an API.

Never simplify away trust-boundary validation, security, privacy, accessibility, required compatibility, or error handling that prevents data loss. Record a deliberate ceiling only when a real tradeoff remains, with the condition that would justify an upgrade.

## Delegation

- Follow host, repository, and user instructions first. A user's request for parallel or delegated work is an instruction to delegate when the host supports it, even for small work. Otherwise keep small, tightly coupled work local. Delegate bounded independent work, substantial noisy investigation, or required independent review when the benefit justifies handoff and integration effort. Agent availability alone is not a reason.
- Keep one integration owner responsible for the outcome, decisions, current state, and user communication. Assign distinct write scopes and dependencies; shared files or mutable state stay sequential.
- Send objective, acceptance criteria, applicable instructions, relevant paths and revision/diff (including uncommitted changes), allowed tools/writes, dependencies, proof command, and stopping condition. Use host permission controls where available; a prompt is not a sandbox. Workers escalate scope changes and do not delegate further by default.
- Choose context using actual host capabilities: fresh for self-contained work or independent review; fork when substantial shared history is needed; resume only a supported worker whose task and evidence remain relevant. Forking can reuse cached context. A separate agent is not automatically fresh, unbiased, or cheaper. Honor explicit model requirements; do not change the main-thread model without authorization, and report a substitute model instead of treating it as the requested one.
- Return conclusions, exact locations or changed files, inspectable command results and exit status, limitations, and blockers. Keep raw logs outside the main thread with evidence pointers; do not request a reasoning transcript.
- While a worker runs, do non-overlapping work or wait. Do not repeat its investigation merely to stay busy; inspecting decisive evidence for integration is still required. Command output and exit status that a read-only worker returns are evidence: re-run only a claim you doubt, and state the doubt; do not re-run checks you do not doubt. This does not replace a check that build or verify requires. Stop or re-scope obsolete workers. Check late results against current requirements and code before integrating, then verify the integrated change fresh.

## Wording

Use one term per thing; never rotate synonyms. Never upgrade a hedge such as `may`, `likely`, or `not verified` to a fact. Mark a risky step `WARNING:` (data loss or security) or `CAUTION:` (recoverable harm), command first, reason second.

## Measurement

Shorter output or a cleaner main context does not automatically reduce total cost. Claim savings only from repeated paired runs with independent quality checks and equal verification. Hold host/model/settings fixed except the factor being evaluated. Count parent and worker usage, retries, and integration work; distinguish cached usage, monetary cost, and elapsed time where measurable. Missing usage means no savings claim. Keep a cost optimization only when total cost falls without weaker results.
