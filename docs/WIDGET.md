# Photo Memories Widget - Android Widget App

## Overview

A lightweight Android app that provides a home screen widget displaying memory photos. It reads from a pre-built SQLite database, samples photos with temporal uniformity, and deep-links into Google Photos on tap.

## Target Platform

- **Minimum SDK**: API 35 (Android 15)
- **Target SDK**: API 36 (Android 16)
- **Language**: Kotlin
- **Build system**: Gradle with Kotlin DSL

## App Architecture

The app follows a simple architecture with minimal components since it's a personal-use widget, not a full application.

```
com.memories.widget/
├── data/
│   ├── PhotoDatabase.kt          # Room database definition
│   ├── PhotoDao.kt               # Data access object (queries)
│   ├── entities/                  # Room entity classes
│   │   ├── Photo.kt
│   │   ├── Classification.kt
│   │   ├── Stack.kt
│   │   ├── StackMember.kt
│   │   └── WidgetHistory.kt
│   └── views/
│       └── EligiblePhoto.kt      # Maps to eligible_photos view
├── sampling/
│   └── TemporalSampler.kt        # Photo selection algorithm
├── widget/
│   ├── MemoriesWidgetProvider.kt  # AppWidgetProvider implementation
│   ├── WidgetRefreshWorker.kt     # WorkManager periodic worker
│   └── WidgetLayoutHelper.kt      # RemoteViews construction
├── ui/
│   └── SettingsActivity.kt        # Minimal settings screen
└── MemoriesApplication.kt         # Application class (DB init)
```

## Widget Specification

### Layout

```
┌──────────────────────────────┐
│                              │
│                              │
│         [Photo]              │
│                              │
│                              │
│  ┌────────────────────────┐  │
│  │  📅 February 2019      │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

- **Photo**: Fills the entire widget area, center-cropped to fit
- **Date overlay**: Semi-transparent bar at the bottom with the photo's date in "MMMM yyyy" format (e.g., "February 2019"). For photos < 1 year old, shows "MMMM d, yyyy" (e.g., "February 14, 2025").
- **Widget sizes**: Supports 4x2 (default) and 4x3 (large) configurations
- **Corner radius**: 16dp rounded corners matching Material 3 widget guidelines

### XML Layout (`widget_layout.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:clipToOutline="true"
    android:background="@drawable/widget_background">

    <ImageView
        android:id="@+id/photo_image"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="centerCrop"
        android:contentDescription="Memory photo" />

    <LinearLayout
        android:id="@+id/date_overlay"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:background="#80000000"
        android:padding="8dp"
        android:gravity="start|center_vertical">

        <TextView
            android:id="@+id/date_text"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textColor="#FFFFFF"
            android:textSize="14sp"
            android:fontFamily="sans-serif-medium" />
    </LinearLayout>
</RelativeLayout>
```

### Widget Metadata (`widget_info.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<appwidget-provider
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:minWidth="250dp"
    android:minHeight="110dp"
    android:targetCellWidth="4"
    android:targetCellHeight="2"
    android:maxResizeWidth="530dp"
    android:maxResizeHeight="400dp"
    android:resizeMode="horizontal|vertical"
    android:updatePeriodMillis="0"
    android:initialLayout="@layout/widget_layout"
    android:previewLayout="@layout/widget_layout"
    android:widgetCategory="home_screen" />
```

Note: `updatePeriodMillis` is 0 because we use WorkManager for more reliable updates (AlarmManager-based updates are unreliable and have a minimum of 30 minutes).

## Database Access

### Room Configuration

The app opens the pre-built SQLite database as a Room database. Since the database is created externally (by the Python preprocessing pipeline), Room is configured to use it as a pre-packaged database:

```kotlin
@Database(
    entities = [Photo::class, Classification::class, Stack::class,
                StackMember::class, WidgetHistory::class, SyncMetadata::class],
    views = [EligiblePhoto::class],
    version = 1,
    exportSchema = false
)
abstract class PhotoDatabase : RoomDatabase() {
    abstract fun photoDao(): PhotoDao

    companion object {
        fun build(context: Context): PhotoDatabase {
            val dbFile = File(context.getExternalFilesDir(null), "memories.db")
            return Room.databaseBuilder(context, PhotoDatabase::class.java, "memories")
                .createFromFile(dbFile)
                .fallbackToDestructiveMigration()
                .build()
        }
    }
}
```

### Key Queries

```kotlin
@Dao
interface PhotoDao {
    // Get time range of eligible photos
    @Query("SELECT MIN(created_at) FROM eligible_photos")
    suspend fun getEarliestTimestamp(): Long?

    @Query("SELECT MAX(created_at) FROM eligible_photos")
    suspend fun getLatestTimestamp(): Long?

