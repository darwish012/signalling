# Signalling, Milestone 1: Email and Password Login App (Android)

Milestone 1 of the signalling project: a small Android application written in Kotlin that registers and signs in users with Firebase Authentication (email and password). The repository holds the Android Studio project as a zip archive and a screenshot of the Firebase console showing the registered users.

## What is implemented

- `LoginActivity` (launcher screen): email and password fields, a login button and a register button. Empty fields are rejected; a successful `signInWithEmailAndPassword` opens the next screen.
- `reg` (registration screen): name, email and password fields; `createUserWithEmailAndPassword` creates the account and returns to the login screen.
- `afterlogin`: the screen shown after a successful login; it displays one image.
- Build setup: Kotlin, view binding, `firebase-auth` 22.2.0, `compileSdk` and `targetSdk` 33, `minSdk` 24, package `com.example.yarab`.

## Files

| File | Description |
| --- | --- |
| `yarab.zip` | The Android Studio project (`yarab`): sources under `app/src/main`, Gradle files, and the Firebase configuration file `app/google-services.json`. |
| `alllllllllllllllllllllllllllllllll.JPG` | Screenshot of the Firebase console Authentication page: four email/password users created on 20 and 21 October 2023. |

## How to run

1. Unzip `yarab.zip` and open the `yarab` folder in Android Studio; let Gradle sync.
2. The project includes a `google-services.json` that belongs to the original Firebase project. To use your own, create a Firebase project, add an Android app with the package name `com.example.yarab`, enable the Email/Password sign-in method, and replace `app/google-services.json` with your downloaded file.
3. Run the app on an emulator or an Android device (API 24 or newer).

## Author

Abdelrahman Darwish (GitHub: [@darwish012](https://github.com/darwish012))
