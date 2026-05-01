# User Guide
 
> **StreamTrack** is a console-based watchlist manager. Use it to save titles you want to watch, track where you are in a series, and keep your list organized so you spend less time browsing and more time watching.
 
---
 
## Table of Contents
 
- [Getting Started](#getting-started)
- [Main Menu](#main-menu)
- [Adding a Title](#adding-a-title)
  - [Full Add](#full-add)
  - [Quick Add](#quick-add)
- [Viewing Your Watchlist](#viewing-your-watchlist)
  - [Filtering by Status](#filtering-by-status)
  - [Filtering by Tag](#filtering-by-tag)
  - [Sorting](#sorting)
- [Searching Titles](#searching-titles)
- [Watch History](#watch-history)
- [Suggest Something to Watch](#suggest-something-to-watch)
- [Managing a Title](#managing-a-title)
  - [Changing Status](#changing-status)
  - [Tracking Progress](#tracking-progress)
  - [Managing Tags](#managing-tags)
  - [Editing Details](#editing-details)
  - [Deleting a Title](#deleting-a-title)
- [Your Data](#your-data)
---
 
## Getting Started
 
When you launch StreamTrack you will see the **Main Menu**. All navigation is done using the arrow keys to move the highlight and **Enter** to confirm a selection. You never need to type a menu number.
 
---
 
## Main Menu
 
```
StreamTrack
─────────────────────────────
 
12 title(s) in your watchlist
 
  What would you like to do?
  > View Watchlist
    Watch History
    Suggest Something to Watch
    Search Titles
    Add Title
    Quick Add (name only)
    Exit
```
 
| Option | What it does |
|--------|-------------|
| View Watchlist | Browse, filter, and sort your saved titles |
| Watch History | See every title you have marked as Watched |
| Suggest Something to Watch | Get a recommendation from your Want to Watch list |
| Search Titles | Find titles by name |
| Add Title | Add a new title with full details |
| Quick Add (name only) | Save a title instantly with just its name |
| Exit | Close the application |
 
---
 
## Adding a Title
 
### Full Add
 
Choose **Add Title** from the main menu. You will be prompted for:
 
| Field | Required | Notes |
|-------|----------|-------|
| Title name | Yes | The name of the movie or show |
| Type | Yes | Movie, Series, or Mini-Series |
| Status | Yes | Want to Watch, Watching, or Watched |
| Priority | Yes | High, Medium, or Low |
| Platform | No | Where to watch it e.g. Netflix, Hulu (press Enter to skip) |
| Notes | No | Any freeform notes (press Enter to skip) |
| Source | No | Where you heard about it (press Enter to skip) |
 
After confirming, the entry is saved immediately.
 
### Quick Add
 
Choose **Quick Add (name only)** from the main menu. You only need to type the title name and press **Enter**. The entry is saved with these defaults:
 
- Type: Movie
- Status: Want to Watch
- Priority: Medium
You can always open the entry later to fill in the remaining details via **Edit details**.
 
---
 
## Viewing Your Watchlist
 
Choose **View Watchlist** from the main menu to see all your saved titles in a table:
 
```
╭───┬──────────────────────┬──────────┬────────────┬──────────┬───────────┬──────────╮
│ # │ Title                │ Type     │ Status     │ Priority │ Platform  │ Progress │
├───┼──────────────────────┼──────────┼────────────┼──────────┼───────────┼──────────┤
│ 1 │ The Bear             │ Series   │ Watching   │ High     │ Hulu      │ S2 Ep 4  │
│ 2 │ Severance            │ Series   │ Want to W. │ High     │ Apple TV+ │ -        │
│ 3 │ Dune Part Two        │ Movie    │ Watched    │ High     │ Max       │ -        │
╰───┴──────────────────────┴──────────┴────────────┴──────────┴───────────┴──────────╯
```
 
From here you can open a title, filter the list, change the sort order, or go back.
 
### Filtering by Status
 
Choose **Filter by status** to show only titles matching a specific status:
 
- **Want to Watch** — titles you have saved but not started
- **Watching** — titles currently in progress
- **Watched** — titles you have finished
### Filtering by Tag
 
Choose **Filter by tag** to show only titles that have a specific tag. The list of available tags is built automatically from whatever tags exist on your entries. If no tags have been added yet this option will tell you so.
 
The current status filter, tag filter, and sort mode are all shown at the top of the list. Choose **Clear filters** to reset all of them at once.
 
### Sorting
 
Choose **Change sort order** to re-order the list:
 
| Sort option | Description |
|-------------|-------------|
| Date Added | Most recently added first (default) |
| Priority | High → Medium → Low |
| Title (A-Z) | Alphabetical by title name |
| Status | Groups by watch status |
 
---
 
## Searching Titles
 
Choose **Search Titles** from the main menu. Type any part of a title name and press Enter. The search is case-insensitive and matches anywhere in the title — searching `bear` will match `The Bear` and `Bear Country`.
 
Results are shown in the same table format as the watchlist. You can open any result directly from the search results screen.
 
---
 
## Watch History
 
Choose **Watch History** from the main menu to see every title you have marked as Watched, sorted by the date you finished it (most recent first).
 
```
╭───┬──────────────────┬─────────┬───────────┬────────────────╮
│ # │ Title            │ Type    │ Platform  │ Date Watched   │
├───┼──────────────────┼─────────┼───────────┼────────────────┤
│ 1 │ Shogun           │ Series  │ Hulu      │ Feb 28, 2026   │
│ 2 │ Arcane           │ Series  │ Netflix   │ Jan 30, 2026   │
│ 3 │ Dune Part Two    │ Movie   │ Max       │ Mar 5, 2026    │
╰───┴──────────────────┴─────────┴───────────┴────────────────╯
```
 
The watch date is set automatically when you change a title's status to **Watched**. If you marked something as Watched before the date tracking was added, it will show as *Unknown*.
 
---
 
## Suggest Something to Watch
 
Choose **Suggest Something to Watch** from the main menu. StreamTrack will pick the highest-priority title from your Want to Watch list and present it in a panel:
 
```
╭─ ▶ Watch This Next ──────────────────╮
│ Blue Eye Samurai                      │
│                                       │
│ Type:     Series                      │
│ Priority: High                        │
│ Platform: Netflix                     │
│                                       │
│ Notes: Animation looks incredible.    │
╰───────────────────────────────────────╯
```
 
You will be asked if you want to start watching it now. If you confirm, the title is automatically marked as **Watching** and saved.
 
Ties between equal-priority titles are broken by most recently added.
 
---
 
## Managing a Title
 
Select **Open a title** from the watchlist view (or from search results), then choose the title you want. This opens the **detail view**:
 
```
╭─ The Bear ────────────────────────────────────╮
│ Type:     Series                               │
│ Status:   Watching                             │
│ Priority: High                                 │
│ Added:    Mar 10, 2026                         │
│ Platform: Hulu                                 │
│ Tags:     Drama, Food                          │
│                                                │
│ Progress                                       │
│   Season 2, Episode 4 / 10                     │
│   Total seasons: 3                             │
│                                                │
│ Notes:  Absolutely intense.                    │
│ Source: Coworker recommendation                │
╰────────────────────────────────────────────────╯
```
 
### Changing Status
 
Choose **Change status** to move a title between:
 
- **Want to Watch** — saved but not started
- **Watching** — currently in progress
- **Watched** — finished
When you mark a title as **Watched** the current date is automatically recorded and will appear in your Watch History.
 
### Tracking Progress
 
For series and mini-series, choose **Update progress** to log where you are:
 
1. Enter the current season number
2. Enter the current episode number
3. Optionally add the total number of seasons
4. Optionally add the total number of episodes for the current season
If the title is still set to *Want to Watch*, it will automatically be promoted to *Watching* when you save progress.
 
### Managing Tags
 
Choose **Manage tags** to add or remove tags on a title. Tags are freeform labels you create yourself — for example Drama, Sci-Fi, Watch with Family, or anything else that helps you organize your list.
 
- Choose **Add tag** and type a label to add it
- Choose **Remove tag** and select from the existing tags to remove one
- Tags are case-insensitive — adding "drama" when "Drama" already exists will not create a duplicate
Tags appear in the detail view and can be used to filter the watchlist.
 
### Editing Details
 
Choose **Edit details** to update any field: name, type, priority, platform, notes, and source.
 
### Deleting a Title
 
Choose **Delete entry** and confirm at the prompt. This permanently removes the title from your watchlist.
 
---
 
## Your Data
 
StreamTrack saves your watchlist automatically after every action. No manual saving is needed. Your data is stored in a single JSON file:
 
| Environment | Location |
|-------------|----------|
| Windows | `%APPDATA%\StreamTrack\watchlist.json` |
| macOS / Linux | `~/.config/StreamTrack\watchlist.json` |
| GitHub Codespaces | `~/.config/StreamTrack/watchlist.json` |
 
You can back this file up, copy it to another machine, or open it in any text editor — it is plain, human-readable JSON.
 
---
