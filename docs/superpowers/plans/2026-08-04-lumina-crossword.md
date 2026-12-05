# Lumina Crossword Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship an Android newspaper-style crossword app (Lumina Crossword) with offline DE/EN generation, six difficulties, categories, Google highscores, Play Games, no ads, EU compliance, and a Kotlin Multiplatform `shared` module ready for future iOS.

**Architecture:** KMP `:shared` holds pure engine/models/dictionaries. `:app` is Jetpack Compose Android UI mirroring Lumina Sudoku (theme, Firebase Auth/Firestore, Play Games, DataStore, Play upload docs). No advertising SDKs.

**Tech Stack:** Kotlin 2.2+, AGP 9.x, Compose Material 3, KMP shared, kotlinx.serialization, DataStore, Firebase Auth/Firestore, Credential Manager, Play Games v2, JUnit for shared tests.

**Spec:** `docs/superpowers/specs/2026-08-04-lumina-crossword-design.md`  
**Root:** `C:\Users\flori\LuminaCrossword`  
**Reference apps:** `C:\Users\flori\LuminaSudoku`, `C:\Users\flori\AndroidStudioProjects\PingPong`

---

## File map (create)

```
LuminaCrossword/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradle/libs.versions.toml
├── gradle/wrapper/…          # copy from LuminaSudoku
├── shared/
│   ├── build.gradle.kts
│   └── src/
│       ├── commonMain/kotlin/com/luminacrossword/shared/
│       │   ├── model/…       # Difficulty, Category, Cell, Clue, Puzzle, GameState
│       │   ├── dict/…        # DictionaryLoader, WordEntry
│       │   ├── engine/…      # CrosswordGenerator, CrosswordValidator, Scorer
│       │   └── port/…        # AuthPort, LeaderboardPort (interfaces only)
│       ├── commonMain/resources/dictionaries/de|en/*.json
│       └── commonTest/kotlin/…/engine/*Test.kt
├── app/
│   ├── build.gradle.kts
│   ├── google-services.json.example
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/luminacrossword/app/
│       │   ├── LuminaCrosswordApp.kt
│       │   ├── MainActivity.kt
│       │   ├── GameViewModel.kt
│       │   ├── data/…        # GameRepository, AuthRepository, LeaderboardRepository, PlayGamesRepository
│       │   └── ui/…          # theme, screens, components
│       └── res/…             # values, values-de, drawable, xml, mipmap
└── play/                     # DATA_SAFETY, hosting privacy/terms, upload scripts (from Sudoku patterns)
```

---

### Task 1: Gradle scaffold (shared + app)

**Files:**
- Create: `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml`
- Create: `shared/build.gradle.kts`, `app/build.gradle.kts`
- Copy: Gradle wrapper from LuminaSudoku (`gradlew.bat`, `gradle/wrapper/*`)

