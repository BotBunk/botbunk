# BotBunk

BotBunk is a Mac app. AI coding agents work on your repositories on your own Linux server, each in a closed box, and
you follow and steer them from your Mac.

**Not released yet.** The first version is being built. There is nothing to download so far.

## How installing will work

1. Download the app for the Mac from this repository's [releases](../../releases) and open it.
2. Give it your server's address and sign in once, the way you always do.
3. The app looks at the server, tells you what it found, and installs its server part.

You need no terminal. Later updates are one button in the app.

## What you need

| | |
| --- | --- |
| Server | Ubuntu 24.04 or later, ARM or Intel/AMD with 64 bits, with 2 GB of memory and 2 GB of free disk at least |
| Sign-in | SSH, with an account that may use `sudo` |
| AI programs | Your own Claude, Codex or Gemini. All are optional, and the app can add them later |

## What it changes on your server

The [server page](docs/server.md) lists every folder, account and service, and how to remove all of it.

## Problems

Open an [issue](../../issues). Please report a security problem [privately](SECURITY.md) instead.

---

This repository holds the finished downloads and their pages, not the source code.
