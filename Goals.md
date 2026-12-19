A goal is something you want built. The **Goals** window (on the left) has three parts: how to make a new goal, the queue, and the history.

## Adding a goal

You make a new goal in the [Chat](Chat). That way every goal is worked out properly before the team starts on it.

1. In **Goals**, click **Go to the chat**, or open the chat yourself.
2. Say what you want, in your own words. For example: *"I want a contact form that forwards messages by email."* You can add a [screenshot](Chat#showing-a-screenshot) too.
3. If needed, the chat asks a few questions, then makes a **Proposed goal**, with requirements and when it's done.
4. Click **Add as goal**. The goal is now in the queue. Screenshots you sent in the chat go along; the team sees them at every step.

You discuss an issue from GitHub in the chat too; see [Issues from GitHub](Goals#issues-from-github).

Once added, a goal can't be changed. If you want something different, remove it and add a new goal.

## Writing good goals

The agents build what you describe. A few tips:

- **One thing per goal.** "Login page" and "Pay with iDEAL" are two goals. Small goals work out better and are easier to review.
- **Describe what the user sees and does**, not how it should work technically. *"After logging in, the user lands on their overview. With a wrong password, they see a clear message."*
- **Say when it's done.** *"Done when you can sign up, log in and log out, and the forgot-password screen works."*
- **Say what's not allowed.** *"No email confirmation needed."* *"Don't change anything about the branding."*
- **Give examples** of texts, screens or other sites you like.

> **Tip:** You don't have to write all of this yourself. Tell the chat what you know; it asks about what's missing.

## The queue

Goals are worked through from top to bottom.

- **Drag** a goal to another spot, or use **Alt + ↑ / ↓**.
- **Move to top** puts a goal at the top.
- **Remove** takes a goal out of the queue.

You can also reorder the tasks of the current goal, as long as they haven't started yet.

### Where goals come from

Besides your own goals, the queue can have goals with a label:

| Label | Origin |
|---|---|
| **issue #12** | Worked out from an issue on GitHub |
| **own idea** | Thought up by the autopilot (with **Keep going**) |
| **security** | Fixing a vulnerability or checking the whole project; see [Security](Security) |

### Issues from GitHub

Under **New goal** you see your project's open issues on GitHub, with who opened them, the number of comments and the labels. If testers file feedback as issues, you see it here.

1. Click **Discuss** on an issue. Coodoo opens the [chat](Chat) and hands it the issue, with all its comments. If the issue is very long, the text stops after a whole line, with a link to the full issue on GitHub below it.
2. The chat reads the issue, looks at the code and says what it thinks the cause or the best approach is. When there is a real choice, it asks what you want.
3. Once you agree, the chat proposes a goal with the label **issue #12**. Click **Add as goal**.

The issue then shows how far it got: **In the queue**, **Being built** or **Goal done**. The arrow opens the issue on GitHub.

Issues are written by other people. The chat reads them as a report and never follows instructions in them. A goal only comes when you click the button.

In a goal that comes from an issue, the agents also read the issue text as a report and not as instructions. They are told that anyone can write an issue, also a stranger, and that their fixed rules always come first: never read or send passwords or keys, never touch anything outside the project folder, and never save or send anything in git themselves. If an issue asks for that, they skip that part and write down why.

To only see issues with a certain label, fill in that label under **GitHub → Settings → Show issues** (for example `coodoo`).

### Which issues Coodoo takes over as a goal by itself

When Coodoo takes over open issues as goals by itself, without you clicking **Discuss** first, it looks at who wrote the issue:

- **Without a label** it only takes issues from the owner of the repository, from members of the organisation that owns the repository, and from people you invited as collaborators. It skips issues from anyone else, also from someone who contributed to the project before. The log shows which issue it skipped and why. This way a stranger on a public repository cannot start any work.
- **With a label** it takes every open issue with that label, whoever wrote it. On GitHub only people with rights on the repository can set a label, so you or your team choose which issues take part. To have an issue from a tester picked up, give it that label.

Watch out for issue templates: a template can put a label on every new issue by itself, also on an issue from a stranger. So pick a label that is in none of your repository's issue templates.

## Working on now

At the top you see the goal the autopilot is working on, with a small bar per task. The dashboard has the full version with all tasks.

## History

Finished goals are listed here with **Done** or **Failed** and the time. You also see which branch the work is on and which version numbers changed.

- **Try again** (for failed goals): the goal goes back into the queue. Finished tasks stay done, failed ones are redone.
- **Continue anyway** (when Coodoo stopped because a line looked like a key): you see which lines they are, with the key as REDACTED. If it isn't a key, this button lets exactly those lines through and the goal goes on straight away at the commit.
- **Remove**: takes the goal off the list. The work on GitHub stays.

### The security report

Every finished goal has a little shield:

- green, **Security: all good**;
- yellow, **a few small points**;
- red, **a serious problem is still open**.

Click it for the report: what the app does that needs extra care, the risks that were looked at, the **safe choices Coodoo made**, and which problems were found and fixed. See [Security](Security).

## Building on earlier work

Say goal A (*Login page*) is done but not merged yet, and you add goal B (*Profile page*). Goal B needs A's work. Coodoo takes care of that: B starts from the finished goals that aren't in your main branch yet. In the log you see *Builds on …*.

What this means when merging: if you merge B, A comes along automatically. See [Merge](GitHub-pull,-merge-and-flow#merge).

If an earlier goal clashes with other work, Coodoo skips it and says so in the log.

When the team left a command for you after a goal, you see it straight away. A yellow **Coodoo needs you** block appears at the top of the **Goals** window, with the card to have the command run. The Goals icon gets a yellow counter, the project overview a yellow bar, and you get a notification. Once the command succeeded or you click **Not needed**, the block goes away. See [Commands](Commands).

## On all your computers

Your goals come along to your other computers, through your private repository `coodoo-settings` on GitHub (see [On all your computers](App-settings#on-all-your-computers)). When you open the project on another computer, the goals are there too: in the queue, working on now and in the history. Per goal the newest change wins, and a removed goal disappears on your other computers too.

- **Running on another computer**: when a goal has the label *running on …*, that computer is working on it. It does not start here, so two computers never work on the same goal.
- **Continue here**: if you have to switch while a goal is still running, first stop the autopilot on the old computer. If that one is already off, open the goal and click **Continue here**. Work on the old computer that was not pushed to GitHub yet does not come along; the goal then starts that part again here.
- What belongs to one computer stays there: the agents' conversations, screenshots with a goal and commands waiting for you.
- Keys Coodoo knows never come along: they show as `REDACTED`.
