Chapter 6. A group is a conversation between several contacts. It has an **owner** (whoever
created it): only they add or remove members.

## Creating a group

**Window**: **+ group**, then:

1. **Group name**, for example `workshop`;
2. **Your nickname in the group**, for example `alice`;
3. tick the **members** among your contacts (their contact name becomes their nickname);
4. **Create**.

**Command line**:

```sh
tavern-cli group create workshop --members bob,carol --nick alice
```

```
Group "workshop" created (0881b203), invitation queued for 2 member(s).
```

Each member receives an invitation, which they accept automatically **if you are one of
their contacts**. Anyone who has not added you yet will receive it once they have.

## Writing in a group

| Where | How |
|---|---|
| Window | click `#workshop` in the list, write, **Enter** |
| Room, window | `/j workshop`, then write |
| Command line | `tavern-cli send --group workshop --text "hi everyone"` |

In the room, group messages show as `09:41 #workshop <bob> hi`.

A group message leaves towards one member at each send of the [cover traffic](Settings#cover-traffic):
in a group of 5, the last member gets it a few minutes after the first.

## Members

**See the members** and their fingerprints:

| Where | How |
|---|---|
| Window | `members` button in the group header |
| Room, window | `/who` (in the group) |
| Command line | `tavern-cli group list` |

```
workshop (0881b203, epoch 1) — you own it
  alice                63F8 184B 09E9 1C42 19E3 E9F2 40D9 CAA1 AC99 1606 (owner)
  bob                  ABF1 4BC3 B626 1B83 6207 AE1F 4EC9 E736 8FCD DB30
```

The owner vouches for the members: two members who do not know each other can write to each
other in the group. Check the fingerprints of those you care about.

**Add a member** (owner only; they must be one of your contacts):

| Where | How |
|---|---|
| Window | `members`, **Bring in one of your contacts**: pick them, optional nickname, **Add** |
| Room, window | `/add dan` or `/add dan Danny` (nickname) |
| Command line | `tavern-cli group add workshop dan --nick Danny` |

A new member does not see the messages sent before they joined.

**Remove a member** (owner only, by nickname):

| Where | How |
|---|---|
| Window | `members`, **remove…** next to them |
| Room, window | `/remove bob`, then `yes` |
| Command line | `tavern-cli group remove workshop bob` |

**Leave a group** (members other than the owner):

| Where | How |
|---|---|
| Window | `members`, **Leave group…** |
| Room, window | `/leave`, then `yes` |
| Command line | `tavern-cli group leave workshop` |

Its messages are then ignored. In the window, a group you left stays in the list, struck
through.

## Good to know

- There is no shared group key: each message is encrypted separately for each member, as in
  a one-to-one conversation. Removing a member needs no key change.
- Nicknames are unique within a group: nobody can take someone else's.
- A file sent to the group is encrypted only once; each member receives the key.
- The group's color is set in `members` or with `/color` (see [Settings](Settings#colors)).
- `/j` accepts the name or the start of the group's identifier (`/j 0881`), useful if two
  groups have the same name.
