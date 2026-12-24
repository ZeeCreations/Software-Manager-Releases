# Software Manager

Every app Zee built, in one place: install it, update it, update them all.

This repository holds **builds only** (Windows and Mac). No source code is published here.

## Download

Open **Releases** and pick the newest version:

- **Windows (x64):** `SoftwareManager-<version>-setup.exe`. The installer is not code-signed yet, so Windows SmartScreen may warn the first time: click **More info**, then **Run anyway**.
- **Mac (Apple silicon):** `SoftwareManager-<version>-mac-arm64.dmg`. Drag it to Applications. The first time you open it, macOS says it could not verify the app: tap **Done**, open **System Settings**, **Privacy & Security**, scroll down and tap **Open Anyway**. That is needed once.

`SHA256SUMS.txt` lists the SHA-256 of every build. The `update-manifest-*.json` and `f-*` files are the app's own delta update feed: Software Manager downloads only the files that changed.

## What it does

- Lists the apps in an App Library registry, with the installed and available version of each.
- Installs, launches and updates them, one at a time or all at once, asking first every time.
- Shows the download size before downloading, and downloads only what changed when an update feed exists.
- Can download updates in the background when idle (a setting, on by default). It never installs anything on its own.
- Setup tab: sets up a new app's GitHub repos, releases secret, runner check, brief and Notion rows in one run, step by step, using your own tokens and a built-in browser that opens github.com only. It ships blank: no token, no sign-in, no organization.
- My Apps shows cards or a compact list, with each app's own icon when its manifest names one. Installers run silently with the flag the app's manifest records (falling back to the installer's own window, and saying so). On a Mac, an app macOS is blocking gets an "Allow this app" button for that one app; Gatekeeper settings are never changed.
- Apps already on the computer (installed some other way) show as Installed with their own version, or say plainly that the version could not be read.
- Tailscale tab: installs Tailscale when you tap Install, signs in once through Tailscale's own page, and shows your tailnet's machines and whether each one you list answers.
- Runners tab: can set up a GitHub Actions runner on this computer in one tap with your own token (download, register, service, idle), and removes a half-done one if a step fails.
- Common apps (Updates tab): free Ninite from ninite.com on Windows (its window shows), Homebrew Cask on a Mac. Free only: no license, token or account.
- Three looks (Aurora Glass, Neo-Brutalist, Premium Minimal), each in light and dark.
- Scheduled Tasks tab: lists this computer's scheduled tasks (Task Scheduler on Windows, launchd on a Mac) and can disable or enable one after you tap. It never deletes a task.

Reading a private App Library needs your own GitHub sign-in on your own computer. The app ships with no accounts, tokens or personal data.

## Disclaimer

Software Manager is provided **AS IS**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and non-infringement. In no event shall the author be liable for any claim, damages or other liability arising from the use of this software. Use it at your own risk. Only install and run software you have the rights to.