    // Get eligible photos in a time bucket
    @Query("""
        SELECT * FROM eligible_photos
        WHERE created_at >= :startTime AND created_at < :endTime
        AND photo_id NOT IN (
            SELECT photo_id FROM widget_history
            WHERE displayed_at > :cooldownAfter
        )
        ORDER BY quality_score DESC
    """)
    suspend fun getEligibleInRange(
        startTime: Long,
        endTime: Long,
        cooldownAfter: Long
    ): List<EligiblePhoto>

    // Record that a photo was shown
    @Insert
    suspend fun recordDisplay(history: WidgetHistory)

    // Get total eligible count (for settings display)
    @Query("SELECT COUNT(*) FROM eligible_photos")
    suspend fun getEligibleCount(): Int

    // Get sync metadata
    @Query("SELECT value FROM sync_metadata WHERE key = :key")
    suspend fun getSyncMetadata(key: String): String?
}
```

## Temporal Sampling Implementation

```kotlin
class TemporalSampler(private val dao: PhotoDao) {

    companion object {
        const val MIN_BUCKETS = 52
        const val SECONDS_PER_WEEK = 7 * 24 * 60 * 60L
        const val COOLDOWN_DAYS = 30L
    }

    suspend fun selectPhoto(): EligiblePhoto? {
        val minTime = dao.getEarliestTimestamp() ?: return null
        val maxTime = dao.getLatestTimestamp() ?: return null
        val totalSpan = maxTime - minTime

        if (totalSpan <= 0) return null

        val numBuckets = maxOf(MIN_BUCKETS, (totalSpan / SECONDS_PER_WEEK).toInt())
        val bucketSize = totalSpan / numBuckets

        val cooldownAfter = System.currentTimeMillis() / 1000 - (COOLDOWN_DAYS * 86400)

        // Try random buckets, expanding search if empty
        val startBucket = Random.nextInt(numBuckets)
        for (offset in 0 until numBuckets) {
            val bucketIndex = (startBucket + offset) % numBuckets
            val bucketStart = minTime + (bucketIndex * bucketSize)
            val bucketEnd = bucketStart + bucketSize

            val candidates = dao.getEligibleInRange(bucketStart, bucketEnd, cooldownAfter)
            if (candidates.isNotEmpty()) {
                // Weighted random selection by quality score
                return weightedRandomSelect(candidates)
            }
        }

        return null // All photos exhausted (unlikely with 30-day cooldown)
    }

    private fun weightedRandomSelect(photos: List<EligiblePhoto>): EligiblePhoto {
        if (photos.size == 1) return photos.first()

        val totalWeight = photos.sumOf { (it.qualityScore ?: 1.0) }
        var random = Random.nextDouble() * totalWeight
        for (photo in photos) {
            random -= (photo.qualityScore ?: 1.0)
            if (random <= 0) return photo
        }
        return photos.last()
    }
}
```

## Widget Provider

```kotlin
class MemoriesWidgetProvider : AppWidgetProvider() {

    override fun onUpdate(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetIds: IntArray
    ) {
        for (widgetId in appWidgetIds) {
            updateWidget(context, appWidgetManager, widgetId)
        }
    }

    override fun onEnabled(context: Context) {
        // Schedule periodic refresh when first widget is added
        WidgetRefreshWorker.schedule(context)
    }

    override fun onDisabled(context: Context) {
        // Cancel refresh when last widget is removed
        WidgetRefreshWorker.cancel(context)
    }

