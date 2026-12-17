On the **GitHub** page (button on the left) you manage everything around your code on GitHub. The page has five tabs: **Overview**, **Changes**, **Branches**, **Issues** and **GitHub Pages**. The GitHub settings open with the gear at the top right. Tabs and buttons use the words you also see on GitHub itself. Click such a word for an explanation, or look it up in the [glossary](Glossary). At **Explanation of GitHub terms** in the settings you choose **Beginner** (a short line under every button) or **Advanced** (only the word; the explanation appears when you hover over it).

## How Coodoo works with branches

A **branch** is a separate version of your code. Your main branch (usually `main`) is the version that's "done". Coodoo has each goal work on its own branch, like `coodoo/login-page-a1b2c3d4`. That way `main` stays clean until you decide the work can go in.

- Every task is committed and pushed right away, so nothing gets lost.
- Would you rather have Coodoo work directly on your main branch? Turn off **Own branch per goal** under **Settings**.

## Overview

Here you see at a glance where everything stands, and what you can do now.

- **The flow bar** at the top: this computer, then every branch of your [flow](GitHub-pull,-merge-and-flow#flow), such as development and main. Each step shows where it stands: **Up to date**, **3 commits waiting**, an open pull request, or work that went past the flow. The branch your project folder is on has a blue border.
- **Next step**: the most important thing to do, with one button. For example **Pull** when GitHub has newer work, **Commit & push** for your own changes, or **Promote to main** when work is ready. With nothing to do, it says **Everything is up to date**.
- **Recent commits**: the latest commits with their full description. Merges are hidden by default; turn on **Show merges** to see them. Click a commit to see what changed.

## Changes

Everything between this computer and GitHub.

- **Uncommitted changes**: files that were changed but not committed yet. Click a file to see the difference. The autopilot commits its own work itself; this is what you changed yourself.
Names with accents, spaces or quotes appear in that list exactly as in your project folder, for example `café.txt`. A renamed file appears once, under its new name; point at it to see `old name → new name`. For a new file you see its whole content as added.

### Commit & push

Did you change something yourself, for example with `npm update` in the [terminal](Terminal-and-servers)? Then the **Commit & push** block shows under **Uncommitted changes**. Coodoo suggests a description (such as *chore: update packages*); change it if you like and click **Commit & push**. Coodoo first checks that there are no keys in it, just like with its own commits.

- If you're on the first branch of your [flow](GitHub-pull,-merge-and-flow#flow) (or have no flow), the commit goes on that branch.
- On a later branch, such as main? Your flow allows nothing directly on it. Coodoo then puts your changes on the first branch (for example development) and switches your project folder to it. Then take them further with **Promote** on the **Branches** tab; Coodoo makes the pull request when needed.
- If your changes don't fit on that branch, because the same part changed there too, nothing changes, and Coodoo says what you can do.

### Pull

Do you work on more than one computer, for example a PC at home and a laptop? With **Pull** you bring in the work from your other computer, without your work on this computer being overwritten. The *behind* notice at the top of the page and the **Next step** on **Overview** also bring you here.

1. **What's new.** Coodoo checks GitHub and shows side by side what's new on GitHub and what's only on this computer. If the same file was changed on both computers, you see it right away.
2. **Agent checks it.** An agent reads both sides and tells you in plain words what's coming in, what's only here, and whether they clash: **Safe**, **Small chance of a clash** or **Watch out**. It changes nothing.
3. **Pull.** Coodoo first saves your work on this computer and puts it on a reserve branch (`coodoo-reserve/…`, on this computer only). Then the newest version is added. If the same lines were changed, an agent combines both versions. Tick **Then also push to GitHub** so your other computer gets your work from here as well.

Coodoo never throws work away: no overwriting, no forcing. If combining doesn't work, it puts everything back the way it was after saving, and the reserve branch stays. If anything else changed in the folder during the merge, it's kept separately under [Saved changes](GitHub-pull,-merge-and-flow#saved-changes).

What Coodoo doesn't combine by itself:

- **An image or other file that isn't text**, changed on both computers. Coodoo stops with a message naming the file, and nothing has changed. Choose which version stays: put it in the folder, commit it, then **Pull** again. You get your other computer's version from GitHub; your own version is also on the reserve branch.
- **A file deleted on one computer and changed on the other.** The changed version stays, so no work disappears. After the pull you see which files those are. If you don't want them, delete them yourself.
- **A file git ignores here** (for example your own `.env` with keys) while GitHub now has such a file too. Git would overwrite your own version without asking, so Coodoo stops and names the file. Move your own version somewhere else and try again.

If combining works but pushing doesn't (your token isn't allowed to push, the branch is protected, or something new arrived on GitHub in the meantime), the combined work stays here. You see why the push didn't work; push again afterwards.

Pull doesn't start while the autopilot is working or paused: a paused autopilot can carry on by itself (after sleep, or when the commands it waited for are done) and would then commit in the middle of the merge. Click **Stop** first. While Coodoo gets the newest version, the autopilot, switching branches, committing your own changes, merging and releasing wait too.

> **Tip:** on any computer, always start with **Pull** and finish with **Push**. That way you never work on an old version.

## Branches

Your flow, moving work between branches, and managing your branches. At the top you pick one of three pages: **Merge** (bring work to a branch), **Flow** (the road to your live version) and **Branches** (manage your branches). Coodoo remembers per project which one you had open last.

### Flow

A flow is the road work takes to your live version, for example `development → staging → main`. That way nothing reaches `main` that wasn't on `staging` first.

#### Choosing a flow

Open the **Branches** tab, pick **Flow** at the top and pick a template:

| Template | Order |
|---|---|
| **Simple** | everything straight to `main` (no flow) |
| **With a test branch** | `development → main` |
| **Three steps** | `development → staging → main` |

Or choose **Make your own flow** and put branches in order yourself. Click **Save flow**. Branches that aren't on GitHub yet are created by Coodoo from the branch further along (usually `main`).

#### What changes

- The autopilot always works on the **first** branch.
- Work reaches the next branch with **Promote to …**. You first see which commits are waiting. Skipping a step isn't possible.
- **Merge** and **Pull** only offer the first branch.
- Is there work on a later branch that isn't on the branch before it yet (for example pushed straight to `main`)? Bring it back with **Back-merge from …** at that earlier branch.
- A fixed [failsafe](Failsafes) makes sure Coodoo never pushes to a later branch outside the flow.

#### GitHub's rules

For each branch you see the rules that apply on GitHub, in plain words: only through a pull request, approvals, checks that must pass, and more. Coodoo takes them into account for Promote and Back-merge:

- If it's a plain step forward and GitHub asks for nothing extra, Coodoo promotes the work directly.
- Otherwise Coodoo opens a pull request from the branch before and merges it as soon as GitHub allows.
- If someone else has to approve, the pull request stays open and you see what it's waiting for. Then click **Promote** again.
- If both branches changed the same lines, Coodoo says so and changes nothing. For a Back-merge, don't resolve such a conflict in the pull request on GitHub: that puts work of the earlier branch on the later one. Ask the agent for help.
- If the next branch has commits the branch before it doesn't have (a hotfix straight on `main`), Promote doesn't put anything over them. You see how many there are; do a **Back-merge** first, then click **Promote** again.
- If you click **Stop**, Coodoo puts nothing more on GitHub after that. A pull request that is already open stays open, and the message gives its link.
- Coodoo only uses a pull request from a branch of your own repository. It never merges a pull request from someone else's fork that has the same branch name.

If your token may not read a branch's rules, you see **Coodoo can't read this branch's rules with your token**. That doesn't mean there are no rules: Coodoo just doesn't know.

#### Flow on GitHub

When you click **Save flow**, Coodoo also puts the flow on GitHub as rules. Later branches then only change through a pull request, and no branch of the flow can be deleted or force-overwritten. That also applies to anyone working outside Coodoo.

For this your token needs the **Administration (read and write)** permission; a new token from Coodoo already has it. If it's missing, the flow still works in Coodoo and you see **Not on GitHub yet**. Then edit your token once on GitHub and click **Put the rules on GitHub**.

#### On more than one computer

The flow is kept on GitHub, so all your computers have the same flow. On **Save** Coodoo puts it as `.coodoo/flow.json` on the first branch, and as rules in the repository's settings. When you open the project on another computer, Coodoo reads the flow from GitHub: from the rules, with the order from the file. Changed the flow somewhere else? Then Coodoo takes the new flow over by itself. If the flow on GitHub is broken or has an invalid branch name in it, Coodoo keeps this computer's flow.

### Merge

This is where you put finished work into a branch of your choice, usually `main`. Three steps:

#### 1. Where to

Pick **Which branch should the work go to?** Your default branch is already selected.

#### 2. Which work

You see the finished goals that aren't in that branch yet. Check what should go along.

- If a goal builds on another goal, that other goal goes along automatically (*Builds on …; those go along*). If you uncheck a foundation, the goals that build on it are unchecked too.
- If the chosen work still has an open **critical security problem**, you'll see a warning. It's best to have that fixed first. If you want to go ahead anyway, check **I understand the risk and want to merge anyway**.

#### 3. Merging

Click **Merge into main**. Coodoo:

1. **Merge**: merges the branches in your project folder, on a detached copy of the newest version of the branch. Your own branches don't change. Coodoo first sets uncommitted changes aside. If changes clash, the developer resolves that. If a file was deleted on one side and changed on the other, the changed version stays and the log says so. If an image or other binary file changed on both sides, the merge stops: choose yourself which version stays. If merging doesn't work out, nothing changes and the work is still on its branch.
2. **Test and check**: runs the security scanners. If conflicts had to be resolved, or **Test again on merge** is on, it also builds and tests everything together and starts the app. If something is broken, it gets repaired. If anything had to be resolved or repaired, a review of the whole follows.
3. **To GitHub**: updates the version numbers and pushes. If the branch is protected on GitHub, Coodoo opens a pull request and merges it itself. It only waits for checks GitHub requires, unless **GitHub workflows on merge** is on.
4. **Clean up**: sets the version labels (tags) and deletes the branches of the merged goals.

Afterwards your project folder is always on a branch again. If the work reached GitHub, it's on the branch the work went to, with that work in it. If it failed or you stopped, it's back on the branch you were on. Your uncommitted changes come back into the folder. If that would clash with the merged work, Coodoo leaves them set aside and the log says: *Your uncommitted changes from … are under GitHub → Branches → Saved changes (…)*. You bring them back there with one click, see [Saved changes](GitHub-pull,-merge-and-flow#saved-changes) and [Your changes were set aside](Troubleshooting#your-changes-were-set-aside).

If your project folder was on a commit that no branch holds, the merge doesn't start: that commit would get lost otherwise. Put it on a branch first.

The log only says the branch on GitHub hasn't changed when that's true. If something went wrong only after the push, for example while cleaning up, you see *The work is in … on GitHub, but something went wrong afterwards*. If a pull request stays open because you stopped or something went wrong, the log has its link.

A merge can't start while the autopilot is paused: wait until it's done or stop it.

> **Tip:** Old work branches that are already fully contained somewhere can be removed with **Clean up**.

### Managing branches

- **New branch**: pick **From** which branch, give it a name and click **Create on GitHub**.
- **Switch**: puts your project folder on another branch. Uncommitted changes are set aside first, see [Saved changes](GitHub-pull,-merge-and-flow#saved-changes).
- **Make default**: the branch Coodoo starts the work from and brings it to.
- **Delete from GitHub**: deletes a branch. Coodoo first checks whether there are commits that only exist on that branch and would be lost, and shows them. You then have to deliberately choose **Delete anyway**.

**Delete anyway** only covers exactly the commits you saw. If someone put something new on that branch in the meantime, Coodoo deletes nothing and asks you to refresh the list. The copy on this computer stays.

You can never delete these branches, not even when you write the name in other capitals (`Main`, `Coodoo/…`):

- `main` and `master`
- your repository's default branch and Coodoo's default branch
- the branch your project folder is on
- the branch releases are made from
- a branch that a queued or running goal builds on
- goal branches (`coodoo/…`): Coodoo removes those itself once all the work is in the target branch
- `coodoo-vault`, the branch of the shared vault

With **New branch** Coodoo refuses these names:

- an empty name
- a name that starts with `coodoo/`, or `coodoo-vault`
- a name that starts with `-`, `HEAD`, or a name with spaces
- a name git does not allow, such as with `..`, `~`, `^`, `:`, `?` or `*`, or ending in `/` or `.lock`
- a name that already exists, also when only the capitals differ: on Windows and Mac `Test` and `test` clash in your project folder

### Saved changes

Coodoo sets uncommitted changes aside when you switch to another branch, when you merge and they can't come back without a clash, when the autopilot starts a goal, and when Pull fails. In git this is called git stash. You find them below the list of branches, on the **Saved changes** card (tab **Branches**, page **Branches**). When there are any, the **Branches** button at the top shows how many.

For each set of saved changes you see:

- why they were set aside: when switching to a branch, during a merge, when the autopilot started a goal, when getting changes from GitHub failed, or **Saved by you**
- when, for example *today 14:32 · 3 hours ago*
- which branch they came from, and whether that's your current branch
- which files are in them; files that weren't in git yet have the label **new**
- what changed in a file: click the file to open it. Green is added, red is removed. Coodoo doesn't show images or very large files; you see a short sentence instead. A long diff is shortened.
- for each file **already applied** or **not applied yet**: whether that file is already like this in your current branch

**Already applied**: when saved changes have this label, everything in them is already in your current branch, for example after the Chat worked them in. Restoring isn't needed then; a sentence saying so replaces the buttons. Coodoo doesn't throw them away: they stay in the list and you can still open the files. If Coodoo can't tell for sure, there is no label.

Restoring:

- **Restore** puts the changes back in your project folder. Coodoo first checks whether any of the files is open now or changed on the branch since then. If so, it touches nothing (see below).
- **Switch to {branch} and restore** shows when the changes came from another branch. Coodoo first puts your project folder on that branch and then restores them. Whatever you had open at that moment, it sets aside first; that shows up as a new row in the list.
- **Restore here** puts them back on the branch you're on now. If the old branch no longer exists, this is the only button.

If it clashes, you see a yellow block with the files that changed in the meantime too. Nothing was touched. With **Merge with the Chat**, Coodoo prepares a question in the [Chat](Chat), which suggests a goal that works the changes into the current version by hand. You send that question yourself.

Coodoo never throws saved changes away. A row only disappears when restoring fully worked. If it fails halfway, the saved changes stay and no files with clashing lines are left in your project folder. Restoring isn't possible while the autopilot works or Coodoo is getting the newest version.

## Issues

The **Issues** tab lists the open issues of your repository on GitHub, for example reports from your testers. Click **Discuss** on an issue: the chat reads the issue with its comments and works out an approach with you. Then the chat turns it into a goal. The same list is also in the **Goals** panel. See [Goals](Goals#issues-from-github).

When Coodoo takes over issues as goals by itself, without a label it only does so for issues from the owner, organisation members and invited collaborators. With a label under **Show issues**, every issue with that label takes part. Pick a label that is in no issue template. See [Which issues Coodoo takes over as a goal by itself](Goals#which-issues-coodoo-takes-over-as-a-goal-by-itself).

## GitHub Pages

On the **GitHub Pages** tab you put your project online for free as a website. The website always comes from the last branch of your [flow](GitHub-pull,-merge-and-flow#flow), your live version.

### Can my project be a website?

Coodoo looks at your project and tells you in plain words. GitHub Pages only serves fixed files: HTML, CSS, JavaScript and images. No server and no database run there.

| Can | Can't |
|---|---|
| Plain HTML files (in the root or in `docs/`) | Laravel and other PHP projects |
| Jekyll | Express and other Node servers |
| Vite, Astro, SvelteKit with the static adapter | Next.js with server parts |
| Next.js with `output: 'export'` | Anything with a database |

When Coodoo is in doubt, it puts nothing online:

- **package.json is empty, broken or unreadable:** Coodoo then doesn't know how the project is built. Have the agent repair package.json.
- **Vite, Astro or Next.js without a build script in package.json:** GitHub can't build the site, and the files as they are are only source code.
- **An index.html in the root and in `docs/`:** the root goes online; `docs/` does not go online separately.

A setting inside a comment (such as `// output: 'export'`) doesn't count.

If it can't, Coodoo says why, and **Ask the agent** asks what it would take.

### Turn on GitHub Pages

Click **Turn on GitHub Pages**. Coodoo turns on GitHub Pages for your repository.

- **Plain files and Jekyll:** GitHub puts the files of your live branch online right away.
- **A project with a build step** (such as Vite): Coodoo puts a build file on the first branch of your flow (`.github/workflows/coodoo-pages.yml`). Then take it to your live branch with **Promote** on the **Branches** tab; GitHub builds the site and it goes online. Without a flow, that happens right away.

The build file checks the built files for keys. If it finds something that looks like a key, GitHub doesn't publish the site.

> **Note:** everything on the website is public, even when your repository is private. A website from a private repository needs GitHub Pro, Team or Enterprise.

### Updating

When something new lands on your live branch, the website updates by itself. **Update website** has it built again without any change. If it is already being built, Coodoo doesn't start a second build and you see the one that is running. You see the site's address, whether it is **Online** or **Building**, and when it was last updated.

If building fails, you see which step went wrong. **Let the agent fix this** gives the agent the error and the end of the log in the chat.

Turning Pages off or setting a custom domain is done on GitHub itself, under **Settings → Pages**. Coodoo never does that.

## Settings

Click the **gear** at the top right for the GitHub settings.

### GitHub

- **Own branch per goal**: on (the default) or off; see above.
- **Show issues**: a label to only show certain issues in **Goals**, for example `coodoo`. Empty means all open issues; Coodoo then only takes over issues from you, your organisation and invited collaborators as goals by itself. See [Goals](Goals#issues-from-github).

### Access on GitHub

Click **Check** to see whether your token can do everything Coodoo needs: reading, pushing, pull requests, issues and Dependabot. See [What you need](What-you-need#step-4-connecting-github).

## The Changes panel

At the bottom is the **Changes** panel with the files that are now different from the last commit: **New**, **Changed**, **Deleted** or **Renamed**. Click one to see the difference.

## Bringing in changes from GitHub

Did you (or someone else) change something on GitHub? On the **GitHub** page, open the **Changes** tab and use **Pull**. See [Pull](GitHub-pull,-merge-and-flow#pull).
