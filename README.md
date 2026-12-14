# large-withdrawal-guard

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

Asks a trader for a face check only when a risk rule fires, so most sessions are never interrupted. Adds a liveness-gated selfie to withdrawals above a limit.

> Still being filled in. The roadmap below is what I intend to do next.

## Features

- Readable risk rules in plain Kotlin
- State machine: idle, need face, checking, cleared, blocked
- A match for someone else is a block
- Works with any sign-in you already have

## Quick start

1. Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
2. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
3. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
4. Deploy to a phone, not an emulator.
5. Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.85 | similarity needed to count as the same trader |
| `Policy.LIVENESS` | 0.70 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 30 | seconds before the same trader can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `RiskRules.kt`
- `StepUpViewModel.kt`
- `Ui.kt`

## Roadmap

- [x] Readable risk rules in plain Kotlin
- [ ] Load rules from a JSON file so they can change without a release
- [ ] Add a velocity rule (too many events per hour)
- [ ] Log rule hits for tuning
- [ ] Unit tests for each rule

## Related

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.

## License

MIT. See `LICENSE`.
