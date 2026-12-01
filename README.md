# Drupal 9.5 to Latest Stable Drupal 11 Upgrade Skill

> **Experimental:** This skill provides instructions for an AI agent, not
> deterministic upgrade software or a guarantee of production readiness.
> Review the agent's actions, maintain recoverable backups, and validate the
> result independently before deploying.

This skill describes a site-adaptable procedure for upgrading a
Drupal 9.5 application to the latest stable Drupal 11 release available at the
time of the run. Because Drupal major versions cannot be skipped, the upgrade
is staged through Drupal 10 and requires verified database updates and
compatibility checks before Drupal 11 is installed.

The procedure begins by identifying the exact Drupal 9.5 code and database
state, confirming that they belong together, and establishing a supported
upgrade path. It preserves the selected source database as a standalone,
checksummed dump before migration work begins. Each milestone is tested on
isolated code and database copies before the operator decides whether to apply
the verified upgrade to the main project and database.

It includes guidance for:

- choosing and verifying a supplied database dump or a DDEV database export;
- creating an isolated code checkout and database environment;
- inventorying Composer constraints, PHP requirements, patches, profiles,
  contributed modules, themes, custom code and removed features;
- preparing Drupal 10, including pending core and contributed updates;
- separately approving and verifying each main-project milestone handoff;
- preserving a checksummed package of tested code and configuration and
  replaying the recorded database transition in its tested order;
- offering an explicitly approved, selective milestone commit and tag without
  pushing, while preserving unrelated changes;
- building a fresh Drupal 11 test environment from the verified main Drupal
  10 state and cleaning up isolated environments after successful handoffs;
- upgrading to the independently resolved latest stable Drupal 11 release;
- running Drupal database updates, configuration checks and cache rebuilds;
- repairing bootstrap and front-page failures and validating front-page HTTP
  responses at each milestone and handoff;
- recording broader checks, such as content, editors and custom workflows,
  separately from the narrow milestone gate;
- maintaining a protected milestone ledger and reconciling actual state when
  resuming after a pause or in another session;
- reporting pre-existing issues, upgrade blockers and unverified behavior.

The interactive procedure is in [`SKILL.md`](SKILL.md). Current official
sources and detailed compatibility guidance are in
[`reference/upgrade-guide.md`](reference/upgrade-guide.md). Eval prompts and
graders are in [`evals/`](evals/).

Human-readable reports use Markdown rather than HTML, so they can be reviewed
in an IDE. Saved reports are protected and kept outside disposable cleanup
targets; the milestone ledger remains the authoritative record.

## How the upgrade proceeds

1. Establish the starting code and database, preserve a checksummed database
   dump, and test and verify Drupal 10 in an isolated environment.
2. Package the reviewed isolated artifacts and tested transition plan. Present
   their effects, recovery plan and untested workflows, then ask for approval
   to apply Drupal 10 to the main project and database. If approved, back up
   main, replay any preparation requiring Drupal 9 code, transfer the tested
   artifacts, install from the tested lock and run the recorded updates.
   Configuration import requires separate approval.
3. After the main Drupal 10 handoff is verified, remove this run's isolated
   Drupal 10 environment when safe, while retaining backups and milestone
   artifacts. Offer an optional, separately authorized milestone commit and
   tag, then create a fresh isolated environment from the verified main state.
4. Upgrade and verify Drupal 11 in the new isolated environment, then ask for
   separate approval to apply its code and database updates to main.
5. Verify the main Drupal 11 handoff and, when safe, remove its isolated
   environment while retaining backups and milestone artifacts. Offer the
   optional commit and tag decision again; never push automatically.

If a handoff is declined or fails, the procedure stops and preserves that
isolated environment and recovery artifacts. The main database is updated
through the reviewed steps; it is not implicitly replaced with an isolated
database copy.

If you explicitly ask the agent to **stop and clean up**, that authorizes it
to remove this run's identified disposable worktree and DDEV project, including
its database, even before a verified handoff. It should verify resource
identities and ask if ownership, scope or unexpected changes are unclear.
Main, unrelated worktrees, backups and the ledger are retained; asking to stop
without requesting cleanup does not authorize deletion.

## Prerequisites

An agent carrying out the upgrade needs access to the site repository, the
chosen database source, relevant site files and a suitable local environment.
It needs Git, Composer, a compatible PHP runtime and Drush, plus appropriate
database and HTTP tooling. DDEV and its common commands are the default;
another environment must provide equivalent code/database separation and
recovery capabilities.
Exact versions and access requirements depend on the site and upgrade stage.

## Using the skill

1. Make the skill available to your AI agent and ask it to upgrade or re-run an
   upgrade of a Drupal 9.5 site to Drupal 11.
2. Provide access to the site repository and local development environment.
   For every new run, the agent must establish whether to start from a supplied
   database dump or the existing main database (for example, in DDEV), confirm
   its provenance, and verify that it matches a supported code revision. A
   database dump alone does not establish the Drupal version.
3. Keep site-specific values and credentials in a private, untracked
   `site-params.env` file, not in this skill. The example is
   [`site-params.example.env`](site-params.example.env).
4. Review the discovery report and proposed milestones before work begins. The
   skill can make minimal behavior-preserving custom code or Twig fixes in
   the isolated copy to repair bootstrap or front-page errors. It requires
   confirmation before changes with meaningful feature or data consequences,
   configuration changes, replacing or removing functionality, applying
   patches, importing configuration or other consequential choices. Separately
   approve each Drupal 10 and Drupal 11 main handoff.

