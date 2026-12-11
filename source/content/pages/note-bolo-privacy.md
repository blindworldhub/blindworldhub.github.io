title: Note Bolo privacy policy
description: Note Bolo tells the value of a banknote on your phone. Pictures never leave the phone; no account, no advertising, no tracking.
---
Last updated: 12 December 2026

Note Bolo is an app for blind and visually impaired people. You hold a banknote in front of the phone's camera and Note Bolo says its value, for example "Pakistani 500 rupees". It is made by Blind World Hub Labs (Muhammad Waqas, Blind World Hub). This page explains, in plain words, what the app does with your data.

## The short version

- Pictures from the camera are looked at on your phone only. They are never saved and never sent anywhere.
- Note Bolo has no account, no sign up, no advertising and no tracking. It has no analytics or crash reporting tools, and none of the libraries inside it sends anything.
- Note Bolo does not collect, sell or share any personal data.
- The log for help stays on your phone. It leaves the phone only if you save or share it yourself.

## The camera

Note Bolo asks for the Camera permission, because it needs the camera to see the note. Each picture is checked by the currency models inside the app, on your phone, and is then thrown away. No picture is kept on the phone, and no picture is ever sent to the internet, to me or to anyone else. The flashlight is turned on when you turn it on, and, from version 1.1, by the app itself when the picture is dark or the note is not clear; it goes off by itself again.

## The internet

Note Bolo uses the internet only to download the models of a currency: when you press Download for that currency in Settings, Download currencies, and, from version 1.1, by itself when a currency you already downloaded gets a new model (for example the new Indian rupee model). From version 1.1 the models come from our own server, notebolo.blindworldhub786.workers.dev, which runs on Cloudflare; version 1.0 downloads them from this website (blindworldhub.github.io), which is hosted by GitHub. Like any download, Cloudflare or GitHub sees your phone's internet address; nothing about you, no picture and nothing from your phone is sent, and our server keeps no list of who downloaded. Every downloaded file is checked before it is used. After the download, Note Bolo works without the internet.

## The voice

Note Bolo says the value with the speech engine on your phone: the phone's default voice, or, from version 1.1, the engine you choose in Settings, Select TTS engine. Only the words to say (such as "Indian 100 rupees") are given to that engine. A speech engine is a separate app with its own privacy policy.

## Log for help

"Keep a log for help" notes what happened in the app, such as the value that was found, how sure the models were, how long it took, and any error, with the phone's make, model and Android version, so a problem can be found. It never holds a picture from the camera. The log stays in the app's own storage on your phone. Only when you press Save log do you choose where the file goes, and if you send it to me, it is used only to help you. When "Keep a log for help" is off, only errors are noted. You can delete the log at any time with Clear log.

## Permissions

- Camera: to see the note.
- Internet: only to download the models of a currency.
- Vibration: to tell the value by pulses, when you turn Vibrate on in Settings.

Note Bolo does not read your contacts, messages, files, photos or location, and it does not use the microphone.

## What Note Bolo does not do

Note Bolo tells the value of a note only. It does not check if a note is real or fake. For important payments, check the value another way too.

## Children

Note Bolo is not made for children under 13 and does not knowingly collect data from anyone, including children.

## Your choices

You can turn off the detailed log, clear it, or delete a downloaded currency at any time. Uninstalling Note Bolo removes everything it kept on your phone.

## Changes to this policy

If this policy changes, the new version will be published on this page, with a new date at the top.

## Contact

Blind World Hub Labs (Muhammad Waqas). E-mail: [blindworldhub786@gmail.com](mailto:blindworldhub786@gmail.com). You can also reach me through the [Contact page](/contact/).

## Models and licenses

- Microsoft BankNote-Net encoder, Copyright Microsoft Corporation, MIT License; BankNote-Net dataset, Microsoft, Community Data License Agreement Permissive 2.0. Note Bolo's currency models were trained on its embeddings.
- BoltaNote, Pakistani banknote model, Copyright 2026 Hassan Ali Mehdi, MIT License, trained on the Pakistan Image Currency Dataset (CC0).
- Imagenette by fast.ai, Apache License 2.0: photos without notes, used only for training.
- The Indian rupee model of version 1.1 also used photos of Indian notes taken for Note Bolo (only to match phone cameras; no person is in them).
- Libraries: AndroidX and CameraX (Apache License 2.0), LiteRT by Google (Apache License 2.0), ONNX Runtime by Microsoft (MIT License), Kotlin standard library (Apache License 2.0).
