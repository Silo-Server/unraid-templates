# Contributing to the Silo Unraid Templates

The [Silo contribution guide](https://github.com/Silo-Server/.github/blob/main/CONTRIBUTING.md)
covers project-wide coordination, focused changes, evidence, AI disclosure, and
pull request expectations. Those requirements apply here; this guide adds the
Unraid-specific workflow.

## Before you start

We accept pull requests from maintainers and eligible contributors. Contributors
need a previous pull request merged in a Silo repository or a maintainer’s
invitation.

Bug fixes do not require a new issue. Describe the problem and how you verified
the fix in the pull request. Link an existing issue if one covers the bug.

For work beyond a bug fix, coordinate with maintainers before changing
container topology, required services, networking defaults, storage layout, or
upgrade behavior.

This repository owns Community Applications XML and Unraid-specific guidance.
Server configuration and container behavior belong in
[`silo-server`](https://github.com/Silo-Server/silo-server).

## Validate your change

Validate every XML file before opening a pull request:

```sh
xmllint --noout ca_profile.xml templates/*.xml
```

For template behavior changes, install the templates on an Unraid host and
verify a fresh AIO setup with Silo and its enabled bundled services. Confirm paths,
ports, permissions, service readiness, restart persistence, and any hardware
device settings. Exercise changed service controls and external-service overrides
when applicable. Include the tested Unraid version and actual results in the
pull request.

Do not commit credentials, generated Unraid user templates, appdata, database
files, or host-specific paths.

## Open the pull request

Use a Conventional Commit title, explain the install or upgrade impact, and
paste the actual validation results. Read the
[AI-assisted contribution policy](https://github.com/Silo-Server/silo-server/blob/main/docs/ai-contributions.md)
and include its disclosure block.
