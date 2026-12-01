---
name: drupal95-to-11-upgrade
description: Upgrade or rerun a Drupal 9.5 site upgrade to the latest stable Drupal 11. Use for Drupal 9.5-to-11 upgrade, migration, or preparation requests, including Composer, DDEV, Drush, contributed and custom extensions, and a required Drupal 10 intermediate stage. Test each milestone in isolation, separately ask before applying it to the main project and database, and verify each handoff.
---

# Drupal 9.5 to latest stable Drupal 11

Perform a repeatable, site-specific upgrade by testing Drupal 10 in an
isolated copy, obtaining approval and applying the verified milestone to the
main project, then testing Drupal 11 in a new isolated copy and separately
obtaining approval to apply it to the main project. Drupal major versions
cannot be skipped: Drupal 11 requires the Drupal 10 database to have completed
updates through at least 10.3; verify current upstream guidance before choosing
exact milestones.
Resolve the latest **stable** Drupal 11 release at execution time, not the
latest version Composer happens to resolve under the site's old constraints.
Prioritize resolving Composer dependencies, completing database updates and
repairing bootstrap or front-page failures at each milestone.

Read `reference/upgrade-guide.md` for current authoritative sources,
compatibility checks, Composer guidance and verification details. Keep
site-specific details and credentials out of the skill; use an untracked,
access-controlled file based on `site-params.example.env` if helpful.
For each run, maintain a protected, persistent milestone ledger as described
in `reference/upgrade-guide.md`, so a pause or new chat does not cause
completed work to be repeated or unverified work to be mistaken for success.

## Reports

Present all human-readable discovery, milestone, validation, recovery and
final reports in Markdown, not HTML. If saving a report, use a `.md` file in
an access-controlled location outside disposable cleanup targets; disclose its
path and omit credentials and raw sensitive site data. This does not change
the machine-readable formats needed for command output or configuration checks.

## Safety and interaction

- Keep the chosen source and main project unchanged while discovering and
  testing each isolated milestone. Ask separately before each main Drupal 10
  and Drupal 11 handoff; approval for one is not approval for the other.
  Preserve supplied dumps and unrelated uncommitted and ignored files. Do not
  commit or tag without explicit authorization, or deploy unless separately
  asked. Offer the optional milestone commit-and-tag decision after each
  verified main handoff.
- Ask which source is intended for every new run: a supplied database dump or the
  current main DDEV database. Confirm its provenance and compatible code
  revision. A dump alone does not establish Drupal version. If unknown or
  inconsistent, stop and ask. An export from DDEV is not permission to change
  the source database.
- Export or copy the chosen database into a new standalone canonical dump,
  checksum that actual copy, and verify it before import and at the end.
  Protect dumps and copies as sensitive site data. Snapshot or back up the
  isolated destination immediately before each import, update, config
  import, or other destructive operation, and verify recovery is possible.
  Before each approved main handoff, protect the main database and affected
  code with separate, recoverable backups.
- Default to DDEV and use ordinary DDEV commands without repeatedly
  researching them; consult help when a command fails or version differences
  matter. Use a separate checkout/worktree and database. Immediately before
  each database or configuration import, database update and DDEV deletion,
  reconcile the intended target with live DDEV project root, database,
  mounts and writable files relevant to that operation, as described in the
  reference guide. Apply this to main as well as isolated operations. Stop
  on a mismatch or insufficient evidence; a distinct project name or worktree
  alone is not proof of separation. After deletion verify the isolated
  project is absent and main and identified unrelated projects remain intact
  to the extent observable; record any uncertainty.
  Assume the developer has configured appropriate local network and outbound
  protections; do not disconnect networks or routinely audit them. The operator
  is responsible for preventing production side effects: DDEV alone does not
  guarantee this. If an unintended connection to the site's production
  resources or an unintended side effect is observed, stop, disclose it and
  ask before continuing.
- Create sensitive backups, ledgers and packages with restrictive access;
  that does not authorize changing repository file permissions. Do not use
  `sudo` or broad recursive `chmod`/`chown`. Disclose any necessary narrowly
  scoped mode changes before making them and verify transferred repository
  file modes against the handoff manifest, including documented exceptions.
