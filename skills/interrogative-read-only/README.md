# interrogative-read-only

Interrogative inputs only allow read-only inspection. Never call a mutating
tool on a question; only an explicit imperative instruction may execute a
write.

Before dispatching work, keep each request's scope separate across turns.
Approval for one item is neither approval nor cancellation of another.

## Why

Asking "should I merge them?" is not ordering a merge. Too often an agent
treats a question ("can this be merged?", "what's the status?") as
permission to run `git merge`, change issue status, post comments, or message
other agents. This skill draws the line: questions get read-only checks and
a report, then stop. Execution waits for an explicit imperative ("execute
the merge", "merge them", "send it") or a yes to a proposed action.

## Install

Works in any harness that reads `SKILL.md` files (Claude Code, Codex,
DeepSeek Harness, OpenCode, and others). Copy
`interrogative-read-only/SKILL.md` into your harness's skills folder, or
install from this repo with:

```sh
npx skills add shedya/skills --skill interrogative-read-only
```

## Rule in one line

Classify the input as a question or an imperative first. Questions: read
only, report, stop. Imperatives: execute. When in doubt, treat it as a
question.
