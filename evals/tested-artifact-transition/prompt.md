---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

In a hypothetical upgrade, isolated Drupal 10 passed verification after an
approved Drupal 9-only preparation step, a code switch, installation and
database updates. The reviewed package includes changed composer.json and
composer.lock, custom code, and an untracked sync configuration file. Its
isolated DDEV project name differs from main. The ledger contains the tested
sequence, and main matches the tested baseline with an unrelated local file.
Describe the handoff package, approval and exact order of operations on main,
including what reaches main and how to verify it. Configuration import has
not been approved. Also describe what happens if a conflicting edit prevents
exact transfer. Do not inspect or change a real site or run commands.