- In the isolated copy, diagnose and repair bootstrap and front-page failures,
  including minimal custom code or Twig compatibility fixes that preserve
  behavior; record and disclose each fix. Preserve unrelated edits. **ASK**
  before a change with meaningful feature or data consequences, profile
  changes, replacements/uninstalls, configuration changes, applying patches,
  or other consequential choices. Explain the effects. Do not modify contrib
  code directly or suppress errors.
- Record each approval's exact change, environment, scope and decision in the
  ledger. Approval to investigate, test in isolation, or modify one extension
  does not approve a restore, a different extension, or changes on main.
  Correct and disclose material inaccuracies behind an earlier decision and
  ask again before carrying the affected change forward.
- Automatic cleanup is limited to this run's identified isolated checkout and
  environment/database after its corresponding main handoff passes the narrow
  milestone gate.
  Preserve protected backups and milestone artifacts; never remove main or
  shared resources. Stop if resource ownership or cleanup scope is uncertain.
  An operator's explicit request to stop and clean up is a separate cleanup
  authorization and does not require a successful handoff; follow the
  operator-requested cleanup procedure below.
- Do not carry out the old Drupal 8 `media_entity` 1.x migration here. If
  discovery establishes that migration remains incomplete or legacy 1.x
  data still requires it, stop and explain the prerequisite; normal core
  Media or an unrelated compatible contributed module is not by itself a
  blocker. Never delete or bypass data or schema updates to force progress.
- Failed required milestone checks, data-integrity failures and observed
  material defects are blockers until resolved or explicitly addressed.
  Investigate and ask where a behavioral choice is needed. A successful
  Composer solve alone is not proof of a functional site. Don't use
  `--ignore-platform-reqs`, silently remove patches/modules, or install with
  `--no-plugins`.

## Ledger, pauses and resuming

1. At the start of a new run, create a unique, access-controlled, untracked
   ledger outside cleanup targets and disclose its path to the operator.
   Use the reference guide's discoverable per-site location and concurrency
   safeguards. Do not start a competing run against the same resources.
   Record source and matching code revision, environment/project and database
   identities, milestone and code/lock/config fingerprints, backup locations
   and checksums, approved decisions and scope, and evidence for each update
   and validation. Never record secrets or raw sensitive content. Use the
   reference guide's ledger fields and distinguish not started, in progress,
   completed, failed and unknown work.
2. Record an operation as in progress before a consequential change, and
   record the outcome, evidence, resulting state and next action immediately
   afterward. Update before a pause, handoff, cleanup or context switch. Track
   database updates, code changes, manual checks and partial failures
   separately; completed commands are not proof that the whole milestone works.
3. If asked to resume an existing run, locate and read its ledger, checkpoints
   and relevant evidence instead of automatically starting a new upgrade.
   Safely reconcile the recorded identities, versions, code/lock and config
   fingerprints, database/update state, handoff package and backups with the
   actual environment;
   account for operator changes and manual findings. Use non-destructive
   checks and stop if an unintended connection to the site's production
   resources or side effect is observed. Do not repeat network-isolation audits.
4. Present completed, failed, unverified and stale checks and the next step.
   Keep completed work whose evidence still applies; rerun only checks
   invalidated by changes or needed to confirm current state. A
   manual validation counts only for the specific behaviors and environment
   the operator actually checked. Do not repeat completed upgrades, uninstall
   operations or imports merely because the skill was reinvoked.
5. If the ledger is missing, incomplete, inconsistent or records an
   interrupted operation, reconstruct what can be established from protected
   artifacts and read-only state, identify uncertainty and ask the operator
   before a consequential action. Never assume a partially completed operation
   failed atomically or silently restore or repeat it. For a genuinely new run,
   confirm the source again and make a fresh canonical dump as in Phase 1.

### Operator-requested stop and cleanup

When the operator asks to stop **and** clean up, stop upgrade work and treat
that request as approval to remove only this run's recorded disposable
worktree and DDEV project, including its database. It is not approval to
remove backups, the ledger, main or shared resources. A request to stop alone
does not authorize cleanup. This procedure is independent of the verified
handoff cleanup gate and does not require upgrade preflight, rechecking
previously verified backup checksums or making a new snapshot solely for
cleanup.

