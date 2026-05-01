# Deployment Guide
 
> This page explains how to download and run StreamTrack on your own machine. No installation wizard, no admin rights, and no internet connection required after the initial setup.
 
---
 
## Table of Contents
 
- [Requirements](#requirements)
- [Step 1 — Install the .NET 10 SDK](#step-1--install-the-net-10-sdk)
- [Step 2 — Download StreamTrack](#step-2--download-streamtrack)
  - [Option A — Download as a ZIP (no Git required)](#option-a--download-as-a-zip-no-git-required)
  - [Option B — Clone with Git](#option-b--clone-with-git)
- [Step 3 — Run the Application](#step-3--run-the-application)
- [Loading Sample Data](#loading-sample-data)
- [Platform-Specific Notes](#platform-specific-notes)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Linux](#linux)
  - [GitHub Codespaces](#github-codespaces)
- [Where Your Data is Stored](#where-your-data-is-stored)
- [Updating to a New Version](#updating-to-a-new-version)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
---
 
## Requirements
 
| Requirement | Details |
|-------------|---------|
| Operating system | Windows 10/11, macOS 12+, any modern Linux distro, or GitHub Codespaces |
| .NET runtime | .NET 10 SDK (free, from Microsoft) |
| Disk space | ~150 MB for the .NET SDK; the app itself is under 1 MB |
| Internet | Only needed once to download the SDK and NuGet packages |
| Terminal | Any terminal — Windows Terminal, PowerShell, macOS Terminal, bash |
 
---
 
## Step 1 — Install the .NET 10 SDK
 
If you already have .NET 10 installed, skip this step. To check, open a terminal and run:
 
```bash
dotnet --version
```
 
If the output starts with `10.`, you are ready to go.
 
If not, download and install the SDK from Microsoft:
 
**[https://dotnet.microsoft.com/download/dotnet/10.0](https://dotnet.microsoft.com/download/dotnet/10.0)**
 
Choose the **SDK** (not the Runtime) for your operating system and follow the installer. After installing, close and reopen your terminal, then verify with `dotnet --version` again.
 
> **GitHub Codespaces** — the .NET SDK is already installed. Skip directly to Step 3.
 
---
 
## Step 2 — Download StreamTrack
 
### Option A — Download as a ZIP (no Git required)
 
1. Go to **[https://github.com/djtarulis/CS690FinalProject](https://github.com/djtarulis/CS690FinalProject)**
2. Click the green **Code** button
3. Click **Download ZIP**
4. Extract the ZIP to a folder of your choice
### Option B — Clone with Git
 
```bash
git clone https://github.com/djtarulis/CS690FinalProject.git
```
 
---
 
## Step 3 — Run the Application
 
Navigate into the `StreamTrackApp` folder and run:
 
```bash
cd CS690FinalProject/StreamTrack/StreamTrackApp
dotnet run
```
 
The first time you run this, .NET will automatically download Spectre.Console from NuGet (requires internet). This takes about 10–30 seconds. Every subsequent launch is instant.
 
---
 
## Platform-Specific Notes
 
### Windows
 
```powershell
cd C:\Projects\CS690FinalProject\StreamTrack\StreamTrackApp
dotnet run
```
 
> Use **Windows Terminal** rather than `cmd.exe`. Windows Terminal renders Spectre.Console's colours and box-drawing characters correctly.
 
### macOS
 
```bash
cd ~/CS690FinalProject/StreamTrack/StreamTrackApp
dotnet run
```
 
If you see a security warning the first time, go to **System Settings → Privacy & Security** and allow it.
 
### Linux
 
```bash
cd ~/CS690FinalProject/StreamTrack/StreamTrackApp
dotnet run
```
 
If `dotnet` is not found after installing the SDK, add it to your PATH:
 
```bash
export PATH=$PATH:$HOME/.dotnet
```
 
Add that line to `~/.bashrc` or `~/.zshrc` to make it permanent.
 
### GitHub Codespaces
 
The .NET SDK is pre-installed. Open a Codespace from the repository, then:
 
```bash
cd StreamTrack/StreamTrackApp
dotnet run
```
 
Your data is stored at `~/.config/StreamTrack/watchlist.json` inside the Codespace. Note that Codespace storage is ephemeral — if you destroy the Codespace your data is lost unless you commit the file or back it up elsewhere.
 
---
 
## Where Your Data is Stored
 
StreamTrack saves your watchlist automatically after every action. No manual saving is needed.
 
| Environment | File location |
|-------------|--------------|
| Windows | `%APPDATA%\StreamTrack\watchlist.json` |
| macOS | `~/.config/StreamTrack/watchlist.json` |
| Linux | `~/.config/StreamTrack/watchlist.json` |
| GitHub Codespaces | `~/.config/StreamTrack/watchlist.json` |
 
The file is plain JSON and can be opened in any text editor, backed up, or copied to another machine.
 
---
 
## Updating to a New Version
 
### If you downloaded a ZIP
 
1. Download the latest ZIP from the repository
2. Extract it over your existing folder
3. Run `dotnet run` from `StreamTrack/StreamTrackApp` as normal — your data file is stored separately and is never affected
### If you cloned with Git
 
```bash
cd CS690FinalProject
git pull
cd StreamTrack/StreamTrackApp
dotnet run
```
 
---
 
## Uninstalling
 
StreamTrack has no system installer. To remove it completely:
 
1. Delete the project folder
2. Optionally delete your data:
   - Windows: delete `%APPDATA%\StreamTrack\`
   - macOS / Linux: delete `~/.config/StreamTrack/`
---
 
## Troubleshooting
 
**`dotnet: command not found`**
The .NET SDK is not installed or not on your PATH. Reinstall from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0) and restart your terminal.
 
**`error: Unable to load the service index for source https://api.nuget.org`**
Your network is blocking NuGet. Connect to a different network for the first `dotnet run`, then you can work offline afterward.
 
**`The SDK version required ... could not be found`**
You have a different version of .NET installed. Download .NET 10 specifically from [dotnet.microsoft.com/download/dotnet/10.0](https://dotnet.microsoft.com/download/dotnet/10.0).
 
**Display looks garbled or shows strange characters**
Your terminal does not support ANSI escape codes. Use Windows Terminal, macOS Terminal, or a modern Linux terminal emulator. Avoid `cmd.exe`.
 
**My watchlist disappeared after destroying a Codespace**
Codespace storage is ephemeral. Back up your `watchlist.json` file by downloading it or committing it before destroying the Codespace.
 
**My watchlist is empty after updating**
Check that the data file exists at the path in [Where Your Data is Stored](#where-your-data-is-stored). The file is never touched by a `git pull`.
 
---
