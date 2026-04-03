# Kotatsu — High-Level Project Overview

This document summarizes the **Kotatsu** repository layout, architecture, and how the pieces fit together. It is derived from the codebase and Gradle configuration in this workspace.

## What This Project Is

**Kotatsu** is a **free, open-source Android manga reader** (`applicationId`: `org.koitharu.kotatsu`) that aggregates **online manga catalogues** via a separate parser library, plus **local/CBZ reading**, **downloads**, **favorites**, **history**, **chapter tracking**, **sync**, and **third-party “scrobbling”** (progress on Shikimori, AniList, MAL, Kitsu, etc.).

The upstream README notes that **project support has ended** (legal/policy context). The codebase remains a useful reference for an Android client built around pluggable web sources.

## Repository Layout (Root)

| Path | Role |
|------|------|
| `app/` | Single Android application module — almost all product code lives here. |
| `gradle/` | Gradle wrapper and `libs.versions.toml` (dependency versions). |
| `metadata/` | Store-style listings (e.g. F-Droid): short/long descriptions and screenshots per locale. |
| `.github/` | Issue templates and lightweight workflows (e.g. site deploy trigger, issue moderation). |
| `.weblate/` | Weblate-related metadata for translations (strings are primarily under `app/src/main/res/values-*`). |
| `build.gradle`, `settings.gradle`, `gradle.properties` | Root Gradle build; **`settings.gradle` includes only `:app`**. |
| `gradlew` / `gradlew.bat` | Gradle wrapper entrypoints. |
| `LICENSE` | GPLv3 (see README). |
| `CONTRIBUTING.md` | Contribution guidelines. |
| `README.md` | User-facing feature list, badges, screenshots, license/DMCA disclaimer. |

Build artifacts (`build/`, `.gradle/`) and IDE files (`.idea/`, `local.properties`) are local/environment-specific and are not part of the “design” of the app.

## Technology Stack (from Gradle)

- **Language**: Kotlin (JVM 11), with **KSP** for code generation (Room, Hilt).
- **UI**: AndroidX (AppCompat, Fragment, RecyclerView, ViewPager2, Material Components), **View Binding**.
- **DI**: **Dagger Hilt** (`@HiltAndroidApp` on `BaseApp`, `@AndroidEntryPoint` on activities).
- **Persistence**: **Room** (`MangaDatabase`, entities/daos under `core/db/`, migrations in `core/db/migrations/`).
- **Concurrency**: **Kotlin Coroutines**, **WorkManager** (background jobs: tracker, cleanup, backups scheduling, etc.).
- **Networking / images**: **OkHttp** (custom clients/interceptors), **Coil 3** for image loading (including GIF, SVG, AVIF), **Subsampling Scale Image View (SSIV)** for large page bitmaps in the reader.
- **Serialization**: **kotlinx.serialization** (JSON).
- **Crash reporting**: **ACRA** (HTTP + dialog).
- **External catalogue logic**: **`com.github.KotatsuApp:kotatsu-parsers`** — version pinned in `gradle/libs.versions.toml`, overridable with `-DparsersVersionOverride=…` at build time.

## Build Variants

Defined in `app/build.gradle`:

- **debug** — `applicationIdSuffix .debug`; extra tooling (e.g. LeakCanary, WorkManager inspector).
- **release** — minify/shrink enabled, ProGuard rules.
- **nightly** — based on release, `.nightly` suffix, dynamic version name/code from build date; extra diagnostics similar to debug in places.

`KotatsuApp` is **flavor-specific** (`src/debug`, `src/release`, `src/nightly`): thin shells around shared `BaseApp` in `main`.

## Application Entry and “Shell”

- **`BaseApp`** (`core/BaseApp.kt`): `@HiltAndroidApp`, wires **WorkManager** to `HiltWorkerFactory`, initializes theme, **Conscrypt** on older Android for TLS, **ACRA**, database invalidation observers, local manga index updates, and scheduled work.
- **Launcher**: `MainActivity` (`main/ui/MainActivity.kt`) — bottom navigation, search, and fragments for primary sections (history, favorites container, etc.).
- **Deep links / intents**: `AndroidManifest.xml` registers `DetailsActivity`, `ReaderActivity`, list/search activities, and custom schemes (e.g. `kotatsu://`, `https://kotatsu.app/manga`).

## Package Map (`org.koitharu.kotatsu.*`)

Top-level feature areas under `app/src/main/kotlin/org/koitharu/kotatsu/`:

