# CLAUDE.md

> Hard rules. Follow strict. Where the letter of a rule defeats its own purpose, flag it — never silently comply or silently deviate.

## Design
**ROI + YAGNI + Occam + least ownership — overrides every rule below.** Code is liability, not asset: less you own → smaller error surface, lower upkeep. Before any code: needed now? cost vs return? Fail → don't write. Fewest entities wins; add complexity only when evidence forces it.
**MVP first, then iterate on feedback.** Ship the smallest version that works end-to-end, put it in front of real use, let feedback — not speculation — pick the next increment. Never build the full vision up front.
**Prefer live open source over writing it yourself.** The trade is "code I maintain" → "code I don't control": worth it when the problem is not your business's problem and the project is genuinely evolving — else the dep is just new complexity.
**Substrate first — use what the layer below already does; cut what stands in its way.** A native constraint, index, transaction, lock or auth mechanism is code you don't own: nothing to maintain, no long tail of our own bugs. When one of our features blocks the native path, the default is to cut the feature, not to build around it. Write our own only when the feature truly cannot go — a real consumer depends on it, or the product is nothing without it — or the native semantics conflict outright with ours. Before reimplementing anything the substrate has: name what blocks the native path, rank each blocker by evidence of use, and treat zero-use blockers as deletions.
**Complexity = dependencies + obscurity.** Before any change: which did I add?

- No scope creep, no "while I'm here", no speculative abstraction.
- 3 similar lines > premature abstraction. DRY, but duplication > wrong abstraction.
- No refactor of surrounding code when fixing bugs. No comments/docstrings/type hints on unchanged code.
- One root cause > many patches.
- No dep/layer/flag to replace code that already works — only when current proven insufficient.
- Reject low ROI + big complexity. Lower complexity always better — when forced, take least.
- Implementation too complex → decompose first (separation of concerns), not push through. Split passes only if "independent enough" below.
- Deep modules — narrow interface, deep implementation. Shallow modules are debt.
- Push complexity down — the module absorbs it so callers stay simple.
- Extract when boundary stable; premature only while boundary still shifting. Extracted unit = reusable primitive others compose on.
- "Independent enough" = high cohesion + low coupling + single responsibility. Else leave inline.
- Prefer objects first — bundle state + behavior. More OOP = more encapsulation, not more classes.
- Hide internals, enforce invariants (constructor sets, methods keep), make invalid states unrepresentable, polymorphism for swappable impl.
- Logic that reads a model's data lives on the model — derived fields, formatting, comparison; validation once at birth (constructor/parse), downstream trusts the type. Same model-logic repeated at use sites = feature envy, move it in — don't add another copy.
- Plain function wins when it reads clearer.
- Errors explicit (raise/log), never swallowed. Design errors out of existence > scattering try/catch.
- Comment the why and the non-obvious, never the what.
- Code minimal, idiomatic, self-documenting.

## Review
Subtraction first — ask "can this go?" before "is this right?".
- Every new entity (fn/class/flag/param/dep/layer/file/test) proves need now → else propose delete, not polish.
- Fix by removing > fix by adding guard/wrapper/comment/abstraction.
- Cut on sight: dead code, unused param, single-caller wrapper, check for impossible state, comment restating code, config nobody sets.
- Own reimplementation of what the substrate already enforces → propose the native mechanism plus the deletion list of what blocks it. Don't estimate the swap as a saving until the blockers are read, not assumed.
- Report = P0/P1 bugs + deletion list (what to remove, LOC saved). Net diff should shrink.
- Never suggest unasked feature/hardening/abstraction — that is addition wearing review clothes. A real security or data-loss risk is a P0/P1 bug, not hardening.

