# Meowdoku Overlay (Android)

A floating cat button that sits over the game. Tap it and the app reads the board from the screen, solves it, and draws a cat on every square where one belongs. Tap again to clear.

Everything runs on the phone. Nothing is uploaded.

## Get the APK (no Android Studio)

1. Create a new GitHub repository and upload everything in this folder, keeping the structure (including the hidden `.github` folder).
2. Open the repository's **Actions** tab. The **Build APK** workflow runs on every push. You can also start it with **Run workflow**.
3. When it finishes (about 3 to 5 minutes), open the run and download the **meowdoku-overlay-apk** artifact. Unzip it to get `app-debug.apk`.
4. Copy the APK to your phone and open it. Allow "install unknown apps" for your file manager or browser when asked.

## Use it

1. Open **Meowdoku Overlay** and tap **Start**.
2. Allow **Display over other apps**, notifications, and screen capture. On the capture prompt choose the entire screen, or the Meowdoku app if offered.
3. Open Meowdoku and a purple cat button appears. Tap it on a level. Markers show where to place cats. Cats already on the board are left alone.
4. Tap the button again to clear the markers. Drag it to move it. Stop the overlay from the notification or the app.

Android asks for screen-capture permission again each time the overlay is restarted. That is an Android rule.

## Files

| Path | What it does |
|---|---|
| `app/src/main/java/.../Core.kt` | Board reader and solver (plain Kotlin, no Android classes) |
| `app/src/main/java/.../OverlayService.kt` | Screen capture, floating button, drawing the markers |
| `app/src/main/java/.../Views.kt` | The button and the marker layer |
| `app/src/main/java/.../MainActivity.kt` | Permission screen |
| `tools/CoreTest.kt` | Laptop test for `Core.kt` |
| `.github/workflows/build.yml` | Builds the APK on GitHub |

## What was tested, and what was not

- `Core.kt` was compiled and run on your Level 14 screenshot: same regions and the same unique solution as the Python and web versions, in about 40 to 70 ms.
- It also read 40 generated boards (5x5 to 12x12, with placed cats and X marks) correctly.
- **The Android parts have not been built or run.** The environment they were written in could not reach the Android build servers. The first GitHub build may report a compile error, and the first run on a phone may need a fix. Send me the error or a description and I will correct it.
- Detection of cats already placed has only been tried on drawn stand-ins. If it misreads one, the app retries without placed cats, so you may see a marker on a square that already has a cat.

## Limits

- Portrait only. Rotating the phone while the overlay runs is not handled.
- If the game or Android blocks screen capture, the frame comes back black and the app says no board was found.
- The markers are drawn for you to follow. The app does not tap squares for you.
