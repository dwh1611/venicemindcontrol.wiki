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

## Full-page console (v1.2)
**FULL PAGE** in the panel opens the same console in its own browser tab, so you can work in another tab while the Mind runs in the background.
- A tab picker chooses which Mind tab the console controls.
- A live, formatted chat mirror shows the Mind's replies (event lines as chips, status line as a bar). The layout switches between chat on the right and chat below; text size and the splitter position are remembered.
- A message box under the chat sends text straight to the Mind.

## Read replies aloud (v1.3)
Optional section *READ REPLIES ALOUD*, off by default. New, finished replies are spoken with your browser's voices.
- A profile can give each Mind, and each character (`Name:` lines), its own voice, speed and pitch ([Profile format](Profile-Format#speech-speech-optional)). With a relay both Minds are watched.
- Only local voices are offered unless you allow online voices; those send the text to the voice provider (see [Privacy](Privacy)).
- Existing replies are not read when you switch it on. Status lines, links and Markdown marks are skipped.

## Interface zoom (v1.3)
**A−** and **A+** at the top scale the whole console from 70 % to 180 % in 10 % steps; the percentage button resets to 100 %. The size is remembered and applies to the side panel and the full page.

## Profile assistant (v1.3)
**PROFILES → PROFILE ASSISTANT** lets the Mind write the profile for you:
1. Describe the Mind in the form (name, languages, what it is about, actions, events, status values, look).
2. **SEND TO MIND** writes the generator task into the chat of the active Venice tab and sends it. Works best in a new, empty chat. The Mind ID is read from the tab address.
3. The panel waits until the Mind's reply is finished, takes the JSON out of it and opens the **editor** with a note: check it, **PREVIEW**, **SAVE**. If the JSON has errors, they are shown in the editor.
4. If the Mind left out the Mind ID or kept the placeholder, it is added to `mindIds` automatically, also when you paste JSON into the editor yourself.
**OPEN EDITOR NOW** skips the waiting and gives an empty editor to paste into.

## World features (v1.4)
Optional, declared in the profile (see [Profile format](Profile-Format#world-v13)). The example `mansion.profile.json` shows them together.
- **Places and travel:** a *Go to* block offers only the neighbouring places. Travel time moves the clock and fires scheduled events. A place can have its own colour theme (panel and chat page) and an optional ambient sound and picture, **off by default** with a mute button and volume slider.
- **Choices:** numbered, lettered or bulleted options at the end of a reply become quick-reply buttons. Nothing is shown if there are no options.
- **State check:** when the Mind's status line disagrees with the panel (numbers, lists, place) a warning appears with **SEND CORRECTION**, which only queues a line.
- **Suggested changes:** patterns in the reply (for example "you lose 3 HP") become suggestions you apply with one click. Nothing is applied silently.
- **Quests:** open, active, done, failed. Actions set them, and they drive conditions, buttons and scheduled events.
- **Change log and undo:** every change an action makes is logged and can be undone one by one. Removing a queued line or *CLEAR* reverts its changes.
- **Reroll:** repeats the last action with a new roll and replaces its effects and its queued line.
- **Undo send:** restores queue, clock, history and state to just before the last send. Text that was already sent stays in the Venice chat; a correction line can be inserted.
- **Branch:** on a save, loads it and continues under a new name. The original stays untouched.

## Conditional buttons
Profiles can show tabs, blocks and buttons depending on the HUD values. See [Profile format](Profile-Format#conditions-when).

## Profile editor
In **PROFILES** use **NEW PROFILE (EDITOR)**, **EDIT** for your own profiles or **COPY** for a built-in one.
- Errors show up while you type; a JSON syntax error shows line and column, and a click jumps there.
- **PREVIEW** shows the draft in the panel without saving anything.
- **SAVE** stores it as a custom profile.
- A copy of a built-in profile matches no mind yet: set `mindIds` or `titleMatch`, or assign it to a mind in the panel.

## Example profiles
Ready-made profiles to copy: minimal, houseguest, survival, netrunner, two minds (relay) an adventure that uses all v1.2 rules and a haunted house with the v1.4 world features. See the [examples folder](https://github.com/dwh1611/venicemindcontrol/tree/main/examples).
