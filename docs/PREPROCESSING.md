# Photo Memories Widget - Preprocessing Pipeline

## Overview

The preprocessing pipeline is a Python application that runs on a desktop/laptop computer. It connects to the Google Photos Library API, downloads photo metadata and thumbnails, runs ML classification, groups similar photos into stacks, and outputs a SQLite database ready for the Android widget.

## Prerequisites

- Python 3.11+
- Google Cloud project with Photos Library API enabled
- OAuth 2.0 Desktop App credentials (`credentials.json`)
- ~1 GB free disk space per 50,000 library photos

## Google Photos API Setup

### 1. Create Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project (e.g., "Photo Memories")
3. Enable the **Photos Library API**
4. Configure the OAuth consent screen (Internal or External with test user = your account)
5. Create OAuth 2.0 Client ID credentials (Desktop App type)
6. Download `credentials.json` to the `preprocessing/` directory

### 2. API Limitations

- **Rate limits**: 10,000 requests/day by default. Listing 50,000 photos requires ~500 list requests (100 items per page). Thumbnail downloads are separate requests.
- **baseUrl expiration**: Photo download URLs expire after ~60 minutes. The pipeline fetches URLs in batches and downloads immediately.
- **Quota**: If you hit rate limits, the pipeline implements exponential backoff and can resume from where it stopped.

## Pipeline Stages

### Stage 1: Photo Indexing

```
Input:  Google Photos API credentials
Output: photos table populated in memories.db
```

- Calls `mediaItems.list` with pagination (100 items per page)
- Extracts and stores: id, productUrl, filename, mimeType, creationTime, dimensions, camera info
- For incremental runs, uses `mediaItems.search` with date filter to find photos newer than last sync
- Skips videos and non-image media types

**Estimated time**: ~5 minutes for 50,000 photos (API calls only, no downloads)

### Stage 2: Source Filtering

```
Input:  photos table
Output: Set of photo IDs that pass source filtering
```

Filters are applied in sequence. A photo must pass ALL filters to proceed:

1. **Media type filter**: Must be `image/jpeg` or `image/png` (excludes videos, GIFs, etc.)
2. **Camera filter**: Must have `camera_make` and `camera_model` populated (excludes screenshots, downloads, received images)
3. **Filename pattern filter**: Excludes known non-camera patterns:
   - `IMG-*-WA*` — WhatsApp
   - `Screenshot_*` — Screenshots
   - `received_*` — Messaging apps
   - `signal-*` — Signal
   - `telegram-*` — Telegram
4. **Camera allowlist** (optional): If configured, only photos from specific camera models are included

The filter is configurable via `preprocessing/config.yaml`:

```yaml
source_filter:
  require_camera_metadata: true
  filename_exclude_patterns:
    - "IMG-*-WA*"
    - "Screenshot_*"
    - "received_*"
    - "signal-*"
    - "telegram-*"
  camera_allowlist: []  # Empty = allow all cameras. Example: ["Pixel 7 Pro", "Pixel 4a"]
```

**Estimated time**: < 1 second (metadata-only filtering)

### Stage 3: Thumbnail Download

```
Input:  Set of source-filtered photo IDs
Output: Thumbnail JPEG files in thumbnails/ directory
```

- Fetches `baseUrl` for each photo (requires re-fetching as URLs expire)
- Downloads at `=w256-h256` resolution (256px on longest edge)
- Saves as `thumbnails/{photo_id}.jpg`
- Batches requests to respect rate limits (50 concurrent downloads)
- Skips photos that already have cached thumbnails (for incremental runs)

**Estimated time**: ~30-60 minutes for 30,000 photos (network-bound)

### Stage 4: Face Detection

```
Input:  Thumbnail images
Output: classifications.has_face and classifications.face_count
```

- Runs MediaPipe Face Detection on each thumbnail
- Records whether faces are present and how many
- Photos with faces automatically qualify for inclusion (regardless of scene classification)

**Estimated time**: ~10-20 minutes for 30,000 thumbnails (CPU-bound)

### Stage 5: Scene Classification

```
Input:  Thumbnail images
Output: classifications.scene_category and classifications.scene_score
```

- Uses CLIP (ViT-B/32) for zero-shot image classification
- Each image is scored against two sets of text prompts:

**Include prompts** (photo is a candidate if best match is from this set):
```
"a portrait photo of a person"
"a group photo of people"
"a scenic landscape"
"a nature photograph"
"a sunset or sunrise"
"a beach scene"
"mountains or hills"
"a city skyline at night"
"a beautiful building or architecture"
"a piece of art or painting"
"a meal or food"
"a celebration or party"
"pets or animals"
"flowers or garden"
"a travel photograph"
```

**Exclude prompts** (photo is excluded if best match is from this set):
```
"an industrial facility or factory"
"a warehouse or storage facility"
"a construction site"
"a bland office or commercial building"
"a document or receipt"
"a whiteboard or presentation slide"
"a parking lot"
"a blurry or out of focus photograph"
"a dark or underexposed photograph"
```

