<a id="top"></a>

# Flamingo Launcher VI
**A native Windows launcher for installing, configuring, building, updating, and running Xbox compatibility runners.**

<div align="center">

<img src="./banner.png" alt="Flamingo Launcher" width="666"/>

<div align="center">


[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white)](#system-requirements)
[![Runtime](https://img.shields.io/badge/Runtime-.NET%208-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/8.0)
[![Version](https://img.shields.io/github/v/release/VertexLand/FlamingoLauncher?color=2ea043&label=Version)](https://github.com/VertexLand/FlamingoLauncher/releases)
[![Status](https://img.shields.io/badge/Status-Experimental-orange)](https://github.com/VertexLand/FlamingoLauncher)

<br/>
<div align="center">

<img src="src/FlamingoLauncher/assets/logo.png" alt="Flamingo Launcher" width="180"/>
<div align="center">

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="240" />
</a>

</div>

---

## 🌐 Language / Язык / Idioma / Langue / Dil / Język / 语言 / Lingua

Click a language below to jump directly to its complete section.

[🇬🇧 English](#en) · [🇷🇺 Русский](#ru) · [🇪🇸 Español](#es) · [🇫🇷 Français](#fr) · [🇹🇷 Türkçe](#tr) · [🇵🇱 Polski](#pl) · [🇧🇷 Português](#pt) · [🇨🇳 简体中文](#zh) · [🇮🇹 Italiano](#it)

---

<a id="en"></a>

## 🇬🇧 English

### Overview

Flamingo Launcher is a native Windows application that consolidates the full lifecycle of Xbox compatibility runners into a single interface. It provisions missing system dependencies, retrieves runner source code, compiles runners locally, applies recommended GPU and console settings, tracks upstream updates, launches the game, and surfaces process output through integrated logs.

The launcher is deliberately **content-agnostic**: it operates exclusively on legally owned, unpacked game files and publicly available runner repositories.

> **Important:** Flamingo Launcher does not include, download, or distribute games, game keys, console SDK files, or any proprietary content.

### Project Status

> **Flamingo Launcher is at v1.0.0 (initial public release, December 2026).** The codebase is under active development, and the compatibility layer continues to evolve. Runtime characteristics — including frame rate, stability, and compatibility coverage — are determined by the selected runner, the host hardware configuration, and the specific title being launched. Treat Flamingo Launcher as an **experimental compatibility tool** rather than a finished product.

- **Initial public release.** v1.0.0 is the first generally available build. Functionality and behavior may change between releases.
- **Runtime characteristics are not representative.** Compatibility-layer performance is highly runner- and hardware-dependent. Reported figures are not benchmarks and should not be interpreted as such.
- **Upstream availability is not guaranteed.** Several runner repositories have been subject to takedown requests. A runner referenced in this document may become unavailable without notice.
- **Support is community-driven.** Issues are tracked on GitHub; response times are not guaranteed.

### Screenshot

<p align="center">
  <img src="FlamingoLauncher-Screenshot.png" alt="Flamingo Launcher interface" width="820"/>
</p>

### Why Flamingo

The GTA VI compatibility scene in December 2026 includes several community launchers: Americas Launcher, ViceLauncher, RecompLauncher, Classy, VODKA Launcher, CNF Launcher, and others. Each has a different emphasis — Americas Launcher and ViceLauncher focus on breadth of runner coverage and per-PC scoring; RecompLauncher emphasizes one-click installation from GitHub with checksum verification; Classy focuses on a GPU-accelerated Liquid Glass interface and deep graphics tuning; VODKA Launcher ships its runtime and launcher as a single package for RTX owners.

Flamingo Launcher is built around a different priority: **transparency before execution**. Where most launchers treat installation and compilation as a single opaque action, Flamingo separates them. Its **Review Before Build** mode downloads source code first, lets you inspect it, and only compiles when you choose to proceed. It also supports **up to three custom Git repositories**, so users can bring their own runner forks without waiting for launcher maintainers to add them. Combined with integrated build logs, GPU and console profiles, storage management, and Portwatch VI live progress, Flamingo is designed for users who want control over what runs on their machine — not just a faster install button.

### Launcher Comparison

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

### Features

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

### Quick Start

**0. Download**

Download the latest `FlamingoLauncher-win-x64.zip` from [Releases](https://github.com/VertexLand/FlamingoLauncher/releases). Extract the archive and run `Flamingo Launcher.exe`. The framework-dependent build requires the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0).

**1. Configure the game**

Open **Settings** and specify:

- **Game Folder** — the directory containing your unpacked game files.
- **Game Executable** — the `.exe` invoked by the selected runner.

**2. Select a runner**

Open **Launch** and select a runner card. The active selection governs all install, build, launch, and configuration actions.

**3. Download and build**

**Review Before Build enabled** *(recommended)*:

1. Select **Update Source**.
2. Inspect the downloaded source as needed.
3. Select **Build**.

**Review Before Build disabled**:

1. Select **Install / Update**.
2. The launcher retrieves or updates the source and compiles automatically.

When possible, the launcher uses `winget` to provision missing Git, Visual Studio C++ Build Tools, Rust, and related dependencies.

**4. Launch**

Select **Launch Game** to start the configured runner. Use **Stop Game** to terminate the game and any associated runner processes.

### Technical Reference (English)

#### Supported Runners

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

#### System Requirements

| Component | Specification |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Package manager | `winget` / App Installer |
| GPU | Direct3D 12 capable; Shader Model 6.6 required for XCL-based runners |
| Storage | Several gigabytes of free disk space |
| Network | Internet access for Git repositories, dependency installation, updates, and builds |
| Runtime | [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (framework-dependent builds) |

Source-based runners may additionally require Git, Visual Studio 2022 Build Tools with the C++ workload, Windows 10 or Windows 11 SDK, Rust stable MSVC toolchain, and Windows Gaming Runtime where required by a specific runner.

#### Current Limitations

- **Initial public release.** v1.0.0 is the first generally available build. Functionality and behavior may change between releases.
- **Runtime characteristics are not representative.** Compatibility-layer performance is highly runner- and hardware-dependent. Reported figures are not benchmarks and should not be interpreted as such.
- **Upstream availability is not guaranteed.** Several runner repositories have been subject to takedown requests. A runner referenced in this document may become unavailable without notice.
- **Support is community-driven.** Issues are tracked on GitHub; response times are not guaranteed.

#### Building from Source

```powershell
winget install Git.Git
winget install Microsoft.DotNet.SDK.8

git clone https://github.com/VertexLand/FlamingoLauncher.git
cd FlamingoLauncher
dotnet run --project src/FlamingoLauncher/FlamingoLauncher.csproj
```

#### Configuration and Storage

Use **Settings** to configure the game folder, game executable, language, update behavior, and runner profiles. Use the launcher's storage management view to inspect and remove runner installations and cache directories. Review downloaded source before building, and keep the game folder and executable paths accurate when switching titles or runner configurations.

#### Custom Runners

Flamingo supports up to three user-provided Git repositories. A custom runner must conform to the supported build format. Unless its profile specifies otherwise, the expected build artifact is `target\release\victory.exe`. Review the repository's source and license before registering or executing it.

#### Adding or Changing Runner Profiles

Runner definitions are maintained in `src/FlamingoLauncher/Data/runners.json`. The launcher provides dedicated workflows for Darner, Leila, FoxHound, and XCL. Use the runner cards to select the active runner; avoid editing runner definitions unless you understand the profile schema and the runner's build model.

#### Troubleshooting

- Open the integrated logs and review Git, build, and runtime output.
- Verify **Game Folder** and **Game Executable** in **Settings**.
- Confirm that Git, .NET 8, C++ Build Tools, Rust, and the Windows SDK are installed when building source-based runners.
- Check network access to GitHub and mirrored hosts.
- Use **Stop Game** to terminate the game and associated runner processes before rebuilding.
- If an upstream repository is unavailable, select another runner or register a custom repository.

#### Live Port Status

Flamingo displays live community port progress sourced from Portwatch VI. Status information is community-maintained and may change independently of Flamingo Launcher releases.

#### Updates

Flamingo queries GitHub Releases for launcher updates and can optionally install updates automatically. Runner source updates are handled separately through **Update Source** or **Install / Update**, depending on the **Review Before Build** setting.

### Support

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

Community support is provided through GitHub Issues. Response times are not guaranteed.

### Legal Notice

Flamingo Launcher is content-agnostic. It does not include, download, or distribute games, game keys, console SDK files, or any proprietary content. Use only legally owned, unpacked game files and publicly available runner repositories. Runner projects are independently maintained third-party software; review each project's license and source code before installation or execution.

### License

Flamingo Launcher is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).

### Contributing

Contributions are welcome through GitHub Issues and pull requests. Keep runner definitions in `src/FlamingoLauncher/Data/runners.json`, test build and launch workflows, respect third-party licenses, and avoid adding proprietary or game-specific content.

[⬆ Back to top](#top)

---

<a id="ru"></a>

## 🇷🇺 Русский

### Обзор

Flamingo Launcher — это нативное приложение для Windows, которое объединяет полный цикл работы с Xbox-совместимыми раннерами в одном интерфейсе. Оно устанавливает недостающие зависимости, загружает исходный код раннеров, компилирует их локально, применяет рекомендованные настройки GPU и консоли, отслеживает обновления, запускает игру и отображает вывод процессов во встроенных логах.

Лаунчер намеренно **не зависит от контента**: он работает только с легально приобретёнными распакованными файлами игр и публично доступными репозиториями раннеров.

> **Важно:** Flamingo Launcher не включает, не загружает и не распространяет игры, ключи, файлы консольных SDK или любой проприетарный контент.

### Возможности

- **Проверка перед сборкой** — просмотр исходного кода до компиляции.
- **Пользовательские раннеры** — до трёх Git-репозиториев.
- **Встроенные логи** — вывод Git, сборки и раннера в приложении.
- **Профили GPU и консоли** — AMD / Nvidia / Off; Series X / Series S.
- **Автолокализация** — определение языка Windows автоматически.
- **Интеграция Portwatch VI** — живой прогресс сообщества.

### Быстрый старт

1. Скачайте `FlamingoLauncher-win-x64.zip` из [Releases](https://github.com/VertexLand/FlamingoLauncher/releases).
2. Откройте **Settings** → укажите **Game Folder** и **Game Executable**.
3. Откройте **Launch** → выберите карточку раннера.
4. **Update Source** → проверка → **Build** → **Launch Game**.

### Поддержка

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ Наверх](#top)

---

<a id="es"></a>

## 🇪🇸 Español

### Descripción general

Flamingo Launcher es una aplicación nativa de Windows que unifica todo el ciclo de vida de los runners de compatibilidad de Xbox en una sola interfaz. Instala dependencias faltantes, descarga el código fuente de los runners, los compila localmente, aplica ajustes recomendados de GPU y consola, rastrea actualizaciones, inicia el juego y muestra la salida en registros integrados.

> **Importante:** Flamingo Launcher no incluye, descarga ni distribuye juegos, claves, archivos del SDK de consola ni contenido propietario.

### Características

- **Revisión previa a la compilación** — inspecciona el código fuente antes de compilar.
- **Runners personalizados** — hasta tres repositorios Git propios.
- **Registros integrados** — salida de Git, compilación y ejecución en la app.
- **Perfiles de GPU y consola** — AMD / Nvidia / Off; Series X / Series S.
- **Localización automática** — detecta el idioma de Windows.
- **Integración con Portwatch VI** — progreso comunitario en vivo.

### Inicio rápido

1. Descarga `FlamingoLauncher-win-x64.zip` desde [Releases](https://github.com/VertexLand/FlamingoLauncher/releases).
2. Abre **Settings** → define **Game Folder** y **Game Executable**.
3. Abre **Launch** → selecciona una tarjeta de runner.
4. **Update Source** → revisa → **Build** → **Launch Game**.

### Soporte

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ Volver arriba](#top)

---

<a id="fr"></a>

## 🇫🇷 Français

### Aperçu

Flamingo Launcher est une application native Windows qui unifie tout le cycle de vie des runners de compatibilité Xbox dans une seule interface. Il installe les dépendances manquantes, récupère le code source des runners, les compile localement, applique les paramètres GPU et console recommandés, suit les mises à jour, lance le jeu et affiche la sortie dans des journaux intégrés.

> **Important :** Flamingo Launcher n'inclut, ne télécharge et ne distribue aucun jeu, clé, fichier SDK console ou contenu propriétaire.

### Fonctionnalités

- **Vérification avant compilation** — inspectez le code source avant de compiler.
- **Runners personnalisés** — jusqu'à trois dépôts Git personnels.
- **Journaux intégrés** — sortie Git, compilation et exécution dans l'app.
- **Profils GPU et console** — AMD / Nvidia / Off ; Series X / Series S.
- **Localisation automatique** — détecte la langue de Windows.
- **Intégration Portwatch VI** — progression communautaire en direct.

### Démarrage rapide

1. Téléchargez `FlamingoLauncher-win-x64.zip` depuis [Releases](https://github.com/VertexLand/FlamingoLauncher/releases).
2. Ouvrez **Settings** → définissez **Game Folder** et **Game Executable**.
3. Ouvrez **Launch** → sélectionnez une carte de runner.
4. **Update Source** → vérifiez → **Build** → **Launch Game**.

### Support

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ Retour en haut](#top)

---

<a id="tr"></a>

## 🇹🇷 Türkçe

### Genel bakış

Flamingo Launcher, Xbox uyumluluk çalıştırıcılarının tüm yaşam döngüsünü tek bir arayüzde birleştiren yerel bir Windows uygulamasıdır. Eksik bağımlılıkları yükler, çalıştırıcı kaynak kodunu indirir, yerel olarak derler, önerilen GPU ve konsol ayarlarını uygular, güncellemeleri izler, oyunu başlatır ve süreç çıktısını entegre günlüklerde gösterir.

> **Önemli:** Flamingo Launcher oyun, anahtar, konsol SDK dosyası veya tescilli içerik içermez, indirmez veya dağıtmaz.

### Özellikler

- **Derleme öncesi inceleme** — derlemeden önce kaynak kodu inceleyin.
- **Özel çalıştırıcılar** — en fazla üç kullanıcı Git deposu.
- **Entegre günlükler** — Git, derleme ve çalıştırıcı çıktısı uygulamada.
- **GPU ve konsol profilleri** — AMD / Nvidia / Off; Series X / Series S.
- **Otomatik yerelleştirme** — Windows dilini otomatik algılar.
- **Portwatch VI entegrasyonu** — canlı topluluk ilerlemesi.

### Hızlı başlangıç

1. [Releases](https://github.com/VertexLand/FlamingoLauncher/releases) sayfasından `FlamingoLauncher-win-x64.zip` indirin.
2. **Settings** → **Game Folder** ve **Game Executable** ayarlayın.
3. **Launch** → bir çalıştırıcı kartı seçin.
4. **Update Source** → inceleyin → **Build** → **Launch Game**.

### Destek

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ Başa dön](#top)

---

<a id="pl"></a>

## 🇵🇱 Polski

### Przegląd

Flamingo Launcher to natywna aplikacja Windows, która łączy cały cykl życia runnerów zgodności Xbox w jednym interfejsie. Instaluje brakujące zależności, pobiera kod źródłowy runnerów, kompiluje je lokalnie, stosuje zalecane ustawienia GPU i konsoli, śledzi aktualizacje, uruchamia grę i wyświetla dane wyjściowe w zintegrowanych logach.

> **Ważne:** Flamingo Launcher nie zawiera, nie pobiera i nie rozpowszechnia gier, kluczy, plików SDK konsoli ani treści zastrzeżonych.

### Funkcje

- **Weryfikacja przed kompilacją** — sprawdź kod źródłowy przed kompilacją.
- **Niestandardowe runnery** — do trzech repozytoriów Git.
- **Zintegrowane logi** — dane wyjściowe Git, kompilacji i runnera w aplikacji.
- **Profile GPU i konsoli** — AMD / Nvidia / Off; Series X / Series S.
- **Automatyczna lokalizacja** — wykrywa język Windows.
- **Integracja Portwatch VI** — postęp społeczności na żywo.

### Szybki start

1. Pobierz `FlamingoLauncher-win-x64.zip` z [Releases](https://github.com/VertexLand/FlamingoLauncher/releases).
2. Otwórz **Settings** → ustaw **Game Folder** i **Game Executable**.
3. Otwórz **Launch** → wybierz kartę runnera.
4. **Update Source** → sprawdź → **Build** → **Launch Game**.

### Wsparcie

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ Powrót na górę](#top)

---

<a id="pt"></a>

## 🇧🇷 Português

### Visão geral

Flamingo Launcher é um aplicativo nativo para Windows que consolida todo o ciclo de vida dos runners de compatibilidade Xbox em uma única interface. Ele instala dependências ausentes, obtém o código-fonte dos runners, compila localmente, aplica configurações recomendadas de GPU e console, rastreia atualizações, inicia o jogo e exibe a saída em logs integrados.

> **Importante:** Flamingo Launcher não inclui, baixa ou distribui jogos, chaves, arquivos de SDK de console ou conteúdo proprietário.

### Recursos

- **Revisão antes da compilação** — inspecione o código-fonte antes de compilar.
- **Runners personalizados** — até três repositórios Git fornecidos pelo usuário.
- **Logs integrados** — saída de Git, compilação e execução no aplicativo.
- **Perfis de GPU e console** — AMD / Nvidia / Off; Series X / Series S.
- **Localização automática** — detecta o idioma do Windows.
- **Integração com Portwatch VI** — progresso da comunidade em tempo real.

### Início rápido

1. Baixe `FlamingoLauncher-win-x64.zip` em [Releases](https://github.com/VertexLand/FlamingoLauncher/releases).
2. Abra **Settings** → defina **Game Folder** e **Game Executable**.
3. Abra **Launch** → selecione um cartão de runner.
4. **Update Source** → revise → **Build** → **Launch Game**.

### Suporte

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ Voltar ao topo](#top)

---

<a id="zh"></a>

## 🇨🇳 简体中文

### 概述

Flamingo Launcher 是一款原生 Windows 应用，将 Xbox 兼容运行器的完整生命周期整合到单一界面中。它负责安装缺失的依赖项、获取运行器源代码、在本地编译、应用推荐的 GPU 和主机设置、跟踪上游更新、启动游戏，并在集成日志中显示进程输出。

> **重要提示：** Flamingo Launcher 不包含、不下载、不分发任何游戏、密钥、主机 SDK 文件或专有内容。

### 功能

- **构建前审查** — 编译前查看运行器源代码。
- **自定义运行器** — 最多可添加三个用户提供的 Git 仓库。
- **集成日志** — 在应用内查看 Git、构建和运行器输出。
- **GPU 与主机配置** — AMD / Nvidia / Off；Series X / Series S。
- **自动本地化** — 自动检测 Windows 显示语言。
- **Portwatch VI 集成** — 实时社区移植进度。

### 快速开始

1. 从 [Releases](https://github.com/VertexLand/FlamingoLauncher/releases) 下载 `FlamingoLauncher-win-x64.zip`。
2. 打开 **Settings** → 设置 **Game Folder** 和 **Game Executable**。
3. 打开 **Launch** → 选择一个运行器卡片。
4. **Update Source** → 审查 → **Build** → **Launch Game**。

### 支持

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>

[⬆ 返回顶部](#top)

---

<a id="it"></a>

## 🇮🇹 Italiano

### Panoramica

Flamingo Launcher è un'applicazione nativa per Windows che riunisce l'intero ciclo di vita dei runner di compatibilità Xbox in un'unica interfaccia. Installa le dipendenze mancanti, scarica il codice sorgente dei runner, li compila localmente, applica le impostazioni GPU e console consigliate, monitora gli aggiornamenti, avvia il gioco e mostra l'output nei log integrati.

> **Importante:** Flamingo Launcher non include, scarica o distribuisce giochi, chiavi, file SDK per console o contenuti proprietari.

### Caratteristiche

- **Revisione prima della build** — ispeziona il codice sorgente prima di compilare.
- **Runner personalizzati** — fino a tre repository Git forniti dall'utente.
- **Log integrati** — output di Git, build e runner nell'app.
- **Profili GPU e console** — AMD / Nvidia / Off; Series X / Series S.
- **Localizzazione automatica** — rileva la lingua di Windows.
- **Integrazione Portwatch VI** — progresso della community in tempo reale.

### Avvio rapido

1. Scarica `FlamingoLauncher-win-x64.zip` da [Releases](https://github.com/VertexLand/FlamingoLauncher/releases).
2. Apri **Settings** → imposta **Game Folder** e **Game Executable**.
3. Apri **Launch** → seleziona una scheda runner.
4. **Update Source** → controlla → **Build** → **Launch Game**.

### Supporto

<a href="https://buymeacoffee.com/flamingovi">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200" />
</a>


## Disclaimer

> Flamingo Launcher is an independent open-source project and has no affiliation, association, authorization, endorsement, or connection whatsoever with Grand Theft Auto (GTA), Rockstar Games, Take-Two Interactive, Microsoft, Xbox, or any game publisher or platform holder. It is also not affiliated with the developers of XCL, Palmwave, Bathyal, Darner, CGBJ, ReVIctory, Leila, VIctory-SandBar, Portwatch VI, or any other runner or port project referenced by the launcher. Those projects are developed separately under their own licenses. Flamingo Launcher does not include, download, or distribute games, game keys, console SDK files, or any proprietary content. Use of pirated or leaked content is not supported.
>
> 
[⬆ Torna su](#top)
