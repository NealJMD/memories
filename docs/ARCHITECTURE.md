# Photo Memories Widget - System Architecture

## Overview

A personal Android widget that surfaces memorable photos from your Google Photos library, sampling evenly across time and filtering for meaningful subject matter. Consists of two components: a **preprocessing pipeline** (Python, runs on desktop) and an **Android widget app** (Kotlin).

## Design Principles

- **Personal use only** - Single user, single device. No multi-tenancy, no auth flows beyond the owner's Google account.
- **Offline-first widget** - The widget displays photos from a local cache. Network access is only needed during preprocessing.
- **Preprocessing is separate from display** - Heavy ML classification and API calls happen on a desktop machine. The phone just samples and displays.

## System Diagram

```
┌─────────────────────────────────────────────────────┐
│                  Desktop (Python)                     │
│                                                       │
│  Google Photos ──► Indexer ──► Source ──► Classifier  │
│  Library API v1      │       Filter        (CLIP)    │
│                      │                       │        │
│                      ▼                       ▼        │
│               Photo Metadata          Scene Labels    │
│                      │                       │        │
│                      └───────┬───────────────┘        │
│                              ▼                        │
│                     Stacker / Deduper                  │
│                     (pHash + temporal)                 │
│                              │                        │
│                              ▼                        │
│                     SQLite Database                    │
│                     + Thumbnail Cache                  │
└──────────────────────┬──────────────────────────────┘
                       │  Transfer (ADB / cloud sync)
                       ▼
┌─────────────────────────────────────────────────────┐
│                  Android Phone                        │
│                                                       │
│  SQLite DB ──► Temporal ──► Widget ──► Google Photos  │
│  + Thumbs      Sampler     Display     (deep link)    │
│                              │                        │
│                   WorkManager (refresh every ~4 hrs)  │
└─────────────────────────────────────────────────────┘
```

## Component 1: Preprocessing Pipeline (Python)

Runs on a desktop/laptop. Processes the full Google Photos library and produces a SQLite database + thumbnail cache that gets transferred to the phone.

### Sub-components

1. **Google Photos API Client** (`preprocessing/api_client.py`)
   - Authenticates via OAuth 2.0 (Desktop app flow)
   - Enumerates all media items via `mediaItems.list` (paginated)
   - Fetches metadata: `id`, `productUrl`, `filename`, `mediaMetadata` (creation time, camera info), `mimeType`
   - Downloads thumbnails (small resolution, ~256px) via `baseUrl` parameter

2. **Source Filter** (`preprocessing/source_filter.py`)
   - Filters OUT photos not taken by the user's camera:
     - WhatsApp images (filename pattern: `IMG-*-WA*.jpg`)
     - Screenshots (filename pattern + missing camera metadata)
     - Received/shared images (no camera make/model, or known messaging app patterns)
   - Filters OUT non-photo media (videos, GIFs)
   - Configurable allowlist of camera make/model values

3. **Image Classifier** (`preprocessing/classifier.py`)
   - Uses CLIP (via `openai/clip-vit-base-patch32` or similar) for zero-shot classification
   - Classifies each thumbnail against candidate labels:
     - **Include**: "a photo of a person", "landscape", "nature", "sunset", "beach", "city skyline", "architecture", "art", "food", "celebration", "group of people"
     - **Exclude**: "industrial facility", "factory", "warehouse", "construction site", "office building", "document", "screenshot", "whiteboard", "parking lot"
   - Outputs a score and category for each photo
   - Configurable thresholds for include/exclude decisions

4. **Face Detector** (`preprocessing/face_detector.py`)
   - Runs face detection (not recognition) on thumbnails
   - Any photo with a detected face is automatically a candidate for inclusion
   - Uses a lightweight model (e.g., `retinaface` or `mediapipe`)

5. **Photo Stacker** (`preprocessing/stacker.py`)
   - Groups photos that are both temporally close AND visually similar
   - Temporal proximity: photos taken within 10 seconds of each other
   - Visual similarity: perceptual hash (pHash) with hamming distance < 10
   - For each stack, selects the "best" photo based on:
     - Sharpness (Laplacian variance)
     - Exposure (histogram spread)
     - Face presence (prefer photos with faces)
   - Single photos (no stack) are treated as stacks of size 1

