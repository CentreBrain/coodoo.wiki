A **release** puts a version of your app online: Coodoo builds it and uploads the files to the destination you pick. You do this on the **Release** page. A release changes nothing in your code and pushes nothing to GitHub: it builds exactly the version that's in the branch. The autopilot sets the version number itself when it merges work.

## Version numbers

Coodoo keeps track of version numbers using **semantic versioning**: `1.4.2` means major version 1, feature version 4, fix version 2.

- After every goal, Coodoo bumps the number of each part that changed and writes what's new in `CHANGELOG.md`. This is on under **Autopilot settings → Keep track of version numbers**.
- The numbers are in `.coodoo/versions.json`, the only team memory file that does go into git.
- On the dashboard you see them under **Components**.

## Changelog for users

`CHANGELOG.md` is technical. Next to it, Coodoo writes a changelog for the people who use your app with every new version: only what they notice, in plain language, grouped under New, Fixed and Improved.

- Pick the languages under **Autopilot settings → Changelog for users**. Dutch is the default. A language you add later gets an entry from the next version on; older versions can be filled in on the [Changelog](Changelog) page.
- Each language has its own file: `changelog/nl.md`, `changelog/en.md` and so on, newest version first. The files go into the commit the autopilot sets the version with.
- When users notice nothing in a version, for example with maintenance only, the entry has one neutral line.
- When writing fails, the version still goes ahead. Coodoo records the missing entry in `.coodoo/versions.json`.
- A release on GitHub uses this changelog as its release text: in Coodoo's language when your project has it, otherwise in the first language you picked.

## One-time setup

The first time, click **First, a one-time setup**. You answer a few questions:

### From which branch?

The branch you release from, usually `main`. At the top of the Release page, **Release from** lets you pick the branch every time, for example `staging` first for a test version and then `main`.

A release builds exactly what's on GitHub for that branch, in a copy of its own. So it doesn't matter which branch your project folder is on, what you haven't committed yet, or what the autopilot is doing. Coodoo installs your project's packages there itself, and your own `.env` files go along.

### Where is it built?

- **On this computer**: free. Fill in the **Build command**, or click **Fill in a suggestion** to have Coodoo suggest one.
- **On GitHub (Actions)**: GitHub builds it. Fill in the **Workflow name** (`release.yml` by default). The workflow has to be startable by hand (`workflow_dispatch`) and have a `tag` input.

### For which platforms? (desktop apps)

If Coodoo recognises a desktop app, you choose here which platforms to build it for: **Windows**, **macOS** and **Linux**, several at once too. Coodoo then puts the build command and the release files together itself; you don't need to fill them in. If you'd rather do that yourself, switch all platforms off.

Coodoo recognises:

| Kind of app | What can be built where |
|---|---|
| **Electron (electron-builder)** | macOS on a Mac; Windows on Windows and on a Mac; Linux on Linux |
| **Electron (Forge)**, **Tauri**, **Flutter** | Only the platform of the computer you build on |
| **.NET** | Every platform from any computer, except WPF, Windows Forms and WinUI, and projects with a `-windows` target such as `net8.0-windows` (Windows only) |

Each platform shows whether it works **On this computer**. What can't be built here, Coodoo skips in a release; you build that on another computer, or with GitHub Actions. Flutter and .NET builds go into the release as a zip. On a computer with an ARM processor, Coodoo builds .NET and Flutter for ARM.

With electron-builder, Coodoo looks for the built files in the folder from `directories.output` (in `electron-builder.yml`, `electron-builder.json` or under `build` in `package.json`), otherwise in `dist`. If your setting is in another file (for example `electron-builder.config.js`), Coodoo looks in `dist` and says so in the log.

### Signing

A signed app opens without a warning from macOS or Windows. Choose per platform which certificate goes with it:

- **macOS: Developer ID**, to sign the app;
- **macOS: notarization by Apple**, so macOS opens it without questions;
- **Windows: code-signing certificate**.

Coodoo can sign for **Electron (electron-builder)**, and for macOS with **Tauri**. If you choose no certificate, the app is still built, just not signed.

Coodoo only uses a certificate for the platform it belongs to. The Mac certificate and notarization only apply to the macOS version, the Windows certificate only to the Windows version. When a Mac builds macOS and Windows together, Coodoo builds the Windows version in a separate step, without the Mac certificate.

