<div align="center">

# NitroTools

**Make Windows 10/11 run lean, with proof. Claude measures your PC, proposes changes, applies them only after you approve, and shows the numbers before and after. Anything that does not measurably help is rolled back.**

Windows 10 and 11 · 8–64 GB RAM · Claude Code plugin · per-user install, no admin rights

[**Download latest**](https://github.com/Tachys-Systems/nitrotools-releases/releases/latest) · [All releases](https://github.com/Tachys-Systems/nitrotools-releases/releases)

![license](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)
![release](https://img.shields.io/github/v/release/Tachys-Systems/nitrotools-releases)

</div>

## Why NitroTools

Most Windows "tweakers" flip switches blindly. NitroTools does it the other way around: it **measures first**, changes **one step at a time**, runs a smoke test, measures again and keeps only what the numbers support.

- **Measured, not guessed.** Every change is judged by before/after measurements with a noise-aware verdict.
- **Claude as the interface.** The bundled `nitrotools` plugin gives Claude Code typed tools, a tuning skill and a guard hook. Just ask: "what is wrong with my PC?"
- **You stay in control.** Nothing changes without your approval; elevation prompts (UAC) are yours to confirm.
- **Reversible.** Every change records how to undo it.
- **Safe by design.** A guard hook blocks changes that would weaken system security.
- **Watches over time.** Spots what came back after an update, outdated dependencies and hardware state.

## Install

1. Open the [latest release](https://github.com/Tachys-Systems/nitrotools-releases/releases/latest) and download `nitrotools-setup-X.Y.Z.exe`.
2. Run it. It installs for the current user into `%USERPROFILE%\NitroTools` (no administrator rights) and adds the `nitrotools` plugin to Claude Code.
3. In Claude Code, say "what is wrong with my PC?".

The installer is not yet Authenticode-signed, so Windows SmartScreen may warn on first launch.

## Integrity

Each release ships `manifest-stable.json` (SHA-256 and size of the installer) and `manifest-stable.json.sig`, an ECDSA P-256 / SHA-256 signature. An installed copy verifies the signature and the hash before it applies an update.

## License

NitroTools is licensed under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/): free for personal and non-commercial use. Commercial use requires a separate license from Tachys-Systems.

This repository only hosts release artifacts; the source code is private.

---

**Česky:** NitroTools je měřením řízené odlehčení Windows 10/11 s Claude Code jako rozhraním. Instalátor stáhneš v [nejnovějším vydání](https://github.com/Tachys-Systems/nitrotools-releases/releases/latest); instaluje se bez práv správce.
