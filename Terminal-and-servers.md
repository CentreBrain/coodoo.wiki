Coodoo has a real terminal: on this computer, and on your own servers over SSH. Programs like `vim`, `htop` and `nano` just work, in colour.

## The terminal

Open the **Terminal** panel. **+** opens a new tab:

- **This computer**: your own shell (zsh, bash or PowerShell), in the project's folder;
- one of your **servers**: Coodoo connects right away, with the key from the vault.

You can have several tabs open at once. Copy with **⌘C** (Windows: **Ctrl+Shift+C**) when text is selected, paste with **⌘V** (**Ctrl+Shift+V**) and search with **⌘F** (**Ctrl+Shift+F**). Links open with a click. **−** and **+** at the top right make the letters smaller or larger.

What you type in the terminal, you do yourself, just like in Terminal or iTerm: Coodoo doesn't stop anything there. The agents never get a terminal. If a key from the vault shows up, it reads **REDACTED**.

## Servers

On the **Servers** page you manage your own servers, apart from any project. Open it with the **Servers** button on the left, or on the start screen when no project is open. On the left is a panel like **Project**: at the top you choose **Servers** or **Keys**, **+** adds something and the folder icon makes a folder. Double-click a server to open a terminal on it on the right. Click it once to see its details at the bottom of the panel.

### Keys

On the **Keys** tab you make SSH keys, apart from any server. That way you can put a key at Laravel Forge, GitHub or your hosting provider first, and pick it for a server later.

1. Click **Make key** and give it a name, for example `Forge`.
2. Choose the type: **Ed25519** (recommended) or **RSA 4096** for older systems.
3. Choose a passphrase:
   - **Strong passphrase by Coodoo**: a long, random passphrase Coodoo keeps in the vault. You never have to type it;
   - **Your own passphrase**: you pick it yourself, typing it twice. Remember it if you also want to use the key outside Coodoo;
   - **None**.
4. Click **Copy public key** and paste it where it's needed, for example at Forge under SSH keys.

Already have a key? Bring it into Coodoo with **Import key**, with its passphrase if it has one. A key a server still uses can't be removed.

### Adding a server

1. Go to the **Servers** tab and click **Add server**. Fill in the **Address** (an IP address or name), the **User** (for example `root`) and optionally pick a **Folder**.
2. Choose how you log in:
   - **With a key (recommended)**: pick one of your keys, or make a **New key** right away;
   - **With a password**: works too, but a key is safer.
3. If the key isn't on the server yet, fill in the server's password once. Coodoo puts the key on it and forgets the password right away. If it's already there, for example through Forge, click **Skip**.

Turn on **This is a live server** for a server with real users on it. It then shows in red in the list and in the terminal, so you don't mix it up with a test server.

### Files

Choose **Files** for a server (at the bottom of the panel or in the **⋯** menu). A tab opens on the right with the server's files, next to your terminals. The terminal's **+** menu also has a folder icon next to each server to open its files.

- **Start folder**: by default you start in your home folder on the server. Fill in a **Start folder for files** under **Edit**, like `/home/forge/mysite.com`, to start right there.
- **Browsing**: double-click a folder. The up arrow, or clicking part of the path, takes you back. The eye icon shows or hides hidden files (those starting with a dot, like `.env`).
- **Opening and editing**: double-click a text file, like a config file or `.env`. It opens in Coodoo's editor; **Save** or **⌘S** puts it back on the server. If the file changed on the server since you opened it, Coodoo warns you first.
- **Uploading**: drag files from Finder or Explorer onto the list, or click the upload icon. You see the progress.
- **Download**, **Rename**, **Change permissions** (for example `644` or `755`) and **Remove** are in a file's **⋯** menu. Removing asks first, with the name, and can't be undone. Coodoo never removes or renames `/`, a folder directly under `/`, your home folder, the start folder or a folder they are in, also not through a shortcut (symlink). Removing a shortcut to a folder removes only the shortcut; the folder itself stays.

Files go over the same safe connection and key as the terminal. For a live server, **LIVE** shows in the tab and while editing.

