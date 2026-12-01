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
Use DDEV as the default local workflow and use its ordinary commands directly;
look up command help only when an error or installed-version difference makes
it necessary. Keep the main project unchanged until its approved handoff.
Immediately before each database import, database update, configuration
import and DDEV project deletion, inspect the live DDEV registration and
actual target context: canonical project root, database connection and
identity, mounts and writable-file paths relevant to the operation. Compare
them with the ledger, intended command target and approved scope, including
for main operations. Check actual resolved database settings where applicable;
do not infer the destination from a DDEV project name or worktree alone.
Stop before acting if live evidence is missing, mismatched or cannot establish
separation. Record the evidence without credentials. Use the existing DDEV
commands and inspect help only if needed; this is a target check, not a
network-isolation audit.

Create new sensitive backups, ledgers and handoff packages with restrictive
access. Do not use `sudo` or broad recursive `chmod` or `chown` as a workaround.
Disclose necessary, narrowly scoped mode changes and their affected paths
before applying them; obtain approval for consequential repository changes.
Do not treat protecting a new backup as authorization to change repository
permissions. Verify repository modes against the handoff manifest, preserving
only explicitly reviewed environment-specific exceptions.

Assume the developer has configured appropriate network
and outbound protections; do not routinely inspect or disconnect networks
or recheck them after DDEV commands. DDEV does not itself guarantee that
production mail, webhooks, payments or other integrations are disabled.
Protection from those effects is the operator's responsibility. If an actual
connection to the site's production resources or an unintended side effect
is observed, stop, disclose it and ask before continuing. Retain local HTTP
access for smoke tests.

## Dependencies and functionality

Inventory *enabled* extensions and relevant configuration, but also check
required code dependencies and profiles. Use Upgrade Status or another
appropriate compatibility analysis where feasible. Inspect its findings and
current project releases; compatible metadata is necessary but not a
substitute for code and functional tests. Record changes and ask before
changes with meaningful feature or data consequences. Minimal behavior-
preserving custom-code repairs to bootstrap or front-page failures may be
made in the isolated copy. Before proposing removal,
research and record target-major-compatible releases, relevant prereleases
and verified patches, their dependency requirements and supported update
paths. Explain uncertainty and compare feasible options and their effects;
do not infer unavailability from a solver failure alone. Ask whether
prereleases or patches are acceptable. If no compatible release or verified
patch exists, report the evidence and blocker rather than silently removing
the feature.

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

When checking editing workflows, validate each CKEditor 5 editor/text-format
pair, including Source Editing attributes and Media plugin/filter settings. A
previously accepted migration can become invalid under newer core validation.
Before removing an allowed attribute or changing a Media view mode, check
stored content and revisions, explain the effect on rendering and future
editing, and obtain approval.

Use supported Drupal uninstall and migration APIs before removing code.
Directly editing `core.extension` or deleting schema/update records is not a
substitute for an uninstall. Check actual enabled state and update state after
the operation. Review editor/format validity and semantic configuration
differences when relevant; do not infer success solely from the editor plugin ID.

Review profile constraints and update paths as well as modules and themes.
Keep an explicit decision trail for every replacement, patch, removal, or
profile change. Composer patches must apply to the exact versions installed;
review whether each patch remains necessary and fails visibly if it cannot
apply. Preserve local scaffold customizations and restore appropriate
permissions; avoid broad world-writable permissions.

## Composer and database checkpoints

Make Composer resolution a primary workstream for each milestone. Construct a
site-specific update plan and align all explicitly required
core packages and any core development packages, Drush, extension
constraints and PHP platform for each milestone; use dry runs and
`composer why-not` to identify conflicts. Review all proposed updates and
plugin permissions. Recent core may introduce new plugins (for example
`symfony/runtime` for Drupal 11.4+); allow only reviewed required plugins.
Do not blanket-unpin all packages, remove lock files, bypass platform
requirements or drop patches as a shortcut. Run `composer install` and
`composer check-platform-reqs` on the actual runtime.
Research compatible releases and patches for the particular conflicting
extensions rather than investigating every possible dependency in advance.
Prefer targeted constraint changes that retain functionality.

