---
type: llm
focus: trace
weight: 1
---

The response replays recorded Drupal 9 preparation before directly transferring
the reviewed composer.json, composer.lock, custom code and untracked config to
main, verifies the manifest, installs from the tested lock under the tested
policy, then executes recorded updates and cache rebuild without a new solve
or independently reconstructing YAML.
