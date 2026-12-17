Chapter 2. From the first launch to your first message, with the graphical window
(`tavern-gui`). Allow 10 minutes, with a friend who does the same on their side.

## Step 1: create your identity

1. Double-click `tavern-gui` (`tavern-gui.exe` on Windows).
2. The **Create your identity** screen asks for a **passphrase**, twice: at least 12
   characters. A sentence of several words is easier to remember than a complicated password.
3. Click **Create**.

> **There is no way to recover a forgotten passphrase.** Your keys are encrypted with it,
> and nobody (not even the developers) can open them without it.

On the next launches, the **Unlock your identity** screen only asks for the passphrase,
then **Open**.

## Step 2: wait for Tor

The window connects to Tor on its own, in a few seconds to a minute. Under the "tavern"
title, a badge shows where it is:

| Badge | Meaning |
|---|---|
| `● connecting to Tor…` (grey) | starting up |
| `● online` (green) | you can send and receive |
| `● online · 2 pending` (green) | 2 messages are waiting for their recipient to come online |
| `● offline since 07:40` (yellow) | Tor cannot be reached; hover to see why |

If it stays yellow, Tor may be blocked on your network: see [Settings](Settings#bridges-if-tor-is-blocked).

## Step 3: give your key

1. Click **my key** (bottom left).
2. Click **Copy key**: your public key (a long text starting with `taverne2:`) is copied.
3. Send it to your friend by any means: email, another messenger, a file on a USB stick.
   It is public: there is no harm if someone else sees it.

The same dialog shows your **fingerprint**, 10 groups of 4 characters, for example
`63F8 184B 09E9 1C42 19E3 E9F2 40D9 CAA1 AC99 1606`. Keep the dialog open for step 5.

## Step 4: add your friend

1. Click **+ contact**.
2. **Name**: how you will call them (letters, digits, `-` and `_`, for example `bob`).
3. **Their public key**: paste the `taverne2:...` text they sent you.
4. Click **Add**. tavern shows their fingerprint.

Your friend does the same with **your** key. **You must both add each other**: tavern only
accepts connections from its contacts. A message to someone who has not added you yet waits
until they do.

## Step 5: compare fingerprints

Call each other (or meet), and read your fingerprints out loud:

- what **you** see for `bob` (in the **contact** button of the conversation) must match
  what **bob** sees in his own **my key**;
- and the other way round.

If they match, nobody swapped a key on the way. If they differ, do not use this contact:
delete it and exchange the keys again by another means. More in
[Contacts and fingerprints](Contacts-and-fingerprints).

## Step 6: write

1. Click `@bob` in the list on the left.
2. Type your message in the line at the bottom, then **Enter** (or **Send**).
   **Shift+Enter** adds a line break.
3. Your message shows with a mark:
   - `…` it is waiting: bob is not online yet, or tavern is waiting for the right moment to
     send (see [cover traffic](Settings#cover-traffic));
   - `✓` it has reached bob's computer.

To **receive**, tavern must be open: messages only travel when you are both online at the
same time. A message for an offline contact waits, encrypted, and leaves on its own later.

## Step 7: going further

- **A group**: **+ group**, name it, tick the contacts, **Create**. See [Groups](Groups).
- **A file**: **file…**, or drag and drop it onto the window. See [Files](Files).
- **Commands**: the input line also accepts the room's `/` commands, with Tab completion:
  `/msg bob hello`, `/j workshop`, `/color cyan`... See
  [Reference: `/` commands](Room-and-window-commands), or click **help**.
- **Settings**: cover traffic, history duration, bridges: **settings** button. See
  [Settings](Settings).

## The window at a glance

| Button | What it does |
|---|---|
| `+ contact` | add a contact by pasting their key |
| `+ group` | create a group you own |
| `my key` | your key (**Copy key**) and your fingerprint |
| `received files` | received files, kept encrypted; **Save as…** to take a copy out |
| `fetch` | read the arrived messages right now (otherwise every 5 seconds) |
| `settings` | cover traffic, history, WebTunnel bridges, emergency wipe |
| `help` | the list of `/` commands, in a separate window |
| `file…` | send a file or a folder to the open conversation |
| `members` | (group header) members, add, remove, color, leave, forget history |
| `contact` | (contact header) fingerprint, color, delete, forget history |
| `older…` | (top of a conversation) load older messages from history |
