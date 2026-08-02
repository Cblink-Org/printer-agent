<div align="center">

```
╔══════════════════════════════════════════════════════════╗
║                                                          ║
║     ███╗   ███╗███████╗██╗      ██████╗                  ║
║     ████╗ ████║██╔════╝██║     ██╔═══██╗                 ║
║     ██╔████╔██║█████╗  ██║     ██║   ██║                 ║
║     ██║╚██╔╝██║██╔══╝  ██║     ██║   ██║                 ║
║     ██║ ╚═╝ ██║███████╗███████╗╚██████╔╝                 ║
║     ╚═╝     ╚═╝╚══════╝╚══════╝ ╚═════╝                  ║
║                                                          ║
║              P R I N T   A G E N T                       ║
║                                                          ║
║         ░▒▓█  thermal · usb · windows  █▓▒░              ║
║                                                          ║
╚══════════════════════════════════════════════════════════╝
```

# Melo Print Agent

### Receipts that just… print.

[![Latest Release](https://img.shields.io/github/v/release/Cblink-Org/printer-agent?style=for-the-badge&label=Latest&color=3b82f6&logo=github)](https://github.com/Cblink-Org/printer-agent/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Cblink-Org/printer-agent/total?style=for-the-badge&color=22c55e&logo=download)](https://github.com/Cblink-Org/printer-agent/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Cblink-Org/printer-agent/releases/latest)
[![CB Link](https://img.shields.io/badge/Built%20by-CB%20Link-111827?style=for-the-badge)](https://github.com/Cblink-Org)

<br/>

```
┌─────────────────────────────────────┐
│  ★★★★★★★★★★★★★★★★★★★★★★★★★★★★★★★  │
│                                     │
│         MELO PRINT AGENT            │
│      ─────────────────────          │
│                                     │
│   Plug in a USB thermal printer.    │
│   Open the agent.                   │
│   Watch the paper roll.             │
│                                     │
│   Order #4821 ........... READY     │
│   Kitchen ticket ........ QUEUED    │
│   Bar printer ........... ONLINE    │
│                                     │
│   ████████████████████████████████  │
│   ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                                     │
│        ★  thank you  ★              │
│                                     │
└─────────────────────────────────────┘
            ║         ║
            ║         ║
            ╚═════════╝
```

</div>

---

## ✦ What is this?

This is the **public release channel** for **Melo Print Agent** — the Windows desktop companion that talks to USB thermal printers for the CB Link / Melo stack.

Think of this repo as a **digital paper tray**:

| What lives here | What does *not* |
|:---|:---|
| Windows installers (`.exe`) | Source code |
| Auto-update manifests (`latest.yml`) | Private internals |
| Versioned GitHub Releases | Dev tooling |

Source stays private. Builds land here. Installed apps update themselves.

---

## ✦ Grab the installer

<div align="center">

### [⬇ Download Melo Print Agent](https://github.com/Cblink-Org/printer-agent/releases/latest/download/Melo-Print-Agent-Setup-1.0.6.exe)

*Latest · Windows x64 · NSIS installer*

Or browse every build → **[Releases](https://github.com/Cblink-Org/printer-agent/releases)**

</div>

```
  ▸ Double-click the .exe
  ▸ Pick an install folder (or keep the default)
  ▸ Finish — the agent opens in the tray
  ▸ Plug in your USB thermal printer
  ▸ Register it once, print forever
```

---

## ✦ How updates work

```
     ┌──────────────┐         every ~4 hours
     │  Your PC     │  ──────────────────────►  this repo
     │  Melo Agent  │  ◄──── silent download ──  (latest.yml + .exe)
     └──────┬───────┘
            │
            ▼
     install on next restart
     (or when you choose “now”)
```

- Checks shortly after launch, then roughly every **4 hours**
- Downloads in the background (differential when possible)
- You can also hit **Check for Updates…** from the tray menu
- No re-download scavenger hunts. Paper stays rolling.

---

## ✦ What the agent does

```
   Your app / POS
         │
         │  "print this ticket"
         ▼
   ┌─────────────────┐
   │  Melo Print     │   tray GUI · services · drivers
   │  Agent          │
   └────────┬────────┘
            │  ESC/POS over USB
            ▼
   ┌─────────────────┐
   │  Thermal printer│   kitchen · bar · cashier · …
   └─────────────────┘
```

- Stable printer IDs (UUIDs) so reboots don’t scramble who is who
- Local services for registry, proxy, and raw print jobs
- A dark, tray-friendly dashboard for status and logs

---

## ✦ Release history

| Version | Notes |
|:-------:|:------|
| **v1.0.6** | Current · [installer](https://github.com/Cblink-Org/printer-agent/releases/download/v1.0.6/Melo-Print-Agent-Setup-1.0.6.exe) |
| v1.0.5 | Previous |

Full changelog lives on each [GitHub Release](https://github.com/Cblink-Org/printer-agent/releases).

---

## ✦ For maintainers

Tags on the private `printer-setup` repo kick CI, which builds and publishes here.

```bash
# bump electron/package.json → commit → tag → push
git tag v1.0.7
git push origin main --tags
```

Installed agents pick up the new build on their next update check.

---

<div align="center">

```
════════════════════════════════════════
        CB Link  ·  Melo Print Agent
     usb in · tickets out · stay sharp
════════════════════════════════════════
```

**[⬇ Latest installer](https://github.com/Cblink-Org/printer-agent/releases/latest)**
&nbsp;·&nbsp;
**[Cblink-Org](https://github.com/Cblink-Org)**
&nbsp;·&nbsp;
© 2026 CB Link

</div>
