# SuperPuTTY — Tabbed Multi-Session Window Manager for PuTTY, KiTTY & WinSCP


**SuperPuTTY** is an open-source, lightweight **tabbed window manager and session organizer for PuTTY** on Windows. Built for network engineers (Cisco, Juniper, MikroTik), Linux system administrators, and DevOps teams, it embeds multiple standalone `putty.exe` or `kitty.exe` console windows inside a single dockable workspace—complete with hierarchical XML session trees, multi-terminal command broadcasting, and integrated **SCP/SFTP** file transfers.

[Architecture](#window-embedding--session-architecture) • [Core Features](#core-capabilities--features) • [CLI & Automation](#command-line-launch--automation) • [Keyboard Shortcuts](#essential-keyboard-shortcuts) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Window Embedding & Session Architecture

SuperPuTTY wraps native `putty.exe` child processes via Win32 window handle parenting (`SetParent`), preserving 100% of PuTTY's native terminal emulation, Pageant SSH key agent support, and saved registry profiles while adding modern tab docking and batch command dispatch:

```text
[ SuperPuTTY Workspace (SuperPuTTY.exe) ]              [ Remote Infrastructure ]
  Dockable Tabs + Session Tree + Command Bar             Linux / Cisco / Juniper / BSD
       │                                                         │
       ├── 1. Loads Hierarchical Sessions (Sessions.XML) ───────┤ Saved Profiles & Folders
       ├── 2. Spawns Native PuTTY / KiTTY Child Processes ──────►│ SSH2 / Telnet / Serial COM
       ├── 3. Re-Parents Console HWNDs into Docked Tabs ────────┤ Split Horizontal / Vertical
       ├── 4. Broadcasts Commands to Selected/All Tabs ─────────►│ Multi-Router Batch Config
       └── 5. Launches PSCP / WinSCP for Active Sessions ───────►│ Direct SFTP / SCP Transfer
```

---

### Core Capabilities & Features

* **Multi-Tab & Split-Pane Docking:** Dock, float, split horizontally/vertically, and rearrange dozens of active `PuTTY` or `KiTTY` terminal sessions inside a single clean window.
* **Hierarchical Session Tree (`Sessions.XML`):** Organize hundreds of routers, switches, and servers into nested folders with search filtering, custom icons, and portable XML export/import.
* **Multi-Session Command Broadcasting:** Type a command once in the **Commands** toolbar and dispatch it simultaneously to all open tabs or a filtered subset of network devices.
* **Native `Pageant` & PuTTY Profile Integration:** Seamlessly inherits existing PuTTY saved session settings (colors, fonts, scrollback, port forwarding) and **Pageant** SSH agent keys without reconfiguration.
* **Integrated File Transfers (`PSCP` / `WinSCP`):** Right-click any active SSH session tab to immediately launch an **SFTP/SCP** file browser (`WinSCP`) or transfer files via `pscp.exe` using the same credentials.
* **100% Portable & Zero-Telemetry:** Runs directly from a local folder or USB drive (`SuperPuTTY.settings` + `Sessions.XML`) with zero cloud lock-in or background telemetry.

---

### Command-Line Launch & Automation

Launch `SuperPuTTY.exe` directly from scripts, shortcuts, or browser `ssh://` protocol handlers:

```cmd
:: 1. Connect immediately to a host over SSH using a saved PuTTY session profile
SuperPuTTY.exe -ssh -P 22 -l admin -pw password -load "Cisco-Core-Profile" 10.10.1.1

:: 2. Open a pre-configured saved session from the SuperPuTTY XML tree
SuperPuTTY.exe -s "Production/Linux/Web-Server-01"

:: 3. Launch a saved layout workspace containing multiple split-pane terminals
SuperPuTTY.exe -layout "NOC-Monitoring-Wall"

:: 4. Connect directly to a Serial COM port for switch/router console provisioning
SuperPuTTY.exe -serial COM3 -sercfg 115200,8,n,1,N
```

---

### Essential Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + T` | Open a new quick-connect terminal tab |
| `Ctrl + W` / `Ctrl + F4` | Close the currently active terminal tab |
| `Ctrl + Tab` / `Ctrl + Shift + Tab` | Cycle forward or backward through open session tabs |
| `Ctrl + F2` | Rename the active session tab title dynamically |
| `Alt + Enter` | Toggle fullscreen distraction-free workspace mode |
| `Ctrl + Shift + S` | Save current open tabs and split arrangement as a reusable **Layout** |

---

### Troubleshooting & FAQ

**How do I resolve PuTTY windows opening outside SuperPuTTY instead of docking inside tabs?**
1. Open **Tools -> Options -> General** and verify that the exact path to `putty.exe` (or `kitty.exe`) is configured.
2. Increase **PuTTY Startup Delay** (e.g., from `100 ms` to `300–500 ms`) on slower systems or VMs so SuperPuTTY captures the child `HWND` reliably before rendering.

**Why does `Ctrl + C` or `Alt + Tab` behave unexpectedly inside embedded PuTTY tabs?**
Open **Tools -> Options -> GUI** and review **Keyboard Shortcuts** bindings—unbind any SuperPuTTY hotkey that conflicts with your terminal control sequences (`Ctrl+C`, `Ctrl+D`, `Ctrl+Z`).

**How do I migrate my SuperPuTTY sessions and layouts to a new Windows 11 PC?**
Copy `Sessions.XML`, `Layouts/`, and `SuperPuTTY.settings` (located in `%UserProfile%\Documents\SuperPuTTY\` or the portable application directory) to the new workstation.

---

> **Search Keywords & Related Topics:** `SuperPuTTY` • `Tabbed PuTTY Windows 11` • `Multi-Session PuTTY Manager` • `PuTTY Window Wrapper` • `Cisco Terminal Manager Windows` • `KiTTY Tab Manager` • `SSH Broadcast Commands Windows` • `Portable SuperPuTTY` • `PuTTY Split Screen` • `WinSCP PuTTY Integration` • `Network Engineer SSH Client`
