# SID V1.8

**Release status:** Draft prepared — not published.  
**Release tag:** `v1.8`  
**Target branch:** `main`

## Overview

SID (Sovereign Intelligence Daemon) is an independently developed AI assistant for Windows, designed around local inference and a modular desktop workflow.

This release is intended for the official public distribution channel. Review the final build and confirm all release details before publishing.

## Highlights

- Windows desktop assistant.
- Local inference with supported GGUF models.
- Dashboard and command-line interface.
- Memory and tool integrations.
- Permission-aware execution modes: Auto, Plan, and Confirm.
- CPU inference support; compatible CUDA hardware may provide acceleration.

> Confirm that every listed feature is present and tested in the exact installer before publishing these notes.

## System requirements

See [System requirements](../docs/requirements.md). Requirements and compatibility must be confirmed against the final V1.8 build.

## Installation

1. Download the official installer attached below.
2. Verify the checksum if provided.
3. Run the installer and follow the setup instructions.
4. Consult [Installation](../docs/installation.md) and [Configuration](../docs/configuration.md).

## Release asset

Attach the final Windows installer to this GitHub Release before publishing.

- **Asset:** `SID_Setup.exe` — attach the final approved file here.
- **SHA-256:** `[ADD SHA-256 AFTER FINAL BUILD]`

Do not publish this release until the correct installer has been attached and the checksum has been calculated from that exact file.

## Known limitations

- Model compatibility and performance depend on the selected GGUF model and the host hardware.
- CUDA acceleration requires compatible hardware and software.
- Consult the documentation and report reproducible issues through the repository's issue tracker.

## Licensing

SID is proprietary software. Installation and use are subject to the applicable SID license and third-party component terms.

## Feedback and collaboration

- [Report a bug or request support](../../issues)
- [Read the collaboration application process](../blob/main/CONTRIBUTING.md)
- [Explore the project](../../)

---

**SID — Sovereign Intelligence Daemon**  
**Arwesome**