**Decision logic**:
1. If `has_face = 1` → **include** (face overrides scene classification)
2. Compute CLIP similarity for all include and exclude prompts
3. If best exclude score > best include score AND best exclude score > 0.25 → **exclude**
4. If best include score > 0.20 → **include**
5. Otherwise → **exclude** (ambiguous photos are excluded)

The thresholds (0.25, 0.20) are configurable and should be tuned on a sample of your photos.

**Estimated time**: ~20-40 minutes for 30,000 thumbnails (GPU: ~5 min; CPU: ~40 min)

### Stage 6: Photo Stacking

```
Input:  Source-filtered photos with thumbnails
Output: stacks and stack_members tables populated
```

**Algorithm**:

1. Sort all source-filtered photos by `created_at` timestamp
2. Slide a window through the sorted list:
   - If consecutive photos are within **10 seconds** of each other, they are *candidates* for the same stack
3. For temporal candidates, compute perceptual hash (pHash):
   - If hamming distance between pHashes is **< 10** → same stack
   - If hamming distance is **>= 10** → different stacks (same time, different subjects)
4. For each stack, select the best photo:
   - Compute sharpness score (Laplacian variance of grayscale thumbnail)
   - Prefer photos with faces over photos without
   - Among equal candidates, prefer the sharpest photo
5. Write stack records and member records to the database

**Estimated time**: ~5-10 minutes for 30,000 photos

### Stage 7: Finalize Database

```
Input:  All tables populated
Output: Final memories.db with indexes and metadata
```

- Updates `sync_metadata` with sync timestamps and counts
- Runs `ANALYZE` for query optimizer statistics
- Runs `VACUUM` to compact the database file
- Prints summary statistics:
  - Total photos indexed
  - Photos passing source filter
  - Photos passing classification
  - Number of stacks
  - Eligible photos for widget display
  - Date range coverage

## Project Structure

```
preprocessing/
├── __init__.py
├── main.py              # CLI entry point
├── config.yaml          # Configuration file
├── credentials.json     # Google OAuth credentials (gitignored)
├── token.json           # Cached OAuth token (gitignored)
├── api_client.py        # Google Photos API client
├── source_filter.py     # Source/filename filtering
├── thumbnail_downloader.py  # Batch thumbnail downloader
├── face_detector.py     # MediaPipe face detection
├── classifier.py        # CLIP scene classification
├── stacker.py           # Photo stacking and best-photo selection
├── db_builder.py        # SQLite database management
├── models.py            # Data classes for photo metadata
└── requirements.txt     # Python dependencies
```

## Dependencies

```
google-api-python-client>=2.0
google-auth-oauthlib>=1.0
Pillow>=10.0
torch>=2.0
clip-by-openai>=1.0      # Or: pip install git+https://github.com/openai/CLIP.git
mediapipe>=0.10
imagehash>=4.3
opencv-python-headless>=4.8
numpy>=1.24
tqdm>=4.65
pyyaml>=6.0
```

## Configuration Reference

Full `config.yaml`:

```yaml
# Google Photos API
api:
  credentials_file: "credentials.json"
  token_file: "token.json"
  scopes:
    - "https://www.googleapis.com/auth/photoslibrary.readonly"

# Output paths
output:
  database: "memories.db"
  thumbnails_dir: "thumbnails"

# Source filtering
source_filter:
  require_camera_metadata: true
  allowed_mime_types:
    - "image/jpeg"
    - "image/png"
    - "image/heic"
    - "image/webp"
  filename_exclude_patterns:
    - "IMG-*-WA*"
    - "Screenshot_*"
    - "received_*"
    - "signal-*"
    - "telegram-*"
  camera_allowlist: []  # Empty = all cameras allowed

# Scene classification
classifier:
  model: "ViT-B/32"
  include_threshold: 0.20
  exclude_threshold: 0.25
  batch_size: 32
  device: "auto"  # "auto", "cuda", "cpu"

# Face detection
face_detector:
  min_detection_confidence: 0.5

# Photo stacking
stacker:
  temporal_window_seconds: 10
  phash_max_distance: 10

# Thumbnail download
thumbnails:
  size: 256
  concurrent_downloads: 50
  jpeg_quality: 85

# Processing
processing:
  resume_on_error: true
  checkpoint_interval: 1000  # Save progress every N photos
```

## Incremental Processing

After the initial full sync, subsequent runs only need to process new photos:

1. **Index new photos**: `mediaItems.search` with `filters.dateFilter.ranges` for dates after `last_incremental_sync`
2. **Download new thumbnails**: Only for newly indexed, source-filtered photos
3. **Classify new photos**: Run face detection and CLIP on new thumbnails only
4. **Re-stack affected time ranges**: Re-run stacking for time windows containing new photos
5. **Update metadata**: Update sync timestamps and counts

This reduces a 1-2 hour full run to a few minutes for daily updates.

## Error Handling and Resumability

- Each stage saves progress to the database as it runs
- If the pipeline crashes, re-running resumes from the last checkpoint
- API rate limit errors trigger exponential backoff (1s, 2s, 4s, 8s, max 60s)
- Failed thumbnail downloads are retried 3 times, then skipped and logged
- A `preprocessing.log` file records all warnings and errors
