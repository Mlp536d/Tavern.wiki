Welcome to the **tavern** wiki: guides, step-by-step walkthroughs and command examples.

tavern is an encrypted messenger with **no server**. Messages go straight from one computer
to the other over Tor, encrypted end to end with post-quantum cryptography. Nothing is
installed on the system, and everything tavern keeps on disk is encrypted with your
passphrase.

> From 1.0 on, every 1.x version opens the data folders of earlier 1.x versions and talks with
> contacts on any 1.x: see [Updating](Installation#updating). Versions before 1.0 are not
> compatible with it. Download the [latest release](https://github.com/Mlp536d/Tavern/releases/latest).

## Two programs, one folder

| Program | What it is | For whom |
|---|---|---|
| `tavern-gui` | graphical window, started with a double-click | everyone |
| `tavern-cli` | command line, plus `tavern-cli room`, a chat room in the terminal | terminal users, scripts |

Both programs come in the same archive and share the same data folder (`tavern-data`, next to
them). Your identity, contacts and groups are the same in both.

## Chapters

1. [Installation](Installation): download, check, first launch
2. [Step by step: the window](Step-by-step-the-window): from first launch to your first message
3. [Step by step: the terminal room](Step-by-step-the-terminal-room)
4. [Step by step: the command line](Step-by-step-the-command-line)
5. [Contacts and fingerprints](Contacts-and-fingerprints)
6. [Groups](Groups)
7. [Sending and receiving files](Files)
8. [Settings: cover traffic, history, bridges, colors](Settings)
9. [Emergency wipe and good habits](Security)
10. [Reference: `/` commands (room and window)](Room-and-window-commands)
11. [Reference: `tavern-cli` commands](CLI-commands)
12. [Troubleshooting and FAQ](Troubleshooting)

## In one minute

1. Unpack the archive, open `tavern-gui`, choose a passphrase.
2. Click **+ contact**, type a name for your friend, **Create a code**, and read them the
   code (`4127-amber-nylon`); they click **+ contact**, **Accept a code**, and type it,
   within 10 minutes.
3. You have added each other: tavern shows the fingerprint.
4. Compare your fingerprints out loud (phone, in person).
5. Click the contact, write, press **Enter**. The message leaves as soon as you are both
   online.

For how tavern works inside and what it protects against, see the
[README](https://github.com/Mlp536d/Tavern#readme) and the
[threat model](https://github.com/Mlp536d/Tavern/blob/main/THREAT-MODEL.md).
