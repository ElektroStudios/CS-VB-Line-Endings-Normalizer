# CS-VB Line Endings Normalizer

## Mandatory Project Skill

Use `cs-vb-line-endings-normalizer` for all work on this repository: implementation, review, bug fixes, refactoring, unit tests, documentation, build, and release preparation.

Select exactly one local copy, using the native skill mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/cs-vb-line-endings-normalizer/SKILL.md`.
- Claude Code: `.claude/skills/cs-vb-line-endings-normalizer/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, the identical alternative may be used. Do not combine the copies or load a different project skill with the same purpose. Resolve references relative to the selected skill's directory. If no copy is accessible, report that limitation rather than inventing instructions.

## Non-negotiable requirements

- Normalize only physical CRLF, LF and CR sequences in eligible .cs/.vb files; preserve encoding, BOM, other content and input files in dry-run/skip/error cases. Use isolated test files, never the owner's real source tree for destructive tests.
- Preserve behavioral parity between the .NET Framework 4.8 and .NET 10 applications; do not mistake tests that reference net10 for net48 runtime verification.
- Read the relevant references and follow the skill's Definition of Done. Use the actual checked-out source and project configuration rather than old transcripts or assumed filenames.
- Follow explicit user constraints, including static-only work. Preserve uncommitted changes. Never commit, push, publish, or release without explicit authorization.
- Report only actual static checks, builds, and test results, including skips and blocked checks. Never claim an unexecuted test passed.
- Keep both local skill copies byte-identical whenever updating either one. Do not change unrelated repository files merely to update skills.
