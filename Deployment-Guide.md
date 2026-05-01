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
- [Platform-Specific Notes](#platform-specific-notes)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Linux](#linux)
- [Where Your Data is Stored](#where-your-data-is-stored)
- [Updating to a New Version](#updating-to-a-new-version)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
---
 
## Requirements
 
| Requirement | Details |
|-------------|---------|
| Operating system | Windows 10/11, macOS 12+, or any modern Linux distro |
| .NET runtime | .NET 10 SDK (free, from Microsoft) |
| Disk space | ~150 MB for the .NET SDK; the app itself is under 1 MB |
| Internet | Only needed once to download the SDK and NuGet packages |
| Terminal | Any terminal app — Windows Terminal, PowerShell, macOS Terminal, bash |
 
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
 
---
 
## Step 2 — Download StreamTrack
 
### Option A — Download as a ZIP (no Git required)
 
1. Go to **[https://github.com/djtarulis/CS690FinalProject](https://github.com/djtarulis/CS690FinalProject)**
2. Click the green **Code** button
3. Click **Download ZIP**
4. Extract the ZIP to a folder of your choice (e.g. `C:\Projects\CS690FinalProject` or `~/CS690FinalProject`)
### Option B — Clone with Git
 
If you have Git installed, open a terminal and run:
 
```bash
git clone https://github.com/djtarulis/CS690FinalProject.git
```
 
---
 
## Step 3 — Run the Application
 
Open a terminal, navigate into the `StreamTrackApp` folder inside the project, and run:
 
```bash
cd CS690FinalProject/StreamTrack/StreamTrackApp
dotnet run
```
 
The first time you run this, .NET will automatically download the Spectre.Console dependency from NuGet (requires internet). This takes about 10–30 seconds. Every subsequent launch is instant.
 
You should see the StreamTrack main menu appear in your terminal.
 
---
 
## Platform-Specific Notes
 
### Windows
 
Open **PowerShell** or **Windows Terminal** and navigate to the project folder:
 
```powershell
cd C:\Projects\CS690FinalProject\StreamTrack\StreamTrackApp
dotnet run
```
 
> **Tip:** Use **Windows Terminal** rather than the legacy `cmd.exe` prompt. Windows Terminal renders Spectre.Console's colours and borders correctly.
 
### macOS
 
Open the **Terminal** app and navigate to the project folder:
 
```bash
cd ~/CS690FinalProject/StreamTrack/StreamTrackApp
dotnet run
```
 
If you see a security warning the first time you run `dotnet`, go to **System Settings → Privacy & Security** and allow it.
 
### Linux
 
Open any terminal emulator and run:
 
```bash
cd ~/CS690FinalProject/StreamTrack/StreamTrackApp
dotnet run
```
 
If `dotnet` is not found after installing the SDK, you may need to add it to your PATH:
 
```bash
export PATH=$PATH:$HOME/.dotnet
```
 
Add that line to your `~/.bashrc` or `~/.zshrc` to make it permanent.
 
---
 
## Where Your Data is Stored
 
StreamTrack saves your watchlist automatically after every action. You never need to save manually.
 
| Platform | File location |
|----------|--------------|
| Windows | `%APPDATA%\StreamTrack\watchlist.json` |
| macOS | `~/.config/StreamTrack/watchlist.json` |
| Linux | `~/.config/StreamTrack/watchlist.json` |
 
To find this file on Windows, paste `%APPDATA%\StreamTrack` into the File Explorer address bar and press Enter.
 
You can back this file up, move it to another machine, or open it in any text editor — it is plain JSON.
 
---
 
## Updating to a New Version
 
### If you downloaded a ZIP
 
1. Download the latest ZIP from the repository
2. Extract it over your existing folder
3. Run `dotnet run` from `StreamTrack/StreamTrackApp` as normal — your data file is stored separately and will not be affected
### If you cloned with Git
 
```bash
cd CS690FinalProject
git pull
cd StreamTrack/StreamTrackApp
dotnet run
```
 
Your watchlist data is stored outside the project folder and is never touched by a Git pull.
 
---
 
## Uninstalling
 
StreamTrack does not use a system installer, so there is nothing to uninstall through the Control Panel or System Settings.
 
To remove it completely:
 
1. Delete the project folder
2. Optionally delete your data file:
   - Windows: delete `%APPDATA%\StreamTrack\`
   - macOS / Linux: delete `~/.config/StreamTrack/`
The .NET SDK itself can be uninstalled through your operating system's standard app uninstaller if you no longer need it.
 
---
 
## Troubleshooting
 
**`dotnet: command not found`**
The .NET SDK is not installed or not on your PATH. Re-run the installer from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0) and restart your terminal.
 
**`error: Unable to load the service index for source https://api.nuget.org`**
Your network is blocking NuGet (common on corporate or university networks). Connect to a different network for the first `dotnet run`, then you can work offline afterward.
 
**`The SDK version required ... could not be found`**
You have a different version of .NET installed. Download the .NET 10 SDK specifically from [dotnet.microsoft.com/download/dotnet/10.0](https://dotnet.microsoft.com/download/dotnet/10.0).
 
**Display looks garbled or shows strange characters**
Your terminal does not support ANSI escape codes. Switch to Windows Terminal, macOS Terminal, or a modern Linux terminal emulator. Avoid legacy `cmd.exe`.
 
**My watchlist disappeared**
Check that the data file exists at the path listed in [Where Your Data is Stored](#where-your-data-is-stored). If the file is missing, check folder permissions.
 
---