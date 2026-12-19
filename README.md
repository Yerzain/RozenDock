# Rozen Dock 0.3 · Windows 11 x64 preview

This is an unsigned preview. The Windows build and installer were cross-compiled on Linux. Native Windows behavior and performance have not been validated. Test the portable build before installing.

![Rozen Dock, app launcher and media player](preview.svg)

Illustrated interface views. Download [portable build](RozenDock.exe?raw=true) or [installer](RozenDock-Setup.exe?raw=true). Verify against [SHA256SUMS.txt](SHA256SUMS.txt). This repository contains the Windows binaries only.

## Updating from an earlier preview

Quit the old dock from its right-click menu first. Extract the new package. Run RozenDock.exe for a portable test or run RozenDock-Setup.exe for sign-in startup. Use the same install location for an upgrade. Both versions share your layout. The previous dock layout is preserved. The four-dot launcher replaces the earlier three-tab layout.

## Where your applications are

* Pinned combines Windows taskbar shortcut files with packaged app IDs found in a read-only scan of Explorer’s Taskband Favorites. These sources may omit some pins and do not reproduce their order. No native pins are modified. Windows taskbar reveals the original bar for 15 seconds.
* All apps combines AppsFolder and Start menu shortcuts with a fallback for an installation under %APPDATA%\Spotify. Right-click an entry and choose Add to Pinned if it was missed. This adds it inside the launcher only. Right-click a manual addition to remove it. Windows-managed pins stay under Windows control.
* All apps sorts by the most recent foreground use or launcher selection observed since 0.3 started. Unseen apps follow alphabetically. Rankings update when you open the launcher or switch to All apps. The recentApps setting holds up to 96 local identifiers including names, IDs and executable paths. Quit and remove that entry in settings.ini to clear it. No window titles or usage records are transmitted.
* A white dot indicates a detected open app window. The foreground app gets a pulsing halo. Shortcut targets, app IDs and names are matched to visible or minimized windows. Background services have no dot. Profiles sharing an executable may share indicators. Select a shortcut in the launcher to open that exact target.
* Right-click the dock and choose Customize Rozen Dock. Click each of the three controls at the top to cycle through its options. Icons offers Original, Glass or App tint with rounded-square framing. Windows supplies the installed logos. Missing icons may display a fallback. Flow offers Liquid, Aurora, Mesh and Reactive. Adaptive varies redraw frequency by activity. Smooth favors continuous movement. Efficiency pauses the continuous timer-driven repaint at idle, though widget updates can still change color.
* The icon cache covers the visible launcher page. Icon extraction runs in a background thread, and the catalog is released after 45 seconds away from the launcher. Native memory and frame timing need Windows measurements.
* To close the player, use its × button, click its title again or hold Esc briefly. The player clips nested artwork during collapse, clears its meter when closed and can reverse direction mid-transition. Gradients slow down while idle and pause when retracted or fullscreen.

## Start and restore

* Run RozenDock.exe from a trusted folder. It hides the primary Windows taskbar while active. It leaves Explorer running. It may leave reserved desktop space or overlap a maximized window. Secondary taskbars remain under Windows control.
* Right-click the dock and select Customize Rozen Dock. Turn off Replace to keep the original taskbar visible. Quit dock closes this session and shows the Windows bar. If Startup is enabled, the dock returns at the next sign-in.
* Ctrl+Alt+Shift+R, when available, closes the dock and disables startup. A second copy waits for the main process to exit and requests taskbar restoration.
* If the dock is inaccessible, use Win+R and run the quoted path to RozenDock.exe followed by a space and /restore. For an installed copy, use Restore Windows taskbar in Start. If Explorer still fails to show the taskbar, use Ctrl+Shift+Esc to restart Windows Explorer.
* Quit the portable copy before running RozenDock-Setup.exe. Setup installs for the current user, adds Start shortcuts and enables sign-in startup. Uninstall from Installed apps. Both versions use %LOCALAPPDATA%\RozenDock\settings.ini. Delete that file with the dock closed to reset settings. Uninstall leaves it for future use.

## Controls

* Click the four-dot launcher to browse applications. Right-click it for open windows, customization or Start. Right-click a tile to remove it or open customization. The launcher stays available. Drag tiles horizontally or vertically to reorder. Drop a trusted .exe, .lnk or folder onto the dock to pin it. Shortcuts and some packaged apps may open a new window instead of activating an existing one. Browser focuses the detected default browser or opens Google.
* The dock grows up to 32 tiles including the launcher and scales down to fit. Choose a display and edge. Vertical mode compresses widget text. Auto-hide leaves a narrow strip at the selected edge. Fullscreen detection is heuristic.
* Classic, Liquid glass and Frosted use translucent drawn surfaces. They simulate the glass appearance without live backdrop blur. The six gradient presets affect widgets. Save theme and Load theme exchange material, palette, icon treatment, gradient motion, performance profile, opacity and size as .rozen files. Layout, startup and pins stay local.
* Click the clock for a month view. Select a day or return to today. Calendar does not sync events. Click the track title to expand. Use the transport buttons, position bar and master volume. Artwork, progress and seeking depend on the active Windows media session. The animated level history shows system output peaks, without recording audio. Click the same widget again to collapse it.
* System tray reveals the native taskbar for 15 seconds. Volume opens the Windows mixer. Scroll over it to adjust volume. Bluetooth, Wi-Fi and storage open Windows settings. Folders opens your profile. Pin specific folders by dragging them from Explorer.
* Network displays aggregate physical interface rates. Storage shows C drive usage. GPU uses NVIDIA NVML when available or the busiest reported Windows GPU engine. G temperature requires NVIDIA NVML. C temperature needs the separate Core Temp shared memory feed in absolute Celsius mode. Blank readings or dashes indicate unavailable data. CPU, GPU, RAM and temperature open Task Manager.
* Optional weather uses Open-Meteo (https://open-meteo.com/). Click Weather to enter approximate decimal latitude,longitude. Coordinates are stored locally and sent to Open-Meteo over HTTPS for current Fahrenheit temperatures at roughly 15-minute intervals while enabled. Clear the coordinates to stop. Weather data by Open-Meteo under CC BY 4.0. Check provider terms before commercial deployment.


