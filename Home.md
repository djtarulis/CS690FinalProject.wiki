<html><body>
<!--StartFragment--><html><head></head><body><h1>Project Requirements Wiki</h1>
<blockquote>
<p>A centralized platform to help users track viewing progress, manage watchlists, and find where to watch their favorite content.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#overview">Overview</a></li>
<li><a href="#user-scenario">User Scenario</a></li>
<li><a href="#business-requirement">Business Requirement</a></li>
<li><a href="#use-cases--functional-requirements">Use Cases &amp; Functional Requirements</a></li>
<li><a href="#non-functional-requirements">Non-Functional Requirements</a></li>
</ul>
<hr>
<h1>Overview</h1>
<h2>User Scenario</h2>
<blockquote>
<p><em>A Day in the Life of Lucas</em></p>
</blockquote>
<p><strong>Morning</strong>
Lucas scrolls through his streaming service, trying to remember which episode of his favorite series he watched last. <em>"Was I on episode 5 or 6?"</em> he wonders, annoyed at having to skim through scenes to jog his memory.</p>
<p><strong>Late Morning</strong>
While chatting with a coworker, Lucas hears about a new movie that sounds interesting. <em>"You have to watch it!"</em> they say, but by the time Lucas gets home, he's forgotten the title. <em>"I should write these down somewhere,"</em> he mutters.</p>
<p><strong>Lunch</strong>
Lucas realizes he's spent hours scrolling through streaming platforms recently, looking for something to watch. <em>"If I had a list of shows and movies I want to see, this wouldn't happen,"</em> he thinks.</p>
<p><strong>Afternoon</strong>
Lucas browses social media and sees recommendations for several shows with great reviews. He feels overwhelmed by all the options and wonders how to prioritize what to watch next.</p>
<p><strong>Evening</strong>
As Lucas winds down, he reflects on how much he loves discovering new content but wishes he had a way to stay organized. <em>"If I could track what I've watched, what I want to watch, and where to find it, my evenings would be so much better,"</em> he resolves.</p>
<hr>

## Business Requirement

The system must provide a centralized platform that allows users to track viewing progress, save and prioritize content recommendations, and identify where to watch them — eliminating the disorganization that leads to lost progress, forgotten titles, and wasted time browsing.

---

## Constraints
 
These are hard constraints that are fixed and non-negotiable for the project. All design and implementation decisions must operate within these boundaries.
 
| ID | Constraint | Description |
|----|------------|-------------|
| CON-1 | Console-based UI | The application interface must be entirely console/terminal-based. No graphical or web-based UI is permitted. |
| CON-2 | .NET 10 | The application must be built using the latest version of .NET (currently .NET 10). No other frameworks or runtimes are permitted. |

---

## Use Cases

| Priority | Use Case | Reasoning |
|----------|----------|-----------|
| 🔴 High | UC-1 — Track Viewing Progress | This is the first pain point Lucas experiences every single day. Without it, the application has no core value. |
| 🔴 High | UC-2 — Save Content for Later | The second most immediate pain — Lucas actively loses recommendations in real time. This is the other half of the core loop. |
| 🔴 High | UC-3 — Browse a Personal Watchlist | Browsing your own list is the direct payoff for saving content. UC-2 without UC-3 is a write-only black box. |
| 🟡 Medium | UC-6 — Quick Capture | Reduces friction for UC-2, but in a console app the capture flow is already minimal. Important but not blocking. |
| 🟡 Medium | UC-4 — Prioritize Content | Valuable for decision fatigue, but only meaningful once the user has enough saved content to feel overwhelmed. |

---
 
### Functional Requirements
 
