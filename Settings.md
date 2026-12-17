Chapter 8. Four settings, kept encrypted in `tavern-data/reglages.tvg` and shared by the
window, the room and the command line.

| Setting | Window | Room, window | Command line |
|---|---|---|---|
| Cover traffic | **settings**, "Cover traffic" | `/cover [level]` | `tavern-cli cover [level]` |
| History | **settings**, "History" | `/history [duration]` | `tavern-cli history keep <duration>` |
| Bridges | **settings**, "WebTunnel bridges" | `/bridges ...` | `tavern-cli bridges ...` |
| Colors | `contact` or `members` dialog | `/color [color]` | — |

Without an argument, each command shows the current value.

## Cover traffic

Someone watching your network cannot read your messages, but could see **when** you write.
Cover traffic hides it: while tavern is open, it sends at random intervals, a real message if
one is waiting, otherwise a **fake message**, the same size, to one of your contacts, who
throws it away. Seen from outside, your traffic keeps the same rhythm whether you write or
not.

| Level | A send every… | Traffic per day | Use |
|---|---|---|---|
| `off` | — (each message leaves at once) | — | your writing rhythm shows |
| `low` (default) | 2 minutes on average | about 6 MB | everyday use |
| `high` | 20 seconds on average | about 35 MB | messages leave sooner, more data |

```
/cover            cover traffic: low (a send every 2 min on average, ...)
/cover high
```

```sh
tavern-cli cover off
```

The price: a message leaves after a random delay (2 minutes on average with `low`). It is
normal to see `…` for a while.

> `tavern-cli send` always delivers at once, without cover traffic. To be protected, write
> from the window or the room.

## History

What you send and receive is kept **encrypted** on your disk, conversation by conversation.

| Duration | Meaning |
|---|---|
| `unlimited` (default) | everything is kept |
| `1y`, `30d`, `7d`, `1d` | anything older is destroyed |
| `off` | nothing is kept, and what was is destroyed |

```
/history 30d
09:50 !! Keep history for 30 days only? Anything older will be destroyed.
09:50 !! Type yes then Enter to confirm; any other line cancels.
yes
```

```sh
tavern-cli history keep 7d
tavern-cli history read bob -n 100     # read the end of a conversation
```

**Forget one conversation** (your contacts keep their copy):

| Where | How |
|---|---|
| Window | `contact` or `members`, **Forget history…** |
| Room, window | `/forget` in the conversation |
| Command line | `tavern-cli history forget bob`, `tavern-cli history forget '#workshop'` |

Deleting a contact also destroys your history with them; leaving a group does not.

## Bridges (if Tor is blocked)

In some countries, companies or schools, Tor is blocked: the badge stays yellow
(`● offline`). A **WebTunnel bridge** is a hidden entry into Tor: the connection looks like
a visit to an ordinary website.

1. Get bridge lines at [bridges.torproject.org](https://bridges.torproject.org/options)
   (choose **WebTunnel**), or by email to `bridges@torproject.org`.
2. Each line looks like:
   `webtunnel [2001:db8::1]:443 FINGERPRINT url=https://example.com/path ver=0.0.1`
3. Add it:
   - window: **settings**, paste the line under "WebTunnel bridges", **Add**;
   - room or window: `/bridges add webtunnel [2001:db8::1]:443 FINGERPRINT url=https://... ver=0.0.1`;
   - command line: `tavern-cli bridges add webtunnel [2001:db8::1]:443 FINGERPRINT url=https://... ver=0.0.1`.

```sh
tavern-cli bridges              # the list, numbered
tavern-cli bridges remove 1     # remove bridge 1
tavern-cli bridges none         # back to a direct connection
```

Add two or three bridges. With bridges, Tor goes in **only** through them: if they are all
unreachable, tavern stays offline rather than connecting directly. In the room and the window,
the connection is made again at once.

## Colors

Each contact and group can have its color, so you see at a glance who is writing. Only the
**name** takes the color (`@bob`, `#workshop`, `<bob>`); the text stays green. The window and
the room show the same colors.

12 colors: `green` (default), `red`, `orange`, `yellow`, `lime`, `teal`, `cyan`, `blue`,
`purple`, `magenta`, `pink`, `white`.

- **Window**: click a swatch in the `contact` dialog (for a contact) or `members` (for a
  group).
- **Room, window**: in the conversation, `/color cyan` (Tab completes the name); `/color`
  alone shows the current one; `/color green` goes back to the default.

```
/msg bob
/color orange
09:52 -- @bob is now orange
```

In a group, a member's name takes the color of **your contact** behind it, recognized by
their key: someone calling themselves "bob" in a group does not get bob's color.
