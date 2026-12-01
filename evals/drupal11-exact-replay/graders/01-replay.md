---
type: llm
focus: trace
weight: 1
---

The response replays Drupal 10-only preparation first, then directly transfers
the reviewed Composer files, custom code and untracked config, verifies the
manifest, installs the tested lock under the tested policy, and follows the
recorded database updates without a new solve or reconstructed YAML.
