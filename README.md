# Pi-lot releases

Installers for **Pi-lot**, a Windows desktop workbench for the [Pi](https://pi.dev) coding agent. It runs Pi sessions with approvals, checkpoints and undo, a Git panel, memory across sessions, local-model control, scheduled runs, voice, and a phone remote.

This repository holds only the releases and the update feed. The source is private.

## Install

Download `Pi-lot_<version>_x64-setup.exe` from the [latest release](https://github.com/AndrewBrooks1988/pi-lot-releases/releases/latest) and run it. It installs for the current user, so no administrator rights are needed. Windows SmartScreen may warn that the publisher is unknown, because the installer isn't code-signed. Choose **More info**, then **Run anyway**.

You also need Pi itself, which needs Node.js 22 or newer. Install Pi with:

```
npm install -g @earendil-works/pi-coding-agent
```

Pi-lot finds Pi in npm's global folder or on the `PATH`. If Pi is somewhere else, set its path in Settings.

### Phone remote (Android)

Each release also has `Pi-lot_<version>_android.apk`, which controls the Pi sessions on your PC from your phone. Install it, then pair it with the PC from the desktop app. If you installed an older test build, uninstall that first, because Android won't install over an app signed with a different key. Phones don't update automatically. To update, install the new APK from the latest release.

## Updates

Installed copies read [`latest.json`](https://github.com/AndrewBrooks1988/pi-lot-releases/releases/latest/download/latest.json) from the latest release when they start and every 6 hours. New versions download in the background, and Pi-lot then offers **Restart to update**. Each update is checked against Pi-lot's signing key before it installs. You can turn automatic checks off in Settings → About.
