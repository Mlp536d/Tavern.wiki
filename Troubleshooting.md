Chapter 12. Common questions and what to do.

## My message stays on `…`

`…` means "not delivered yet". In order:

1. **Is your contact online?** Messages only travel when you are both online at the same
   time (window, room or `tavern-cli online` open on each side). The message waits,
   encrypted, and leaves on its own as soon as you are.
2. **Has your contact added you?** Each of you must add the other. Until then, your messages
   wait.
3. **Cover traffic**: with `low`, a message leaves after 2 minutes on average (sometimes more).
   In a group, members receive it one after the other. This is normal; `/cover high` speeds
   it up.
4. **Is your badge green?** If it is yellow (`● offline`), see below.

## The badge stays yellow (`● offline`)

Tor cannot be reached.

- Check your internet connection.
- Run `tavern-cli network` to see where it fails.
- Tor may be blocked on your network (country, company, school, some public Wi-Fi): add
  [WebTunnel bridges](Settings#bridges-if-tor-is-blocked).
- With bridges, check they are still up: remove the dead ones, ask for new ones.
- The computer's date and time must be right: Tor refuses to start with a clock that is hours off.

## The first connection takes a while

The first time, Tor downloads its directory (about 10 MB, kept in `tavern-data/tor/`): it can
take a minute. Later launches are faster.

## What does the "?" after the time mean?

`09:41 ? @bob <bob> hi`: this message came through a **new session** with bob, not yet
confirmed by his long-term post-quantum key. tavern completes the confirmation on its own,
with an invisible round trip at the next fetches; the "?" then disappears.

If the "?" stays, the session was never confirmed: check bob's fingerprint with him out loud.

## "invitation not found after 5 minutes"

The code your contact gave you leads nowhere. In order:

1. **Check the code** with them, character by character: a wrong digit or word leads to another
   invitation, which does not exist. (A word tavern does not know is reported at once.)
2. **Is it still valid?** A code lasts 10 minutes and serves once. It also stops when the
   dialog is closed, the room left or the command stopped on their side.
3. **Are both clocks right**, to within a few minutes? The code is tied to the time.

Then let them create a new code. "invitation expired: nobody used the code within 10 minutes"
on the inviting side means the same: create a new one.

## "new prekey: give your key again…"

Your "prekey" (the key a contact uses to write to you for the first time) has been renewed.
Contacts who have already written to you are not affected. To those who never have, give your
key again (**my key** or `tavern-cli me`): they add it under the same name.

## "contact already exists with a DIFFERENT identity"

You are adding, under an existing name, a key that belongs to another identity. Either your
contact created a new identity (ask them, out loud), or someone is trying to impersonate them.
If they really started over: delete the old contact, then add the new key.

## I forgot my passphrase

It cannot be recovered. Create a new identity (after `tavern-cli wipe`, or in another data
folder) and give your new key to your contacts.

## macOS: "cannot be opened because the developer cannot be verified"

The programs are not signed by Apple. In the tavern folder:

```sh
xattr -d com.apple.quarantine ./tavern-cli ./tavern-gui
```

## Windows: "'tavern-cli' is not recognized"

PowerShell does not run a program from the current folder without `.\`:

```powershell
.\tavern-cli.exe me
```

## Linux: the window does not open

`tavern-gui` needs glibc 2.28 or later, X11 (or XWayland) and OpenGL. On a server without a
screen, use `tavern-cli room` instead.

## Can I use tavern on two computers?

Not with the same identity at the same time: each copy of the data folder would advance its
sessions on its own, and they would no longer match. Use one identity per device, or carry
the whole folder on a USB stick (programs and `tavern-data` together) and only run it from
there. To move to another computer, close tavern and move the folder.

## Nothing passes any more after restoring a copy

The copy holds the conversation keys of the day it was made: your contacts have moved on
since. Restart all conversations once: `/reset` in the room or the window, or
`tavern-cli reset-sessions`. Your next message to each contact opens a new session. See
[Backup](Security#backup).

## Does my contact know my IP address?

No. Everything goes through Tor, from onion service to onion service: neither your contacts
nor someone watching the network see who is talking to whom.

## A new version is out: what about my data?

From 1.0 on, every 1.x version opens the data folders of the earlier ones and talks with
contacts on any 1.x: update when you like, without waiting for your contacts. See
[Updating](Installation#updating).

## "this data folder was written by a newer version of tavern"

You opened the folder with an older tavern than the one that last wrote it. Use the newer
version (download the latest one): the older one cannot read it.

## "this data folder comes from a version of tavern before 1.0"

Versions before 1.0 used other formats, which 1.x cannot read. Start a new data folder
(another location, or after `tavern-cli wipe`), then give your new key to your contacts or
exchange [invitation codes](Contacts-and-fingerprints) again.

## "… uses tavern 2.x, which cannot talk with this version"

A contact (or a group member) uses another major version of tavern. The message says which of
you must update. Nothing passes between you until then; your messages to them wait.

## Something else?

Open an [issue](https://github.com/Mlp536d/Tavern/issues). Never paste your passphrase,
`identite.key`, or the content of your messages into it.
