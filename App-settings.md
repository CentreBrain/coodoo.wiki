The settings for Coodoo itself, for all projects, are under the gear icon at the top right (**Settings**). There are seven sections. Click **Save** to keep your changes; the appearance changes right away.

## General

### Appearance

- **Language**: Nederlands or English. English by default; you can also switch it at the bottom right of the license screen.
- **Light or dark**: **Light**, **Dark** (default) or **System** (follows your computer).

### Windows

**Open another project**: **Ask every time** (default), **In this window** or **In a new window**.

### Notifications

**System notifications**: notifications when a goal is done or failed, the queue is empty, a failsafe steps in, there are updates or your GitHub token is about to expire. On by default.

### On all your computers

Coodoo keeps your settings in your own **private** repository `coodoo-settings` on GitHub. When you work on another computer, Coodoo gets them there by itself, and you don't have to set anything up again. Coodoo creates the repository itself, the first time it needs it.

- `settings/global/settings.json`: the app's settings, such as models, effort, context, theme, language and notifications.
- `settings/<owner>/<repo>/settings.json`: a project's settings, such as roles, phases, release and MCP servers. Secret values are not in it.
- `settings/<owner>/<repo>/vault.enc`: the project's [shared vault](Project-vault#on-more-computers), encrypted.
- `settings/global/vault.enc`: your Cloudflare, Bunny and ElevenLabs keys, encrypted (see [Sharing with others](Starting-your-app) and [Nova](Nova)).

What belongs to one computer stays there: the project folder, the paths to Claude Code and Codex, ports and your own services. The flow is kept in the project itself. If you change different settings on two computers, the newest one wins per setting.

`coodoo-settings` must stay private. Coodoo checks that on every sync. If it was made public, Coodoo makes it private again right away and sends nothing until that worked. You then see a notice at this setting. **Sync now**, or **⌘⇧S** (Windows: **Ctrl+Shift+S**) anywhere in Coodoo, gets the newest settings straight away.

For this your token needs access to **all repositories**, so it also covers `coodoo-settings`.

### Project folder

Where Coodoo puts projects when you open or create them. By default `~/CoodooProjects`. Change it with **Choose…**.

## Agents

For each agent (Claude Code and Codex):

- whether it was **found**, and which version;
- **Model** and **effort**; see [The team](The-team#model-and-effort);
- **Advanced → Path to CLI**: if the program is installed in an unusual place.

**Search again** looks for the agents again.

**Running → Time limit per step**: the longest a step may take before it's stopped, from 5 to 240 minutes. Default 45.

## Context

- **Context window**: how much text an agent can take in at once: 200k, 400k, 500k, 750k or 1M tokens (default 1M, or less if the model can't handle more).
- **Compact at**: how full (in percent) the conversation gets before the agent summarizes it, from 30 to 90%. Default 50%. Lower means summarizing more often but with a fresher view; higher means remembering more.

## GitHub

Your account, the kind of token and when it expires, and the **Permissions** it has. You manage it under **Accounts**; **Sign out** disconnects GitHub.

## Bunny

Link your Bunny account to release to Bunny CDN with [Release](Release#bunny-cdn): app downloads or a website. Here you see your storage zones and the address they're online at.

## ElevenLabs

Link ElevenLabs to give [Nova](Nova) a human voice. Here you pick the voice and the model, and whether Nova uses ElevenLabs. How to link it is under [Nova](Nova#a-human-voice-with-elevenlabs).

## Failsafes

The fixed safety rules and the list of **Blocked actions**. See [Failsafes](Failsafes).

## License

Your subscription and when it expires. **Check now** checks the license again; **Sign out on this device** signs this computer out. From a month before it ends, **Renew** appears too: it buys the next year.

If your license expires, all autopilots pause and the app stays behind the license screen until you enter a valid key.

Without internet, Coodoo keeps working for **3 days** after the last successful check. After that it locks, but your key stays on this computer: you see **Connecting…**, Coodoo tries again by itself and opens as soon as there is a connection. You don't have to enter your key again. When your laptop wakes from sleep, Coodoo first waits for the internet to be back before it checks the license. A Wi-Fi login page (hotel, train) or a problem at the license server also counts as no connection. Coodoo only asks for a key when the license server says your key is not (or no longer) valid.

## Updates

Click the version number at the bottom for **About Coodoo and updates**.

### Coodoo itself

Coodoo checks for a new version shortly after starting, then every half hour, and when you come back to the window after a while. To check right away, open **About Coodoo and updates**.

The update downloads in the background, on Windows and on macOS. Click **Restart and update**; a running autopilot is paused first, so no work gets lost. After the restart, continue with **Resume**.

Coodoo for macOS is signed and checked by Apple (notarized), so macOS opens it without a warning. Had a version from before 1.26.0? Install the new version yourself once from the release page; after that, updating happens by itself. If updating on the Mac fails once, you see **Download** again.

### Claude Code and Codex

Coodoo also checks for new versions of the agents and lets you know. Click **Update**. You can't do this while the autopilot is running, so an agent doesn't change in the middle of its work.

## Your data on this computer

Coodoo keeps your settings, your project list, your tokens, your secrets and the vault in its data folder:

- Windows: `%APPDATA%\Coodoo`
- macOS: `~/Library/Application Support/Coodoo`
- Linux: `~/.config/Coodoo`

Tokens, secrets and the vault are encrypted there with your computer's keychain, and only your user can read them.

Coodoo always writes a file completely or not at all. If the power goes out or Coodoo stops while saving, the previous version stays intact. Whatever such an interrupted save left behind, Coodoo cleans up at the next start.

### A damaged file

If a file does get damaged, for example by a disk error, Coodoo keeps a copy first before it writes anything over it. The copy has the file's name with `.corrupt-` and the date and time after it, for example `projects.json.corrupt-20261210-142233`. You then get a notification with that name. Coodoo carries on with the default values; you can open your projects again from their folder.

With a damaged vault, damaged MCP secrets or damaged GitHub tokens for organizations, Coodoo refuses to save and tells you, so the rest is not lost. You can always save a new GitHub token; the old file then stays next to it as a copy.

A project's goal queue is in `.coodoo/state.json` in the project folder. If that file is damaged, Coodoo also keeps a copy of it in `.coodoo` first and starts with an empty queue; your goals are still in the copy. If Coodoo cannot read the file for a moment (because another program has it open), it leaves it alone and takes no new goals until it can be read again.

Coodoo never removes the copies itself. If you no longer need them, you can delete them. A copy of a secret file stays encrypted.

If your computer's keychain is locked (for example right after logging in), a file is not damaged: Coodoo saves nothing and asks you to try again.

## Splash screen

At startup, Coodoo shows a splash screen with the steps it goes through (loading settings, checking the license, finding Claude Code and Codex, looking for updates…). It stays on screen for at least five seconds.
