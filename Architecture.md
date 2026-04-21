## Architecture
 
The project uses a three-layer architecture on .NET 10. Business logic is isolated from the console UI and file system, keeping the application testable and extensible.
 
**Layer 1 — Presentation** — `ConsoleUI` drives the menu loop, `DisplayRenderer` formats output, and `InputHandler` parses keyboard input. No business logic lives here.
 
**Layer 2 — Application** — `WatchlistService` handles adding, removing, filtering, and sorting. `ProgressService` manages episode tracking. `SearchService` provides autocomplete and title lookup. Services call down to repositories only.
 
**Layer 3 — Data** — `WatchlistRepo`, `ProgressRepo`, and `TitleRepo` each read and write JSON files on disk. This is the only layer that knows about the file system.
 
**External integration (future):** `SearchService` will eventually call a Platform API for streaming availability data. This is shown as a dashed dependency in the diagram and is out of scope for the MVP.
 
![Architecture Diagram](docs/images/architecture.png)
 
---