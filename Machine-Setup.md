## Windows 11

This is the selection of products installed on a new Windows machine.

### General Setup

* Enable Windows [Developer Mode](https://learn.microsoft.com/en-us/windows/apps/get-started/developer-mode-features-and-debugging)
  * ⚠️ This is required so that you can create symbolic links without running as administrator.
* Update taskbar to show all items
  1. Win+R -> `shell:::{05d7b0f4-2121-4eff-bf6b-ed3f69b894d9}` 
  2. Select `Always show all icons and notifications on the taskbar` 
* **Optional:** Install [VIA](https://www.keychron.com/pages/how-to-program-the-backlight-keys-on-via) if using a Keychron mechanical keyboard.
  * Useful resource: [How To Program The Backlight Keys On VIA](https://www.keychron.com/pages/how-to-program-the-backlight-keys-on-via)

### Applications

* [Wire](https://wire.com/en/download/)
* [Insync](https://www.insynchq.com/)
* [iA Writer](https://ia.net/writer)
* [Hepta](https://heptabase.com/)
  * Note-taking tool for visual learning.
* [JetBrains Toolbox App](https://www.jetbrains.com/toolbox-app/)
  * Install [CLion](https://www.jetbrains.com/clion/)
* [Install](https://aka.ms/getwinget) [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
* [Visual Studio Code](https://code.visualstudio.com/)
  * `winget install -e --id Microsoft.VisualStudioCode`
* [Git for Windows](https://gitforwindows.org/)
  * ⚠️ Enable [Symbolic Links](https://github.com/git-for-windows/git/wiki/Symbolic-Links) during install.
* [GitHub Desktop](https://desktop.github.com/)
* [Zoom](https://zoom.us/support/download)
  * `winget install -e --id Zoom.Zoom`
* [Royal TS](https://www.royalapps.com/ts/win/features)
* Install [Scoop](https://scoop.sh/).
  * Open a PowerShell terminal (version 5.1 or later) and run:
    ```pwsh
    # Optional: Needed to run a remote script the first time
    Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
    irm get.scoop.sh | iex
    ```
* [Install Hugo](https://gohugo.io/getting-started/installing/)
  * `scoop install hugo-extended`
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  * `winget install -e --id Docker.DockerDesktop`
* [Microsoft C++ Build Tools - Visual Studio](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
  * `winget install Microsoft.VisualStudio.2022.BuildTools`
* [Node.js](https://nodejs.org/en/download/)
  * `winget install -e --id OpenJS.NodeJS`

### Optional Tools

* [Everything - voidtools](https://www.voidtools.com/downloads/)
* HxD Hex Editor
* Sublime
* KeePass
* 7-zip
* NodeJS
* Yarn
* Heroku CLI
* 10x Editor
* VLC Player
* PabloDraw

## Syncing Tools

* [Syncthing](https://syncthing.net/)