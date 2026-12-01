<div align="center">

# Phantom Blade Zero Save Manager: Automated Backup Utility for Windows 10 & 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://C0sCube.github.io/phantom-blade-zero-save-manager/)

[![setup](https://img.shields.io/badge/SETUP-93K-84cc16?style=flat-square&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/LIC-PYTHON--2.0-a3e635?style=flat-square&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-GREEN-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B-65a30d?style=flat-square&labelColor=0d1117)]()

</div>

---

Phantom Blade Zero Save Manager is a Windows desktop utility that automatically snapshots save data before each launch, preserving progress through boss attempts, unexpected crashes, and title updates. The application maintains a configurable rolling archive of timestamped backups, monitors the game process for abnormal exits, and surfaces a one-click restore interface with overwrite confirmation. Pre-update snapshots are stored in a dedicated set separate from routine backups, allowing recovery if a patch disrupts existing save files. Save paths are auto-detected for both Steam and standalone installations, and the tool operates strictly on copied save data without touching game executables, memory, or process integrity.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Timestamped Auto-Backup Engine** — Captures a complete snapshot of the active save directory before each launch, writing to a versioned folder structure so every checkpoint remains individually addressable.
- **Pre-Boss Snapshot Trigger** — Detects the game's combat state transition into boss encounters and records a dedicated pre-fight snapshot, giving players a clean restore point for high-stakes attempts.
- **Configurable Retention Policy** — Maintains a rolling window of backups with a user-defined count, pruning the oldest entries once the limit is reached to keep storage bounded.
- **One-Click Restore Interface** — Presents all retained snapshots in a sortable timeline; selecting an entry stages the files and commits the restore only after an explicit confirmation dialog.
- **Crash-Aware Session Logging** — Monitors the game process lifecycle and marks any session that terminates unexpectedly, surfacing a restore recommendation on the next launch.
- **Update-Sequenced Backups** — Writes an additional snapshot before any detected patch, isolating update-adjacent saves from routine backups for targeted recovery.
- **Path Auto-Detection** — Resolves the save directory for both Steam and standalone installations automatically, with manual override for custom layouts.
- **Offline-First Architecture** — Performs all operations against the local filesystem with no network dependency, no telemetry, and no external service calls.
- **Lightweight Background Footprint** — Runs as a minimal resident process with negligible memory and storage overhead, idle when the game is not active.
- **Administrator-Context Execution** — Requests elevated permissions only where required for file access, keeping the surface area of privileged operations narrow.

## How It Works

Phantom Blade Zero Save Manager operates as a lightweight background service that intercepts the game's launch cycle. When you start Phantom Blade Zero through Steam or a standalone executable, the utility detects the process initialization, resolves the active save directory, and copies the current save state into a timestamped archive before the game window appears. Each archive is stored in a dedicated backup repository with a monotonically increasing session index, preserving the exact file structure and metadata required for a clean restore.

The backup engine runs on a configurable retention policy. By default, the ten most recent session archives are preserved; older entries are pruned automatically once the threshold is exceeded, keeping disk usage predictable. Update-triggered backups are written to a separate, isolated queue so that a patch-related restore point is never displaced by routine session backups.

Restoration is handled through a versioned snapshot browser. Selecting any archived entry issues a confirmation gate, then atomically replaces the live save files with the chosen snapshot, preserving the pre-restore state as an additional rollback point. This makes recovery from a failed boss attempt or a corrupted patch state a deterministic, single-step operation.

Process monitoring extends beyond launch. If Phantom Blade Zero terminates without a clean shutdown signal, the session is flagged and the most recent archive is marked as a recommended restore candidate on the next startup. The utility performs no memory reads, no process injection, and no modification of game binaries — it operates exclusively on save file copies, ensuring full compatibility with the shipping client.

## Compatibility

The utility targets Windows 10 and Windows 11 (64-bit) and requires the.NET 8.0 runtime, which ships bundled with the release archive. Both the Steam and standalone distributions of Phantom Blade Zero are supported; the manager reads the standard save directory under the local application data path and auto-detects it on first run.

Save file format compatibility is maintained against the current retail patch. Because the manager performs read-only copies of save data and never injects into the game process, it remains compatible with future patches that do not alter the save schema. In the event a patch changes the save format, the manager preserves versioned snapshots so that previously captured states remain restorable.

The interface is a native desktop application with no external dependencies beyond the bundled runtime. It operates entirely offline, requires administrator privileges only to read protected save locations, and coexists with overlays and companion utilities without conflict.

## FAQ

**Does the utility modify game files or memory?**
No. Phantom Blade Zero Save Manager operates exclusively on save data at the filesystem level — it copies, timestamps, and restores save archives. It does not inject into the game process, alter executables, or interact with memory, so game integrity remains untouched.

**Is there any risk of account penalties?**
Phantom Blade Zero is a single-player title with no online services or anti-tamper systems. The utility performs only file-level backup operations, so there is no penalty vector to consider.

**Where does the utility source save files from?**
For Steam installations, the default path is auto-detected under the local app data directory for Phantom Blade Zero. Standalone installations prompt for a manual folder selection on first run, and the chosen path is persisted in the configuration profile.

**How does retention work?**
The default retention policy keeps the 10 most recent timestamped backups. The count is configurable per profile, and update-triggered backups are stored in a separate set so routine rotation never displaces pre-patch snapshots.

**What happens if the game crashes mid-session?**
The process monitor flags any unexpected termination and marks the session in the backup list. On the next launch, the utility surfaces the most recent pre-session backup and offers a one-click restore, gated by a confirmation prompt to prevent accidental overwrites.

**Can backups be restored selectively?**
Yes. The restore view lists every backup with its timestamp and origin (scheduled, pre-update, or crash-flagged). Any entry can be restored individually, and the current save is copied aside first so a restore is itself reversible.

**Does it support multiple save profiles or slots?**
The utility tracks the save directory as a whole, so all slots within it are captured in each backup. Per-slot extraction is available from the backup inspector for targeted recovery.

**How is configuration stored?**
Settings — save path, retention count, monitoring behavior, and update handling — are written to a local configuration file alongside the application data. No system-wide changes are made beyond the optional startup registration.

**How is the utility removed cleanly?**
The uninstall routine removes the application, its configuration, and any startup registration. Backup archives are intentionally left in place so retained snapshots remain available for manual recovery.

## Disclaimer

This utility is provided as-is for personal save management on Phantom Blade Zero. It performs read-only file operations against the game's save directory and never injects code, modifies memory, or alters game executables. The software operates exclusively on save files and does not interact with the game process beyond monitoring for a clean exit. Functionality depends on the save path remaining consistent across game patches; significant changes to the game's storage layout may require a corresponding update to the utility. Backups are stored locally in a user-defined directory, and the retention policy is fully configurable — no data is transmitted externally. Users are responsible for maintaining sufficient disk space and for verifying that current backups exist before attempting a restore. The developers assume no liability for save data loss resulting from misconfiguration, storage failure, or game updates that alter save formats. This tool is not affiliated with or endorsed by the game's publisher or developer.

## License

Phantom Blade Zero Save Manager is distributed under the MIT License, a permissive licensing model that grants unrestricted access to the software's source code for inspection, modification, and redistribution. Under the terms of this license, you may integrate the utility into your own workflows, adapt the backup engine to other titles with compatible save architectures, or extend the restore pipeline with additional features — provided that the original copyright notice and permission notice are preserved in all copies or substantial portions of the software.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Because the utility operates exclusively on save file copies and never touches game executables, memory, or protected processes, the licensing terms apply solely to the manager's own codebase.

Redistribution of compiled binaries is permitted under the same terms as source distribution, and modified versions may be released under any license of your choosing, though attribution to the original project is appreciated. The full license text is included in the repository's LICENSE file and should be reviewed before any derivative distribution.