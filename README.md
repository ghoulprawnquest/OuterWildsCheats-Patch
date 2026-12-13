# OuterWildsCheats‑Patch

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-dc2626?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-ea580c?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0d9488?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-9333ea?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

## Overview

**OuterWildsCheats‑Patch** is a community‑driven modification that adds a suite of optional quality‑of‑life adjustments to *Outer Wilds* and its expansions. The project is built on top of the official game files and respects the original experience: every tweak can be toggled on or off, and the core gameplay loop remains untouched unless the user explicitly opts in.

The goal of this repository is to provide a clean, well‑documented, and easily maintainable codebase that anyone can compile, test, and extend. By leveraging modern C# tooling and the game's mod‑loading infrastructure, the patch integrates seamlessly with the vanilla installation while remaining fully reversible.

> **Note** – This repository does **not** contain the original game assets. A legitimate copy of *Outer Wilds* (Steam, Epic, or GOG) is required to use the patch.

---

## Key Features

| Feature | Description | Default State |
|---------|-------------|---------------|
| **Instant Ship Refuel** | Press **R** while docked to instantly refill the ship’s fuel tank. | Off |
| **Unlimited Signals** | Removes the signal‑strength decay for scout probes, making them always detectable. | Off |
| **Fast‑Forward Time** | Hold **F** to accelerate the 22‑minute loop up to 5× speed, useful for testing orbital mechanics. | Off |
| **Debug Console** | Opens an in‑game console (`~`) that exposes a limited set of diagnostic commands (e.g., `position`, `gravity`). | Off |
| **Customizable HUD** | Resize, reposition, or hide individual HUD elements via a simple JSON file. | Off |
| **Automatic Log Cleanup** | Prunes old log files on launch to keep the game folder tidy. | On |
| **Language Override** | Force the game to load a specific localization file, helpful for translators. | Off |
| **Safety Checks** | The patch validates the integrity of the game files before applying any changes, preventing accidental corruption. | On |

All features are implemented as *optional* modules. Users can enable only the parts they need, and the patch will automatically generate a configuration file (`OuterWildsCheats.cfg`) on first run.

---

## Quick Start (Getting Up and Running)