6. **Database Builder** (`preprocessing/db_builder.py`)
   - Writes results to a SQLite database (see DATA_MODEL.md)
   - Saves thumbnails to a flat directory, named by photo ID

### Running Preprocessing

```bash
# First run: process entire library
python -m preprocessing.main --full

# Subsequent runs: only process new photos since last run
python -m preprocessing.main --incremental

# Output: memories.db + thumbnails/ directory
```

### Transfer to Phone

The database and thumbnails are transferred to the phone's app-private storage:
```bash
adb push memories.db /sdcard/Android/data/com.memories.widget/files/
adb push thumbnails/ /sdcard/Android/data/com.memories.widget/files/thumbnails/
```

Alternatively, the app could sync via a shared cloud folder (Google Drive, Syncthing, etc.).

## Component 2: Android Widget App (Kotlin)

A minimal Android app whose primary purpose is providing a home screen widget.

### Sub-components

1. **Temporal Sampler** (`app/.../TemporalSampler.kt`)
   - Divides the full photo timeline into equal-duration buckets
   - Ensures each time period has equal probability of being selected
   - Algorithm:
     1. Find the date range (earliest photo to most recent)
     2. Divide into N buckets of equal duration (e.g., 52 buckets = ~1 week per year of photos)
     3. Select a random bucket (uniform distribution)
     4. Within that bucket, select a random eligible photo (best-in-stack only)
   - Prevents recently-shown photos from being re-shown (cooldown period stored in SharedPreferences)

2. **Widget Provider** (`app/.../MemoriesWidgetProvider.kt`)
   - `AppWidgetProvider` subclass
   - Displays a single photo with date overlay (e.g., "February 2019")
   - Click handler opens Google Photos via `productUrl` intent
   - Supports standard Android widget sizes (4x2, 4x3, etc.)
   - Uses `RemoteViews` for the widget layout

3. **Widget Refresh Worker** (`app/.../WidgetRefreshWorker.kt`)
   - `WorkManager` periodic worker
   - Runs every ~4 hours
   - Calls `TemporalSampler` to select a new photo
   - Updates the widget via `AppWidgetManager`

4. **Settings Activity** (`app/.../SettingsActivity.kt`)
   - Minimal settings screen:
     - Refresh interval (2h / 4h / 8h / 12h)
     - Date display format
     - Button to trigger manual refresh
     - Status of database (last sync date, photo count)

### Deep Linking to Google Photos

When the user taps the widget photo:
1. The app constructs an intent from the photo's `productUrl` (format: `https://photos.google.com/lr/photo/{photoId}`)
2. This URL opens directly in the Google Photos app (which handles this URL scheme)
3. The user can then swipe to see adjacent photos from the same time period

## Technology Choices

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Preprocessing language | Python 3.11+ | Rich ML ecosystem, easy scripting |
| Photo API | Google Photos Library API v1 | Only API allowing full library enumeration |
| Image classification | CLIP (ViT-B/32) | Zero-shot classification, no training needed, customizable categories |
| Face detection | MediaPipe or RetinaFace | Lightweight, accurate, runs on CPU |
| Image similarity | pHash (imagehash lib) | Fast perceptual hashing for near-duplicate detection |
| Image quality | OpenCV Laplacian | Simple sharpness metric |
| Database | SQLite | Portable, single-file, works on both desktop and Android |
| Android language | Kotlin | Modern Android standard |
| Android DB access | Room | Type-safe SQLite wrapper for Android |
| Background work | WorkManager | Reliable periodic scheduling on Android |
| Widget framework | AppWidgetProvider + RemoteViews | Standard Android widget API |

## Security Considerations

- OAuth tokens for Google Photos API are stored only on the preprocessing machine (desktop), never on the phone
- The phone only receives the processed database and thumbnails - no API credentials
- The SQLite database is stored in app-private storage
- No network access is required by the Android app after database sync

## Future Enhancements (Out of Scope for v1)

- On-device incremental preprocessing for new photos
- Multiple widget instances with different sampling preferences
- "Block this photo" gesture to permanently exclude a photo
- Seasonal awareness (show beach photos in summer, snow in winter)
- Widget animations / transitions between photos
