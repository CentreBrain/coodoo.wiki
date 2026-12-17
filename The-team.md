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

When **researching** and during **code review**, Claude may start helper agents. A helper agent gets one task and returns only the answer, which keeps Claude's own memory free for the real work. There are two kinds, each on the model that suits the work. This is the standard:

| Kind | Model | For | When |
|---|---|---|---|
| **Explorer** | Haiku, the lightest and cheapest | Looking things up: "where is the login code", "which files use this" | Research and review |
| **Checker** | One step lighter than Claude itself, at most Sonnet | Thinking over one bounded piece: "is this query safe", "which edge cases does this function miss" | Review only |

Claude always starts with an explorer. A checker only comes in for what really needs thinking over, or when an explorer wasn't sure. A helper is never stronger than Claude itself: if Claude runs on Sonnet, the checker becomes Haiku.

Helper agents have fixed limits:

- They **only read**: they can't change files or run commands.
- **Explorers:** at most 3 at the same time and 10 per step. **Checkers:** at most 1 at the same time and 3 per step. If Claude asks for more, Coodoo refuses and Claude does it itself.
- Only Coodoo's two kinds may start. A helper agent **can't start helper agents** of its own.
- Coodoo chooses the **model** of a helper agent (or you do, see below). If Claude asks for another model for a helper agent, Coodoo refuses that helper agent.
- If Claude lets a helper agent keep working in the background, it counts toward **at the same time** until it has really finished.
- If Coodoo can't read Claude's request for a helper agent, Coodoo refuses that helper agent.
- By default there are no helper agents for **development** and **design**.

During a step, the agent card shows which helper agents are running, with their kind and model, what they're doing now, and how many of each kind have been used. In the **Run** window they appear indented under the agent: when they started, when they finished and their answer. A refused helper agent is there too, with the reason.

### Setting it yourself

Under **Settings → Agents → Helper agents** you adjust the standard. For each kind you choose:

- the **model**: **Automatic** (the rule above), **Haiku**, **Sonnet** or **Opus**. A stronger model gives better answers, but uses more of your subscription;
- how many may run **at the same time** (1 to 5) and how many **per step** (1 to 20);
- for which **roles** they may run: research, review, development and design. If you switch all roles off, that kind is off. Helper agents only read, so even during development they don't get in the builder's way.

The **Helper agents** switch turns them off entirely; Claude then does everything itself. **Restore the standard** puts everything back as above.

### Helper agents with Codex

At the top of the block you choose **Claude Code** or **Codex**: each has its own settings, with the same standard. Codex has four kinds of models, from heavy to light: **Astra**, **Sol**, **Terra** and **Luna**. **Automatic** puts an explorer on Luna and a checker one step lighter than Codex itself. If there's no model of that kind, Coodoo picks a lighter one, never one heavier than Codex's own. If there's no suitable model (for example because the list of models hasn't loaded yet), that kind of helper agent is off in that step. So a helper agent never ends up on Codex's heavy model by itself.

Codex has helper agents of its own and switches them on by default, on its own heavy model. Coodoo switches them off in every step where you didn't choose helper agents. Coodoo writes its helper agents as files in the project's own Codex folder and removes its old files there. Files that aren't Coodoo's stay.

With Codex, Coodoo can enforce less than with Claude:

- there's no maximum **per step**;
- **At the same time** counts all kinds together;
- a helper agent has the same rights as the step. Coodoo asks it to only read, but can't stop it if it changes something anyway;
- Coodoo can't refuse Codex's built-in helper agents. Codex is told to use only Coodoo's.

In the Team panel and the **Run** window you also see Codex's helper agents, with their kind, their answer and their tokens.

## Model and effort

Under **Settings → Agents** you choose for each agent:

- **Model**: **Default (as set in the CLI)**, a model from the list, or **Custom…** with your own model ID.
- **Effort**: **Default**, **Minimal**, **Low**, **Medium**, **High**, **Extra high**, **Max** or **Ultra**. More effort gives better solutions but takes longer and uses more. A dot marks the model's default. If a model can't handle a level, Coodoo uses the next lower one.

## Subscriptions

Coodoo uses the subscriptions you're signed in with at Claude and Codex. How much of them you've used is shown at the top under usage; see [Usage of your subscriptions](Statistics-and-usage#usage-of-your-subscriptions).