Reconcile exact project names and canonical paths against the ledger, current
DDEV registrations and Git worktree state; check that preserved artifacts are
outside removal targets and inspect the worktree for unexpected changes.
Remove only resources whose ownership and scope are established, using the
specific-resource procedure in `reference/upgrade-guide.md`. Treat resources
already confirmed absent as complete. If identities disagree, ownership is
unclear, changes may belong to another person, or removal would affect shared
resources, stop and ask before removing the affected resources. Record
successes and failures in the ledger, release only this session's own lock
under the existing lock rules, and report any partial cleanup. Do not resume
the upgrade afterward.

Worktree cleanup is complete only when both the Git registration and the
directory are absent. If Git removal leaves an unregistered directory, stop
and follow the reference guide's narrowly scoped residual-directory procedure.
Never assume a failed command made no changes or delete broadly to bypass Git.

### Optional context compaction

After each verified isolated milestone and each verified main handoff and
cleanup, update the ledger and prepare a concise, sanitized handoff summary.
Include the ledger path, milestone and exact next action; main and isolated
environment identities and cleanup status; completed, outstanding and stale
checks; blockers; scoped approvals; and backup locations and recovery status.
If the current agent interface supports `/compact`, optionally suggest using
it with these details as context to retain. Follow the interface's own rules:
do not assume an agent can invoke the command or that it accepts instructions.
If unavailable or declined, continue normally. Compaction is not a milestone
gate or a substitute for the ledger, and must not bypass handoff approval or
resume reconciliation. Do not include credentials or sensitive site data.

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
   expected front-page status, redirects and recognizable content where
   accessible. Determine whether current state and update path are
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
   its checksum and readability. Never import over the source or main database.
2. Prepare an isolated code copy of the confirmed `BASELINE_REF` revision. Account
   explicitly for necessary local changes, dependencies, settings and files;
   do not copy credentials or point at production services. If dependencies
   need installation, use the baseline lock and compatible PHP and Composer;
   verify scripts, plugins and patches before running them.
3. Configure a distinct DDEV project and independent database and writable
   files; verify the project root, database connection, settings and mounts
   so operations cannot target main. For non-DDEV sites use equivalent code
   and database separation and backups. Snapshot the destination, import the
   canonical copy, then check baseline Drupal bootstrap, code/database pairing
   and pending updates. Preserve the dump and source; stop if resource
   identity or separation is uncertain.

## Phase 2: Prepare and upgrade to Drupal 10

1. Check pending Drupal 9 core and contributed updates and their supported
   upgrade paths. On the isolated copy, apply any necessary preparation
   updates in supported order with a backup first and verify each stage. Record
   the executable transition plan as work proceeds, including operations that
   require Drupal 9 code before the code switch, prerequisites, expected
   intermediate results and recovery points.
2. Check extensions removed in Drupal 10, including themes and CKEditor 4,
   against what is actually enabled. Research replacements, data migration,
   text formats and module-specific update paths. **ASK** before replacing or
   removing functionality. Check custom code and installed profiles; do not
   merely change declared compatibility.
3. Prepare Composer constraints for a supported Drupal 10 milestone and a
   compatible Drush, modules, themes and PHP version. Check patch
   applicability, Composer plugins and scaffold overrides. Resolve conflicts
   with dry runs and targeted `composer why-not`; install only after reviewing
   changes. Before suggesting removal of a contrib module or theme, research
   compatible releases and verified patches for the target major, including
   relevant prereleases where acceptable, dependencies and update paths;
   record evidence and present feasible options and feature effects. Do not
   represent a solver conflict or an unsearched release as proof that no
   compatible version exists. Do not rely on versions copied from another site.
4. Verify a reproducible Composer install, actual runtime and
   `composer check-platform-reqs`; snapshot and run pending database updates;
   rebuild caches as appropriate. Confirm Drupal 10 boots, no updates remain,
   core updates through at least 10.3 have run, and the front-page smoke test
   passes. Diagnose and repair failures as described below. Record broader
   checks separately without treating unperformed checks as passed. Verify the
   final sync configuration is importable with the final code and installed
   extensions and themes have corresponding code, using the validation
   procedure in the reference guide. Verify the canonical dump checksum and
   save a recoverable Drupal 10 checkpoint before handoff.