| Package | Purpose |
|---------|---------|
| **`core`** | Shared infrastructure: **`BaseApp`**, Hilt modules (`AppModule`, `NetworkModule`, …), **Room** DB, **OkHttp** stack, cookies, WebView helpers for JS-heavy sources, **Coil** setup, prefs (`AppSettings`), navigation helpers, UI base classes (`BaseActivity`, `BaseFragment`), utilities. |
| **`main`** | Home shell: `MainActivity`, navigation, main ViewModels. |
| **`explore`** | Browsing/discovery of online catalogues. |
| **`search`** | Search flows, suggestions, multi-search activity. |
| **`details`** | Manga detail screens, related titles, prefetch services. |
| **`reader`** | Reading UI: pagers (standard, vertical/webtoon, double-page variants), tap zones, reader settings, color filters, domain/data for the session. |
| **`download`** | Chapter download pipeline and storage integration. |
| **`local`** | On-device manga, CBZ, indexing, cleanup workers, storage UI. |
| **`favourites`** | Favorites and categories. |
| **`history`** | Reading history. |
| **`bookmarks`** | Per-page bookmarks. |
| **`tracker`** | “New chapters” tracking: Room entities/DAOs, workers, updates feed UI. |
| **`scrobbling`** | External tracker services (Shikimori, AniList, MAL, Kitsu, etc.) — Hilt module and UI. |
| **`sync`** | Account-based sync (Android **SyncAdapter** pattern: authenticator, sync services for history/favorites). |
| **`backups`** | Backup/restore, optional periodic backup, `AppBackupAgent` referenced from manifest. |
| **`settings`** | Preferences screens (sources, reader, network, appearance, …). |
| **`suggestions`** | Recommendations UI/logic. |
| **`stats`** | Usage/statistics UI. |
| **`browser`** | In-app browser / ad list updates where needed. |
| **`image`** | Image-related helpers beyond Coil defaults. |
| **`list`**, **`filter`**, **`picker`**, **`remotelist`**, **`alternatives`** | List UIs, filters, pickers, remote list/search affordances. |
| **`widget`** | Home screen widgets (e.g. shelf, recent). |

This is **feature-oriented packaging**: each area typically contains `ui/`, `domain/`, and/or `data/` style subpackages where complexity warrants it (e.g. `reader`, `tracker`, `sync`).

## How Online Manga Flows Through the App

1. **Sources** come from the **`kotatsu-parsers`** library (`org.koitharu.kotatsu.parsers` package). That library defines sources, models (`Manga`, chapters, pages), and parsing rules.

2. The app implements **`MangaLoaderContext`** via **`MangaLoaderContextImpl`** (`core/parser/MangaLoaderContextImpl.kt`): it supplies the shared **OkHttp** client, cookie jar, **WebView**-backed JS evaluation for sources that need it, locale/config via `SourceSettings`, and other platform hooks.

3. **HTTP** goes through **`MangaHttpClient`**-qualified OkHttp (see `NetworkModule` / `AppModule`): interceptors may handle headers, image proxies, captcha-related flows, etc.

4. **Persistence**: metadata and user state (favorites, history, tracks, chapters cache references, etc.) live in **Room** (`MangaDatabase`).

5. **Presentation**: Activities/Fragments + ViewModels observe flows/LiveData from repositories and use **AdapterDelegates** for RecyclerView lists.

## Data Layer Highlights

- **Room** is the primary structured store for manga rows, chapters, tags, preferences, and tracker-related tables; DAOs live under `core/db/dao/` and feature-specific packages (e.g. `tracker/data`).
- **WorkManager** runs periodic or one-off tasks (chapter checks, cleanup, backup schedules).
- **File storage** for downloads and local manga uses DocumentFile/scoped storage patterns plus index maintenance (`local`).

## Tests

- **Unit tests**: `app/src/test/kotlin/…` (e.g. utilities, reader domain, version parsing).
- **Android instrumented tests**: `app/src/androidTest/…` with Hilt test runner (`HiltTestRunner` in `defaultConfig`).

## Related Projects (Not in This Repo)

- **`KotatsuApp/kotatsu-parsers`**: Maintains the catalogue/source implementations and counts (README cites 1200+ sources).
- Translations: **Weblate** (linked from README).

## Quick Mental Model

```mermaid
flowchart LR
  subgraph parsers_lib [kotatsu-parsers library]
    Sources[Manga sources]
    Models[Domain models]
  end
  subgraph app [Kotatsu Android app]
    Ctx[MangaLoaderContextImpl]
    HTTP[OkHttp + interceptors]
    DB[(Room)]
    UI[Activities / Fragments / ViewModels]
  end
  Sources --> Ctx
  Ctx --> HTTP
  HTTP --> Sources
  UI --> Ctx
  UI --> DB
  Ctx --> UI
```

In one sentence: **Kotatsu is a single-module Android app that combines a pluggable parser engine (separate library), a persistent local database, and Material UI to deliver search, reading, downloads, sync, and tracking around third-party manga sites — without hosting manga content itself.**
