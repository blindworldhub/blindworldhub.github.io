title: Smart TTS privacy policy
description: What Smart TTS does with your data: speech stays on your phone, nothing is sold or shared, and reports are sent only when you agree.
---
Last updated: 4 December 2026

Smart TTS is a speech app for blind and visually impaired people, made by Muhammad Waqas (Blind World Hub). I made it for myself and my friends first, and I treat your privacy the way I want mine treated. This page explains, in plain words, what the app does with your data.

## The short version

- Smart TTS never sends the text it reads aloud to the internet.
- Smart TTS has no account, no sign up, no advertising and no tracking.
- I never sell or share your data with anyone.
- A problem report or a log leaves your phone only when you agree to it or send it yourself.

## Speech

Smart TTS works as a speech engine for your screen reader and other apps. The text it reads is spoken by the voice engines installed on your phone, such as Speech Services by Google. Smart TTS does not send that text anywhere. Those voice engines are separate apps; some of them can use online voices, and their own privacy policies apply to them.

To tell languages apart, Smart TTS (version 1.7.3 and newer) uses Google's language identification (ML Kit), which is built into Smart TTS and works only on your phone. The text is not sent anywhere, and the way ML Kit could send usage figures to Google is switched off in Smart TTS, so ML Kit sends nothing either.

Since version 1.7.4, Smart TTS also has its own model of languages that share their letters, such as Urdu, Punjabi, Saraiki, Sindhi, Hindi, Marathi, Nepali and Bengali. It is built into the app, works only on your phone, and sends nothing anywhere.

Since version 1.7.5, Smart TTS has its own voices (Piper voices made by others and published on Hugging Face). None of them is in the app: a voice is downloaded from Hugging Face (huggingface.co) only when you press Download for it on the Voices page. Like any download, Hugging Face sees your internet address; nothing about you and nothing of the text you listen to is sent. The voice stays in the app's private storage, speaks on your phone without the internet, and you can remove it at any time.

When the helper is on and you gave some apps their own settings (Settings for each app), Smart TTS uses the helper to know which app is open, only to use that app's settings; this stays on your phone.

