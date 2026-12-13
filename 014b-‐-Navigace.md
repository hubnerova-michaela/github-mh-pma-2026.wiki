# 014b – Navigace

Navigace je postavená na **Navigation Component** stejně jako v úkolu 013 (`MyApp013aNavigationDemo`): horní lišta (Toolbar), spodní lišta (BottomNavigationView) a boční menu (NavigationView v DrawerLayoutu). Navíc je tu předávání argumentu a navigace z kódu.

<img src="images/014-drawer.png" width="220">

---

## 1. Knihovny (`app/build.gradle.kts`)

```kotlin
implementation("androidx.navigation:navigation-fragment-ktx:2.10.2")
implementation("androidx.navigation:navigation-ui-ktx:2.10.2")
```

---

## 2. Hlavní a doplňkové obrazovky

- **Spodní lišta** (`res/menu/bottom_menu.xml`) – 3 hlavní sekce: Dnes, Kalendář, Souhrn.
- **Boční menu** (`res/menu/drawer_menu.xml`) – doplňkové obrazovky: Nastavení, O aplikaci.

`android:id` položek v menu se musí **přesně shodovat** s `android:id` fragmentů v `nav_graph.xml`. Podle toho `setupWithNavController` pozná, kterou obrazovku otevřít, bez vlastních click listenerů.

```xml
<item
    android:id="@+id/calendarFragment"
    android:title="@string/nav_calendar"
    android:icon="@android:drawable/ic_menu_month" />
```

Boční menu má navíc hlavičku (`app:headerLayout="@layout/drawer_header"`) – obyčejný layout se stromečkem a názvem aplikace.

---

## 3. Navigační mapa (`res/navigation/nav_graph.xml`)

Obsahuje všechny obrazovky. `android:label` se automaticky ukazuje jako nadpis v horní liště.

```xml
<fragment
    android:id="@+id/calendarFragment"
    android:name="com.example.myapp014achristmasapp.ui.CalendarFragment"
    android:label="@string/nav_calendar">

    <!-- Klepnutí na okénko v kalendáři otevře detail dne -->
    <action
        android:id="@+id/action_calendar_to_day"
        app:destination="@id/dayFragment" />
</fragment>

<!-- Detail dne z kalendáře: stejný fragment jako Dnes, jen dostane číslo dne -->
<fragment
    android:id="@+id/dayFragment"
    android:name="com.example.myapp014achristmasapp.ui.TodayFragment"
    android:label="@string/nav_day">

    <argument
        android:name="day"
        android:defaultValue="0"
        app:argType="integer" />
</fragment>
```

- **`<action>`** = šipka v mapě z jedné obrazovky na druhou.
- **`<argument>`** = hodnota, kterou cílová obrazovka dostane (tady číslo dne).
- **Label s argumentem:** `nav_day` je v `strings.xml` jako `{day}. prosince`. Navigation za `{day}` dosadí hodnotu argumentu, takže nadpis je např. „5. prosince“.
- **Jeden fragment, dva cíle:** `todayFragment` i `dayFragment` používají stejnou třídu `TodayFragment`. Obrazovka Dnes argument nedostane (= 0 = dnešek), detail z kalendáře ano.

---

## 4. `MainActivity.kt` – propojení

```kotlin
// Hlavní obrazovky – na nich se vlevo nahoře ukáže hamburger místo šipky zpět
appBarConfiguration = AppBarConfiguration(
    setOf(
        R.id.todayFragment,
        R.id.calendarFragment,
        R.id.summaryFragment,
        R.id.settingsFragment,
        R.id.aboutFragment
    ),
    binding.drawerLayout
)

// Propojení toolbaru, spodní lišty a bočního menu s NavControllerem
setupActionBarWithNavController(navController, appBarConfiguration)
binding.bottomNav.setupWithNavController(navController)
binding.drawerNav.setupWithNavController(navController)
```

```kotlin
// Klik na hamburger / šipku zpět v toolbaru
override fun onSupportNavigateUp(): Boolean {
    return navController.navigateUp(appBarConfiguration) || super.onSupportNavigateUp()
}
```

- Obrazovky v `setOf(...)` mají vlevo nahoře **hamburger** (otevře boční menu).
- Ostatní (detail dne, Mikulášská hra) mají **šipku zpět**.

### Edge-to-edge

Aplikace kreslí až pod systémové lišty (`enableEdgeToEdge`). Aby toolbar nezajel pod stavový řádek, nastaví se odsazení podle velikosti systémových lišt:

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(binding.main) { v, insets ->
    val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    v.setPadding(systemBars.left, systemBars.top, systemBars.right, 0)
    insets
}
```

Spodní okraj se neřeší, ten si `BottomNavigationView` odsadí sám.

---

## 5. Navigace z kódu

### S argumentem (Kalendář → detail dne)

```kotlin
findNavController().navigate(
    R.id.action_calendar_to_day,
    bundleOf(TodayFragment.ARG_DAY to day)
)
```

V `TodayFragment` se argument přečte:

```kotlin
// Z kalendáře přijde číslo dne jako argument. Na obrazovce Dnes argument není -> 0 -> dnešek
val selectedDay = arguments?.getInt(ARG_DAY) ?: 0
val day = if (selectedDay > 0) selectedDay else today
```

`ARG_DAY = "day"` je konstanta v `companion object`, aby se název argumentu nepsal na dvou místech jinak.

### Podle ID cíle (bez akce)

```kotlin
findNavController().navigate(R.id.mikulasFragment)   // karta na Mikuláše -> hra
findNavController().navigate(R.id.summaryFragment)   // vánoční karta -> Souhrn
```

Tlačítka jsou v `TodayFragment`, který slouží dvěma cílům (Dnes i detail dne). Akce by musela být u obou, přímé ID funguje z obou míst.