If you did choose a certificate but Coodoo can't use it, the release stops before building, with the certificate's name in the message. That happens when the certificate was removed, is of another kind, or isn't in this computer's vault yet (the vault from your other computer hasn't arrived). That way an unsigned app never reaches your users unnoticed.

You add the certificates themselves under **Settings → Certificates**. They're for all your projects. You choose a file for each (a .p12 or .pfx with its password, or for notarization a .p8 key with the Key ID and the Issuer ID). Coodoo checks:

- that it's a regular file of at most 200 KB;
- that the password fits and the file has a private key. With old encryption, Coodoo asks you to export the certificate again;
- that the .p8 is the App Store Connect API key: that's always an EC key (P-256). The Key ID is exactly 10 characters.

Coodoo keeps the file and password encrypted in Coodoo's vault. Through coodoo-settings they reach your other linked computers too. Coodoo never shows them again.

While building, the certificate sits briefly in a temporary folder. On Windows, Coodoo first shields that folder so only you can read it; if that fails, the build doesn't go ahead. After the build the folder is gone, also when the build fails or you stop it. If Coodoo or your computer shuts down in the middle of a build, Coodoo removes the folder at the next start. The password never shows up in the log, not in base64 or URL encoding either.

### Which files go into the release?

Patterns for the files that should be included, like `dist/*.dmg` or `build/*.zip`.

### Advanced: variables for the build

Does the build need keys (for example to sign your app)? For each variable, pick a key from the [Project vault](Project-vault) or a **Plain value**.

### Where can releases go?

| Destination | What you need |
|---|---|
| **GitHub, in this repository** | Nothing extra |
| **GitHub, in another repository** | The **Repository**, and a token: **My GitHub login in Coodoo** or a token from the vault |
| **Your own storage (S3)** | Bucket, **Region**, optionally the **Storage address** (for Cloudflare R2, DigitalOcean Spaces or MinIO), a **Folder in the bucket** (`{tag}/` by default) and the access keys from the vault |
| **Bunny CDN** | Your Bunny account, linked in [Settings → Bunny](App-settings#bunny), and a **Storage zone**. Choose **The app's downloads** (in a **Folder in the zone**, `{tag}/` by default, and optionally also in a **Latest folder in the zone**, `latest/` by default) or **A website** (the **Folder of the built website**, for example `dist`, goes there unpacked) |

The **Folder in the bucket**, the **Folder in the zone** and the **Latest folder in the zone** consist of letters, digits and `. _ - @ + ~`, with `/` between the parts, like `downloads/{tag}/`. Coodoo refuses a folder that starts with `/` or contains `..`, `//` or a `\` before anything is built, so files never land outside the chosen folder. Two files that differ only in upper and lower case (`App.dmg` and `app.dmg`) cannot be in the same release.

In your own storage (S3), Coodoo never replaces a file that's already there. If the same file is there already (from an earlier attempt), Coodoo skips it; if a different file with that name is there, the release stops with a message. Coodoo never deletes anything in the bucket.

### Bunny CDN

1. Link your account once in **Settings → Bunny**: in Bunny, copy your account's API key from **Account settings → API key** and paste it. It goes encrypted into Coodoo's vault and along to your other computers. You then see your storage zones and the address they're online at.
2. In **Release → Settings → Bunny CDN**, pick the storage zone and what goes there:
   - **The app's downloads**: the built files go into a folder per version, like `v1.2.0/`. With **Also in a fixed latest folder** they're also in the **Latest folder in the zone** (`latest/` by default), so a download link like `https://downloads.yoursite.com/latest/MyApp.dmg` always gives the newest version. If you use one zone for more programs, give each program its own latest folder, for example `{repo}/latest/`; otherwise they replace each other's files. The latest folder can't be empty (the files would then sit loose in the zone's root) or the same folder as the version folder; Coodoo refuses such a folder before anything is built. In the folder per version, Coodoo never replaces a file: if the same file is there already, Coodoo skips it; if a different file with that name is there, the release stops before anything is uploaded. Only the latest folder gets the new files each time. Coodoo never deletes anything in the zone.
   - **A website**: the folder your build command makes (for example `dist`) goes into the zone as it is. For this, Coodoo builds on this computer. It must be a folder inside the project: Coodoo refuses the project folder itself (`.`), a folder above it or a full path, because your code would go online. Coodoo never uploads `.env` files, `.npmrc`, `.git` or shortcuts (symlinks) in the folder; the log says which ones it skipped.
3. Choose **Bunny CDN** when releasing. After uploading, Coodoo purges the pull zone's cache, so the new version is online right away.

You never fill in the storage zone's password: Coodoo fetches it with your account at every release and doesn't keep it. Coodoo never deletes anything on Bunny; old files stay.

**When something goes wrong with Bunny**, Coodoo says so in plain language. Your API key is never in a message or in the log.

- **Pull zones not fetched**: the storage zones are still there and the upload goes ahead, but Coodoo doesn't purge the cache. The log says **Cache not purged** with the reason, and **Settings → Bunny** shows the same message. The new files then appear once Bunny's cache expires.
- **No answer**: after 30 seconds without an answer, Coodoo says Bunny didn't answer in time. If you're offline, it says Bunny can't be reached.
- **Refusal or outage**: if Bunny refuses the key, the message says which key to use. If Bunny gets too many requests or has an outage, Coodoo asks you to try again later.
- **Zone name**: a space or different capitals in the name are no problem; Coodoo uploads to the zone as Bunny names it. If you have two zones that differ only in capitals, pick the right one again.
- **Very large or odd lists**: Coodoo reads up to 100 pages of zones. If Bunny sends more, or a list Coodoo can't read, Coodoo stops with a message instead of showing half a list.

## A mobile app (Android and iOS)

If your project has a mobile app (Tauri v2, Expo, React Native, Flutter or an Android project), **How is the app built?** shows a **Mobile** block. Choose **Android**, **iOS** or both.

### Android

Coodoo builds an **AAB** for Google Play and an **APK** to install yourself, with the release's version number.

Every Android app is signed with an **upload key**:

- **Make upload key**: Coodoo makes one and puts it in the [Project vault](Project-vault). It never goes into your project, and through the shared vault it's on your other computers too.
- **I already have a key**: if your app is already in Google Play, choose the key file you already use there and fill in its password. If the key in the file has a password of its own (older .jks files can), fill that in under **Password of the key itself**. Coodoo checks both and puts them in the vault.

Coodoo never just replaces an upload key. Making or choosing one only works when there is no key.

Need another key? Click **Use another key**. If your app is already in Google Play, only do this once Google has approved your new upload key: with a different key, Google won't accept your updates. Coodoo keeps the old key in the vault as the previous key; **Put previous key back** brings it back. There is room for one previous key. If one is already there, Coodoo says so and you choose: put that one back first, or click **Throw away the older key and set this one aside**. That older key is then really gone.

Coodoo shows the key's SHA-1 fingerprint, which you need in Google Play and Firebase.

Google Play only accepts a version with a higher **versionCode** than the one before. Coodoo works it out from the version number (1.2.3 becomes 1002003) and refuses a release before the build if the code is not higher than that of the last Android build, or lower than what the project itself says. Choose a higher version then. After the build, Coodoo checks that the AAB and APK are signed with your upload key; otherwise they stay out of the release.

Install Android in the [Phone panel](Phone) first, if you haven't yet.

### iOS

For this you need:

- a **Mac with Xcode** from the App Store (the Command Line Tools aren't enough);
- an **Apple Developer account**;
- an **App Store Connect API key** in Coodoo's certificates (the same kind as for notarizing a macOS app);
- your **Team ID** (on developer.apple.com under Membership).

Xcode then takes care of certificates and profiles itself. Coodoo builds an **IPA** and sends it to **TestFlight**, where it shows up after Apple has processed it, usually in about fifteen minutes. If your project needs CocoaPods, Coodoo installs it with Homebrew.

Apple only accepts three numbers as the version: for 1.2.0-beta.1, Coodoo uses 1.2.0 on iOS. If you choose iOS on Windows or Linux, Coodoo says so right away, before the Android build starts.

## When a build fails

If building fails, Coodoo has an agent find out right away what went wrong. You see it under the message on the Release page, first as **is finding out what went wrong…**, then with:

- **What went wrong**: the cause, in plain language;
- **How to fix it** or **How the team fixes it**: the steps.

The agent reads the log and your project, but changes nothing. Keys and passwords are already shown as `REDACTED` in the log, so it doesn't see them.

If the fix is in your project's code or build settings, there's a **Let the team fix it** button. It puts the fix in the queue as a goal; then start the autopilot and try the release again. If it's outside your project (a missing program, a certificate, signing in), the agent tells you what to do.

If finding out doesn't work (no agent installed, or the agent doesn't start or gives no answer), you see **Finding out what went wrong didn't work** with a short reason; the build's own error is still in the log.

## Releasing a version

1. Click **Release a new version**.
2. Pick the branch at the top under **Release from**. You see which version it holds and what changed since the previous version.
3. **Where to**: pick the destination.
4. Click **Release**.

Coodoo then goes through: **Check** → **Version** → **Build** → **Upload**. For GitHub, files first go to a draft release, which is only published once everything has succeeded; GitHub then puts the version label on the commit that's already there. Coodoo never replaces a file that's already in the release: it skips the same file, and a different file with that name stops the release. If a draft from an earlier attempt is there for another commit, Coodoo doesn't publish it; delete the draft on GitHub then. If GitHub Actions builds the app, Coodoo first sets only that version label, so the workflow knows what to build. That label always goes on the newest commit that's already on GitHub. If the label already points at another commit on this computer, the release stops: that way no code ever goes to GitHub that wasn't there yet.

With **Stop**, Coodoo stops at once: the build command and everything it started, and uploads and downloads in progress. A draft release on GitHub is then not published. Coodoo doesn't stop a workflow that's already running on GitHub Actions; you can cancel that on GitHub itself.

Under **Earlier releases** you see what has already been released.

> **Note:** A file that is already in a release is never replaced, and Coodoo never deletes anything. Want to release a version to GitHub again? Let the autopilot set a new version first.
