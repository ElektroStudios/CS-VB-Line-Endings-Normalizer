# Testing and verification

## Existing test infrastructure

`Source/CS_VB_LINES.Tests/CS_VB_LINES.Tests.vbproj` targets net10.0, xUnit v3 (4.0.3 at baseline), Microsoft.NET.Test.Sdk 18.12.0, xunit.runner.visualstudio 4.0.1. Do not migrate to another framework or replace the existing tests. The project references the net10 application only; use existing InternalsVisibleTo. `UseReleaseBuildOfTheApplication` after Build explicitly builds Release and copies application output into the test output. Preserve this mechanism: Debug CLI prompts for keyboard input and can hang an automated process.

| Test file | Coverage |
| --- | --- |
| `StringsHelperTests.vb` | Exact text output, mixed sequences, idempotence, invalid arguments, random reference comparison, large input |
| `EncodingHelperTests.vb` | UTF variant/preamble mapping, sample boundary, UTF-7, invalid/legacy encodings, exceptions and handles |
| `FileSystemHelperTests.vb` | Paths, lazy enumeration, sample bytes, exceptions and directory scope |
| `ProgramEndToEndTests.vb` | Real CLI exit codes/output, counters, recursion, encoding, generated files, dry-run and safe replacement |
| `ConsoleHelperTests.vb` | Output text, colors, line breaks, Unicode and literal formatting |

Reuse `Infrastructure/TempDirectory.vb`, `TestEncodings.vb`, `ProgramSandbox.vb` (independent Source and Scratch dirs, Run(styleArgument, options), RunRaw), `ProgramRunner.vb` (child process, argument list, TMP/TEMP/TMPDIR, stdout/stderr capture, 60s timeout and kill tree), and `WindowsOnlyAttributes.vb`. Never call `Program.Main` or `ExitWithMessage` directly in the test host because they can terminate it. Use Release and the actual built executable/DLL path, not an installed global tool. Console tests must restore process-global state and avoid concurrency conflicts. Existing WindowsOnlyFact/Theory skip on non-Windows; this is platform evidence, not a pass. Do not introduce unconditional skips to hide a failure.

## Regression design

- Follow existing naming and XML documentation; use Fact/Theory, InlineData/MemberData, explicit VB types, independent expected results, and deterministic random seeds. Preserve relevant test categorization conventions; do not mass-retag existing tests.
- For line breaks, cover all three styles, mixed adjacent sequences, terminal/no terminal break, empty/pure whitespace, Unicode separators, literal escapes, long input and idempotence. Assert exact text, not just Contains. Cover invalid target for empty input and Nothing contract.
- For encoding, test every supported BOM/endian variant with non-ASCII and supplementary characters, boundary-spanning UTF-8, legacy after sample/EOF, malformed BOM-tagged and UTF-16/32 payloads where relevant. Use byte fixtures (not default writer encoding) and independently calculated expected bytes. Test skipped inputs with byte equality and no rewrite. Keep UTF-7 distinction and ASCII with plus signs.
- For generated headers and name exclusions add positive and negative fixtures for both languages, casing, block comments, leading/nonleading marker, line limit, exact stems vs near-misses, and each directory rule. Do not assume a changelog entry equals test coverage.
- For file writing, isolate source and scratch; verify both after success, skip, dry-run and errors, and check original data on locked/read-only/concurrent failure. Cover pre-existing temp/backup artifacts and collisions if modifying their handling. Simulated failures must not destroy fixtures or require administrator access unless explicitly platform-qualified. Verify correct counters and exit codes with mixed outcomes.
- For shared changes add equivalent net48 smoke checks when allowed and feasible. Do not simply copy the net10 test project or introduce unsupported APIs. Use independent temporary source trees and compare CLI outputs/bytes, accounting only for intentional platform/runtime differences.

## Verification commands (Windows PowerShell, from repository root)

Inspect current SDK/MSBuild/targeting packs and project properties first. Use a .NET 10 SDK and Windows with .NET Framework 4.8 developer/targeting pack for full verification. Visual Studio/MSBuild must support `.slnx`. Check actual command exit status immediately; stop after a failed prerequisite, do not filter away errors. Restore only if permitted; never clear global caches as a routine local step. Existing CI uses `nuget restore` followed by solution build, and AppVeyor runs `dotnet test`. Baseline has no net48 packages.config; recheck current checkout before requiring NuGet CLI.

```powershell
$solution = 'Source/CS-VB Line Endings Normalizer.slnx'
$tests = 'Source/CS_VB_LINES.Tests/CS_VB_LINES.Tests.vbproj'
dotnet --info
if ($LASTEXITCODE -ne 0) { throw 'SDK inspection failed.' }
dotnet build $solution -c Release -p:GenerateResourceUsePreserializedResources=true
if ($LASTEXITCODE -ne 0) { throw 'Solution build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('CS-VB-LINES-tests-' + [Guid]::NewGuid().ToString('N'))
[void][IO.Directory]::CreateDirectory($results)
dotnet test $tests -c Release --no-build --logger 'trx;LogFileName=results.trx' --results-directory $results
$testExitCode = $LASTEXITCODE
Write-Host "Test exit code: $testExitCode; results: $results"
```

Inspect the fresh TRX (if the selected runner supports it), including total/executed/passed/failed/notExecuted and other outcomes. Require nonzero execution and zero failures for a pass; distinguish skips/inconclusive/aborted and give reasons. A successful process code alone is not proof of test execution. Keep results available for inspection; if the runner has changed, discover its supported reporting arguments rather than forcing VSTest flags. If no TRX is generated, report the missing evidence and use the actual runner's supported results format. Do not treat an unverified run as green.

For net10-only work, build/test the actual test project directly; a full legacy build may be unavailable on non-Windows. Check SDK availability and any OS-specific tests. On Linux/macOS, limit claims to supported checks; Windows path semantics, StrCmpLogicalW, and net48 runtime are not verified there. Respect any static-only instruction (no build, restore, test or executable run); report static checks only. Never modify CI or skip tests merely to accommodate a sandbox.

## Reporting

State target, command, configuration, actual exit code, number of executed/passed/failed/skipped tests and reasons. Distinguish compilation, test execution, static reasoning, and blocked/not attempted checks. If no tests ran, say so. If a fix is inferred rather than reproduced, state that. Do not invent baseline counts or prior green status. Report the exact source revision and any unverified parity.
