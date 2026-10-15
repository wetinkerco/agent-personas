# agent-personas

A portable roster of coding-agent personas with clear write scopes, real standards, and explicit handoffs. Named after Brooklyn Nine-Nine characters so each role carries a crisp working prior instead of generic assistant tone ([why](GUIDE.md#4-why-a-character)).

## The roster

| Persona      | Role                                                            | Writes          | Edits code? |
| ------------ | --------------------------------------------------------------- | --------------- | ----------- |
| **Santiago** | Plans. Presses on the _why_, scopes, writes the spec            | `docs/specs/`   | no          |
| **Jake**     | Implements. Makes code idiomatic and proves it with gates       | source          | **yes**     |
| **Holt**     | Reviews. Spec gate, multi-lens review, definition-of-done gates | `docs/reviews/` | no          |

Only Jake edits source. Santiago opens the work and Holt closes it, so nobody reviews their own diff.

## Install

**Claude Code plugin:**

```
/plugin marketplace add wetinkerco/agent-personas
/plugin install precinct@wetinker
```

**Any harness (from your repo root):**

```bash
curl -fsSL https://raw.githubusercontent.com/wetinkerco/agent-personas/main/install.sh | sh
```

`install.sh` writes canonical files to `.agents/`, symlinks `.claude/`, and stamps `VERSION` so `--check` detects drift. Re-running upgrades untouched files and preserves your edits unless you pass `--force`:

```bash
install.sh --vendor cursor|none          # pick or skip the vendor symlink dir
install.sh --personas reviewer,planner   # install a subset
install.sh --check                       # report drift without modifying files
```

Manual setup works the same way: copy `personas/`, `commands/`, and `skills/` into `.agents/`, then commit relative symlinks into your tool's directory (for example, `ln -s ../../.agents/personas/reviewer.md .claude/agents/reviewer.md`) so `.agents/` stays the single source of truth.

## Write your profile

If you used `install.sh`, edit `.agents/profile.md`. If you used the plugin, pull the template first:

```bash
mkdir -p .agents
curl -fsSL https://raw.githubusercontent.com/wetinkerco/agent-personas/main/templates/profile.md -o .agents/profile.md
```

Fill in your gates, lenses, spec/review paths, spec-worthy triggers, and codebase hazards. Without a profile, personas still run by inferring gates from build and CI files and reporting what they couldn't verify. See [`templates/profile.md`](templates/profile.md) and [`examples/profiles/typescript-react.md`](examples/profiles/typescript-react.md).

## Specialize with skills

Personas never hardcode stack rules; they load them from skills named in your profile. Six universal skills ship with the roster (`ticket-writing`, `spec-driven-development`, `mermaid-diagrams`, `clean-code`, `security-expert`, `commit-conventions`). Add repo- or stack-specific skills from the template:

```bash
cp -r .agents/templates/skill .agents/skills/effective-<your-language>
```

Wire the new skill into your profile's lens table. See [`templates/skill/`](templates/skill/), [`examples/skills/effective-go/`](examples/skills/effective-go/), and [GUIDE §9](GUIDE.md#9-anatomy-of-a-skill).

## Deliberately omitted

- **No stack skills in this repo.** Language and framework skills (`effective-go`, `effective-typescript`) live in the repos that use them.
- **Specs are optional.** Set `Specs: none` in `.agents/profile.md` to skip the spec document while keeping the *why* check.
- **No orchestrator or state machine.** Handoffs are markdown artifacts linked by a shared slug, and you stay the scheduler.

## Guide

Read [GUIDE.md](GUIDE.md) for the authority chain, persona anatomy, handoffs, ranked ladders, skill authoring, and harness mapping.

## License

MIT.