For example, after making the skill available, you might ask:

> Use the `drupal95-to-11-upgrade` skill to upgrade this Drupal 9.5 site.
> Help me identify the starting code and database before making changes.

The procedure can be adapted by other AI agents that can read Markdown skill
instructions, execute shell commands and work with Composer, Drush, Git and
the required development tools. Agents without those capabilities can still use
the documentation as a manual checklist, but must not assume they can execute
or validate upgrade commands.

## Pausing and resuming

Keep the disclosed milestone ledger path. By default it is under
`${XDG_STATE_HOME:-$HOME/.local/state}/drupal95-to-11-upgrade/`, grouped by
site and run. The protected ledger records operations, scoped approvals,
checks, blockers, backup locations and the next action. It is retained outside
isolated cleanup targets and should not contain credentials or raw sensitive
site data. If multiple sessions use the same site, the procedure coordinates
them to avoid concurrent changes.

To resume in another session, for example, ask:

> Resume the Drupal upgrade using the ledger at `/path/to/ledger.md`.
> I manually checked the homepage and login; please account for those checks.

The agent should reconcile the ledger with the actual environment and your
findings rather than automatically repeat completed operations. It should
identify missing or stale evidence and ask before consequential action when
the state is uncertain. At milestone checkpoints, it may suggest `/compact`
if the interface supports it; this is optional and the ledger remains the
source of truth.

## Validation and decisions

Completed database updates, automated checks, manual checks and overall
milestone verification are separate states. A manual check counts only for
what was actually checked. The **narrow milestone gate** requires the correct
core version, compatible dependencies and runtime, completed database updates
with none pending, bootstrap, a working front page with recognizable content,
code for installed extensions and themes, and importability of the final sync
configuration with the final code. Importability validation does not authorize
an import. Backup and handoff requirements also apply. Known material defects
affecting data integrity, critical functionality or safe continuation are
blockers.

The semantic effects of sync configuration are reviewed before handoff.
Editor/text-format validity, content and broader site functionality
are recommended checks reported separately. An unperformed
check is not a pass, but its absence alone does not block the narrow gate.
Passing that gate is not proof of full site functionality or production
readiness. The agent should diagnose and repair bootstrap and front-page
failures in the isolated copy and include those fixes in the reviewed handoff.

Before proposing removal of a contributed extension, the procedure calls for
research into compatible releases, patches, dependencies and update paths,
and for explaining feature impacts. Approval to investigate is not approval
to remove functionality. If recovery is needed, the agent should assess
repair in the current state, explain any proposed rollback and alternatives,
and obtain explicit approval and a verified current-state backup before
restoring a checkpoint.

## Safety and isolation

Drupal upgrades are highly site-specific; core, dependencies, custom code,
database state, distributions and deployment requirements may require further
investigation.

Use a disposable local environment and an isolated database copy for testing
each milestone:

- Keep the main project unchanged until the operator approves the corresponding
  verified milestone handoff; preserve supplied source dumps.
- Preserve an original copy and uncommitted or ignored work, and account for
  private/public files and environment-specific configuration.
- Export or copy the chosen database to a standalone canonical dump, verify
  its checksum and readability, and snapshot the isolated destination before
  imports or other destructive operations.
- Verify project, database and writable-file separation; a distinct DDEV
  project name alone is not proof that operations target the correct resources.
  The agent checks live targets immediately before imports, updates and
  deletion, and verifies cleanup did not remove main or unrelated projects.
- Protect new sensitive artifacts with restrictive permissions. The procedure
  avoids `sudo` and broad recursive permission or ownership changes; it
  discloses necessary narrow changes and verifies transferred file modes.
- The skill assumes the developer has configured appropriate local network
  and outbound protections; it does not routinely audit or disconnect
  networks. **DDEV alone does not guarantee that mail, webhooks, payments
  or other production side effects are disabled.** The operator is responsible
  for those protections. An observed unintended connection to the site's
  production resources or side effect stops the run and must be disclosed.
- Back up and verify recovery of main code and database before each approved
  handoff, preserve unrelated local work, and run the reviewed database steps
  on main rather than implicitly replacing its database with an isolated copy.
- After a verified handoff, automatically remove that run's isolated checkout
  and project/database only when ownership and scope are certain. Retain
  backups and milestone artifacts. On refusal or failure, preserve the
  isolated environment and stop. Cleanup is incomplete if either the Git
  worktree registration or its directory remains; a residual directory is
  handled only after its exact ownership, contents and authorization are clear.

The skill requires an independent check for the latest stable Drupal 11
release and does not treat a Composer resolution or a `^11` constraint as proof
of success. A failed required check, dependency solve, database update or
integrity check is a blocker. The skill does not carry out the legacy Drupal 8
`media_entity` 1.x migration; incomplete legacy migration state must stop the
procedure and be resolved separately.

## Important warnings

Inspect commands and their effects before approval. The skill is not a
replacement for backups, staging validation, functional testing or a tested
recovery plan. Do not remove backups or milestone artifacts as part of
automatic cleanup, and do not imply success where the target release or
functionality remains unverified.

**Use at your own risk.** You are responsible for reviewing the procedure,
confirming its suitability for your site, protecting production data and
validating the result before any production deployment.
