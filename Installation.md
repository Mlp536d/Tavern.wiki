Chapter 1. Nothing to install: tavern is **portable**. You unpack an archive and run it; it
writes nothing outside its own folder.

## 1. Download

Open the [latest release](https://github.com/Mlp536d/Tavern/releases/latest) and take the
archive for your system:

| System | Archive |
|---|---|
| Windows 10/11 (x86_64) | `tavern-windows-x86_64.zip` |
| Linux x86_64 | `tavern-linux-x86_64.tar.gz` |
| Linux ARM 64-bit (Raspberry Pi 4/5, ARM servers) | `tavern-linux-aarch64.tar.gz` |
| macOS (Apple Silicon and Intel) | `tavern-macos-universal.tar.gz` |

Take `SHA256SUMS.txt` too, to check the archive (next step).

Each archive contains `tavern-cli`, `tavern-gui`, the README and the license.

## 2. Check the archive (recommended)

The archive must be intact (same hash as published):

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing     # Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing # macOS
```

On Windows, in PowerShell:

```powershell
Get-FileHash .\tavern-windows-x86_64.zip -Algorithm SHA256   # compare with the line in SHA256SUMS.txt
```

Each archive also carries a **provenance attestation**: it proves that the archive was built
by the project's CI from a given commit. With the [GitHub CLI](https://cli.github.com/):

```sh
gh attestation verify tavern-linux-x86_64.tar.gz --repo Mlp536d/Tavern
```

## 3. Unpack

**Windows**: right-click the zip, *Extract All…*, then open the `tavern-windows-x86_64`
folder.

**Linux**:

```sh
tar xzf tavern-linux-x86_64.tar.gz
cd tavern-linux-x86_64
```

**macOS**:

```sh
tar xzf tavern-macos-universal.tar.gz
cd tavern-macos-universal
xattr -d com.apple.quarantine ./tavern-cli ./tavern-gui   # the binaries are not signed by Apple
```

Without the `xattr` line, Gatekeeper blocks the programs ("cannot be opened").

## 4. First launch

- **Window**: double-click `tavern-gui` (`tavern-gui.exe` on Windows), then follow
  [Step by step: the window](Step-by-step-the-window).
- **Terminal**: see [Step by step: the terminal room](Step-by-step-the-terminal-room) or
  [Step by step: the command line](Step-by-step-the-command-line).

On Windows, in PowerShell, prefix the program with `.\`:

```powershell
.\tavern-cli.exe --help
```

## Requirements

| System | `tavern-cli` | `tavern-gui` |
|---|---|---|
| Windows | Windows 10 or 11, x86_64 | same |
| Linux | any distribution (static binary) | glibc 2.28 or later (Debian 10+, Ubuntu 20.04+, RHEL/Rocky/Alma 8+, Fedora, Arch), X11 or XWayland, OpenGL |
| macOS | Apple Silicon or Intel | same |

Tor is **built in**: there is nothing else to install.

## Where your data goes

Everything is stored in `tavern-data/`, **next to the programs**. To carry tavern on a USB
stick, copy the whole folder: programs and `tavern-data` together.

To use another folder:

```sh
tavern-cli --data /path/to/folder me
TAVERN_DATA=/path/to/folder tavern-cli room
```

To back it up, copy it while tavern is closed: see [Backup](Security#backup).

## Updating

Close tavern, replace the programs, and keep `tavern-data`. From 1.0 on, every 1.x version:

- opens a data folder written by any earlier 1.x;
- talks with contacts on any 1.x version, older or newer: new features are only used when both
  sides have them.

A change that cannot keep this promise will be called 2.0, and tavern will tell you if a
contact uses another major version. Data folders from versions before 1.0 cannot be opened:
start a new one. What changed in each version is in the
[changelog](https://github.com/Mlp536d/Tavern/blob/main/CHANGELOG.md).
