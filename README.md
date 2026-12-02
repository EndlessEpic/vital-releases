# Vital

Vital is a Windows app that controls fans and lighting, shows temperatures, and checks the health of the PC.

This repository holds only the built app, one release per version. The app's own update button reads from here.

It is a personal project, built for and tested on one PC so far, and provided as is, without warranty.

## Installing

1. Install the .NET 10 Desktop Runtime (x64) from https://dotnet.microsoft.com/download/dotnet/10.0 if the PC does not have it.
2. Download `Vital-<version>-win-x64.zip` from the newest release and unpack it into a folder of its own.
3. Run `RigControl.exe`. Fan control and some sensors need it to run as administrator.

The app is not code-signed, so Windows may warn the first time it is started.

## Updates

An installed copy asks this repository for the newest release a little after it starts, a few times a day, and when
**Check for updates** is pressed in Settings. Each release has three files:

- `Vital-<version>-win-x64.zip`: the app
- `update.json`: the version, the build, and the zip's size and SHA-256
- `update.json.sig`: the signature of `update.json`

The app takes a release only when `update.json` is signed with the release key built into the app and the zip matches
what `update.json` says. The request names the app and its version; nothing about the PC is sent.

## Parts made by others

The libraries and fonts that ship with the app are listed, with their licences, in
`wwwroot/THIRD-PARTY-NOTICES.txt` inside the zip.
