# Features

[Deutsch](Features-DE) · **English**

## Keyboard shortcuts
The first nine visible buttons of the open tab show a number badge.

| Keys | Action |
|---|---|
| `Ctrl/Cmd+Enter` | Send |
| `Alt+1…9` | Press the numbered button |
| `Alt+←` / `Alt+→` | Previous / next tab |
| `Alt+Z` | Remove the last queue line |
| `Alt+X` | Clear the queue |
| `Alt+F` | Search the history |
| `Alt+T` | Focus the clock |

Shortcuts work while the panel has focus.

## Favorites
Fill the queue, type a name and click **★ SAVE QUEUE**. The favorite appears above the tabs, and one click queues all its lines again with the **current** in-world time. Use **FAV** on a history entry to turn it into a favorite.

## History
Search field, pin (★) to keep entries on top, the last 100 sent texts plus all pinned ones. **CLEAR UNPINNED** removes the rest.

## Session export
**EXPORT .md** writes a readable log, **EXPORT .json** a data file with history, queue, clock, HUD state and favorites.

## Saves
Named saves of clock, queue and history per mind. Loading replaces the current state; the previous state is backed up first as a save named "⟲ before loading".

## Relay between two Minds
Open two Mind chats in two tabs, click one tab and pick it as **A** (button *USE ACTIVE TAB*), then the other as **B**. **A → B** copies the last reply of A into the chat box of B, **B → A** the other way round.
- The line is built with the profile of the **receiving** Mind: `[PREFIX · HH:MM · RELAY · Sender] reply`. A profile can set `kind` and `who` with the optional `relay` field ([Profile format](Profile-Format#relay-relay-optional)).
- The `⏱` status line is left out by default.
- The line is only **inserted**. Sending is a separate switch, off by default.
- Relaying the same reply twice needs a second click, so nothing is sent twice by accident.

## Auto-forward
Optional, inside the relay section. The panel watches both tabs and forwards each **new, finished** reply on its own, **replaces** the chat box content and sends it.
- Direction: A → B, B → A or back and forth.
- *Max. forwards* (default 5) and *Reply settled after* (default 4 s): a reply counts as finished when it stays unchanged for that long. Loading and thinking placeholders are never forwarded.
- Replies that are already in the chats at the start are not forwarded. Send the first message in one tab yourself.
- A red **STOP** bar stays at the top while it runs. It also stops on its own at the maximum, when a tab is closed or reassigned, and after 3 minutes without a new reply.
- Keep the panel open, and note that Chrome may slow down background tabs.

## Rules in the panel (v1.2)
Optional, declared in the profile (see [Profile format](Profile-Format#rules-in-the-panel-v12)):
- **Dice and random tables:** `roll` with modifier and target, weighted tables, a roll log and a seed for repeatable rolls.
- **Scheduled events:** `at`/`in`/`daily` events are queued when the game clock passes them. They are never sent automatically.
- **Game state:** number and list variables changed by actions, with limits. A state line is appended to messages (can be switched off). Shown in the HUD, saves and export.
- **Buttons from lists:** `itemsFrom` builds buttons from a variable or a list in the status line.

## Conditional buttons
Profiles can show tabs, blocks and buttons depending on the HUD values. See [Profile format](Profile-Format#conditions-when).

## Profile editor
In **PROFILES** use **NEW PROFILE (EDITOR)**, **EDIT** for your own profiles or **COPY** for a built-in one.
- Errors show up while you type; a JSON syntax error shows line and column, and a click jumps there.
- **PREVIEW** shows the draft in the panel without saving anything.
- **SAVE** stores it as a custom profile.
- A copy of a built-in profile matches no mind yet: set `mindIds` or `titleMatch`, or assign it to a mind in the panel.

## Example profiles
Ready-made profiles to copy: minimal, houseguest, survival, netrunner, two minds (relay) and an adventure that uses all v1.2 rules. See the [examples folder](https://github.com/dwh1611/venicemindcontrol/tree/main/examples).
