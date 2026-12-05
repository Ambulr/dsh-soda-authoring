# dsh-soda-authoring

**English** | [中文](README.zh.md)

A **skill package**: a handbook the model can follow directly for "how to write a skill or a plugin for DeepSeek Harness".

It ships no tools and listens to no events — the Host-side `apply()` is empty. Everything lives in `skills/dsh-soda-authoring/SKILL.md`.

## The problem it solves

DSH's plugin machinery has a lot of sharp edges, and **most of them do not error — they fail silently**:

- a skill one level too deep (`a/b/SKILL.md`) → never loads, while the panel may still say "installed"
- a camelCase key in the frontmatter → **the whole skill is dropped**, leaving one log line
- `name` that does not match the directory name → the `skill` tool reports unknown
- adding a dependency to the profile but forgetting the entry in `dsh.profile.bundles` → the plugin never loads
- hand-editing the profile's `package.json` / `cordis.patch.yml` → every change needs approval, and it is easy to get wrong

The handbook turns all of that into: a 30-second decision (skill or plugin), the priority order of the six skill roots, frontmatter validation rules, the correct order for installing into a profile, patch syntax essentials, and a "symptom → what to check" table for 12 real pitfalls.

## Contents

```
SKILL.md   10 KB, eight sections: decision / where to put it / how to write it / load mechanics / troubleshooting table / plugin anatomy / pitfall table / three lessons
```

## Install

```bash
dsh plugin --profile <profile> add dsh-soda-authoring
```

Or copy `skills/dsh-soda-authoring/` straight into `~/.dsh/skills/` (skills are hot-reloaded; no restart needed).

> A skill directory must be exactly `<root>/<name>/SKILL.md`, one level deep. A `skills/<name>/SKILL.md` nested inside a bundle is installed by the plugin, but **the skill root is only scanned one level deep**, so after installing from the package check that it shows up in `available_skills`.

## Other projects by the author

- [soda-memory-seed](https://github.com/Ambulr/soda-memory-seed) — a memory framework for AI agents (text + git + hands-on judgement)
- [dsh-soda-todo-nag](https://github.com/Ambulr/dsh-soda-todo-nag) — a todo-discipline guard for DeepSeek Harness

## License

MIT
