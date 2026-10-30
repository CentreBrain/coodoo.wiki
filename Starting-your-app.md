Want to see for yourself what the team built? Coodoo starts your app with one click.

## Starting

Click **Start app** at the top, or open the **App** panel (bottom). The button shows what is happening:

| Button | Meaning |
|---|---|
| **Start app** | Ready to start |
| **Installing…** | Coodoo first installs the parts your app needs |
| **App starting…** | The app is starting up |
| **App running** | The app works; click to open the panel |

A website opens with **Open in your browser**. A desktop app opens by itself in its own window.

In the **App** panel you also see what the app prints while it runs (the output). There are also **Stop** and **Restart**. When you quit Coodoo, your app stops too.

## How does Coodoo know how your app starts?

Every project starts differently. Coodoo figures it out in this order:

1. The **Start command** you filled in yourself in the **App** panel;
2. what the team wrote down in `.coodoo/run.json`;
3. what the project itself says: the scripts in `package.json`, or a Django, Rust or Go project.

You see what Coodoo found as **Automatic: npm run dev** (for example).

### Let the agent figure it out

Coodoo found nothing, or got it wrong? Click **Let Claude find out** (or Codex). The agent reads your project and suggests a start command, which you see under **Found:**.

### Setting it yourself

If you know it, fill in the command under **Start command**, for example `npm run dev`. Leave the field empty to let Coodoo decide again.

## Is something missing?

If your app needs Node.js, Python or Java and it isn't on your computer, you'll see that under [Requirements](Requirements). Coodoo installs it with one click.

If your app is missing a setting or key (an `.env` file), you see it here with the **Fill in** button; see [Your app's settings](Your-app's-settings).

If your app needs something once before its first start (such as setting up the database), the agent finds that too and you see a **Let Coodoo do this** button; see [Commands](Commands).
