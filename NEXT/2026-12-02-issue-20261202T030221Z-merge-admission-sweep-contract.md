---
date: 2026-12-02
id: 20261202T030221Z
title: Adopt evaluation fingerprints for runner merge admission
impact: patch
---

Merge admission records an eligible check's fingerprint when its inputs still match. The plan job can read Actions runs, checks, and commit statuses within the existing caller permissions. Scheduled sweeps evaluate all planned heads until the repository enables skipping under the [organization rollout](https://github.com/verJSON/.github/issues/2323).
