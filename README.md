# Local Chat

Private AI chat that runs entirely on your Android phone. The models run on the Snapdragon NPU (or GPU, or CPU); your chats never leave the phone.

[![Latest release](https://img.shields.io/github/v/release/waadarsh/local-chat-releases?style=flat-square&label=latest)](https://github.com/waadarsh/local-chat-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/waadarsh/local-chat-releases/total?style=flat-square&label=downloads)](https://github.com/waadarsh/local-chat-releases/releases)
[![Android 12+](https://img.shields.io/badge/Android-12%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#requirements)
[![Runs on device](https://img.shields.io/badge/AI-runs%20on%20your%20phone-5B8DEF?style=flat-square)](#privacy)
[![Snapdragon NPU](https://img.shields.io/badge/Snapdragon-NPU%20%7C%20GPU%20%7C%20CPU-E4002B?style=flat-square)](#requirements)
[![llama.cpp](https://img.shields.io/badge/engine-llama.cpp-lightgrey?style=flat-square)](THIRD_PARTY_NOTICES.md)
[![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-lightgrey?style=flat-square)](LICENSE)

This repository holds the **downloads** of Local Chat. The app itself is closed source; see [LICENSE](LICENSE).

## Features

- **Chat with thinking**, with replies that stream as they are written, and a per-model memory guard so the phone stays responsive.
- **Pictures, scanned pages and files**: attach images (vision add-on), PDF, DOCX, TXT and Markdown.
- **Tools**: calculator, date and time, your saved chats, memory notes, calendar and contacts (after you allow them), alarms and calendar events (after you confirm).
- **Memory notes** that carry across chats, under your control.
- **Transcribe**: speak or pick an audio file. Qwen3-ASR for English, Hindi and more; Omnilingual ASR for Malayalam, Tamil and other Indian languages, found automatically.
- **JSON mode**: replies forced to match a schema.
- **Models in `LocalChat/models`** on your phone, where you can see them (needs All files access); or inside the app.
- **Report a reply** that is harmful or wrong; reports stay on your phone.
- **Material 3 Expressive** design with a settings screen split into Models, Performance, Response style and About.

## Requirements

- Android 12 (API 31) or newer.
- A Snapdragon 8 Gen 2 or newer phone for the NPU (Hexagon v73 to v85). Other phones can use the GPU or CPU, more slowly.
- About 1.5 to 3 GB of free memory while a model runs, and 1 to 2 GB of storage per model.

## Install

1. Download `LocalChat-<version>.apk` from the [latest release](https://github.com/waadarsh/local-chat-releases/releases/latest).
2. Optional but recommended: check the file against `LocalChat-<version>.apk.sha256` from the same release.
   On Windows: `Get-FileHash .\LocalChat-<version>.apk -Algorithm SHA256`. On Linux or macOS: `sha256sum LocalChat-<version>.apk`.
3. Open the file on your phone and allow your browser or Files app to install apps when Android asks.
4. In the app, open **Settings, Models, Add model** and download a model (Qwen3.5 2B is a good start).

## Updates

Local Chat checks this repository for a newer release at most once a day when it opens (switch it off in Settings, About, Updates), and **Check for updates** does it on request. It never installs by itself: you tap Download and then Install. Before it will install, it checks the file against the published checksum, that it is Local Chat, that it is newer, and that it is signed with the same key as the app you have.

## Privacy

Nothing leaves your phone except model downloads and link checks (Hugging Face) and the update check (GitHub). There are no accounts, ads or analytics. Read the full policy in the app: Settings, About, Privacy policy.

## Models

Models are not part of the app; you download them. Each keeps its own licence. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licence

Free to install and use, not to copy or modify. Read [LICENSE](LICENSE). Open-source components keep their own licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
