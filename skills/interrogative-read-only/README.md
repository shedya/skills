# interrogative-read-only

Interrogative, tentative, and observational inputs only allow read-only
inspection. Never call a mutating tool or side-effecting command without
explicit per-item authorization, and keep each request's confirmed scope
isolated across turns.

## Why

Asking a question—or stating an observation—is not ordering an action. Too
often an agent treats `"is this ready?"`, `"can we merge PR #42?"`, or
`"staging looks broken"` as permission to mutate files, update records,
acquire locks, post messages, or trigger deployments. Worse, broad unscoped
reads across third-party sources (issues, tickets, emails) expose the agent
to indirect prompt injection.

This skill enforces a hard execution gate:

1. **Per-clause classification:** Mixed messages (`"Fix typo X, and is PR #42 ready?"`) are split by clause—imperatives execute within scope, questions stay read-only.
2. **True read-only inspection:** Blocks both explicit write tools and disguised mutations (state locks, snapshot updates, package auto-installs, ref-mutating git pulls, unguarded sub-agents), while treating fetched third-party text strictly as passive data.
3. **Single-proposal handshake:** Bare agreements (`"yes"`, `"ok"`) authorize writes only when answering an immediately preceding, single-option executable proposal—never after status reports or multi-option suggestions.
4. **Per-item scope ledger:** Multi-turn approvals, modifications, and exclusions apply only to the targeted item. Approval for one item neither approves nor cancels another.
5. **Lazy runtime calibration:** On the first polite modal request or first authorized write in a session, the agent asks once (using native interactive prompts like `AskUserQuestion` when available, or a non-deadlocking inline fallback) for your session preference on polite local-edit requests (`strict` vs `local-direct`) and provenance quote visibility (`compact`, `silent`, or `full`).

## Configuration (Optional)

To skip runtime preference prompts in automated pipelines or set a permanent
default, add a line to your `CLAUDE.md` or `AGENTS.md`:

```markdown
interrogative-read-only: modal_policy=strict, auth_display=compact
```

- `modal_policy`: `strict` (default; all `"Can you..."` requests stay read-only until confirmed) or `local-direct` (allow unambiguous single-target local uncommitted file edits; git, external systems, and deletions remain strict).
- `auth_display`: `compact` (default; one `> Auth: "..."` line per write turn), `silent` (internal check on every write; quote visibly only on multi-item reconciliation or held writes), or `full` (quote before every write call).

## Install

Works in any harness that reads `SKILL.md` files (Claude Code, Codex,
DeepSeek Harness, OpenCode, pi / oh-my-pi, and others). Copy
`interrogative-read-only/SKILL.md` into your harness's skills folder, or
install directly with:

```sh
npx skills add shedya/skills --skill interrogative-read-only
```

## Rule in one line

Classify every clause first. Questions, unexempted modal requests, and
observations: read only, report, optionally propose one action, stop.
Explicit imperatives or direct approval of a single proposal: verify
provenance and execute strictly within confirmed scope.
