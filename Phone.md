When you build a mobile app, you see it live in the **Phone** panel, next to your work: on a virtual Android phone or on your own Android phone. You can tap, swipe and type on it, just like on a real phone.

This works for apps made with **Expo**, **React Native**, **Flutter**, **Tauri v2** and for plain **Android projects** (Kotlin or Java). iOS comes later.

## Once: installing Android

1. Open a project and click **Phone** on the right.
2. Read the licence terms of Google's Android SDK (via **Read them**) and tick that you agree.
3. Click **Install Android**.

Coodoo then installs Google's official Android tools, the emulator, a phone image and a virtual phone. That's a few GB, once, and can take a while. If Coodoo has no Java 17 or newer yet, it installs Java 21 as well.

If you already have Android Studio, Coodoo uses its tools and only adds the virtual phone.

## Using the phone

- **Start the phone** switches the virtual phone on. The first time takes a while.
- **Click** the screen to tap, **drag** to swipe. Click the screen and **type** to enter text; Enter and Backspace work too.
- Below the screen are **Back**, **Home**, **Recent apps** and **Rotate**.
- **Switch off** turns the phone off. It also goes off when you quit Coodoo.

## Linking your own phone

Want to test your app on a real phone? Click **Link a phone** at the top of the panel. Once, turn on developer options on your phone: go to **Settings › About phone** and tap **Build number** 7 times.

- **With a cable**: in **Developer options**, turn on **USB debugging** and connect the phone with a USB cable. Tap **Allow** on your phone.
- **QR code** (Android 11 or newer): in **Developer options**, turn on **Wireless debugging**, tap **Pair device with QR code** and scan the code in Coodoo. Your phone and computer have to be on the same Wi-Fi network.
- **With a code** (Android 11 or newer): under **Wireless debugging**, tap **Pair device with pairing code** and copy the IP address with port and the six-digit code into Coodoo.

Linked phones appear at the top of the panel next to **Virtual phone**. Click one: you see its screen in Coodoo and can tap, swipe and type on it. **Build and start** puts your app on the phone you chose. **Disconnect** unlinks a phone on Wi-Fi; for a phone on a cable, unplug the cable.

Menu names can differ a little per brand.

## Coodoo looks along on the phone

The agents can look at and operate your app on the phone themselves: take a screenshot, read the buttons and texts on the screen, tap, scroll, type, and read your app's errors and crashes. So the chat can look at a screen when you ask "what's wrong with the sign-in screen?", and the team can check what it changed in your app.

- Your app has to be on the phone: click **Build and start** first.
- By default the agents only use the **virtual phone**.
- Your **own phone** only when you choose it and switch on **Coodoo may operate this phone**. That lasts until you disconnect it or close Coodoo.
- Even then they stay **in your app**. If another app is in front, such as the home screen, WhatsApp or Settings, Coodoo doesn't tap and opens your app again. They can't use Home or Recent apps.
- They only type made-up test data, never a key from the vault.
- **After every task the team walks through your app itself**, just like with a web app. Coodoo puts the newest version on the phone, or reloads it if it's already running. Then it opens the app, scrolls through the first screen and taps through the tabs at the bottom, with a screenshot of each screen. A crash, an empty screen or errors in the log go to the developer and the reviewer. If there's no phone the agents may use, Coodoo starts the virtual phone. If **Start and look at the app** is off in the autopilot settings, Coodoo skips this.
- While an agent operates the phone, you see what it does at the top of the panel. **Stop** keeps every agent off the phone until you click **Allow again**.

**When something goes wrong**

If the check on the phone doesn't work, Coodoo skips it with a short reason in the log. The work always carries on.

- **No phone available:** the virtual phone didn't start within 5 minutes, or your own phone is disconnected or its switch is off. Start the virtual phone in this panel, or switch **Coodoo may operate this phone** on again.
- **You stopped Coodoo on the phone:** after **Stop**, Coodoo stops tapping and scrolling at once. Click **Allow again** to let the check run next time.
- **The phone has another version of the app:** click **Remove old version and build again** (see below).
- **Building took longer than 20 minutes:** Coodoo doesn't wait any longer. Look at **Output** to see where the build got stuck.
- **The phone gave no answer:** each step on the phone may take a minute, the whole check 40 minutes. Then Coodoo stops. Restarting the virtual phone often helps.
- **Coodoo couldn't be reached:** if Coodoo is closed while an agent uses the phone, or Coodoo gives no answer, the agent gets one short sentence, such as "Coodoo is not reachable. Is Coodoo still open?". It holds no address or key. The agent can try again later.
- **Crashes of other apps** on your own phone never go into the report. Coodoo blanks out keys and passwords in your app's error messages.

## Building and starting your app

Below the phone it says which kind of app Coodoo sees in your project and which phone it goes to. Click **Build and start**:

- **Expo**: Coodoo starts your app in Expo Go on the phone. If your project has a dev build (`expo-dev-client`), Coodoo builds that.
- **React Native**: with `react-native run-android`.
- **Flutter**: with `flutter run`. **Reload** shows changes right away. Flutter has to be on your computer.
- **Tauri v2**: with `tauri android dev`. Coodoo installs Rust and the Android NDK if they're missing.
- **Android project**: Coodoo builds and installs the app with Gradle and opens it.

**Installing Rust doesn't work?** Then **Output** says in one sentence what went wrong. Coodoo leaves no half-installed Rust behind and changes nothing on your computer. For **no connection** or **took too long**: check your internet or VPN and start the app again. For **a server error** or **a checksum that differs**: try again later. If **Rust's Android parts** couldn't be added, the same applies; the details are just above it in **Output**. If you installed Rust yourself (with rustup), Coodoo uses that one.

With Expo, React Native and Tauri, the agents' changes show up by themselves. **Output** shows what happens during the build. If it doesn't work, it says why there. **Ask Coodoo** sends the message to the chat, so Coodoo helps you fix it.

If the app is already on your phone with a different signature, for example from the Play Store, Android can't replace it. Coodoo tells you and offers **Remove old version and build again**. That app's data on your phone is lost then.
