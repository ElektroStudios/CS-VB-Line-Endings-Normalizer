---
name: cs-vb-line-endings-normalizer
description: >-
  Develop, review, fix, refactor, test, document and prepare releases of CS-VB Line Endings Normalizer (CS-VB_LINES), a VB.NET CLI for CRLF/LF/CR normalization of C# and VB.NET source files on net48 and net10. Covers UTF encoding and BOM preservation, generated-file exclusions, safe replacement, dry-run, CLI, regression tests and framework parity. Use for this repository's implementation, revisions, reviews, bugs, pruebas, correcciones, refactorización, compilación y documentación.
---

# CS-VB Line Endings Normalizer

## Scope and priorities

Use this skill for all work on this repository. It is not a general formatting tool or a Roslyn analyzer. The application rewrites real source files; data integrity is more important than throughput or reducing code size. Explicit user constraints take precedence over skill defaults. Do not change files outside the requested scope. Project-specific conventions supersede generic coding preferences when they conflict.

## Required workflow

1. Locate the actual repository root, inspect the current working tree and relevant instructions. Treat the checked-out revision as authoritative; historical reference details are a starting point, not immutable paths or versions. Do not overwrite local edits or fetch/merge/reset automatically. If only attachments are supplied, work on those; retrieve remote files only when relevant and permitted.
2. Read [repository and standards](references/repository-and-standards.md) and [lessons and regressions](references/lessons-and-regressions.md) before editing. For source changes inspect corresponding files in both frameworks and affected tests before deciding on a fix.
3. Read the applicable references below in full; for modifications that touch file content, encoding, scanning or writing, read the first three technical references together.
4. Identify the existing behavior, intended change, potential data-loss paths and regression coverage. Make the smallest coherent change across affected projects, not an isolated patch that creates divergence.
5. Add or update meaningful unit and end-to-end regression tests for changed behavior. Never change expectations merely to make a failing test pass. Respect static-only requests: no restore, build or execution when prohibited.
6. Run permitted verification in the actual supported environment; report actual results, skipped or blocked checks and platform limitations. Tests of net10 do not prove net48 runtime behavior.
7. Deliver only the requested changes, following the [delivery and release guide](references/delivery-and-release.md). If updating this skill, keep the two distributed copies byte-identical.

## Reference map

| Reference | Read when |
| --- | --- |
| [repository-and-standards.md](references/repository-and-standards.md) | Every task; framework differences and source conventions |
| [normalization-semantics.md](references/normalization-semantics.md) | CR/LF/CRLF, text transformations, generated header detection |
| [encoding-and-file-integrity.md](references/encoding-and-file-integrity.md) | Encoding detection, BOM, safe writes, backups, dry-run, failures |
| [filesystem-and-cli.md](references/filesystem-and-cli.md) | Discovery, exclusions, natural ordering, paths, switches, reporting |
| [testing-and-verification.md](references/testing-and-verification.md) | Tests, compilation, test runner, evidence and cross-target coverage |
| [lessons-and-regressions.md](references/lessons-and-regressions.md) | Every task; known fixes and open review risks |
| [delivery-and-release.md](references/delivery-and-release.md) | Changes, archives, documentation, CI and versioning |

## Definition of Done

- Actual scope and current revision identified; no unrelated edits or silent feature removals.
- Both targets reviewed; differences justified and compatible with their framework APIs and project style.
- Only CR/LF line-break sequences are changed in eligible source files; original encoding, BOM, all other text, and intended line-break counts preserved. Skipped and dry-run input files remain untouched.
- File replacement failure, temp/backup ownership, exclusions and counters checked where relevant; no unsafe tests on real source trees.
- Existing and new regression tests assessed. Report actual build/test counts and exit codes, including skips; zero executed tests is not a pass. Never imply net48 runtime coverage from net10 tests.
- Relevant docs updated only when needed; no unapproved commit, push, publish or release. Explain remaining risks and verification limits.
