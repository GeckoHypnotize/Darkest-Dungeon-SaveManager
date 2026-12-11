# Darkest Dungeon SaveManager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-db2777?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-2563eb?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-d97706?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-65a30d?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

## Overview

**Darkest Dungeon SaveManager** is a lightweight, cross‑platform utility designed to simplify the management of save files for *Darkest Dungeon* and its various DLCs. Whether you are a casual player who wants to keep a tidy backup of each playthrough, a speedrunner needing to swap between multiple saves quickly, or a modder testing different configurations, this tool provides a clear, scriptable interface that works on Windows, macOS, and Linux.

The project follows a strict “no‑frills” philosophy: it focuses on reliability, transparency, and ease of use. All operations are performed on local file copies, and the program never modifies the original game files unless explicitly instructed. The source code is fully open‑source under the MIT License, allowing anyone to audit, extend, or integrate the manager into their own workflows.

## Key Features

- **Automatic Save Detection** – Scans the default *Darkest Dungeon* save directory and identifies all existing save slots, including those created by DLCs such as *The Crimson Court* and *The Color of Madness*.
- **Version‑Aware Backups** – Stores each backup with a timestamp and a short hash of the save content, making it easy to differentiate between saves from different game versions.
- **Command‑Line Interface (CLI)** – Provides a powerful set of commands (`list`, `backup`, `restore`, `prune`, `diff`) that can be chained in scripts or used interactively.
- **Graphical User Interface (GUI)** – A minimal Qt‑based front‑end for users who prefer point‑and‑click interaction, featuring drag‑and‑drop import and a live preview of character statistics.
- **Cross‑Platform Compatibility** – Built with Python 3.10+ and packaged via PyInstaller, the binaries run natively on Windows (x86_64), macOS (ARM & Intel), and Linux (glibc 2.28+).
- **Configurable Retention Policies** – Define how many daily, weekly, and monthly backups to keep; the manager will automatically prune older files according to the policy.
- **Diff Viewer** – Compare two save files side‑by‑side, highlighting changes in hero health, stress levels, inventory, and quest progress.
- **Encryption Support (Optional)** – Secure your backups with AES‑256 encryption using a user‑provided passphrase; the encrypted files are fully compatible with the restore command.
- **Extensible Plugin System** – Write custom Python plugins that hook into the backup/restore lifecycle (e.g., auto‑exporting a CSV summary after each backup).
- **Comprehensive Logging** – All actions are recorded in a rotating log file (`save_manager.log`) with timestamps, making troubleshooting straightforward.

## Configuration

The manager stores its configuration in a JSON file located at:

- **Windows:** `%APPDATA%\DarkestDungeonSaveManager\config.json`
- **macOS:** `$HOME/Library/Application Support/DarkestDungeonSaveManager/config.json`
- **Linux:** `$XDG_CONFIG_HOME/DarkestDungeonSaveManager/config.json` (or `$HOME/.config/DarkestDungeonSaveManager/config.json`)

A minimal example configuration is shown below. All keys are optional; omitted values fall back to sensible defaults.

```json
{
 "game_save_path": "~/.local/share/Steam/steamapps/common/Darkest Dungeon/save",
 "backup_root": "~/.darkest_dungeon_backups",
 "retain": {
    "daily": 7,
    "weekly": 4,
    "monthly": 12
 },
 "encryption": {
    "enabled": false,
    "passphrase": ""
 },
 "log_level": "INFO",
 "ui_theme": "dark",
 "plugins": [
    "plugins/summary_exporter.py"
 ]
}
```

- **`game_save_path`** – Absolute or tilde‑expanded path to the folder where the game writes its saves.
- **`backup_root`** – Destination directory for all backup archives. The manager creates sub‑folders per save slot.
- **`retain`** – Numbers of backups to keep for each retention bucket. The pruning algorithm respects these limits each time a new backup is created.
- **`encryption.enabled`** – Set to `true` to activate AES‑256 encryption. The passphrase is never stored on disk; you will be prompted at runtime.
- **`log_level`** – Choose from `DEBUG`, `INFO`, `WARNING`, `ERROR`.
- **`ui_theme`** – Either `light` or `dark`.
- **`plugins`** – Relative paths to Python modules that implement the optional plugin API.

