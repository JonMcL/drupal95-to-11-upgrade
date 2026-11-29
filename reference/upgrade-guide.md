# Drupal 9.5 to Drupal 11: reference

## Authoritative sources

Read the current release notes and requirements at the time of each run:

- [Drupal major upgrade overview](https://www.drupal.org/docs/upgrading-drupal/upgrading-drupal)
- [Drupal 9 to 10](https://www.drupal.org/docs/upgrading-drupal/upgrading-from-drupal-8-or-later/how-to-upgrade-from-drupal-9-to-drupal-10)
- [Drupal 10 to 11](https://www.drupal.org/docs/upgrading-drupal/upgrading-drupal/how-to-upgrade-from-drupal-10-to-drupal-11)
- [Drupal releases](https://www.drupal.org/project/drupal/releases)
- [PHP requirements](https://www.drupal.org/docs/getting-started/system-requirements/php-requirements)
- [Database requirements](https://www.drupal.org/docs/getting-started/system-requirements/database-server-requirements)
- [Deprecated and obsolete extensions](https://www.drupal.org/docs/core-modules-and-themes/deprecated-and-obsolete)
- [Drush compatibility](https://www.drush.org/13.x/install/)
- [Upgrade Status](https://www.drupal.org/project/upgrade_status)

Do not treat examples from upstream guides as safe to run verbatim: inspect
them for your site, especially commands that remove lock files or alter
permissions, dependencies, configuration or data.

## Version and platform discovery

Use Drupal's official release listings or package metadata to determine the
highest stable `11.x.y`, then cross-check availability in Composer. Exclude
prereleases and development branches. For example, inspect
`composer show drupal/core --all` in the isolated environment and compare
official releases; a dependency solver's chosen version is not independently
established as latest. Recheck before declaring success. If official release
or package information is unreachable, state that the target cannot be
verified; do not infer it from a cached lock.

Before each major transition inspect exact release notes and Composer
requirements, PHP extensions and versions, actual DB server and drivers,
Composer, Drush, and contributed module requirements. Drupal's 10-to-11
guide currently requires Drupal 10.3+ and PHP 8.3+; the latest target may
have stricter requirements. `config.platform.php` affects dependency solving,
not the actual PHP binary; verify both using the chosen environment and
`composer check-platform-reqs`. Plan a compatible PHP transition from the
running Drupal 9 runtime rather than assuming a Drupal 11 runtime can run
Drupal 9.

For DDEV, ask the operator to confirm the upgraded environment's PHP version,
with PHP 8.4 as the default proposal. Verify the selected version against the
exact Drupal release, dependencies, extensions, DDEV support and intended
deployment environment before changing the isolated project. If it is not
compatible, explain the conflict and ask for another supported version.
Changing or restarting DDEV can change network connections and side-effect
isolation; re-establish and verify isolation before allowing the copied site
to run. Even `ddev exec` may automatically start or recreate services; verify
the effective network configuration before invoking it, rather than relying
on manual disconnections. If isolation is breached, promptly restore it and
disclose the incident and any uncertainty about external side effects.
Never change the main DDEV project as part of this upgrade.

## Dependencies and functionality

Inventory *enabled* extensions and relevant configuration, but also check
required code dependencies and profiles. Use Upgrade Status or another
appropriate compatibility analysis where feasible. Inspect its findings and
current project releases; compatible metadata is necessary but not a
substitute for code and functional tests. Keep a list of changes and ask
before feature or custom-code modifications. If a necessary compatible
release or patch is unavailable, report the actual blocker.

When considering removal of an apparently unused extension, distinguish an
installed package from an enabled module, active field and display
configuration, and actual current and revision data. Check dependents and
editor workflows; an empty configured field can still represent an intended
feature. Explain the evidence and obtain approval before removing dependent
configuration. Use Drupal's supported field and module uninstall APIs, and
do not remove code while active or deleted field data still depends on it.

For Drupal 10, evaluate removed core modules/themes and CKEditor 4, including
text formats, plugins, and content. For Drupal 11, review removed Drupal 10
extensions, such as Book, Forum, Statistics, Tour, Actions UI and Tracker,
and obsolete extensions. Check the current official list and installed state
at execution time; do not unconditionally uninstall or replace any module.
For core Media, preserve existing data and functionality. This workflow does
not perform a Drupal 8 `media_entity` 1.x migration.

Validate each CKEditor 5 editor/text-format pair after both major updates,
including Source Editing attributes and Media plugin/filter settings. A
previously accepted migration can become invalid under newer core validation.
Before removing an allowed attribute or changing a Media view mode, check
stored content and revisions, explain the effect on rendering and future
editing, and obtain approval.

Review profile constraints and update paths as well as modules and themes.
Keep an explicit decision trail for every replacement, patch, removal, or
profile change. Composer patches must apply to the exact versions installed;
review whether each patch remains necessary and fails visibly if it cannot
apply. Preserve local scaffold customizations and restore appropriate
permissions; avoid broad world-writable permissions.

## Composer and database checkpoints

Construct a site-specific Composer update plan. Align all explicitly required
core packages and any core development packages, Drush, extension
constraints and PHP platform for each milestone; use dry runs and
`composer why-not` to identify conflicts. Review all proposed updates and
plugin permissions. Recent core may introduce new plugins (for example
`symfony/runtime` for Drupal 11.4+); allow only reviewed required plugins.
Do not blanket-unpin all packages, remove lock files, bypass platform
requirements or drop patches as a shortcut. Run `composer install` and
`composer check-platform-reqs` on the actual runtime.

Before a database update, snapshot or export the isolated database and
verify that recovery is possible. Inspect pending updates and site
requirements; run the site-compatible Drush `updatedb`, then confirm no
updates remain and verify core version, bootstrap, logs and core
functionality. A Drupal 10 checkpoint must be both code and database, not
just a Composer lock. Keep it until the Drupal 11 milestone is verified.

If an update fails, retain the log and inspect which updates completed before
resuming; an unsuccessful command can leave a partially updated database.
Resolve the cause rather than rerunning blindly or deleting schema entries.
Check whether the failed update left maintenance mode enabled, and restore
the site's prior maintenance state only after the remaining updates succeed.
If Composer project scripts are unsafe to run, do not execute them; record
the limitation and separately verify a clean install with the approved script
and plugin policy instead of claiming the normal deployment is reproducible.

## Config review

Capture complete Drush configuration status in a machine-readable format
supported by the installed Drush version. Preview `config:export` to a new
directory, not the repository sync directory. Compare the parsed YAML
structures recursively: mapping key order is irrelevant; sequence order,
scalar values and entity creation/deletion are meaningful. Handle added,
deleted and untracked files, and ignore non-config generated directory
files. Inspect permissions lost during updates. Large textual diffs alone do
not demonstrate semantic change.

Verify machine-readable output parses successfully: PHP warnings can appear
on standard output and corrupt JSON. A config entity recreated with a new UUID
can appear as an addition and deletion in Drush status even when a file with
the same name exists in both sets; inspect the parsed values as well.

`config:import --diff` is an interactive import, not a dry run. Validate and
review the complete set of changes, obtain approval, and back up the isolated
database immediately before importing. If post-import active config and sync
still differ semantically, report the drift and ask what to do; do not silently
overwrite either side.