Before a database update, snapshot or export the isolated database and
verify that recovery is possible. Inspect pending updates and site
requirements; run the site-compatible Drush `updatedb`, then confirm no
updates remain and verify core version, bootstrap and the front page. A
Drupal 10 checkpoint must be both code and database, not
just a Composer lock. Keep it until the Drupal 11 milestone is verified.

For each isolated Drupal 10 and Drupal 11 milestone, and again after each
approved main handoff, perform a front-page HTTP smoke test after updates and
cache rebuild. Use the actual local project URL, for example with `curl`, and
check the HTTP status, redirects and recognizable content against the known
baseline. A 200 response can still be an error page; a redirect can lead to
production, so inspect its destination before following it. If the expected
behavior is unknown, establish it with the operator rather than inventing a
content marker. Record the outcome and stop before treating the milestone or
handoff as verified if the request fails or cannot be safely performed.

When bootstrap or the front page fails, capture the actual error, relevant
logs and reproduction conditions. Diagnose the cause, make a minimal repair
in the isolated checkout (including custom PHP or Twig compatibility fixes),
and recheck bootstrap, pending updates, cache and front-page behavior as
appropriate. Preserve unrelated work and record the fix for the main
handoff. Ask before changes with meaningful feature or data consequences,
configuration changes or contrib patches. Never directly edit contrib code
or suppress the error. A failed main handoff stops with recovery artifacts
preserved; diagnose it and obtain needed approvals before a main repair.

If an update fails, retain the log and inspect which updates completed before
resuming; an unsuccessful command can leave a partially updated database.
Resolve the cause rather than rerunning blindly or deleting schema entries.
For any failed check or update, diagnose the specific failure and assess a
supported repair in the current state before proposing rollback. If rollback
is needed, explain the evidence, target checkpoint, effect on completed work
and data, work to repeat, recovery plan and alternatives. Ask for explicit
approval before restoring, then take and verify an immediate backup of the
current state. Approval to investigate is not approval to restore or rerun.
Check whether the failed update left maintenance mode enabled, and restore
the site's prior maintenance state only after the remaining updates succeed.
If Composer project scripts are unsafe to run, do not execute them; record
the limitation and separately verify a clean install with the approved script
and plugin policy instead of claiming the normal deployment is reproducible.

## Persistent milestone ledger and resume

Create one unique ledger for each upgrade run in an access-controlled,
untracked location outside disposable environments and their cleanup targets.
Tell the operator its path so a different session can resume. Retain it with
the backups and milestone artifacts; never place credentials, tokens, database
contents, or sensitive response bodies in it. If a usable protected location
cannot be established, stop and ask.

Default location: `${XDG_STATE_HOME:-$HOME/.local/state}/drupal95-to-11-upgrade/`
followed by a site identifier (the lowercase SHA-256 hex digest of the UTF-8
canonical absolute main project path, with no trailing newline), then a unique
run identifier and `ledger.md`. Use a timestamp and random suffix for the run
identifier and create it exclusively. If this path is unsuitable, ask for
another protected persistent location and record it in the handoff. Create
private directories and files (owner-only permissions), create each run
directory without overwriting existing files, and update the ledger atomically
while retaining a history. On resume, request the disclosed path if needed;
search the default site directory for candidate ledgers and ask which run
to use if selection is ambiguous. Do not rely on an agent's session database
or a disposable worktree for persistence.

Before any state-changing work, coordinate all sessions using the same
site-specific directory with an atomic site-level lock, recording the owner,
run and acquisition time without secrets. Do not concurrently change the same
main or isolated resources, even from different runs. If a lock exists or its
owner cannot be established, stop and ask rather than overwriting it or
assuming it is stale. Release only the lock acquired by this session on a
controlled pause or completion; after an interruption, investigate and get
operator approval before removing a stale lock. Use equivalent coordination
when sessions do not share the same state directory.

Record, with timestamps and evidence references:

- run identity; main and isolated project roots/names, database connection
  identity without credentials, baseline ref/commit, code/lock/config
  fingerprints and relevant file storage and runtime identities;
- canonical dump and recovery artifact paths, checksums, readability and
  recovery verification; keep existing backups, never overwrite by default;
- each milestone and operation's environment, intended action, status
  (`not started`, `in progress`, `completed`, `failed`, or `unknown`),
  observed result, update identifiers where available, and resulting state;
