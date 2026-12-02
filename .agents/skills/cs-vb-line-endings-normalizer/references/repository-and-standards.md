# Repository and engineering standards

## Inspected baseline

Repository: https://github.com/ElektroStudios/CS-VB-Line-Endings-Normalizer
Baseline: `main`, commit `37748f7885cf821543f0cc4f0b453f7b241c9fac`, version 1.2.0. These facts describe the inspected revision; always rediscover them in the current tree. The tool is implemented in VB.NET, processes `.cs` and `.vb` as text, and does not depend on Roslyn or compile the input. The public README describes Windows support; do not promise full cross-platform support merely because .NET 10 can run on Linux.

## Actual layout

| Location relative to repository | Role |
| --- | --- |
| `Source/CS-VB Line Endings Normalizer.slnx` | Solution with both applications and the tests |
| `Source/net48 project/CS-VB_LINES_net48.vbproj` | Classic .NET Framework 4.8 executable; explicit Compile entries; empty RootNamespace |
| `Source/net10 project/CS-VB_LINES_net10.vbproj` | SDK-style net10.0 executable/tool; root namespace `CS_VB_Line_Endings_Normalizer` |
| `Source/CS_VB_LINES.Tests/CS_VB_LINES.Tests.vbproj` | SDK-style net10.0 xUnit v3 tests, references only net10 app |
| `Program.vb`, `LineEndingStyle.vb` (both app roots) | CLI workflow and target enum |
| `Source/net48 project/Helpers/`, `Source/net10 project/helpers/` | ConsoleHelper, EncodingHelper, FileSystemHelper, StringsHelper |
| `Source/net48 project/DevCase/`, `Source/net10 project/devcase/` | Natural comparison fallback and Win32 interop |
| `Source/net48 project/My Project/AssemblyInfo.vb` | Legacy assembly version and identity |
| `README.md`, `Source/README.nuget.md`, `Docs/CHANGELOG.md` | User-facing behavior, package and release history |
| `.github/workflows/build.yml`, `appveyor.yml` | Windows CI and analysis |

Case matters on case-sensitive checkouts: `Helpers` vs `helpers`, `DevCase` vs `devcase`. Preserve exact relative paths, including spaces, case and solution extension. Do not casually rename or merge the independent projects. New compiled files require explicit registration in the classic project; SDK-style projects normally glob sources. Preserve generated `My Project` files unless the task specifically requires their regeneration. Inspect project references, conditional definitions, and effective `.editorconfig` before editing.

## Framework parity

- Both apps expose `CS-VB_LINES`. Keep common functionality equivalent, allowing intentional differences for framework APIs, assembly metadata, diagnostics and platform support. Compare corresponding implementations in full; do not ignore a fixed number of header lines or assume copied files are identical.
- `#If NETCOREAPP Then` selects modern APIs such as generic enum helpers, `CompareOptions.NumericOrdering`, modern argument guards, and ordinal overloads. Keep classic equivalents in net48 (non-generic Enum methods, explicit exceptions, `String.Replace`/`IndexOf` alternatives). Do not introduce Span/Memory or other unsupported APIs into net48; no new compatibility packages just to make modern syntax work.
- net48 natural ordering uses the vendored `StringNaturalComparer` and Windows `StrCmpLogicalW`. net10 uses invariant numeric ordering. Preserve intent; do not assume both comparers order every Unicode or case variant identically. Check equality collisions if changing the `SortedSet` comparer.
- The net48 project sets Option Infer On at project level; existing handwritten shared sources explicitly set Off. Preserve `Option Strict On`, `Option Explicit On`, `Option Infer Off` in new handwritten VB files. Do not change project-wide settings without a reason.
- Keep explicit local/lambda types, English identifiers/comments/errors and Microsoft-style XML documentation (including private helpers); follow existing regions and spacing. Preserve existing file encoding/BOM and newline style; avoid whole-file reformatting. The utility's input encoding policy is separate from repository source formatting.
- Use fail-fast argument checks consistent with each method's documented contract; do not replace intentional false/empty/unchanged returns with exceptions or silently swallow new errors. Avoid redundant validation and recursion; prefer a stack for deep traversal. LINQ is fine where readable and not a hot-path penalty; do not use it to force state mutation. Use ordinal comparisons for protocol tokens; retain explicit culture for output and natural ordering. Do not introduce async merely for stylistic reasons; if async is needed, use ConfigureAwait(False) where context is unnecessary.
- Keep the existing `.editorconfig` rules; do not add suppressions to hide real defects. If an analyzer is wrong, demonstrate it and document a narrowly scoped exception.

## Change impact

For each affected behavior, inspect Program, helpers, enum, target-specific branches, test fixtures, CLI docs, and packaging. For common helpers shared conceptually with other repositories, use only this checkout as the source of truth: do not copy fixes or whole files from CS-VB Public Members Summary Generator without verifying semantics and API differences. Do not modify that other repository as a side effect.
