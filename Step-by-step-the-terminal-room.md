Chapter 3. The **room** is a chat interface inside the terminal, in the style of IRC: one
column, all conversations in the same feed, commands that start with `/`.

On Windows, open PowerShell in the tavern folder and write `.\tavern-cli.exe` instead of
`tavern-cli`.

## Step 1: create your identity

```sh
tavern-cli init
```

```
Passphrase:
Confirm passphrase:
Identity created in /home/alice/tavern/tavern-data
Fingerprint: 63F8 184B 09E9 1C42 19E3 E9F2 40D9 CAA1 AC99 1606
Give the identite.pub file to your contacts, and check the fingerprint out loud together.
```

The passphrase is not shown while you type it (at least 12 characters). **There is no way to
recover a forgotten passphrase.**

If you already created your identity with the window, skip this step: the window and the
room share the same folder.

## Step 2: add your friend

The simplest way is an invitation code, from the room (step 3): `/invite bob` shows a code
such as `4127-amber-nylon`, valid 10 minutes; your friend types `/accept alice 4127-amber-nylon`
(or **Accept a code** in the window). You have then added each other:

```
invitation code for bob: 4127-amber-nylon  (valid until 14:32, one use)
...
bob added as a contact; fingerprint: ABF1 4BC3 B626 1B83 6207 AE1F 4EC9 E736 8FCD DB30
```

Or with the public keys:

```sh
tavern-cli me
```

shows your fingerprint, your onion address and your public key (`taverne2:...`). The same
key is in the file `tavern-data/identite.pub`: send that file, or the text, to your friend.

Add theirs, from the file or from the text:

```sh
tavern-cli contact add bob bob.pub
tavern-cli contact add bob taverne2:BKLYdUROAnkn...
```

```
Contact "bob" added.
Fingerprint: ABF1 4BC3 B626 1B83 6207 AE1F 4EC9 E736 8FCD DB30
Check it with bob over another channel (out loud, ideally).
```

**You must both add each other.** Then compare your fingerprints out loud: see
[Contacts and fingerprints](Contacts-and-fingerprints).

## Step 3: open the room

```sh
tavern-cli room
```

After the passphrase, the room connects to Tor and shows:

- at the top, the **header**: the current target (`#workshop`, `@bob`) and the network badge
  on the right;
- in the middle, the **feed**: every message, prefixed by where it comes from;
- at the bottom, the **input line**: `[@bob] > `.

## Step 4: write

```
/msg bob hello!          pick bob as the target and send him "hello!"
how are you?             plain text goes to the current target
```

The feed shows:

```
09:41 @bob <me> hello! …
09:43 @bob <me> how are you? ✓
09:44 @bob <bob> fine, and you?
```

`…` means "waiting", `✓` "delivered". Messages from every conversation arrive in the same
feed; to answer the last person who wrote to you privately: `/r yes, great`.

## Step 5: a group

```
/j workshop              pick the group "workshop" as the target
hi everyone              goes to all its members
/who                     its members and their fingerprints
```

Creating a group is done from the window (**+ group**) or the command line
(`tavern-cli group create`): see [Groups](Groups).

## Useful keys

| Key | Effect |
|---|---|
| **Tab** | completes a command, a contact, a group, a member, a duration or a color |
| **Ctrl+J** | line break in the message (also Shift+Enter on Windows) |
| **PageUp / PageDown** | scroll the feed; PageUp at the very top loads older history |
| **Esc** or **Ctrl+C** | quit (also `/quit`) |

## Confirmations

`/remove`, `/leave`, `/delete`, `/forget` and a shorter `/history` ask a question first:
type `yes` then Enter to go ahead; any other line cancels.

```
/remove carol
09:50 !! Remove "carol" from #workshop? They will no longer receive the group's messages.
09:50 !! Type yes then Enter to confirm; any other line cancels.
yes
```

All commands, with examples: [Reference: `/` commands](Room-and-window-commands).

## Good to know

- To **receive**, the room (or the window, or `tavern-cli online`) must be open. Quitting the
  room disconnects you from Tor: your contacts can no longer reach you.
- A paste never runs a command: pasted text lands in the input line and leaves as one
  message.
- A "?" after the time (`09:41 ? @bob <bob> hi`) means a new session not confirmed yet; it
  disappears after the next round trip. See [Troubleshooting](Troubleshooting#what-does-the--after-the-time-mean).
