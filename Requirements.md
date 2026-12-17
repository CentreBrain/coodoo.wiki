Building and running your app often takes programs like **Node.js** for a website, **Python** for a script, **Java** for an Android app or **PHP** for a Laravel app. You don't have to figure out which ones you need or how to install them: Coodoo does that.

## How Coodoo knows what's needed

- From your project itself: for example `.nvmrc` or `package.json` (Node.js), `pyproject.toml` or `requirements.txt` (Python), Gradle or Maven (Java), `composer.json` or `artisan` (PHP).
- From the plan: for every goal, the developer writes down what the work needs, with the version and the reason.
- From you: starting a new project without files, for example a Laravel app? Click **+ PHP** (or another program) at the bottom of Requirements. **Remove** takes it away again.

## Programs: for all of Coodoo

Under **Settings → Programs** (or **Manage** next to Programs on the dashboard) you see Node.js, Python, Java and PHP for all of Coodoo, even without an open project:

- which versions are on your computer, and whether Coodoo installed them;
- **Install**: pick a version, for example PHP 8.4 or Node 22. You can have several versions side by side;
- **Make standard**: the version Coodoo uses when a project asks for nothing in particular;
- **Remove**: a version Coodoo installed. Coodoo leaves what was already on your computer alone.

Git and the agents Claude Code and Codex are not in this list. How Coodoo installs them, and what to do when that does not work, is in [What you need](What-you-need).

### Services: MySQL, PostgreSQL, Laravel Herd and Docker

Under **Services** in Programs are the databases Coodoo can run itself, without Docker and without an admin password:

- **MySQL** (8.4, the long-term-support version, from mysql.com) and **PostgreSQL** (from Maven Central). Install a version just like a language.
- The server only listens on your own computer (`127.0.0.1`), with user `root` (MySQL) or `postgres` (PostgreSQL) and no password. The port is 3306 or 5432, or the next free one if that's taken.
- Choose the database in the **App** panel under **Services**. On **Start app**, Coodoo starts the server and creates a database named after your project folder. Your app settings get `DB_HOST`, `DB_PORT`, `DB_DATABASE` and `DB_USERNAME` suggested.
- The service's page shows whether it's running, with **Start** and **Stop**. It stops when you quit Coodoo.
- The data lives per version line in Coodoo's folder. It's kept when you remove or update a version.
- **Laravel Herd** and **Docker Desktop** have their own installer that asks for your password. So Coodoo doesn't install them itself, but sees whether they're there and takes you to the official site.
- Once Coodoo finds Herd, the **Laravel Herd** page shows **Services per project**. There you change the port of a service that isn't Coodoo's (Herd Pro, DBngin, Docker) or add your own service.

### Games and 3D: Blender and Unity

Under **Games and 3D** you'll find **Blender** and **Unity**. You install them yourself; Coodoo then finds them by itself and lets the agents work with them, always without a window.

- **Blender** (from blender.org): the agents use it to run Python scripts, make and edit models, export them for a game (for example as `.glb`) and render an image to look at their own work.
- **Unity** you install with **Unity Hub**, with your own Unity account. The agents write the C# code, let Unity check it and run the tests. Coodoo uses, per project, exactly the Unity version it was made with. If that version isn't on your computer, Coodoo doesn't run Unity on that project, because another version would convert the whole project; install that version through Unity Hub.
- If Unity reports a license error, sign in to Unity Hub once.
- The files Unity makes itself (`Library/`, `Temp/`, `Logs/` …) and Blender's backups (`.blend1`) never go into git: Coodoo puts them in `.gitignore`.
- Blender doesn't run in the agents' sandbox, because it can't reach the graphics card there. Coodoo runs Blender for the agents in a sandbox of its own: Blender may use the graphics card, but it only writes inside the project and has no internet. That also goes for the scripts the agents write for Blender.
- For Unity, the agents' sandbox only opens up for the folders where Unity keeps its own settings, and for Unity's license and package servers. Nothing else.
- On the **Preview** page (in the left sidebar) you see the 3D models in your project (`.glb` and `.gltf`). You turn them with the mouse, zoom by scrolling and move them by right-dragging. Below them are the renders the agents made to check their work, newest first. A new export or render shows up by itself.
- If a model or render doesn't open, the Preview says why. It only shows models and images that are really in your project. A shortcut (link) with a name like `render.png` that points to another kind of file, such as `.env`, or to a place outside your project, is not shown. That way your secrets never end up on the screen.
- Large files, such as textures, sound and models of more than a few MB, don't belong in git just like that. That needs Git LFS, and Coodoo doesn't handle that yet.

