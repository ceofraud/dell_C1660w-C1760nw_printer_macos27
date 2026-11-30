# Dell C1660w / C1760nw Printer Driver for macOS 27 (Apple Silicon)

## Why this exists

Dell's 2021 driver filters (`DLM_*`) are Intel-only (x86_64). On macOS 27, CUPS
refuses to launch them on Apple Silicon and the printer reports
`com.apple.badarch-error`.

**Fix:** a small native arm64 wrapper, `DLM_MF_rosetta`, that starts the original
Dell filter under Rosetta 2. The PPDs are patched to point to this wrapper.

## Installation

1. Open `Dell_C1660w_macOS27.dmg`.
2. Double-click **Dell C1660w Driver (Apple Silicon).pkg**.

   If macOS blocks it: right-click → **Open**, or go to
   **System Settings → Privacy & Security → Open Anyway**.

The package installs the driver and Rosetta 2 (if missing). A dialog then lists
the Dell C1660w/C1760nw printers found on the network via Bonjour, plus
**Enter IP address manually…**:

| Choice | Result |
|---|---|
| Bonjour entry | The queue follows the printer even if its IP address changes (recommended). |
| Manual IP | The queue uses `socket://<ip>:9100`. You are warned if the printer doesn't answer (e.g. when it's switched off). |
| Skip | Only the driver is installed; no printer is added. |

The printer appears as **Dell C1660w Color Printer** (CUPS queue `Dell_C1660w`).

### Change the printer or IP later

Shows the same dialog, or a menu when run in Terminal:

```sh
sudo /Library/Printers/Dell/Utilities/setup-printer.sh                 # ask
sudo /Library/Printers/Dell/Utilities/setup-printer.sh 192.168.178.66  # use this IP
sudo /Library/Printers/Dell/Utilities/setup-printer.sh auto            # first Bonjour printer
```

### Command-line install

No dialog is shown; the first printer found via Bonjour is used:

```sh
sudo installer -pkg "Dell C1660w Driver (Apple Silicon).pkg" -target /
sudo /Library/Printers/Dell/Utilities/setup-printer.sh <ip>   # optional: use a specific IP
```

### Adding the printer manually

**System Settings → Printers & Scanners → Add Printer → IP tab**

- Address: the printer's IP
- Protocol: **HP Jetdirect – Socket**
- Use: **Dell C1660w Color Printer v1.6 (Apple Silicon)**

> [!WARNING]
> Don't use the auto-detected AirPrint / Generic PostScript driver. The C1660w
> doesn't understand PostScript, so it won't print correctly.

## Installed files

| Path | Purpose |
|---|---|
| `/Library/Printers/Dell/filter/DLM_MF_rosetta` | arm64 wrapper (the fix) |
| `/Library/Printers/Dell/filter/DellHBFilter.bundle/…` | Original Dell filters (Intel, run via Rosetta) |
| `/Library/Printers/Dell/PDEs/` | Print-dialog plugins |
| `/Library/Printers/Dell/Utilities/setup-printer.sh` | Printer setup (Bonjour / IP) |
| `/Library/Printers/PPDs/Contents/Resources/Dell C1660w Color Printer.gz` | Patched PPD |
| `/Library/Printers/PPDs/Contents/Resources/Dell C1760nw Color Printer.gz` | Patched PPD |

## Project folder

| Item | Description |
|---|---|
| `Dell_C1660w_macOS27.dmg` | Installer disk image |
| `build-dmg.sh` | Rebuilds the `.pkg` and `.dmg` from `driver/` |
| `driver/root/` | Exact file tree that gets installed |
| `driver/scripts/postinstall` | Post-install script (Rosetta + printer setup) |
| `fix/` | Wrapper source (`DLM_MF_rosetta.c`), patched PPDs, standalone `install.sh` |
| `Printer_C1660_C1760_Installer_Dell_A06_MAC.dmg` | Original Dell download |

### Rebuilding

```sh
sh build-dmg.sh
```

To recompile the wrapper:

```sh
clang -O2 -Wall -arch arm64 -mmacosx-version-min=11.0 \
  -o driver/root/Library/Printers/Dell/filter/DLM_MF_rosetta fix/DLM_MF_rosetta.c
```

## Uninstall

```sh
sudo lpadmin -x Dell_C1660w
sudo rm -rf /Library/Printers/Dell "/Library/Printers/PPDs/Contents/Resources/Dell C1"*
sudo pkgutil --forget local.dell.c1660w.applesilicon
```

## Caveat

This relies on Rosetta 2, which Apple plans to restrict after macOS 27. If
printing stops working after a macOS update, the open-source
`foo2hbpl` driver (part of the foo2zjs project) is the fallback.
