# Ryz.AI

*Formerly Local Chat.* Private AI chat that runs entirely on your Android phone. The models run on the Snapdragon NPU (or GPU, or CPU); your chats never leave the phone.

[![Latest release](https://img.shields.io/github/v/release/waadarsh/local-chat-releases?style=flat-square&label=latest)](https://github.com/waadarsh/local-chat-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/waadarsh/local-chat-releases/total?style=flat-square&label=downloads)](https://github.com/waadarsh/local-chat-releases/releases)
[![Android 12+](https://img.shields.io/badge/Android-12%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#requirements-and-tested-devices)
[![Status](https://img.shields.io/badge/status-beta-orange?style=flat-square)](#status)
[![Runs on device](https://img.shields.io/badge/AI-runs%20on%20your%20phone-5B8DEF?style=flat-square)](#privacy)
[![llama.cpp](https://img.shields.io/badge/engine-llama.cpp-lightgrey?style=flat-square)](THIRD_PARTY_NOTICES.md)
[![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-lightgrey?style=flat-square)](LICENSE)

<table align="center">
  <tr>
    <td align="center"><img src="images/ryz-empty.png" width="190" alt="Ryz.AI's start screen"></td>
    <td align="center"><img src="images/ryz-replying.png" width="190" alt="The message box glows while the model is replying"></td>
    <td align="center"><img src="images/ryz-reply.png" width="190" alt="A finished reply with its action bar"></td>
    <td align="center"><img src="images/ryz-settings.png" width="190" alt="Settings"></td>
    <td align="center"><img src="images/ryz-models.png" width="190" alt="Models, with the one in use highlighted"></td>
  </tr>
  <tr>
    <td align="center"><sub>The start screen</sub></td>
    <td align="center"><sub>The glow while it replies</sub></td>
    <td align="center"><sub>A reply and its actions</sub></td>
    <td align="center"><sub>Settings</sub></td>
    <td align="center"><sub>Models</sub></td>
  </tr>
</table>

<p align="center"><sub>Screenshots: Samsung Galaxy S23, version 0.23.0, LFM3 1.7B, about 40 tokens/s in the reply shown.</sub></p>

This repository holds the **downloads** of Ryz.AI (the app was called Local Chat until version 0.22). The app itself is closed source; see [LICENSE](LICENSE).

## Status

Ryz.AI is a **beta**, written and tested by one person, mainly on one phone (speed tests also on a second). Expect rough edges. New versions come out as features are finished, often within days of each other. What changed in each version is in the [release notes](https://github.com/waadarsh/local-chat-releases/releases) and in the app (Settings → About → What's new).

Current version: **0.23.0**. Download it from the [latest release](https://github.com/waadarsh/local-chat-releases/releases/latest); notes for every version are on the [releases page](https://github.com/waadarsh/local-chat-releases/releases).

### What's new in 0.23.0

- **A new name and a new look.** The app is now **Ryz.AI**, built on Material 3 Expressive: rounder shapes, scalloped badges, large titles and your wallpaper's colours throughout.
- **A glow instead of a status line.** While the model replies, the message box glows with a slowly turning rainbow edge, and three bouncing dots show before the first word.
- **A new icon and start-up animation.** An R with a spark that follows your themed-icon colours; the spark grows and the chat appears through it.
- **The back swipe works everywhere**, shows where it is going, and closes the chats drawer first.
- **Settings and chat, redone.** Badges on every row, the model in use highlighted, Memory notes as cards, a rounder action bar under each reply.
- From 0.22.0: **Settings → Beta features** and the beta **Phone functions** for Android 17 (below).

Your chats, memory, models and settings carry over. The download files and the models folder keep the old names (`LocalChat-<version>.apk`, `LocalChat/models`) so existing installs keep updating.

**Found a bug?** [Open an issue](https://github.com/waadarsh/local-chat-releases/issues/new?template=bug_report.yml). Please say the app version, your phone, the model and what you did, and **do not paste private chats**.

Author: Aadarsh Unni Wilson.

## Features

- **A modern Material 3 Expressive look**, with the reply glow, a new icon and your wallpaper's colours.
- **Chat with thinking**, replies that stream as they are written, and a memory guard so the phone stays responsive.
- **Pictures, scanned pages and files**: attach images (needs a model's vision add-on), PDF, DOCX, TXT and Markdown.
- **Tools**: calculator, date and time, your saved chats, memory notes, calendar and contacts (after you allow them), and alarms, timers, calendar events, the dialer, text messages, web search and maps (after you confirm). It can also find photos and files by name. The assistant asks you a question when it needs one, such as which contact, and carries on from your answer. Settings → Phone abilities shows which of these your phone can do and which app answers each. A light bulb button turns thinking on or off.
- **Reminders**: say "remind me every weekday at 8 to check my email" and, after you confirm, a notification appears at that time; tapping it opens a new chat with the reminder. It can come a few minutes late, comes back after the phone restarts, and only starts a chat. Settings → Reminders lists them, with pause and delete.
- **Result cards**: what a tool finds is also shown as a card above the reply: photo thumbnails (tap to open in your gallery), files, calendar events, and a timer you started. The pictures are shown on screen only and never go to the model.
- **Paste**: the + menu has Paste for copied text or a picture, and a keyboard can paste a picture into the message box.
- **MCP servers**: add an MCP server by its web address (Settings → MCP servers) and its tools join the chat. Read-only tools run at once; anything else asks you first. Works best with Gemma 4.
- **Speak a message**: the microphone button writes what you say into the message box, with the words appearing as you speak. You choose the engine in Settings → Speech to text: the app's own models or the phone's offline recognizer (both stay on the phone), or the phone's online voice typing, which may send your voice to Google or Samsung.
- **Beta, Android 17: Phone functions.** Off until you turn it on in Settings → Beta features. The assistant can run functions that other apps publish, such as the ones Clock offers, after you confirm each one on a card. It works through the phone's own Wireless debugging, the way a computer with a cable would, and nothing leaves the phone. It needs setup (pairing). Wireless debugging gives an app the same power over the phone as a cable to a computer, so read the warning in the app first and turn it off when you are not using it.
- **Memory notes** that carry across chats, under your control.
- **Transcribe**: speak or pick an audio file. Qwen3-ASR for English, Hindi and more; Omnilingual ASR for Malayalam, Tamil and other Indian languages, found automatically. The Transcribe screen has the same engine choice.
- **JSON mode**: replies forced to match a schema.
- **Models in `LocalChat/models`** on your phone, where you can see them (needs All files access), or inside the app.
- **Report a reply** that is harmful or wrong; reports stay on your phone.

## Requirements and tested devices

- Android 12 (API 31) or newer.
- A Snapdragon 8 Gen 2 or newer phone for the NPU (Hexagon v73 to v85). Other phones can use the GPU or CPU, more slowly.
- About 1.5 to 3 GB of free memory while a model runs, and 1 to 2 GB of storage per model.

| Phone | Android | Status |
|---|---|---|
| Samsung Galaxy S23 (SM-S911B, Snapdragon 8 Gen 2) | 17 | Developed and tested on it. |
| Samsung Galaxy S26 Ultra (10.8 GB of memory, as Android reports it) | 17 | Speed test run on the NPU, GPU and CPU (see the speed section); Gemma 4 works on the NPU, GPU and CPU (the GPU needs about 3.3 GB free and has worked since the 0.19.2 fix). |
| Phones without a Snapdragon NPU | | Not tested yet. The GPU or CPU path is expected to be slower. |

## Models and speed

Measured on a Samsung Galaxy S23 (Snapdragon 8 Gen 2), screen on, with the llama.cpp benchmark tool (b13267) over adb, so the numbers are close to, but not exactly, what the app shows. **Reading** is how fast the model takes in a prompt of 512 tokens; **writing** is how fast it produces a reply (128 tokens), in tokens per second. Higher is better; writing speed is what you feel while a reply streams in. The GPU and CPU rows are what the app uses if there is no NPU.

| Model (Q4_0) | Processor | Reading | Writing |
|---|---|---|---|
| Qwen3.5 2B | NPU | 3,264 | 35.2 |
| Qwen3.5 2B | GPU | 105 | 14.4 |
| Qwen3.5 2B | CPU (3 threads) | 90 | 14.6 |
| LFM3 1.7B | NPU | 3,712 | 42.3 |
| LFM3 1.7B | GPU | 112 | 15.8 |
| LFM3 1.7B | CPU (3 threads) | 113 | 22.2 |
| Gemma 4 E2B | NPU | 2,966 | 27.5 |

In the app on the S23, Qwen3.5 2B on the NPU writes about 33 to 35 tokens per second, Gemma 4 about 26 on the NPU and about 8 on the CPU (one short reply each). Gemma 4 was measured once, on the NPU only, in a separate test. The CPU rows are the best of the 3, 4, 5 and 8 thread runs (3 threads was fastest); the CPU test ran the phone to about 60 °C and was stopped early. Not measured yet: the Gemma GPU and CPU speeds, and speed over a long chat. The S26 Ultra numbers are in the next table.

**Samsung Galaxy S26 Ultra** (10.8 GB of memory as Android reports it), measured with the app's own **Speed test** (Settings → Performance) on version 0.19.0; the Gemma 4 GPU and CPU rows were measured later, on version 0.19.4. It reads and writes a short prompt three times, so the numbers are not directly comparable with the S23 table above, which used the llama.cpp benchmark tool. Heat is the phone's temperature after the test.

| Model | Processor | Reading | Writing | Heat after |
|---|---|---|---|---|
| Qwen3.5 2B | NPU | 4,830 | 45.2 | 32.2 °C |
| Qwen3.5 2B | GPU | 238 | 29.6 | 34.0 °C |
| Qwen3.5 2B | CPU | 131 | 24.2 | 35.2 °C |
| LFM3 1.7B | NPU | 3,928 | 52.2 | 36.6 °C |
| LFM3 1.7B | GPU | 218 | 31.3 | 36.6 °C |
| LFM3 1.7B | CPU | 154 | 31.0 | 35.2 °C |
| Gemma 4 E2B | NPU | 4,220 | 35.7 | 37.2 °C |
| Gemma 4 E2B | GPU | 278 | 23.4 | 31.2 °C |
| Gemma 4 E2B | CPU | 208 | 18.4 | 34.8 °C |

**Gemma 4 and the GPU.** On the S26 Ultra the Gemma GPU run loaded and was then ended by Android, because the app sized the chat without counting all the memory the GPU needs (the model, a second copy of its token table and the GPU's working space, about 3.3 GB in all for Gemma 4 with a short chat, from the app's size estimates). Version 0.19.2 counts all of it, so a chat that does not fit is refused with a clear message instead of crashing. That fix has been checked on the S23 only as far as it can be: Gemma 4 needs about 3.3 GB free on the GPU, and the S23 had about 2.7 GB free with other apps running in the background, so it was refused cleanly and could not be run. On the S26 Ultra, Gemma 4 now runs on the GPU: it reads about 278 tokens per second and writes about 23.4 in the Speed test, which took 21.9 seconds in all, and the phone was at 31.2 °C afterwards. On the S26 CPU it reads about 208 tokens per second and writes about 18.4, in 28.3 seconds in all, and the phone was at 34.8 °C afterwards (33.2 °C before).

| Model | Download | Good for |
|---|---|---|
| Qwen3.5 2B | 1.2 GB (+ 0.7 GB vision add-on) | General chat, thinking, files, pictures, tools |
| LFM3 1.7B | 1.0 GB | Fast chat |
| Gemma 4 E2B | 2.8 GB (+ 0.6 GB vision add-on) | Best at tools and MCP; needs about 2.8 GB of free memory to load |
| Qwen3-ASR 0.6B | 0.8 GB (+ 0.2 GB audio add-on) | Transcribe: English, Hindi and more. Malayalam is not supported |
| Omnilingual ASR 1B | 1.0 GB | Transcribe: Malayalam, Tamil and other Indian languages |

**Transcription accuracy** was measured on the S23 (CPU) with 14 short read-aloud clips from the public FLEURS set: 8 Malayalam, 3 Tamil, 3 Hindi. WER is the share of words wrong, CER the share of letters wrong; lower is better. This is a small test, so treat it as a rough guide. The 300M model was tested for comparison only; it is not offered in the app, so it is not in the download table above.

| Model | Malayalam WER / CER | Tamil WER / CER | Hindi WER / CER | Time per clip |
|---|---|---|---|---|
| Omnilingual ASR 1B | 8.9 % / 4.0 % | 6.9 % / 4.0 % | 43.7 % / 52.6 % | about 2.5 s |
| Omnilingual ASR 300M | 12.5 % / 6.9 % | 47.7 % / 34.8 % | 46.7 % / 55.6 % | about 1.2 s |
| Qwen3-ASR 0.6B | 106 % / 114 % | CER over 100 % | CER about 8 % | 3 to 5 s |

Omnilingual picks the writing system itself, and its Hindi errors come mostly from one clip that came out partly in Urdu letters. Long recordings lose words, so Transcribe splits them into pieces of up to 20 to 30 seconds. Other limits: replies can be wrong, models this small make mistakes with arithmetic and multi-step tasks (the calculator tool exists for that), and very small print on scanned pages may not be read.

## Install

1. Download `LocalChat-<version>.apk` (the file keeps the old name) from the [latest release](https://github.com/waadarsh/local-chat-releases/releases/latest).
2. Check the file against `LocalChat-<version>.apk.sha256` from the same release.
   On Windows: `Get-FileHash .\LocalChat-<version>.apk -Algorithm SHA256`. On Linux or macOS: `sha256sum LocalChat-<version>.apk`.
3. Optional, for a first install: check who signed it. Every release is signed with the same key, whose certificate fingerprint (SHA-256) is
   `74:0A:D4:8B:99:BC:3D:4C:0E:59:33:BB:40:F3:75:09:DB:E2:B4:1F:79:5A:24:8A:6E:49:B1:71:5A:5A:9A:B4`
   (`apksigner verify --print-certs LocalChat-<version>.apk` shows it).
4. Open the file on your phone and allow your browser or Files app to install apps when Android asks. Google Play Protect may say it has not seen the app before; that is expected for an app that is not on Google Play.
5. In the app, open **Settings → Models → Add model** and download a model (Qwen3.5 2B is a good start).

**Where to get it:** download Ryz.AI only from this repository's [Releases](https://github.com/waadarsh/local-chat-releases/releases), until it is published on Google Play. For now it is a file you install yourself ("sideloading"). Android only updates an app over one signed with the same key, so keep installing from here.

## Why the app asks for each permission

| Permission | Why | When |
|---|---|---|
| All files access | To keep models in `LocalChat/models`, where you can see and manage them. It also lets the file search tool look at file names when you ask the assistant to find a file; the app never reads what is inside your other files. | Only if you switch it on. |
| Microphone | To turn speech into text, in Transcribe and with the microphone button. The sound is processed on the phone, unless you choose the phone's online engine: then Google or Samsung's voice typing service writes it down. | Only while you record. |
| Contacts | So the model can look up a name you asked about. | Only when a reply uses the contacts tool, after you allow it. |
| Calendar | So the model can read your events for a question you asked. | Same. |
| Photos | So the assistant can find photos by name, album or date. It sees the names, dates and albums, not the pictures. | Only when a reply uses photo search, after you allow it. |
| Alarms | To set an alarm or timer you confirmed. | Only after you tap Confirm. |
| Notifications | To show download progress, the reminders you asked for, and the box where you type the pairing code for Phone functions. | At your first download, reminder or pairing. |
| Run after restart | To set your reminders again after the phone restarts or the app is updated. Android grants this without asking; nothing runs except putting the reminders back. | Only if you have reminders. |
| Install unknown apps | To install Ryz.AI's own update when you tap Install. | Only for updates. |
| Wireless debugging (an Android developer setting, not a permission) | Only for the beta Phone functions: the app uses the phone's own Wireless debugging to run a function you confirmed. You turn it on and pair it yourself. | Only if you turn that beta on. Turn Wireless debugging off when you are not using it. |

You can turn each one off in Android's settings.

## Updates

Ryz.AI checks this repository for a newer release at most once a day when it opens (switch it off in Settings → About → Updates), and **Check for updates** does it on request. It never installs by itself: you tap Download and then Install. Before it will install, it checks the file against the published checksum, that it is Ryz.AI, that it is newer, and that it is signed with the same key as the app you have.

## Privacy

In short: there is no account, no server of ours, no ads, no analytics and no crash reporting. Your chats, memory notes, pictures, recordings, calendar, contacts and reminders stay on the phone (your voice too, unless you choose the phone's online speech engine).

The app goes online in only these cases:
1. **Model downloads and link checks** (Hugging Face), only when you start them.
2. **The update check** (GitHub), once a day when the app opens, or when you tap Check for updates. You can switch it off.
3. **MCP servers**, only if you add one yourself in Settings → MCP servers. When a reply uses one of its tools, the app sends that tool's name and the words the model wrote for it (which can include words from your message) to that server over https, and the server's answer comes back and is saved in the chat. Tools that change something ask you first. A key you type for a server is stored encrypted on the phone and sent only to that server. The app never adds a server itself.
4. **The phone's online speech engine**, only if you choose "Phone, online" in Settings → Speech to text: your voice is then sent to the phone's voice typing service (Google or Samsung), under their policy. The other two engines (the app's own models, the phone's offline recognizer) stay on the phone.

Web search and maps are not the app going online: after you tap Confirm, your browser or map app opens with the words the model wrote, and that app does the rest.

The beta Phone functions are not the app going online either: they run on the phone through its own Wireless debugging.

The websites involved see what any website sees: your internet address and what was asked for. The full policy is in the app (Settings → About → Privacy policy).

## Your data, and removing it

- **Chats, memory notes, reported replies and the app's log** are kept inside the app, on the phone only. Delete a chat, clear the memory, or clear the log from within the app. **Uninstalling the app removes all of this.**
- **Models** are in `LocalChat/models` on your phone's storage if you allowed All files access (or inside the app otherwise). That folder stays after uninstalling; delete it yourself to free the space.

## Licence

Free to install and use, not to copy or modify. Read [LICENSE](LICENSE).

- **Sharing:** please do not pass the APK on or host it elsewhere; point people to the Releases page instead. All rights are reserved.
- **Open-source components** keep their own licences, in short: llama.cpp and ggml (MIT), ONNX Runtime (MIT), Android Jetpack, Kotlin and PdfBox-Android (Apache 2.0). The model licences are Apache 2.0 for Qwen3.5, Qwen3-ASR, Gemma 4 and Omnilingual (Meta), and the LFM Open License for LFM3 (free below a revenue limit, read it). Full texts and details: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the app (Settings → About → Licenses).
- **Qualcomm Hexagon:** the NPU path uses Qualcomm's Hexagon libraries that come with the llama.cpp build. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Roadmap

Not promises, and in no fixed order:
- **More phone tools:** read your notifications, with a confirm step. Editing or deleting an alarm needs Android's AppFunctions, which today only system apps may call. The beta Phone functions reach some of them through Wireless debugging; Ryz.AI will use them directly if Android opens them to ordinary apps.
- **Longer chats:** keep a long conversation going by summarising the old turns instead of forgetting them.
- **Long files:** answer from a long document by finding the right parts (retrieval) instead of reading all of it.
- **Voice mode:** talk and listen, hands free.
- **Google Play:** a release on the Play Store, being prepared.

## Source code

Ryz.AI is closed source today. It might be opened later.