To make speech start faster, Smart TTS can keep the sound of a few words ready for a short time, in the phone's memory. Since version 1.7.4, short pieces of up to 40 letters that you heard at least twice, such as button names or "Screen locked", are also kept as sound in the app's private cache folder, so they are said at once after a restart. Only the sound is kept, under a one-way code: never the text, and never a piece with a number of four digits or more. No other app can read this folder; it holds at most 60 MB, a piece not used for 30 days is deleted, you can empty it at any time (Clear cache in the app's settings), and it is removed with the app. Nothing of it is ever sent.

## The Smart TTS helper (accessibility service)

The helper is an optional accessibility service. You turn it on yourself in Android's settings, under Accessibility, and you can turn it off there at any time. While it is on, it:

- reads new notifications of calls, payments and verification codes, so Smart TTS can say them, also with the screen off;
- reads the call screen while a call is ringing, only to find out who is calling;
- reads the words of the screen in front of you, only so their sound is ready before you reach them;
- notes which app is open, only to use the settings you gave that app (Settings for each app).

The helper never presses, types or changes anything on your screen. What it reads is used only on your phone, in the moment, and is not kept or sent.

## Phone calls

Announcing calls is optional and off until you turn it on. When you do:

- the Phone permission tells Smart TTS that a call is ringing;
- the Contacts permission is used only to find the saved name of the person who is calling;
- on Android 10 and newer, Smart TTS can be chosen as the caller ID app (Call screening). It receives the number of an incoming call only to say who is calling. Every call rings as usual; nothing is blocked or changed.

Names and numbers are never written to a log and never sent anywhere.

## Messages and polls from the developer

Now and then Smart TTS asks the Blind World Hub server whether there is a message or a poll for its users. When you answer a poll, your answer is sent together with a random number that Smart TTS made on your phone, so one phone counts once. That number is not linked to your name, your phone number or your Google account.

## Problem reports

The first time something goes wrong, Smart TTS asks whether it may send problem reports. You can change your answer later in Settings. A report contains:

- what went wrong, and the last technical lines of the app's own log;
- the app version, the phone's make and model, and the Android version;
- the same random number described above, so reports from one phone can be grouped.

Before a report is sent, the spoken text, names, long numbers and e-mail addresses are taken out of it. Reports travel encrypted (HTTPS) to the Blind World Hub server, are used only to find and fix problems, and are kept only as long as they are needed for that.

## Log for help

"Keep a log for help" is off until you turn it on. The log stays on your phone. You decide what happens with it: share it, save it, or send it to me. When you send it to me, you can choose to include the recording of what Smart TTS said (the sound log), and, only when you tick Include spoken text, the words that were spoken. If you send it, it is used only to help you, and only I can read it. You can delete the log at any time from the app.

## Permissions

- Internet: messages and polls, and problem reports or a log when you agree.
- Notifications: messages from the developer.
- Phone and Contacts: only for announcing calls, as described above.
- Usage access (optional): to tell which app is on screen, for the settings you make for each app.
- Audio settings and vibration: for sound routing, such as speech on the phone's speaker while Bluetooth plays music.

Smart TTS does not read your SMS, your files, your photos or your location, and it does not use the microphone.

## Children

Smart TTS is not made for children under 13 and does not knowingly collect data from them.

## Your choices

You can turn off the helper, call announcements, problem reports and the log at any time. Uninstalling Smart TTS removes everything it kept on your phone. To have a report or a log you sent deleted, write to me and I will delete it.

## Changes to this policy

If this policy changes, the new version will be published on this page, with a new date at the top.

## Contact

Muhammad Waqas, Blind World Hub. E-mail: [blindworldhub786@gmail.com](mailto:blindworldhub786@gmail.com). You can also reach me through the [Contact page](/contact/).

## Open data and licenses

Smart TTS's own language model was trained on open data: the PALI data of Perso-Arabic scripts by Sina Ahmadi and others ([github.com/sinaahmadi/PersoArabicLID](https://github.com/sinaahmadi/PersoArabicLID), Copyright (c) 2023 Sina Ahmadi, MIT License), and the native-script data of IndicLID by AI4Bharat ([github.com/AI4Bharat/IndicLID](https://github.com/AI4Bharat/IndicLID), released under CC0). Parts of these texts come from Wikipedia, available under the Creative Commons Attribution-ShareAlike License; the model file made from them is shared under the same license. Other languages are told apart by Google ML Kit's language identification, built into the app (ML Kit Terms of Service).

### Smart TTS voices (version 1.7.5 and newer)

The voices are Piper voices made by the people named below; each one is downloaded from Hugging Face only when you choose it, exactly as its makers published it, and keeps its own license. Voices under a non-commercial license (CC BY-NC-SA) are used only without payment, as Smart TTS itself is free. Makers of a voice who want it credited differently or removed from the list can say so through this website, and it will be done.

- Fasih (Urdu): by Ihor Shevchuk; recordings of the UAT data by mahwizzzz and of Muhammad Noman (rhasspy/piper-voices), license MIT, [huggingface.co/rhasspy/piper-voices/tree/main/ur/ur_PK/fasih/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ur/ur_PK/fasih/medium)
- Aegis (Urdu): by mahwizzzz (rhasspy/piper-voices), license MIT, [huggingface.co/rhasspy/piper-voices/tree/main/ur/ur_PK/aegis_female/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ur/ur_PK/aegis_female/medium)
- Pratham (Hindi): by PravalX; AI4Bharat IndicNLP data (rhasspy/piper-voices), license CC BY-NC-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/pratham/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/pratham/medium)
- Priyamvada (Hindi): by PravalX; AI4Bharat IndicNLP data (rhasspy/piper-voices), license CC BY-NC-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/priyamvada/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/priyamvada/medium)
- Rohan (Hindi): by IIT Madras Indic TTS data (Hindi male) (rhasspy/piper-voices), license IIT Madras Indic TTS license, [huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/rohan/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/rohan/medium)
- OpenSLR (Marathi): by Google crowd-sourced recordings on OpenSLR and CMU Indic (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/mr/mr_IN/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/mr/mr_IN/google/medium)
- OpenSLR (Bengali): by Google crowd-sourced recordings on OpenSLR and CMU Indic (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/bn/bn_BD/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/bn/bn_BD/google/medium)
- Chitwan (Nepali): by OHF-Voice voice datasets (rhasspy/piper-voices), license CC0, [huggingface.co/rhasspy/piper-voices/tree/main/ne/ne_NP/chitwan/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ne/ne_NP/chitwan/medium)
- OpenSLR (Nepali): by Google crowd-sourced recordings on OpenSLR (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/ne/ne_NP/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ne/ne_NP/google/medium)
- Seto Bagh (Nepali): by Wiseyak, license OpenRAIL, [huggingface.co/Wiseyak/piper_tts](https://huggingface.co/Wiseyak/piper_tts)
- Maya (Telugu): by IIT Madras Indic TTS data (rhasspy/piper-voices), license IIT Madras Indic TTS license, [huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/maya/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/maya/medium)
- Padmavathi (Telugu): by AI4Bharat IndicVoices-R data (rhasspy/piper-voices), license CC BY 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/padmavathi/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/padmavathi/medium)
- Venkatesh (Telugu): by AI4Bharat IndicVoices-R data (rhasspy/piper-voices), license CC BY 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/venkatesh/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/venkatesh/medium)
- OpenSLR (Tamil): by Google crowd-sourced recordings on OpenSLR and CMU Indic (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/ta/ta_IN/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ta/ta_IN/google/medium)
- Rasa female (Tamil): by tinisoft; AI4Bharat Rasa data, license CC BY 4.0, [huggingface.co/tinisoft/piper-ta_IN-rasa_female-medium](https://huggingface.co/tinisoft/piper-ta_IN-rasa_female-medium)
- Rasa male (Tamil): by tinisoft; AI4Bharat Rasa data, license CC BY 4.0, [huggingface.co/tinisoft/piper-ta_IN-rasa_male-medium](https://huggingface.co/tinisoft/piper-ta_IN-rasa_male-medium)
- Valluvar (Tamil): by Jeyaram-K, license Apache 2.0, [huggingface.co/Jeyaram-K/piper-tamil-voices/tree/main/ta_IN-ValluvarNeural-medium](https://huggingface.co/Jeyaram-K/piper-tamil-voices/tree/main/ta_IN-ValluvarNeural-medium)
- Arjun (Malayalam): by Indic TTS Malayalam speech corpus (rhasspy/piper-voices), license see its page, [huggingface.co/rhasspy/piper-voices/tree/main/ml/ml_IN/arjun/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ml/ml_IN/arjun/medium)
- Meera (Malayalam): by Indic TTS Malayalam speech corpus (rhasspy/piper-voices), license see its page, [huggingface.co/rhasspy/piper-voices/tree/main/ml/ml_IN/meera/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ml/ml_IN/meera/medium)
- OpenSLR (Gujarati): by Google crowd-sourced recordings on OpenSLR and CMU Indic (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/gu/gu_IN/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/gu/gu_IN/google/medium)
- OpenSLR (Kannada): by Google crowd-sourced recordings on OpenSLR and CMU Indic (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/kn/kn_IN/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/kn/kn_IN/google/medium)
- OpenSLR (Sinhala): by Google crowd-sourced recordings on OpenSLR and CMU Indic (rhasspy/piper-voices), license CC BY-SA 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/si/si_LK/google/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/si/si_LK/google/medium)
- Sinhala (Sinhala): by chan4lk, license MIT, [huggingface.co/chan4lk/piper-tts-sinhala](https://huggingface.co/chan4lk/piper-tts-sinhala)
- Dilu (Sinhala): by chaturadilan, license MIT, [huggingface.co/chaturadilan/dilu-tts/tree/main/onnx](https://huggingface.co/chaturadilan/dilu-tts/tree/main/onnx)
- Amir (Persian): by Datacula TTS data (rhasspy/piper-voices), license CC0, [huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/amir/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/amir/medium)
- Ganji (Persian): by Datacula TTS data (rhasspy/piper-voices), license CC0, [huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/ganji/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/ganji/medium)
- Ganji Adabi (Persian): by Datacula TTS data (rhasspy/piper-voices), license CC0, [huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/ganji_adabi/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/ganji_adabi/medium)
- Gyro (Persian): by gyroing (rhasspy/piper-voices), license see its page, [huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/gyro/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/gyro/medium)
- Reza Ibrahim (Persian): by Hedayatfar and Ibrahim Walk Quran audio data by mah92 (rhasspy/piper-voices), license CC0, [huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/reza_ibrahim/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/reza_ibrahim/medium)
- Kareem (Arabic): by arabicttstrain data by Ali Mokhammad (rhasspy/piper-voices), license see its page, [huggingface.co/rhasspy/piper-voices/tree/main/ar/ar_JO/kareem/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ar/ar_JO/kareem/medium)
- ClArTTS (Arabic): by ClArTTS classical Arabic audiobook data (rhasspy/piper-voices), license CC BY 4.0, [huggingface.co/rhasspy/piper-voices/tree/main/ar/ar_JO/clartts/medium](https://huggingface.co/rhasspy/piper-voices/tree/main/ar/ar_JO/clartts/medium)
- Spicor (English (India)): by NavGurukul, license AGPL 3.0, [huggingface.co/navgurukul-ai-labs/text-to-speech-en-IN-piper](https://huggingface.co/navgurukul-ai-labs/text-to-speech-en-IN-piper)

They speak inside Smart TTS with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) by k2-fsa (version 1.13.8, Apache License 2.0), [ONNX Runtime](https://github.com/microsoft/onnxruntime) by Microsoft (MIT License), [piper-phonemize](https://github.com/rhasspy/piper-phonemize) (MIT License) and [eSpeak NG](https://github.com/espeak-ng/espeak-ng) with its language data (GNU General Public License version 3 or later; the source as used here is at [github.com/csukuangfj/espeak-ng](https://github.com/csukuangfj/espeak-ng)).

The full list is in the app, on About and guide, Licenses.