### Monitor

See live how a server is doing. Choose **Open monitor** in the server's **⋯** menu, or click **Monitor** below the server details. Nothing needs to be installed on the server: every few seconds Coodoo reads what Linux keeps track of itself.

- **Tiles** at the top: CPU, memory, load, network and the fullest disk. Orange means it's getting busy, red that it's nearly full.
- **Graphs** of CPU, memory, network, disk activity and load. Hover over a graph to see the values at that moment. Choose 5 minutes, 15 minutes or 1 hour at the top.
- **Per core**, **Disks** and **Busiest processes** show where the load comes from.
- **Pause** freezes the graphs for a moment; measuring continues.

The Monitor only looks and changes nothing. It measures while the tab is open; close it and measuring stops and the history is gone. It works on Linux servers (Ubuntu, Debian, Forge and the like).

### Assistant

The Assistant helps you understand and look after your server. You ask a question in plain words, for example "Why is the site slow?" or "How full is the disk?". The Assistant (Claude) then proposes commands, one at a time, and explains what it finds.

1. Under **Edit** for the server, turn on **Agents may work on this server**. It's off by default.
2. Choose **Assistant** for the server (at the bottom of the panel or in the **⋯** menu). A tab opens with a terminal on the server on the left and the chat on the right. Already have a terminal on the server open? Click the robot at the top right: the chat appears next to that terminal, without a new session. Coodoo clears the screen for a moment; scroll up to find what was on it.
3. Ask your question. Every command the Assistant wants to run shows up as a card with:
   - the exact command and why it wants it;
   - Coodoo's own judgement: **Only looks** (for example viewing a log or the disk) or **Changes something** (for example restarting a service);
   - the buttons **Run** and **Skip**.
4. Only when you click **Run** does Coodoo type the command into the terminal on the left, so you see live what happens. That terminal stays open: a `cd` also applies to the next command. You can type in it yourself too. For a command that changes something on a live server, Coodoo asks once more. If you don't answer within ten minutes, it isn't run.

Safe:

- The Assistant has no terminal of its own and can do nothing on your computer or server without your click.
- Coodoo always blocks commands that make your server unusable or lock you out: wiping system folders, formatting disks, changing SSH access or users, turning off the firewall, or running a script from the internet directly. Sudo with a password isn't possible either.
- A command that contacts a computer other than the server itself, such as `curl`, `ping` or `dig` to a web address, counts as **Changes something**. Otherwise the Assistant could send text it has seen out in a web address. Coodoo says why on the card, and you click first.
- What a command shows goes back to the Assistant shortened, with secrets (like passwords and keys in a `.env`) replaced by **REDACTED**.
- The clock icon at the top shows the server's **log**: every proposed command, what you chose and what came out.

### Folders

Keep servers and keys tidy with folders, for example per client. Click **Folder** next to **Add server** or **Make key** and give it a name. Servers and keys each have their own folders.

- **Moving**: drag a card onto a folder, or choose **To folder …** in its **⋯** menu. **Take out of the folder**, or dropping it at the top, takes it out again.
- **Folding in**: click the folder's name. Coodoo remembers which folders are closed.
- **Folders in folders**: choose **New folder inside** in a folder's **⋯** menu. Move a folder just like a server: drag it onto another folder, or choose **To folder …**.
- **Rename** and **Remove folder** are in the folder's **⋯** menu. Removing throws nothing away: what was in it moves up one level.

### Safe

- Private keys, passphrases and passwords are only in Coodoo's vault: encrypted, and they go along to your other computers. You can't view them again and they never end up as a file on your disk.
- The first time you connect to a server, Coodoo shows its **fingerprint**. Click **Trust and connect**; Coodoo remembers it.
- If a server later shows a different fingerprint, Coodoo doesn't connect and explains why. If you reinstalled the server yourself, you trust the new fingerprint in two deliberate steps. If not, check with your hosting provider first: someone may be pretending to be your server.
- **Remove** takes the server out of Coodoo; its key stays under **Keys**. Nothing changes on the server itself.
