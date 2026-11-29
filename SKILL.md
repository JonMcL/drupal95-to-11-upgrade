---
name: drupal95-to-11-upgrade
description: Upgrade or rerun a Drupal 9.5 site upgrade to the latest stable Drupal 11. Use for Drupal 9.5-to-11 upgrade, migration, or preparation requests, including Composer, DDEV, Drush, contributed and custom extensions, and a required Drupal 10 intermediate stage. Discover the site and supported path, preserve the chosen database, use an isolated copy, and verify both upgrade milestones.
---

# Drupal 9.5 to latest stable Drupal 11

Perform a repeatable, site-specific upgrade on isolated copies, not on the
source site. Drupal major versions cannot be skipped: upgrade Drupal 9.5 to
Drupal 10, apply and verify its updates, then upgrade to Drupal 11. Drupal 11
requires the Drupal 10 database to have completed updates through at least
10.3; verify current upstream guidance before choosing exact milestones.
Resolve the latest **stable** Drupal 11 release at execution time, not the
latest version Composer happens to resolve under the site's old constraints.

Read `reference/upgrade-guide.md` for current authoritative sources,
compatibility checks, Composer guidance and verification details. Keep
site-specific details and credentials out of the skill; use an untracked,
access-controlled file based on `site-params.example.env` if helpful.

## Safety and interaction

- Never modify the source database, supplied dump, source files, or main DDEV
  project as part of the upgrade. Preserve uncommitted changes and ignored
  files; do not assume a worktree contains them. Do not commit, tag, deploy,
  delete environments, or change the main project unless separately asked.
- Ask which source is intended for every run: a supplied database dump or the
  current main DDEV database. Confirm its provenance and compatible code
  revision. A dump alone does not establish Drupal version. If unknown or
  inconsistent, stop and ask. An export from DDEV is not permission to change
  the source database.
- Export or copy the chosen database into a new standalone canonical dump,
  checksum that actual copy, and verify it before import and at the end.
  Protect dumps and copies as sensitive site data. Snapshot or back up the
  isolated destination immediately before each import, update, config
  import, or other destructive operation, and verify recovery is possible.
- Use a separate code checkout/worktree and separate database. A separate
  DDEV project name is not sufficient: verify settings, mounts, private and
  public files, environment variables, database connection and external
  services are isolated. Copy necessary files instead of sharing writable
  directories. Disable outgoing mail, scheduled jobs, webhooks, payment and
  other production side effects; if this cannot be demonstrated, stop.
  Protect sensitive dumps and access to the disposable site.
- **ASK** before modifying custom modules or themes, changing a profile,
  replacing/uninstalling features, changing site configuration, applying
  patches, accepting meaningful config changes, or any other consequential
  choice. Describe the affected functionality and proposed change. Do not
  modify contrib code directly or suppress errors.
- Do not carry out the old Drupal 8 `media_entity` 1.x migration here. If
  discovery establishes that migration remains incomplete or legacy 1.x
  data still requires it, stop and explain the prerequisite; normal core
  Media or an unrelated compatible contributed module is not by itself a
  blocker. Never delete or bypass data or schema updates to force progress.
- A failed preflight, dependency resolution, update, integrity check or test
  is a blocker. Investigate; report evidence and ask where a behavioral
  choice is needed. A successful Composer solve alone is not proof of a
  functional site. Don't use `--ignore-platform-reqs`, silently remove
  patches/modules, or install with `--no-plugins`.

## Phase 0: Discover and plan

1. Establish exact code version, Git state, enabled extensions, install
   profile, source database provenance and whether code and DB match.
   Identify the current branch, commit and relevant tags, and inspect local
   changes. **ASK** the operator which Git ref or commit represents the
   intended Drupal 9.5 starting code, unless they already explicitly supplied
   it. Present the discovered candidate and exact version as evidence, not as
   an assumed choice. Resolve the confirmed ref to a commit and record it as
   `BASELINE_REF`; do not automatically select HEAD, a tag or the latest
   commit. Ask separately which database source to use as required above,
   then confirm that database was produced by compatible code and that this
   code/database pair is the intended starting state. A Git ref identifies
   committed code, not any uncommitted or ignored changes: account for those
   explicitly and ask if their role is unclear. If the ref, source provenance
   or pairing cannot be established, stop and ask before creating a worktree
   or importing or modifying a database.
   Record baseline pending updates, errors, content counts, key routes,
   configuration status, public/private file storage, integrations, and
   expected behavior. Determine whether current state and update path are
   supported; stop if not.
2. Discover the latest stable Drupal 11 core release from current official
   release information and cross-check Composer package metadata, excluding
   dev, alpha, beta and RC releases. Record the version and date. Recheck
   immediately before final verification; if unavailable or blocked, report
   that latest cannot be verified or installed, rather than silently
   downgrading. Select a current supported Drupal 10 intermediate release and
   any necessary intermediate versions based on actual core and contrib
   update paths; do not skip a major or its pending database updates.
3. Inventory Composer constraints, lock and patches; installed/enabled core,
   contrib, custom and profile code; removed themes/modules and CKEditor
   plugins; PHP extensions, database, Composer, Drush and deployment/runtime
   requirements. Use compatibility tools where available and inspect
   results; metadata and a `core_version_requirement` edit alone are not
   proof of compatibility. Establish feasible Drupal 9, 10 and 11 runtimes
   and the moment to change PHP, checking real runtime as well as Composer's
   `config.platform` and target-host requirements.