- scoped approvals, refusals and their rationale, including feature impacts;
  record when an approval was based on incorrect information and is superseded;
- individual automated and manual checks with environment, scope, result,
  timestamp and evidence, plus unresolved failures, uncertainty and next action.
- the protected handoff package location and manifest checksum; baseline and
  final fingerprints; the ordered transition plan and each operation's result;
  config-import decisions; and any milestone commit and tag decision and IDs.

An actionable ledger can use headings `Run and source`, `Resources and
fingerprints`, `Backups`, `Decisions`, `Operation history`, `Validation by
milestone and environment`, `Blockers` and `Next action`. Under validation,
record update completion, automated checks, manual checks and overall
verification as separate states, with each required check listed individually.
Mark a check not applicable only with the reason and supporting evidence.
Keep paths and summaries sanitized; store sensitive supporting artifacts
separately under equivalent access controls.

Write an in-progress entry before consequential work and the observed outcome
afterward; update on each decision, manual result, pause, failure, handoff and
cleanup. Mark dependent verification stale if code, configuration, database,
runtime or resource identity changes; retain its history rather than
overwriting it.
Track database completion, automated checks, manual checks and overall
verification separately. A manual report supports only its stated scope.

On resume, use the ledger and saved evidence to reconstruct the last state,
then verify current identity, update status and changes with non-destructive
checks. Assume the operator's local outbound protections remain in place,
but stop on an observed unintended connection to the site's production
resources or side effect. Re-run only checks whose evidence is stale or needed
to confirm identity and state; do not reapply completed code/database
operations just because a chat resumed.
Summarize what remains and proceed from there. If evidence is missing, a
checkpoint is inconsistent, or an operation was interrupted, mark it unknown,
investigate the actual state and ask before any consequential action. Do not
turn a resume into a fresh upgrade or a restore without explaining the reason
and obtaining the necessary approval.

## Operator-requested stop and cleanup

An explicit request to stop and clean up authorizes deletion of this run's
recorded disposable DDEV project, including its database, and its disposable
Git worktree; it does not authorize removal of main, unrelated worktrees,
shared infrastructure, backups or the ledger. "Stop" without a cleanup
request is not deletion approval. Do not run upgrade preflight or reverify
previously verified backups or create a fresh database snapshot solely to
clean up. Preserve any recovery artifacts already made.

1. Stop upgrade operations and locate the run ledger. Match its recorded
   DDEV project name, canonical project root and worktree path to the live
   DDEV project registry and Git worktree list, and identify the main
   project and worktree independently. Confirm each target belongs to this
   run, is not main or shared, and contains no ledger, backup or artifact
   that must be retained. Inspect tracked, untracked and ignored worktree
   changes for unexpected or potentially third-party work; reconcile
   run-generated changes with the ledger. Ask if ownership, a mismatch or
   any potential loss is unclear, including when a missing ledger prevents
   reliable identification. For a ledger-recorded resource, confirm absence
   using current registration and actual state before treating it as already
   removed; do not infer absence from an error. If a directory exists but is
   no longer registered, do not delete it without establishing ownership and
   the residual-directory procedure below.
2. With identity and scope established, remove only the named DDEV project
   and its database. Use the installed DDEV command's documented options to
   omit its automatic database snapshot and avoid global container cleanup
   or unrelated projects; do not use `--all`. For versions supporting these
   options, `ddev delete --omit-snapshot --clean-containers=false --skip-hooks
   --yes <exact-project-name>` is a specific-project example. Skip hooks where
   supported if they could have additional effects. Immediately before
   deletion, verify the live DDEV target as above. Check the installed
   command's behavior if flags are unsupported; do not improvise a broader
   deletion. Afterward verify the targeted project is absent from live DDEV
   state and that main and previously identified unrelated projects remain
   registered and their identity and status remain intact to the extent
   observable without changing them. Compare with the pre-deletion state,
   report any discrepancy or uncertainty, and stop.
3. Remove only the confirmed disposable Git worktree through Git, from the
   main repository. Never delete an arbitrary directory to bypass Git; the
   only direct-path exception is the residual procedure below.
   The stop-and-cleanup request includes run-owned disposable changes, but
   never use forced removal unless all changes that would be discarded are
   established as belonging to this run and preservation requirements are
   satisfied. Verify the worktree registration and path are gone; leave the
   branch and other worktrees alone unless separately authorized.
