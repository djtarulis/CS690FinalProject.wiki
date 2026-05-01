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
- [Testing](#testing)
  - [Running Tests](#running-tests)
  - [Test Project Structure](#test-project-structure)
  - [What Is Tested](#what-is-tested)
  - [Design Philosophy](#design-philosophy)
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
| Testing | xUnit 2.9.3 |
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
cd StreamTrack/StreamTrackApp
dotnet restore
dotnet run
```
 
### Local Machine
 
```bash
# 1. Clone the repo
git clone https://github.com/djtarulis/CS690FinalProject.git
cd CS690FinalProject/StreamTrack/StreamTrackApp
 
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
└── StreamTrack/
    ├── StreamTrackApp/            # Main application
    │   ├── StreamTrackApp.csproj  # Project file and NuGet dependencies
    │   ├── Program.cs             # Entry point
    │   ├── Models.cs              # Data types and enums
    │   ├── StorageService.cs      # JSON read/write
    │   ├── WatchlistService.cs    # Business logic (filter, sort, add, remove, progress)
    │   ├── DisplayService.cs      # Pure text formatting helpers
    │   ├── Display.cs             # Spectre.Console rendering
    │   └── Menus.cs               # Interactive screens and user flows
    └── StreamTrack.Tests/         # xUnit test project
        ├── StreamTrack.Tests.csproj
        ├── WatchlistServiceTests.cs
        ├── StorageServiceTests.cs
        └── DisplayServiceTests.cs
```
 
---
 
## File Responsibilities
 
### `Models.cs`
Defines all data types. No logic, no I/O.
 
- `WatchlistEntry` — the central record: title, type, status, priority, notes, source, timestamps, and episode progress
- `WatchStatus` enum — `WantToWatch | Watching | Watched`
- `TitleType` enum — `Movie | Series | MiniSeries`
- `Priority` enum — `High | Medium | Low`
### `StorageService.cs`
Handles all file I/O. Two public methods, both accepting an optional `filePath` parameter:
 
- `Load(string? filePath = null)` — reads `watchlist.json` and deserializes it; returns an empty list if the file does not exist. When called without arguments, uses the AppData path. When called with a path (by tests), uses that path instead.
- `Save(List<WatchlistEntry> entries, string? filePath = null)` — serializes and overwrites the JSON file. Same optional path behaviour as `Load`.
Enum values are serialized as strings (not integers) for human readability. The optional path parameter allows full testing without touching the real user data file.
 
### `WatchlistService.cs`
Contains all business logic for operating on the watchlist. No console I/O, no file I/O — fully unit-testable. Key methods:
 
- `Filter(entries, statusFilter)` — returns entries matching a status, or all entries if filter is null
- `Sort(entries, sortMode)` — returns a sorted copy by `"Priority"`, `"Title (A-Z)"`, `"Status"`, or `"Date Added"`; does not mutate the original list
- `Add(entries, title, ...)` — creates a new entry with full or default fields and appends it to the list; returns the new entry
- `Remove(entries, entry)` — removes an entry from the list; returns true if removed
- `UpdateProgress(entry, season, episode, ...)` — sets season/episode and auto-promotes status from WantToWatch → Watching
- `SetStatus(entry, status)` — explicitly sets any status on any entry
### `DisplayService.cs`
Pure text-formatting helpers with no Spectre.Console dependency — fully unit-testable. `Display.cs` uses these methods internally to build its markup strings. Key methods:
 
- `StatusText(status)` — returns a plain label e.g. `"Want to Watch"`
- `PriorityText(priority)` — returns `"High"`, `"Medium"`, or `"Low"`
- `TypeText(type)` — returns `"Movie"`, `"Series"`, or `"Mini-Series"`
- `ProgressText(entry)` — formats episode progress e.g. `"S2 Ep 4/10"`, `"Not started"`, or `"-"` for movies
- `FormatDate(date)` — returns e.g. `"Mar 15, 2026"`
- `BuildSummaryLine(entry)` — returns a full plain-text one-liner for any entry
### `Display.cs`
Owns all Spectre.Console rendering. Uses `DisplayService` for plain-text values and wraps them in colour markup. Key methods:
 
- `RenderWatchlist(entries)` — renders the full table
- `RenderEntryDetail(entry)` — renders the single-entry panel
- `StatusMarkup / PriorityMarkup / TypeMarkup` — return colour-coded markup strings
- `Header()` — clears the screen and renders the app title rule
- `Success / Info / Warn` — single-line status messages
### `Menus.cs`
Contains all interactive logic as static methods. Delegates business logic to `WatchlistService`. The call tree is:
 
```
RunMainMenu()
 ├── RunWatchlistMenu()          ← uses WatchlistService.Filter + Sort
 │    └── OpenTitle()
 │         └── RunEntryDetail()
 │              ├── ChangeStatus()     ← calls WatchlistService.SetStatus
 │              ├── UpdateProgress()   ← calls WatchlistService.UpdateProgress
 │              └── EditDetails()
 ├── AddTitle(quick: false)      ← calls WatchlistService.Add   (FR-2.1)
 └── AddTitle(quick: true)       ← calls WatchlistService.Add   (FR-6.1)
```
 
Every action that modifies data calls `StorageService.Save(entries)` immediately.
 
### `Program.cs`
Three lines: load data, run the main menu, catch unexpected exceptions.
 
---
 
## Data Model
 
```csharp
public class WatchlistEntry
{
    public Guid        Id             { get; set; }  // unique identifier
    public string      Title          { get; set; }  // display name
    public TitleType   Type           { get; set; }  // Movie | Series | MiniSeries
    public WatchStatus Status         { get; set; }  // WantToWatch | Watching | Watched
    public Priority    Priority       { get; set; }  // High | Medium | Low
    public string      Notes          { get; set; }  // freeform notes
    public string      Source         { get; set; }  // where the recommendation came from
    public DateTime    AddedAt        { get; set; }  // creation timestamp
    public int?        CurrentSeason  { get; set; }  // null = not started
    public int?        CurrentEpisode { get; set; }
    public int?        TotalSeasons   { get; set; }  // optional
    public int?        TotalEpisodes  { get; set; }  // optional (per season)
}
```
 
The watchlist is stored as a flat JSON array. There is no relational structure — all data lives in one file.
 
---
 
## How the Application Flows
 
1. `Program.cs` calls `StorageService.Load()` → `List<WatchlistEntry>`
2. The list is passed into `Menus.RunMainMenu()`
3. All screens delegate business logic to `WatchlistService`
4. `Display.cs` uses `DisplayService` for plain-text values and wraps them in Spectre markup
5. After any mutation, the screen calls `StorageService.Save(entries)` to persist immediately
6. The app loops on the main menu until the user selects Exit
There is no background thread, no async I/O, and no caching layer.
 
---
 
## Testing
 
### Running Tests
 
```bash
# From the repo root
cd StreamTrack/StreamTrack.Tests
dotnet test
 
# With detailed output
dotnet test --logger "console;verbosity=detailed"
```
 
### Test Project Structure
 
The test project references only the source files that have no Spectre.Console dependency. `Display.cs` and `Menus.cs` are excluded because they require Spectre to compile. Source files are linked directly via relative `<Compile Include="...">` paths rather than a project reference, which avoids pulling in Spectre.Console as a transitive dependency.
 
```xml
<ItemGroup>
  <Compile Include="../StreamTrackApp/Models.cs" />
  <Compile Include="../StreamTrackApp/WatchlistService.cs" />
  <Compile Include="../StreamTrackApp/StorageService.cs" />
  <Compile Include="../StreamTrackApp/DisplayService.cs" />
</ItemGroup>
```
 
### What Is Tested
 
| Test class | Module under test | Number of tests | What is covered |
|------------|------------------|-----------------|-----------------|
| `WatchlistServiceTests` | `WatchlistService` | 19 | Filtering by each status and edge cases, all four sort modes, sort immutability, progress tracking with and without totals, auto-promote rule, status changes, full and quick add, unique ID generation, remove |
| `StorageServiceTests` | `StorageService` | 11 | Save/load round-trip, all field types preserved, null progress fields, enum string serialization, file creation, directory auto-creation, overwrite behaviour, empty list, GUID preservation |
| `DisplayServiceTests` | `DisplayService` | 14 | All enum-to-text conversions (Theory), all five ProgressText cases, date formatting, BuildSummaryLine content and special character handling |
 
Each `StorageServiceTests` test runs in its own isolated temporary directory created in the constructor and deleted in `Dispose()`, so tests never touch AppData and never interfere with each other.
 
### Design Philosophy
 
The three modules chosen for testing were specifically written without any Spectre.Console imports so they can run without a terminal. `WatchlistService` was extracted from `Menus.cs` to separate business rules from console interaction. `DisplayService` was extracted from `Display.cs` to separate text formatting from rendering. This keeps `Menus.cs` and `Display.cs` as thin wrappers that are difficult to unit test (they require user input and a live terminal) while ensuring all meaningful logic is covered by tests.
 
---
 
## Adding a New Feature
 
1. **If you need a new data field** — add it to `WatchlistEntry` in `Models.cs`. `System.Text.Json` ignores unknown fields by default, so existing saved files will still load fine.
2. **If you need new business logic** — add a method to `WatchlistService.cs` and write a corresponding test in `WatchlistServiceTests.cs`.
3. **If you need a new screen** — add a static method to `Menus.cs` and wire it into the relevant parent menu. Call `WatchlistService` for all logic rather than writing it inline.
4. **If you need new formatting** — add a method to `DisplayService.cs` with a test, then consume it in `Display.cs` wrapped in Spectre markup.
5. **Always call `StorageService.Save(entries)`** immediately after any mutation.
---
 
## Code Conventions
 
- **Nullable reference types are enabled.** Use `string?` for optional strings; non-nullable fields must be initialized.
- **Enum values are serialized as strings** via `JsonStringEnumConverter` — do not change this, or existing saved files will break.
- **All Spectre.Console markup** uses `[colour]text[/]` syntax. Use `Markup.Escape()` on any user-supplied string before embedding it in markup.
- **No LINQ side-effects** — LINQ is used for filtering and sorting only; mutations go through explicit method calls on `WatchlistService`.
- **No AnsiConsole calls outside `Display.cs` and `Menus.cs`** — `WatchlistService`, `StorageService`, and `DisplayService` must remain Spectre-free so they stay testable.
---
 
## Common Commands
 
```bash
# Run the application
cd StreamTrack/StreamTrackApp
dotnet run
 
# Run all tests
cd StreamTrack/StreamTrack.Tests
dotnet test
 
# Run tests with verbose output
dotnet test --logger "console;verbosity=detailed"
 
# Build only (check for compile errors)
dotnet build
 
# Restore NuGet packages
dotnet restore
 
# Clean build artifacts
dotnet clean
```
 
---