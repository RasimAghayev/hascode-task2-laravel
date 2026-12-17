## Description

Briefly describe **what** this PR does and **why**.

## Related Issue

Closes #

## Type of Change

- [ ] `feat` — New feature
- [ ] `fix` — Bug fix
- [ ] `refactor` — Code restructuring (no behavior change)
- [ ] `perf` — Performance improvement
- [ ] `test` — Test changes
- [ ] `build` — Build system / dependencies
- [ ] `ci` — CI/CD changes
- [ ] `docs` — Documentation
- [ ] `chore` — Maintenance
- [ ] `revert` — Revert a previous commit

## Verification

**Commands run locally** (must pass before opening PR):

```bash
composer install && npm install && npm run prod && php artisan test
```

**Exit code**: 0

**Test output summary**:
```
(paste key output from php artisan test, npm run prod, etc.)
```

## Checklist

- [ ] Description explains *what* and *why*
- [ ] Related issue linked (`Closes #123`)
- [ ] Change type identified above
- [ ] Verification command + exit code provided
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Risk/rollback plan described below
- [ ] No AI attribution in commits, PR title, or description

## Risk Assessment & Rollback Plan

**Risk Level**: Low / Medium / High

**What could go wrong?**:


**Rollback steps**:


**Monitoring after deploy**:

## Screenshots / Demo

(If UI changes)

## Additional Notes

Anything else reviewers should know?