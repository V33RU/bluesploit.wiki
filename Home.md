# BlueSploit Wiki

**BlueSploit** is a Metasploit/RouterSploit-style framework for Bluetooth & BLE security research.
101 modules covering 40+ public CVEs across Classic BT, BLE, BR/EDR, and vendor stacks.

> **Legal**: For authorized security research, CTF, and pentesting only. See [Legal Disclaimer](Legal-Disclaimer).

---

## Quick Links

| Section | Description |
|---|---|
| [Installation](Installation) | Install on Linux (any distro) and macOS |
| [Quick Start](Quick-Start) | First scan + first exploit in 60 seconds |
| [Console Commands](Console-Commands) | REPL reference (`use`, `set`, `run`, …) |
| [Module Categories](Module-Categories) | What lives in `exploits/`, `scanners/`, etc. |
| [Hardware Setup](Hardware-Setup) | Ubertooth, HackRF, nRF52840, BTLEJack, YARD Stick One |
| [Writing Modules](Writing-Modules) | Author your own exploit / scanner |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [FAQ](FAQ) | Quick answers |
| [Contributing](Contributing) | PR + style guidelines |

---

## What's in BlueSploit

```
69  exploits/      — CVE-backed PoCs (KNOB, BIAS, BLUFFS, BlueBorne, SweynTooth …)
10  dos/           — Bluesmack, L2CAP/RFCOMM/SDP floods
 6  auxiliary/     — Sniffers, fuzzers, RPA deanon
 5  scanners/      — Vuln scan, BlueBorne scan, hidden device scan
 6  recon/         — Discovery, GATT/SDP enum, OUI lookup, fingerprint
 5  post/          — Link-key dump, GATT exfil, session hijack
```

---

## Architecture (high level)

```
bluesploit.py                # CLI entrypoint
core/
├── interpreter.py           # cmd2 REPL
├── loader.py                # auto-discovers modules under modules/
├── base.py                  # ExploitBase / ScannerBase / etc.
├── hardware.py              # Adapter abstraction (HCI, Ubertooth, nRF…)
└── utils/                   # printer, helpers
modules/
├── exploits/  scanners/  dos/  recon/  auxiliary/  post/
data/
├── wordlists/  oui/  profiles/  signatures/
```

See [Architecture](Architecture) for the full breakdown.