| Priority | ID | Requirement | Reasoning |
|----------|----|-------------|-----------|
| 🔴 High | [FR-1.1](https://github.com/djtarulis/CS690FinalProject/issues/1) | Mark titles as Watched / Watching / Want to Watch | Core state tracking — everything else builds on this |
| 🔴 High | [FR-1.2](https://github.com/djtarulis/CS690FinalProject/issues/2) | Log season and episode for series | Directly solves Lucas's opening problem |
| 🔴 High | [FR-2.1](https://github.com/djtarulis/CS690FinalProject/issues/4) | Add a title manually | Entry point for the entire watchlist feature |
| 🔴 High | [FR-3.1](https://github.com/djtarulis/CS690FinalProject/issues/8) | Filter and sort watchlist | Makes the list usable once it grows beyond a handful of items |
| 🔴 High | [FR-6.1](https://github.com/djtarulis/CS690FinalProject/issues/15) | Add a title with only a name (minimal friction) | Encourages consistent use; a lengthy entry flow will be abandoned |
| 🟡 Medium | [FR-1.3](https://github.com/djtarulis/CS690FinalProject/issues/3) | View watch history | Useful reference, but secondary to tracking in-progress content |
| 🟡 Medium | [FR-2.2](https://github.com/djtarulis/CS690FinalProject/issues/5) | Attach a note or source to a title | Adds context but not required for the core loop |
| 🟡 Medium | [FR-2.3](https://github.com/djtarulis/CS690FinalProject/issues/6) | Remove or archive titles | Necessary for list hygiene but not day-one critical |
| 🟡 Medium | [FR-2.4](https://github.com/djtarulis/CS690FinalProject/issues/7) | Prioritize or reorder items | Pairs with UC-4; only valuable once the list has volume |
| 🟡 Medium | [FR-4.1](https://github.com/djtarulis/CS690FinalProject/issues/10) | Assign priority level to a title | Enables sorting by importance |
| 🟡 Medium | [FR-4.2](https://github.com/djtarulis/CS690FinalProject/issues/11) | Sort watchlist by priority | Requires FR-4.1 first |
| 🟡 Medium | [FR-6.2](https://github.com/djtarulis/CS690FinalProject/issues/16) | Search autocomplete for titles | Reduces misspellings, but complex to implement in a console UI |
| 🟢 Low | [FR-3.2](https://github.com/djtarulis/CS690FinalProject/issues/9) | Tag or categorize titles | Nice to have for organization; adds UI complexity |
| 🟢 Low | [FR-4.3](https://github.com/djtarulis/CS690FinalProject/issues/12) | Suggest next title to watch | Dependent on having sufficient history and priorities set |
| 🟢 Low | [FR-5.1](https://github.com/djtarulis/CS690FinalProject/issues/13) | Display streaming platform per title | Requires external data integration |
| 🟢 Low | [FR-5.2](https://github.com/djtarulis/CS690FinalProject/issues/14) | Refresh platform availability | Infrastructure complexity; low MVP value |
 
---
 
### Non-Functional Requirements
 
| Priority | ID | Requirement | Reasoning |
|----------|----|-------------|-----------|
| 🔴 High | [NFR-3.1](https://github.com/djtarulis/CS690FinalProject/issues/19) | Data must persist reliably | Without persistence, the app is useless — users lose all their data on exit |
| 🔴 High | [NFR-1.1](https://github.com/djtarulis/CS690FinalProject/issues/17) | Add a title in under 10 seconds | A slow capture flow breaks the quick-capture use case entirely |
| 🔴 High | [NFR-6.1](https://github.com/djtarulis/CS690FinalProject/issues/25) | Modular platform integrations | Even if platform features are low priority now, building them tightly coupled creates technical debt |
| 🟡 Medium | [NFR-2.1](https://github.com/djtarulis/CS690FinalProject/issues/18) | Watchlist loads within 3 seconds | Acceptable startup time for a console app |
| 🟡 Medium | [NFR-3.2](https://github.com/djtarulis/CS690FinalProject/issues/20) | Platform data refreshes regularly | Only relevant once platform integration is built |
| 🟡 Medium | [NFR-6.2](https://github.com/djtarulis/CS690FinalProject/issues/26) | Onboarding documentation | Important for maintainability; less urgent than user-facing features |
| 🟢 Low | [NFR-4.1](https://github.com/djtarulis/CS690FinalProject/issues/21) | Unlimited watchlist size | Not a real constraint for a personal-use console app at MVP scale |
| 🟢 Low | [NFR-4.2](https://github.com/djtarulis/CS690FinalProject/issues/22) | Accommodate new platforms | Follows from NFR-6.1; only relevant in later iterations |
| 🟢 Low | [NFR-5.1](https://github.com/djtarulis/CS690FinalProject/issues/23) | Secure data storage | Local personal data on a personal machine is low risk at MVP scale |
| 🟢 Low | [NFR-5.2](https://github.com/djtarulis/CS690FinalProject/issues/24) | No third-party data sharing | No external integrations exist yet at MVP stage |
 
---

## Prototype
 
The sketches below represent the core console UI. Each screen shows what a user would see in their terminal at key moments in the application.

The prototype covers four screens:
 
- **Main Menu** — the application entry point with numbered navigation options
- **Watchlist View** — a tabular list of saved titles with status, priority, and platform
- **Add Title Flow** — the step-by-step console prompts for capturing a new title
- **Title Detail View** — the full detail screen for a single title including episode tracking

<img width="1062" height="737" alt="CS690Prototype" src="https://github.com/user-attachments/assets/703d3d9f-6159-42f4-9285-42479e704702" />
 
---