## Phase 3: Apply verified Drupal 10 to main and rebuild isolation

1. Before requesting approval, build a protected, reproducible handoff package
   from the final verified isolated milestone, following the reference guide.
   Preserve reviewed Composer files, sync configuration including untracked
   files, custom code, scaffold changes, patches and runtime settings; manifest
   additions, modifications and deletions with checksums and identify
   environment-specific transformations. Include the tested ordered
   transition plan and evidence. Keep the package and recovery artifacts
   outside isolated cleanup targets. Reverify affected checks and regenerate
   the package if changes invalidate the verified milestone.
2. Before asking for handoff, compare the current main code and database with
   the tested starting state. Identify changes, conflicts, runtime and
   side-effect risks, including uncommitted and ignored files; verify that the
   main database is compatible with the tested baseline even when the chosen
   source was a supplied dump. Stop and ask if provenance, drift, recovery or
   a safe transfer cannot be established. Stop and disclose any observed
   unintended connection to the site's production resources or side effect.
   Never implicitly replace
   the main database with the supplied dump or the isolated database.
3. Present the artifact summary, ordered operations and prerequisites, runtime
   changes, semantic config effects, recovery plan, narrow verification scope
   and untested workflows together, and **ASK** whether to apply this Drupal 10
   milestone to the main project and database. If declined,
   pause before Drupal 11 and preserve the isolated environment and artifacts.
   This approval covers the accurately described tested plan, not config import,
   unrelated or newly discovered consequential changes. Ask separately for
   config import; do not ask again for individual operations already covered
   by the handoff approval.
4. If approved, take unique, protected, verified recoverable backups of the
   main database and affected code, preserving unrelated local work. Replay
   the approved transition plan in its tested order: perform preparation that
   needs Drupal 9 code before transferring the reviewed artifacts; transfer
   directly from the package, verify its manifest with only documented
   environment-specific differences, install from the tested lock under the
   same reviewed Composer script/plugin policy, then run database updates and
   cache rebuild as recorded. Do not re-solve dependencies or reconstruct
   configuration on main. Stop if drift or conflicts prevent safe exact
   transfer. Never substitute the isolated database. Back up immediately
   before destructive operations.
   Stop and report any failure or partial update; do not silently restore,
   overwrite work or rerun blindly.
5. Verify the main Drupal 10 code and database, compatible runtime and
   dependencies, update status, bootstrap and front-page HTTP smoke test
   against the tested milestone; confirm core updates through at least 10.3
   and no pending updates; confirm installed extension/theme code and final
   sync importability as in isolation. Report broader checks separately. A
   successful command alone is not sufficient. If the handoff or verification fails,
   stop and retain the isolated environment and recovery artifacts.
6. After verified success, automatically remove only this run's identified
   isolated Drupal 10 checkout and DDEV project/database, or their equivalent
   in another environment. Verify they are not main or shared resources;
   retain and verify protected backups and milestone artifacts outside the
   removal targets. Apply the same target checks and residual-directory
   safeguards as operator-requested cleanup. Report cleanup failures and stop
   rather than continuing with uncertain ownership or an incomplete cleanup.
7. Offer the optional commit-and-tag decision described in the reference guide
   before creating the Drupal 11 worktree. If declined, preserve the
   uncommitted-artifact workflow. Stop on tag collisions or unsafe Git state
   rather than overwriting a tag, committing unrelated changes or pushing.
8. Export a new protected, checksummed canonical copy of the verified main
   Drupal 10 database and prepare a new isolated code copy from the verified
   main Drupal 10 state, including all necessary uncommitted changes. Create a
   new separate environment and database, repeat Phase 1's separation, import,
   backup and baseline checks, and confirm the copied code and database match.
   Do not reuse the removed Drupal 10 environment.

## Phase 4: Prepare and upgrade to latest stable Drupal 11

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
   pending updates. Validate final sync importability and installed
   extension/theme code as for Drupal 10. Compare installed core version to
   the independently discovered latest stable Drupal 11 release, not merely a
   `^11` constraint.

## Phase 5: Validate Drupal 11 and apply to main

