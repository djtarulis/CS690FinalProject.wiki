## Domain Model
 
The domain model represents the five core entities in StreamTrack and their relationships. Designed in Visual Paradigm Online.
 
**Classes**
 
- `User` — the person using the application; holds identity and preferences.
- `WatchlistEntry` — a join between a user and a title, carrying status (Watching / Watched / WantToWatch), priority (High / Medium / Low), notes, and recommendation source.
- `Title` — a movie or series with type, season/episode counts, and release year.
- `Progress` — tracks which season and episode the user is currently on. One record per watchlist entry.
- `Platform` — a streaming service. Titles can be available on many platforms (many-to-many).
- `Genre` — a content category. Titles have a many-to-many relationship with genres.
**Key relationships**
 
A `User` has many `WatchlistEntry` records (1..*). Each entry references one `Title` (*.1) and has one `Progress` record (1.1). A `Title` is available on zero or more `Platform`s (*.*) and belongs to one or more `Genre`s (*.*).
 

<img width="826" height="503" alt="CS690_domain_model" src="https://github.com/user-attachments/assets/a04d3ad4-cee3-491e-9c66-b7e2e77dbab0" />