# Contributing to hascode-task2-laravel

Thank you for your interest in contributing! This document outlines the process for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Report Bugs](#how-to-report-bugs)
- [How to Request Features](#how-to-request-features)
- [How to Submit a Pull Request](#how-to-submit-a-pull-request)
- [Development Setup](#development-setup)
- [Code Style & Standards](#code-style--standards)
- [Review Process](#review-process)
- [AI Attribution Rule](#ai-attribution-rule)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## How to Report Bugs

Before reporting a bug, please check the [issue tracker](https://github.com/RasimAghayev/hascode-task2-laravel/issues) to see if it has already been reported.

If not, create a new issue using the **Bug Report** template. Include:

- **Environment**: PHP version, Laravel version, Node version, database
- **Steps to Reproduce**: Minimal, complete, and verifiable
- **Expected vs Actual Behavior**: Clear description
- **Evidence**: Logs, screenshots, redacted error output
- **Severity**: Critical / High / Medium / Low

## How to Request Features

Feature requests are welcome! Create an issue using the **Feature Request** template. Include:

- **Problem Statement**: What problem does this solve?
- **Proposed Solution**: How should it work?
- **Alternatives Considered**: Other approaches you've thought of
- **Acceptance Criteria**: How do we know it's done?

## How to Submit a Pull Request

### Branch Naming

All feature/fix branches must follow the pattern:

```
<type>/<issue>-<slug>
```

`<type>` is one of `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`, `ci`, `build`, `style`, `security`, `sync`.
The `branch-flow-guard` check rejects any other branch name in a PR into `test`.

Examples:
- `chore/110-governance-baseline`
- `build/42-upgrade-laravel-11`
- `feat/57-add-api-authentication`

Branches are cut from `test` (the integration branch). Changes flow `<type>/<issue>-<slug>` → `test` → `preview` → `main`.

### Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `build`, `ci`, `docs`, `chore`, `revert`

Use `!` or `BREAKING CHANGE:` for breaking changes.

**One logical change per commit.** No "wip" or "fixup" commits in final history.

### Verification Requirements

**Before opening a PR, you must run locally and pass:**

```bash
composer install && npm install && npm run prod && php artisan test
```

**Never use `--no-verify`**.

### PR Checklist

- [ ] Description explains *what* and *why*
- [ ] Related issue linked (e.g., `Closes #123`)
- [ ] Change type identified (`feat`/`fix`/`refactor`/...)
- [ ] Verification command + exit code provided
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Risk/rollback plan described
- [ ] No AI attribution in commits, PR title, or description

### PR Title

The PR title **must** be a Conventional Commit title:

```
feat(auth): add Sanctum token authentication
```

## Development Setup

### Prerequisites

- PHP 8.1+ (Laravel 10 requires PHP 8.1+)
- Composer 2+
- Node.js 18+ and npm
- Database: MySQL/PostgreSQL/SQLite
- Git

### Workflow

```bash
# 1. Fork and clone your fork
git clone https://github.com/YOUR_USERNAME/hascode-task2-laravel.git
cd hascode-task2-laravel

# 2. Create feature branch from 'test'
git fetch origin
git checkout test
git checkout -b <type>/<issue>-<slug>

# 3. Install dependencies
composer install
npm install

# 4. Set up environment
cp .env.example .env
php artisan key:generate

# 5. Run migrations and seeders
php artisan migrate --seed

# 6. Build assets
npm run prod

# 7. Start development server
php artisan serve

# 8. Verify before commit
php artisan test
npm run prod

# 9. Commit (Conventional Commits)
git add .
git commit -m "feat(scope): description"

# 10. Push and open PR to 'test'
git push origin <type>/<issue>-<slug>
# Open PR via GitHub UI or: gh pr create --base test
```

### Code is Written Only in Worktrees

When working via the orchestration system, code is written only inside:
```
projects/worktrees/hascode-task2-laravel/
```

## Code Style & Standards

- **PHP**: Laravel Pint (PSR-12), PHPStan
- **JavaScript/Vue**: ESLint + Prettier
- **Tests**: PHPUnit, Pest
- **Database**: Migrations in `database/migrations/`, seeders in `database/seeders/`
- **Assets**: Laravel Mix (webpack.mix.js)
- **No Dead Code**: Remove unused code after each upgrade

## Review Process

1. **One PR per phase per repo** — each phase produces one PR
2. **Maintainers merge after CI is green** on both GitHub and GitLab
3. **Required checks**: build, lint, test, security scan, dependency audit
4. **Branch protection**: No direct pushes to `test`, `preview`, `main`
5. **Conflict resolution**: If `test` has conflicts, create new branch off `test`, resolve, new PR to `test`

## AI Attribution Rule

**No AI attribution ever.** No co-author trailers, no "generated by AI" markers, no session references in:

- Commit messages
- PR titles
- PR descriptions
- PR/issue comments

Authorship is RasimAghayev's alone. If tooling adds such trailers, strip them before commit (amend locally before push).

## License

By contributing, you agree that your contributions will be licensed under the project's MIT License.