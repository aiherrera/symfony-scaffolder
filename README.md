# symfony-scaffolder

Agent skill for scaffolding production-ready **Symfony** bundles with modern PHP: controllers, Doctrine entities, services, tests, and bundle configuration. Baselines and conventions live in [`SKILL.md`](.claude/skills/symfony-scaffolder/SKILL.md) (**Symfony 7.4 LTS** vs **Symfony 8.x**, PHP floors, patterns).

**Version:** 1.1.0

## Repository layout

| Path | Purpose |
|------|---------|
| [`.claude/skills/symfony-scaffolder/SKILL.md`](.claude/skills/symfony-scaffolder/SKILL.md) | Claude Code skill (canonical) |
| [`.claude/skills/symfony-scaffolder/README.md`](.claude/skills/symfony-scaffolder/README.md) | Skill-oriented usage summary |
| [`.codex/skills/symfony-scaffolder/SKILL.md`](.codex/skills/symfony-scaffolder/SKILL.md) | Codex mirror (**must stay identical** to the Claude copy) |

## Installation

### Clone this repository

```bash
git clone https://github.com/<your-org-or-user>/symfony-scaffolder.git
cd symfony-scaffolder
```

Replace the URL with your fork or this repo once published.

### Claude Code

**Global (all projects):**

```bash
mkdir -p ~/.claude/skills
cp -R .claude/skills/symfony-scaffolder ~/.claude/skills/
# or: ln -s "$(pwd)/.claude/skills/symfony-scaffolder" ~/.claude/skills/symfony-scaffolder
```

**Project-only:** copy or symlink the `symfony-scaffolder` folder into `<your-project>/.claude/skills/` so the skill file is `.claude/skills/symfony-scaffolder/SKILL.md`.

### OpenAI Codex CLI

```bash
mkdir -p ~/.codex/skills
cp -R .codex/skills/symfony-scaffolder ~/.codex/skills/
```

Or place the same folder under your app’s `.codex/skills/` for a repository-local skill.

### Cursor

Copy the skill directory so Cursor sees a `SKILL.md` inside it:

```bash
mkdir -p ~/.cursor/skills
cp -R .claude/skills/symfony-scaffolder ~/.cursor/skills/symfony-scaffolder
```

For a single project only: `<project>/.cursor/skills/symfony-scaffolder/SKILL.md`.

See [Cursor Agent Skills](https://cursor.com/docs) for how skills are loaded in your setup.

## Usage

Ask the agent to scaffold a bundle, for example:

- *Scaffold a new UserBundle with User entity and CRUD operations*
- *Create a Symfony bundle called NotificationBundle*
- *Bootstrap a bundle with events and console commands*

## Maintenance

Contributions must keep [`.claude/skills/symfony-scaffolder/SKILL.md`](.claude/skills/symfony-scaffolder/SKILL.md) and [`.codex/skills/symfony-scaffolder/SKILL.md`](.codex/skills/symfony-scaffolder/SKILL.md) **identical** (edit one, copy to the other).

## Contributing

1. Change the skill in `.claude/skills/symfony-scaffolder/SKILL.md` (or edit Codex copy and sync back).
2. Mirror the same content to `.codex/skills/symfony-scaffolder/SKILL.md`.
3. Open a PR with a short summary of behavior or convention changes.

## License

See [LICENSE](LICENSE).

## Author

aiherrera