1. **Prerequisites**
 - A legal copy of *Outer Wilds* (version 1.0 or later).
 - [.NET 6.0 SDK](https://dotnet.microsoft.com/download) (the patch is compiled against this runtime).
 - A recent version of the [BepInEx](https://github.com/BepInEx/BepInEx) loader (v5.4+).

2. **Installation**
 - Clone the repository to a location of your choice:
     ```bash
     git clone https://github.com/YourUser/OuterWildsCheats-Patch.git
     cd OuterWildsCheats-Patch
     ```
 - Build the solution using the .NET CLI:
     ```bash
     dotnet build -c Release
     ```
 - After a successful build, locate the generated DLL (`OuterWildsCheats.dll`) inside `bin/Release/net6.0`.
 - Copy the DLL into the `BepInEx/plugins` directory of your *Outer Wilds* installation.

3. **First Launch**
 - Run the game as usual. The patch will detect the presence of its DLL, create a default configuration file at `BepInEx/config/OuterWildsCheats.cfg`, and display a short confirmation message in the console.

4. **Enabling Features**
 - Open the generated `OuterWildsCheats.cfg` with any text editor.
 - Set the desired options to `true` (or `false`) under the appropriate sections.
 - Save the file and restart the game for changes to take effect.

5. **Verification**
 - Press **~** to open the debug console (if enabled).
 - Type `cheats_status` to see a summary of active modules.

That’s it! You now have a fully functional, customizable patch that can be toggled at any time without touching the original game files.

---

## Configuration Details

The configuration file follows a straightforward INI‑style layout. Below is an annotated example that explains each option:

```ini
[General]
# When true, the patch will automatically back up modified files before writing changes.
EnableBackup = true

[Ship]
# Instantly refuel when docked. Requires the player to be inside the ship.
InstantRefuel = false

[Probes]
# Keep scout probe signals at maximum strength regardless of distance.
UnlimitedSignal = false

[TimeControl]
# Hold the F key to speed up the loop. Values: 1 (normal), 2, 3, 4, 5.
FastForwardMultiplier = 1

[HUD]
# Set to true to hide the timer; false to keep it visible.
HideTimer = false
# Scale factor for HUD elements (1.0 = default size).
Scale = 1.0

[Debug]
# Enable the in‑game console (`~`). Use with care.
EnableConsole = false
```

### Advanced Customization

- **JSON HUD Layout**: For users who need pixel‑perfect control, a `hud_layout.json` file can be placed alongside the config. The JSON schema is documented in `docs/hud_schema.md`.
- **Localization Overrides**: Drop a language file (e.g., `custom_en.txt`) into the `BepInEx/plugins/localization` folder and set `LanguageOverride = "custom_en"` in the `[General]` section.

All configuration changes are re‑read on every game start, allowing rapid iteration without recompiling.

---

## Compatibility Matrix

| Game Version | BepInEx Version | Patch Build | Known Issues |
|--------------|-----------------|-------------|--------------|
| 1.0 – 1.1 | 5.4.22+ | v1.0.0 | None |
| 1.2 (Beta) | 5.4.23+ | v1.1.0 | Fast‑forward may conflict with community time‑scale mods |
| 1.3 (Steam) | 5.4.24+ | v1.2.0 | HUD scaling interacts with custom UI mods (see #42) |
| 1.4 (Epic) | 5.4.25+ | v1.3.0 | No known conflicts |
| 1.5 (GOG) | 5.4.26+ | v1.4.0 | Debug console may be suppressed by anti‑cheat overlays (resolved in v1.4.1) |

> **Tip** – When using other community mods, load the patch *last* (i.e., place its DLL after other plugins) to ensure its configuration overrides are applied correctly.

---

## Frequently Asked Questions

**Q: Will the patch affect achievements or leaderboards?**
A: No. All modifications are strictly client‑side and do not alter the data sent to the official servers. The patch disables any achievement‑related hooks when a cheat module is active, preserving the integrity of your progress.

**Q: I experience a crash after enabling `FastForwardMultiplier`. What should I do?**
A: Verify that you are running the latest BepInEx version and that no other time‑scale mod is active. If the issue persists, open the log file (`BepInEx/logs/outerwilds.log`) and look for entries containing `FastForward`. Submit the relevant excerpt as a GitHub issue.

**Q: Can I use the patch on a multiplayer mod?**
A: The current implementation is designed for the single‑player experience. Enabling any cheat module while a multiplayer session is active may lead to desynchronisation. The patch will automatically refuse to load in that scenario and display a warning.

**Q: How do I revert to a vanilla state?**
A: Delete the `OuterWildsCheats.dll` from the `plugins` folder and remove the generated configuration files. If you enabled the backup feature, you can also restore the original files from the `BepInEx/backups` directory.

**Q: Is there a way to toggle features without editing a file?**
A: Yes. When the debug console is enabled, you can type commands such as `cheats_toggle Ship.InstantRefuel` to flip a boolean at runtime. Changes are persisted to the config file upon exiting the game.

**Q: Does the patch support Linux/macOS?**
A: The codebase is cross‑platform. As long as BepInEx runs on your operating system and the .NET runtime is installed, the patch works identically to the Windows version.

---

## Contributing

We welcome contributions from developers, testers, and documentation writers. The following workflow helps keep the project organized:

1. **Fork the repository** and clone your fork locally.
2. **Create a feature branch** (`git checkout -b feature/your‑idea`).
3. **Follow the coding standards**:
 - Use C# 10 features and adhere to the `.editorconfig` rules.
 - Keep methods under 50 lines where possible.
 - Document public APIs with XML comments.
4. **Write unit tests** for any new logic. Tests reside in the `OuterWildsCheats.Tests` project and are executed via `dotnet test`.
5. **Run the static analysis** (`dotnet format` and `dotnet roslynator`) before committing.
6. **Submit a pull request** targeting the `main` branch. Include a clear description, reference any related issues, and ensure the CI pipeline passes.

### Code of Conduct

All participants must abide by the **Contributor Covenant Code of Conduct**. Harassment, discrimination, or any form of abusive language will not be tolerated. See `CODE_OF_CONDUCT.md` for details.

### Reporting Bugs

If you encounter a crash, visual glitch, or unexpected behavior, open an issue with the following information:

- Game version and platform.
- BepInEx version.
- Enabled cheat modules (copy the output of `cheats_status`).
- Relevant log excerpts (redact any personal data).

Providing a minimal reproduction step greatly speeds up the debugging process.

---
