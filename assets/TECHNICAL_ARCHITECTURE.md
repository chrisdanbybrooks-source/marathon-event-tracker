# Marathon Event Manager — Technical Architecture

## 1. Purpose and scope

This document describes the profile-enabled Marathon Event Manager application as delivered in this folder. It covers the browser application, its scripts and libraries, local persistence, profile selection, GitHub data storage, offline support, and the main data structures.

The application is a static, client-side web app. GitHub Pages (or another static web host) serves the application files. There is no application server or database service. Application data is held in the browser's `localStorage` while being edited and is synchronised on request with a profile-specific GitHub repository.

## 2. System context and data boundaries

```mermaid
flowchart LR
    Person[Family member] --> Browser[Browser]
    Browser -->|loads static files| Tracker[Public tracker repository / GitHub Pages]
    Browser -->|local edits and current working copy| Local[(Browser localStorage)]
    Browser -->|GitHub Contents API with token| API[GitHub API]
    API --> James[(James-marathon-event-data)]
    API --> Luke[(Luke-marathon-event-data)]
    API --> Test[(Test-marathon-event-data)]
    Browser -->|map tiles| OSM[OpenStreetMap tile service]
    Browser -->|Markdown libraries and Mermaid on demand| CDN[jsDelivr CDN]
```

The tracker repository contains the app code and static resources. Each data repository contains one profile's `data.json` backup and may also contain documentation files. The app chooses the data repository using the selected profile; GitHub does not automatically associate or link the repositories.

Profile selection is a convenience for routing data, not a sign-in or security boundary. The GitHub token is stored in each browser's local storage. Because the shared token is permitted to access all three data repositories, someone who has the token can access all three through GitHub. The private repositories restrict access to people without that token or other GitHub permissions.

## 3. Browser application layers

```mermaid
flowchart TB
    subgraph Presentation[Presentation: index.html]
        DOM[Sections, forms, navigation, dialogs]
        CSS[Inline styles and responsive layout]
    end

    subgraph AppScripts[Application scripts]
        Shell[app-shell.js<br/>configuration, profile selector, shared state helpers]
        Workflows[app-event-workflows.js<br/>events, activities, diary, routes, backup and restore]
        Cloud[cloud-and-activity-admin.js<br/>GitHub sync, profiles, documentation, admin actions]
        Fitness[fitness.js<br/>Garmin imports and metric processing]
        Analytics[activity-analytics-dashboard.js<br/>charts, fitness scores and insights]
    end

    subgraph BrowserServices[Browser services]
        Storage[(localStorage)]
        Files[File picker and downloads]
        Worker[service-worker.js]
    end

    DOM --> Shell
    DOM --> Workflows
    DOM --> Cloud
    DOM --> Fitness
    DOM --> Analytics
    Shell --> Storage
    Workflows --> Storage
    Cloud --> Storage
    Fitness --> Storage
    Analytics --> Storage
    Workflows --> Files
    Fitness --> Files
    Worker -->|caches selected app shell files| BrowserServices
```

All app scripts are classic browser scripts loaded by the HTML, rather than ES modules. They share browser globals and call functions defined by scripts loaded earlier. Keep the script order in both `index.html` and `V5.1-DEV.html` in sync when changing dependencies.

### Main files and responsibilities

| File | Responsibility |
|---|---|
| `index.html` | Published application page, markup, styles, navigation, forms, and script loading order. |
| `V5.1-DEV.html` | Development copy of the same page; keep it aligned if it remains in use. |
| `assets/app-shell.js` | Shared app configuration and helpers, profile-to-repository mapping, profile selector, token setup, and shared UI/state helpers. |
| `assets/app-event-workflows.js` | Event setup and training phases, activities and imports, diary, route display, event summary, archives, and full backup/restore workflows. |
| `assets/cloud-and-activity-admin.js` | GitHub API read/write, profile switching, cloud status, remote documentation, and cloud/admin workflows. |
| `assets/fitness.js` | Garmin export import and normalisation for supported fitness observations and training metrics. |
| `assets/activity-analytics-dashboard.js` | Activity charts, fitness dashboards, scoring, trends, and coaching insight presentation. |
| `manifest.json` | Installable web app name, launch page, icons, and screenshots. |
| `service-worker.js` | Caches the app shell resources listed in `FILES_TO_CACHE` and removes obsolete named caches during activation. |
| `icons/` | App icons referenced by the manifest and HTML. |
| `screenshots/` | Install-prompt screenshots referenced by the manifest and service worker. |
| `assets/docs/` | Markdown help and technical documents displayed in the app. |

