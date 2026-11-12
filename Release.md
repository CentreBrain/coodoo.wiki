A **release** is a version of your app that you put out: with a version number, a label on GitHub and the files people can download. You do this on the **Release** page.

## Version numbers

Coodoo keeps track of version numbers using **semantic versioning**: `1.4.2` means major version 1, feature version 4, fix version 2.

- After every goal, Coodoo bumps the number of each part that changed and writes what's new in `CHANGELOG.md`. This is on under **Autopilot settings → Keep track of version numbers**.
- The numbers are in `.coodoo/versions.json`, the only team memory file that does go into git.
- On the dashboard you see them under **Components**.

## Changelog for users

`CHANGELOG.md` is technical. Next to it, Coodoo writes a changelog for the people who use your app with every new version: only what they notice, in plain language, grouped under New, Fixed and Improved.

- Pick the languages under **Autopilot settings → Changelog for users**. Dutch is the default. A language you add later gets an entry from the next version on; older versions can be filled in on the [Changelog](Changelog) page.
- Each language has its own file: `changelog/nl.md`, `changelog/en.md` and so on, newest version first. The files go into the version commit.
- When users notice nothing in a version, for example with maintenance only, the entry has one neutral line.
- When writing fails, the version still goes ahead. Coodoo records the missing entry in `.coodoo/versions.json`.
- A release on GitHub uses this changelog as its release text: in Coodoo's language when your project has it, otherwise in the first language you picked.

## One-time setup

The first time, click **First, a one-time setup**. You answer a few questions:

### From which branch?

The branch you release from, usually `main`.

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
| **.NET** | Every platform from any computer, except WPF and Windows Forms (Windows only) |

Each platform shows whether it works **On this computer**. What can't be built here, Coodoo skips in a release; you build that on another computer, or with GitHub Actions. Flutter and .NET builds go into the release as a zip.

### Signing

A signed app opens without a warning from macOS or Windows. Choose per platform which certificate goes with it:

- **macOS: Developer ID**, to sign the app;
- **macOS: notarization by Apple**, so macOS opens it without questions;
- **Windows: code-signing certificate**.

Coodoo can sign for **Electron (electron-builder)**, and for macOS with **Tauri**. Without a certificate the app is still built, just not signed.

You add the certificates themselves under **Settings → Certificates**. They're for all your projects. You choose a file for each (a .p12 or .pfx with its password, or for notarization a .p8 key with the Key ID and the Issuer ID). Coodoo checks that the password fits and keeps the file and password encrypted in Coodoo's vault. Through coodoo-settings they reach your other linked computers too. Coodoo never shows them again; while building they sit briefly in a shielded temporary folder, which is removed afterwards.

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

## A mobile app (Android and iOS)

If your project has a mobile app (Tauri v2, Expo, React Native, Flutter or an Android project), **How is the app built?** shows a **Mobile** block. Choose **Android**, **iOS** or both.

### Android

Coodoo builds an **AAB** for Google Play and an **APK** to install yourself, with the release's version number.

Every Android app is signed with an **upload key**:

- **Make upload key**: Coodoo makes one and puts it in the [Project vault](Project-vault). It never goes into your project, and through the shared vault it's on your other computers too.
- **I already have a key**: if your app is already in Google Play, choose the key file you already use there and fill in its password. Coodoo checks it and puts it in the vault.

Need another key? Click **Use another key**. If your app is already in Google Play, only do this once Google has approved your new upload key: with a different key, Google won't accept your updates. Coodoo keeps the old key in the vault as the previous key; **Put previous key back** brings it back. Coodoo shows the key's SHA-1 fingerprint, which you need in Google Play and Firebase.

Install Android in the [Phone panel](Phone) first, if you haven't yet.

### iOS

For this you need:

- a **Mac with Xcode** from the App Store (the Command Line Tools aren't enough);
- an **Apple Developer account**;
- an **App Store Connect API key** in Coodoo's certificates (the same kind as for notarizing a macOS app);
- your **Team ID** (on developer.apple.com under Membership).

Xcode then takes care of certificates and profiles itself. Coodoo builds an **IPA** and sends it to **TestFlight**, where it shows up after Apple has processed it, usually in about fifteen minutes. If your project needs CocoaPods, Coodoo installs it with Homebrew.

## When a build fails

If building fails, Coodoo has an agent find out right away what went wrong. You see it under the message on the Release page, first as **is finding out what went wrong…**, then with:

- **What went wrong**: the cause, in plain language;
- **How to fix it** or **How the team fixes it**: the steps.

The agent reads the log and your project, but changes nothing. Keys and passwords are already shown as `REDACTED` in the log, so it doesn't see them.

If the fix is in your project's code or build settings, there's a **Let the team fix it** button. It puts the fix in the queue as a goal; then start the autopilot and try the release again. If it's outside your project (a missing program, a certificate, signing in), the agent tells you what to do.

## Releasing a version

1. Click **Release a new version**.
2. **Which version will this be?** Coodoo makes a suggestion based on what changed (**recommended**). Or choose yourself: **Big change**, **New features**, **Fixes only**, the **Current version**, or **Enter it yourself**.
3. **Where to**: pick the destination.
4. Click **Release**.

Coodoo then goes through: **Check** → **Set version** → **Build** → **Version label on GitHub** → **Upload**. Files first go to a draft release, which is only published once everything has succeeded.

Under **Earlier releases** you see what has already been released.

> **Note:** A file that is already in a release is never replaced, and Coodoo never deletes anything. Want to redo a release? Release a new version.
