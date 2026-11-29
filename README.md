# Drupal 9.5 to Latest Stable Drupal 11 Upgrade Skill

This skill provides a repeatable, site-adaptable procedure for upgrading a
Drupal 9.5 application to the latest stable Drupal 11 release available at the
time of the run. Because Drupal major versions cannot be skipped, the upgrade
is staged through Drupal 10 and requires verified database updates and
compatibility checks before Drupal 11 is installed.

The procedure begins by identifying the exact Drupal 9.5 code and database
state, confirming that they belong together, and establishing a supported
upgrade path. It preserves the selected source database as a standalone,
checksummed dump before any migration work begins and performs all updates on
isolated code and database copies.

It includes guidance for:

- choosing and verifying a supplied database dump or a DDEV database export;
- creating an isolated code checkout and database environment;
- inventorying Composer constraints, PHP requirements, patches, profiles,
  contributed modules, themes, custom code and removed features;
- preparing Drupal 10, including pending core and contributed updates;
- upgrading to the independently resolved latest stable Drupal 11 release;
- running Drupal database updates, configuration checks and cache rebuilds;
- validating content, media, files, routes, login, editors and custom workflows;
- reporting pre-existing issues, upgrade blockers and unverified behavior.

The interactive procedure is in [`SKILL.md`](SKILL.md). Current official
sources and detailed compatibility guidance are in
[`reference/upgrade-guide.md`](reference/upgrade-guide.md). Eval prompts and
graders are in [`evals/`](evals/).

## Using the skill

1. Make the skill available to your AI agent and ask it to upgrade or re-run an
   upgrade of a Drupal 9.5 site to Drupal 11.
2. Provide access to the site repository and local development environment.
   For every run, the agent must establish whether to start from a supplied
   database dump or the existing main DDEV database, confirm its provenance,
   and verify that it matches a supported code revision. A database dump alone
   does not establish the Drupal version.
3. Keep site-specific values and credentials in a private, untracked
   `site-params.env` file, not in this skill. The example is
   [`site-params.example.env`](site-params.example.env).
4. Review the discovery report and proposed milestones before work begins. The
   skill requires confirmation before modifying custom code or configuration,
   replacing or removing functionality, applying patches, importing
   configuration or making other consequential choices.

The procedure can be adapted by other AI agents that can read Markdown skill
instructions, execute shell commands and work with Composer, Drush, Git and
the required development tools. Agents without those capabilities can still use
the documentation as a manual checklist, but must not assume they can execute
or validate upgrade commands.

## Safety and isolation

This skill and its supporting documentation are experimental starting points,
**not production-ready or guaranteed upgrade tooling**. Drupal upgrades are
highly site-specific; core, dependencies, custom code, database state,
distributions and deployment requirements may require further investigation.

Use only a disposable local environment and an isolated database copy:

- Never modify the source database, supplied dump, source worktree or main DDEV
  project as part of the upgrade.
- Preserve an original copy and uncommitted or ignored work, and account for
  private/public files and environment-specific configuration.
- Export or copy the chosen database to a standalone canonical dump, verify
  its checksum and readability, and snapshot the isolated destination before
  imports or other destructive operations.
- Verify that code, database, PHP, file storage, environment variables,
  mounts, external services and outbound effects are isolated. Do not assume
  that a separate DDEV project name provides isolation.
- Disable outgoing mail, scheduled jobs, webhooks, payments and other
  production side effects. Stop if isolation or production-side-effect
  protection cannot be demonstrated.

The skill requires an independent check for the latest stable Drupal 11
release and does not treat a Composer resolution or a `^11` constraint as proof
of success. A failed preflight, dependency solve, database update, integrity
check or test is a blocker. The skill does not carry out the legacy Drupal 8
`media_entity` 1.x migration; incomplete legacy migration state must stop the
procedure and be resolved separately.

## Important warnings

Inspect commands and their effects before approval. The skill is not a
replacement for backups, staging validation, functional testing or a tested
recovery plan. Do not remove the isolated worktree, DDEV project or backups
without approval, and do not imply success where the target release or
functionality remains unverified.

**Use at your own risk.** You are responsible for reviewing the procedure,
confirming its suitability for your site, protecting production data and
validating the result before any production deployment.
