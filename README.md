# Heckle

You schedule the things you keep putting off, and a character of your choosing calls you out when the time comes.

[Full write-up on tpiro.dev](https://tpiro.dev/heckle) · iOS and Android, in private release

> This repository is a description of the app. The source is private.

<p>
  <img src="https://tpiro.dev/assets/heckle/heckle-record.jpg" width="220" alt="The record" />
</p>

## What it does

Pick a persona, a time window and how hard they should push. When the time comes your phone gets a line written for you, in that character's voice, and you answer from the lock screen. Ignore it and the next one is hotter.

Kept days build streaks and ranks, and each month ends with a recap chapter.

## What's interesting in the code

- **Lines written from your own history.** Each line comes from Claude Haiku, called from the server. The prompt is built from the persona's voice, the intensity, your streak and rank, recent sessions, and the lines you starred or voted down.
- **Never silent.** Every generated line is checked and can be rewritten twice. If generation fails, the server falls back to that persona's starred or recent lines.
- **Answered from the lock screen.** The notification buttons call the backend from a background isolate, so an answer works without opening the app.
- **Native widgets on both platforms.** A Kotlin widget on Android and a SwiftUI one on iOS read what the Flutter app writes for them, and switch to a live state with the same answer buttons.
- **Sent once, on time.** A job runs every minute and claims each due callout in a transaction, so two runs can never send the same one twice.

## Built with

| | |
|---|---|
| App | Flutter with Riverpod and go_router |
| Native | Kotlin and SwiftUI home-screen widgets |
| AI | Claude Haiku through the Anthropic API, server-side only, with structured output |
| Backend | Firebase: Firestore, Auth, Storage, Cloud Functions, Cloud Messaging, Crashlytics |
| Release | Codemagic builds to TestFlight and Play internal testing |
| Tests | About 59 backend tests and an end-to-end flow on the Firebase emulator |
| History | 28 commits since October 2026, version 1.0.4 |

## Contact

I'm happy to walk through the code on a call. [tpiro.dev](https://tpiro.dev)
