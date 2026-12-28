# Installation guide

**English** | [Deutsch](INSTALL.de.md)

Takes about 2 minutes, you don't need admin rights.

The tool hides the taskbar automatically as soon as an external monitor or the docking station is connected. On the laptop display alone it always stays visible.

## Install (and update)

1. **Open PowerShell:** Start → type "PowerShell" → Enter.
2. **Paste this command** (right-click pastes) and press Enter:

   ```powershell
   irm https://raw.githubusercontent.com/A555Ferrari/taskbar-autohide/main/Update.ps1 | iex
   ```

3. **Check:** The status appears at the end. The messages are in German. It should say `Version: ...` and `Script laeuft: Ja` (script is running: yes), and with an external monitor also `Auto-Hide aktuell: True`.

Done. You don't have to download, unpack or choose anything. Everything ends up in one fixed place: `%LOCALAPPDATA%\TaskbarAutoHide` (that is `C:\Users\<name>\AppData\Local\TaskbarAutoHide`). No restart needed, from now on it starts by itself every time you log in.

## Test it

Unplug the external monitor or the docking station and plug it in again. The taskbar switches within 5 seconds:

- with an external monitor: hidden (slides out when you move the mouse to the bottom edge)
- laptop only: always visible

## Commands

In a **new** terminal (close a window that is already open and open it again):

| Command | What it does |
|---|---|
| `tah status` | Version, is the script running?, monitors, state |
| `tah update` | Install the latest version |
| `tah log` | Last lines of the log |
| `tah config` | Open the settings |
| `tah start` / `tah restart` | Start / restart the script |
| `tah stop` | Stop the script (starts again after 5 minutes at most, permanently: `tah uninstall`) |
| `tah pause` / `tah resume` | Switch it off completely before an exam / switch it on again afterwards |
| `tah uninstall` | Remove everything |
| `tah help` | Overview |

## Update

One of three ways, they all do the same:

- Start menu → click **TaskbarAutoHide aktualisieren**
- `tah update`
- run the command from "Install" again

Your settings (`config.json`) are kept.

## If the command is blocked (alternative with ZIP)

Some companies block `irm ... | iex`. Then do this:

1. [Download the ZIP](https://github.com/A555Ferrari/taskbar-autohide/archive/refs/heads/main.zip) (no GitHub account needed).
2. In the Downloads folder, right-click the ZIP file → **Extract All** → **Extract**.
3. Go to the folder that directly contains `Install.ps1` (Windows often creates a folder inside the folder).
4. Right-click an empty spot in the folder → **Open in Terminal** (on Windows 10: hold Shift + right-click → "Open PowerShell window here").
5. Enter:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install.ps1
   ```

It is still installed in the fixed place. You can delete the extracted folder afterwards.

## If something doesn't work

Run `tah status` and `tah log` and include the output. Common cases (taskbar doesn't switch, `tah` not found, taskbar slides out when Teams flashes) are in the [troubleshooting section](README.md#troubleshooting).

## Uninstall

```powershell
tah uninstall
```

After a confirmation everything is removed, and the taskbar is always visible again.
