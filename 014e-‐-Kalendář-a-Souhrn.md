# 014e – Kalendář a Souhrn

<img src="images/014-calendar.png" width="220"> <img src="images/014-summary.png" width="220">

---

# Kalendář

Soubory: `ui/CalendarFragment.kt`, `ui/CalendarBoard.kt`, `res/layout/fragment_calendar.xml`

Deska vypadá jako skutečný adventní kalendář: čísla nejdou popořadě a okénka mají různé tvary a velikosti (24. je velké 2×2, Mikuláš 6. je vysoký, některá jsou široká).

## 1. Rozmístění okének (`CalendarBoard.kt`)

```kotlin
enum class WindowShape { SQUARE, CIRCLE, ARCH }
enum class WindowState { OPENED, TODAY, MISSED, LOCKED }

data class WindowSpot(
    val day: Int,
    val row: Int,
    val col: Int,
    val rowSpan: Int = 1,
    val colSpan: Int = 1,
    val shape: WindowShape = WindowShape.SQUARE
)
```

```kotlin
object CalendarBoard {
    const val COLUMNS = 4
    const val ROWS = 8

    val spots = listOf(
        WindowSpot(13, row = 0, col = 0, shape = WindowShape.ARCH),
        WindowSpot(7, row = 0, col = 1, shape = WindowShape.CIRCLE),
        WindowSpot(21, row = 0, col = 2, colSpan = 2),
        WindowSpot(24, row = 1, col = 1, rowSpan = 2, colSpan = 2, shape = WindowShape.ARCH),
        ...
    )
}
```

- **`enum class`** = pevný seznam možností. Kód pak nemůže dostat neplatný tvar nebo stav.
- Rozmístění je pevné (ne náhodné), aby deska vypadala pokaždé stejně.

## 2. Okénka se vytváří v kódu

V XML je jen prázdný `GridLayout` (4 sloupce × 8 řádků). 24 okének v XML by bylo dlouhé a těžko udržovatelné, proto se vytvoří v cyklu:

```kotlin
private fun drawBoard(today: Int, allProgress: List<DayProgress>) {
    binding.gridBoard.removeAllViews()

    for (spot in CalendarBoard.spots) {
        val progress = allProgress.find { it.day == spot.day }
        val state = stateOf(spot.day, today, progress)
        binding.gridBoard.addView(createWindow(spot, state, progress))
    }
}
```

`removeAllViews()` je nutné, protože se deska překresluje při každé změně v databázi (Flow) – jinak by se okénka přidávala znovu a znovu.

### Umístění v mřížce

```kotlin
val params = GridLayout.LayoutParams(
    GridLayout.spec(spot.row, spot.rowSpan, GridLayout.FILL),
    GridLayout.spec(spot.col, spot.colSpan, GridLayout.FILL, 1f)
)
params.width = 0
params.height = spot.rowSpan * dp(76) + (spot.rowSpan - 1) * 2 * gap
```

- **`spec(start, size, alignment)`** = od kterého řádku/sloupce okénko začíná a kolik jich zabírá.
- **`FILL`** = okénko vyplní celá svá políčka. Bez toho GridLayout zarovnává podle účaří textu a dvouřádková otevřená okénka by se posunula níž.
- **Váha `1f` u sloupců + `width = 0`** = šířka desky se rozdělí mezi 4 sloupce rovnoměrně (stejný princip jako `layout_weight` v LinearLayoutu).
- Výška vysokých okének = počet řádků × výška řádku + mezery mezi nimi.

### Převod dp na pixely

```kotlin
private fun dp(value: Int): Int {
    return (value * resources.displayMetrics.density).toInt()
}
```

V XML se píše `76dp`, ale v kódu se velikosti zadávají v pixelech. Bez převodu by okénka byla na každém telefonu jinak velká.

## 3. Stav okénka

```kotlin
private fun stateOf(day: Int, today: Int, progress: DayProgress?): WindowState {
    return when {
        progress?.opened == true -> WindowState.OPENED
        day == today -> WindowState.TODAY
        day < today -> WindowState.MISSED
        else -> WindowState.LOCKED
    }
}
```

| Stav | Vzhled |
|---|---|
| OPENED | tmavě zelené, emoji nálady (nebo 🎁) a číslo |
| TODAY | zlaté s krémovým okrajem |
| MISSED | tmavé s šedým čárkovaným okrajem – jde ještě otevřít |
| LOCKED | pastelové (krémová / mátová / růžová) – otevře se až ve svůj den |

