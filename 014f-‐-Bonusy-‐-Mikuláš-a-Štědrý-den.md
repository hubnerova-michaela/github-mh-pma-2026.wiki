# 014f – Bonusy: Mikuláš a Štědrý den

Dva dny mají v kalendáři překvapení navíc. Rozpozná se to v `TodayFragment` podle čísla dne:

```kotlin
companion object {
    private const val MIKULAS_DAY = 6
    private const val CHRISTMAS_DAY = 24
}
```

---

# Mikuláš (6. prosince) – minihra „Anděl, nebo čert?“

Soubory: `ui/MikulasFragment.kt`, `res/layout/fragment_mikulas.xml`, `res/drawable/bg_game_cell.xml`

<img src="images/014-mikulas_card.png" width="220"> <img src="images/014-game.png" width="220">

Po otevření okénka 6. prosince se objeví karta **Mikulášská nadílka** s tlačítkem do hry.

**Pravidla:** na desce 3×3 se každých 0,7 s na náhodném políčku objeví anděl 😇 (70 %) nebo čert 😈 (30 %). Anděl = +1 bod, čert = −1 bod. Hra trvá 20 s. Od 12 bodů je Mikuláš spokojený. Nejlepší skóre se ukládá.

## 1. Nastavení hry na jednom místě

```kotlin
companion object {
    private const val GAME_LENGTH_MS = 20_000L // hra trvá 20 s
    private const val STEP_MS = 700L           // každých 0,7 s se objeví nová postavička
    private const val ANGEL_CHANCE = 0.7f      // 70 % anděl, 30 % čert
    private const val GOOD_SCORE = 12          // od tolika bodů je Mikuláš spokojený
}
```

Když chci hru ztížit nebo zrychlit, změním jen konstantu.

## 2. Herní deska 3 × 3

```kotlin
for (i in 0 until 9) {
    val cell = TextView(requireContext())

    // i / 3 = řádek, i % 3 = sloupec (0, 1, 2, 0, 1, 2, ...)
    val params = GridLayout.LayoutParams(
        GridLayout.spec(i / 3, GridLayout.FILL),
        GridLayout.spec(i % 3, GridLayout.FILL, 1f)
    )
    ...
    cell.setOnClickListener { onCellClick(cell) }
    binding.gridGame.addView(cell)
    cells.add(cell)
}
```

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| řádek `i / 3` | 0 | 0 | 0 | 1 | 1 | 1 | 2 | 2 | 2 |
| sloupec `i % 3` | 0 | 1 | 2 | 0 | 1 | 2 | 0 | 1 | 2 |

Stejný princip jako okénka v kalendáři (GridLayout plněný z kódu).

## 3. Časovač – `CountDownTimer`

Stejně jako v úkolu 012.

```kotlin
timer = object : CountDownTimer(GAME_LENGTH_MS, STEP_MS) {
    override fun onTick(millisUntilFinished: Long) {
        // +999, aby se hned na začátku neukázalo 19 s místo 20 s
        val secondsLeft = (millisUntilFinished + 999) / 1000
        binding.tvTime.text = getString(R.string.game_time, secondsLeft)
        showNextFigure()
    }

    override fun onFinish() {
        timer = null
        endGame()
    }
}.start()
```

- **`onTick`** se volá každých 700 ms: aktualizuje čas a ukáže novou postavičku.
- **`onFinish`** se zavolá po 20 s a ukončí hru.
- **`+ 999`** = zaokrouhlení nahoru. První `onTick` přijde při 19 9xx ms; obyčejné dělení by ukázalo 19 s.

## 4. Náhoda a klepnutí

```kotlin
private fun showNextFigure() {
    clearCells()
    val cell = cells.random()
    cell.text = if (Random.nextFloat() < ANGEL_CHANCE) {
        getString(R.string.game_angel)
    } else {
        getString(R.string.game_devil)
    }
}

private fun onCellClick(cell: TextView) {
    when (cell.text.toString()) {
        getString(R.string.game_angel) -> score++
        getString(R.string.game_devil) -> score--
        else -> return // prázdné políčko – nic se neděje
    }
    cell.text = "" // postavička po klepnutí zmizí, takže ji nejde chytit dvakrát
    showScore()
}
```

- **`cells.random()`** = náhodné políčko ze seznamu.
- **`Random.nextFloat()`** vrací číslo 0–1. Je menší než 0,7 v 70 % případů → anděl.

## 5. Nejlepší skóre v DataStore

