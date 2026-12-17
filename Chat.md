The chat lets you ask questions about your project without the autopilot building anything. Handy for understanding something, brainstorming or working out a goal. Open the **Chat** window (on the right).

## What the chat can do

- **Explain**: *"How is this project put together?"*, *"Where is the login handled?"*
- **Think along**: *"Help me figure out the next step for this project"*
- **Check**: *"Which parts don't have tests yet?"*
- **Suggest goals**: see below.

The chat can read your code but **can't change anything**. It's set to **Read only**. If you want something built, just say so: the chat turns it into a goal.

## A conversation

1. Choose **Claude** or **Codex** at the top.
2. Type your question in **Ask something about your project…** and press **Enter** (**Shift + Enter** for a new line).
3. Taking too long? Click **Stop**.
4. With **New conversation** you start over.

Each project has one conversation per agent. Coodoo remembers it, even after you quit. The conversation is stored only on your own computer, in Coodoo's own folder and not in your project. Coodoo keeps the last 500 messages. The agent still knows about earlier questions, even when they are no longer on screen.

- **Secrets stay out.** If you accidentally paste a key or password that Coodoo knows into the chat, Coodoo replaces it with a placeholder. That happens before it is saved, shown on your screen or phone, or sent to Claude or Codex. Keys for your app go in **App settings**.
- **Something went wrong?** You see a short message in plain words under your question, for example that the agent is not signed in or has reached its limit. You can ask a new question right after. After **Stop**, no half answer is left behind.
- **Coodoo couldn't read an old conversation?** Then the chat starts over. Coodoo keeps the old file as a copy; it is not overwritten.

## Showing a screenshot

When words don't get it across, show it.

1. Click the **camera button** in the chat, or press the shortcut anywhere on your computer (by default **⌘⇧2** on a Mac, **Ctrl+Shift+2** on Windows).
2. Your screen freezes. **Drag a frame** around what you want to show. Or choose **Whole screen** (Enter) or **Pick a window** at the top. **Esc** cancels.
3. In the drawing window, show what you mean:
   - **Arrow**, **Frame** and **Highlighter** to point at something;
   - **Pen** to draw freely and **Text** for a short note;
   - **Number** for numbered dots ①②③, so your message can say "at 2 the button must be blue";
   - **Blur** to make a password, email address or other personal data unreadable before the image goes to the AI.
   - **Move** (key V) to drag something you drew, or make it bigger or smaller by its corners. What you just drew can be dragged right away. **Delete** removes it, and picking another colour or thickness changes the selected shape. **Undo** (⌘Z or Ctrl+Z) works for everything.
4. Click **Add to chat**. The image appears below the text box; type your question and send it. Claude and Codex really see the image.

When the chat turns it into a goal, the image goes along: the agents see it at every step of that goal. You can also **Copy** or **Save** it. You choose the shortcut under **Settings → General → Screenshot**.

> **Note:** the first time, macOS asks for permission for **Screen Recording**. Coodoo explains where to give it. After that, Coodoo has to restart once.

**When something goes wrong**

- **You can't choose a shortcut:** another program already uses those keys, or the combination doesn't exist. Choose another one. Your old shortcut keeps working until a new one succeeds.
- **You close the frozen screen yourself (for example with Alt+F4):** the capture stops. Coodoo comes back and you can start a new one right away.
- **Coodoo could not freeze the screen:** try again. Your windows come back in this case too.
- **The frame falls outside the screen:** Coodoo only takes the part that is on the screen. If the frame is completely outside it, no drawing window opens. Drag a new frame.
- **The disk is full or Coodoo is not allowed to write there:** the message says which of the two. Free up space, or choose another folder when you **Save**. Your folders and user name are never in the message.
- **The screenshot is no longer there:** take a new one. A screenshot you didn't send to the chat is deleted as soon as you close the drawing window, or otherwise at the next start.

## Talking instead of typing

Click the **microphone** next to the text box and talk. Click again to stop: your text appears in the text box, so you can read it over or change it before you send it. **Esc** throws a recording away.

- Coodoo turns your voice into text with **Whisper**, on your own computer. Your recording goes nowhere, and it works without internet too.
- It works in almost any language. By default Coodoo expects the language Coodoo itself is in. If you speak another language, choose it under **Settings → General → Language you speak**. With **Automatic**, Whisper chooses by itself, but Dutch with many English technical words is then sometimes taken for English.
- The first time, Coodoo fetches the speech model (about 250 MB). After that it starts right away.
- A recording stops by itself after five minutes.
- On a Mac, macOS asks the first time whether Coodoo may use the microphone. If you said no, turn it on in **System Settings → Privacy & Security → Microphone**. On Windows it's under **Settings → Privacy & security → Microphone**.
- On a Mac with an Intel chip, Coodoo's speech recognition doesn't work. Use macOS dictation there: click in the text box and press the **Fn** key twice.

**When something goes wrong**

- **The speech model download stopped or didn't match:** Coodoo always removes a half or damaged download. Click the microphone and then **Try again**. Files that already came in correctly aren't fetched again. If nothing arrives for a minute, the download stops by itself; check your internet and try again.
- **Not enough disk space:** the message says how much is needed (about 250 MB). Free up some space and click **Try again**.
- **Turning it into text took too long:** if the speech recognition doesn't respond for two minutes, Coodoo stops it and shows a message. That recording is lost; record it again. The next recording starts the speech recognition again.
- **The speech model couldn't be loaded:** try again. Coodoo then first checks every file of the model and fetches a damaged file again.
- **Coodoo isn't allowed to use the microphone:** turn it on in **System Settings → Privacy & Security → Microphone** (Mac) or **Settings → Privacy & security → Microphone** (Windows). If there's no microphone, or another program is using it, the message says so.
- **A Mac with an Intel chip:** the button explains how to use macOS dictation (press **Fn** twice). Coodoo downloads nothing there.
- **No text appears:** if the recording was silent or very short (under a third of a second), Coodoo doesn't turn it into text. That way you don't get made-up sentences. Speak a little closer to the microphone and try again.

## From idea to goal

You always make new goals here, in the chat. Say what you want or brainstorm about it. Once the idea is clear, the chat suggests a goal: a **Proposed goal** card with a title and a worked-out description, with requirements and when it's done.

Click **Add as goal** and the goal is in the queue, along with the screenshots you sent in the chat. The card then shows **In the queue**.

> **Tip:** Feel free to ask: *"Make this a goal"*. Or: *"Split this into three smaller goals"*.

When a command has to run (such as `npm run db:migrate`), you see a card with **Let Coodoo do this**; see [Commands](Commands).