Pořadí ve `when` je důležité: otevřené má přednost, i kdyby to byl dnešek.

Pastelové barvy se střídají podle čísla dne: `pastels[spot.day % pastels.size]` (zbytek po dělení 3 → index 0, 1 nebo 2).

## 4. Tvar okénka – `GradientDrawable`

```kotlin
private fun shapeBackground(shape: WindowShape, colorRes: Int): GradientDrawable {
    val drawable = GradientDrawable()
    drawable.setColor(requireContext().getColor(colorRes))

    when (shape) {
        WindowShape.SQUARE -> drawable.cornerRadius = dp(14).toFloat()
        WindowShape.CIRCLE -> drawable.shape = GradientDrawable.OVAL
        WindowShape.ARCH -> {
            val top = dp(40).toFloat()
            val bottom = dp(8).toFloat()
            drawable.cornerRadii = floatArrayOf(top, top, top, top, bottom, bottom, bottom, bottom)
        }
    }
    return drawable
}
```

`GradientDrawable` je kódová obdoba XML drawable `<shape>`. Barva a tvar závisí na stavu a dni, takže by bylo potřeba hodně XML souborů – v kódu stačí jedna funkce.

- **Oblouk** = nahoře velké zaoblení, dole malé. `cornerRadii` má 8 čísel: každý roh (levý horní, pravý horní, pravý dolní, levý dolní) má poloměr x a y.
- **Čárkovaný okraj** zmeškaných okének: `setStroke(šířka, barva, délka čárky, mezera)`.

## 5. Klepnutí na okénko

```kotlin
private fun onWindowClick(day: Int, state: WindowState) {
    if (state == WindowState.LOCKED) {
        Snackbar.make(binding.root, getString(R.string.calendar_locked, day), Snackbar.LENGTH_SHORT).show()
    } else {
        findNavController().navigate(
            R.id.action_calendar_to_day,
            bundleOf(TodayFragment.ARG_DAY to day)
        )
    }
}
```

Zamčené okénko ukáže Snackbar „Tohle okénko se otevře X. prosince“. Ostatní otevřou detail dne (viz [014b ‐ Navigace](014b-‐-Navigace)). Kořen layoutu je `CoordinatorLayout`, aby se Snackbar správně zobrazil nad spodní lištou.

---

# Souhrn

Soubory: `ui/SummaryFragment.kt`, `res/layout/fragment_summary.xml`

Data bere ze stejného Flow `dao.getAll()` jako kalendář, takže je vždy aktuální.

## 1. Počty a ukazatele postupu

```kotlin
val openedCount = allProgress.count { it.opened }
val challengesCount = allProgress.count { it.challengeDone }

binding.tvOpenedCount.text = getString(R.string.summary_count, openedCount, 24)
binding.progressOpened.setProgressCompat(openedCount, true) // true = s animací
```

- **`count { }`** spočítá prvky seznamu, které splňují podmínku.
- **`LinearProgressIndicator`** (Material) má v stylu `android:max = 24`, takže hodnota je přímo počet okének.

## 2. Nejdelší série dní za sebou

```kotlin
private fun longestStreak(allProgress: List<DayProgress>): Int {
    val openedDays = allProgress.filter { it.opened }.map { it.day }

    var longest = 0
    var current = 0
    for (day in 1..24) {
        if (day in openedDays) {
            current++
            if (current > longest) longest = current
        } else {
            current = 0 // řada se přerušila
        }
    }
    return longest
}
```

Projde dny 1–24. Otevřený den zvýší aktuální řadu, neotevřený ji vynuluje. `longest` si pamatuje největší hodnotu.

## 3. Nálady

```kotlin
val moodViews = listOf(
    binding.tvMoodGreat to getString(R.string.mood_great),
    binding.tvMoodHappy to getString(R.string.mood_happy),
    ...
)

for ((textView, emoji) in moodViews) {
    val count = allProgress.count { it.mood == emoji }
    textView.text = getString(R.string.summary_mood_count, emoji, count)

    if (count > topCount) {
        topCount = count
        topMood = emoji
    }
}
```

- **`a to b`** vytvoří dvojici (`Pair`). Seznam dvojic „TextView + emoji“ umožní obsloužit všech 5 nálad jedním cyklem.
- **`for ((textView, emoji) in ...)`** rozbalí dvojici rovnou do dvou proměnných.
- Při tom se hledá nejčastější nálada.

## 4. Zpráva nahoře

Podle fáze adventu: ještě nezačal / zbývá X okének (plurals) / poslední okénko / advent skončil.