```kotlin
if (score > bestScore) {
    bestScore = score
    viewLifecycleOwner.lifecycleScope.launch {
        requireContext().dataStore.edit { prefs ->
            prefs[AdventSettings.MIKULAS_BEST_KEY] = bestScore
        }
    }
}
```

Jedno číslo → stačí DataStore, databáze by byla zbytečná.

## 6. Zastavení časovače

```kotlin
override fun onDestroyView() {
    timer?.cancel()
    timer = null
    cells.clear()
    super.onDestroyView()
    _binding = null
}
```

Když uživatel odejde uprostřed hry, časovač by běžel dál a `onTick` by sáhl na `binding`, který už je `null` → pád aplikace.

---

# Štědrý den (24. prosince)

Soubory: `ui/Snowfall.kt`, `ui/TodayFragment.kt`, `res/drawable/bg_door_christmas.xml`

<img src="images/014-christmas.png" width="220">

- **Jiná dvířka:** tmavě zelená se zlatým okrajem, za nimi stromeček 🎄 místo dárku (`styleChristmasDoor()` přenastaví pozadí, barvy a texty).
- **Padající sníh** přes celou obrazovku.
- **Karta „Veselé Vánoce!“** s tlačítkem do Souhrnu.

## 1. Vrstva na sníh

Kořen `fragment_today.xml` je `FrameLayout`. Jeho děti se kreslí přes sebe, poslední je nahoře:

```xml
<FrameLayout ...>
    <androidx.core.widget.NestedScrollView ...>
        <!-- celý obsah obrazovky -->
    </androidx.core.widget.NestedScrollView>

    <!-- Vrstva pro padající sníh. Není klikací, takže klepnutí projdou na obsah pod ní. -->
    <FrameLayout
        android:id="@+id/layoutSnow"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</FrameLayout>
```

## 2. Třída `Snowfall`

Sníh je v samostatné třídě, aby `TodayFragment` nebyl ještě delší.

```kotlin
class Snowfall(private val layer: FrameLayout) {

    private val animators = mutableListOf<ObjectAnimator>()
    private var running = false

    fun start(flakeCount: Int = 30) {
        if (running) return
        running = true

        // Šířku a výšku vrstvy známe až po jejím vykreslení -> post { }
        layer.post {
            if (!running) return@post

            val width = layer.width
            val height = layer.height.toFloat()

            repeat(flakeCount) {
                val flake = TextView(layer.context)
                flake.setText(R.string.snowflake)
                flake.setTextColor(layer.context.getColor(R.color.cream))
                flake.textSize = Random.nextInt(12, 26).toFloat() // různě velké vločky
                flake.alpha = 0.5f + Random.nextFloat() * 0.5f    // a různě průhledné
                flake.x = Random.nextInt(width).toFloat()         // náhodně vodorovně
                flake.translationY = -100f                        // na začátku nad obrazovkou
                layer.addView(flake)

                val animator = ObjectAnimator.ofFloat(flake, View.TRANSLATION_Y, -100f, height)
                animator.duration = Random.nextLong(4000, 9000)
                animator.startDelay = Random.nextLong(0, 4000)
                animator.repeatCount = ValueAnimator.INFINITE
                animator.interpolator = LinearInterpolator()
                animator.start()

                animators.add(animator)
            }
        }
    }

    fun stop() {
        running = false
        for (animator in animators) {
            animator.cancel()
        }
        animators.clear()
        layer.removeAllViews()
    }
}
```

- **Vločka** = obyčejný `TextView` se znakem ❄.
- **`ObjectAnimator.ofFloat(flake, View.TRANSLATION_Y, od, do)`** = posouvá vločku shora dolů (stejná třída jako pulzování v úkolu 008).
- **`repeatCount = INFINITE`** = dole začne znovu nahoře.
- **`LinearInterpolator`** = stálá rychlost (bez zrychlování a zpomalování).
- **Náhodné `duration` a `startDelay`** = vločky padají různě rychle a nevyrazí všechny naráz.
- **`layer.post { }`** – v okamžiku volání ještě vrstva nemusí mít rozměry (je 0 × 0). `post` spustí kód až po vykreslení.
- **Pojistka `running`** – když uživatel odejde dřív, než se `post` stihne spustit, sníh se nezačne animovat na už zavřené obrazovce.

## 3. Zastavení

```kotlin
override fun onDestroyView() {
    ...
    snowfall?.stop()
    snowfall = null
    ...
}
```

Nekonečné animace se samy nezastaví. Bez `stop()` by běžely dál a držely v paměti zavřenou obrazovku.