## 4. Script and library dependencies

The HTML loads these browser libraries before the application scripts:

| Library | How it is used |
|---|---|
| Leaflet (`assets/leaflet.js`, `assets/leaflet.css`) | Interactive route maps. Map tiles are requested from OpenStreetMap. |
| Leaflet GPX (`assets/gpx.min.js`) | Parses and displays GPX route files with Leaflet. |
| Chart.js (`assets/chart.min.js`) | Renders activity and fitness charts. |
| Chart.js annotation plugin (`assets/chartjs-plugin-annotation.min.js`) | Adds annotations to applicable charts. |
| Marked (jsDelivr) | Converts Markdown help documents to HTML. |
| DOMPurify (jsDelivr) | Sanitises converted Markdown before it is inserted into the page. |
| Mermaid (jsDelivr, loaded on demand) | Renders Mermaid diagrams inside documentation. If it cannot load, the diagram source remains readable as code. |

```mermaid
flowchart LR
    HTML[index.html or V5.1-DEV.html] --> Leaflet[Leaflet]
    Leaflet --> GPX[Leaflet GPX plugin]
    HTML --> Chart[Chart.js]
    Chart --> Annotation[Annotation plugin]
    HTML --> Marked[Marked]
    HTML --> Purify[DOMPurify]
    Marked --> Docs[Markdown documentation]
    Purify --> Docs
    Docs -. Mermaid blocks only .-> Mermaid[Mermaid loaded on demand]
    Shell[app-shell.js] --> Workflows[app-event-workflows.js]
    Shell --> Cloud[cloud-and-activity-admin.js]
    Workflows --> Fitness[fitness.js]
    Fitness --> Analytics[activity-analytics-dashboard.js]
    Cloud --> Analytics
    GPX --> Workflows
    Annotation --> Fitness
    Annotation --> Analytics
```

The application also uses browser-provided APIs such as `localStorage`, `FileReader`, `fetch`, the Cache API, and the Service Worker API. Network-dependent features require internet access: GitHub sync, remote help documents, CDN libraries, Mermaid diagrams, and map tiles.

## 5. User-facing feature areas

The page groups the app into these workflows:

- **Current event and dashboard:** selected profile label, event summary, and recent activity dashboard.
- **Event setup:** event details and six training periods (base, build, peak, race-specific, taper, and race week).
- **Training activities:** manual entry, CSV import, history, filters, and editing.
- **Route:** GPX upload or remote route, map preview, and route notes.
- **Diary:** dated personal training notes.
- **Analytics and fitness:** adherence and distance charts, readiness/health metrics, trends, and training guidance.
- **Fitness imports:** Garmin exports are read in the browser and their supported observations are normalised into the app's fitness data.
- **Race and review:** race outcome, post-race review, and event archives.
- **Cloud and files:** explicit GitHub backup upload/download, local full-backup export/import, and documentation display.

## 6. Local state and backup data

`localStorage` is the app's working data store for the current browser origin. The app reads and writes separate keys for event details, activities, race outcome, post-race review, event archives, diary entries, fitness metrics, and event-specific route data. The selected profile (`userProfile`), GitHub token (`githubToken`), and last-sync display value are also stored locally. The token, selected profile, and sync display value are not fields in the exported cloud backup.

The cloud/full backup object is assembled by `buildBackup()` and contains:

```text
schemaVersion
backupType
backupDate
currentEvent
activities[]
raceOutcome
postRaceReview
eventArchive[]
fitnessMetrics { schemaVersion, imports[], observations[] }
diaryEntries[]
eventRoute
```

The backup/restore code validates and normalises older supported schema versions before restoring values to local storage. Restoring route data first clears older route keys and route UI, then restores the event route. `createEmptyBackup()` supplies an empty data set when a profile repository exists but does not yet contain `data.json`.

```mermaid
flowchart LR
    UI[User actions] --> Keys[Per-feature localStorage keys]
    Keys --> Build[buildBackup / Export Full Backup]
    Build --> Json[JSON backup object]
    Json -->|Upload Backup or profile switch| Github[(Selected repo: data.json)]
    Github -->|Download Backup or profile switch| Json2[Downloaded JSON]
    Json2 --> Migrate[Validate and migrate schema]
    Migrate --> Restore[restoreBackup]
    Restore --> Keys
    Json -->|Export Full Backup| File[Local JSON file]
    File -->|Restore Full Backup| Migrate
```

