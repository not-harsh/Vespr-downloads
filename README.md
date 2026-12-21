# Vespr downloads

Vespr is a native Rust desktop communication and collaborative workspace application for private peer-to-peer conversations. It includes messaging, voice calls, screen sharing, synchronized music, workspace tabs and direct file sharing. This repository distributes the signed Windows installers and update manifests.

## Download

Download the latest supported Windows x64 setup from [Releases](https://github.com/not-harsh/Vespr-downloads/releases/latest). For newly branded releases, choose `Vespr-Windows-x64-setup.exe` and run the installer. You do not need a GitHub account to download or update Vespr.

## Requirements and setup

- A 64-bit Windows installation.
- Microsoft Edge WebView2 Runtime for the official embedded YouTube player.
- Tailscale installed and connected on the devices that will communicate.

Launch Vespr, choose a display name, and use Friends to pair with another reachable device. Local workspaces are available before pairing.

## Updates

Open Settings, select Check for updates and download the available release. Vespr verifies the installer signature before installing it. Existing installations under the former FarziDiscord name use the compatible update channel and retain their local account data. The legacy-named installer asset is a compatibility copy of the signed Vespr setup on branded releases.

## Source and development

The [Vespr source repository](https://github.com/not-harsh/Vespr) is maintained separately as a private project. Windows is the current release priority. Linux development is deferred. This repository contains distribution assets and the public publishing workflow.
