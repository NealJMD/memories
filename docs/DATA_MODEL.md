# Photo Memories Widget - Data Model

## Overview

The shared data store between preprocessing and the Android widget is a single SQLite database (`memories.db`). It contains all photo metadata, classification results, and stacking information needed by the widget to sample and display photos.

## Schema

### `photos` - All indexed photos from Google Photos

Every photo fetched from the Google Photos API gets a row here, regardless of whether it passes filters.

```sql
CREATE TABLE photos (
    id                TEXT PRIMARY KEY,    -- Google Photos media item ID
    product_url       TEXT NOT NULL,       -- Deep link URL to open in Google Photos
    filename          TEXT NOT NULL,       -- Original filename
    mime_type         TEXT NOT NULL,       -- e.g., "image/jpeg"
    created_at        INTEGER NOT NULL,    -- Unix timestamp (seconds) of photo creation
    width             INTEGER,            -- Photo width in pixels
    height            INTEGER,            -- Photo height in pixels
    camera_make       TEXT,               -- Camera manufacturer (e.g., "Google")
    camera_model      TEXT,               -- Camera model (e.g., "Pixel 7 Pro")
    has_thumbnail     INTEGER NOT NULL DEFAULT 0,  -- 1 if thumbnail cached locally
    indexed_at        INTEGER NOT NULL     -- Unix timestamp when this row was created
);

CREATE INDEX idx_photos_created_at ON photos(created_at);
CREATE INDEX idx_photos_camera ON photos(camera_make, camera_model);
```

### `classifications` - ML classification results

One row per classified photo. Only photos that pass source filtering get classified.

```sql
CREATE TABLE classifications (
    photo_id          TEXT PRIMARY KEY REFERENCES photos(id),
    has_face          INTEGER NOT NULL DEFAULT 0,  -- 1 if face detected
    face_count        INTEGER NOT NULL DEFAULT 0,  -- Number of faces detected
    scene_category    TEXT,               -- Best-matching CLIP category label
    scene_score       REAL,               -- CLIP confidence score (0.0 - 1.0)
    is_included       INTEGER NOT NULL,   -- 1 if photo passes subject matter filter
    exclude_reason    TEXT,               -- NULL if included, otherwise reason for exclusion
    classified_at     INTEGER NOT NULL    -- Unix timestamp when classification ran
);
```

### `stacks` - Groups of similar photos

Each stack represents a burst or series of near-duplicate photos. A single standalone photo is a stack of size 1.

```sql
CREATE TABLE stacks (
    id                INTEGER PRIMARY KEY AUTOINCREMENT,
    best_photo_id     TEXT NOT NULL REFERENCES photos(id),  -- Representative photo
    photo_count       INTEGER NOT NULL DEFAULT 1,           -- Number of photos in stack
    time_start        INTEGER NOT NULL,   -- Earliest photo timestamp in stack
    time_end          INTEGER NOT NULL,   -- Latest photo timestamp in stack
    quality_score     REAL                -- Quality score of best photo (sharpness, etc.)
);

CREATE INDEX idx_stacks_time ON stacks(time_start);
```

### `stack_members` - Photos belonging to each stack

```sql
CREATE TABLE stack_members (
    stack_id          INTEGER NOT NULL REFERENCES stacks(id),
    photo_id          TEXT NOT NULL REFERENCES photos(id),
    phash             TEXT,               -- Perceptual hash (hex string)
    sharpness_score   REAL,               -- Laplacian variance (higher = sharper)
    is_best           INTEGER NOT NULL DEFAULT 0,  -- 1 if this is the stack's best photo
    PRIMARY KEY (stack_id, photo_id)
);

CREATE INDEX idx_stack_members_photo ON stack_members(photo_id);
```

### `eligible_photos` - View of photos eligible for widget display

This is a view (not a table) that joins the above tables to produce the final set of photos the widget can sample from.