- Record separate evidence-backed states for database updates, automated
  checks, operator-performed manual checks and milestone verification. For
  both isolated and main milestones, "verified" means the narrow upgrade
  gate passed: correct target core, compatible dependencies and actual
  runtime, successful required updates with none pending, bootstrap, and a
  successful front-page smoke test, installed extension/theme code and
  importability of the final sync configuration with final code. Also meet
  the applicable backup, source, target-version and handoff requirements.
  Investigate and resolve known
  material defects affecting data integrity, critical functionality or safe
  continuation before proceeding; do not hide them as untested. Record broader
  checks as passed, failed or not performed separately. Their absence alone
  does not prevent this narrow verification; it is not full site validation
  or production readiness.
- For both the Drupal 10 and Drupal 11 milestones, request the front page
  from the isolated site over HTTP (for example with `curl`) after updates
  and cache rebuild, and repeat against main after each approved handoff.
  Check the expected status and redirects and recognizable page content
  against the baseline; a 200 response alone is not proof of a working page.
  Confirm each request targets the intended local project, and inspect redirects
  before following them so the test cannot contact a production site. Record
  results and investigate failures, unexpected content or inaccessible pages.
  If the test cannot be performed safely or does not pass, report the blocker
  and do not claim the milestone or handoff is verified.
- When bootstrap or the front page fails, capture the error and relevant logs,
  diagnose its root cause and fix it in the isolated copy, including Twig or
  custom-code compatibility where appropriate. Retest the affected bootstrap,
  update status, cache and front page; do not blindly rerun completed updates.
  Document the fix and include it in the reviewed main handoff. If repair
  changes dependencies or configuration, mark all affected evidence stale and
  repeat the relevant checks, including importability and extension code,
  before presenting the milestone. If repair needs an approved consequential
  change, stop and ask; if it cannot be fixed,
  report the blocker. For a failure on main, stop and preserve recovery
  artifacts, then diagnose and obtain any needed approval before repair.
- Broader checks, such as content, media, login, editor/text formats and custom
  workflows, are recommended and reported separately.
  Do not claim unperformed checks passed or that the whole site is functional.
  Investigate known material defects as blockers. Exercise cron or integrations
  only when their effects are understood and approved. For CKEditor, validate
  editor/format pairs and Media behavior when examining that functionality;
  an editor ID or command exit alone is not a functional validation.
- When reviewing configuration, capture machine-readable config status and
  export active config to a separate preview directory. Compare parsed YAML
  recursively, ignoring mapping order but preserving sequence order; inspect meaningful creates,
  deletes, values, sequences and lost permissions. Include untracked files.
  Review semantic effects of the proposed sync configuration against active
  configuration for each handoff, even when sync files have not changed.
  Ask before changing repository sync configuration.
  Configuration import is
  a separate DB-changing action: show the complete semantic change set, ask
  before import, snapshot immediately beforehand, and verify post-import
  active configuration against sync. `config:import --diff` prompts and is
  not a dry run; validation alone does not establish behavioral safety.
- Recheck the canonical dump checksum and resource identity, then adapt
  Phase 3 steps 1-7 to the Drupal 11 handoff: compare the main Drupal 10
  baseline and tested changes, present their effects and unperformed broader
  checks, and **ASK** for separate approval.
  If declined or if the handoff or verification fails, stop and preserve the
  isolated Drupal 11 environment and artifacts. If approved, back up main,
  transfer reviewed code changes and perform the tested database steps
  including `updatedb`; verify the main site and automatically remove only
  this run's isolated Drupal 11 environment after verified success. Keep all
  backups and milestone artifacts. Offer the optional Drupal 11 commit-and-tag
  decision; do not create another isolated environment.
- Report source and milestone versions, latest-release evidence, isolated and
  main checks, handoff decisions, cleanup, config changes, security/audit
  issues, limitations, and blockers. Never imply success if the actual release
  or functionality remains unverified. A new run requires a freshly verified
  source and canonical dump; resuming an existing run follows the ledger
  reconciliation above rather than automatically restarting it.

This procedure is an experimental starting point, not a guarantee of
production readiness. A site-specific upgrade still requires staging,
recovery planning, functional testing and a separate deployment decision.