You can edit the configuration manually or use the built‑in `config edit` command, which opens the file in your default editor.

## Usage

Below is a step‑by‑step guide for both the CLI and the GUI. The examples assume the binary has been added to your system `PATH` and is invoked as `ddsm`.

### 1. Installation

1. **Download the appropriate archive** for your operating system from the Releases page.
2. Extract the archive to a location of your choice (e.g., `C:\Tools\ddsm` or `$HOME/.local/bin`).
3. Add the `ddsm` executable to your environment `PATH` so you can call it from any terminal.

> **Tip:** On Windows you can add the folder to *System Properties → Environment Variables → Path*.
> On macOS/Linux, add a line like `export PATH="$HOME/.local/bin:$PATH"` to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.).

### 2. Initial Setup

```bash
ddsm config init
```

The command creates the configuration file with default values and attempts to locate the game’s save directory automatically. Review the generated file and adjust any paths if necessary.

### 3. Listing Existing Saves

```bash
ddsm list
```

Output example:

```
[Slot 1] Heroic Quest – 2024‑09‑12 14:32
[Slot 2] Nightmare Run – 2024‑09‑10 09:18
[Slot 3] Legacy – 2024‑08‑30 22:05
```

### 4. Creating a Backup

```bash
ddsm backup --slot 2 --comment "Pre‑raid of the Cathedral"
```

- `--slot` selects the save slot to back up.
- `--comment` (optional) stores a human‑readable note inside the backup metadata.

The manager copies the save files, appends a timestamp (`20240912_1432`) and the comment, then stores the archive under `backup_root/Slot_2/`. If encryption is enabled, you will be prompted for the passphrase.

### 5. Restoring a Backup

```bash
ddsm restore --slot 2 --date 2024-09-12T14:32:00
```

The command validates the selected backup, asks for confirmation, and then overwrites the current save files with the chosen snapshot. A log entry records the operation for future reference.

### 6. Pruning Old Backups

Automatic pruning runs after each backup, but you can also invoke it manually:

```bash
ddsm prune
```

The tool evaluates the retention policy and removes the oldest backups that exceed the defined limits.

### 7. Viewing Differences

```bash
ddsm diff --slot 1 --from 2024-09-01 --to 2024-09-12
```

A side‑by‑side diff is printed to the console, highlighting changes in:

- Hero health and stress
- Inventory items (added/removed)
- Quest progress (completed/failed)

You can also launch a graphical diff viewer with `ddsm diff --gui`.

### 8. Using the GUI

```bash
ddsm gui
```

The graphical interface presents:

- A **Save Slots** pane listing all detected slots.
- A **Backups** pane showing timestamps, comments, and size.
- Buttons for **Backup**, **Restore**, **Delete**, and **Diff**.
- A **Settings** tab where you can adjust configuration without leaving the application.

The GUI respects the same encryption and retention settings as the CLI.

### 9. Extending with Plugins

Create a Python file, for example `plugins/summary_exporter.py`:

```python
from ddsm.plugin import BackupHook

class SummaryExporter(BackupHook):
    def after_backup(self, backup_path, metadata):
        # Export a CSV summary of hero stats
        import csv, json, pathlib
        stats = json.load(open(backup_path / "hero_stats.json"))
        csv_path = backup_path / "summary.csv"
        with open(csv_path, "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow(["Hero", "Health", "Stress", "Level"])
            for h in stats["heroes"]:
                writer.writerow([h["name"], h["health"], h["stress"], h["level"]])
```

Add the relative path to `config.json` under `plugins`. The manager will automatically load and execute the hook after each backup.
