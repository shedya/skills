# skills

Personal collection of agent skills.

## Skills

- [interrogative-read-only](skills/interrogative-read-only/) — Interrogative inputs only allow read-only inspection. Never call a mutating tool on a question; only an explicit imperative instruction may execute a write.

## Install

```sh
npx skills add shedya/skills
```

Or install a single skill:

```sh
npx skills add shedya/skills --skill interrogative-read-only
```