    companion object {
        fun updateWidget(
            context: Context,
            appWidgetManager: AppWidgetManager,
            widgetId: Int
        ) {
            // This runs on a coroutine in the Worker; simplified here
            val views = RemoteViews(context.packageName, R.layout.widget_layout)

            // Load photo thumbnail as bitmap
            val db = PhotoDatabase.build(context)
            val sampler = TemporalSampler(db.photoDao())

            // ... async: select photo, load bitmap, update views ...
            // See WidgetRefreshWorker for the actual async implementation
        }

        fun buildClickIntent(context: Context, productUrl: String): PendingIntent {
            val intent = Intent(Intent.ACTION_VIEW, Uri.parse(productUrl))
            return PendingIntent.getActivity(
                context,
                0,
                intent,
                PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
            )
        }
    }
}
```

## Widget Refresh Worker

```kotlin
class WidgetRefreshWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val db = PhotoDatabase.build(applicationContext)
        val sampler = TemporalSampler(db.photoDao())

        val photo = sampler.selectPhoto() ?: return Result.retry()

        // Load thumbnail bitmap
        val thumbnailFile = File(
            applicationContext.getExternalFilesDir(null),
            "thumbnails/${photo.photoId}.jpg"
        )
        if (!thumbnailFile.exists()) return Result.retry()

        val bitmap = BitmapFactory.decodeFile(thumbnailFile.absolutePath)
            ?: return Result.retry()

        // Format date
        val date = Instant.ofEpochSecond(photo.createdAt)
            .atZone(ZoneId.systemDefault())
        val dateText = formatDate(date)

        // Build RemoteViews
        val views = RemoteViews(applicationContext.packageName, R.layout.widget_layout)
        views.setImageViewBitmap(R.id.photo_image, bitmap)
        views.setTextViewText(R.id.date_text, dateText)

        // Set click intent to open Google Photos
        val clickIntent = MemoriesWidgetProvider.buildClickIntent(
            applicationContext, photo.productUrl
        )
        views.setOnClickPendingIntent(R.id.photo_image, clickIntent)

        // Update all widget instances
        val appWidgetManager = AppWidgetManager.getInstance(applicationContext)
        val widgetIds = appWidgetManager.getAppWidgetIds(
            ComponentName(applicationContext, MemoriesWidgetProvider::class.java)
        )
        for (id in widgetIds) {
            appWidgetManager.updateAppWidget(id, views)
        }

        // Record in history
        db.photoDao().recordDisplay(
            WidgetHistory(
                photoId = photo.photoId,
                displayedAt = System.currentTimeMillis() / 1000
            )
        )

        return Result.success()
    }

    private fun formatDate(date: ZonedDateTime): String {
        val now = ZonedDateTime.now()
        return if (ChronoUnit.YEARS.between(date, now) >= 1) {
            date.format(DateTimeFormatter.ofPattern("MMMM yyyy"))
        } else {
            date.format(DateTimeFormatter.ofPattern("MMMM d, yyyy"))
        }
    }

    companion object {
        private const val WORK_NAME = "memories_widget_refresh"

        fun schedule(context: Context, intervalHours: Long = 4) {
            val request = PeriodicWorkRequestBuilder<WidgetRefreshWorker>(
                intervalHours, TimeUnit.HOURS
            )
                .setConstraints(
                    Constraints.Builder()
                        .setRequiresBatteryNotLow(true)
                        .build()
                )
                .build()

            WorkManager.getInstance(context).enqueueUniquePeriodicWork(
                WORK_NAME,
                ExistingPeriodicWorkPolicy.KEEP,
                request
            )
        }

        fun cancel(context: Context) {
            WorkManager.getInstance(context).cancelUniqueWork(WORK_NAME)
        }

        fun refreshNow(context: Context) {
            val request = OneTimeWorkRequestBuilder<WidgetRefreshWorker>().build()
            WorkManager.getInstance(context).enqueue(request)
        }
    }
}
```

## Deep Linking to Google Photos

The `productUrl` from the Google Photos API has the format:
```
https://photos.google.com/lr/photo/{photoId}
```

When opened via an `ACTION_VIEW` intent, Android routes this URL to the Google Photos app, which opens the specific photo. The user can then swipe left/right to see adjacent photos from the same time period.

If Google Photos is not installed (unlikely on the user's device), the URL falls back to the web browser.

## Settings Activity

Minimal preferences screen:

| Setting | Type | Default | Options |
|---------|------|---------|---------|
| Refresh interval | List | 4 hours | 2h, 4h, 8h, 12h |
| Date format | List | Auto | Auto, "Month Year", "Month Day, Year", "Relative" |
| Manual refresh | Button | — | Triggers immediate WorkManager one-time run |
| Database status | Info | — | Shows last sync date, eligible photo count, date range |

Stored in `SharedPreferences`. The settings activity is launched from the app icon (the app has no main UI beyond settings).

## Manifest Registration

```xml
<!-- Widget provider -->
<receiver
    android:name=".widget.MemoriesWidgetProvider"
    android:exported="true">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data
        android:name="android.appwidget.provider"
        android:resource="@xml/widget_info" />
</receiver>

<!-- Settings activity (app launcher) -->
<activity
    android:name=".ui.SettingsActivity"
    android:exported="true"
    android:label="Memories">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

## Build Configuration

```kotlin
// build.gradle.kts (app module)
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp")  // For Room annotation processing
}

android {
    namespace = "com.memories.widget"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.memories.widget"
        minSdk = 35
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"
    }
}

dependencies {
    // Room
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")

    // WorkManager
    implementation("androidx.work:work-runtime-ktx:2.9.0")

    // Core Android
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.preference:preference-ktx:1.2.1")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

## File Storage Layout on Device

```
/sdcard/Android/data/com.memories.widget/files/
├── memories.db          # Pre-built database from preprocessing
└── thumbnails/
    ├── {photo_id_1}.jpg
    ├── {photo_id_2}.jpg
    └── ...
```

The app reads from `getExternalFilesDir(null)` which maps to this path. This directory is accessible via ADB for syncing the database and thumbnails from the desktop.
