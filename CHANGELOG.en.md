# Changelog

**English** | [Deutsch](CHANGELOG.md)

All important changes to this project. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.6] - 2026-11-06

### Added
- Compatibility with Safe Exam Browser (SEB): while SEB is running, the script pauses completely (no change to the taskbar, no WMI queries) and carries on automatically afterwards. Which programs cause a pause is set in `config.json` under `pauseWhileRunning`.
- `tah pause` and `tah resume`: switch the script and autostart off completely before an exam and on again afterwards.
- `tah status` shows whether it is currently paused.

## [1.0.5] - 2026-11-05

### Fixed
- On Windows 11 with Windows Terminal as the default terminal, a visible console window stayed open at startup. If it was closed, the script ended and the watchdog started it again after 5 minutes at most ("the window keeps coming back"). The task now starts through `conhost.exe --headless` (no window), the installation checks that this works, and the script additionally hides its window itself (`-Background`).

## [1.0.4] - 2026-11-05

### Added
- Command `tah` (`tah status`, `tah update`, `tah log`, `tah config`, `tah start`, `tah restart`, `tah stop`, `tah version`, `tah uninstall`, `tah help`). The installation adds the folder to the user PATH, `tah` is available in a new terminal.
- Fixed paths and a single recommended way to install (the one-liner). README and `INSTALL.de.md` revised, with an overview "What is where?".

## [1.0.3] - 2026-11-05

### Added
- `Update.ps1`: downloads the latest version from GitHub and installs it in one step. Run it with `irm https://raw.githubusercontent.com/A555Ferrari/taskbar-autohide/main/Update.ps1 | iex` or through the new Start menu entry "TaskbarAutoHide aktualisieren". Only runs on command, never automatically.
- `-Status` now shows the installed version and whether the script is really running (before, a dead process went unnoticed).
- File `VERSION`.

## [1.0.2] - 2026-11-05

### Fixed
- After logging off, sleep or a restart the script sometimes stopped running, and neither the login nor the Run key started it again (the taskbar stayed in its old state). The scheduled task now has two triggers: at login and every 5 minutes as a watchdog. If the script is no longer running, it is restarted after 5 minutes at most. The Run key now starts the task instead of the script directly, so there are never two instances.

## [1.0.1] - 2026-11-04

### Fixed
- The script no longer started reliably after logging off or restarting, because the scheduled task didn't start at login. `Install.ps1` now additionally adds an autostart entry in the Run key (a double start is harmless thanks to the mutex), `Uninstall.ps1` removes it again.

## [1.0.0] - 2026-11-03

### Added
- Automatically hides and shows the taskbar depending on external monitors (`mode: monitors`).
- Optional dock detection by device pattern (`mode: dock` and `either`) including `Find-Dock.ps1`.
- `Install.ps1` with a scheduled task (start at login) and the Startup folder as a fallback.
- `Uninstall.ps1`, which sets the taskbar back to "always visible".
- `-Status`, `-Force Hide|Show` and `-Once` for testing.
- Configuration through `config.json`, re-read while running.

### Fixed
- Crash at startup on Windows PowerShell 5.1: `$PSScriptRoot` was empty in the `param()` block.
- `Install.ps1` now unblocks the files itself (`Unblock-File`).
