<div align="center">

<img src="docs/images/icon.png" width="128" alt="">

# BotBunk

**A Mac app for AI coding agents that work on your own server.**

<a href="https://github.com/botbunk/botbunk/releases/latest/download/BotBunk.zip"><img src="docs/images/download.png" width="240" alt="Download for Mac"></a>

Free to use · Mac with Apple silicon · [All versions](../../releases)

<img src="docs/images/home.png" alt="BotBunk's first page: what needs you, what is working and what is ready, over all projects">

</div>

Give a task to Claude, Codex or Gemini. The agent works on your code on your own Linux server, in a closed box, while you
follow and steer it from your Mac.

- **One agent writes, another reviews.** Each task has both.
- **You see what matters:** what is working, what is waiting, and what needs you.
- **Your server, your subscriptions.** BotBunk has no accounts of its own and no tracking.
- **No terminal needed.** The app sets up your server and updates it.

### Research straight from a chat

Ask why something is slow, or which of two ways is better. One AI looks for the answer in your project, a second one
checks what it finds, and you get findings with their evidence. Nothing is merged.

If your server has an NVIDIA card, you can allow a research task to use it for a number of hours. It is off until you do.

<img src="docs/images/research-card.png" alt="A chat about a project, with the card of a research task ready to start">

<img src="docs/images/research.png" alt="A research page: the best result so far, the questions, and findings with the checker's verdicts">

When a research stops, "Keep in the repo…" turns what it learned into a task that writes the findings into your project,
with what did not work, so that later work can read them.

### Look at the files

Text, code, pictures, PDFs, video and audio: from a project, from a task while it runs, or from work that is not merged
yet. Files are only shown, never run.

<img src="docs/images/files.png" alt="The files of a project: a folder list on the left, a PDF on the right">

### Find your way in long conversations

Jump between your own messages, see a list of the important moments, or search. Save a whole conversation as one readable
file. Any text can be selected and copied.

### Start a task in your own words

<img src="docs/images/new-task.png" alt="A new task: what should be done, who writes, who reviews, and its budget">

### See every step, and ask why

<img src="docs/images/channel.png" alt="One project with its tasks, and a chat about a task that stopped">

<sub>The pictures show made-up projects.</sub>

## How to install it

1. [Download BotBunk](https://github.com/botbunk/botbunk/releases/latest/download/BotBunk.zip), unpack it if your browser did not, and drag it to Applications.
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
