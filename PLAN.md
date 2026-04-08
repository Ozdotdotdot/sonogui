# SonoGUI iOS App — Full Plan

## Context

SonoGUI is an iPhone app that controls the `sonotuid` daemon — a Go server that serves
local music files to Sonos speakers. The daemon exposes a REST + Server-Sent Events API
on port 8989 (file server on 8990). This app is functionally equivalent to the existing
`sonotui` Rust TUI, but designed as a polished iOS-native controller.

**Stack:** Swift, SwiftUI, TCA (The Composable Architecture), iOS 26+
**Distribution:** App Store
**Design language:** Liquid Glass (iOS 26)

---

## Daemon API Quick Reference

### Base
- REST: `http://{host}:8989`
- Files/Art: `http://{host}:8990`

### Endpoints
```
GET  /status                    → StatusResponse
GET  /events                    → SSE stream

POST /play | /pause | /stop | /next | /prev
POST /seek                      {seconds: Int}
POST /volume                    {value: Int}        # 0–100
POST /volume/relative           {delta: Int}
POST /linein

GET  /speakers                  → [Speaker]
POST /speakers/active           {uuid: String}
POST /reconnect

GET  /queue                     → [QueueItem]
POST /queue                     {uri, metadata}
POST /queue/batch               {paths: [String]}
DELETE /queue
POST /queue/{pos}/play
DELETE /queue/{pos}
POST /queue/reorder             {from: Int, to: Int}

GET  /library                   → [LibraryEntry]
GET  /library/{path}            → [LibraryEntry]
GET  /library/search?q=         → [LibraryEntry]
POST /library/rescan

GET  /albums                    → [AlbumSummary]
GET  /albums/{id}               → AlbumDetail
GET  /albums/search?q=          → [AlbumSummary]

GET  /art/{hash}                → JPEG
```

### SSE Event Types
```
transport     {state: "PLAYING|PAUSED_PLAYBACK|STOPPED|TRANSITIONING"}
track         {title, artist, album, art_url, duration, uri}
position      {elapsed, duration}
volume        {value}
queue_changed
speaker       {name, uuid}
library_scan  {status: "scanning|done"}
error         {message}
```

### Data Models
```
StatusResponse  transport, track, volume, elapsed, duration, is_line_in, speaker, library_ready
Track           title, artist, album, art_url, duration, uri
QueueItem       position, title, artist, album, duration, uri, is_local
AlbumSummary    id, title, artist, year, track_count, art_hash, path
AlbumDetail     ...AlbumSummary + tracks: [LibraryEntry]
LibraryEntry    name, type(dir|file), path, title, artist, album, duration, art_hash
Speaker         name, uuid, ip
```

---

## Project Structure

```
SonoGUI/
├── App/
│   ├── SonoGUIApp.swift            @main, root Store init
│   └── AppReducer.swift            Root TCA reducer, SSE lifecycle, tab state
│
├── Features/
│   ├── Onboarding/
│   │   ├── OnboardingFeature.swift
│   │   └── OnboardingView.swift
│   │
│   ├── NowPlaying/
│   │   ├── NowPlayingFeature.swift
│   │   └── NowPlayingView.swift
│   │
│   ├── MiniPlayer/
│   │   ├── MiniPlayerFeature.swift
│   │   └── MiniPlayerView.swift
│   │
│   ├── Queue/
│   │   ├── QueueFeature.swift
│   │   └── QueueView.swift
│   │
│   ├── Library/
│   │   ├── LibraryFeature.swift
│   │   ├── LibraryView.swift         Albums grid
│   │   ├── AlbumDetailView.swift
│   │   └── LibrarySearchView.swift
│   │
│   ├── Speakers/
│   │   ├── SpeakersFeature.swift
│   │   └── SpeakersView.swift
│   │
│   └── Settings/
│       ├── SettingsFeature.swift
│       └── SettingsView.swift
│
├── Clients/                          TCA dependencies (injectable + mockable)
│   ├── DaemonClient.swift            All REST calls
│   ├── SSEClient.swift               AsyncThrowingStream SSE parser
│   └── BonjourClient.swift           NetServiceBrowser wrapper
│
├── Models/
│   ├── Track.swift
│   ├── QueueItem.swift
│   ├── Album.swift
│   ├── Speaker.swift
│   ├── LibraryEntry.swift
│   ├── StatusResponse.swift
│   └── SSEEvent.swift
│
└── UI/
    ├── Components/
    │   ├── ArtworkView.swift          Async image, art-hash caching
    │   ├── ProgressBar.swift          Seekable scrubber
    │   └── VolumeSlider.swift
    └── Theme/
        └── Typography.swift
```

---

## Architecture: TCA

Each feature is a standalone TCA module with its own `State`, `Action`, and `Reducer`.
The `AppReducer` composes them all and owns the SSE stream lifecycle.

### AppReducer
- Tracks which tab is selected
- Checks UserDefaults for saved server on launch → skips onboarding if found
- Owns `SSEClient` effect — starts on connection, restarts on reconnect
- Routes SSE events to `NowPlayingFeature` and `QueueFeature`

