Chapter 5. A contact is a name you choose plus their public key. The **fingerprint** is a
short summary of that key, made to be compared out loud.

## Two ways to add a contact

- An **invitation code** (`4127-amber-nylon`): one of you creates it, the other types it.
  Nothing long to copy; it lasts 10 minutes and serves once. See below.
- The **public key**: a long text to send each other, then paste.

Either way, compare the fingerprints afterwards.

## With an invitation code

One of you invites, the other accepts, **both online** (tavern open) within the same 10
minutes. Below, alice invites bob.

| Where | Who invites (alice) | Who accepts (bob) |
|---|---|---|
| Window | **+ contact**, **Invite with a code**, name `bob`, **Create a code** | **+ contact**, **Accept a code**, name `alice`, the code, **Accept** |
| Room, window input line | `/invite bob` | `/accept alice 4127-amber-nylon` |
| Command line | `tavern-cli contact invite bob` | `tavern-cli contact accept alice 4127-amber-nylon` |

1. **alice creates the code.** Once connected to Tor, tavern draws it and shows it (in large
   letters in the window, with a **Copy code** button):

   ```
     Invitation code: 4127-amber-nylon

     Give it to bob (out loud, or by message). Valid until 14:32, for one use.
   ```

   Then it publishes the invitation over Tor ("30 s to 2 min"); the window shows "ready: your
   contact can enter the code" once done. bob may type the code before: tavern keeps looking.
2. **alice gives the code to bob**: out loud (phone, in person) is best; a message works too.
3. **bob enters it.** Capitals and spaces do not matter (`4127 Amber nylon`); a word that is
   not in tavern's list is reported at once. tavern looks for alice's invitation over Tor
   ("looking for the invitation over Tor (attempt 1)…", for up to 5 minutes), then both
   sides swap their keys, encrypted.
4. **Both are added**, each under the name they chose:

   ```
   Contact "alice" added.
   Fingerprint: ABF1 4BC3 B626 1B83 6207 AE1F 4EC9 E736 8FCD DB30
   Check it with alice over another channel (out loud, ideally).
   ```

Nothing else to do: you have added each other. The code is then burnt, and so is it after 10
minutes, or as soon as the dialog is closed (window) or the command stopped (Ctrl+C).

**Sending the code by message?** It works, but whoever reads it within its 10 minutes could
use it before bob. bob would then get an error ("invitation not found", or the exchange
fails): start again with a new code, and in any case compare the fingerprints.

## The public key

Your public key is a long text that starts with `taverne2:` (about 3,400 characters: it
holds post-quantum keys, which are large). It is also in the file `tavern-data/identite.pub`.

| Where | How to get it |
|---|---|
| Window | **my key**, then **Copy key** |
| Command line | `tavern-cli me`, or the file `identite.pub` |

It is **public**: send it by email, messenger, USB stick... Seeing it lets nobody read your
messages, nor even see whether you are online: only your contacts can find your onion service
(see below).

## Adding a contact with their key

| Where | How |
|---|---|
| Window | **+ contact**, **Paste their key**: name, paste the key, **Add** |
| Command line | `tavern-cli contact add bob bob.pub` (file) or `tavern-cli contact add bob taverne2:...` (text) |

The name is only for you: letters and digits (no accents), `-` and `_`, 64 characters at most.
Your contact may call you something else.

**Adding each other is required.** Your onion service only lets in your contacts and the
members of your groups (160 at most). Until bob has added you, your messages wait in the
send queue and leave on their own once bob has. (An invitation code adds both sides at once.)

## Checking the fingerprint

```
Fingerprint: ABF1 4BC3 B626 1B83 6207 AE1F 4EC9 E736 8FCD DB30
```

The key travelled through channels tavern does not control (email, messenger...). Someone
could have **replaced it** with theirs on the way, to read your messages. Comparing the
fingerprint over **another channel** catches it:

1. Call each other, or meet.
2. Each one reads out the fingerprint **they see for the other**:
   - window: the `contact` button of the conversation (also in the header);
   - command line: `tavern-cli contact list`.
3. The other compares it with **their own**, shown by **my key** or `tavern-cli me`.

All 40 characters must match. If they do not: delete the contact and exchange keys again by
another means.

Do it once per contact. In a group, the owner vouches for the members: you can see their
fingerprints with **members** or `/who`, and check those you care about.

## Updating a contact

If a contact sends you a newer key (same identity, renewed "prekey"), add it again under the
same name: tavern recognizes the same person and updates it.

```sh
tavern-cli contact add bob bob.pub
```

A key with a **different fingerprint** under the same name is refused ("already exists with a
DIFFERENT identity"): it is not the same identity anymore (new installation, or an attempt to
impersonate them). Check with them out loud; if they really started over, delete the old
contact, then add the new key.

## Deleting a contact

| Where | How |
|---|---|
| Window | `contact` button, **Delete this contact…** |
| Room, window | `/delete bob` |
| Command line | `tavern-cli contact delete bob` |

Deleting destroys at once:

- your session with them and your **history** together;
- the messages still waiting for them;
- their access to your onion service (unless they share a group with you);
- the color you chose for them.
