# Development Guide

> This page covers everything a new developer needs to understand, build, and extend StreamTrack.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Setting Up the Development Environment](#setting-up-the-development-environment)
  - [GitHub Codespaces](#github-codespaces)
  - [Local Machine](#local-machine)
- [Project Structure](#project-structure)
- [File Responsibilities](#file-responsibilities)
- [Data Model](#data-model)
- [How the Application Flows](#how-the-application-flows)
- [Adding a New Feature](#adding-a-new-feature)
- [Code Conventions](#code-conventions)
- [Common Commands](#common-commands)

---

## Tech Stack

| Concern | Technology |
|---------|-----------|
| Language | C# 13 |
| Runtime | .NET 10 |
| UI library | [Spectre.Console](https://spectreconsole.net/) 0.49.1 |
| Persistence | JSON via `System.Text.Json` |
| IDE | Any — VS Code, Rider, or Visual Studio all work |

---

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) — verify with `dotnet --version` (must show `10.x.x`)
- Git

No database, no external services, no environment variables are required.

---

## Setting Up the Development Environment

### GitHub Codespaces

The fastest way to get started. The default Codespaces image includes the .NET SDK.

1. Navigate to the repository on GitHub
2. Click **Code → Codespaces → Create codespace on main**
3. Once the Codespace opens, run in the terminal:

```bash
dotnet restore
dotnet run
```

### Local Machine

```bash
# 1. Clone the repo
git clone https://github.com/djtarulis/CS690FinalProject.git
cd CS690FinalProject

# 2. Restore dependencies (downloads Spectre.Console from NuGet)
dotnet restore

# 3. Run the app
dotnet run

# 4. Build without running
dotnet build
```

---

## Project Structure

```
CS690FinalProject/
├── StreamTrack.csproj     # Project file and NuGet dependencies
├── Program.cs             # Entry point
├── Models.cs              # Data types and enums
├── StorageService.cs      # JSON read/write
├── Display.cs             # All Spectre.Console rendering
├── Menus.cs               # All interactive screens and user flows
└── README.md              # Quick start instructions
```

All application code lives in the root. There are no subdirectories or namespaces beyond `StreamTrack`.

---

## File Responsibilities

### `Models.cs`
Defines all data types. No logic, no I/O.

- `WatchlistEntry` — the central record: title, type, status, priority, notes, source, timestamps, and episode progress
- `WatchStatus` enum — `WantToWatch | Watching | Watched`
- `TitleType` enum — `Movie | Series | MiniSeries`
- `Priority` enum — `High | Medium | Low`

### `StorageService.cs`
Handles all file I/O. Has two public methods:

- `Load()` — reads `watchlist.json` and deserializes it; returns an empty list if the file does not exist
- `Save(List<WatchlistEntry>)` — serializes and overwrites `watchlist.json`

The storage path is determined at runtime via `Environment.SpecialFolder.ApplicationData`. Enum values are serialized as strings (not integers) for human readability.

### `Display.cs`
Owns everything visual. No business logic, no prompts. Key methods:

- `RenderWatchlist(entries)` — renders the full table using `Spectre.Console.Table`
- `RenderEntryDetail(entry)` — renders the single-entry `Panel`
- `StatusMarkup / PriorityMarkup / TypeMarkup` — return colour-coded markup strings
- `Header()` — clears the screen and renders the app title rule
- `Success / Info / Warn` — single-line status messages

### `Menus.cs`
Contains all interactive logic as static methods. The call tree is:

```
RunMainMenu()
 ├── RunWatchlistMenu()
 │    └── OpenTitle()
 │         └── RunEntryDetail()
 │              ├── ChangeStatus()
 │              ├── UpdateProgress()
 │              └── EditDetails()
 ├── AddTitle(quick: false)   ← FR-2.1 full add
 └── AddTitle(quick: true)    ← FR-6.1 quick add
```

Every action that modifies data calls `StorageService.Save()` immediately.

### `Program.cs`
Three lines: load data, run the main menu, catch unexpected exceptions.

---

## Data Model

```csharp
public class WatchlistEntry
{
    public Guid     Id             { get; set; }   // unique identifier
    public string   Title          { get; set; }   // display name
    public TitleType Type          { get; set; }   // Movie | Series | MiniSeries
    public WatchStatus Status      { get; set; }   // WantToWatch | Watching | Watched
    public Priority Priority       { get; set; }   // High | Medium | Low
    public string   Notes          { get; set; }   // freeform notes
    public string   Source         { get; set; }   // where the recommendation came from
    public DateTime AddedAt        { get; set; }   // creation timestamp
    public int?     CurrentSeason  { get; set; }   // null = not started
    public int?     CurrentEpisode { get; set; }
    public int?     TotalSeasons   { get; set; }   // optional
    public int?     TotalEpisodes  { get; set; }   // optional (per season)
}
```

The watchlist is stored as a flat JSON array. There is no relational structure — all data lives in one file.

---

## How the Application Flows

1. `Program.cs` calls `StorageService.Load()` → `List<WatchlistEntry>`
2. The list is passed by reference into `Menus.RunMainMenu()`
3. All screens operate on that same list in memory
4. After any mutation, the screen calls `StorageService.Save(entries)` to persist immediately
5. The app loops on the main menu until the user selects Exit

There is no background thread, no async I/O, and no caching layer.

---

## Adding a New Feature

1. **If you need a new data field** — add it to `WatchlistEntry` in `Models.cs`. Because `System.Text.Json` ignores unknown fields by default, existing saved files will still load fine.
2. **If you need a new screen** — add a static method to `Menus.cs` and wire it into the relevant parent menu.
3. **If you need new display logic** — add a method to `Display.cs`. Keep all `AnsiConsole` calls inside `Display.cs` and `Menus.cs` only; do not call it from `StorageService` or `Models`.
4. **Always call `StorageService.Save(entries)`** immediately after any mutation.

---

## Code Conventions

- **Nullable reference types are enabled.** Use `string?` for optional strings; non-nullable fields must be initialized.
- **Enum values are serialized as strings** via `JsonStringEnumConverter` — do not change this, or existing saved files will break.
- **All Spectre.Console markup** uses `[colour]text[/]` syntax. Use `Markup.Escape()` on any user-supplied string before embedding it in markup.
- **No LINQ side-effects** — LINQ is used for filtering and sorting only; mutations go through explicit loops or method calls.
- **No modularity requirement at this iteration** — everything is in one flat namespace and four files. That is intentional for Iteration 1.

---

## Common Commands

```bash
# Run the application
dotnet run

# Build only (check for compile errors)
dotnet build

# Restore NuGet packages
dotnet restore

# Clean build artifacts
dotnet clean

# Run with a specific configuration
dotnet run --configuration Release
```

---
