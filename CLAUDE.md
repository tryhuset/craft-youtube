# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Local environment: DDEV

This project runs in **DDEV** locally. There is no host-level PHP/Composer
runtime intended for this project — **always run PHP, Composer and Craft
commands through DDEV** so they use the containerized PHP 8.2 toolchain that
matches the `config.platform.php` constraint in `composer.json`.

```bash
ddev start                 # boot the containers
ddev composer <args>       # run Composer inside the web container
ddev php <args>            # run PHP inside the web container
ddev craft <args>          # run Craft console commands
ddev describe              # show project URL / status
```

Do **not** run bare `composer`/`php` against this project — use the `ddev`
prefix.

## What this is

A Craft CMS 5 plugin (`apt/craft-youtube`) that adds a YouTube field type.
It is distributed as a Composer package, not an application — `composer.lock`
exists only to pin the dev/test dependency set and for Dependabot scanning.

- Namespace: `apt\craftyoutube\` → `src/`
- Plugin class: `src/CraftYoutube.php`
- Field type: `src/fields/Youtube.php`
- Service: `src/services/Youtube.php`
- Requires: `craftcms/cms: ^5.0`

## Releasing

1. Bump `version` in `composer.json` (SemVer).
2. Add a matching entry to `CHANGELOG.md` (Keep a Changelog format).
3. Commit, then tag (`git tag vX.Y.Z`) and create a GitHub release.

## Resolving Dependabot alerts

Alerts are almost always against **transitive** dependencies pulled in via
`craftcms/cms`. The plugin itself only requires `craftcms/cms: ^5.0`, so the
fix is usually to bump Craft (and thus its locked deps) via
`ddev composer update`, then commit the updated `composer.lock`.
