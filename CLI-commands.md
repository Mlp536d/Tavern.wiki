Chapter 11. Every `tavern-cli` command, with examples. `tavern-cli --help` and
`tavern-cli <command> --help` show the same help in the terminal.

On Windows (PowerShell), write `.\tavern-cli.exe` instead of `tavern-cli`.

## Global option

| Option | Effect |
|---|---|
| `--data <FOLDER>` | data folder to use (default: `tavern-data` next to the program); also the `TAVERN_DATA` variable |
| `--version` | the version of tavern |

```sh
tavern-cli --data /media/usb/tavern-data me
TAVERN_DATA=~/tavern-test tavern-cli room
```

## Identity

| Command | Effect |
|---|---|
| `init` | create your identity, protected by a passphrase (12 characters min.) |
| `me` | your fingerprint, your onion address and your public key |

```sh
tavern-cli init
tavern-cli me
```

## Contacts

| Command | Effect |
|---|---|
| `contact invite <NAME>` | invite a new contact with a one-time code (10 minutes); shows the code, waits for them, saves them as NAME |
| `contact accept <NAME> <CODE>` | accept a contact's invitation code (`4127-amber-nylon`, or `4127 amber nylon`); saves them as NAME |
| `contact add <NAME> <KEY>` | add (or update) a contact; KEY is the `taverne2:...` text or a file |
| `contact list` | contacts and their fingerprints |
| `contact delete <NAME>` | delete a contact, your history with them and the messages waiting for them |

```sh
tavern-cli contact invite bob
tavern-cli contact accept alice 4127-amber-nylon
tavern-cli contact add bob bob.pub
tavern-cli contact add carol taverne2:Xy3...
tavern-cli contact list
tavern-cli contact delete carol
```

## Groups

| Command | Effect |
|---|---|
| `group create <NAME> --nick <NICK> [--members a,b]` | create a group you own, invite contacts |
| `group add <GROUP> <CONTACT> [--nick <NICK>]` | add a contact (owner only) |
| `group remove <GROUP> <MEMBER>` | remove a member, by nickname (owner only) |
| `group leave <GROUP>` | leave a group: its messages will be ignored |
| `group list` | your groups, their members and fingerprints |

```sh
tavern-cli group create workshop --nick alice --members bob,carol
tavern-cli group add workshop dan --nick Danny
tavern-cli group remove workshop Danny
tavern-cli group list
tavern-cli group leave workshop
```

## Messages

| Command | Effect |
|---|---|
| `send --to <CONTACT> --text <TEXT>` | send a text to a contact |
| `send --to <CONTACT> --file <PATH>` | send a file or a folder |
| `send --group <GROUP> ...` | the same, to a group (name or start of identifier) |
| `fetch` | read the messages that arrived and have not been read yet |
| `online` | stay online over Tor: deliver what waits, show what arrives (Ctrl+C to quit) |
| `room` | open the [terminal room](Step-by-step-the-terminal-room) |

```sh
tavern-cli send --to bob --text "see you at 8"
tavern-cli send --to bob --file report.pdf
tavern-cli send --group workshop --file photos/
tavern-cli online
tavern-cli room
```

`send` stays online up to 4 minutes to deliver, then leaves the message in the send queue: it
will go out the next time you are online (`online`, room or window). It sends at once,
without [cover traffic](Settings#cover-traffic).

## Received files

| Command | Effect |
|---|---|
| `files list` | received files (kept encrypted), numbered |
| `files save <N> <PATH>` | **plaintext** copy of file N, into an existing folder or a new file |

```sh
tavern-cli files list
tavern-cli files save 1 ~/Downloads/
tavern-cli files save 2 ~/Documents/minutes.odt
```

## History

| Command | Effect |
|---|---|
| `history` | how long history is kept |
| `history keep <DURATION>` | `unlimited`, `1y`, `30d`, `7d`, `1d` or `off`; anything older is destroyed |
| `history read <CONVERSATION> [-n N]` | the last N lines (50 by default) of a contact or `#group` |
| `history forget <CONVERSATION>` | destroy the history of a contact or `#group` |

```sh
tavern-cli history keep 30d
tavern-cli history read bob
tavern-cli history read '#workshop' -n 200
tavern-cli history forget bob
```

Quote `'#workshop'`: in most shells, `#` starts a comment.

## Network and settings

| Command | Effect |
|---|---|
| `network` | test Tor: connection, publishing your onion service, reaching it |
| `cover [LEVEL]` | show or change cover traffic: `off`, `low` (default), `high` |
| `bridges` | list the WebTunnel bridges |
| `bridges add <LINE>` | add a bridge |
| `bridges remove <N>` | remove bridge N |
| `bridges none` | remove all bridges |

```sh
tavern-cli network
tavern-cli cover high
tavern-cli bridges add webtunnel [2001:db8::1]:443 FINGERPRINT url=https://example.com/path ver=0.0.1
tavern-cli bridges remove 1
```

## Backup and emergency

| Command | Effect |
|---|---|
| `reset-sessions` | restart all conversations, once after opening an [older copy](Security#backup) of your data folder |
| `wipe` | destroy identity, contacts, sessions, groups, received files and pending messages (type `WIPE` to confirm) |

```sh
tavern-cli reset-sessions
tavern-cli wipe
```
