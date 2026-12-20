# Flamingo Launcher

<div align="center">

<img src="src/FlamingoLauncher/assets/logo.png" alt="Flamingo Launcher" width="180"/>

**A native Windows launcher for installing, configuring, building, updating, and running Xbox compatibility runners.**

[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white)](#system-requirements)
[![Runtime](https://img.shields.io/badge/Runtime-.NET%208-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/8.0)
[![Version](https://img.shields.io/github/v/release/VertexLand/FlamingoLauncher?color=2ea043&label=Version)](https://github.com/VertexLand/FlamingoLauncher/releases)
[![Status](https://img.shields.io/badge/Status-Experimental-orange)](https://github.com/VertexLand/FlamingoLauncher)

<br/>

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="240" />
</a>

</div>

---

## Table of Contents

- [Overview](#overview)
- [Project Status](#project-status)
- [Screenshot](#screenshot)
- [Why Flamingo](#why-flamingo)
- [Launcher Comparison](#launcher-comparison)
- [Features](#features)
- [Supported Runners](#supported-runners)
- [Quick Start](#quick-start)
- [System Requirements](#system-requirements)
- [Current Limitations](#current-limitations)
- [Building from Source](#building-from-source)
- [Configuration and Storage](#configuration-and-storage)
- [Custom Runners](#custom-runners)
- [Runner Profiles](#adding-or-changing-runner-profiles)
- [Troubleshooting](#troubleshooting)
- [Live Port Status](#live-port-status)
- [Updates](#updates)
- [Support](#support)
- [Legal Notice](#legal-notice)
- [License](#license)
- [Contributing](#contributing)

---

## Overview

Flamingo Launcher is a native Windows application that consolidates the full lifecycle of Xbox compatibility runners into a single interface. It provisions missing system dependencies, retrieves runner source code, compiles runners locally, applies recommended GPU and console settings, tracks upstream updates, launches the game, and surfaces process output through integrated logs.

The launcher is deliberately **content-agnostic**: it operates exclusively on legally owned, unpacked game files and publicly available runner repositories.

> **Important:** Flamingo Launcher does not include, download, or distribute games, game keys, console SDK files, or any proprietary content.

---

## Project Status

> **Flamingo Launcher is at v1.0.0 (initial release, December 2026).** The codebase is under active development, and the compatibility layer continues to evolve. Runtime characteristics — including frame rate, stability, and compatibility coverage — are determined by the selected runner, the host hardware configuration, and the specific title being launched. Treat Flamingo Launcher as an **experimental compatibility tool** rather than a finished product.

Specifically:

- **Initial public release.** v1.0.0 is the first generally available build. Functionality and behavior may change between releases.
- **Runtime characteristics are not representative.** Compatibility-layer performance is highly runner- and hardware-dependent. Reported figures are not benchmarks and should not be interpreted as such.
- **Upstream availability is not guaranteed.** Several runner repositories have been subject to takedown requests. A runner referenced in this document may become unavailable without notice.
- **Support is community-driven.** Issues are tracked on GitHub; response times are not guaranteed.

---

## Screenshot

<p align="center">
  <img src="FlamingoLauncher-Screenshot.png" alt="Flamingo Launcher interface" width="820"/>
</p>

---

## Why Flamingo

The GTA VI compatibility scene in December 2026 includes several community launchers: Americas Launcher, ViceLauncher, RecompLauncher, Classy, VODKA Launcher, CNF Launcher, and others. Each has a different emphasis — Americas Launcher and ViceLauncher focus on breadth of runner coverage and per-PC scoring; RecompLauncher emphasizes one-click installation from GitHub with checksum verification; Classy focuses on a GPU-accelerated Liquid Glass interface and deep graphics tuning; VODKA Launcher ships its runtime and launcher as a single package for RTX owners.

Flamingo Launcher is built around a different priority: **transparency before execution**. Where most launchers treat installation and compilation as a single opaque action, Flamingo separates them. Its **Review Before Build** mode downloads source code first, lets you inspect it, and only compiles when you choose to proceed. It also supports **up to three custom Git repositories**, so users can bring their own runner forks without waiting for launcher maintainers to add them. Combined with integrated build logs, GPU and console profiles, storage management, and Portwatch VI live progress, Flamingo is designed for users who want control over what runs on their machine — not just a faster install button.

---

## Launcher Comparison

The table below summarizes where Flamingo sits relative to the most commonly referenced community launchers. It is not a ranking of quality; each launcher optimizes for a different workflow.

| Launcher | Primary Focus | Runner / Port Coverage | Pre-Build Source Review | Custom Runner Support | Multi-Language |
|---|---|---|---|---|---|
| **Flamingo Launcher** | Transparent runner lifecycle | XCL, Palmwave, Bathyal, Darner, CGBJ, ReVIctory, Leila, VIctory-SandBar, Custom 1–3 | **Yes** | **Yes (up to 3)** | 9 languages |
| Americas Launcher | Breadth of runners in one window | Multiple runners via build tools | No | Limited | English-primary |
| ViceLauncher | Per-PC scoring, save manager, session reports, Linux support | 30+ tracked port builds | No | Runner picker (recipe format) | English-primary |
| RecompLauncher | One-click install with checksum verification | Four GTA VI builds | No | No | English-primary |
| Classy | Graphics tuning, trainers, Liquid Glass UI | Focused runtime | No | No | English-primary |
| VODKA Launcher | Single-runtime package for RTX | VODKA runtime only | No | No | 13 languages |
| CNF Launcher | Save management, plain-English settings | CNF and VODKA | No | No | English-primary |

Flamingo's distinguishing column is **pre-build source review and custom runner support**. If you value inspectability and extensibility over pre-packaged convenience, Flamingo is the launcher built for that workflow.

---

## Features

| Capability | Description |
|---|---|
| **Runner management** | Download, update, build, and launch supported runners from a single interface. |
| **Review-before-build** | Retrieve source code and inspect it prior to compilation. |
| **Integrated logs** | Git, build, and runtime output are captured and viewable in-application. |
| **Quick Play** | Persist a runner configuration and access **Check**, **Build**, and **Play** actions from the Home view. |
| **GPU configuration** | Select AMD, Nvidia, or Off profiles for runners that support recommended settings. |
| **Console selection** | Configure Xbox Series X or Xbox Series S targets for compatible runners. |
| **Custom runners** | Register up to three user-provided Git repositories that conform to the supported build format. |
| **Storage management** | Inspect and remove runner installations and cache directories. |
| **Save and mod shortcuts** | Open supported save and mod directories directly from the launcher. |
| **Self-updates** | Query GitHub Releases and optionally install updates automatically. |
| **Port status** | Display live community progress sourced from Portwatch VI. |
| **Localization** | English, Russian, Spanish, French, Turkish, Polish, Portuguese, Simplified Chinese, and Italian. |
| **Dedicated workflows** | First-class handling for Darner, Leila, FoxHound, and XCL, each with its own installation model. |

---

## Supported Runners

Runner definitions are maintained in [`src/FlamingoLauncher/Data/runners.json`](src/FlamingoLauncher/Data/runners.json).

| Runner | Source | Build Artifact | Status |
|---|---|---|---|
| XCL | `github.com/xcl-dev/xcl` | `target\release\xcl.exe` | Public |
| Palmwave | `github.com/schizoidcock/palmwave` | `target\release\xcl.exe` | Public |
| Bathyal | `github.com/T-Crypt/bathyal` | `target\release\bathyal.exe` | Public |
| Darner | `git.gtahub.st/TrustNo1/Darner` | Prebuilt release | Mirrored host |
| CGBJ — Victory Based | `github.com/DoubleGhosty/cool_fox` | `target\release\victory.exe` | Public |
| ReVIctory | `github.com/ReTerryDavis/ReVIctory` | `target\release\victory.exe` | Public |
| Leila | `github.com/tshadofr/Leila` | Prebuilt release | Mirrored host |
| VIctory — SandBar | `github.com/SandBar-developer/VIctory-SandBar` | `target\release\victory.exe` | Public |
| Custom Runner 1–3 | User-provided | `target\release\victory.exe` | User-controlled |

> Runner projects are independently maintained third-party software. Review each project's license and source code before installation or execution.

---

## Quick Start

### 0. Download

Download the latest `FlamingoLauncher-win-x64.zip` from [Releases](https://github.com/VertexLand/FlamingoLauncher/releases). Extract the archive and run `Flamingo Launcher.exe`. The framework-dependent build requires the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0).

### 1. Configure the game

Open **Settings** and specify:

- **Game Folder** — the directory containing your unpacked game files.
- **Game Executable** — the `.exe` invoked by the selected runner.

### 2. Select a runner

Open **Launch** and select a runner card. The active selection governs all install, build, launch, and configuration actions.

### 3. Download and build

**Review Before Build enabled** *(recommended)*:

1. Select **Update Source**.
2. Inspect the downloaded source as needed.
3. Select **Build**.

**Review Before Build disabled**:

1. Select **Install / Update**.
2. The launcher retrieves or updates the source and compiles automatically.

When possible, the launcher uses `winget` to provision missing Git, Visual Studio C++ Build Tools, Rust, and related dependencies.

### 4. Launch

Select **Launch Game** to start the configured runner. Use **Stop Game** to terminate the game and any associated runner processes.

---

## System Requirements

### Minimum

| Component | Specification |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Package manager | `winget` / App Installer |
| GPU | Direct3D 12 capable; Shader Model 6.6 required for XCL-based runners |
| Storage | Several gigabytes of free disk space |
| Network | Internet access for Git repositories, dependency installation, updates, and builds |
| Runtime | [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (framework-dependent builds) |

### Build Toolchain

Source-based runners may additionally require:

- Git
- Visual Studio 2022 Build Tools with the C++ workload
- Windows 10 or Windows 11 SDK
- Rust stable MSVC toolchain
- Windows Gaming Runtime (where required by a specific runner)

---

## Current Limitations

- **Initial public release.** v1.0.0 is the first generally available build. Functionality and behavior may change between releases.
- **Runtime characteristics are not representative.** Compatibility-layer performance is highly runner- and hardware-dependent. Reported figures are not benchmarks and should not be interpreted as such.
- **Upstream availability is not guaranteed.** Several runner repositories have been subject to takedown requests. A runner referenced in this document may become unavailable without notice.
- **Support is community-driven.** Issues are tracked on GitHub; response times are not guaranteed.

---
