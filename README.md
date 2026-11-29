# Video Call App

Video calling on Android, built on the [Stream Video SDK](https://getstream.io/video/sdk/android/)
with Jetpack Compose and Koin.

## What it does

- A connect screen: enter a name and connect to Stream as that user
- Join a shared call room, with Stream's Compose `CallContent` UI for video, audio and controls
- Disconnect cleanly, removing the Stream client
- A Firebase Remote Config value read on the connect screen, as a remote-config hook

## How it's built

- **Kotlin + Jetpack Compose**
- **Stream Video SDK** (`stream-video-android-core` + `ui-compose`)
- **Koin** for dependency injection (`AppModule.kt`)
- **Unidirectional state** — each screen has a `State` and an `Action` type (`ConnectState` /
  `ConnectAction`, `VCState` / `VideoCallAction`) handled by its ViewModel
- **Firebase Remote Config**

## Run it

1. Create a Stream account and an app, and put its API key and a user token into
   `GuriVidCallApplication.kt`, where the `StreamVideoBuilder` is created.
2. The repo includes `app/google-services.json` for its Firebase project; to use your own, replace it.
3. Run `app` on two devices or emulators to see a call.

---

Part of my portfolio — [gurdeepsaini.com/projects](https://www.gurdeepsaini.com/projects)
