<!--
filename: README.md
created:  2026-07-23
modified: 2026-07-23 00:00:00 JST
version:  1.0.0 (1)
changes:  Initial creation.
-->
<!--
Copyright 2026 Tommy Heyser
Licensed under the MIT License — see LICENSE for details.
-->

# ai-utils

Standalone tools for working *with* AI coding assistants more effectively —
extracted from a personal workspace where they were developed and used daily
alongside tools like Claude Code and Codex.

## What's here

Tools that help keep AI-assisted repos consistent and auditable, for example:

- **`audit_file_header.sh`** — validates and maintains a standard file header
  block (filename, created/modified timestamps, semver version, changes log)
  across a repo, so an AI assistant can check or update file metadata without
  needing to read an entire file first.

More tools will be added over time as they're generalized out of the private
workspace they were built in.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
