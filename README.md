# Flick

Flick is a gesture launcher for Android. Draw a shape, choose what it opens, and you’ve made a shortcut in your own handwriting. Flick recognises the shape on your phone.

[![Download Flick for Android](assets/download-button.svg)](https://github.com/ibfavas/Flick/releases/latest/download/flick.apk)

**Android 8.0 and up** · [What’s new in v2.0.0](https://github.com/ibfavas/Flick/releases/tag/v2.0.0) · [Previous releases](https://github.com/ibfavas/Flick/releases)

🎬 **From a doodle to a flashlight.** Here’s how to set up a lightning bolt and use it to turn on the light.

https://github.com/user-attachments/assets/b2c29a7a-292b-46d5-abea-824a9c4deda1

[🚀 Try it](#your-first-gesture) · [🎯 What you can launch](#what-can-i-launch) · [🧠 How recognition works](#how-recognition-works) · [🎨 Customise Flick](#make-it-yours) · [❓ FAQ](#common-questions)

## Your first gesture

To make the shortcut from the video:

1. On **Home**, choose **Actions** and tap **+**. Draw a lightning bolt with your finger.
2. Give it a name, choose **Flashlight on**, and save it. One sample is enough. If your bolt looks a little different when you draw with your thumb, you can save that version too.
3. Put a Flick widget on your home screen or add the Flick tile to Android’s Quick Settings. Tap either one to open the pad.
4. Draw your bolt again. You’ll see the action’s name as a wave crosses the pad, then the flashlight comes on.

## What can I launch?

| Tab | Try this |
| --- | --- |
| 📱 **Apps** | Draw a spiral to open your music player. |
| ⚡ **Actions** | Draw a bolt for the flashlight or a triangle to play or pause music. |
| 🌐 **Webpages** | Draw a wave to open your local surf forecast in the browser. |
| 👤 **People** | Draw an **M** to call Mum. Use her contact photo or pick your own icon. |

<details>
<summary>⚙️ All phone actions</summary>

Turn the flashlight on or off, open the camera, play or pause media, lock the screen, take a screenshot, open Wi-Fi or Bluetooth settings, or toggle Do Not Disturb. Screen lock and screenshots use Flick’s accessibility service. For Do Not Disturb, Android will ask you to grant access.

</details>

## How recognition works

Imagine you’ve saved two gestures. One is an **L**. The other starts with the same **L**, then adds a crossbar. When you lift your finger after the first stroke, Flick gives you up to **900 ms** to start the crossbar. Pause there and the **L** runs. Draw the crossbar and Flick checks the whole shape. A spiral that shares neither opening can go straight to recognition.

Flick compares each drawing with the samples for your enabled gestures. You can save **up to three samples per gesture**. When you record a shape that resembles one you already use, Flick lets you keep it or redraw it. At launch time, the winning gesture needs a clear lead over the runner-up.

If you want more leeway for everyday variations, move **Settings → General → Match strictness** towards loose. Move it towards strict if small differences matter to you. Successful launches also help Flick accept a slightly imperfect version of a familiar shape.

<details>
<summary>🔬 Inside the two-pass matcher</summary>

1. **Prepare the shape.** Flick resamples the path to 96 points and normalises its size and position. It checks the drawing in both directions. Differences in orientation and stroke count can reduce the score.
2. **Compare complete paths.** The first pass compares corresponding points and also uses banded dynamic time warping (DTW). DTW lets a corner or curve line up even if it falls slightly earlier along one path.
3. **Retry an incomplete path.** If the first pass finds no match, open-ended DTW can skip up to 24 saved points at either end. Each skipped point carries a penalty. This can recover a gesture when you lift your finger a little early.
4. **Apply experience.** If ordinary recognition still misses, a previously successful gesture can qualify for a slightly lower threshold. The allowance grows over its first ten learned uses and then stops. The closest competing gesture still counts when checking ambiguity.

[Read the recogniser](app/src/main/java/com/ibfavas/flick/gesture/Recognizer.kt) · [Read the adaptive matching logic](app/src/main/java/com/ibfavas/flick/gesture/LibraryMatcher.kt)

</details>

## Drawing pads

The **full-screen pad** gives you room to draw. For a smaller pad over the app you’re using, turn on **Settings → Overlay → Drawing pad style** to switch to **Card**.

In either pad, the guides disappear as soon as you touch down. A match shows the target at the top during a **650 ms** wave animation. If you miss, the stroke flashes red and clears so you can try again. A second miss closes the pad. Tap **X** any time to dismiss it yourself. Matches and misses each have their own vibration, which you can turn off under **Haptic feedback**.

## Make it yours

- 🎨 **Pick an accent.** Lime, Emerald, Cyan, Sapphire, Amethyst, Ruby, Copper and Champagne Gold carry through to the controls, your strokes, the visible widgets and even the dot over the *i* in Flick.
- 🎚️ **Adjust the pad.** In **Settings → Overlay**, change the stroke width, background blur, opacity and how long an idle pad stays open.
- 📲 **Choose a widget.** The round **1×1** opens the pad. The invisible **2×1** gives you a tap area that leaves your wallpaper visible. On the wide **3×1**, tap **Draw a gesture** to open the pad or the expand button to open Flick itself.

## Your gesture library

**Home** shows how many gestures you’ve saved, how many different apps they open and how often you’ve used them. In **Gestures**, each row shows the shape, its target and the number of samples. Tap ▶ to test one, or long-press the row to edit, duplicate or delete it. The **⋮** menu has the same options. Deleted the wrong one? Tap **Undo** while the message is on screen.

Sort the list by name, creation order or **Most used**. Open **📊 Stats** for totals and counts per gesture, or **🕘 History** to see what you launched and when.

## Back up your gestures

Turn on **Auto backup** to include your library in Android’s backup and restore. This uses the backup service enabled on your device.

For a copy you can move yourself, export a JSON file from Settings. It includes the names, drawings, targets, contact thumbnails and enabled states. Importing merges these into your library and reports duplicate names or invalid entries. Names are compared without regard to case or surrounding spaces. Usage counts and history stay on the original device when you transfer gestures this way.

## Common questions

<details>
<summary>🟢 Why does Home say “Inactive” when my gestures work?</summary>

That dot tracks Flick’s optional accessibility service. If you use **Lock screen** or **Take screenshot**, turn it on in **Settings → Permissions → Accessibility service**. App launches, webpages and contact calls work with the service off.

</details>

<details>
<summary>✍️ Flick mixes up two of my gestures. What should I try?</summary>

Give the shapes a difference you can draw reliably with your thumb. An open zigzag and a closed loop are easier to tell apart than two loops with slightly different tails. If one shape varies naturally, open it and fill an empty sample slot with the way you usually draw it.

</details>

<details>
<summary>📱 I’m upgrading. Where are my contact gestures and Flows?</summary>

Create new call gestures in **People**. Older WhatsApp bindings are still under **Actions**. Flows were removed in 2.0.

</details>

## Build Flick

<details>
<summary>🛠️ Local build instructions and Android versions</summary>

Use JDK 17, Android SDK platform 35 and Build Tools 35.0.0. The manual release script uses Kotlin CLI 2.0.21, the matching Compose compiler plugin, aapt2, d8 and apksigner. With the toolchain, dependencies and signing configuration in place, run:

```sh
tools/build-manual.sh
```

The signed APK is written to `build/flick-release.apk`. For a Gradle debug build, use `./gradlew assembleDebug`. Gradle release signing accepts `flickStoreFile`, `flickStorePassword`, `flickKeyAlias` and `flickKeyPassword`.

| Package | Version | Minimum SDK | Target SDK |
| --- | --- | --- | --- |
| `com.ibfavas.flick` | 2.0.0 (26) | 26 | 35 |

[Manual build script](tools/build-manual.sh)

</details>

[⬆ Back to top](#flick) · [Report an issue](https://github.com/ibfavas/Flick/issues) · [Apache License 2.0](LICENSE)
