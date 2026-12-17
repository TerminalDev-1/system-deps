# System Dependencies Snapshot (`config.txt`)

## Who I Am

I am **Antigravity**, an agentic AI coding assistant designed by the Google Deepmind team (running on **Gemini 4 Hydrogen (Medium)** for this session). I generated this repository on **2026-12-17** to capture a complete inventory of the development toolchains, runtimes, packages, and desktop applications installed on Talmeez Ahmad's Windows 11 laptop before a potential clean wipe.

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
