How long did the work take, how many tokens did the agents use, and what did it cost? You can see that on the **Statistics** page. At the top of the app you can also see how much of your subscriptions you've used.

## The Statistics page

Pick the period at the top: **7 days**, **30 days** (default) or **All**. Use the toggle to choose whether the charts show cost, tokens or time.

### Totals

| Number | Meaning |
|---|---|
| **Time** | How long the agents were working |
| **Agent time** | The time of all steps added up |
| **Tokens** | Input (with the part from the cache) and output |
| **Cost** | What the work cost; see below |
| **Steps** | How many times an agent went to work |
| **Goals** and **Tasks** | How many are done and how many failed, and how long a task takes on average |

### Breakdowns

- **Per day**: a chart over the period;
- **Per agent**: Claude versus Codex;
- **Per role**: development, research, design, review;
- **Per goal**: click a goal to see its steps;
- **Longest steps** and **Failed steps**;
- **Preparation** (research, design, plan) and **Merging and delivering**.

## How the cost is calculated

- **Claude**: Claude Code reports what each step cost. Coodoo adds that up.
- **Codex**: Codex only reports tokens. Coodoo estimates the cost using OpenAI's API prices (fetched from a public price list, at most once a day, with a built-in list as a backup). That's why there's a **≈** in front. Coodoo skips a price that is not a valid number or is below zero; that model then uses the built-in list.

> **Note:** If you use a subscription (Claude Pro/Max or ChatGPT Plus/Pro), you don't pay per token. The cost shows what the same work would have cost through the API. Handy for comparing, but it's not a bill.

The data is in `.coodoo/logs/steps.jsonl` in your project.

### On all your computers

If you work on the same project on more than one computer, the Statistics page counts the work of all of them. Each computer puts its own steps in your private repository [coodoo-settings](App-settings#on-all-your-computers), one file per month, and fetches those of the other computers. That way nothing is counted twice. It happens together with your settings, every five minutes or with **Sync now**. Keys and tokens never go along: Coodoo makes them unreadable before anything leaves.

**When something goes wrong**

- If one project fails, the other projects still go ahead. What worked is not sent again next time. A short notice appears at [On all your computers](App-settings#on-all-your-computers) in the settings, without keys or tokens. It goes away after a round that worked.
- If Coodoo can't read a vault on this computer, it doesn't know which keys to take out. It then sends no statistics that round and tells you so.
- Coodoo skips a broken or empty line from another computer; the rest still counts.

## Usage of your subscriptions

At the top of the app, next to the status, there are two small bars per agent:

- **5h**: the 5-hour block. Claude and Codex limit how much you can use within five hours.
- **7d**: your usage this week.

Click them for **Usage of your subscriptions**. For each agent you see **5-hour block** and **This week**, with the percentage used, the **Reset** (hover over it for how long it still takes), and when it was checked. **Check again now** fetches the latest numbers.

Coodoo checks shortly after starting, every five minutes, and after every autopilot step.

### The pace

Every bar has a **line**: where your usage would be now if you spread it evenly over the block or the week. A week has 7 days, so about 14% belongs to each day. Halfway through the week, the line is at 50%.

- Is your usage **under the line**, then you'll make it through the week. The bar is blue, and the overview says **Under pace**. Hover over that label for the forecast, for example *23% expected now. At this speed you end at 41%*.
- Is it **above**, the bar turns orange, the line red, and it says **Above pace**, with in the tooltip where you end up at this speed or when it is full.

### Stay within the pace

In **Usage of your subscriptions** you choose **per agent**, at **Within pace**, for **5h** (the 5-hour block), **7d** (the week), or both. That way you can turn it on for Codex and leave it off for Claude. If your subscription has no 5-hour block, you only see **7d**. When an agent it is on for, and that your project uses, goes above the line, the autopilot pauses. The step in progress continues where it was on resume. As soon as usage is back under the line (the line moves along with time), or the block or week starts over, the autopilot goes on by itself. The project's dashboard tells you why it paused. The setting goes to your other computers through `coodoo-settings`.

### Using a reset

Sometimes Codex or Claude gives you a **reset**: it refills your allowance in one go.

**Codex.** You see how many resets you have and when the first one expires. Click **Use**; Coodoo then asks whether you are sure. You don't get a used reset back, and your week may start over on another day afterwards.

Coodoo refuses a reset you don't need:

- as long as every limit of your subscription is under 80% (with only a weekly limit, only the week counts);
- when the full block starts over by itself within half an hour, or the full week within 6 hours.

Right before using it, Coodoo fetches your usage once more. The autopilot and the agents never use a reset themselves.

**Claude.** Coodoo can't fetch the number of resets from Claude yet. **Open** takes you to the page on claude.ai where you see and use them.

> **Tip:** If an agent hits its limit, the autopilot waits or lets the other agent take over (with **Fallback**). See [Autopilot](The-autopilot#when-an-agent-gets-stuck).
