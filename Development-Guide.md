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
 
To load sample data so you can see all features immediately:
 
```bash
mkdir -p ~/.config/StreamTrack
cp watchlist.json ~/.config/StreamTrack/watchlist.json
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
    │   ├── WatchlistService.cs    # Business logic (filter, sort, search, tags, suggest...)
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
 
- `WatchlistEntry` — the central record. Fields:
  - `Id`, `Title`, `Type`, `Status`, `Priority`, `Notes`, `Source`, `AddedAt`
  - `Platform` — the streaming service where the title can be watched (FR-5.1)
  - `Tags` — a list of freeform category labels (FR-3.2)
  - `WatchedAt` — timestamp set automatically when status is changed to Watched (FR-1.3)
  - `CurrentSeason`, `CurrentEpisode`, `TotalSeasons`, `TotalEpisodes` — episode progress
- `WatchStatus` enum — `WantToWatch | Watching | Watched`
- `TitleType` enum — `Movie | Series | MiniSeries`
- `Priority` enum — `High | Medium | Low`
### `StorageService.cs`
Handles all file I/O. Two public methods, both accepting an optional `filePath` parameter:
 
- `Load(string? filePath = null)` — reads `watchlist.json` and deserializes it; returns an empty list if the file does not exist. When called without arguments uses the AppData path; when called with a path (by tests) uses that path instead.
- `Save(List<WatchlistEntry> entries, string? filePath = null)` — serializes and overwrites the JSON file. Same optional path behaviour as `Load`.
Enum values are serialized as strings (not integers) for human readability.
 
### `WatchlistService.cs`
Contains all business logic. No console I/O, no file I/O — fully unit-testable. Key methods:
 
- `Filter(entries, statusFilter)` — returns entries matching a status, or all if filter is null
- `FilterByTag(entries, tag)` — returns entries that contain a given tag (case-insensitive)
- `Search(entries, term)` — case-insensitive substring match on title (FR-6.2)
- `Sort(entries, sortMode)` — returns a sorted copy; does not mutate the original
- `Add(entries, title, ...)` — creates and appends a new entry; returns it
- `Remove(entries, entry)` — removes an entry; returns true if removed
- `UpdateProgress(entry, season, episode, ...)` — sets episode position; auto-promotes WantToWatch → Watching
- `SetStatus(entry, status)` — sets status; auto-stamps `WatchedAt` when set to Watched; clears it otherwise
- `AddTag(entry, tag)` — adds a tag if not already present (case-insensitive dedup) (FR-3.2)
- `RemoveTag(entry, tag)` — removes a tag (FR-3.2)
- `AllTags(entries)` — returns all unique tags across all entries, sorted alphabetically
- `Suggest(entries)` — returns the highest-priority WantToWatch entry, ties broken by most recently added (FR-4.3)
### `DisplayService.cs`
Pure text-formatting helpers with no Spectre.Console dependency — fully unit-testable. Key methods:
 
- `StatusText(status)` — plain label e.g. `"Want to Watch"`
- `PriorityText(priority)` — `"High"`, `"Medium"`, or `"Low"`
- `TypeText(type)` — `"Movie"`, `"Series"`, or `"Mini-Series"`
- `ProgressText(entry)` — e.g. `"S2 Ep 4/10"`, `"Not started"`, or `"-"` for movies
- `FormatDate(date)` — e.g. `"Mar 15, 2026"`
- `BuildSummaryLine(entry)` — full plain-text one-liner for any entry
### `Display.cs`
Owns all Spectre.Console rendering. Uses `DisplayService` for plain-text values and wraps them in colour markup. The watchlist table now includes a **Platform** column. The entry detail panel now shows Platform, Tags, and WatchedAt when present.
 
### `Menus.cs`
Contains all interactive logic as static methods. The call tree is:
 
```
RunMainMenu()
 ├── RunWatchlistMenu()            ← Filter (status + tag) + Sort
 │    └── OpenTitle()
 │         └── RunEntryDetail()
 │              ├── ChangeStatus()       ← WatchlistService.SetStatus
 │              ├── UpdateProgress()     ← WatchlistService.UpdateProgress
 │              ├── ManageTags()         ← WatchlistService.AddTag / RemoveTag
 │              └── EditDetails()        ← includes Platform field
 ├── RunWatchHistory()             ← FR-1.3 dedicated history screen
 ├── RunSuggest()                  ← FR-4.3 suggestion panel
 ├── RunSearch()                   ← FR-6.2 title search
 ├── AddTitle(quick: false)        ← FR-2.1 full add (includes Platform)
 └── AddTitle(quick: true)         ← FR-6.1 quick add