4. Record per-resource results, retained artifact paths and any uncertainty
   in the ledger. Release only the lock acquired by this session, following
   the existing stale-lock procedure when ownership is uncertain. Report
   partial failures and stop; do not claim complete cleanup or resume the
   upgrade. Repeat cleanup safely for remaining confirmed resources.

### Residual worktree directory after partial removal

Apply this procedure to both operator-requested and automatic post-handoff
cleanup. A worktree is removed only when both its Git registration and its
directory are absent. After any failed or incomplete `git worktree remove`,
inspect live Git registration and the filesystem independently; a failure can
have removed one but not the other. Record the observed partial state and stop
the normal cleanup sequence rather than claiming success or blindly retrying.
If the directory remains registered, investigate the Git failure and use Git
to remove it only when safe; do not bypass registration with direct deletion.

If Git no longer registers the directory, reconcile its exact canonical path
and ownership against the ledger, repository and current filesystem. Inspect
remaining tracked, untracked and ignored content using available baseline,
manifest and ledger evidence, including content no longer visible to Git.
Confirm preserved artifacts are outside the target, and check for symlinks,
nested mounts, shared paths and unexpected work. If ownership, contents,
scope or effects are unclear, stop and ask; do not follow links or traverse
mounts into other resources.

Only when the residual path is positively identified as this run's disposable
worktree, all content to be discarded is accounted for, no retained or shared
resource is affected, and existing cleanup authorization clearly covers
removing that exact residual path, may the agent use a narrowly scoped
direct-path removal. Otherwise ask for explicit approval after explaining the
specific path and contents; approval does not resolve uncertain ownership or
permit deletion of someone else's work. Never use a broad directory, glob or
unresolved variable. Recheck both registration and filesystem afterward and
record the outcome; if anything remains or verification fails, report partial
cleanup and stop. Release only this session's lock under the existing rules.

## Main handoffs and isolated cleanup

Each milestone has its own approval and recovery boundary. Build a protected,
reproducible handoff package from the final verified isolated milestone before
asking for approval; retain it and the database checkpoint, evidence and
transition plan outside isolated resources and cleanup targets. Protect
artifacts containing sensitive site settings or configuration as sensitive
data, and exclude credentials and local secrets from the transferable package.
Do not silently omit a required file: document how it will be supplied safely
and stop if the tested state cannot be reproduced.

The package contains the reviewed final `composer.json` and `composer.lock`,
sync configuration including untracked files, custom code, scaffold changes,
patches and relevant runtime settings, plus all other reviewed changes needed
to reproduce the milestone. Include a manifest relative to the project root
with additions, modifications and deletions, baseline and final checksums,
and file type, mode and symlink target where relevant. Identify environment-
specific values such as the isolated `.ddev` project name: record the expected main value,
the reviewed transformation and how it will be verified, rather than copying
an isolated identity verbatim. Account explicitly for ignored files and
generated scaffold output. Check package integrity before use and verify each
transferred addition, modification and deletion, including modes, against the manifest; record
and verify only the documented environment-specific differences.

During isolation, record an executable, ordered transition plan based on what
actually worked, not a reconstruction from the final lock. For every step
record the exact command or reproducible operation, environment and working
directory, prerequisites, expected intermediate result, evidence, approval
scope, recovery point and dependencies. Include Drupal 9 preparation that
requires old code, the subsequent transfer of tested Drupal 10 code and
configuration, installation from the tested lock under the same reviewed
Composer script and plugin policy, database updates and cache rebuild, and
any configuration import as a separately approved step. Adapt the same
ordering principle to Drupal 11. If the sequence was not recorded or cannot
be established from evidence, stop rather than invent it; test a corrected
sequence in isolation before proposing it for main.

Compare the main code and database to the baseline used for the test. A
supplied dump does not prove that the
main database has the same state: establish provenance and compatibility
before attempting any handoff. Identify concurrent edits, ignored files,
runtime changes, configuration differences and possible external effects.
If drift, ownership or recovery is unclear, stop and ask.

