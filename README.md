# BotBunk

BotBunk is a Mac app. AI coding agents work on your repositories on your own Linux server, each in a closed box, and
you follow and steer them from your Mac.

**[Download BotBunk for the Mac](../../releases/latest)**: take the file `BotBunk-1.0.0.zip`.

## How to install it

1. Download the app, unpack it if your browser did not, and drag it to Applications.
2. Open it. macOS warns you the first time, because BotBunk is not registered with Apple. Press "Done", then open System
   Settings, choose "Privacy & Security", scroll down and press "Open Anyway" next to BotBunk.
3. Type your server's address, account and password. The app uses the password for this and does not save it.
4. The app looks at the server and tells you what it found. Press "Set up your server".
5. Add Claude, Codex or Gemini in the app and sign in with your own subscription.

You need no terminal. Later updates are one button in the app.

## What you need

| | |
| --- | --- |
| Mac | Apple silicon. Tested on macOS 27 |
| Server | Ubuntu 24.04 or later, ARM or Intel/AMD with 64 bits, with 2 GB of memory and 2 GB of free disk at least |
| Sign-in | SSH, with an account that may use `sudo` |
| AI programs | Your own Claude, Codex or Gemini. All are optional, and the app can add them later |

## What it changes on your server

The [server page](docs/server.md) lists every folder, account and service, and how to remove all of it.

## Problems

Open an [issue](../../issues). Please report a security problem [privately](SECURITY.md) instead.

---

This repository holds the finished downloads and their pages, not the source code.