```
 
### `Program.cs`
Three lines: load data, run the main menu, catch unexpected exceptions.
 
---
 
## Data Model
 
```csharp
public class WatchlistEntry
{
    public Guid         Id             { get; set; }  // unique identifier
    public string       Title          { get; set; }  // display name
    public TitleType    Type           { get; set; }  // Movie | Series | MiniSeries
    public WatchStatus  Status         { get; set; }  // WantToWatch | Watching | Watched
    public Priority     Priority       { get; set; }  // High | Medium | Low
    public string       Notes          { get; set; }  // freeform notes
    public string       Source         { get; set; }  // where the recommendation came from
    public string       Platform       { get; set; }  // streaming service (FR-5.1)
    public List<string> Tags           { get; set; }  // freeform categories (FR-3.2)
    public DateTime     AddedAt        { get; set; }  // creation timestamp
    public DateTime?    WatchedAt      { get; set; }  // set when Watched (FR-1.3)
    public int?         CurrentSeason  { get; set; }  // null = not started
    public int?         CurrentEpisode { get; set; }
    public int?         TotalSeasons   { get; set; }  // optional
    public int?         TotalEpisodes  { get; set; }  // optional (per season)
}
```
 
---
 
## How the Application Flows
 
1. `Program.cs` calls `StorageService.Load()` → `List<WatchlistEntry>`
2. The list is passed into `Menus.RunMainMenu()`
3. All screens delegate business logic to `WatchlistService`
4. `Display.cs` uses `DisplayService` for plain-text values and wraps them in Spectre markup
5. After any mutation, the screen calls `StorageService.Save(entries)` immediately
6. The app loops on the main menu until the user selects Exit
There is no background thread, no async I/O, and no caching layer.
 
---
 
## Testing
 
### Running Tests
 
From anywhere in the repo (if a solution file is present):
 
```bash
dotnet test
```
 
Or from the test project folder directly:
 
```bash
cd StreamTrack/StreamTrack.Tests
dotnet test --logger "console;verbosity=detailed"
```
 
### Test Project Structure
 
The test project references only the source files that have no Spectre.Console dependency. `Display.cs` and `Menus.cs` are excluded because they require Spectre to compile. Source files are linked via relative `<Compile Include="...">` paths rather than a project reference.
 
```xml
<ItemGroup>
  <Compile Include="../StreamTrackApp/Models.cs" />
  <Compile Include="../StreamTrackApp/WatchlistService.cs" />
  <Compile Include="../StreamTrackApp/StorageService.cs" />
  <Compile Include="../StreamTrackApp/DisplayService.cs" />
</ItemGroup>
```
 
### What Is Tested
 
| Test class | Module | Tests | What is covered |
|------------|--------|-------|-----------------|
| `WatchlistServiceTests` | `WatchlistService` | 34 | Filter, FilterByTag, Search, all sort modes, sort immutability, progress tracking, auto-promote, SetStatus with WatchedAt stamp/clear, AddTag/RemoveTag/AllTags dedup, Suggest priority logic, Add with platform, Remove |
| `StorageServiceTests` | `StorageService` | 11 | Save/load round-trip, all fields preserved, null progress fields, enum string serialization, file/directory creation, overwrite, empty list, GUID preservation |
| `DisplayServiceTests` | `DisplayService` | 14 | All enum labels (Theory), all ProgressText cases, date formatting, BuildSummaryLine |
 
### Design Philosophy
 
`WatchlistService` was extracted from `Menus.cs` to separate business rules from console interaction. `DisplayService` was extracted from `Display.cs` to separate text formatting from rendering. Both are Spectre-free and fully testable. `Menus.cs` and `Display.cs` are thin wrappers that require a live terminal to test and are intentionally excluded from the test project.
 
---
 
## Adding a New Feature
 
1. **New data field** — add to `WatchlistEntry` in `Models.cs`. `System.Text.Json` ignores unknown fields, so existing saved files load fine.
2. **New business logic** — add a method to `WatchlistService.cs` with a corresponding test in `WatchlistServiceTests.cs`.
3. **New screen** — add a static method to `Menus.cs` wired into the relevant parent menu. Delegate all logic to `WatchlistService`.
4. **New formatting** — add a method to `DisplayService.cs` with a test, then use it in `Display.cs` wrapped in Spectre markup.
5. **Always call `StorageService.Save(entries)`** immediately after any mutation.
---
 
## Code Conventions
 
- **Nullable reference types are enabled.** Use `string?` for optional strings; non-nullable fields must be initialized.
- **Enum values are serialized as strings** via `JsonStringEnumConverter` — do not change this or existing saved files will break.
- **All Spectre.Console markup** uses `[colour]text[/]` syntax. Always call `Markup.Escape()` on user-supplied strings before embedding them in markup.
- **No LINQ side-effects** — LINQ is used for filtering and sorting only; mutations go through `WatchlistService`.
- **No AnsiConsole calls outside `Display.cs` and `Menus.cs`** — `WatchlistService`, `StorageService`, and `DisplayService` must stay Spectre-free.
---
 
## Common Commands
 
```bash
# Run the application
cd StreamTrack/StreamTrackApp
dotnet run
 
# Run all tests (from repo root with solution file)
dotnet test
 
# Run tests with verbose output
cd StreamTrack/StreamTrack.Tests
dotnet test --logger "console;verbosity=detailed"
 
# Build only
dotnet build
 
# Restore NuGet packages
dotnet restore
 
# Clean build artifacts
dotnet clean
```
 
---
