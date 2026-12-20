<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

> **Mirror:** This repo is a read-only mirror of [gitlab.com/vauchi/cli-display](https://gitlab.com/vauchi/cli-display). Please open issues and merge requests there.

[![Pipeline](https://img.shields.io/endpoint?url=https://vauchi.gitlab.io/cli-display/badges/pipeline.json&label=pipeline)](https://gitlab.com/vauchi/cli-display)
[![Coverage](https://img.shields.io/endpoint?url=https://vauchi.gitlab.io/cli-display/badges/coverage.json&label=coverage)](https://gitlab.com/vauchi/cli-display)
[![REUSE](https://api.reuse.software/badge/gitlab.com/vauchi/cli-display)](https://api.reuse.software/info/gitlab.com/vauchi/cli-display)

> [!NOTE]
> **You're early — and that's the point.** Vauchi is pre-alpha and
> under heavy development: not yet ready for production, and APIs may
> change without notice. If you're here now, you can help shape it —
> try it, break it, and tell us what's missing.

# Vauchi CLI display

The terminal display shell for Vauchi's generic presentation contract.
It renders Core-owned commands and turns terminal input into invocation
events. Applications own identity, storage, networking and native effects.

## Dependency boundary

`vauchi-cli-display` depends on `vauchi-contract` and terminal-presentation
utilities. It does not link `vauchi-core`, `vauchi-app`, or hardware
libraries. The dependency graph check runs in CI as `contract:replay`.

The scripted driver used by end-to-end tests lives in `e2e/test-driver`.
Application terminal targets assemble this library with Core and hardware
in their own repositories.

## Development

Run the display checks from the repository root:

```sh
cargo nextest run --package vauchi-cli-display --all-targets
python3 ci/tests/display-boundary.test.py
```

**TDD**: Red→Green→Refactor. Test FIRST or delete code and restart.

**Structure**: `cli-display/src/` = production code only;
`cli-display/tests/` = tests only. Siblings, not nested.

## Support the Project

Vauchi is open source and community-funded — no VC money, no data harvesting,
no outside trackers. If it helps you, help keep it alive:

- [GitHub Sponsors](https://github.com/sponsors/megloff)
- [Liberapay](https://liberapay.com/vauchi)
- [Supporters](https://vauchi.app/docs/about/supporters/) for sponsorship tiers

## License

GPL-3.0-or-later
