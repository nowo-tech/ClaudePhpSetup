# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.2.2] - 2026-12-13](#122---2026-12-13)
- [[1.2.1] - 2026-10-21](#121---2026-10-21)
- [[1.2.0] - 2026-10-13](#120---2026-10-13)
- [[1.1.13] - 2026-10-09](#1113---2026-10-09)
- [[1.1.12] - 2026-09-27](#1112---2026-09-27)
- [[1.1.11] - 2026-09-03](#1111---2026-09-03)
- [[1.1.10] - 2026-08-24](#1110---2026-08-24)
- [[1.1.9] — 2026-08-20](#119--2026-08-20)
- [[1.1.8] — 2026-08-18](#118--2026-08-18)
- [[1.1.7] — 2026-08-04](#117--2026-08-04)
- [[1.1.6] — 2026-07-22](#116--2026-07-22)
- [[1.1.5] — 2026-07-16](#115--2026-07-16)
- [[1.1.4] — 2026-04-08](#114--2026-04-08)
- [[1.1.3] — 2026-04-08](#113--2026-04-08)
- [[1.1.2] — 2026-04-08](#112--2026-04-08)
- [[1.1.1] — 2026-04-08](#111--2026-04-08)
- [[1.1.0] — 2026-04-08](#110--2026-04-08)
- [[1.0.0] — 2026-04-08](#100--2026-04-08)

## [Unreleased]

### Changed

- Dependency updates (2026-12): composer/composer 2.11.4+ (PKSA-t92s-1vck-jm9n).

## [1.2.2] - 2026-12-13

### Changed

- PHP 8.6 support in CI (stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and a forward-compatibility workflow runs the suite on PHP 8.6.

### Documentation

- README: GitHub stars badge added to the badge row, before Coverage (REQ-DOCS-004).

[1.2.2]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.2.2

## [1.2.1] - 2026-10-21

Dependency refresh, wave-1/wave-2 REQ compliance (Rector 8.2 level, release-check chain, full wizard coverage, security docs). See [UPGRADING](UPGRADING.md#to-121).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — canonical issue and pull request templates, README documentation list order (extras under Additional documentation), CONTRIBUTING Cursor Agent queue settings (REQ-IDE-006), tables of contents on long docs.
- Rector targets the PHP 8.2 floor (`LevelSetList::UP_TO_PHP_82`, REQ-CS-003); applied its suggestions (`QuestionTree` and `InteractiveSetup` are `readonly` classes; `ProjectDetector::rectorMajorFromConstraint()` is an instance method).
- `release-check` starts with `ensure-up` and runs the new `check-open-prs` target (`.scripts/check-open-prs.sh`, REQ-MAKE-002 / REQ-REL-003).
- Coverage: `QuestionTree` and `InteractiveSetup` are no longer excluded in `phpunit.xml.dist`; new tests cover the optional wizard branches (REQ-TEST-003).
- `docs/SECURITY.md`: threat model, mitigations and logging sections, AI security audit item in the 12.4.1 checklist (REQ-SEC-001 / REQ-SEC-002); `.github/SECURITY.md` follows the canonical policy template (REQ-SEC-003).

### Fixed

- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).

[1.2.1]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.2.1

## [1.2.0] - 2026-10-13

### Added

- PHP 8.5 support: recognised by the detector (`>=8.5` no longer capped to 8.4), offered by the wizard, and tested in CI (matrix 8.2–8.5).

### Fixed

- Rector major detection parses the constraint instead of searching for `1.`: `^2.1.0`, `^2.0.1` or `~2.1` are now detected as Rector 2 (were 1); `^1.0 || ^2.0` → 2, `>=1.0 <2.0` and `^0.x` → 1.
- `FileGenerator` counts a file only after it was actually written, reports `Failed to write: …` for each failure, prints `Finished with errors: … N failed.` and `claude-php-setup` exits with code 1 when any file could not be written. `generate()` now returns the number of failed files.
- Removed the dead `$binPath` lookup (and the unused Composer reference) from `Plugin`.
- `docs/INSTALLATION.md` listed PHP 8.1 although Composer requires `>=8.2 <8.6`.

[1.2.0]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.2.0

## [1.1.13] - 2026-10-09

### Changed

- **Doctrine ORM SortDirection:** the `/make-repository` command template now uses the global `\SortDirection::Descending` enum instead of the string `'DESC'` in QueryBuilder `orderBy()` (doctrine/orm 3.7 deprecation, https://github.com/doctrine/orm/issues/11313), and lists the rule in the repository requirements.

### Dependencies

- Dev tooling: `phpstan/phpstan` 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, `rector/rector` 2.7.0, `phpunit/phpunit` 11.5.57, `friendsofphp/php-cs-fixer` 3.95.27, `igor-php/igor-php` ^0.10 (v0.10.1), `nowo-tech/phpstan-frankenphp` v1.2.3, Symfony console/finder v7.4.20.

[1.1.13]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.13

## [1.1.12] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.1.12]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.12

## [1.1.11] - 2026-09-03

### Fixed

- **FrankenPHP / PHPStan:** `FileGenerator` accepts an optional `basePath` instead of relying on `chdir()` (worker-safe).
- **CI:** drop obsolete PHP 8.1 from the test matrix (composer requires PHP ≥8.2).

### Changed

- **Deps (dev):** bump `rector/rector`, `friendsofphp/php-cs-fixer`, `composer/composer`; align Composer `platform.php` with PHP 8.2.

[1.1.11]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.11

## [1.1.10] - 2026-08-24

### Changed

- Raise minimum PHP to **8.2** and sync README badge (REQ-SF-001).
- **Makefile:** detect Docker Compose V2 (REQ-MAKE-010).
- **QA:** add `phpstan-frankenphp` extension (REQ-CS-005).
- **README:** FrankenPHP-friendly worker-mode banner (REQ-DOCS-017).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.1.10]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.10

## [1.1.9] — 2026-08-20

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.1.8] — 2026-08-18

### Fixed

- **CI / Makefile:** `update-deps` include is optional (`-include`) so standalone GitHub Actions checkouts do not fail when the monorepo helper is absent (REQ-MAKE-009).

## [1.1.7] — 2026-08-04

### Fixed

- **CI:** run workflow on `master` (default branch), not only `main`.

## [1.1.6] — 2026-07-22

### Changed

- GitHub Actions dependencies bumped: `actions/checkout` v7, `actions/cache` v6, `actions/github-script` v9, `softprops/action-gh-release` v3.

## [1.1.5] — 2026-07-16

### Changed

- Console banners in the Composer plugin notice and interactive wizard for more consistent alignment and spacing.

### Added

- Contributor [Code of Conduct](../CODE_OF_CONDUCT.md) and Spec Kit / spec-driven development docs.
- Git hygiene (REQ-GIT-001): `commit-msg` hook, `make check-no-cursor-coauthor`, and a CI job that rejects Cursor co-author trailers.

## [1.1.4] — 2026-04-08

### Added

- New optional wizard output: `CLAUDE-USAGE.md` (practical usage manual for Claude in the repository).
- New generation question in **Files to Generate**: create usage manual with requirements, initialization steps, and how to run commands/agents/skills.

## [1.1.3] — 2026-04-08

### Changed

- Interactive CLI prompt UX refined: fixed arrow-key redraw artifacts in single-choice prompts (no duplicated `Enter number` lines).
- Confirm prompts now reliably accept single-key `y`/`n` in interactive terminals after arrow-key navigation mode.
- Quality tool labels in the wizard are more explicit: Rector uses `version 1/2` and PHPStan uses `level 0..9/max`.

## [1.1.2] — 2026-04-08

### Added

- Interactive single-choice navigation now supports `↑`/`↓` + Enter in TTY terminals (numeric selection is still supported).

### Changed

- Symfony wizard versions expanded to include `7.3`, `7.4`, and `8.0`.
- Symfony upgrade flow now asks for **current version** first and then a **higher target version** (`upgrading to`), avoiding confusing downgrade-looking prompts.
- Added English PHPDoc comments across `src/` and `tests/` classes/methods where missing.

## [1.1.1] — 2026-04-08

### Fixed

- Publish Composer binary metadata via `"bin": ["bin/claude-php-setup"]` so `vendor/bin/claude-php-setup` is created correctly in consumer projects.

## [1.1.0] — 2026-04-08

### Added

- **Skills:** `.claude/skills/<name>/SKILL.md` for `php-quality`, `php-testing`, `rector-workflow`, `api-security`, `doctrine-data`, `docker-dev`, `ci-pipeline`, and optional `observability` / `mcp-tools` when enabled in the wizard.
- **Examples:** `examples/` with README, workflow and prompt samples (optional generation step).
- **CLAUDE.md — Operational** section when relevant (API style, Docker, CI, observability, MCP notes).
- Slash commands: `/qa-gate`, `/docker-exec`, `/migration-review`, `/api-security-review`.
- Sub-agents: `laravel-expert`, `security-auditor`, `performance-php`.

### Changed

- Test suite: **100%** line coverage on included `src/` paths (see `phpunit.xml.dist` for exclusions such as interactive CLI orchestration).
- `composer.json` **branch-alias** `dev-main` → `1.1-dev`.

## [1.0.0] — 2026-04-08

### Added

- Interactive CLI wizard (`vendor/bin/claude-php-setup`)
- Auto-detection of framework, tools and testing setup from `composer.json`
- `CLAUDE.md` generation with sections for:
  - Stack overview and key commands table
  - Symfony 5.4 / 6.4 / 7.x best practices
  - Laravel 10 / 11 / 12 best practices
  - Rector 1.x and 2.x workflow guide
  - PHPStan levels 0–max guide
  - PHP-CS-Fixer guide
  - GrumPHP guide
  - PHPUnit testing guide
  - Pest testing guide
  - Doctrine ORM guide
  - Twig template guide
  - PHP 8.1–8.4 best practices
  - Code review guidelines
  - Symfony upgrade guide (any minor → any minor)
- Slash commands: `code-review`, `rector-dry`, `rector-run`, `phpstan`, `cs-fix`, `test-run`, `test-write`, `twig-review`, `make-entity`, `make-repository`, `make-service`, `make-command`, `symfony-upgrade`, `grumphp-check`
- Sub-agents: `php-architect`, `test-writer`, `refactor-agent`, `symfony-upgrader`, `doctrine-expert`
- Composer plugin notification on `post-install-cmd` and `post-update-cmd`
- `--overwrite` flag to regenerate existing files
- `--dir` flag to target a custom project directory
- Heredoc dedentation — source code indented templates produce clean output

[1.1.7]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.7
[1.1.6]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.6
[1.1.5]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.5
[1.1.4]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.4
[1.1.3]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.3
[1.1.2]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.2
[1.1.1]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/ClaudePhpSetup/releases/tag/v1.1.0