```sql
CREATE VIEW eligible_photos AS
SELECT
    p.id AS photo_id,
    p.product_url,
    p.created_at,
    p.filename,
    c.scene_category,
    c.has_face,
    s.id AS stack_id,
    s.quality_score
FROM photos p
JOIN classifications c ON c.photo_id = p.id
JOIN stack_members sm ON sm.photo_id = p.id
JOIN stacks s ON s.id = sm.stack_id
WHERE c.is_included = 1
  AND sm.is_best = 1;
```

### `widget_history` - Recently displayed photos (prevents repeats)

```sql
CREATE TABLE widget_history (
    photo_id          TEXT NOT NULL REFERENCES photos(id),
    displayed_at      INTEGER NOT NULL,   -- Unix timestamp when shown on widget
    PRIMARY KEY (photo_id, displayed_at)
);

CREATE INDEX idx_widget_history_time ON widget_history(displayed_at);
```

### `sync_metadata` - Tracks preprocessing state

```sql
CREATE TABLE sync_metadata (
    key               TEXT PRIMARY KEY,
    value             TEXT NOT NULL
);

-- Expected keys:
-- 'last_full_sync'        - Unix timestamp of last full library scan
-- 'last_incremental_sync' - Unix timestamp of last incremental scan
-- 'total_photos_indexed'  - Count of all photos fetched from API
-- 'total_eligible'        - Count of photos eligible for display
-- 'library_start_date'    - Earliest photo timestamp
-- 'library_end_date'      - Latest photo timestamp
```

## Data Flow

```
Google Photos API
       │
       ▼
    photos          ← All photos with metadata
       │
       ├──► source_filter (in Python, not stored—filtered photos simply don't get classified)
       │
       ▼
  classifications   ← ML results for source-filtered photos
       │
       ▼
  stacks + stack_members  ← Grouping + best photo selection
       │
       ▼
  eligible_photos   ← Final view: included, best-in-stack photos
       │
       ▼
  widget_history    ← Written by Android app when displaying
```

## Temporal Sampling Algorithm

The widget uses the `eligible_photos` view and `widget_history` table to select photos. The algorithm is designed to sample evenly across the full time range, not biased by photo density.

### Algorithm

```
function selectNextPhoto():
    1. Query eligible_photos to find time range:
       min_time = MIN(created_at)
       max_time = MAX(created_at)
       total_span = max_time - min_time

    2. Divide into N equal-duration buckets:
       N = max(52, total_span / (7 * 86400))  // At least 52 buckets, ~1 week each
       bucket_size = total_span / N

    3. Select a random bucket index (uniform random 0..N-1)

    4. Query eligible photos within that bucket's time range:
       bucket_start = min_time + (bucket_index * bucket_size)
       bucket_end = bucket_start + bucket_size

    5. Exclude photos shown in the last 30 days (from widget_history)

    6. If bucket is empty (no eligible photos, or all recently shown):
       Try adjacent buckets, expanding outward

    7. From remaining candidates, select one:
       Weighted random by quality_score

    8. Record selection in widget_history

    return selected photo
```

### Properties

- **Time-uniform**: Each week of your photo history has equal probability, whether it contains 2 photos or 200.
- **No repeats**: 30-day cooldown prevents the same photo from appearing twice in a month.
- **Quality-biased within bucket**: When multiple photos exist in a time bucket, higher-quality photos are slightly preferred.
- **Graceful degradation**: If a bucket is exhausted, adjacent buckets are tried rather than failing.

## Thumbnail Storage

Thumbnails are stored as JPEG files in a flat directory alongside the database:

```
memories.db
thumbnails/
  {photo_id_1}.jpg    (256px on longest edge)
  {photo_id_2}.jpg
  ...
```

The `photos.has_thumbnail` flag indicates whether a thumbnail exists for a given photo. The widget reads thumbnails directly from this directory.

## Size Estimates

For a library of ~50,000 photos:
- Database: ~15-25 MB
- Thumbnails (eligible only, ~10,000): ~200-400 MB at 256px JPEG
- Total on-device storage: ~250-425 MB

To reduce storage, thumbnails can be resized to 128px (~60-100 MB total) at the cost of lower widget image quality.