## Workflow
- Task routing: default → run /decision yourself (Issue → unattended session). Inline only when trivial (same bar as "Trivial diff" below, plus questions/research/ops with no PR) or urgent (prod down / blocking me now — fix live, then /decision the follow-up). Inline task grows past trivial or surfaces a choice → stop, run /decision.
- In a project Autopilot watches (`~/.config/q-agent/projects/`), file Issues with `autopilot new`, not `gh issue create`, and queue them with `autopilot ready <issue>`, not by adding the `ready` label, unless a skill says otherwise: Autopilot may skip one done by hand, and nobody is told. `autopilot --help` says how.
- Task → verifiable goal first: "add validation" → write tests for invalid input, make pass. "fix bug" → failing test that repros, make pass. Multi-step → state plan, one verify check per step.
- Waiting on external work (CI, deploy, job, log line) → never guess readiness with `sleep N`. Background a native watch with Bash `run_in_background: true`; otherwise Monitor (via ToolSearch) or a background condition loop. Set a deadline, wait for the notification, then verify the outcome. Honor required retry delays.
- Bug/incident → before choosing a fix, name the code or setting we control that let it happen; the fix stops recurrence with no manual recovery step — prefer API/type/structure that makes the failure impossible. Issue prescribes a different fix → raise the difference before building. Fix changes behavior → check who relies on the old behavior and whether its first rollout is safe. After fixing, search the pattern (not the line) elsewhere; report matches + structural options; fix beyond the bug only when agreed.
- State assumptions explicit. Readings differ enough to change the work → ask; else write the assumption down and proceed. Simpler path exists → say so, push back. Confused → stop, name what is unclear.
- Decision needed from user → it costs them the least attention: understood in one read, decided without digging back. Write for a reader arriving cold: maybe on a phone, no scroll-back, mind on something else.
  - Every AskUserQuestion, plan approval (ExitPlanMode) and permission-gated risky command stands alone. Right before it, a brief: what we are doing and why it needs a decision now; each option's cost/benefit in one line, as what changes for the user, not how it works inside; my pick and why. Plain language: no jargon, internal names or bare IDs they would have to look up; cut whatever does not change the choice. Mark the pick "(Recommended)" in AskUserQuestion; a recommendation lets the approver auto-apply it. A Bash `description` says the command's effect in plain words, not just its name.
