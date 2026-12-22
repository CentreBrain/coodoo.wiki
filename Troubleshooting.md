The most common questions and problems, and what you can do about them.

## Claude Code or Codex isn't found

1. Check that the program is installed. Open a terminal and type `claude --version` or `codex --version`.
2. In **Settings → Agents**, click **Search again**.
3. If that doesn't work, fill in the **Path to CLI** under **Advanced**.

Coodoo also works with just one agent; it then does all the roles.

## The play button does nothing

The autopilot only starts when there's a goal in the queue. Make a goal in the [Chat](Chat), or turn on **Keep going** so the team comes up with a goal itself.

## A goal failed

1. Open **Goals → History** and read the reason.
2. Look in the **Run** panel to see what happened. Filter on **Problems** to see only the errors.
3. Click **Try again**. Tasks that were finished stay done.
   If it says **Stopped: seems to contain a key**, look at the lines in the yellow box. If it isn't a key, click **Continue anyway**.
4. If it fails again, make the goal smaller or clearer. See [Writing good goals](Goals#writing-good-goals).

## An agent has hit its limit

You can see this in the usage at the top. Coodoo then waits, or lets the other agent take over if **Fallback** is on. Click the usage to see when the limit resets. See [Usage of your subscriptions](Statistics-and-usage#usage-of-your-subscriptions).

## Codex's filter stops a step

OpenAI and Anthropic automatically check what goes to their models. Such a filter is sometimes wrong, for example when reviewing code for signing in or security. Nothing is wrong with your project then.

- If the review had already written down its verdict, Coodoo uses that.
- Otherwise Coodoo tries again in a new conversation.
- If the filter refuses twice, the other agent takes over the step, if you allow that in [Autopilot settings](Autopilot-settings).

## A step takes a very long time

With big tasks, a step can take half an hour or longer. After the **Time limit per step** (default 45 minutes), Coodoo stops it and tries again. If you want to step in, use **Pause**.

## The app won't start with Start and check the app

- In the **App** panel, check which start command Coodoo uses. If it's wrong, click **Let Claude find out** or fill in the **Start command** yourself.
- Is a program missing? Check [Requirements](Requirements).
- Does your app need a database or keys? Put them in a `.env` file, or describe in a goal that the app should also be able to start without them.

## Pushing to GitHub doesn't work

- In **GitHub → Settings → Access on GitHub**, click **Check**. If a permission is missing, make a new token with **Create token** under **Accounts**.
- Has the token expired? Replace it under **Accounts → Replace token**. The message says which token it is: your own token, or an organization's (replace that one under **Accounts → GitHub → Organizations**).
- Is the branch protected? Then Coodoo opens a pull request itself when merging.

## GitHub asks to wait a moment

When Coodoo makes many requests in a short time, GitHub makes it wait. For reading, Coodoo waits at most a minute by itself and then tries once more. If it takes longer, or if it was something Coodoo puts on GitHub (a pull request, a merge, a release), you see **GitHub asks Coodoo to wait a moment (too many requests)** with the number of minutes. Coodoo never repeats such a write by itself, so nothing gets made twice. Wait those minutes and try again.

## Pull doesn't work

- **The autopilot is paused.** Click **Stop**, then **Pull** again. A paused autopilot can carry on by itself and would commit in the middle of the merge.
- **GitHub refuses your login.** Your token is missing, expired or revoked. Sign in again under **Accounts**.
- **No connection with GitHub.** Check your internet and try again.
- **A merge is still in progress.** The folder has a merge, rebase or cherry-pick that wasn't finished, or files with clashing lines. Finish that first.
- **A file can't be combined** (an image, or your own file git ignores, such as `.env`). The message names the file and nothing has changed. See [Pull](GitHub-pull,-merge-and-flow#pull).
- **Combining failed.** Your work is as it was after saving, also on the reserve branch `coodoo-reserve/…`. Anything that changed during the merge is under [Saved changes](GitHub-pull,-merge-and-flow#saved-changes).
- **Combined, but not pushed.** The work is here; the message says why the push didn't work. See [Pushing to GitHub doesn't work](Troubleshooting#pushing-to-github-doesn-t-work).

## Merging won't start

- Is the autopilot paused? Wait until it's done or stop it.
- Is there an open critical security problem? Have it fixed, or deliberately check **I understand the risk and want to merge anyway**.

## Your changes were set aside

When switching branches, merging or starting a goal, Coodoo sets uncommitted changes aside. After a merge it puts them back by itself, unless they touch files the merge also changed: then it leaves them, so nothing comes back half done or with clashing lines. The log says which branch they came from and where to find them. Nothing is gone.

1. Open **GitHub → Branches → Branches**. Below the list of branches is the **Saved changes** card.
2. Click **Restore**. If they come from another branch, click **Switch to {branch} and restore**; whatever you had open at that moment, Coodoo sets aside first.
3. If it clashes, Coodoo touches nothing and names the files. Click **Merge with the Chat**: the Chat suggests a goal that works them in by hand.

See [Saved changes](GitHub-pull,-merge-and-flow#saved-changes).

## A failsafe stepped in

Read the message and check **Settings → Failsafes → Blocked actions** to see what happened. Usually an agent tried something that can't be done safely; it then finds another way on its own. If it keeps happening, check whether the goal asks for something that isn't allowed. See [Failsafes](Failsafes).

## The autopilot had stopped when I came back

If your computer went to sleep, the autopilot pauses and picks up again by itself when the computer wakes up. If you paused it yourself, click **Resume**.

## The Explorer doesn't update by itself

The Explorer follows the changes in your project folder. If git or another program holds the folder for a moment, for example while switching branches, that following stops without a message. Open the project again: the list refreshes and Coodoo follows the folder again. The Explorer never shows folders like `.git` and `node_modules`, and no shortcuts to other folders either.

## English or Dutch

Switch languages under **Settings → General → Language**. Coodoo reloads the screen in the new language.

## Still stuck?

Search this documentation with the search box at the top left, or ask in the [Chat](Chat): *"Why is the build failing?"*. The chat can read your code and the team's logs.
