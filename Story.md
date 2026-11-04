# The story: what Mind Console is for

[Deutsch](Story-DE) · **English**

## The problem

You have a Mind on Venice that is more than a chat partner. It plays an agent handler, a hacker's contact, a houseguest, a world. It works because you gave it **rules**: it reads short event lines, keeps track of the in-world time and ends every answer with a status line.

Then you play it for an hour and notice what you actually do:

- You type `[NIGHTINGALE · 21:40 · QUERY · AEGIS] Karl Weiss` again, with one typo in the bracket that the Mind reads differently.
- You lose track of the in-world clock and the Mind jumps from evening to morning.
- You want to cut to a new scene and forget the exact format of that one line.
- Half of your attention goes to typing syntax instead of the story.

## A scene

It is 21:40 in the story. Your operator needs a name checked.

Without the tool you type the bracket by hand, count the minutes, hope the clock is right.

With Mind Console you open the panel next to the chat. The tab **QUERY** has a button for the database, a field for the name. You fill in *Karl Weiss*, click the button, and the line is in the queue:

```
[NIGHTINGALE · 21:40 · QUERY · AEGIS] Karl Weiss
```

You add a sentence of your own below it, press `Ctrl+Enter`, and the panel puts it into the chatbox and sends it. The clock moves on by a minute. The Mind answers, and its closing line `⏱ 21:43 · 📍 Safehouse · …` shows up as a **HUD** at the top of the panel. The panel takes over the time, so the next line is already right.

Later the same evening you click one **favorite** (*Leave the safehouse*) and three lines go out in order, each with the clock of that moment.

## What it is good for

- **Long role-play sessions** with a Mind that works from event lines, where consistency matters more than speed.
- **Game-like Minds**: operator and agent stories, hacking, mission scenarios with a place, date, weather and a hidden complication.
- **Scenes with a world that acts back**: weather, messages, system events from the environment, sent as `WORLD` lines next to your own actions.
- **Several Minds, one panel**: each Mind keeps its own clock, queue, history, favorites and saves. The panel recognises the Mind in the open tab.
- **Authors who build Minds**: you describe your Mind once as a **profile** (plain JSON, no code). Buttons, fields, scenarios, colours and the HUD all come from it. A chat model can write the profile for you from a description; see the [Generator prompt](Profile-Generator-Prompt).
- **Keeping a record**: export a session as Markdown or JSON, or keep several saves of the same story.

## How it works, in short

1. The panel reads the open Venice tab, finds the Mind and loads its profile.
2. Buttons add formatted lines to a queue. You can add your own text.
3. One click (or `Ctrl+Enter`) inserts the lines into the chatbox and, if you want, sends them.
4. The Mind's status line is read back and shown as a HUD; buttons can appear or disappear depending on it (`when`).

Everything happens in your browser. The extension only works on `venice.ai` pages, has no server of its own and sends nothing anywhere ([Privacy](Privacy)).

## What it is not

- It is **not** an AI and not a game engine. The story, the rules and the answers come from your Mind.
- It does **not** replace a good Mind prompt. The Mind has to know the line format; the panel can insert an explanation of it with one button.
- It is **unofficial** and not affiliated with Venice.ai. If Venice changes its page, the panel may need an update.

## Where to go next

- [Getting started](Getting-Started)
- [Features](Features)
- [Author guide](Author-Guide): build a profile for your own Mind
