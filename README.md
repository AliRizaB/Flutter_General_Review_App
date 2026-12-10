# Flutter General Review App

A modular, offline-first personal media catalog and review application built with **Flutter** and **GetX**. Designed to organize, track, rate, and review **Games**, **Movies & TV**, **Books**, **Anime**, and **Personal Interests** through a customizable hierarchical category system, backed by local SQLite persistence and automated metadata lookup across four external REST and GraphQL APIs.

---

## Screenshots

| Main Categories | Subcategories & Color Coding| Media Grid & Status Borders| Multi-API Search & Entry | Profile | Custom Statuses |
|:--:|:--:|:--:|:--:|:--:|:--:|
| <img src="docs/screenshots/Categories.jpg" width="210" height="480" alt="Main Categories"/> | <img src="docs/screenshots/SubCategory.jpg" width="210" height="480" alt="Subcategories"/> | <img src="docs/screenshots/MediaList.jpg" width="210" height="480" alt="Media Grid"/> | <img src="docs/screenshots/MediaAdd.jpg" width="210" height="480" alt="Add Media Modal"/> | <img src="docs/screenshots/Profile.jpg" width="210" height="480" alt="Profile"/> | <img src="docs/screenshots/Statuses.jpg" width="210" height="480" alt="Statuses"/>

---

## Key Features

- **Hierarchical Category & Subcategory Organization:** Structure your library with top-level categories (e.g., *Games*, *Movies*, *Books*) and color-coded subcategories (e.g., *Souls + Souls-like*, *JRPG*, *Action Adventure*) using `flex_color_picker`.
- **Customizable Statuses & Visual Indicators:** Define custom tracking statuses with dedicated colors displayed as `dotted_border` frames around media cover cards for immediate visual scanning.
- **Multi-Provider Metadata Autocomplete:** Integrated `flutter_typeahead` search with debouncing and pagination to automatically fetch titles, descriptions, and cover artwork from:
  - **IGDB API** (Games — authenticated via Twitch Developer Client ID & Secret)
  - **OMDb API** (Movies & TV Series — user-configured API key)
  - **Open Library API** (Books — keyless REST integration)
  - **AniList GraphQL API** (Anime — keyless GraphQL integration)
  - **Manual Entry Fallback:** Seamless manual creation with local gallery/camera cover selection (`image_picker`) when offline or cataloging custom entries.
- **Offline-First SQLite Storage & `.db` Portability:** Full relational CRUD persistence powered by `sqflite`, complete with native `.db` file export and import via `file_picker` for local backups and device migration.
- **Rich Review & Rating System:** Rate entries using a 5-tier emotional scale plus a favorite star indicator alongside detailed personal review notes.
- **Adaptive Dark Theme & Custom Typography:** Styled with `FlexColorScheme` (dark emerald/forest palette) and the custom `Isometra` typeface paired with `auto_size_text` for responsive layouts.

---

## Architecture & Tech Stack

The codebase follows a **modular, feature-first architecture** built on GetX, isolating state controllers, repository data access, external API services, and reusable UI widgets:

| Layer / Concern                | Technology / Package                                                                              |
|:------------------------------ |:------------------------------------------------------------------------------------------------- |
| **Framework & Language**       | Flutter (Dart)                                                                                    |
| **State Management & Routing** | `get` (`BaseController`, reactive state, named routes, dependency injection)                      |
| **Local Database**             | `sqflite`, `path`, `path_provider` (SQLite relational storage & `.db` backup/restore)             |
| **Key-Value Preferences**      | `shared_preferences` (API credentials & user configuration persistence)                           |
| **Networking & APIs**          | `dio` (IGDB / Twitch OAuth, OMDb REST, Open Library REST, AniList GraphQL)                        |
| **Search & Media Input**       | `flutter_typeahead`, `image_picker`, `file_picker`, `url_launcher`                                |
| **UI & Theming**               | `flex_color_scheme`, `flex_color_picker`, `dotted_border`, `flutter_rating_bar`, `auto_size_text` |

### Project Structure

```text
lib/
├── base/
│   └── base_controller.dart        # Shared GetX controller lifecycle & state helpers
├── models/
│   ├── app_category.dart           # Category & subcategory domain models + SQLite mapping
│   ├── app_media.dart              # Core media entity & API payload parsing
│   ├── media_review.dart           # User ratings, favorite flags, and review notes
│   └── media_status.dart           # Customizable status definitions & border color metadata
├── modules/
│   ├── category/                   # Category & subcategory management views/controllers
│   ├── home/                       # Root navigation shell (Categories & Profile tabs)
│   ├── media/                      # Media grid listing, multi-API TypeAhead modal, detail views
│   ├── profile/                    # API key configuration (IGDB, OMDb) & .db export/import
│   ├── review/                     # Review & rating creation/editing components
│   ├── shared/                     # Reusable cross-module widgets (dialogs, selectors, fields)
│   └── status/                     # Custom status creation & color assignment module
├── repositories/                   # Data abstraction layer mediating controllers and SQLite
├── routes/                         # Centralized GetX route definitions & bindings
├── services/                       # SQLite DB service, Dio HTTP clients, SharedPreferences wrapper
└── main.dart                       # App initialization, dependency setup, and FlexColorScheme theme
```
