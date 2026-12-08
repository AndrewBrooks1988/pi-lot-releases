# Pi-lot releases

Installers for **Pi-lot**, a Windows desktop workbench for the [Pi](https://pi.dev) coding agent. It runs Pi sessions with approvals, checkpoints and undo, a Git panel, memory across sessions, local-model control, scheduled runs, voice, and a phone remote.

This repository holds only the releases and the update feed. The source is private.

## Install

Download `Pi-lot_<version>_x64-setup.exe` from the [latest release](https://github.com/AndrewBrooks1988/pi-lot-releases/releases/latest) and run it. It installs for the current user, so no administrator rights are needed. Windows SmartScreen may warn that the publisher is unknown, because the installer isn't code-signed. Choose **More info**, then **Run anyway**.

You also need Pi itself (Node.js 22+). Pi-lot finds it on the `PATH` or in Settings.

## Updates

Installed copies read [`latest.json`](https://github.com/AndrewBrooks1988/pi-lot-releases/releases/latest/download/latest.json) from the latest release when they start and every 6 hours. New versions download in the background, and Pi-lot then offers **Restart to update**. Each update is checked against Pi-lot's signing key before it installs. You can turn automatic checks off in Settings → About.
