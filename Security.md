Chapter 9. What to do in an emergency, and a few habits that make tavern's protection
complete.

## Emergency wipe

Destroys identity, contacts, sessions, groups, history and received files at once, **without
asking for the passphrase**. Messages waiting to be sent or read are destroyed too.

| Where | How |
|---|---|
| Window | **Esc three times** (within 2 seconds, on any screen), or **settings**, **Emergency wipe…**, or `/wipe` |
| Room | `/wipe` |
| Command line | `tavern-cli wipe` |

You then type `WIPE` (in capitals) to confirm; any other answer cancels. The window and the
room close at once.

```
/wipe
09:55 !! EMERGENCY WIPE: identity, contacts, sessions, groups and received files will be destroyed.
09:55 !! Type WIPE then Enter to confirm; any other line cancels.
WIPE
```

The key file goes first (without it, the rest is unreadable anyway), then every file is
overwritten with random data before being deleted.

> **Limit**: on an SSD, a USB stick, or with backups and snapshots, overwriting a file does
> not guarantee that its old blocks disappear physically. What protects your data is above
> all the **encryption by your passphrase**; the wipe makes recovery much harder.

Plaintext copies you took out with **Save as** are not touched: delete them yourself.

## Good habits

**Passphrase**

- At least 12 characters; a sentence of several words is both strong and memorable.
- It cannot be recovered: if you forget it, create a new identity and give your new key to
  your contacts.
- Do not reuse a password from elsewhere.

**Contacts**

- Compare each contact's [fingerprint](Contacts-and-fingerprints) out loud, once.
- A key that arrives with a different fingerprint for someone you know is suspicious: ask
  them, out loud.

**Your computer**

- tavern protects the messages on the way and on the disk, not a computer that is already
  compromised (malware, keylogger): keep your system up to date.
- Lock your session when you leave: while tavern is open, your messages are on screen.
- Received files are dangerous like any downloaded file: only open what you expect.

**The data folder**

- `tavern-data/` is entirely encrypted (except your public key); it can sit on a USB stick.
- Avoid restoring an **old copy** of it: it would bring back old message keys, and your
  sessions with your contacts may no longer match.

**Network**

- tavern only talks through Tor: your IP address is hidden from your contacts, and your
  contacts from your network.
- Leave [cover traffic](Settings#cover-traffic) on (`low` or `high`) so nobody can tell when
  you write.
- If Tor is blocked, use [bridges](Settings#bridges-if-tor-is-blocked).

## What tavern does not hide

- That you use Tor (unless you use bridges, which make it look like web browsing).
- What your contacts do with your messages once read: they can copy them.
- A screen someone looks over your shoulder at.

The full list, adversary by adversary, is in the
[threat model](https://github.com/Mlp536d/Tavern/blob/main/THREAT-MODEL.md).
