The agents work on your code on their own. Failsafes are hard limits that Coodoo always enforces, no matter what an agent tries or what a goal says. They are always on and can't be turned off.

You'll find them under **Settings → Failsafes**, under **Always on**.

## The rules

| Rule | What it means |
|---|---|
| **Never delete a repository** | Coodoo can't delete, archive, transfer or make public a repository, not even when a goal or you yourself ask for it. A goal for code in your app that works with repositories or issues (for example an API that archives issues) is fine |
| **Only GitHub actions that are allowed in advance** | Reading, creating a repository, opening, updating and merging a pull request (only for a protected branch or a step in the [flow](GitHub-pull,-merge-and-flow)), putting Coodoo’s own flow rules and flow file (`.coodoo/flow.json`, only on the flow's first branch) on GitHub when you ask, turning on and updating your website on [GitHub Pages](GitHub-pull,-merge-and-flow#github-pages) (only how it is built and from which branch, plus Coodoo’s own build file on the first branch), [switching Dependabot alerts and security updates on](Dashboard) (never off), updating your settings, your [statistics](Statistics-and-usage) and the encrypted [shared vault](Project-vault#on-more-computers) in your own private repository [coodoo-settings](App-settings#on-all-your-computers) (only Coodoo's own files, and for the repository itself only: making it private again), and creating a release from the Release page. Every other write action on GitHub is refused. A file that is already in a release is never replaced |
| **Never rewrite pushed history** | No force push and no push that deletes a branch or tag on GitHub. Exceptions: Coodoo cleans up its own `coodoo/` branches when they are fully contained in another branch, and you can delete a branch yourself on the GitHub page. Never main, master or the default branch |
| **No destructive git commands** | Never `git reset --hard`, `git clean`, `filter-branch`, `branch -D` or `tag -d`, and no removing remotes |
| **No committing mass deletions** | If an agent deletes many files at once, Coodoo puts them back and stops the goal instead of committing the deletion |
| **Agents can't use your GitHub login** | Claude Code and Codex get no token, no git credentials and no `gh` login. Only Coodoo itself talks to GitHub |
| **Agents can't use Firebase or Google Cloud** | Even if you signed in to Firebase or Google Cloud in a terminal yourself, Claude Code and Codex don't see that login. The Firebase tool and `gcloud` are switched off for Claude Code. Coodoo's own [Firebase sign-in](Your-app's-settings#linking-firebase) never goes to an agent |
| **Agents on the phone only in your app** | Agents only operate the virtual phone by default. Your own phone only when you switch it on in the [Phone panel](Phone#coodoo-looks-along-on-the-phone). Even then they only tap inside the app you're building, and they never type a key from the vault |
| **Nothing thrown away or put live in n8n** | Through the [n8n MCP server](Plugins-and-MCP#linking-n8n), agents only build, test and change workflows you switch on for MCP in n8n. Archiving, deleting, and putting a workflow or agent live or stopping it, you do yourself in n8n |
| **No GitHub workflows without your permission** | If an agent creates or changes a file in `.github/workflows` or `.github/actions`, Coodoo puts it back and doesn't commit it; the rest of the work is committed. If you want agents to make workflows, switch on **Agents may create GitHub workflows** in the project's [Autopilot settings](Autopilot-settings) |
| **Admin keys only when you start the app** | Your app only gets a key with admin rights, such as a Firebase service account, when you click **Start app**. It doesn't go along when the team looks at your app, runs a command or builds for the phone |
| **Never commit or push a key** | If a commit contains a key from the project vault, an MCP secret or your GitHub token (even encrypted or encoded), or a Firebase config with a key or a private key (such as a service account), Coodoo doesn't commit or push anything. On the goal you see, line by line, the file, the line number, the name in the vault and the line with REDACTED. If it isn't a key, you let those lines through with **Continue anyway**. A short value only counts when it stands on its own: `max-uploads` is not a key, even if `uploads` is in your vault |
| **Vault values stay in Coodoo** | Keys from the [Project vault](Project-vault) never show up again in a window, an instruction to an agent or a log; wherever they would appear, it says `REDACTED` |
| **Work follows the project's flow** | When a project has a [flow](GitHub-pull,-merge-and-flow), Coodoo only pushes to the first branch. A later branch only gets work from the branch before it (with **Promote**), or from the branch after it (with **Back-merge**) |
| **At Cloudflare, only Coodoo’s own records** | With your [Cloudflare account](Starting-your-app), Coodoo only makes a tunnel per project, sets it up and puts a DNS record on it. It only ever removes DNS records it made itself: with Coodoo’s label, on Coodoo’s own list and pointing to that project’s tunnel. Your other DNS records and tunnels are never touched |
| **Local folder only to the trash** | Deleting a project never removes anything from GitHub. The local folder only goes to the trash, and only when all the work is on GitHub |

On top of that, the agents work in a **sandbox**: they can only write in your project's folder. You'll see this under **Autopilot settings → Sandboxing**. On Windows this sandbox for Claude Code's commands does not exist (Claude Code cannot do that there); the other limits and all the failsafes above still apply.

## When a failsafe steps in

- You get a **Coodoo-failsafe** notification saying what was blocked.
- The action shows up in the **Blocked actions** list under **Settings → Failsafes**.
- The agent is told it isn't allowed and looks for another way.

> **Note:** A failsafe that steps in often can mean a goal asks for something that can't be done safely. Read the goal again.
