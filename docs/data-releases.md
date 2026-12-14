---
title: Signed lifecycle data releases
description: Published Ebb lifecycle data releases and associated verification assets.
permalink: /data-releases/
layout: list
list:
  collection: data-releases
  sort: createdAt desc
  fields: [title]
  columns:
    - field: title
      label: Release
---

Follow signed data releases by [RSS](https://velella.sh/ebb/feed.xml) or [Atom](https://velella.sh/ebb/atom.xml).

<!-- pipeline-health:start -->
## Pipeline health

Week ending 2026-12-14, built from the GitHub Actions runs API and importer output.

| Pipeline | Runs | Success | Reruns | Median seconds |
| --- | ---: | ---: | ---: | ---: |
| importers.yml | 2 | 50% | 1 | 11 |
| pipeline-health.yml | 2 | 50% | 0 | 36 |
| reverify.yml | 4 | 75% | 2 | 11 |
| seed.yml | 3 | 100% | 0 | 9 |

Automatic fixes this week: 1.

Importers switched off:

- None.
<!-- pipeline-health:end -->
