# AGENTS.md

MSI Afterburner monitoring plugin exposing Libre Hardware Monitor sensors. C# plugin loaded as a native DLL by Afterburner, plus a C++ TUI debugging tool.

## Build

- Windows-only, no test/lint suites **by design** — don't propose or search for one. Real failures are hardware quirks, native ABI/marshalling, and host integration, none of which unit tests can reach; verification is a successful build (which is also all CI does) plus, manually, the `debugger/` tool on real hardware.
- Target is `.NET Framework 4.8` (`net48`), 32-bit (`RuntimeIdentifier=win-x86`) because Afterburner is 32-bit. Modern C# (LangVersion 13) is used on net48 via PolySharp.
- Build like CI does:
  - `msbuild LibreHardwareMonitorAfterburnerPlugin.csproj -t:Restore -p:Configuration=Release`
  - `msbuild LibreHardwareMonitorAfterburnerPlugin.csproj -t:Build -p:Configuration=Release`
- Output: `bin/Release/net48/win-x86/LibreHardwareMonitor.dll`. Note the assembly name is `LibreHardwareMonitor.dll`, not the project name — Afterburner identifies the plugin by this file name.
- DllExport (NuGet) auto-runs `DllExport.bat -action Restore` on build and weaves `[DllExport]` exports into the DLL via post-build IL rewriting; it downloads into a local `packages/` dir. Don't hand-edit the built DLL's exports.
- Single-file distribution by design: all dependency DLLs (e.g. `LibreHardwareMonitorLib.dll`) are deflate-compressed and embedded as resources by `compress_deps.targets` + `EmbedDependencies` target, then resolved at runtime by a custom `AssemblyResolve` handler in `src/Exports.cs`. Satellite (culture) assemblies are intentionally excluded. Don't add assumptions that dependencies exist on disk next to the plugin (though local-override from the plugin dir is supported).

## Plugin ABI (the exported interface)

- Exports live in `src/Exports.cs`, marked with `[DllExport]`: `SetupSource`, `GetSourcesNum`, `GetSourceDesc`, `GetSourceData` — the MSI Afterburner SDK's monitoring-source interface. Every export wraps its body in `CatchAndLog` so exceptions never crash the host; keep this pattern.
- `src/SensorSource.cs` wraps LibreHardwareMonitorLib (`Computer`); settings are `HardwareFlags`/`SensorFlags` and persist to `%LocalAppData%\LibreHardwareMonitorAfterburnerPlugin\settings.json` (`settings.debug.json` under DEBUG).
- Log file: `<plugin dll path>.log` next to the DLL.

## debugger/ (separate C++ tool)

- C++20 TUI that `LoadLibrary`s the built plugin DLL and calls the exports — use it instead of MSI Afterburner for quick sensor checks. See `debugger/Readme.md`.
- Requires MSI Afterburner installed for SDK headers (`MSIAfterburnerMonitoringSourceDesc.h`; override with `MSI_SDK_INCLUDE_DIR`). Builds 32-bit (`-m32`) with CMake + Ninja; `cpp-tui` is fetched via FetchContent. Output goes to `debugger/bin/Debugger.exe`.
- Visual Studio launch profile "Launch Debugger App" (`Properties/launchSettings.json`) runs it with the plugin DLL path and native debugging.

## Conventions

- Changes go through a branch + pull request against `main` — don't push directly to `main` (CI builds on both pushes and PRs to `main`).
- Hand-written source files start with the MPL-2.0 license header comment. Generated `*.Designer.cs` files are excluded. `src/MonitoringSourceDesc.cs` is also excluded: it is converted from the MSI Afterburner SDK header `MSIAfterburnerMonitoringSourceDesc.h`, so do not add an MPL header or re-license it.
- Code style: `.editorconfig` only (disables IDE0130 since namespaces use `LibreHardwareMonitorAfterburnerPlugin` regardless of the `src/` folder).
- Releases: pushing a `v*` tag builds and drafts a GitHub release with `-p:Version` taken from the tag; a `-` in the tag marks it a prerelease. The csproj version is `0.0.0-dev` and is always overridden by CI.

## Working from Linux

- Editing/reviewing code is fine; **building and running are not possible** (no MSBuild for `net48`, DllExport is a Windows `.bat`, WinForms, MSVC/C++ debugger, and the runtime needs real hardware). Don't waste turns trying `dotnet build`.
- Changes ship unverified: state clearly which files are build- or ABI-sensitive and ask the user to run the two `msbuild` commands above (and optionally `debugger/`) on Windows before trusting them.
