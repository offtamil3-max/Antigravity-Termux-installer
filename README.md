# Google Antigravity CLI — Android Termux Installer

> Status: initial repository bootstrap. This project does **not** claim that native Android/Termux execution is supported. The official Linux CLI installer is published by Google, but Google’s public CLI documentation does not currently specify Android/Bionic support or an ARM64 CLI binary contract.

## Verified upstream information (2026-12-08)

- Google publishes the CLI install command: `curl -fsSL https://antigravity.google/cli/install.sh | bash`.
- Google documents the default Linux/macOS CLI path as `~/.local/bin/agy` and suggests verifying with `agy --version`.
- Google’s Linux desktop requirements mention glibc >= 2.28 and glibcxx >= 3.4.25. Those are desktop-app requirements; do not assume they define the CLI runtime ABI.
- The public docs do not establish that the installer supports Android/Bionic or that its Linux CLI payload is ARM64.

Sources:
- https://antigravity.google/download
- https://antigravity.google/docs/getting-started/?tab=cli

## Safety and compatibility policy

This repository must not patch, repackage, mirror, or source unofficial Antigravity binaries. It must not label a PRoot route as supported until the official installer and downloaded executable have been tested inside that exact ARM64 distro. Likewise, Bionic support must not be assumed from `uname -m` alone. The runtime needs to be identified by inspecting the actual downloaded executable (ELF class, machine, interpreter and dependencies) and running a smoke test.

Until that evidence exists, the correct behavior is a clear **unsupported / unverified** report and actionable instructions to use a Google-documented Linux environment. No fake install-success message is permitted.

## Current repository status

This repository is empty at bootstrap. The first commit intentionally establishes the verified findings and guardrails rather than installing an unverified binary. An installer implementation should be added only after the upstream CLI installer and Linux ARM64 payload have been inspected and the relevant execution path can be tested.

## Research checklist for implementation

1. Inspect the official installer script without executing it: `curl -fsSLo /tmp/agy-install.sh https://antigravity.google/cli/install.sh`.
2. Read and review the script; identify its official metadata/download endpoints and platform selection rules.
3. Fetch only the artifact URL selected by the official script. Do not guess URL patterns.
4. Inspect the artifact with `file`, `readelf -h`, `readelf -l`, `readelf -d`, and `ldd` where applicable. Record architecture, interpreter, SONAMEs and runtime dependencies.
5. Run `agy --version` and the documented interactive first-launch/authentication flow in a clean ARM64 Debian/Ubuntu PRoot test environment before enabling that route.
6. Test native Termux separately. PRoot success does not imply native Bionic compatibility.
7. Add CI/shell tests for detection and installer safety. Clearly separate static tests from real Android device tests.

## License

MIT. See `LICENSE` (to be added with the implementation).