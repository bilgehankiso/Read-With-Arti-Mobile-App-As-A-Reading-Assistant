# Read With Arti

## Project Overview

Read With Arti is an Android reading-practice application. It stores stories and user data in Firebase and lets a
user read a selected story aloud for word-by-word comparison and spoken feedback.

## Features and Flow

- Account registration/login and profile screens.
- Story browsing/search plus story add, edit, and delete activities, including admin screens.
- `SpeechToStoryActivity` starts Android speech recognition, compares recognized words with the selected story,
  records mismatched words, and uses Android Text-to-Speech to speak a selected word.

## Technology Stack

- Java and Android; compile/target SDK 32, minimum SDK 28.
- Gradle Wrapper 7.5.
- Firebase Authentication 21.0.3, Realtime Database 20.0.4, and Storage 20.0.1.
- Android platform `SpeechRecognizer` and `TextToSpeech`; no separate NLP/AI model dependency is declared.

## Repository Structure

- `app/src/main/java/com/example/readwitharti/`: activities, story/user models, adapters, and speech workflow.
- `app/src/main/res/`: layouts, text, icons, and app resources.
- `app/src/test/` and `app/src/androidTest/`: sample test classes.
- `app/build.gradle`, `gradlew`, and `settings.gradle`: Android build setup.

## Setup and Run

Open the project in Android Studio with SDK API 32. Configure the Firebase Android app and place the generated
`google-services.json` in `app/` (not included in this repository). Build and test with:

```sh
./gradlew assembleDebug
./gradlew test
```

Reading practice requires microphone permission, a device speech-recognition service, and network access for
Firebase.

## Architecture and Integrations

Activities use Firebase Authentication for accounts and Firebase Realtime Database/Storage for app content.
`SpeechToStoryActivity` delegates speech recognition and speech output to Android platform services; the
manifest declares `RECORD_AUDIO` and internet access.

## Roadmap and Known Limitations

- The comparison is a direct word-position comparison, not phonetic scoring or a trained speech/NLP model.
- Included tests are sample tests and do not cover story or speech workflows.
- No TODO/FIXME markers were found in the application source.

## Verification Required

Firebase schema/rules, available speech-recognition languages, and behavior on target devices need confirmation.
The following project documents are retained from the original README:

- [Requirements Analysis Document](https://www.researchgate.net/publication/370769464_Requirements_Analysis_Document_of_Read_With_Arti)
- [System Design Document](https://www.researchgate.net/publication/370769480_System_Design_Document_of_Read_With_Arti)
- [Bachelor's Thesis](https://www.researchgate.net/publication/370766715_Thesis_of_Read_With_Arti)