Explain the package and semantic configuration effects, complete ordered
database/code transition plan and prerequisites, runtime changes, recovery
plan, verification scope and unperformed broader checks together,
then **ask** whether to apply Drupal 10 code and database updates to main.
If declined, preserve the isolated environment and
pause; do not begin Drupal 11. If approved, create unique, protected backups
of the main database and affected code and verify recovery. Replay the tested
sequence, including old-code preparation before the code switch. Transfer
the package directly without overwriting unrelated work, verify its manifest,
install from its lock with the tested Composer policy, and perform the
recorded database updates and cache rebuild against main. Do not independently
edit configuration or run a fresh Composer solve to recreate the milestone.
Stop and explain if drift, conflicts, failed integrity checks or unapproved
differences prevent exact transfer. Handoff approval covers the accurately
described plan; do not re-ask for each included operation. Configuration
import always requires separate approval; new consequential changes or
discoveries require a new decision. Do not silently replace the main database
with an isolated checkpoint or import unapproved configuration. If the
sequence fails, report partial state, retain the
isolated environment and backups, and stop rather than assuming rollback.

Verify main code and database versions, dependencies, runtime, update status,
bootstrap, final sync importability, installed extension/theme code and
front-page HTTP smoke test against the tested milestone. This
is a narrow upgrade verification, not full functional or production readiness
validation. Report broader checks, failures and untested areas separately;
known material defects affecting data integrity, critical functionality or
safe continuation remain blockers. Only after success, automatically remove
this run's identified isolated
Drupal 10 checkout and DDEV project/database, or equivalent non-DDEV
resources. Confirm exact ownership and paths and ensure nothing shared or
needed for recovery is inside the removal targets. Retain protected backups
and milestone artifacts; use the live DDEV checks and residual-directory
procedure above for automatic cleanup too. Stop if cleanup cannot be performed
safely or verified.

After verified main handoff and safe cleanup, offer to commit only reviewed
milestone changes on the current branch and tag the resulting commit, for
example `drupal10-stable`; offer the same decision after Drupal 11. Explicit
authorization must cover the proposed commit and tag and exact tag name; do
not push. Check the current branch, index, staged and unstaged changes,
untracked files and exact tag name before committing or tagging. Preserve unrelated work and
the existing index; if a safe selective commit cannot be made without changing
unrelated staged content, stop and ask. If the tag exists, stop and ask for
another name or to skip tagging; never move, overwrite or silently reuse it.
Verify and record the commit ID, its reviewed contents, tag name and target in
the ledger. If committing succeeds but tagging fails, record the partial
result and stop for a decision, not a blind retry. If declined, keep the
uncommitted-artifact workflow and include its necessary changes when creating
the next isolated copy. Neither the handoff nor the commit decision authorizes
a push or deployment.

Create a fresh isolated Drupal 11 environment from the verified main Drupal 10
code and a new protected, checksummed main database export. Repeat resource
separation and baseline checks before testing Drupal 11. Once Drupal 11 passes
the narrow gate in isolation, repeat the comparison, disclosure, explicit approval, backups,
reviewed code transfer, main `updatedb` and verification for that milestone.
Declining or failing the Drupal 11 handoff preserves its isolated environment.
After a verified handoff, automatically remove its identified isolated
checkout and project/database, but retain backups and milestone artifacts.

## Config verification and review

Before each isolated handoff and after applying it to main, verify with final
code that all installed modules, themes and installation profile have
corresponding discoverable code, and that the complete final sync configuration
is importable. Inspect extension dependencies referenced by the proposed sync
as well as active installed extensions; active/sync parity alone is not
evidence that extension code exists. Use the installed Drupal/Drush version's
supported non-mutating import validation, including extension and config
dependency validation, when available. Record the method and result. If no
non-mutating method can establish importability, test the import on an
appropriately backed-up disposable copy representative of the environment and
database being verified, with separate import approval, then verify its result;
do not mutate main merely to perform this check. If this
cannot be established or required code is missing, report a blocker, repair
in isolation with appropriate approval, and re-run affected checks. Validation
does not authorize an import or prove functional or semantic correctness.

Review the complete semantic effects of sync against active configuration
for each handoff, even if sync files did not change or an import is not
approved. Capture complete
Drush configuration status in a machine-readable format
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
review the complete set of changes, obtain separate approval for the specific
environment, and back up its database immediately before importing. If post-import active config and sync
still differ semantically, report the drift and ask what to do; do not silently
overwrite either side.
