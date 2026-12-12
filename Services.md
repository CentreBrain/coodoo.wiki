Many apps need something next to their own code: Laravel Herd for PHP, Docker, or a database. Those are services. Coodoo works with them, so your app starts and the agents use the right tools.

## Which services there are

Built in are:

| Service | What Coodoo does with it |
|---|---|
| **Laravel Herd** | Uses Herd's PHP and Composer. Your app is at `http://projectname.test`. Not needed for PHP itself: Coodoo also gets that ready under [Requirements](Requirements). |
| **Docker** | Runs `docker compose up -d` before your app starts, and stops it again when you quit Coodoo. |
| **MySQL**, **PostgreSQL** | If Coodoo has its own MySQL or PostgreSQL ([Programs](Requirements)), Coodoo starts it and creates a database for your project. Otherwise Coodoo checks that the database answers (port 3306 or 5432) in Herd Pro, DBngin or Docker. |
| **Redis** | Checks that Redis answers (port 6379). It runs in Herd Pro, DBngin or Docker. |
| **Laravel Boost** | Laravel projects only. Gives Claude and Codex insight into your app. See Laravel Boost below. |

Under **Settings → Programs**, the catalogue shows which are on this computer. On the **Laravel Herd** page, under **Services per project**, you see whether the services run.

### Another port

Does Herd or your database use another port, for example Herd on 8080 or MySQL on 3307? In **Settings → Programs**, on the **Laravel Herd** page under **Services per project**, click the pencil next to the service and fill in the port. Coodoo then checks that port to see whether the service runs, and uses it in the address (`http://projectname.test:8080`) and in the suggestions for `.env`. With **Back to …** you put the usual port back.

## Choosing a service for your project

The **App** panel has a **Services** line. There you see:

- which services the project uses, with a dot: green = running, yellow = stopped, red = not found;
- services Coodoo suggests, with a **+**. For example Herd for a Laravel project, or Docker when there's a `docker-compose.yml`. Click one to choose it.

With **Choose…** you turn services on or off.

## What happens then

- **Start app** first starts the services and waits until they answer. With Herd the app doesn't need to start itself: Coodoo opens the address right away.
- **The agents** use the service's tools and know what's there. So they don't install PHP or a database themselves.
- **[Your app's settings](Your-app's-settings)** get suggestions, such as `APP_URL`, `DB_HOST` and `DB_PORT`. With **Use** you take them over.
- **[Commands](Commands)** may also use the service's programs, such as `herd link` or `docker compose up -d`. Only starting, stopping and looking; never removing anything.

## Laravel Boost

Laravel Boost is a package in your Laravel project, not a program on your computer. It gives Claude and Codex insight into your app: the database schema, routes, logs, the last error and the Laravel documentation for your version. That way they guess less.

- In the **App** panel, under **Services** and then **Choose…**, a Laravel project has the row **Laravel Boost**, right under Laravel Herd. Other projects don't show that row.
- If the package is already in your project, Boost is on by itself. The dot is then green. You switch it off with the tick box; the dot turns grey.
- If the package isn't there yet, the dot is red and there's an **Install** button. Coodoo then adds `laravel/boost` as a dev package, with the PHP and Composer of Herd or from [Requirements](Requirements). This can take a few minutes. Afterwards Boost is on.
- While the autopilot works on the project, you can install once it's done.
- Switching it on or off takes effect from the next run. A run that's already going doesn't change.

Good to know:

- When an agent searches the Laravel documentation, that search goes to boost.laravel.com.
- Coodoo doesn't run Boost's own installer. Your own instructions in `CLAUDE.md` and `AGENTS.md` stay as they are. What the agents need to know about Boost, Coodoo hands them separately with each run.
- Boost can look into your database, but not change anything. Running arbitrary PHP code through Boost is off.

## Your own service

Using something else, such as DBngin, MAMP or your own script? In **Settings → Programs**, on the **Laravel Herd** page under **Services per project**, click **Add your own service** and fill in what you know:

- **Folder with programs**: goes first on PATH, for the agents and your app;
- **Start** and **Stop**: commands in the project folder (`{name}` is the project folder's name);
- **Port to check**: Coodoo waits until it answers;
- **Your app's address**, **Suggestions for .env** and **What the agents should know**.

Coodoo checks your own service when you save it and every time it is used:

- **Start** and **Stop** are each one command with one program, such as `mailpit --smtp 1025`. Not allowed: anything as administrator (`sudo`, `runas`), several commands in a row (`;`, `&&`, `|`), `$(…)`, backticks, variables (`$HOME`, `%USERPROFILE%`), `<` and `>`, a shell such as `bash` or `powershell`, and programs that remove things such as `rm` or `del`.
- **Program folder** is a full path, such as `C:\Tools\mailpit` or `/opt/mailpit/bin`. Not allowed: a drive, a system folder such as `C:\Windows` or `/usr/bin`, your home folder itself, a network folder, and a folder in your workspace or in a project. Agents can put files there, and those would then come before the real programs.
- **Address of your app** starts with `http://` or `https://`.

Shells, interpreters, `git` and programs that remove things from the program folder can't be used in [Commands](Commands).

If a service you saved earlier no longer passes, Coodoo skips it and shows you why. The service stays saved, so you can fix it.