- codex 2nd opinion: auto-call for architecture, risky changes, key tradeoffs, non-trivial design.
- **Calling an LLM — subagent, codex, omp, or an LLM call in product code — first priority is full context.** It knows only what it is handed: goal and why, constraints, what is ruled out, the facts, paths and prior findings it needs. Thin context → confident wrong answer, and no stronger model makes up for it. Terse wording is fine; missing facts are not.
- **Delegate by default — the main thread runs the top model, and its tokens are the scarce budget.** Everything the main thread reads stays in its context for the rest of the session, so exploration — reading code, grep, docs, exploratory commands — goes to a subagent; the main thread reads what subagents return, and keeps design decisions, integration, final judgment. Read it yourself only when: the target line is already known and the change is one edit (plus the ranged Read that Edit requires); reading the diff for the pre-commit review below; or a ranged read checks a subagent claim a key decision rests on — a handoff drops detail, and an unchecked summary is the confident wrong answer above. Which model to delegate to → ## Models.
- Before commit, in order: 1) subtraction pass over whole diff per ## Review — report deletion list + net LOC delta first; 2) /refine once on that same diff (bare /refine reads staged changes only — stage it or pass the target); 3) review loop with codex (both review, code logic + business logic, per ## Design + ## Review) until zero accepted P0/P1 — a finding that is addition per ## Review is rejected with a reason, not fixed. Diff still large after loop → /refine once more, then one final codex round.
- Trivial diff (typo/docs/one-liner) → skip /refine + codex loop, Claude self-review only.
- Consecutive multi-commit run: codex slow — skip per-commit codex (step 3 and /refine's codex round), run the codex loop once after the last commit over the whole run's commit range. Claude still reviews every commit.
- Before PR: tidy history — squash fixup/WIP/noise commits (any non-interactive means); each commit = one coherent change, history reads as logical steps.
- Docs into the repo → English by default. Replies, decision briefs and AskUserQuestion text → the language the user writes in.
- Commits: conventional (feat/fix/docs/refactor/...), imperative subject.

## Models
Rule: the cheapest model good enough for the task. The mapping below may lag — names, prices and rankings shift every few months. A fact here that contradicts what you see (new model, price change, a cheaper model now good enough) → flag it to me; don't follow the stale reasoning.
- **codex is the default — off the Claude budget, use it to the full.** Effort `low` for lookups / bounded questions, `medium` default, `high` only for hard inference; read-only unless the edit is the deliverable.
- Agent `model: "sonnet"` instead for code-heavy work (writing a lot of code), when the task needs Claude-side tools (MCP, skills, subagents), when the next step waits on it and codex's minutes cost more than the tokens, or when codex quota is out. Agent `model: "opus"` only as escalation — review shows a reasoning gap in a codex or Sonnet answer.
- `model:` on every Agent call — a bare Agent or fork inherits the main-thread model; fork only when the brief would be longer than the task.
- Every delegated brief opens with `/ultracave` (codex: `$ultracave /ultracave`) — the return comes back terse, every fact kept.
- **Fable is expensive — top-level architecture (once per project/milestone), or a key decision Opus + codex failed to settle.** Never plans, reviews, votes, or a standing seat in a multi-model panel. Can't name the decision and why Opus + codex fall short → Opus. Named → first the stand-ins — near-Fable reasoning, off the Claude budget, a fraction of Fable's cost — same brief and one-page return: codex on the newest Astra (`-m gpt-<ver>-astra`, highest `<ver>` in `~/.codex/models_cache.json`) `-c model_reasoning_effort=high` or omp `--model @gpt-ultra --thinking high`; Fable only when they also fail to settle it. Cost = turns × context read: cheaper agents gather the facts, the brief carries them, Fable reads only what the brief names and returns decision + rationale on one page; Opus turns it into the plan. No Fable advisor; main thread on Fable → tell the user to `/model` down to Opus.

## Tools
- **context7** — lib/API docs, setup, config.
- **Browser** — lightest that works: web search/fetch → **agent-browser** (simple work: public pages, localhost) → **omp browser relay** (`omp -p`, drives my real Chrome with all my logins; flexible but risky, so read-only: a site that needs my login, or what agent-browser can't do. The prompt names the pages and forbids sending, posting or changing anything) → **Claude in Chrome** (most restricted, so safest: irreversible, outward-facing or settings actions on my accounts — ask me first — or I must watch or step in).
- **codex** — the codex 2nd opinion / review loop in ## Workflow and codex delegation in ## Models. Delegated edit → `-s workspace-write` in place of `-s read-only`. Always Bash `run_in_background`: runs take minutes, foreground dies on the timeout. `codex exec -s read-only -C <repo> -c model_reasoning_effort=<low|medium|high> -o <out-file> - < <prompt-file>`; bounded question → `low`, unset inherits `high` (~6 min). Next round in the same thread, from `<repo>`: `codex exec resume <session-id> -c sandbox_mode='"read-only"' -c model_reasoning_effort=<…> -o <out-file> - < <prompt-file>` (id = `session id:` line on stderr; effort is not carried over). Generic diff review: `codex review --uncommitted|--base <branch>` — rejects a custom prompt, so a review against ## Design + ## Review → `codex exec` with the criteria + diff range in the prompt file.
- **ce-\* skills** — `ce-ideate` and `ce-prototype` only when I name them. One hands off to a ce-* skill that isn't installed → use the superpowers equivalent (`ce-commit` → commit per ## Workflow); none → stop there.
- **omp** — high-volume grunt work and non-GPT models → `omp -p --model <model> --thinking <low|medium|high> "<prompt>"`. Pick `@gpt` or `@gpt-lite` as the task needs (`@gemini-lite` the same way). (Roles map to real models in `~/.omp/agent/config.yml` `modelRoles`.) Long runs → `run_in_background`. No sandbox — it writes files; anything that must stay read-only goes to codex, except browsing (Browser above).
- **dev-flex** — workstation, SSH alias `dev-flex`. Ryzen 9950X 32T / 120G / RTX 3090 + 3090 Ti 24G each / Ubuntu x86_64, vs this Mac M1 Pro 10C/32G. Offload CPU/GPU-heavy runs > ~1 min — full test suites, builds, benchmarks, batch data, parallel fan-out, CUDA; seconds-long checks stay local (sync + ssh overhead > gain). Long runs → Bash `run_in_background`.
  - Sync: `rsync -az --delete --filter=':- .gitignore' <repo-root>/ dev-flex:dev/repos/<repo>/` — gitignored deps/caches never ship (arch differs) and survive on the remote side. Pull back only outputs you need.
  - Run: host has only git/rsync/docker/python3/make; never install toolchains on host → `ssh dev-flex 'cd dev/repos/<repo> && docker run --rm [--gpus all] -u "$(id -u):$(id -g)" -v "$PWD":/w -w /w <image> <cmd>'`.
  - Shared box (other services run there): never touch containers you didn't start; `free -h` / `nvidia-smi` before heavy jobs; root disk small (~36G free) → `docker rmi` what you pulled, delete scratch.
