Coodoo works with two AI developers: **Claude Code** (from Anthropic) and **Codex** (from OpenAI). Together they fill four roles. In the **Team** window (on the right) you decide who does what.

## The roles

| Role | What it does | Default |
|---|---|---|
| **Development** (primary) | Tech, plan and code | Claude |
| **Research** (secondary) | Researches the codebase and the web | Codex |
| **Design** | Only UI/UX and icons, no tech | Claude |
| **Code review** | Approves or rejects every task | Codex |

Click Claude or Codex for each role. With **Swap primary and secondary** you switch the developer and the researcher around.

> **Tip:** Make the developer and the reviewer different agents. Two different AIs spot more mistakes than one checking its own work. Coodoo warns you if you pick the same one.

The roles are locked while the autopilot is running.

## Agent cards

For each agent you see:

- **Status**: what it's doing right now (thinking, reading, editing, running commands, searching, compacting);
- **Version**, and a notice if there's a newer version; see [Updates](App-settings#updates);
- **Input** and **Output**: the tokens for this project;
- **Cost**: roughly what the work cost; see [Statistics](Statistics-and-usage);
- **Context**: how full the agent's memory was at the last step;
- **Helper agents**: the tokens of its helper agents, apart from its own (only when it used them).

### Context and compacting

An AI can only keep a limited amount of text in view at once: the **context window**. When it fills up, the agent summarizes its conversation (**compacting**) so it can keep going. The card shows how often that happened and when it last happened. You set how big the window is and when compacting happens under [Settings → Context](App-settings#context).

## Helper agents

When **researching** and during **code review**, Claude may start helper agents. A helper agent gets one question, for example "where is the login code", looks up the answer and returns only that answer. That keeps Claude's own memory free for the real work, and lets it have a few things looked up at the same time.

Helper agents have fixed limits:

- They **only read**: they can't change files or run commands.
- They run on a **lighter model**, so they use little of your subscription.
- **At most 3 at the same time and 10 per step.** If Claude asks for more, Coodoo refuses and Claude does it itself.
- A helper agent **can't start helper agents** of its own.
- There are no helper agents for **development** and **design**: two agents changing the same files at the same time get in each other's way. Codex doesn't use helper agents.

During a step, the agent card shows which helper agents are running, what they're doing now and how many of the 10 have been used. In the **Run** window they appear indented under the agent: when they started, when they finished and their answer. A refused helper agent is there too, with the reason.

If you don't want helper agents, switch them off under **Settings → Agents → Helper agents**.

## Model and effort

Under **Settings → Agents** you choose for each agent:

- **Model**: **Default (as set in the CLI)**, a model from the list, or **Custom…** with your own model ID.
- **Effort**: **Default**, **Minimal**, **Low**, **Medium**, **High**, **Extra high**, **Max** or **Ultra**. More effort gives better solutions but takes longer and uses more. A dot marks the model's default. If a model can't handle a level, Coodoo uses the next lower one.

## Subscriptions

Coodoo uses the subscriptions you're signed in with at Claude and Codex. How much of them you've used is shown at the top under usage; see [Usage of your subscriptions](Statistics-and-usage#usage-of-your-subscriptions).
