# interrogative-read-only

Universal read-only execution gate for AI agents across workspace, communication,
operations, and coding workflows.

Questions, unmarked critiques, diagnostic checks, bare attachments, and
observations allow zero-side-effect inspection only. Every state change requires
explicit per-item and per-level authorization, keeping confirmed scopes isolated
across turns.

## Why

Asking a question, pointing out an error, or uploading a file without instructions
is not ordering an outbound action. Agents frequently misinterpret `"is this
ready?"`, `"formatting wasn't checked"`, `"can we publish this?"`, or a bare file
upload as permission to mutate records, send messages, or push changes.

This skill enforces five safeguards:

1. **Per-clause classification:** Mixed inputs are evaluated clause by clause.
   Unmarked critiques, `check` / `review` requests, observations, and bare
   attachments stay read-only.
2. **Zero disguised writes & no apology-fix reflex:** Blocks indirect state
   changes (auto-drafts, locks, snapshot updates, ref syncs, unguarded
   sub-tasks) and prevents automatic self-initiated fixes after user criticism.
3. **Four blast-radius levels (no cross-level escalation):**
   - **L0 Inspect:** Read, check, verify, compare, preview (zero state change).
   - **L1 Private Draft / Working Edit:** Unsent drafts or uncommitted local
     working files.
   - **L2 Internal Record / Local Commit:** Private persistent records or local
     commits.
   - **L3 Outbound / Shared / Remote / Destructive:** Sending, publishing,
     updating shared resources, pushing, deploying, or deleting.
4. **Single-proposal handshake & per-item ledger:** Bare agreements (`"yes"`,
   `"ok"`) authorize changes only when answering an immediately preceding,
   single-option proposal naming target and level.
5. **Lazy session calibration:** Asks at most once per session (when first
   relevant) for polite L1 edit handling (`strict` vs `private-direct`) and
   provenance quote display (`compact`, `silent`, or `full`).

## Configuration (Optional)

Pre-declare session defaults in your agent or workspace instructions to skip
runtime prompts:

```markdown
interrogative-read-only: modal_policy=strict, auth_display=compact
```

## Install

Copy `interrogative-read-only/SKILL.md` into your harness's skills directory, or
install with:

```sh
npx skills add shedya/skills --skill interrogative-read-only
```

## Rule in one line

Classify every clause first. Questions, critiques, `check` requests, bare drops,
and observations: L0 read-only, report, optionally propose one leveled action,
stop. Explicit imperatives or direct approval of a single proposal: verify exact
level provenance (L1 != L2 != L3) and execute within confirmed scope.
