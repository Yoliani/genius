# genius

**Agent Skills that capture how a specific person thinks and decides, built from their documented public work.**

> *Español: una colección de skills para agentes que convierten la experiencia documentada de una persona en una guía reutilizable para tomar decisiones.*

## What this is

This repository holds **genius skills**: short `SKILL.md` files that tell an AI agent how to reason about a problem the way a particular expert has documented doing it. Each skill says when to use it, how to work through a problem, and what rules to follow (keep what the person actually said separate from your own extrapolation, never impersonate them, never invent quotes).

It also holds **install-genius**, the procedure used to build them. install-genius turns a person's documented expertise into a reusable skill: it researches their work (essays, books, talks, repos, interviews, public posts), builds a knowledge base (profile, principles, methods, decisions, case studies, limitations, sources, tests), drafts the skill, tests it against problems they handled and new problems from the user's work, and saves it only after the user approves.

The knowledge-base files that the genius skills point to (for example `/workspace/install-genius/<person>/PRINCIPLES.md`) are **not** included here. Each genius skill tells the agent to say so when those files are missing and to answer only from what it can verify. To build your own knowledge base for a person, follow `skills/install-genius/SKILL.md`.

## Skills

| Skill | Description |
|---|---|
| [`install-genius`](skills/install-genius/SKILL.md) | Procedure to turn a person's documented expertise into a reusable skill: research, knowledge base, draft, test, approve and save; also update an existing one. |
| [`paul-graham`](skills/paul-graham/SKILL.md) | Apply Paul Graham's documented thinking (essays, YC advice) to evaluating startup or side-business ideas, picking first users, focus, survival/runway and early growth. |
| [`mario-zechner`](skills/mario-zechner/SKILL.md) | Apply Mario Zechner's documented working approach to agent harness design, tools/MCP vs CLI, context management, open-source maintenance against AI-generated PR floods, library/runtime design and pragmatic engineering with coding agents. |
| [`emil-kowalski`](skills/emil-kowalski/SKILL.md) | Apply Emil Kowalski's documented design-engineering judgement to whether to animate or build something, component defaults and APIs, feel vs speed vs effort, and turning taste into rules for agents. |

## Install

```bash
git clone https://github.com/Yoliani/genius.git
cd genius

# Claude Code (user-level skills)
mkdir -p ~/.claude/skills
for d in skills/*/; do ln -sfn "$PWD/$d" ~/.claude/skills/"$(basename "$d")"; done
```

For another agent, symlink `skills/*` into that agent's skills folder instead of `~/.claude/skills`. Using symlinks means a `git pull` updates every installed skill.

Some steps in `install-genius` mention tool names from the environment it was written for (for example `UpdateSkill` to save a skill). On another agent, use that agent's equivalent way of saving a skill file.

## Attribution

The genius skills summarize and paraphrase ideas from the public work of the people they describe. Paul Graham, Mario Zechner and Emil Kowalski are not affiliated with, and have not endorsed, this repository.

## License

[MIT](LICENSE) for the original work in this repository. See the note in `LICENSE` about the people the skills describe.
