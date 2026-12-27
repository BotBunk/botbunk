# What BotBunk puts on your server

This page describes version 1.1.

| Where | What |
| --- | --- |
| `/opt/rooms`, `/opt/rooms-care`, `/opt/rooms.tools` | The programs, and the AI programs that the app added. They belong to root |
| `/var/lib/rooms`, `/var/lib/rooms-lock`, `/var/lib/rooms-web`, `/var/lib/rooms-setup`, `/var/lib/rooms-care` | Your channels, their records, the sign-ins of your AI programs, and the state of an update |
| `/etc/rooms` | Which accounts may use it, if you set that |
| `/etc/systemd/system/rooms*` | The services |
| `/etc/systemd/system/var-lib-rooms*.mount` | Only when they are needed: the space of each channel, and the folders that you allow for work on the graphics card, shown read-only |
| `/etc/ssh/sshd_config.d/00-rooms-window.conf`, `/etc/ssh/sshd_config.d/00-rooms-care.conf`, `/etc/ssh/rooms-*.key` | The app's own way in, for its own accounts only |
| `/etc/tmpfiles.d/rooms-window.conf` | Makes the folder of the app's way in again after a restart |
| `/etc/apparmor.d/rooms-lock` | A rule that lets the closed boxes work on newer Ubuntu versions |
| Accounts `rooms`, `rooms-web`, `rooms-window`, `rooms-watch`, `rooms-care` | None has a password, and none can open a shell |
| Packages `bubblewrap` and `git` | From Ubuntu itself, only if they are missing |

Your own SSH sign-in stays as it is.

## Remove it

This deletes everything in the table except the two Ubuntu packages. It also deletes your channels and the sign-ins that
are kept in it. Your repositories stay.

```bash
sudo /opt/rooms/bin/rooms-setup remove
```