4. For DDEV, **ASK** the human operator which PHP version to use for the
   upgraded environment, offering PHP 8.4 as the default. Confirm the choice
   before changing DDEV configuration; a default or example parameter is
   not approval. Check it against the exact target release, extensions and
   deployment requirements, and use a separate compatible runtime for any
   earlier milestone if needed. If 8.4 is incompatible, explain why and ask
   for a supported choice rather than proceeding with it.
5. Agree on a safe path and ask about unresolved feature or dependency
   tradeoffs. If no compatible release or verified patch exists, stop rather
   than delete functionality or claim completion.

## Phase 1: Preserve the source and build isolation

1. Choose a new protected backup directory. For a supplied dump, copy it
   without overwriting an existing file; for main DDEV, export to a separate
   file using `ddev export-db`. Hash the resulting canonical file, and verify
   its checksum and readability. Never import over the source database.
2. Prepare an isolated code copy of the confirmed `BASELINE_REF` revision. Account
   explicitly for necessary local changes, dependencies, settings and files;
   do not copy credentials or point at production services. If dependencies
   need installation, use the baseline lock and compatible PHP and Composer;
   verify scripts, plugins and patches before running them.
3. In DDEV, configure a distinct project and independent database and files;
   verify the actual connected database, project root, settings, mounts, and
   outbound service isolation before starting updates. For other environments,
   use equivalent independent infrastructure and backups; don't assume DDEV.
   DDEV commands, including `ddev exec`, can start or recreate containers:
   confirm their actual network behavior first and recheck isolation afterward.
   Never assume a manual network disconnection survives a DDEV restart.
   Snapshot the destination, import the canonical copy, then check baseline
   Drupal bootstrap, code/database pairing, pending updates and content.
   Preserve the dump and source; fail closed if isolation is uncertain.

## Phase 2: Prepare and upgrade to Drupal 10

1. Check pending Drupal 9 core and contributed updates and their supported
   upgrade paths. On the isolated copy, apply any necessary preparation
   updates in supported order with a backup first and verify each stage.
2. Check extensions removed in Drupal 10, including themes and CKEditor 4,
   against what is actually enabled. Research replacements, data migration,
   text formats and module-specific update paths. **ASK** before replacing or
   removing functionality. Check custom code and installed profiles; do not
   merely change declared compatibility.
3. Prepare Composer constraints for a supported Drupal 10 milestone and a
   compatible Drush, modules, themes and PHP version. Check patch
   applicability, Composer plugins and scaffold overrides. Resolve conflicts
   with dry runs and targeted `composer why-not`; install only after reviewing
   changes. Do not rely on version numbers copied from another site.
4. Verify actual runtime and `composer check-platform-reqs`; snapshot and run
   pending database updates; rebuild caches as appropriate. Confirm Drupal 10
   boots, no updates remain, critical content and functions work, and core
   updates through at least 10.3 have run. Save a recoverable Drupal 10
   checkpoint before starting Drupal 11.

## Phase 3: Prepare and upgrade to latest stable Drupal 11

1. On verified Drupal 10, re-evaluate compatibility, runtime, extensions,
   patches and deprecated/removed core features. Follow official handling for
   any enabled removed modules and obsolete extensions; **ASK** about changes.
   Check custom code and profile behavior again.
2. Select Drupal 11-compatible dependencies and a compatible Drush. Ensure the
   actual PHP, extensions, database and Composer platform support the exact
   target release. Review plugin permissions and scaffold changes; current
   Drupal 11 releases may need additional Composer plugins. Use Composer dry
   runs and `why-not` to resolve the exact target; stop if it cannot be
   installed without an unapproved compromise.
3. Apply reviewed changes in the isolated copy, verify a reproducible Composer
   install and actual platform requirements, then snapshot and run all
   database updates. Verify cache rebuild, successful Drupal bootstrap and no
   pending updates. Compare installed core version to the independently
   discovered latest stable Drupal 11 release, not merely a `^11` constraint.

## Phase 4: Validate and report

- Check content/entity counts and representative content, media and files,
  routes, login, editor, themes, custom functionality and site-specific
  workflows. Review status requirements and logs, run existing automated
  tests, and exercise cron or integrations only when their isolated side
  effects are understood and approved. Note pre-existing versus new issues.
- Capture complete machine-readable config status and export active config to
  a separate preview directory. Compare parsed YAML recursively, ignoring
  mapping order but preserving sequence order; inspect meaningful creates,
  deletes, values, sequences and lost permissions. Include untracked files.
  Ask before changing repository sync configuration. Configuration import is
  a separate DB-changing action: show the complete semantic change set, ask
  before import, snapshot immediately beforehand, and verify post-import
  active configuration against sync. `config:import --diff` prompts and is
  not a dry run; validation alone does not establish behavioral safety.
- Recheck the canonical dump checksum and source isolation. Report source and
  milestone versions, latest-release evidence, checks, config changes,
  security/audit issues, limitations, and blockers. Never imply success if
  the actual release or functionality remains unverified.
- **ASK** before removing the isolated worktree, DDEV project or backups.
  For reruns, choose and verify the source again and repeat from a fresh
  canonical dump; reuse milestones only if their provenance, compatibility,
  updates and checks are verified.

This procedure is an experimental starting point, not a guarantee of
production readiness. A site-specific upgrade still requires staging,
recovery planning, functional testing and a separate deployment decision.
