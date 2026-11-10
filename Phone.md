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

## Building and starting your app

Below the phone it says which kind of app Coodoo sees in your project and which phone it goes to. Click **Build and start**:

- **Expo**: Coodoo starts your app in Expo Go on the phone. If your project has a dev build (`expo-dev-client`), Coodoo builds that.
- **React Native**: with `react-native run-android`.
- **Flutter**: with `flutter run`. **Reload** shows changes right away. Flutter has to be on your computer.
- **Tauri v2**: with `tauri android dev`. Coodoo installs Rust and the Android NDK if they're missing.
- **Android project**: Coodoo builds and installs the app with Gradle and opens it.

With Expo, React Native and Tauri, the agents' changes show up by themselves. **Output** shows what happens during the build. If it doesn't work, it says why there. **Ask Coodoo** sends the message to the chat, so Coodoo helps you fix it.

If the app is already on your phone with a different signature, for example from the Play Store, Android can't replace it. Coodoo tells you and offers **Remove old version and build again**. That app's data on your phone is lost then.