### Updates and patches

Every day, Coodoo checks for a newer **patch** of the versions it installed. A patch is a security or bug fix within the same version, such as Node 22.23.4 to 22.23.5 or PHP 8.4.23 to 8.4.24.

- The tile then shows **Update**, and the version gets an **Update to …** button. The new patch takes the old one's place; if the old one was the standard, the new one becomes it.
- With **Install patches automatically** (on by default), Coodoo does that itself, in the background. Not while the autopilot or your app is running. The old patch is removed the next time Coodoo starts, and a notification tells you what was updated.
- **Check now** makes Coodoo look right away.
- You always choose a new major version yourself, such as Node 24 next to 22.
- For PHP, Coodoo updates Composer along with it. On a Mac and Linux, new PHP patches come with every new version of Coodoo; on Windows, Coodoo sees them right away.

Everything stays inside Coodoo, a bit like Docker. The programs live in Coodoo's own folder and only Coodoo uses them: the agents, the terminal in Coodoo, Start app and the command buttons get the right version first on their PATH. Your own Terminal and the rest of your computer don't notice a thing.

## The Requirements panel

Open **Requirements** (right). For each program you see:

- the **version** that's needed, and why;
- whether it's already there: **Version 20.11 is already on your computer**, or **installed by Coodoo**;
- if it's missing: what Coodoo would install, how big it is and where it comes from.

Click **Install** for one program, or **Get everything ready** for everything that's missing. **Check again** makes Coodoo check once more.

## Safe and tidy

- Coodoo only installs from a **fixed, known source**: nodejs.org, Eclipse Temurin (adoptium.net) for Java, Python through uv, PHP from static-php-cli (static-php.dev) on a Mac and Linux and the official builds from windows.php.net on Windows, and Composer from getcomposer.org.
- Every file is verified with a checksum. For PHP those checksums are in Coodoo itself, so a newer PHP comes with a newer Coodoo.
- Everything goes into Coodoo's **own folder**. No admin password is needed and nothing on your system changes.
- The agents and your app automatically use the version that belongs to your project.

### If installing uv fails

Coodoo installs uv for Python and for some MCP servers (the **Install uv** button). If that fails, one sentence tells you what went wrong. Nothing is left half installed and nothing on your computer has changed.

- **No connection** or **took too long**: check your internet, turn your VPN off for a moment and try again.
- **The server returned an error (HTTP …)**: the download site has a problem. Try again later.
- **Checksum differs**: the download didn't arrive intact. Try again; if it keeps happening, use another network.
- **Installing failed**: the details are in the log. Try again, or ask Coodoo for help in the chat.

## PHP and Laravel

A PHP project **doesn't need Laravel Herd**. Coodoo gets PHP and Composer ready:

- If there's already a fitting PHP on your computer (from Herd, Homebrew or elsewhere), Coodoo uses it.
- Otherwise Coodoo installs PHP 8.3, 8.4 or 8.5 itself, depending on what `composer.json` asks for, with Composer. That works on a Mac, on Linux and on Windows. On Windows, PHP needs the Microsoft Visual C++ Runtime; most PCs already have it, and otherwise Coodoo tells you where to get it.
- **Start app** starts a Laravel app with `composer run dev` (or `php artisan serve`). Your app is then at `http://127.0.0.1:8000`. If the packages or the `.env` are missing, Coodoo sorts that out first.

### Extensions

PHP has separate parts, **extensions**, such as `intl` or `gd`. Coodoo reads from `composer.json` and `composer.lock` which ones your project needs, and picks a PHP that has all of them. Coodoo's PHP has the common extensions, including `intl`, `gd`, `zip`, `sodium` and the MySQL, PostgreSQL and SQLite databases. On a Mac and Linux, `imagick` and `redis` are in it too; on Windows they aren't.

If no PHP has an extension your project needs, Requirements shows which one it is. Then install Laravel Herd and choose it under [Services](Services). The agents know which extensions there are and pick packages for new code that work with them.

## Installing during the autopilot

When **Install during the autopilot** is on (the default), Coodoo installs whatever is missing before the first task of a goal starts. When it's off, it reports in the log what's missing.

> **Tip:** If a program can't be installed, the agents carry on anyway. Building or testing might not work then; you'll see that in the log.
