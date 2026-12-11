# code-simplify

Zero-regression code simplification and ablation refactoring skill for AI agents.

Reviews and simplifies **uncommitted changes**, the **current branch**, or an **entire project** to measurably improve **UX** (User Experience), **DX** (Developer Experience), and **AX** (Agent Experience)—while flagging risky deletions before touching external contracts, sensitive boundaries, or dynamic dispatch.

## Why

Code accumulates dead branches, speculative abstractions, boolean flag soups, duplicate type definitions, and hand-rolled utilities faster than teams clean it up—especially in AI-assisted workflows. Blind deletion, however, risks breaking subtle contracts or high-stakes domain invariants.

This skill structures simplification around three guardrails and five review dimensions:

### Core Guardrails

1. **Zero regression:** Preserve all existing behavior, public contracts, edge cases, and tests.
2. **Value-driven (UX / DX / AX):** Keep only edits that concretely improve user experience, developer experience, or agent readability/modularity.
3. **Restraint and safety:** Flag suspected dead code touching external contracts, accounting/settlement, risk-control/security/isolation boundaries, or dynamic invocation instead of hard-deleting without proof; avoid adding heavy dependencies.

### Review Dimensions

1. **Minimalism & ablation study:** Consolidate duplication, cut dead code and pass-through layers, and test non-core logic/configs/guards with _"Does anything break if this is removed?"_
2. **Ecosystem reuse & type-first:** Check manifests (`package.json`, `go.mod`, `Cargo.toml`, etc.) and stdlib first; replace heavy hand-rolled utilities with existing dependencies and derive types (`typeof`, `ReturnType`, `z.infer`, native traits/types) instead of duplicating them.
3. **Architecture layering, file splitting & naming:** Follow `AGENTS.md` / `CLAUDE.md` / `DESIGN.md`, split oversized mixed-responsibility files into cohesive domain modules, and fix misleading names.
4. **Implicit state machines & error handling:** Replace boolean flag combinations with explicit states (TS discriminated unions, Go enums, Rust data-carrying `enum`/typestate); remove redundant `try-catch`, error swallowing, and duplicate null checks.
5. **Frontend & user copy (when applicable):** Extract business logic out of views, reduce redundant DOM nesting, align with styling conventions, and keep user-facing copy concise without leaking internals.

## Scope Options

Specify one of three scopes when invoking the skill:

- `uncommitted` (`未提交代码`): Working tree changes (`git diff HEAD` + relevant untracked files).
- `branch` (`当前分支代码`): Current branch diff against its merge base.
- `project` (`整个项目代码`): Full codebase (or a narrowed module/directory).

## Install

Copy `code-simplify/SKILL.md` into your harness's skills directory, or install with:

```sh
npx skills add shedya/skills --skill code-simplify
```

## Workflow in One Line

Resolve scope (`uncommitted` / `branch` / `project`), read manifests and architecture docs, output a prioritized diagnostic list (marking risky items), refactor incrementally without regressions, and verify with typecheck, lint, and tests.
