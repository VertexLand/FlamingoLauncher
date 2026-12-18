# Flamingo Launcher

<div align="center">

<img src="src/FlamingoLauncher/assets/logo.png" alt="Flamingo Launcher logo" width="180"/>

**A Windows launcher for installing, configuring, building, updating, and running Xbox compatibility runners.**

[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6)](#system-requirements)
[![Runtime](https://img.shields.io/badge/.NET-8-512BD4)](https://dotnet.microsoft.com/download/dotnet/8.0)

</div>

---

## Overview

Flamingo Launcher provides a single interface for managing compatibility runners and legally owned, unpacked game files. It can install missing Windows dependencies, download runner source code, compile runners locally, apply recommended settings, track updates, launch the game, and stream process output into integrated logs.

Flamingo Launcher does not include, download, or distribute games, game keys, console SDK files, or proprietary content.

## Features

- **Runner management** — Download, update, build, and launch supported runners.
- **Review-before-build workflow** — Download source code and review it before compiling.
- **Integrated process logs** — View Git, build, and runner output in the application.
- **Quick Play** — Save a runner setup and use Check, Build, and Play actions from Home.
- **GPU settings** — Choose AMD, Nvidia, or Off for runners that support recommended settings.
- **Console selection** — Configure Xbox Series X or Xbox Series S for compatible runners.
- **Custom runners** — Add up to three custom Git repositories that follow the supported build format.
- **Storage management** — Inspect and remove runner installations and cache folders.
- **Save and mod shortcuts** — Open supported save and mod directories.
- **Self-updates** — Check for launcher releases and optionally install updates automatically.
- **Multiple languages** — English, Russian, Spanish, French, Turkish, Polish, Portuguese, Simplified Chinese, and Italian.
- **Darner, Leila, FoxHound, and XCL support** — Includes dedicated workflows where a runner is distributed or managed differently.
- **Port status tracking** — Display live community progress supplied by Portwatch VI.

## Supported runners

Runner definitions are stored in [`src/FlamingoLauncher/Data/runners.json`](src/FlamingoLauncher/Data/runners.json).

| Runner | Source | Built executable |
|---|---|---|
| XCL | `github.com/xcl-dev/xcl` | `target\release\xcl.exe` |
| Palmwave | `github.com/schizoidcock/palmwave` | `target\release\xcl.exe` |
| Bathyal | `github.com/T-Crypt/bathyal` | `target\release\bathyal.exe` |
| Darner | `git.gtahub.st/TrustNo1/Darner` | Dedicated prebuilt-release workflow |
| CGBJ - Victory Based | `github.com/DoubleGhosty/cool_fox` | `target\release\victory.exe` |
| ReVIctory | `github.com/ReTerryDavis/ReVIctory` | `target\release\victory.exe` |
| Leila | `github.com/tshadofr/Leila` | Dedicated prebuilt-release workflow |
| VIctory - SandBar | `github.com/SandBar-developer/VIctory-SandBar` | `target\release\victory.exe` |
| Custom Runner 1–3 | User-provided repository | `target\release\victory.exe` by default |

Runner projects are third-party software. Review their licenses and source code before installation or use.

## Getting started

### 1. Configure the game

Open **Settings** and select:

- **Game Folder** — the folder containing the unpacked game files.
- **Game Executable** — the `.exe` file used by the selected runner.

### 2. Select a runner

Open **Launch** and select a runner card. The selected runner is used by the install, build, launch, and settings controls.

### 3. Download and build

With **Review Before Build** enabled:

1. Click **Update Source**.
2. Review the downloaded source if needed.
3. Click **Build**.

With **Review Before Build** disabled:

1. Click **Install / Update**.
2. Flamingo Launcher will download or update the source and build it automatically.

The launcher uses `winget` to install missing Git, Visual Studio C++ Build Tools, Rust, and related requirements when possible.

### 4. Launch

Click **Launch Game**. Use **Stop Game** to terminate the game and associated runner processes.

## System requirements

### Minimum

| Requirement | Specification |
|---|---|
| Operating system | Windows 10 or 11, 64-bit |
| Package manager | `winget` / App Installer |
| GPU | Direct3D 12 capable, with Shader Model 6.6 support for XCL-based runners |
| Storage | Several GB of free disk space |
| Network | Internet access for Git repositories, dependencies, updates, and builds |
| Runtime | [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) for framework-dependent builds |

### Build tools

Source-based runners may require:

- Git
- Visual Studio 2022 Build Tools with the C++ workload
- Windows 10 or 11 SDK
- Rust stable MSVC toolchain
- Windows Gaming Runtime where required by a runner

## Building from source

### Prerequisites

Install the .NET 8 SDK and Git:

```powershell
winget install Git.Git
winget install Microsoft.DotNet.SDK.8
```

### Run the application

```powershell
git clone https://github.com/VertexLand/FlamingoLauncher.git
cd FlamingoLauncher
dotnet run --project src/FlamingoLauncher/FlamingoLauncher.csproj
```

### Create a Windows build

```powershell
dotnet publish src/FlamingoLauncher/FlamingoLauncher.csproj `
  -c Release `
  -r win-x64 `
  --self-contained false `
  -o publish/FlamingoLauncher-Launcher-win-x64
```

The published executable is named `Flamingo Launcher.exe`.

## Configuration and storage

Flamingo Launcher stores user configuration and runner data beneath:

```text
%LocalAppData%\FlamingoLauncher\
```

Typical subdirectories include:

```text
sources\<runner-id>\       Downloaded runner source
logs\                      Game and application log files
```

Custom runners and cache directories can be changed from **Settings**.

## Custom runners

To add a custom runner:

1. Open **Settings → Custom Runners**.
2. Enter the repository URL without a trailing `.git`.
3. Select the corresponding custom runner card on the Launch page.
4. Rename the card with the pencil control if desired.
5. Update the source and build the runner.

The repository should use the same build layout as a VIctory fork:

```powershell
cargo build --release --workspace
```

The expected executable should be `target\release\victory.exe` unless the custom profile is edited.

## Adding or changing runner profiles

Edit [`src/FlamingoLauncher/Data/runners.json`](src/FlamingoLauncher/Data/runners.json) to add or update runner entries.

```json
{
  "id": "example",
  "name": "Example Runner",
  "gitUrl": "https://github.com/owner/repository.git",
  "dependencies": [
    {
      "name": "Git",
      "wingetId": "Git.Git",
      "check": "command:git"
    }
  ],
  "buildCommands": [
    "cargo build --release --workspace"
  ],
  "exe": "target\\release\\victory.exe",
  "launchArgs": "run \"{gameExe}\" --execute",
  "notes": "Runner description",
  "recommended": {}
}
```

## Troubleshooting

### Git is unavailable

Install Git or verify that `git.exe` is available in `PATH`, then restart Flamingo Launcher.

### A repository is unavailable

GitHub 403, DMCA, deleted-repository, private-repository, and authentication failures indicate that the source is not currently accessible. Review the URL and try a known public alternative runner.

### A build fails

Confirm that:

- Visual Studio C++ Build Tools are installed.
- The Windows SDK is available.
- Rust is installed through `rustup`.
- The selected runner repository matches its configured build commands.
- Review the integrated build log for compiler or linker errors.

### Shader or pipeline issues

Try clearing the pipeline cache from **Settings → Storage & Cache**, then relaunch the game.

## Live port status

Flamingo Launcher includes a Port Status view powered by [Portwatch VI](https://portwatch-vi.xyz/) and the [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) project.

Tracked information may include:

- Overall progress and milestone state
- Story, rendering, performance, and stability trends
- Recent community updates
- Newly discovered compatibility efforts

## Updates

The launcher checks GitHub Releases for updates. It can also install a release automatically when **Auto Update** is enabled.

The configured release API is based on the original FlamingoLauncher repository. Preserve or update the repository references in `LauncherUpdateService.cs` if Flamingo Launcher is published from a different repository.

## Legal notice

Flamingo Launcher is an independent open-source project. It is not affiliated with, endorsed by, or authorized by Rockstar Games, Take-Two Interactive, Microsoft, Xbox, or the developers of third-party runners.

Use Flamingo Launcher only with games and files that you legally own. Unsupported use of pirated or leaked content is prohibited.

Third-party runners remain subject to their own licenses and terms. Review every runner and custom repository before building or executing it.

## License

Flamingo Launcher is licensed under the [GNU General Public License v3.0](LICENSE).

## Contributing

Contributions are welcome. Before submitting a change:

1. Create a focused branch.
2. Preserve the existing WPF patterns and namespace structure.
3. Add or update tests when practical.
4. Build the project in Release mode.
5. Open a pull request with verification steps.
