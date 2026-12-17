Sometimes a command has to run in your project, such as `npm run db:migrate` or `npm install`. You never need to type it into a terminal: Coodoo does it for you.

## Where you see them

A command shows up as a card with a short explanation and the **Let Coodoo do this** button:

- in the [Chat](Chat), when the agent suggests running something;
- at the top of the [Goals](Goals) window, under **Coodoo needs you**, when the team left something ready for you after a goal (for example after you fill in a key);
- in the [App](Starting-your-app) panel, when your app needs something once before its first start.

## Running it

1. Read what the command does. With `npm run …` you also see what that script runs.
2. Click **Let Coodoo do this**. You see the output live; **Stop** cancels it.
3. **Done** or **Failed** appears at the top of the card. If it failed, click **Ask what went wrong**: the chat gets the error and explains what you can do.

Coodoo uses the Node, Python or Java it installed for this project (see [Requirements](Requirements)), and the keys from [Your app's settings](Your-app's-settings).


## Several commands from the team

When two or more commands wait under **Coodoo needs you**, a light agent looks them over first. It only reads in your project and changes nothing.

- **In order, numbered.** The commands are in the order they must run, for example installing first and then updating the database. Each one says why in one sentence.
- **Run all** runs them one by one, in that order. If one fails, Coodoo stops there and shows which one it was. The commands after it don't run then.
- **Probably not needed any more.** Commands that were already done, are duplicates or became unnecessary through later work are listed apart at the bottom, with the reason. They only go away when you click **Skip** or **Skip all**: the agent can be wrong. Unless the agent explicitly marks a command as unnecessary, it stays with the commands that are needed.
- When a new command comes in, Coodoo looks the list over again. With **Look again** you do that yourself.

## When the work waits for a command

The team says for each command whether the next work has to wait for it, such as a database migration that later goals build on. Such a command shows **Work waits for this**.

- The autopilot then **pauses** after that goal, and you get a notification, also on your phone with [Remote control](Remote-control).
- Once you run the command or click **Not needed**, **the autopilot carries on by itself**.
- Want to go on without the command first? Click **Start**. The autopilot only pauses again at a next command the work waits for.

Other commands don't hold the autopilot up: they stay ready until you have time.

## What Coodoo won't run

Coodoo checks every command first. It only runs developer tools (such as npm, npx, pnpm, yarn, pip, python or cargo) and refuses:

- several commands chained together, or characters like `|`, `;`, `>` and `$`;
- `sudo` and anything outside your project;
- installing or configuring something for your whole computer (`-g`, `yarn global`, `cargo install`, `go install`);
- publishing or logging in (`npm publish`, `npm login`);
- tools that aren't in your project yet: `npx` doesn't fetch anything loose from the internet, and `npm init <name>`, `create`, `dlx` and `go run <module>@<version>` are refused;
- installing a package from a web address, a git repository or a registry other than the normal one;
- code written straight on the command line (`node -e`, `python -c`, `php -r`);
- a server or debugger that other computers on your network can reach (`python -m http.server` without `--bind 127.0.0.1`).

Abbreviations count too: to Coodoo, `npm pub` is the same as `npm publish`.

If a command is refused, you see why. Nothing runs unless you click, and not while the autopilot is working.
