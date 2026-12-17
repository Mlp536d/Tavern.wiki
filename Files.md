Chapter 7. Sending a file or a whole folder, and getting received files out.

## Sending

| Where | How |
|---|---|
| Window | **file…** (path of the file or folder), or **drag and drop** it onto the window |
| Room, window | `/file photo.jpg`, `/file ~/holidays/` |
| Command line | `tavern-cli send --to bob --file photo.jpg` (or `--group workshop`) |

Examples:

```
/file report.pdf
/file "C:\Users\alice\Pictures\holidays"
```

```sh
tavern-cli send --to bob --file holidays/
tavern-cli send --group workshop --file minutes.odt
```

- Up to **256 MiB**. Above 1 MiB, the file leaves in 1 MiB chunks, each encrypted with its
  own key; an interrupted send resumes where it stopped.
- A **folder** leaves as an archive, checked in full on arrival (no absolute path, no `..`,
  10,000 entries at most); symbolic links are ignored.
- Sent to a group, a file is encrypted only once; each member receives its key.

## Receiving

A received file is **never written in plaintext**: tavern keeps it encrypted in
`tavern-data/recus/`, under a random name. To use it, you take out a **plaintext copy**, to
the place of your choice.

| Where | List | Copy out |
|---|---|---|
| Window | **received files** | pick the file, type a path, **Save IN PLAINTEXT** |
| Room, window | `/files` | `/save 1 ~/Downloads/` |
| Command line | `tavern-cli files list` | `tavern-cli files save 1 ~/Downloads/` |

The path is either:

- an **existing folder**: the original name is reused there (`1_name` if it is taken);
- the path of a **new file**: `/save 1 ~/Documents/report-bob.pdf`.

Nothing is ever overwritten. A tampered file is refused, and no partial copy is left.

> The copy you take out is **no longer protected** by tavern: it is plaintext on your disk,
> and the emergency wipe does not touch it. Delete it yourself when you no longer need it.

## Example in the room

```
09:41 @bob <bob> file holidays.zip received (encrypted) — /files
/files
09:42 --   1. holidays.zip · 12.3 MB · from bob · Dec 17 09:41
09:42 -- /save <n> <path> to take a PLAINTEXT copy out
/save 1 ~/Downloads/
09:42 -- saved IN PLAINTEXT: /home/alice/Downloads/holidays.zip
```
