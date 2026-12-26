# RocketDock Modern

A [Windhawk](https://windhawk.net/) mod that brings [RocketDock](https://punklabs.com/) up to date on Windows 11.

![RocketDock Modern preview](rocketdock-modern-preview.png)

## Features

- **Stays on Show Desktop:** Win+D and the taskbar's "Show desktop" corner no longer hide your dock. While the desktop is focused, the dock is shown above other windows.
- **Windows 11 settings windows:** Segoe UI Variable font, rounded buttons, modern check boxes, radio buttons, sliders and tabs, and an icon sidebar, all using your accent color.
- **Light and dark mode:** follow Windows or pick one yourself.
- **Settings backup:** optionally save your settings and icon list to a file you can take to another PC.

## Requirements

- Windows 11
- [Windhawk](https://windhawk.net/)
- RocketDock

## Installation

1. Open Windhawk and choose **Create a New Mod**.
2. Replace the template code with the contents of [`rocketdock-modern.wh.cpp`](rocketdock-modern.wh.cpp).
3. Click **Compile Mod**, then make sure the mod is enabled.
4. Restart RocketDock.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Stay on Show Desktop | On | Keeps the dock visible after Win+D or "Show desktop" |
| Theme | Follow Windows | Follow Windows, Light or Dark |
| Back up dock settings to a file | Off | Saves your settings to `rocketdock-settings.ini`. Also needed for restoring |
| Backup folder | `Documents\RocketDock` | Where the backup is saved |
| Restore | Off | Loads the backup when RocketDock starts. No new backups are saved while on |

## Backup and restore

Backup is off by default. The backup files, and any settings the mod restores, remain after the mod is disabled or removed.

For backups to stay up to date, turn off RocketDock's **portable INI** option.

The backup holds your settings and icon list, **not** your icon or skin files, so copy those separately. The previous backup is kept as `rocketdock-settings.ini.bak`.

To restore on a new PC:

1. Quit RocketDock and copy `rocketdock-settings.ini` into the backup folder.
2. Turn on **Back up dock settings to a file** and **Restore** in the mod settings, then save.
3. Start RocketDock.
4. Turn **Restore** off.

While backup is on, it's also restored automatically if RocketDock has no settings in the registry.

## Known limitations

- Clicking the desktop also brings the dock above other windows, until you focus another window.
- File open and save dialogs stay light, even in dark mode.

## Reporting a visual glitch

If part of a settings window still looks old, enable mod logging in Windhawk, open that window and include the log lines starting with `class=` in your issue.

## Author

Frankh93
