# symfony-scaffolder

Scaffolds production-ready Symfony bundles with modern PHP. See `SKILL.md` for **Symfony 7.4 LTS vs Symfony 8** baselines and conventions.

> **Maintenance:** Keep `.claude/skills/symfony-scaffolder/SKILL.md` and `.codex/skills/symfony-scaffolder/SKILL.md` identical.

## Installation

This skill is installed as a repository-local skill. It activates automatically when working within this project directory.

**Claude Code:** `.claude/skills/symfony-scaffolder/SKILL.md`
**Codex:** `.codex/skills/symfony-scaffolder/SKILL.md`

## Usage

Trigger the skill by asking to scaffold a Symfony bundle:

```
scaffold a new UserBundle with User entity and CRUD operations
create a symfony bundle called NotificationBundle
generate a bundle for handling payment processing
bootstrap a new Symfony bundle with events and commands
```

## What Gets Generated

A complete bundle structure including:

- **Bundle class** with DI extension and configuration
- **Controllers** with `#[Route]` attributes and constructor injection
- **Doctrine entities** with typed properties and `#[ORM\*]` attributes
- **Repositories** extending `ServiceEntityRepository`
- **Services** as `final readonly` classes with constructor promotion
- **Form types**, **event listeners**, and **console commands** (optional)
- **Optional API patterns** (payload mapping, JSON, `#[IsGranted]`, invokable controllers) when requested
- **PHPUnit test stubs** (default: per class; API-only bundles may lean on functional tests)
- **Config files**: `services.yaml` and `routes.yaml`

## Target Stack

Choose based on the host app (see `SKILL.md` **Target baseline**):

- **Symfony 7.4 LTS** with **PHP 8.2+**, or **Symfony 8.x** with **PHP 8.4+**
- Doctrine ORM with attribute mapping (ORM 3 / DBAL 4 patterns as appropriate)
- PHPUnit for testing

## Author

- **Author:** aiherrera
- **Version:** 1.1.0
- **Created:** 2026-05-01
