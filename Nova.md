Nova is Coodoo's voice assistant. You talk to her, she talks back and does things in your project. She's warm but brief: she only says what's needed. Say "Start the autopilot" and she answers "Started." Everything runs on your own computer: your voice and your project don't go onto the internet. Nova is a preview.

## Turning it on

1. Open a project and click the sound-wave icon at the top.
2. The first time, Coodoo fetches a speech model and a small language model, about 2.8 GB together. Click **Download**.
3. Click **Start**. A chime tells you Nova is listening. The first time, your computer asks whether Coodoo may use the microphone.

Nova only reacts when you start with **"Hey Nova"**, for example "Hey Nova, start the autopilot". Anything else you say, she leaves alone. If you just say "Hey Nova", a chime sounds and she listens for your command for eight seconds. When she has heard your command, there's a soft tick. Click **Stop** to turn her off.

## What you can say

| You say for example | Nova does |
|---|---|
| "Hey Nova, how are things going?" | Tells you whether the autopilot runs, what the team works on, what's in the queue and what failed |
| "Add a goal: a contact form with a captcha" | Puts the goal at the end of the queue |
| "Start the autopilot", "Pause", "Stop" | Starts, pauses or stops the autopilot |
| "Why did the recipes goal fail?" | Tells you the reason |
| "Try the recipes goal again" | Puts the failed goal back in the queue |

Nova puts one goal in the queue per request. Want more? Name them one at a time. For "try again", the name has to fit one failed goal; if more fit, she asks which goal you mean. If the autopilot is already stopped or paused, she says so.

What she did is shown with a check mark under her answer. If a goal finishes or fails while Nova is on, she tells you by herself.

Nova can't merge, release, remove goals or overrule security findings. You do that yourself on the screen, so a misheard word can't break anything.

## Interrupting

Without headphones, the microphone hears Nova through your speakers. So she doesn't listen while she talks, and for a moment after. To make her stop, click **Quiet**.

With headphones you can interrupt her by talking over her: turn on **Interrupt by talking over her** in the panel. She then stops and listens.

## Her voice

Nova has a sound of her own. Coodoo records your computer's voice and gives it Nova's colour: a little higher, clear and a little digital. That way she sounds recognisably like Nova, whatever voice your computer has. Click **Voice and form of address** in the panel to set:

- **Voice**: one of the voices on your computer in Coodoo's language. With **Automatic**, Nova picks the best there is;
- **Pitch** and **Speed**;
- **Your name (for Nova)**: she then calls you by your name now and then. Empty is fine too;
- **Nova sound**: off, and you hear your computer's plain voice.

**Play sample** lets you hear how it sounds, and **Default** puts everything back.

On a Mac you can download a better voice. Go to **System Settings → Accessibility → Spoken Content** (called **Read & Speak** on newer versions), then **System voice → Manage Voices**, and pick a voice marked **(Premium)** or **(Enhanced)**. Nova then picks it by herself.

## A human voice with ElevenLabs

If you want Nova to sound truly human, link **ElevenLabs** in **Settings → ElevenLabs**:

1. Make an account at ElevenLabs and log in. The free credit is enough to try it.
2. Click **Developers** on the left, open the **API Keys** tab and click **Create API key**.
3. Under permissions, set **Text to Speech** to **Access** and **Voices** to **Read**.
4. Copy the key and paste it into Coodoo. Click **Link**.
5. Pick a voice. **Listen** lets you hear it first. The first time, Coodoo picks a woman's voice by itself.

The key is kept encrypted in Coodoo's vault and goes along to your other computers. You can't view it again, and logs show **REDACTED**. Only the text Nova speaks goes to ElevenLabs; what you say and your project stay on your computer.

Under **Model**, choose between **Flash** (fastest and half the price) and **Multilingual** (a little more natural still). You pay ElevenLabs per character; an answer from Nova is about 100 characters. If your credit runs out or you're offline, Nova talks with your computer's voice and the panel says why.

**When something goes wrong**

If ElevenLabs doesn't work, Nova never goes silent: she talks with your computer's voice and the panel says why in one sentence. Your key is never in that sentence.

- **Your credit has run out:** Nova uses your computer's voice until you have credit again. Buy credit at ElevenLabs, or turn **Nova uses ElevenLabs** off for a while.
- **You're offline, or ElevenLabs doesn't answer:** after 15 seconds without an answer, Nova talks with your computer's voice. As soon as ElevenLabs can be reached again, she sounds the way you chose.
- **ElevenLabs doesn't accept the key:** the key was deleted or has expired. Make a new one at ElevenLabs (see the steps above) and link again. If the key is missing a permission, the message says which.
- **The voice no longer exists:** you deleted it at ElevenLabs. Pick another voice under **Settings → ElevenLabs**.
- **ElevenLabs is getting too many requests:** wait a moment and try again.

## Good to know

- Nova works best on a Mac with an Apple chip. On a Windows PC without a good graphics card she thinks more slowly. On a Mac with an Intel chip, hearing doesn't work.
- Before the download, Coodoo checks there is enough room on your disk. If nothing comes in for a minute, the download stops; click **Download** again later. A half download is removed.
- The language model takes memory. If you haven't said anything to Nova for ten minutes, Coodoo frees that memory again.
- Nova is a small model. Say clearly what you want; she says out loud what she does, so you can correct her right away.