- [ ] **Step 1: Create root settings**

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "LuminaCrossword"
include(":app")
include(":shared")
```

- [ ] **Step 2: Create `gradle/libs.versions.toml`**

Base on LuminaSudoku versions; add KMP:

```toml
[versions]
agp = "9.2.1"
kotlin = "2.2.10"
coreKtx = "1.13.1"
lifecycleRuntimeKtx = "2.8.7"
activityCompose = "1.9.3"
composeBom = "2024.12.01"
datastore = "1.1.1"
serializationJson = "1.7.3"
navigationCompose = "2.8.5"
firebaseBom = "33.7.0"
googleServices = "4.4.2"
credentials = "1.3.0"
googleid = "1.1.1"
playServicesAuth = "21.3.0"
playServicesGamesV2 = "20.1.2"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-lifecycle-runtime-ktx = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeKtx" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycleRuntimeKtx" }
androidx-datastore-preferences = { group = "androidx.datastore", name = "datastore-preferences", version.ref = "datastore" }
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version.ref = "serializationJson" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
firebase-auth = { group = "com.google.firebase", name = "firebase-auth-ktx" }
firebase-firestore = { group = "com.google.firebase", name = "firebase-firestore-ktx" }
androidx-credentials = { group = "androidx.credentials", name = "credentials", version.ref = "credentials" }
androidx-credentials-play-services = { group = "androidx.credentials", name = "credentials-play-services-auth", version.ref = "credentials" }
googleid = { group = "com.google.android.libraries.identity.googleid", name = "googleid", version.ref = "googleid" }
play-services-auth = { group = "com.google.android.gms", name = "play-services-auth", version.ref = "playServicesAuth" }
play-services-games-v2 = { group = "com.google.android.gms", name = "play-services-games-v2", version.ref = "playServicesGamesV2" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
jetbrains-kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
jetbrains-kotlin-multiplatform = { id = "org.jetbrains.kotlin.multiplatform", version.ref = "kotlin" }
jetbrains-kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
```

- [ ] **Step 3: Root `build.gradle.kts`**

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.android.library) apply false
    alias(libs.plugins.jetbrains.kotlin.android) apply false
    alias(libs.plugins.jetbrains.kotlin.multiplatform) apply false
    alias(libs.plugins.jetbrains.kotlin.serialization) apply false
    alias(libs.plugins.compose.compiler) apply false
    alias(libs.plugins.google.services) apply false
}
```

- [ ] **Step 4: `shared/build.gradle.kts`**

```kotlin
plugins {
    alias(libs.plugins.jetbrains.kotlin.multiplatform)
    alias(libs.plugins.android.library)
    alias(libs.plugins.jetbrains.kotlin.serialization)
}

kotlin {
    androidTarget {
        compilations.all {
            kotlinOptions.jvmTarget = "17"
        }
    }
    // iOS targets added in a later phase when Xcode is available:
    // listOf(iosX64(), iosArm64(), iosSimulatorArm64()).forEach { … }

    sourceSets {
        commonMain.dependencies {
            implementation(libs.kotlinx.serialization.json)
        }
        commonTest.dependencies {
            implementation(kotlin("test"))
        }
    }
}

android {
    namespace = "com.luminacrossword.shared"
    compileSdk = 36
    defaultConfig { minSdk = 24 }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}
```

- [ ] **Step 5: `app/build.gradle.kts`**

```kotlin
import java.util.Properties

plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.jetbrains.kotlin.android)
    alias(libs.plugins.jetbrains.kotlin.serialization)
    alias(libs.plugins.compose.compiler)
}

val googleServicesFile = file("google-services.json")
if (googleServicesFile.exists()) {
    apply(plugin = "com.google.gms.google-services")
}

android {
    namespace = "com.luminacrossword.app"
    compileSdk = 36
    defaultConfig {
        applicationId = "com.luminacrossword.app"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        vectorDrawables { useSupportLibrary = true }
    }
    // signingConfigs release — copy pattern from LuminaSudoku when keystore ready
    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true }
    packaging { resources { excludes += "/META-INF/{AL2.0,LGPL2.1}" } }
}

dependencies {
    implementation(project(":shared"))
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.ui.tooling.preview)
    implementation(libs.androidx.material3)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.navigation.compose)
    implementation(libs.androidx.datastore.preferences)
    implementation(libs.kotlinx.serialization.json)
    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.auth)
    implementation(libs.firebase.firestore)
    implementation(libs.androidx.credentials)
    implementation(libs.androidx.credentials.play.services)
    implementation(libs.googleid)
    implementation(libs.play.services.auth)
    implementation(libs.play.services.games.v2)
    debugImplementation(libs.androidx.ui.tooling)
}
```

- [ ] **Step 6: Copy wrapper & smoke-build**

```bat
cd C:\Users\flori\LuminaCrossword
copy /Y C:\Users\flori\LuminaSudoku\gradlew.bat .
xcopy /E /I /Y C:\Users\flori\LuminaSudoku\gradle\wrapper gradle\wrapper
set JAVA_HOME=C:\Program Files\Android\Android Studio1\jbr
gradlew.bat :shared:compileDebugKotlinAndroid :app:assembleDebug
```

Expected: BUILD SUCCESSFUL (empty modules may need a placeholder Kotlin file — add `shared/.../Placeholder.kt` with `object SharedMarker` if required).

- [ ] **Step 7: Commit**

```bash
git add settings.gradle.kts build.gradle.kts gradle.properties gradle shared app
git commit -m "chore: scaffold KMP shared + Android app for Lumina Crossword"
```

---

### Task 2: Domain models (shared)

**Files:**
- Create: `shared/src/commonMain/kotlin/com/luminacrossword/shared/model/Models.kt`

- [ ] **Step 1: Write models**

```kotlin
package com.luminacrossword.shared.model

import kotlinx.serialization.Serializable

enum class Difficulty {
    EASY, MEDIUM, HARD, VERY_HARD, EXTREME, IMPOSSIBLE
}

enum class Category {
    RANDOM, GENERAL, GEOGRAPHY, HISTORY, NATURE, SPORTS,
    FILM_TV, MUSIC, SCIENCE, FOOD, LANGUAGE
}

enum class PuzzleLanguage { DE, EN }

enum class Direction { ACROSS, DOWN }

@Serializable
data class WordEntry(
    val word: String,
    val clue: String,
    val difficulty: Int = 1,
    val categories: List<String> = emptyList()
)

@Serializable
data class Cell(
    val row: Int,
    val col: Int,
    val isBlock: Boolean = false,
    val solution: Char? = null,
    val number: Int? = null,
    val prefilled: Boolean = false
)

@Serializable
data class Clue(
    val number: Int,
    val direction: Direction,
    val text: String,
    val answer: String,
    val startRow: Int,
    val startCol: Int
)

@Serializable
data class CrosswordPuzzle(
    val width: Int,
    val height: Int,
    val cells: List<Cell>,
    val clues: List<Clue>,
    val difficulty: Difficulty,
    val category: Category,
    val language: PuzzleLanguage,
    val seed: Long
) {
    fun cellAt(row: Int, col: Int): Cell? =
        cells.find { it.row == row && it.col == col }
}

@Serializable
data class GameState(
    val puzzle: CrosswordPuzzle,
    val userLetters: Map<String, Char> = emptyMap(), // key "r,c"
    val selectedRow: Int = 0,
    val selectedCol: Int = 0,
    val direction: Direction = Direction.ACROSS,
    val elapsedMs: Long = 0L,
    val hintsUsed: Int = 0,
    val letterHintsUsed: Int = 0,
    val wordHintsUsed: Int = 0,
    val isCompleted: Boolean = false,
    val checkedWrongKeys: Set<String> = emptySet()
) {
    companion object {
        fun key(row: Int, col: Int) = "$row,$col"
    }
}

object DifficultyConfig {
    data class Spec(
        val minSize: Int,
        val maxSize: Int,
        val maxWordDifficulty: Int,
        val maxHints: Int,
        val baseScore: Int,
        val prefillRatio: Float
    )

    fun of(d: Difficulty): Spec = when (d) {
        Difficulty.EASY -> Spec(7, 9, 2, 8, 1000, 0.12f)
        Difficulty.MEDIUM -> Spec(9, 11, 3, 5, 2000, 0.06f)
        Difficulty.HARD -> Spec(11, 13, 4, 3, 3500, 0f)
        Difficulty.VERY_HARD -> Spec(13, 15, 5, 2, 5000, 0f)
        Difficulty.EXTREME -> Spec(15, 17, 6, 1, 7500, 0f)
        Difficulty.IMPOSSIBLE -> Spec(17, 19, 7, 1, 10000, 0f)
    }
}
```

- [ ] **Step 2: Commit**

```bash
git add shared/src/commonMain/kotlin/com/luminacrossword/shared/model
git commit -m "feat(shared): add crossword domain models and difficulty config"
```

---

### Task 3: Dictionary loader + seed word lists

**Files:**
- Create: `shared/src/commonMain/kotlin/com/luminacrossword/shared/dict/DictionaryRepository.kt`
- Create: `shared/src/commonMain/resources/dictionaries/de/*.json` and `en/*.json`
- Create: `shared/src/commonTest/kotlin/com/luminacrossword/shared/dict/DictionaryRepositoryTest.kt`
- Create: `shared/src/commonMain/kotlin/com/luminacrossword/shared/dict/ResourceReader.kt` with expect/actual if needed

**Note:** On Android KMP, `commonMain/resources` may need `compose-resources` or pass JSON strings from Android assets. **v1 approach (simpler, still iOS-ready):** put dictionaries under `shared/src/commonMain/kotlin/.../dict/embedded/` as Kotlin multi-line constants OR use `resources` + `ResourceReader` expect/actual.

**Preferred v1:** `DictionaryCatalog` object holding embedded lists generated from JSON files checked in under `shared/src/commonMain/resources/` and a build-time copy — for speed of delivery, implement `EmbeddedDictionaries` in Kotlin with ≥40 words per category per language (expand later).

- [ ] **Step 1: Write failing test**

```kotlin
// shared/src/commonTest/kotlin/com/luminacrossword/shared/dict/DictionaryRepositoryTest.kt
package com.luminacrossword.shared.dict

import com.luminacrossword.shared.model.Category
import com.luminacrossword.shared.model.PuzzleLanguage
import kotlin.test.Test
import kotlin.test.assertTrue

class DictionaryRepositoryTest {
    @Test
    fun deGeneralHasUsableWords() {
        val repo = DictionaryRepository()
        val words = repo.words(PuzzleLanguage.DE, Category.GENERAL)
        assertTrue(words.size >= 20)
        assertTrue(words.all { it.word.length >= 2 })
        assertTrue(words.all { it.clue.isNotBlank() })
    }

    @Test
    fun randomMixesCategories() {
        val repo = DictionaryRepository()
        val words = repo.words(PuzzleLanguage.EN, Category.RANDOM)
        assertTrue(words.size >= 50)
    }
}
```

- [ ] **Step 2: Run test — expect FAIL**

```bat
gradlew.bat :shared:cleanTestDebugUnitTest :shared:testDebugUnitTest
```

- [ ] **Step 3: Implement `DictionaryRepository` + embedded seed data**

```kotlin
package com.luminacrossword.shared.dict

import com.luminacrossword.shared.model.Category
import com.luminacrossword.shared.model.PuzzleLanguage
import com.luminacrossword.shared.model.WordEntry

class DictionaryRepository {
    fun words(language: PuzzleLanguage, category: Category): List<WordEntry> {
        val all = when (language) {
            PuzzleLanguage.DE -> EmbeddedDe.all
            PuzzleLanguage.EN -> EmbeddedEn.all
        }
        if (category == Category.RANDOM) return all
        val key = category.name.lowercase()
        return all.filter { e ->
            e.categories.any { it.equals(key, ignoreCase = true) || it == "general" && category == Category.GENERAL }
                || e.categories.contains(categoryFileKey(category))
        }.ifEmpty { all }
    }

    private fun categoryFileKey(c: Category): String = when (c) {
        Category.RANDOM -> "random"
        Category.GENERAL -> "general"
        Category.GEOGRAPHY -> "geography"
        Category.HISTORY -> "history"
        Category.NATURE -> "nature"
        Category.SPORTS -> "sports"
        Category.FILM_TV -> "film_tv"
        Category.MUSIC -> "music"
        Category.SCIENCE -> "science"
        Category.FOOD -> "food"
        Category.LANGUAGE -> "language"
    }
}
```

Create `EmbeddedDe.kt` / `EmbeddedEn.kt` with substantial `listOf(WordEntry(...))` covering all categories. Normalize words to uppercase; DE may include ÄÖÜß.

Also add JSON files under `shared/src/commonMain/resources/dictionaries/` as the **source of truth for editors** (same content); Kotlin embedded is runtime v1.

- [ ] **Step 4: Tests PASS**

- [ ] **Step 5: Commit**

```bash
git commit -m "feat(shared): dictionary repository with DE/EN seed word lists"
```

---

### Task 4: Crossword generator + validator (TDD)

**Files:**
- Create: `shared/.../engine/CrosswordGenerator.kt`
- Create: `shared/.../engine/CrosswordValidator.kt`
- Create: `shared/.../engine/CrosswordGeneratorTest.kt`

- [ ] **Step 1: Failing tests**

```kotlin
package com.luminacrossword.shared.engine

import com.luminacrossword.shared.dict.DictionaryRepository
import com.luminacrossword.shared.model.*
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertTrue

class CrosswordGeneratorTest {
    private val gen = CrosswordGenerator(DictionaryRepository())

    @Test
    fun easyPuzzleHasReasonableSizeAndSolution() {
        val p = gen.generate(
            difficulty = Difficulty.EASY,
            category = Category.GENERAL,
            language = PuzzleLanguage.EN,
            seed = 42L
        )
        assertTrue(p.width in 7..9)
        assertTrue(p.height in 7..9)
        assertTrue(p.clues.isNotEmpty())
        assertTrue(p.cells.any { !it.isBlock && it.solution != null })
        assertTrue(CrosswordValidator.isFullySolved(p, solutionLetters(p)))
    }

    @Test
    fun sameSeedIsDeterministic() {
        val a = gen.generate(Difficulty.MEDIUM, Category.SPORTS, PuzzleLanguage.DE, 7L)
        val b = gen.generate(Difficulty.MEDIUM, Category.SPORTS, PuzzleLanguage.DE, 7L)
        assertEquals(a.cells, b.cells)
        assertEquals(a.clues, b.clues)
    }

    private fun solutionLetters(p: CrosswordPuzzle): Map<String, Char> =
        p.cells.filter { !it.isBlock && it.solution != null }
            .associate { GameState.key(it.row, it.col) to it.solution!! }
}
```

- [ ] **Step 2: Implement generator algorithm (minimal viable)**

Strategy for v1 reliability (not contest-quality newspaper layout, but playable):

1. Pick size from `DifficultyConfig` using seed RNG.  
2. Start with empty white grid; optionally stamp a light block pattern (every other edge, or pattern from seed).  
3. Sort candidate words by length descending; place first word in center horizontally.  
4. Repeatedly place words that intersect existing letters; max attempts with seed RNG.  
5. Convert unused whites that never joined a word into blocks (or fill only the bounding used region into fixed size with blocks).  
6. Number clues; attach dictionary clues.  
7. Optional prefill from `prefillRatio`.  

```kotlin
class CrosswordGenerator(
    private val dictionaries: DictionaryRepository
) {
    fun generate(
        difficulty: Difficulty,
        category: Category,
        language: PuzzleLanguage,
        seed: Long
    ): CrosswordPuzzle {
        val rng = kotlin.random.Random(seed)
        val spec = DifficultyConfig.of(difficulty)
        val size = rng.nextInt(spec.minSize, spec.maxSize + 1)
        val pool = dictionaries.words(language, category)
            .filter { it.difficulty <= spec.maxWordDifficulty && it.word.length in 2 until size }
            .map { it.copy(word = normalize(it.word, language)) }
            .distinctBy { it.word }
            .shuffled(rng)

        // Placement grid: CharArray size*size, '\u0000' empty, '#' block
        // … implement placeWords …
        // Build cells + clues
        return CrosswordPuzzle(
            width = size,
            height = size,
            cells = cells,
            clues = clues,
            difficulty = difficulty,
            category = category,
            language = language,
            seed = seed
        )
    }

    private fun normalize(word: String, language: PuzzleLanguage): String =
        word.trim().uppercase()
}
```

```kotlin
object CrosswordValidator {
    fun isFullySolved(puzzle: CrosswordPuzzle, user: Map<String, Char>): Boolean {
        for (c in puzzle.cells) {
            if (c.isBlock) continue
            val ch = user[GameState.key(c.row, c.col)] ?: return false
            if (c.solution != null && ch != c.solution) return false
        }
        return true
    }

    fun wrongCells(puzzle: CrosswordPuzzle, user: Map<String, Char>): Set<String> {
        val wrong = mutableSetOf<String>()
        for (c in puzzle.cells) {
            if (c.isBlock) continue
            val key = GameState.key(c.row, c.col)
            val ch = user[key] ?: continue
            if (c.solution != null && ch != c.solution) wrong += key
        }
        return wrong
    }
}
```

- [ ] **Step 3: Tests PASS; commit**

```bash
git commit -m "feat(shared): crossword generator and validator"
```

---

### Task 5: Scorer (shared)

**Files:**
- Create: `shared/.../engine/Scorer.kt`
- Create: `shared/.../engine/ScorerTest.kt`

```kotlin
object Scorer {
    fun score(
        difficulty: Difficulty,
        elapsedMs: Long,
        letterHints: Int,
        wordHints: Int
    ): Int {
        val base = DifficultyConfig.of(difficulty).baseScore
        val minutes = elapsedMs / 60_000.0
        val timeBonus = (base * 0.5 * (1.0 / (1.0 + minutes / 10.0))).toInt()
        val penalty = letterHints * 50 + wordHints * 150
        return (base + timeBonus - penalty).coerceAtLeast(0)
    }
}
```

- [ ] Tests for higher difficulty → higher base; hints reduce score.  
- [ ] Commit: `feat(shared): scoring for highscores`

---

### Task 6: Android shell — theme, Application, MainActivity, nav

**Files:**
- Create theme files copied/adapted from Lumina Sudoku colors  
- Create: `app/.../LuminaCrosswordApp.kt`, `MainActivity.kt`  
- Create: `AndroidManifest.xml`, `res/values/strings.xml`, `themes.xml`, `colors.xml`  
- Create: placeholder screens: Home, Category, Game, Win, Stats, Leaderboard, Settings  

- [ ] **Step 1: Manifest**

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application
        android:name=".LuminaCrosswordApp"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.LuminaCrossword"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize"
            android:theme="@style/Theme.LuminaCrossword">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <!-- No AD_ID permission -->
    </application>
</manifest>
```

- [ ] **Step 2: Navigation routes**

```kotlin
sealed class Route(val path: String) {
    data object Home : Route("home")
    data object Category : Route("category/{difficulty}") {
        fun of(d: Difficulty) = "category/${d.name}"
    }
    data object Game : Route("game")
    data object Win : Route("win")
    data object Stats : Route("stats")
    data object Leaderboard : Route("leaderboard")
    data object Settings : Route("settings")
}
```

- [ ] **Step 3: `MainActivity` hosts `NavHost` + `GameViewModel`**  
- [ ] **Step 4: assembleDebug SUCCESS**  
- [ ] **Step 5: Commit** `feat(app): Compose shell, theme, navigation`

---

### Task 7: GameViewModel + local GameRepository

**Files:**
- Create: `app/.../GameViewModel.kt`
- Create: `app/.../data/GameRepository.kt`

Responsibilities:
- `startGame(difficulty, category, language)` → `CrosswordGenerator`  
- `typeLetter`, `backspace`, `toggleDirection`, `selectCell`, `selectClue`  
- `check()`, `letterHint()`, `wordHint()` respecting `maxHints`  
- `tick` timer while not paused/completed  
- `pause`/`resume` serialize `GameState` via DataStore JSON  
- On complete → compute `Scorer.score` → navigate Win  

- [ ] Unit-test ViewModel logic where possible with fake repo.  
- [ ] Commit: `feat(app): game view model and local persistence`

---

### Task 8: Crossword UI components

**Files:**
- Create: `ui/components/CrosswordGrid.kt`
- Create: `ui/components/ClueList.kt`
- Create: `ui/components/LetterKeyboard.kt`
- Create: `ui/components/GameControls.kt`
- Create: `ui/screens/GameScreen.kt`

Grid rules:
- Draw blocks dark; white cells with number top-left; user letter centered.  
- Selected word highlight (Secondary alpha); selected cell stronger.  
- Wrong keys from last check in CellError.  
- Prefills use CellGiven style.  

Keyboard: language-aware extra keys for DE (Ä Ö Ü ß).  

- [ ] Manual test on emulator: generate EASY, fill, check, win.  
- [ ] Commit: `feat(app): newspaper crossword game UI`

---

### Task 9: Home, category, difficulty tiles

**Files:**
- Create: `ui/screens/HomeScreen.kt`, `CategoryScreen.kt`
- Create: `ui/components/OnboardingDialog.kt`
- Create: `ui/DifficultyUi.kt` (labels, colors, optional drawable ids)

Home shows six difficulties with German labels:

| Enum | Label |
|------|--------|
| EASY | Einfach |
| MEDIUM | Mittel |
| HARD | Schwer |
| VERY_HARD | Sehr schwer |
| EXTREME | Extrem schwer |
| IMPOSSIBLE | Unlösbar |

- [ ] Onboarding 4 pages (welcome, categories, play tips, highscores/login).  
- [ ] Commit: `feat(app): home, categories, onboarding`

---

### Task 10: Win + Stats screens

**Files:**
- Create: `ui/screens/WinScreen.kt`, `StatsScreen.kt`
- Extend `GameRepository` for lifetime stats (solved counts, best scores, streak by local date).

- [ ] Commit: `feat(app): win celebration and stats`

---

### Task 11: Auth + Leaderboard (Firebase)

**Files:**
- Create: `data/AuthRepository.kt` (adapt from LuminaSudoku; Google via Credential Manager)
- Create: `data/LeaderboardRepository.kt`
- Create: `ui/screens/LeaderboardScreen.kt`
- Create: `ui/components/GoogleSignInButton.kt`
- Create: `app/google-services.json.example`
- Create: `firestore.rules`
- Create: `play/AUTH_PROVIDERS_ANLEITUNG.md` (short)

Firestore path per spec:

```
leaderboard/{DIFFICULTY}/scores/{uid}
```

Submit only if `bestScore` improves (or equal score with better time).

- [ ] Graceful offline: if no `google-services.json`, app runs without crash; leaderboard shows setup message.  
- [ ] Commit: `feat(app): Google sign-in and Firestore highscores`

---

### Task 12: Play Games Services

**Files:**
- Create: `data/PlayGamesRepository.kt`
- Create: `res/values/play_games_ids.xml` (placeholder IDs)
- Create: `play/PLAY_GAMES_EINRICHTUNG.md`

Wire: submit score to Play Games leaderboard when IDs configured; unlock achievements on milestones. No-op if IDs blank.

- [ ] Commit: `feat(app): Play Games services integration hooks`

---

### Task 13: Settings, privacy links, delete data (EU)

**Files:**
- Create: `ui/screens/SettingsScreen.kt`
- Create: `play/hosting/index.html` (privacy), `terms.html`
- Create: `play/DATA_SAFETY.md`, `play/AD_ID_ERKLAERUNG.md`, `play/STORE_LISTING.md`
- Strings: privacy URL constants (Firebase hosting path for crossword)

Settings actions:
- Puzzle language DE/EN  
- Sign out  
- Clear local data (DataStore)  
- Open privacy/terms in browser  
- Account deletion request instructions  

- [ ] Commit: `feat(app): settings and EU compliance docs`

---

### Task 14: UI strings localization

**Files:**
- Create: `res/values/strings.xml` (English default)
- Create: `res/values-de/strings.xml`
- Optional: `values-fr`, `values-es`, `values-it`, `values-nl`, `values-pl` with translated UI (puzzle content still DE/EN only)

- [ ] Commit: `feat(app): multi-language UI strings`

---

### Task 15: Imagine assets

**Files (output under `app/src/main/res/drawable/` and `play/`):**
- Icon foreground / mipmap  
- `hero_home.jpg`  
- Difficulty badges or shared `badges_difficulty.jpg`  
- `win_celebration.jpg`  
- `play/play_icon_512.png`, `play/feature_graphic_1024x500.png`  
- Promo video under `play/promo/` (6–10s gameplay)

Use Imagine (`image_gen` / `image_edit` / `image_to_video`) with Lumina dark neon + newspaper grid motif. Align style with Sudoku hero.

- [ ] Commit: `assets: Imagine graphics and store feature art`

---

### Task 16: Expand dictionaries to playable depth

**Files:** embedded DE/EN lists  
Target: **≥80 words per category per language** (or ≥800 total per language) so HARD+ generation succeeds often.

- [ ] Generator stress test: 20 seeds × each difficulty × DE/EN must return valid puzzle or documented fallback (retry seeds).  
- [ ] Implement `generateWithRetry(maxAttempts = 12)`.  
- [ ] Commit: `feat(shared): richer dictionaries and generator retry`

---

### Task 17: Engine unit tests CI gate + release README

**Files:**
- Create: `README.md` (mirror Sudoku structure)  
- Ensure `gradlew.bat :shared:testDebugUnitTest :app:assembleDebug` passes  
- Create: `SIGNING.md`, `PLAY_INTERNAL_TEST.md` stubs  

- [ ] Commit: `docs: README and release notes for Lumina Crossword`

---

### Task 18: Play upload script stubs

**Files:**
- Create: `play/package.json`, `play/upload-internal.js` (adapt from Sudoku; package name `com.luminacrossword.app`)
- Do **not** commit service account JSON  

- [ ] Commit: `chore(play): internal upload script template`

---

## Self-review (plan vs spec)

| Spec requirement | Task(s) |
|------------------|---------|
| Offline dictionaries DE/EN | 3, 16 |
| Newspaper grid + clue lists | 4, 8 |
| Six difficulties + Unlösbar solvable | 2, 4, 16 |
| Core categories + Random | 2, 3, 9 |
| Google login highscore | 11 |
| Play Games | 12 |
| No ads / AD_ID | 6, 13 |
| EU privacy, Data Safety, delete data | 13 |
| Imagine images + videos | 15 |
| KMP shared / iOS-ready | 1, 2–5 (no Android in shared) |
| Lumina-like UI | 6, 9, 10 |
| Scoring | 5, 10, 11 |
| UI multi-language | 14 |

**Type consistency:** `Difficulty`, `Category`, `PuzzleLanguage`, `GameState.key`, `DifficultyConfig` used uniformly across tasks.

**Placeholders:** Generator placement body is described algorithmically in Task 4; implement fully in code during execution (no “TBD” left in product). iOS app module not built in v1 (explicit non-goal).

---

## Execution handoff

Plan complete and saved to `docs/superpowers/plans/2026-08-04-lumina-crossword.md`.

**Two execution options:**

1. **Subagent-Driven (recommended)** — fresh subagent per task, review between tasks  
2. **Inline Execution** — implement in this session with checkpoints  

**Which approach?**
