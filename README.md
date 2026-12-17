# System Dependencies Snapshot (`config.txt`)

A snapshot of the development toolchains, runtimes, packages, and desktop applications installed on Windows 11 prior to a clean wipe.

## What's in [`config.txt`](./config.txt)

- **System Info**: Windows 11 Home (`10.0.26100`, AMD64)
- **CLI & Compiler Toolchains**: `git`, `gh`, `python`, `pip`, `node`, `npm`, `rustc`, `cargo`, `rustup`, `dotnet`, `java` (Temurin JDK 25), `cmake`, `nasm`, `gcc`/`g++` (WinLibs MinGW-W64), `adb`, and `code`
- **Rustup Toolchains**: `stable-x86_64-pc-windows-msvc`, `1.94.0-x86_64-pc-windows-msvc`
- **.NET SDKs**: `10.0.401`
- **Python Packages (`pip list`)**: Global packages including `huggingface_hub`, `pillow`, `capstone`, `pycdlib`, `PyYAML`, etc.
- **Node Global Packages (`npm list -g`)**: `@anthropic-ai/claude-code`, `@openai/codex`, `npm`
- **Windows Packages (`winget list`)**: Full list of installed dev tools, SDKs, runtimes, and desktop apps with their `winget` IDs and versions

## Quick Reinstall Reference (Post-Wipe)

Most core toolchains can be reinstalled directly via `winget` using the IDs recorded in `config.txt`:

```powershell
winget install Git.Git GitHub.cli Python.Python.3.12 OpenJS.NodeJS.24 Rustlang.Rustup Microsoft.DotNet.SDK.10 BrechtSanders.WinLibs.POSIX.UCRT Google.PlatformTools SoftwareFreedomConservancy.QEMU Microsoft.VisualStudioCode Google.Antigravity
```