### OnboardingFeature
```
State:  discoveredServers: [DiscoveredServer], isScanning, manualHost, manualPort,
        connectionState: idle | connecting | failed(String)
Action: scanStarted, serverDiscovered(DiscoveredServer), serverExpired(String),
        connectTapped(DiscoveredServer), manualConnectTapped, manualHostChanged(String),
        manualPortChanged(String), connectionSucceeded, connectionFailed(String)
Effect: BonjourClient.scan() as AsyncStream → feeds serverDiscovered/serverExpired
        DaemonClient.getStatus() to validate before saving
```

### NowPlayingFeature
```
State:  track: Track?, transport: TransportState, elapsed: Double, duration: Double,
        volume: Int, speaker: Speaker?, isLineIn: Bool
Action: playPauseTapped, stopTapped, nextTapped, prevTapped, seeked(Double),
        volumeChanged(Int), sseEventReceived(SSEEvent)
Effect: POST commands to DaemonClient
        SSE events routed in from AppReducer
```

### QueueFeature
```
State:  items: [QueueItem], isLoading, currentPosition: Int?
Action: appeared, itemPlayTapped(Int), itemDeleteTapped(Int),
        itemMoved(IndexSet, Int), clearAllTapped, clearConfirmed, queueChanged
Effect: GET /queue on appear and on queueChanged SSE event
        POST /queue/{pos}/play, DELETE /queue/{pos}, POST /queue/reorder, DELETE /queue
```

### LibraryFeature
```
State:  albums: [AlbumSummary], isLoading, searchQuery: String,
        searchResults: [AlbumSummary], selectedAlbum: AlbumDetail?,
        scanState: idle | scanning | done
Action: appeared, searchQueryChanged(String), albumTapped(AlbumSummary),
        albumDetailLoaded(AlbumDetail), trackEnqueueTapped(LibraryEntry),
        albumEnqueueTapped, rescanTapped, sseScanEvent(ScanStatus)
Effect: GET /albums, GET /albums/{id}, GET /albums/search?q=
        POST /queue/batch, POST /library/rescan
```

### SpeakersFeature
```
State:  speakers: [Speaker], activeSpeakerUUID: String?
Action: appeared, speakerTapped(Speaker), reconnectTapped
Effect: GET /speakers, POST /speakers/active, POST /reconnect
```

---

## Networking

### DaemonClient (TCA Dependency)
Pure value type with async throwing function fields. Two implementations:
- `.live` — real URLSession calls
- `.mock` — static data for SwiftUI previews and unit tests

All requests include a 5-second timeout. Errors propagate as typed Swift errors.
Server base URL stored in a shared `ServerConfig` (saved to Keychain via `KeychainAccess`).

### SSEClient (TCA Dependency)
```swift
struct SSEClient {
    var events: (URL) -> AsyncThrowingStream<SSEEvent, Error>
}
```
Implemented using `URLSession.bytes(from:)` — no external dependency.
Parses `data: {...}\n\n` lines. Skips `: ping` keep-alive comments.
Reconnects automatically with 2s backoff on disconnect.

### BonjourClient (TCA Dependency)
```swift
struct BonjourClient {
    var discover: () -> AsyncStream<BonjourEvent>  // .found / .removed
}
```
`BonjourEvent.found` contains: name (String), host (String), port (Int).
Wraps `NetServiceBrowser` + `NetServiceDelegate` callbacks into an `AsyncStream`.
Looks for `_sonogui._tcp` service type.

### No auth — daemon is unauthenticated, LAN-only.

---

## Onboarding Flow

```
App Launch
│
├─ Saved server in Keychain? ──YES──► GET /status ──OK──► Main App
│                                                   └─FAIL─► Onboarding (with error)
│
└─ NO ──► Onboarding

Onboarding
│
├─ Welcome screen
│   "Control your music. No cloud required."
│   [Get Started]
│
├─ Discovery screen
│   Scanning for SonoGUI servers...  (pulsing Lottie animation)
│   ┌─────────────────────────────────┐
│   │ ● my-mac        192.168.1.50   │  ← tap to connect
│   │ ● studio-mini   192.168.1.82   │
│   └─────────────────────────────────┘
│   [+ Enter server manually]
│
└─ Manual entry screen
    Host: [ 192.168.1.50      ]
    Port: [ 8989              ]
    [Connect]

    → On connect: GET /status
    → Success: save to Keychain, dismiss onboarding
    → Failure: inline error message, stay on screen
```

**App Store framing:**
> SonoGUI is a controller for your self-hosted music server. Requires the free
> SonoGUI daemon running on your Mac.

Screenshots should show: onboarding discovery, Now Playing, Library, Queue.
Review notes must include a test server URL for Apple reviewers.

---

## UI Screens

### Now Playing
- Full-bleed album art fills top ~55% of screen
- Gradient overlay: art dominant color → `.black` (dynamic, extracted from art)
- Track title (large/bold), artist (medium), album (small/secondary)
- Seekable progress bar with elapsed / remaining labels
- Controls row: `⏮`  `⏪`  `⏯`  `⏩`  `⏹` — play/pause center, stop far right
- Volume slider
- Speaker pill (tap → speaker sheet)
- Swipe down → collapse to mini player
- Controls styled with `glassEffect(.clear)` over the album art

