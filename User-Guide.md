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
  - [Filtering](#filtering)
  - [Sorting](#sorting)
- [Managing a Title](#managing-a-title)
  - [Changing Status](#changing-status)
  - [Tracking Progress](#tracking-progress)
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
 
4 title(s) in your watchlist
 
  What would you like to do?
  > View Watchlist
    Add Title
    Quick Add (name only)
    Exit
```
 
| Option | What it does |
|--------|-------------|
| View Watchlist | Browse, filter, and sort your saved titles |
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
╭───┬─────────────────────┬──────────┬─────────────┬──────────┬──────────╮
│ # │ Title               │ Type     │ Status      │ Priority │ Progress │
├───┼─────────────────────┼──────────┼─────────────┼──────────┼──────────┤
│ 1 │ The Bear            │ Series   │ Watching    │ High     │ S2 Ep 4  │
│ 2 │ Severance           │ Series   │ Want to W.  │ High     │ -        │
│ 3 │ Dune Part Two       │ Movie    │ Watched     │ Medium   │ -        │
╰───┴─────────────────────┴──────────┴─────────────┴──────────┴──────────╯
```
 
From here you can open a title, filter the list, change the sort order, or go back.
 
### Filtering
 
Choose **Filter by status** to show only titles matching a specific status:
 
- **Want to Watch** — titles you have saved but not started
- **Watching** — titles currently in progress
- **Watched** — titles you have finished
The active filter is shown at the top of the list. Choose **Clear filters** to return to the full list.
 
### Sorting
 
Choose **Change sort order** to re-order the list:
 
| Sort option | Description |
|-------------|-------------|
| Date Added | Most recently added first (default) |
| Priority | High → Medium → Low |
| Title (A-Z) | Alphabetical by title name |
| Status | Groups by watch status |
 
---
 
## Managing a Title
 
Select **Open a title** from the watchlist view, then choose the title you want. This opens the **detail view**:
 
```
╭─ The Bear ──────────────────────────────────────╮
│ Type:     Series                                 │
│ Status:   Watching                               │
│ Priority: High                                   │
│ Added:    Mar 15, 2026                           │
│                                                  │
│ Progress                                         │
│   Season 2, Episode 4 / 10                       │
│   Total seasons: 3                               │
╰──────────────────────────────────────────────────╯
```
 
### Changing Status
 
Choose **Change status** to move a title between:
 
- **Want to Watch** — saved but not started
- **Watching** — currently in progress
- **Watched** — finished
### Tracking Progress
 
For series and mini-series, choose **Update progress** to log where you are:
 
1. Enter the current season number
2. Enter the current episode number
3. Optionally add the total number of seasons
4. Optionally add the total number of episodes for the current season
If the title is still set to *Want to Watch*, it will automatically be promoted to *Watching* when you save progress.
 
### Editing Details
 
Choose **Edit details** to update any field that was set when the title was added: name, type, priority, notes, and source.
 
### Deleting a Title
 
Choose **Delete entry** and confirm at the prompt. This permanently removes the title from your watchlist.
 
---
 
## Your Data
 
StreamTrack saves your watchlist automatically after every action. No manual saving is needed. Your data is stored in a single JSON file on your machine:
 
| Platform | Location |
|----------|----------|
| Windows | `%APPDATA%\StreamTrack\watchlist.json` |
| macOS / Linux | `~/.config/StreamTrack/watchlist.json` |
 
You can back this file up, copy it to another machine, or inspect it in any text editor.
 
---