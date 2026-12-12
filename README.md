# Ticket resale check on Android

Ties a resold ticket to the new holder at the door. This repo is the Android version (Kotlin).

The reseller re-registers the ticket with a selfie, matched again at entry.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Running it

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Small PRs welcome. Nothing here is set in stone.
