Chapter 4. Everything tavern does, one command at a time: handy for scripts, servers
without a screen, or to understand what happens.

On Windows, open PowerShell in the tavern folder and write `.\tavern-cli.exe` instead of
`tavern-cli`. Every command that opens your identity asks for the passphrase.

## Step 1: identity

```sh
tavern-cli init      # create your identity (passphrase: 12 characters min.)
tavern-cli me        # fingerprint, onion address, public key
```

```
Fingerprint: 63F8 184B 09E9 1C42 19E3 E9F2 40D9 CAA1 AC99 1606
Onion address: sdtxqpsjquxgqzgmntk7hvgaeerio5wq5b2xyogg3xayet2xsljlynqd.onion
Public key (file tavern-data/identite.pub):
taverne2:0b34xF5fjxaJ-vSBDQ_uW1yzKiOVzXBtVTdJSvj2Hke...
```

Send `tavern-data/identite.pub` (or the `taverne2:` text) to your contacts.

## Step 2: contacts

```sh
tavern-cli contact add bob bob.pub              # from the file bob sent you
tavern-cli contact add carol taverne2:Xy3...    # or from the text
tavern-cli contact list
```

```
bob                  ABF1 4BC3 B626 1B83 6207 AE1F 4EC9 E736 8FCD DB30
carol                5D20 77AE 0C41 9B3F E812 6A0D 33C7 1F95 B2E4 08AA
```

You must both add each other; compare fingerprints out loud
([Contacts and fingerprints](Contacts-and-fingerprints)).

## Step 3: check the network (optional)

```sh
tavern-cli network
```

connects to Tor, publishes your onion service, then reaches it through Tor as a contact
would. If it fails, see [bridges](Settings#bridges-if-tor-is-blocked).

## Step 4: send

```sh
tavern-cli send --to bob --text "hi bob"
tavern-cli send --to bob --file photo.jpg
tavern-cli send --to bob --file holidays/        # a whole folder
tavern-cli send --group workshop --text "hi everyone"
```

`send` connects to Tor and stays online up to 4 minutes to deliver. If bob is not online,
the message waits, encrypted, in `tavern-data/sortants/`, and leaves on its own the next time
you are both online (window, room or `tavern-cli online`).

> `send` delivers at once, **without cover traffic**: your writing rhythm is visible to
> someone watching the network. For that protection, write from the window or the room.

## Step 5: receive

Messages only travel when you are both online. To stay online from the terminal:

```sh
tavern-cli online          # deliver what is waiting, show what arrives; Ctrl+C to quit
```

`tavern-cli fetch` reads the messages that arrived but have not been read yet. `online`, the
room and the window read them on their own.

## Step 6: history and files

```sh
tavern-cli history read bob             # the last 50 lines with bob
tavern-cli history read '#workshop' -n 200
tavern-cli files list                   # received files, numbered
tavern-cli files save 1 ~/Downloads/    # PLAINTEXT copy of file 1
```

## A complete session, two computers

Alice:

```sh
tavern-cli init
tavern-cli me                        # sends identite.pub to bob
tavern-cli contact add bob bob.pub   # once bob's key arrives
tavern-cli room                      # stays online
```

Bob:

```sh
tavern-cli init
tavern-cli contact add alice alice.pub
tavern-cli send --to alice --text "it works!"
```

Alice sees in her room: `09:41 @bob <bob> it works!`

All commands and their options: [Reference: `tavern-cli` commands](CLI-commands).
