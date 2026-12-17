Coodoo does the work with two AI programs and GitHub. Below you'll find what needs to be on your computer and how to connect everything. You only have to do this once.

## In short

| What | What for | Required? |
|---|---|---|
| **Claude Code** (the CLI) | One of the two AI developers | At least one of the two |
| **Codex** (the CLI) | The other AI developer | At least one of the two |
| **A GitHub account** | This is where your code lives | Yes |
| **git** | Version control, used by Coodoo | Yes |
| **An account for Coodoo** | To use the app | Yes |

> **Tip:** Coodoo also works with just one of the two agents. That agent then does all the roles. With both you get the most out of it: one builds, the other reviews.

## Step 1: sign in

The first time you start Coodoo, you sign in with your **account**: your email address and password. If you use two-step verification, Coodoo then asks for the code from your authenticator app (or a recovery code). Coodoo never saves your password; only the sign-in itself is kept encrypted on this computer, so you don't have to sign in every time.

If signing in doesn't work, you see *Email address or password is not correct*. As long as you are not signed in, Coodoo shows only the sign-in screen. You can find your account later under **Settings → Account**.

### Working with AI

After signing in, Coodoo shows the **AI disclaimer** once. It says that AI can make mistakes, that you check what the team makes yourself, and that Coodoo and CentreBrain are not liable for those mistakes. Tick that you understand and click **I agree**. Without your agreement the team cannot start. You can read the text again under **Settings → General → AI**. If the text changes in substance, Coodoo asks for your agreement once more.

## Step 2: Claude Code and Codex

Coodoo looks for the programs in the usual places by itself. The dashboard shows right away whether they were found.

- Not found? Click **Install** on the dashboard, or **Install Claude Code** or **Install Codex** under **Settings → Agents**. Coodoo uses the official installer from Anthropic or OpenAI. You don't need an administrator password or a terminal. Afterwards Coodoo looks for the agent again by itself.
- Prefer to do it yourself? The command to paste into a terminal is shown under the button. Then click **Search again**.
- If the program is in an unusual place, fill in the **Path to CLI** under **Settings → Agents → Advanced**.

Coodoo looks for **Git** by itself too. On Windows Coodoo sets it up when it is missing: a portable Git from Git for Windows, in Coodoo's own folder and without an administrator password. On a Mac Coodoo opens Apple's window; click **Install** there. On Linux you install Git with the package manager, for example `sudo apt install git`.

**When something goes wrong**

- **No internet, or GitHub does not answer:** check your connection and click **Install** again later. Nothing was installed.
- **GitHub says the limit was reached:** GitHub only answers a limited number of questions per hour. The message says how long to wait.
- **The Git download is not right:** Coodoo compares every download with the checksum from Git for Windows. If it does not match, Coodoo deletes the download and installs nothing. If there is no checksum, Coodoo downloads nothing. Your old Git stays. Try again later.
- **The install took too long:** after 10 minutes Coodoo stops the installer, and everything it started. Try again, preferably on a faster connection.
- **Curl is missing (Mac and Linux):** the agents' installer needs the program curl, and Claude Code also needs bash. Install them with the package manager and click **Install** again.
- **PowerShell does not start (Windows):** Coodoo cannot run the installer then. Paste the command under the button into a terminal yourself, then click **Search again**.
- **What did the installer say?** For an agent, the last lines are under **What the installer said**. For Git the message is on the welcome screen: hold the mouse over the Git line. Coodoo takes tokens and passwords out, and your home folder shows as `~`, so you can share the text safely.
- Clicking twice does not start a second install: Coodoo waits for the one that is already running.

## Step 3: signing in to the agents

Click the person icon in the top right (**Accounts**).

1. Click **Sign in** next to Claude. Your browser opens; sign in with your Claude subscription.
2. If you see a code, paste it into **Paste the code from the browser here**.
3. Do the same for Codex with your ChatGPT account.

You can sign out in the same place with **Sign out**.

## Step 4: connecting GitHub

Coodoo works with a **fine-grained token** from GitHub: a key that can only do what Coodoo needs.

1. Go to **Accounts** and click **Create token** next to GitHub. GitHub opens with the right permissions already filled in.
2. Choose which repositories the token applies to and create it.
3. Copy the token, paste it into **Paste the token here** and click **Connect**.

The token is stored in your operating system's keychain, not in a file. The agents can never get to it. If the token is about to expire, you get a notice two weeks in advance; you replace it with **Replace token**.

> **About Administration:** the token also gets **Administration (read and write)**. Coodoo only uses it to put your [flow](GitHub-pull,-merge-and-flow)'s rules on GitHub and to [switch Dependabot on](Dashboard); the [failsafes](Failsafes) allow nothing else. The token itself could delete a repository with it, so never share it. Coodoo keeps it encrypted and the agents can't reach it. If you don't use a flow and switch Dependabot on yourself on GitHub, you can leave this permission out.

> **About Pages:** with **Pages (read and write)** Coodoo puts your project online as a website on [GitHub Pages](GitHub-pull,-merge-and-flow#github-pages) and updates it. If you don't use that, you can leave this permission out.

### Organizations

A fine-grained token covers one owner: your own account or one organization. If you also work on repositories of an organization (such as a company), give that organization its own token:

1. Go to **Accounts**. Under GitHub, at **Organizations**, click **Add organization**.
2. Fill in the organization's name and click **Create token**. GitHub opens with the organization as *Resource owner* and the permissions filled in. Choose **All repositories**.
3. Paste the token and click **Save**. Coodoo checks that the token reaches that organization's repositories.

From then on Coodoo picks the right token per repository by itself: for cloning, pushing, pull requests, the dashboard and releases. These tokens are also stored encrypted on your computer and never show up in logs.

## Checking that everything works

Open a project and go to the **GitHub** page, **Settings** tab. Under **Access on GitHub**, click **Check**. Coodoo tests whether it can read your repository, push, use pull requests and issues, and read Dependabot. If you see a checkmark everywhere, you're all set.

## Next

Continue with [Your first project](Your-first-project).
