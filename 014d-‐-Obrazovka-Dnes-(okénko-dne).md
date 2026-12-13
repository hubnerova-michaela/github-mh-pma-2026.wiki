# 014d – Obrazovka Dnes (okénko dne)

Soubory: `ui/TodayFragment.kt`, `res/layout/fragment_today.xml`

Stejný fragment slouží jako obrazovka **Dnes** i jako **detail dne** z kalendáře (viz [014b ‐ Navigace](014b-‐-Navigace)).

<img src="images/014-today_closed.png" width="220"> <img src="images/014-day_content.png" width="220">

---

## 1. Průběh načtení

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    val today = AdventSettings.getToday(requireContext())

    val selectedDay = arguments?.getInt(ARG_DAY) ?: 0
    val day = if (selectedDay > 0) selectedDay else today

    when {
        day == 0 -> showMessage(R.string.today_not_started_title, R.string.today_not_started_text)
        day > 24 -> showMessage(R.string.today_after_title, R.string.today_after_text)
        else -> {
            progress = dao.getDay(day) ?: DayProgress(day = day)
            showDay(day, isToday = day == today)
        }
    }
}
```

1. Zjistí se dnešní den (DataStore – může být nasimulovaný).
2. Pokud přišel argument z kalendáře, ukáže se ten den.
3. Mimo advent se ukáže jen hláška, jinak se z Room načte postup a zobrazí okénko.

---

## 2. Deska s dvířky (XML)

Deska je `FrameLayout` se dvěma vrstvami přes sebe:

1. **Co je za dvířky** – `TextView` s 🎁 (na Štědrý den 🎄).
2. **Dvířka** – `LinearLayout` s číslem dne, je nahoře a zakrývá dárek.

```xml
<LinearLayout
    android:id="@+id/layoutDoor"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/bg_door"
    android:transformPivotX="0dp"
    android:transformPivotY="124dp"
    ... >
```

- **`transformPivotX/Y`** = bod, kolem kterého se view otáčí. `0dp` je levý okraj (tam jsou „panty“), `124dp` je svisle uprostřed (výška dvířek 248dp / 2).
- Deska i stránka mají `clipChildren="false"` a `clipToPadding="false"`, takže otevřená dvířka smí přesahovat přes okraj desky.

---

## 3. Animace otevření

```kotlin
private fun openDoor(hasContent: Boolean) {
    val door = binding.layoutDoor
    door.isClickable = false

    // Otevření uložíme hned, i kdyby uživatel z obrazovky odešel uprostřed animace
    saveProgress(progress.copy(opened = true))

    door.animate()
        .rotationY(75f)
        .setDuration(900)
        .setInterpolator(DecelerateInterpolator())
        .withEndAction { revealContent(hasContent, animate = true) }
        .start()
}
```

- **`rotationY(75f)`** = otočení kolem svislé osy o 75° (dvířka zůstanou pootevřená). Kladný úhel = pravý okraj jde směrem k nám.
- **`DecelerateInterpolator`** = na začátku rychle, na konci zpomalí (jako skutečná dvířka).
- **`withEndAction`** = obsah se ukáže až po dokončení animace.
- **`cameraDistance`** – bez většího „odstupu kamery“ by se dvířka při 3D otočení moc deformovala:

```kotlin
binding.layoutDoor.cameraDistance = 8000 * resources.displayMetrics.density
```

Když je okénko otevřené už z dřívějška, animace se přeskočí a dvířka se rovnou nastaví na `rotationY = 75f`.

### Zrušení animace

```kotlin
override fun onDestroyView() {
    binding.layoutDoor.animate().cancel()
    ...
    _binding = null
}
```

Kdyby uživatel odešel uprostřed animace, `withEndAction` by se spustil až potom a sáhl na `binding`, který už je `null` → pád aplikace. `cancel()` tomu zabrání.

### Plynulé zobrazení obsahu

```kotlin
private fun revealView(view: View, animate: Boolean) {
    view.visibility = View.VISIBLE

    if (animate) {
        view.alpha = 0f
        view.translationY = 60f
        view.animate()
            .alpha(1f)
            .translationY(0f)
            .setDuration(500)
            .start()
    }
}
```

Karty se zprůhledna vysunou zespodu. Stejná funkce se používá pro obsah dne i pro bonusové karty (Mikuláš, Štědrý den).

---

## 4. Obsah dne

### Odkazy na Spotify, YouTube a video

```kotlin
binding.btnSpotify.setOnClickListener { openSpotify(content.spotifyUrl) }
binding.btnYoutube.setOnClickListener { openLink(content.youtubeUrl) }
binding.btnVideo.setOnClickListener { openLink(content.videoUrl) }
```

```kotlin
private fun openLink(url: String) {
    try {
        startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url)))
    } catch (e: ActivityNotFoundException) {
        Toast.makeText(requireContext(), R.string.today_link_error, Toast.LENGTH_SHORT).show()
    }
}
```

- **`ACTION_VIEW`** = „zobraz tohle“. Android sám vybere aplikaci, která odkaz umí otevřít: Spotify, YouTube, jinak prohlížeč.
- **`try/catch`** – kdyby v telefonu nebyla žádná vhodná aplikace, místo pádu se ukáže Toast.
- Dvě tlačítka vedle sebe mají `layout_width="0dp"` a `layout_weight="1"` → každé zabere polovinu řádku.

### Spotify – odkaz `spotify:track:`

Aplikace Spotify na některých zařízeních odkaz `https://open.spotify.com/track/...` jen otevře a písničku nenajde (zůstane černá obrazovka nebo domovská stránka). Proto má Spotify vlastní funkci:

```kotlin
private fun openSpotify(url: String) {
    val trackId = url.substringAfter("/track/").substringBefore("?")
    try {
        startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("spotify:track:$trackId")))
    } catch (e: ActivityNotFoundException) {
        // Spotify není nainstalované, otevře se webová verze
        openLink(url)
    }
}
```

- V `AdventContent` zůstávají běžné webové odkazy, funkce si z nich jen vytáhne ID písničky.
- **`substringAfter` / `substringBefore`** – vezme část textu mezi `/track/` a `?`, např. `4Z4mtsEziebLtaJbOc7efX`.
- **`spotify:track:ID`** – vlastní formát odkazu Spotify, ten aplikace otevře rovnou na dané písničce.
- Když Spotify v telefonu není, Android nenajde aplikaci pro `spotify:` → `ActivityNotFoundException` → otevře se původní webový odkaz v prohlížeči.

### Výzva dne (checkbox)

```kotlin
// Výzva: nejdřív nastavíme uložený stav, až potom listener (jinak by se hned uložilo)
binding.cbChallenge.text = content.challenge
binding.cbChallenge.isChecked = progress.challengeDone
binding.cbChallenge.setOnCheckedChangeListener { _, isChecked ->
    saveProgress(progress.copy(challengeDone = isChecked))
}
```

Pořadí je důležité: kdyby listener byl nastavený dřív, samotné `isChecked = ...` při načtení by ho spustilo a zbytečně uložilo.

### Nálada dne (ChipGroup)

V XML je `ChipGroup` s `app:singleSelection="true"` a 5 čipy s emoji (🤩 😊 😐 😴 😢) – vybrat jde jen jeden.

```kotlin
// Najdeme čip, jehož emoji je uložené v databázi, a označíme ho
val savedChip = binding.chipGroupMood.children
    .map { it as Chip }
    .find { it.text.toString() == progress.mood }
savedChip?.isChecked = true

binding.chipGroupMood.setOnCheckedStateChangeListener { group, checkedIds ->
    val mood = if (checkedIds.isEmpty()) {
        ""
    } else {
        group.findViewById<Chip>(checkedIds[0]).text.toString()
    }
    saveProgress(progress.copy(mood = mood))
}
```

Do databáze se ukládá přímo emoji (text). Kalendář ho pak ukáže na otevřeném okénku.

---

## 5. Odpočet a české množné číslo

```kotlin
else -> resources.getQuantityString(R.plurals.today_days_left, daysLeft, daysLeft)
```

```xml
<plurals name="today_days_left">
    <item quantity="one">Do Štědrého dne zbývá %d den</item>
    <item quantity="few">Do Štědrého dne zbývají %d dny</item>
    <item quantity="many">Do Štědrého dne zbývá %d dne</item>
    <item quantity="other">Do Štědrého dne zbývá %d dní</item>
</plurals>
```

Čeština má podle čísla různé tvary (1 den, 2 dny, 5 dní). `getQuantityString` vybere správný podle jazyka telefonu. První číslo vybírá tvar, druhé se dosadí za `%d`.

> Pozor: emulátor má většinou angličtinu. Angličtina zná jen `one` a `other`, takže tam se ukáže „zbývá 2 dní“. V češtině je to správně.
