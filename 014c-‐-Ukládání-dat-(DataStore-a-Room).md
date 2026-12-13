# 014c – Ukládání dat (DataStore a Room)

Aplikace pracuje se třemi druhy dat. Každý je uložený jinak, podle toho, jak se mění:

| Data | Kde | Proč právě tam |
|---|---|---|
| Obsah dní (písnička, zajímavost, video, výzva) | `AdventContent.kt` – přímo v kódu | Je pro všechny stejný a nemění se. Databáze by byla zbytečná. |
| Nastavení (testovací den) a nejlepší skóre ve hře | **DataStore** | Pár jednoduchých hodnot (klíč → hodnota). |
| Postup v jednotlivých dnech (otevřeno, výzva, nálada) | **Room** (SQLite) | Víc záznamů stejné struktury (až 24 řádků), potřebujeme dotazy a sledování změn. |

---

## 1. Obsah dní – `AdventDay` a `AdventContent`

```kotlin
data class AdventDay(
    val day: Int,           // 1–24
    val songTitle: String,  // písnička dne
    val spotifyUrl: String, // odkaz na písničku na Spotify
    val youtubeUrl: String, // odkaz na písničku na YouTube
    val funFact: String,    // zajímavost dne
    val videoTitle: String, // název videa
    val videoUrl: String,   // odkaz na video
    val challenge: String   // úkol dne, který si uživatel odškrtne
)
```

`AdventContent` je `object` (jediná instance) se seznamem všech dní:

```kotlin
// Vrátí obsah daného dne, nebo null, pokud ho ještě nemáme doplněný
fun getDay(day: Int): AdventDay? {
    return days.find { it.day == day }
}
```

Když den obsah nemá, obrazovka Dnes ukáže „Obsah tohohle dne ještě chybí“.

---

## 2. DataStore – nastavení

Stejný postup jako v úkolu 008 (`MyApp008bDataStore`).

```kotlin
implementation("androidx.datastore:datastore-preferences:1.0.0")
```

`data/AdventSettings.kt`:

```kotlin
// Instance DataStore na úrovni souboru (top-level)
val Context.dataStore by preferencesDataStore(name = "advent_settings")

object AdventSettings {
    val SIMULATE_KEY = booleanPreferencesKey("SIMULATE")
    val SIMULATED_DAY_KEY = intPreferencesKey("SIMULATED_DAY")
    val MIKULAS_BEST_KEY = intPreferencesKey("MIKULAS_BEST")

    suspend fun getToday(context: Context): Int {
        val prefs = context.dataStore.data.first()

        if (prefs[SIMULATE_KEY] == true) {
            return prefs[SIMULATED_DAY_KEY] ?: 1
        }

        val date = LocalDate.now()
        return if (date.monthValue == 12) date.dayOfMonth else 0
    }
}
```

- **Proč je DataStore v samostatném souboru, ne ve fragmentu:** potřebuje ho víc obrazovek (Nastavení, Dnes, Kalendář, Souhrn, hra).
- **`getToday`** je na jednom místě, takže všechny obrazovky počítají „dnešek“ stejně. 0 znamená, že advent ještě nezačal.
- **`data.first()`** = přečte aktuální hodnoty jednou (DataStore je jinak Flow).
- Klíče jsou **typové** (`booleanPreferencesKey`, `intPreferencesKey`), takže nejde omylem uložit text místo čísla.

Uložení (`SettingsFragment`):

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    requireContext().dataStore.edit { prefs ->
        prefs[AdventSettings.SIMULATE_KEY] = simulate
        prefs[AdventSettings.SIMULATED_DAY_KEY] = day
    }
    Snackbar.make(binding.root, R.string.settings_saved, Snackbar.LENGTH_SHORT).show()
}
```

Čtení i zápis jsou `suspend` funkce, proto běží v korutině (`lifecycleScope.launch`) a nezablokují UI.

---

## 3. Room – postup v jednotlivých dnech

Stejný princip jako v úkolu 009 (Room tutoriál), jen s Room 3.

### Gradle

```kotlin
plugins {
    alias(libs.plugins.ksp)          // KSP generuje kód databáze při kompilaci
}
dependencies {
    implementation(libs.androidx.room.runtime)
    ksp(libs.androidx.room.compiler)
}
```

### Entity – tabulka (`DayProgress.kt`)

```kotlin
@Entity(tableName = "day_progress")
data class DayProgress(
    @PrimaryKey val day: Int,             // číslo dne 1–24 (každý den má max. jeden řádek)
    val opened: Boolean = false,          // je okénko otevřené?
    val challengeDone: Boolean = false,   // je výzva dne splněná?
    val mood: String = ""                 // nálada dne jako emoji, "" = zatím nevybraná
)
```

Primární klíč je přímo číslo dne – každý den má nejvýš jeden řádek.

### DAO – dotazy (`DayProgressDao.kt`)

```kotlin
@Dao
interface DayProgressDao {
    @Query("SELECT * FROM day_progress WHERE day = :day")
    suspend fun getDay(day: Int): DayProgress?

    @Query("SELECT * FROM day_progress ORDER BY day")
    fun getAll(): Flow<List<DayProgress>>

    @Upsert
    suspend fun save(progress: DayProgress)

    @Query("DELETE FROM day_progress")
    suspend fun deleteAll()
}
```

- **`getDay`** vrací `null`, když den ještě nemá záznam (okénko nikdo neotevřel).
- **`getAll`** vrací **Flow** – při každé změně v tabulce pošle nový seznam. Kalendář i Souhrn se díky tomu překreslí samy.
- **`@Upsert`** = insert + update: když řádek neexistuje, vloží ho, jinak ho přepíše. Není potřeba řešit, jestli se den ukládá poprvé.

### Database + singleton

```kotlin
@Database(entities = [DayProgress::class], version = 1, exportSchema = false)
abstract class AdventDatabase : RoomDatabase() {
    abstract fun dayProgressDao(): DayProgressDao
}
```

`AdventDatabaseInstance.getDatabase(context)` vrací pořád **stejnou instanci** (singleton s `@Volatile` a `synchronized`, jako v 009). Otevírat databázi pro každou obrazovku znovu by bylo pomalé a mohlo by to způsobit chyby.

### Použití ve fragmentech

Načtení jednoho dne a uložení změny (`TodayFragment`):

```kotlin
// Když den ještě nemá v databázi záznam, začneme s prázdným postupem
progress = dao.getDay(day) ?: DayProgress(day = day)
```

```kotlin
private fun saveProgress(newProgress: DayProgress) {
    progress = newProgress
    viewLifecycleOwner.lifecycleScope.launch {
        dao.save(newProgress)
    }
}

// např. po zaškrtnutí výzvy:
saveProgress(progress.copy(challengeDone = isChecked))
```

`copy()` vytvoří kopii data class se změněnou jednou hodnotou – ostatní (otevřeno, nálada) zůstanou.

Sledování změn (`CalendarFragment`, `SummaryFragment`):

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    val today = AdventSettings.getToday(requireContext())

    // Flow z Room: deska se překreslí pokaždé, když se v databázi změní postup
    dao.getAll().collect { allProgress ->
        drawBoard(today, allProgress)
    }
}
```

`viewLifecycleOwner.lifecycleScope` = korutina se sama zruší, když se view fragmentu zničí (odchod z obrazovky). `collect` tedy neběží zbytečně dál.
