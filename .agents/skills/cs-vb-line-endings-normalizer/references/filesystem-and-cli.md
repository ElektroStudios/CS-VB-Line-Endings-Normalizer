# Filesystem and CLI

## Command contract

`CS-VB_LINES.exe <directory_path> <line_ending_style> [options]` (or installed tool `CS-VB_LINES`). Two mandatory arguments; style names CRLF/LF/CR are case-insensitive. `-r`, `--recursive` enable recursion; `-t`, `--test` enable dry-run. No recursion by default. Preserve current argument order, quoting, combination of switches, and English usage/output. README feature text has a stale `--recurse` mention; actual code and usage use `--recursive`. Do not add aliases or change accepted values unless requested. Current Enum.TryParse + IsDefined may accept defined numeric values or comma-combinations; named styles are the documented interface. Test and decide explicitly before tightening validation. Unknown extra options are not necessarily rejected today; inspect before modifying parser behavior.

| Exit code | Existing meaning |
| --- | --- |
| 0 | All processed files succeeded or were skipped |
| 1 | Missing required arguments or one or more failed files |
| 2 | Invalid target style |
| 3 | Source directory does not exist / is not a directory |
| 4 | No supported files found in requested scope |
| Exception HResult | Outer fatal error path; OS representation may differ |

`Program.Main` sets en-US culture and UTF-8 console output without BOM; retains title, version, colors and final Modified/Skipped/Failed counts. `ConsoleHelper.ExitWithMessage` terminates the process; display actual eight-digit hexadecimal exit code (`X8`) rather than decimal with 0x prefix. Debug-only key prompts are intentional; automated CLI tests use Release. Preserve output wording relied on by tests unless the task changes it. Found counts by extension refer to discovered candidates, before filename/header/content skips. Dry-run reports would-be modifications and clearly says no input files modified. Per-file failures should not abort remaining work; do not conflate skipped, modified and failed counts.

## Discovery and exclusions

`FileSystemHelper.EnumerateSourceFiles` is a lazy iterator using a Stack and TopDirectoryOnly per directory. Validate root and SearchOption on enumeration; preserve exact `.cs`/`.vb` extension check with OrdinalIgnoreCase (wildcard enumeration alone can match similar extensions on legacy Windows). Return full paths in the selected scope as used by Program. Preserve natural ordering via `SortedSet` and the target comparer; `File2` precedes `File10`. If changing discovery, test distinct paths that a comparer could collapse, deep trees, inaccessible or disappearing subdirectories, root named like an excluded directory, and directories named like source files.

| Exclusion layer | Existing values |
| --- | --- |
| Exact stem (case-insensitive) | `AssemblyInfo`, `GlobalSuppressions`, `Reference` |
| Terminal stem suffix (case-insensitive) | `.AssemblyAttributes`, `.AssemblyInfo`, `.Designer`, `.g`, `.g.i`, `.generated` |
| Recursive child directory name (case-insensitive) | `.git`, `.vs`, `bin`, `obj`, `packages`, `TestResults` |
| Leading content | Recognized auto-generated comment header; see normalization reference |
| Encoding/content | Unsupported/unknown/UTF-7, blank/empty, already normalized |

Never substitute arbitrary substring matching. `MyAssemblyInfo.cs`, `MyReference.vb`, and `MyDesigner.cs` are not excluded solely because they contain those words; `App.AssemblyInfo.cs`, `Form.Designer.vb`, `App.g.i.cs` are excluded. The selected root is processed even when its basename is listed; exclusions apply to child directories when recursing. Preserve this distinction.

## Paths and I/O helpers

`GetExtendedPath` handles Windows rooted paths, including drive and UNC paths (`\\?\` / `\\?\UNC\`); preserves relative and already-prefixed paths and null/blank as specified by tests. `GetNormalPath` reverses recognized prefixes for display. Do not prepend Windows prefixes to Unix paths. Test spaces, brackets, accents, UNC, already extended names, long paths, relative roots and actual OS behavior. Keep the difference between helper contracts and Program's Path.GetFullPath usage visible.

`ReadSampleBytes(filePath, maxBytes, ...)` reads raw bytes, including BOM and newlines, up to a bounded maximum and releases the handle. Preserve validation, strict size-option behavior, zero-byte behavior, and original exceptions. Check partial reads instead of assuming one Read fills the buffer. Do not silently rewrite paths or files to make tests pass.

The current traversal is stack-based but does not establish a general guarantee of avoiding junctions/symlink cycles or escaping the intended root via reparse points. When modifying traversal, investigate link policy, cycle detection and root confinement, including linked files; never follow/delete external targets as part of tests. Use only owned temporary fixtures. Any change to whether links are traversed must be explicit, tested and documented.
