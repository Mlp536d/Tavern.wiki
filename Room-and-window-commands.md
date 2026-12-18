Chapter 10. The `/` commands work the same in the terminal room (`tavern-cli room`) and in
the window's input line. **Tab** completes commands, contacts, groups, members, durations
and colors. `/help` (or the window's **help** button) lists them.

Anything that does not start with `/` is a message for the current conversation. To send a
text that starts with `/`, double it: `//shrug` sends `/shrug`.

## Conversations

| Command | Effect | Example |
|---|---|---|
| `/j <group>` | open a group (name or start of its identifier) | `/j workshop` |
| `/msg <contact> [text]` | open a conversation with a contact, and send the text if given | `/msg bob are you there?` |
| `/r [text]` | reply to the last contact who wrote to you privately | `/r yes!` |
| `/who` | members of the current group, or the contact's fingerprint | `/who` |
| `/fetch` | read the arrived messages now (otherwise every 5 seconds) | `/fetch` |

## Files

| Command | Effect | Example |
|---|---|---|
| `/file <path>` | send a file or a folder to the current conversation | `/file ~/Pictures/cat.jpg` |
| `/files` | numbered list of received files (kept encrypted) | `/files` |
| `/save <n> <path>` | **plaintext** copy of received file n, into an existing folder or a new file | `/save 2 ~/Downloads/` |

See [Files](Files).

## Groups (owner)

| Command | Effect | Example |
|---|---|---|
| `/add <contact> [nickname]` | bring a contact into the current group | `/add dan Danny` |
| `/remove <member>` | remove a member, by nickname (asks for `yes`) | `/remove Danny` |
| `/leave` | leave the current group (asks for `yes`) | `/leave` |

See [Groups](Groups).

## Contacts and history

| Command | Effect | Example |
|---|---|---|
| `/invite <name>` | invite a new contact with a one-time code (10 minutes); they will be saved as `<name>` | `/invite bob` |
| `/accept <name> <code>` | accept a contact's invitation code; they are saved as `<name>` | `/accept alice 4127-amber-nylon` |
| `/delete <contact>` | delete a contact: session, history and pending messages destroyed (asks for `yes`) | `/delete carol` |
| `/forget` | destroy the history of the current conversation (asks for `yes`) | `/forget` |
| `/history [duration]` | show or change how long history is kept: `unlimited`, `1y`, `30d`, `7d`, `1d`, `off` | `/history 30d` |

## Settings

| Command | Effect | Example |
|---|---|---|
| `/color [color]` | show or change the color of the current contact or group | `/color cyan` |
| `/cover [level]` | show or change cover traffic: `off`, `low`, `high` | `/cover high` |
| `/bridges` | list the WebTunnel bridges | `/bridges` |
| `/bridges add <line>` | add a bridge (line from bridges.torproject.org) | `/bridges add webtunnel [2001:db8::1]:443 FP url=https://... ver=0.0.1` |
| `/bridges remove <n>` | remove bridge n | `/bridges remove 1` |
| `/bridges none` | remove all bridges: direct connection to Tor | `/bridges none` |

See [Settings](Settings).

## Program

| Command | Effect |
|---|---|
| `/help` | the list of commands |
| `/quit` | quit (room: also Esc or Ctrl+C) |
| `/reset` | restart all conversations, once after opening an [older copy](Security#backup) of your data folder (asks for `yes`) |
| `/wipe` | [emergency wipe](Security#emergency-wipe) (asks for `WIPE`) |

## Keys

| Key | Room | Window |
|---|---|---|
| Enter | send | send |
| New line | Ctrl+J (also Shift+Enter on Windows) | Shift+Enter |
| Tab | complete | complete |
| PageUp / PageDown | scroll; at the top, load older history | — (scroll with the mouse; **older…** button) |
| Esc | quit | three times in 2 s: emergency wipe |

## Confirmations

Destructive commands ask first. In the room, type `yes` then Enter; in the window, a dialog
opens. Any other answer cancels.

```
/forget
10:02 !! Forget the history with @bob? It will be destroyed from this disk (your correspondents keep theirs).
10:02 !! Type yes then Enter to confirm; any other line cancels.
yes
```

## Pasting

A paste never runs anything: the pasted text lands in the input line and leaves as **one
message**, line breaks included. A text of several lines that starts with `/` is refused,
so a booby-trapped paste such as "`/wipe` ⏎ `WIPE` ⏎" cannot trigger anything.

## Marks in the conversation

| Mark | Meaning |
|---|---|
| `…` after your message | waiting: the recipient is offline, or cover traffic has not sent it yet |
| `✓` | delivered to the recipient's computer (not necessarily read) |
| `✓ 2/3` | in a group: delivered to 2 members out of 3 |
| `?` after the time | sent through a new session, not confirmed yet ([why](Troubleshooting#what-does-the--after-the-time-mean)) |
| `!!` (yellow) | an error or a question |
| `--` (grey) | an information from tavern |
