# 014g – Vzhled aplikace

Aplikace má jeden tmavý „papírový“ vzhled: tmavě jedlové pozadí, červená deska kalendáře a pastelová okénka.

Soubory: `res/values/colors.xml`, `res/values/themes.xml`, `res/font/`, `res/drawable/`

---

## 1. Barvy (`colors.xml`)

| Název | Barva | Kde |
|---|---|---|
| `pine_night` | #123326 | pozadí obrazovek |
| `pine_deep` | #0D271D | horní a spodní lišta |
| `pine_dark` | #173528 | karty, dialogy |
| `pine` | #2F6B4F | otevřená okénka, vybraná položka v menu |
| `berry` | #B5313A | deska kalendáře, hlavička menu, ikona |
| `cream` / `mint` / `blush` | #F6EBDD / #CFE8DC / #F6CAD3 | zamčená okénka |
| `gold` | #F2C14E | tlačítka, nadpisy, dnešní okénko |

---

## 2. Téma (`themes.xml`)

```xml
<!-- Aplikace má jen jeden (tmavý) vzhled, proto Dark místo DayNight -->
<style name="Base.Theme.MyApp014aChristmasApp" parent="Theme.Material3.Dark.NoActionBar">
    <item name="colorPrimary">@color/gold</item>
    <item name="colorOnPrimary">@color/gold_dark</item>
    <item name="colorSurface">@color/pine_night</item>
    <item name="colorOnSurface">@color/cream</item>
    <item name="colorSurfaceContainer">@color/pine_deep</item>
    <item name="colorSurfaceContainerHigh">@color/pine_dark</item>
    <item name="android:fontFamily">@font/baloo2</item>
    ...
</style>
```

- **Barvy se nastavují v tématu, ne u každého prvku.** Material komponenty (tlačítka, přepínač, spodní lišta, dialog) si je vezmou samy. Např. `colorPrimary` = zlatá tlačítka, `colorSurfaceContainerHigh` = pozadí dialogu.
- **`NoActionBar`** – horní lišta je vlastní `MaterialToolbar` v layoutu (kvůli navigaci).
- **`android:fontFamily`** v tématu = písmo Baloo 2 pro všechny texty v aplikaci.

---

## 3. Vlastní styly

Opakující se nastavení jsou ve stylech, aby nebyla v XML pořád dokola:

```xml
<!-- Karta s obsahem okénka -->
<style name="Widget.Advent.ContentCard" parent="Widget.Material3.CardView.Filled">
    <item name="cardBackgroundColor">@color/pine_dark</item>
    <item name="cardCornerRadius">20dp</item>
    <item name="contentPadding">20dp</item>
</style>
```

Použití: `style="@style/Widget.Advent.ContentCard"`. Další styly: `MoodChip` (čipy s náladou), `SummaryProgress` (ukazatel v Souhrnu), `CardLabel` (malé nadpisy na kartách), `Toolbar` a `NavLabel` (písmo v lištách).

> **Pozor na tečku v názvu stylu:** `Widget.Advent.MoodCount` by automaticky dědil ze stylu `Widget.Advent`, který neexistuje → chyba při sestavení. Proto má `parent=""` (nedědí z ničeho).

---

## 4. Písmo Baloo 2 (`res/font/`)

```xml
<font-family xmlns:android="http://schemas.android.com/apk/res/android">
    <font android:font="@font/baloo2_regular" android:fontStyle="normal" android:fontWeight="400" />
    <font android:font="@font/baloo2_bold" android:fontStyle="normal" android:fontWeight="700" />
</font-family>
```

Rodina písma spojuje dva soubory. Android si podle `textStyle="bold"` sám vybere tučný soubor. Licence: SIL Open Font License (zdroj v `ZDROJE.txt` a na obrazovce O aplikaci).

---

## 5. Drawables

### Tvary v XML (`<shape>`)

```xml
<!-- Dvířka dnešního okénka: zlatá s krémovým okrajem -->
<shape android:shape="rectangle">
    <solid android:color="@color/gold" />
    <corners android:radius="20dp" />
    <stroke android:width="4dp" android:color="@color/cream" />
</shape>
```

`bg_board` (deska), `bg_door` a `bg_door_christmas` (dvířka), `bg_window_inside` (vnitřek okénka), `bg_game_cell` (políčko hry). Okénka v kalendáři mají tvar z kódu (`GradientDrawable`, viz [014e ‐ Kalendář a Souhrn](014e-‐-Kalendář-a-Souhrn)).

### Sněhový okraj pod horní lištou (`snow_edge.xml`)

Vektorový obrázek: pruh sněhu, ze kterého visí různě velké půlkruhy.

```xml
<vector android:width="360dp" android:height="16dp"
    android:viewportWidth="360" android:viewportHeight="16">
    <!-- pruh sněhu -->
    <path android:fillColor="@color/cream" android:pathData="M0,0 H360 V6 H0 Z" />
    <!-- půlkruhy -->
    <path android:fillColor="@color/cream" android:pathData="M2.0,6 a7,7 0 1,0 14,0 a7,7 0 1,0 -14,0 Z ..." />
</vector>
```

- **`pathData`** = příkazy pro kreslení: `M` přesun, `H`/`V` čára vodorovně/svisle, `a` oblouk, `Z` uzavření tvaru. Kruh = dva půlkruhové oblouky.
- **`viewport`** = souřadnice uvnitř obrázku (360 × 16), `width/height` = výchozí velikost.
- Pruh a kruhy jsou ve **dvou samostatných `path`**. V jedné cestě by se kreslily opačným směrem a v místě překryvu by se vyrušily (kruhy by byly prázdné).

V `activity_main.xml`:

```xml
<ImageView
    android:layout_width="match_parent"
    android:layout_height="14dp"
    android:background="@color/pine_night"
    android:importantForAccessibility="no"
    android:scaleType="fitXY"
    android:src="@drawable/snow_edge" />
```

- **`fitXY`** = roztáhne obrázek na celou šířku telefonu.
- **`importantForAccessibility="no"`** = jen dekorace, čtečka obrazovky ji přeskočí.

### Ikona aplikace

Adaptivní ikona (`mipmap-anydpi/ic_launcher.xml`) má dvě vrstvy:

- **pozadí** `ic_launcher_background.xml` – červená plocha,
- **popředí** `ic_launcher_foreground.xml` – stromeček se zlatou hvězdou (vektor z trojúhelníků a koleček).

Systém ikonu ořízne do kruhu, čtverce apod., viditelný je jen střed (cca 66 × 66 ze 108 × 108), proto je stromeček uprostřed.

---

## 6. Hlavička bočního menu

`drawer_header.xml` – červený pruh se stromečkem a názvem aplikace, připojený přes `app:headerLayout`. Má `fitsSystemWindows="true"`, aby nezajel pod stavový řádek (aplikace kreslí edge-to-edge).
