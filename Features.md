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

## Conditional buttons
Profiles can show tabs, blocks and buttons depending on the HUD values. See [Profile format](Profile-Format#conditions-when).

## Profile editor
In **PROFILES** use **NEW PROFILE (EDITOR)**, **EDIT** for your own profiles or **COPY** for a built-in one.
- Errors show up while you type; a JSON syntax error shows line and column, and a click jumps there.
- **PREVIEW** shows the draft in the panel without saving anything.
- **SAVE** stores it as a custom profile.
- A copy of a built-in profile matches no mind yet: set `mindIds` or `titleMatch`, or assign it to a mind in the panel.