### Mini Player (`tabViewBottomAccessory`)
- Automatic Liquid Glass capsule from iOS 26 API
- 32pt circular album art thumbnail (left)
- Track title + artist truncated (center)
- Play/pause + skip-next buttons (right)
- Tap anywhere → expand to Now Playing (`matchedGeometryEffect` on art)

### Library — Albums Tab
- 2-column `LazyVGrid` of album art cards
- Album title + artist name below each card
- Search bar at top (filters via GET /albums/search)
- Pull-to-refresh → reload GET /albums
- Long-press → context menu: "Play Now" / "Add to Queue"
- Rescan button in nav toolbar → scan progress banner (SSE-driven)
- Tap → AlbumDetailView with `zoom` transition

### AlbumDetailView
- Large art header (matched geometry from grid cell)
- Album title, artist, year, track count
- "Play All" and "Add All to Queue" (Liquid Glass buttons, prominent)
- Track list: track number, title, duration
- Swipe track row: "Add to Queue" / "Play Next"

### Queue
- Reorderable `List` with drag handles
- Swipe left → delete
- Currently playing track highlighted (accent color)
- "Clear All" button + confirmation alert
- Tap track → POST /queue/{pos}/play

### Settings
- Connected server: host, port, green/red status indicator
- Speakers section: list with active checkmark (tap to switch)
- Reconnect button
- Rescan Library button
- Change Server → returns to onboarding

---

## Animations & Polish

| Moment | Technique |
|---|---|
| Mini player → Now Playing expand | `matchedGeometryEffect` on album art |
| Album grid cell → AlbumDetailView | SwiftUI `zoom` transition |
| Now Playing controls | `glassEffect(.regular.interactive())` |
| Mini player capsule | `tabViewBottomAccessory` (auto Liquid Glass) |
| Art overlay controls | `glassEffect(.clear)` |
| Onboarding scan | Lottie pulsing animation |
| Button micro-interactions | Pow (`EmergeTools/Pow`) — shine, bounce |
| Library scan banner | `ProgressView` + slide-in banner |
| Speaker switch | Cross-fade |
| Background gradient | Dominant color extracted from art via `UIImage` pixel sampling |

---

## Dependencies (Swift Package Manager)

| Package | Use |
|---|---|
| `pointfreeco/swift-composable-architecture` | Architecture |
| `airbnb/lottie-ios` | Onboarding scan animation |
| `EmergeTools/Pow` | Micro-interaction delight |
| `kishikawakatsumi/KeychainAccess` | Store server URL securely |

**Not needed:**
- Alamofire — `URLSession` async/await is sufficient
- Nuke / Kingfisher — `URLCache` keyed on art hash is sufficient
- Any WebSocket library — SSE via `URLSession.bytes(from:)` is sufficient

---

## Build Order (Session Sequence)

### Day 1 — Foundation
1. New Xcode project, iOS 26 target, add SPM packages
2. All `Models/` — `Codable` structs matching daemon JSON
3. `DaemonClient` — live implementation + mock
4. `SSEClient` — `AsyncThrowingStream` SSE parser
5. `BonjourClient` — `NetServiceBrowser` wrapper

### Day 2 — Core Features
6. `AppReducer` + tab structure
7. `OnboardingFeature` + `OnboardingView` — connect to real daemon
8. `NowPlayingFeature` + `NowPlayingView` — full player, wired to SSE
9. `MiniPlayerView` — `tabViewBottomAccessory`, matched geometry

### Day 3 — Library & Queue
10. `QueueFeature` + `QueueView` — reorder, delete, play
11. `LibraryFeature` + `LibraryView` — albums grid + search
12. `AlbumDetailView` — zoom transition, enqueue

### Day 4 — Settings & Polish
13. `SpeakersFeature` + `SettingsView`
14. Dynamic art color extraction → gradient background
15. Liquid Glass pass — glassEffect on controls
16. Pow animations — button delight
17. Onboarding Lottie animation

### Day 5 — App Store Prep
18. App icon + launch screen
19. Screenshots (all required sizes)
20. App Store description + review notes with test server

---

## Verification Checklist

- [ ] Fresh install → Bonjour scan → discover daemon → connect → Now Playing populated
- [ ] SSE: pause on TUI → app updates within ~200ms
- [ ] SSE: track changes → mini player updates across all tabs
- [ ] Queue: add album, reorder, delete, clear
- [ ] Library: search albums, drill into detail, enqueue single track + whole album
- [ ] Speaker: switch to second Sonos speaker, verify playback moves
- [ ] Reconnect: kill daemon, restart, tap reconnect → recovers
- [ ] Rescan: trigger from settings, see progress banner in library tab
- [ ] Mini player persists across all tab switches
- [ ] Swipe down on Now Playing → collapses to mini player smoothly
- [ ] Album art taps on matched geometry transition — no jank
- [ ] Volume slider → daemon volume updates → SSE confirms back
- [ ] Line-in not available (iOS 26 only) — no crash