## 7. Profile selection and GitHub synchronisation

The profile mapping is defined in `assets/app-shell.js` under `USER_DATA_REPOSITORIES`:

| Selected profile | GitHub data repository |
|---|---|
| James | `James-marathon-event-data` |
| Luke | `Luke-marathon-event-data` |
| Test | `Test-marathon-event-data` |

`GITHUB_OWNER` in the same file identifies the account that owns those repositories. `GITHUB_FILE` is `data.json`. If an owner or repository name changes, update the mapping before publishing.

The GitHub token is entered via **Configure GitHub Token** and stored in the current browser's local storage. It must be a fine-grained token with access to the three data repositories and **Contents: Read and write**. The tracker app files do not contain the token.

Normal cloud upload/download is user initiated. Profile switching performs this sequence:

```mermaid
sequenceDiagram
    actor User
    participant UI as App page
    participant LS as Browser localStorage
    participant GH as GitHub Contents API
    participant Repo as Profile data repository

    User->>UI: Choose another profile
    UI->>LS: Read current profile, token and working data
    UI->>User: Ask to save current profile and continue
    User->>UI: Confirm
    opt Current profile has meaningful data
        UI->>GH: Read existing data.json SHA
        GH->>Repo: Check current backup
        UI->>GH: PUT backup with current SHA
        GH->>Repo: Save current profile data.json
    end
    UI->>GH: Read selected profile repository and data.json
    GH->>Repo: Return selected profile backup (or not found)
    UI->>LS: Set selected profile and restore backup or empty backup
    UI->>User: Refresh event, activity, diary, route and fitness views
```

If profile loading fails after the current profile has been saved, the app restores the prior profile and its working data in the browser. The Contents API uses the current file SHA when updating an existing `data.json`; GitHub may reject an update based on a stale SHA. The app does not merge two people's simultaneous edits. To reduce collisions, avoid editing the same profile from multiple devices at the same time and upload before switching devices.

### Remote documentation

The app can load bundled Markdown from `assets/docs/` or read `README.md` and files under `docs/` from the selected profile repository. To show remote help for every profile, put the same documentation files in each data repository. Remote documentation uses the active profile's repository and the same GitHub token.

## 8. Offline and deployment behaviour

`manifest.json` describes the app's installable name, launch URL, icons, and screenshots. `service-worker.js` caches the resources listed in its `FILES_TO_CACHE` array, including the main HTML page, manifest, core local libraries, icons, and screenshots. The service worker enables the cached shell to reopen offline after a successful installation/cache step; it does not make GitHub synchronisation, external CDN libraries, remote documentation, or map tiles available offline.

The published site is normally served from the tracker repository with GitHub Pages. Data repositories are separate and can be private. When updating the tracker repository, preserve required existing static files such as icons and screenshots, because the manifest and service worker refer to them.

## 9. Operational and security notes

- A selected profile is a routing label, not an authenticated identity. Anyone with the shared token can read and write every repository covered by that token.
- Each browser has its own local working copy and token. A new device must select the intended profile, configure the token, and download that profile's backup before editing.
- Sync is manual; local edits are not continuously written to GitHub. Upload a backup before leaving a device or switching to another device.
- A profile with no `data.json` starts with an empty backup. Do not initialise Luke or Test by copying James's data file.
- The local JSON export provides an independent backup path. It is not automatically uploaded to GitHub.
- The source is a static browser app. Any secret included in the published HTML or JavaScript would be visible to visitors; the token should only be entered through the app's token prompt and kept in browser storage.

## 10. Change guide

| If you change... | Review these related parts |
|---|---|
| Profile names or repository names | `USER_DATA_REPOSITORIES`, selector UI, and this document's repository table. |
| GitHub owner or backup filename | `GITHUB_OWNER`, `GITHUB_FILE`, Contents API calls, and this document. |
| Backup fields or local storage keys | `buildBackup()`, `createEmptyBackup()`, migration/validation, `restoreBackup()`, and import/export paths. |
| A script dependency or global library | Script order in both HTML pages, browser globals, and this dependency diagram. |
| Cached app resources | `FILES_TO_CACHE` in `service-worker.js`; ensure every listed file exists at the deployed path. |
| A documentation file | The documentation button/path in both HTML pages and the bundled or remote repository location. |

