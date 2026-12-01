I haven't been able to test this yet due to no PC available where I am but please let me know via feedback. 

<img width="1373" height="2048" alt="image" src="https://github.com/user-attachments/assets/304cb882-9f2d-4872-85f6-e12b81b11a1d" />

# Morphs WinTweaker (v1.00)
### High-Performance Windows 10 & 11 System Customizer & Safety Suite
**Author / Studio:** Morphs Creations  
**License:** 100% Free & Open Performance Standard (Donation-Supported)  
**Target Environment:** Windows 10 & Windows 11 (x64) | PowerShell 5.1 | High-DPI Aware  

---

## 1. Executive Summary & Core Philosophy

**Morphs WinTweaker** is an independent, native Windows tuning and customization suite engineered for zero-bloat system optimization. Unlike typical "one-way" tweak scripts, Morphs WinTweaker is built with an **enterprise-grade, bi-directional state engine**: every single optimization can be safely applied or reverted back to standard Windows defaults on demand.

The suite places absolute priority on **system stability and data preservation**, featuring an automatic **Dual-Path Snapshot Backup Engine** and a dedicated **Windows Update Safety Sentry** designed to prevent accidental security lockouts or broken OS update servicing.

---

## 2. Master Safety & Recovery Architecture

### 🛡️ Dual-Path Pre-Flight Snapshot Engine
Before any tweak alters a registry key, system policy, or file association, the engine automatically extracts and serializes the exact original state into timestamped `.reg` and `.json` snapshots simultaneously across two redundant locations:
1. **Portable Root (`.\Backups\Registry\`):** Stored directly alongside the portable executable (ideal for USB drives, IT technician repair kits, and offline servicing media).
2. **Local AppData Fallback (`%LOCALAPPDATA%\MorphsCreations\MorphsWinTweaker\Backups\`):** Ensures recovery files persist even if executed from read-only staging media.

### 🔄 Interactive Rollback Manager
* Accessible directly from the main header toolbar.
* Displays a chronological history of every snapshot taken, the associated tweak ID, target registry keys, and operation descriptions.
* Provides **1-Click Snapshot Replay** via native `reg.exe import` to instantly undo past changes.

### ⚠️ Windows Update Safety Sentry
* **Visual Hazard Tagging:** High-impact update tweaks (such as pausing updates to the year 3000 or locking OS target builds) are isolated with explicit Amber/Red warning badges.
* **Two-Stage Safety Gate Modal:** Attempting to enable an update-altering tweak triggers an explicit hazard prompt detailing potential security patch impacts, armed with a **mandatory 5-second countdown timer** and an **acknowledgment checkbox** to eliminate blind misclicks.
* **1-Click Emergency Update Restore:** A dedicated button on the main toolbar that removes blocking policies (`DisableWindowsUpdateAccess`, `NoAutoUpdate`, `UseWUServer`), clears corrupt update cache folders (`SoftwareDistribution` and `catroot2`), and restores update services (`wuauserv`, `bits`, `cryptsvc`) to automatic defaults.

---

## 3. Integrated Diagnostic & Maintenance Drawer

Docked to the right of the interface, the **Diagnostic Tools Drawer** provides real-time inspection of selected tweaks alongside deep native repair utilities:

* **SetupAPI Ghost Device Purge:** Interrogates Windows `setupapi.dll` at the native driver level to locate disconnected, phantom hardware devices (`InstallState != 0`) lingering in Device Manager that cause driver conflicts, slow boots, and stale COM ports. Offers both non-destructive scanning and bulk removal.
* **VC++ All-In-One Redistributables Bridge:** Uses PowerShell Gallery / `VcRedist` to audit all installed Microsoft Visual C++ runtimes and silently fetch/install any missing supported libraries.
* **Storage Volume Benchmark:** Benchmarks disk read and write speeds directly from memory using native sequential 256 MB buffer tests with `fsutil`.
* **Print Spooler Deep Cleaner:** Clears corrupted print queues and device references under `HKCU:\...\CurrentVersion\Devices` and safely cycles the Print Spooler service.

---

## 4. Comprehensive Tweaks Catalog (By Category)

### 🧰 Category 1: Context Menus & Shell
1. **Open Command Prompt Here as Administrator:** Full 4-location coverage (Folder backgrounds, Folders, Drives, and Libraries) using an invisible PowerShell bridge and `imageres.dll` icon.
2. **Open PowerShell Here as Administrator:** Includes the `EnableLinkedConnections = 1` fix so elevated PowerShell consoles can access mapped network drives.
3. **Shielded "Take Ownership" Engine:** Adds Take Ownership to files and folders with an active `AppliesTo` filter that strictly protects critical roots (`C:\Windows`, `C:\Program Files`, `C:\Users`, and root `C:\`) from accidental permission destruction.
4. **Restore Classic Windows Photo Viewer:** Re-registers `photoviewer.dll` file associations for `.bmp`, `.gif`, `.ico`, `.jpg`, `.jpeg`, and `.png` under both `HKCU\Classes` and `FileExts`.
5. **Restore Classic Windows 10 Context Menu (Win11):** Bypasses the Windows 11 "Show More Options" wrapper to restore instant full right-click menus.
6. **Kill Not Responding Tasks:** Adds an instant desktop right-click menu to terminate hung or frozen processes via `taskkill.exe`.
7. **Restart Windows Explorer:** Adds a safe 1-click command on the desktop background to restart `explorer.exe`.
8. **Copy Path:** Adds a clean right-click command to copy the absolute file/folder path to the clipboard.
9. **Toggle Hidden Files & Extensions:** Adds desktop background shortcuts to quickly toggle file visibility.
10. **Cascading Power Menu:** Desktop menu for Lock, Sign Out, Restart, Recovery Safe Mode, and Shut Down.
11. **Cascading System Shortcuts:** Desktop launcher for GodMode, Device Manager, Network Connections, and Services.
12. **Remove "- Shortcut" Suffix:** Prevents Windows from appending the word "Shortcut" to newly created links.
13. **Declutter Context Menus:** Strips redundant legacy sharing extensions (*"Include in Library"*, *"Give Access To"*, and *"Share"*).

### ⚡ Category 2: System, Hardware & Speed
14. **Disable Fast Startup:** Disables `HiberbootEnabled` to prevent kernel state corruption without deleting the hibernation file.
15. **Dual-Boot Hardware UTC Clock:** Sets `RealTimeIsUniversal = 1` so dual-booting with Linux or macOS will not desynchronize the hardware clock.
16. **Network Printing RPC Fix (Error 0x0000011b):** Fixes Windows network printer sharing failures caused by RPC authentication hardening.
17. **Network Adapter (NIC) Throughput Tuning:** Disables Energy-Efficient Ethernet (EEE) and Green Ethernet; enables Adaptive Interrupt Moderation and static NUMA RSS scaling.
18. **USB Root Hub Power-Saving Disabler:** WMI-based automation across `MSPower_DeviceEnable` turning off power suspension on USB hubs and controllers to stop peripheral dropouts.
19. **TCP/IP Latency & Congestion Optimization:** Configures CUBIC congestion provider, sets optimal TCP wait delays (`TcpTimedWaitDelay = 30`), and sets MTU to 1500.
20. **SMB Multi-Channel & LAN Transfer Optimization:** Uncaps SMB client and server throughput, removes bandwidth throttling, and enables large MTU.
21. **Storage Optimization & Automated TRIM:** Triggers TRIM on all SSD partitions, enables NTFS self-healing, and expands file system memory caching.
22. **Unlock Ultimate Performance Power Plan:** Duplicates the hidden enterprise Ultimate Performance scheme and activates it.
23. **Enable Win32 Long File Paths:** Bypasses legacy MAX_PATH 260-character restrictions.
24. **Strict Fast Auto-End Tasks:** Drops hanging application timeouts to 2000ms for faster shutdowns.
25. **Disable Windows Startup Delay:** Sets `StartupDelayInMSec = 0` to launch startup applications immediately.
26. **Disable Aero Shake:** Disables accidental background window minimization when shaking a window.
27. **Disable Mouse Acceleration:** Enforces 1:1 raw hardware pointer input.
28. **Enable Hardware-Accelerated GPU Scheduling (HAGS):** Sets `HwSchMode = 2` to reduce frame render latency on supported GPUs.

### 🛡️ Category 3: Privacy & AI Debloat
29. **Disable Windows 11 AI & Copilot:** Disables Windows Copilot, Recall snapshots, Click-To-Do, and background AI analytics.
30. **Disable 30 Telemetry & CEIP Scheduled Tasks:** Disables Microsoft Compatibility Appraiser, ProgramDataUpdater, AitAgent, and CEIP tasks.
31. **Disable Diagnostic Telemetry Policy:** Sets `AllowTelemetry = 0` in DataCollection policy.
32. **Disable Bing Web Search in Start Menu:** Removes web suggestions and Bing integration from local search.
33. **Disable Lock Screen Spotlight Ads:** Stops sponsored suggestions and background image downloads.
34. **Disable Activity Feed & Advertising ID:** Disables cross-app advertising tracking and timeline history.
35. **Disable Delivery Optimization P2P:** Prevents Windows Update from using your internet upload bandwidth to seed updates to other PCs.
36. **Hide Start Menu "Recommended" Section (Win11):** Cleans up the Windows 11 Start menu layout.
37. **Align Windows 11 Taskbar to Left:** Restores classic taskbar icon alignment.
38. **Hide Taskbar Widgets & Chat:** Removes the MSN weather widget and Teams chat button.
39. **Disable Microsoft Edge Startup Boost:** Prevents Edge from silently spawning background processes at system boot.

### 🔧 Category 4: Maintenance & Storage
40. **Clean User & System Temp Folders:** Cleans `%TEMP%`, `Windows\Temp`, and Prefetch caches.
41. **Flush DNS & Reset Winsock:** Resets the TCP/IP stack, flushes DNS, and rebuilds the Winsock catalog.
42. **Reset Icon & Thumbnail Caches:** Purges corrupted `IconCache.db` and thumbnail databases, restarting Explorer cleanly.
43. **WinSxS Component Store Cleanup:** Executes `DISM /online /cleanup-image /startcomponentcleanup`.
44. **System File Checker (SFC):** Runs `sfc /scannow` in the background with live console output.
45. **DISM Online Image Repair:** Runs `DISM /Online /Cleanup-Image /RestoreHealth`.

### 🚨 Category 5: Windows Update Sentry
46. **Prevent Automatic Reboot While User is Logged On:** Allows updates to download and install while preventing unexpected forced restarts.
47. **Pause Windows Updates to Year 3000 (Guarded):** Sets update pause expiration to Year 3000 *(Requires explicit Sentry confirmation)*.
48. **Pin Feature Update Target Version (Guarded):** Pins Windows to the current build, blocking automatic upgrades to new Windows versions *(Requires explicit Sentry confirmation)*.
49. **Full Windows Update Reset & Unblock:** Emergency purge of update policies and caches.

### ⚡ Category 6: Advanced Tweaks
50. **Disable Windows Defender Anti-Spyware Policy (Guarded):** Sets `DisableAntiSpyware = 1` *(High-risk change requiring Sentry confirmation)*.
51. **Disable Hibernation:** Runs `powercfg -h off` to delete `hiberfil.sys` and reclaim disk space equal to physical RAM.
52. **Completely Uninstall Microsoft OneDrive:** Closes OneDrive, runs the official silent uninstaller, and cleans residue folders.
53. **Disable SysMain (Superfetch):** Disables SysMain service for dedicated SSD setups.
54. **Disable Windows Search Indexer:** Disables `WSearch` service to eliminate continuous disk indexing.

---

## 5. UI Ergonomics & Technical Standards

* **Nordic Frost Palette:** Styled using Morphs Creations' high-contrast `#05131E` (obsidian blue background), `#0A1E2E` (card surfaces), `#38BDF8` (electric cyan accent), and explicit AAA contrast tokens.
* **Large Typography Clamp:** Hardened at 11.0pt base with `AutoSize = $true` button geometry to eliminate text cutoffs across all monitor scaling factors (100% to 250% High-DPI).
* **Non-Blocking Multi-Threaded Queue:** Operations run in a background STA `Runspace` with real-time UI logging, animated progress bars, and execution timers without freezing the interface.
* **Portable Self-Elevating Compiler:** Built with an automated compiler harness (`compiler.cmd`) that embeds the dragon icon, bundles custom fonts (`AmericanText.ttf`), requests administrator privileges, and outputs a standalone, single-file 64-bit executable (`MorphsWinTweaker.exe`).
