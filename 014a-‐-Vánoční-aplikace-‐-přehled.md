# MyApp014aChristmasApp – Adventní kalendář

Projekt: `014/MyApp014aChristmasApp` (package `com.example.myapp014achristmasapp`)

Adventní kalendář v telefonu. Každý den od 1. do 24. prosince se otevře jedno okénko. Za ním je písnička dne (Spotify / YouTube), zajímavost, video a malá výzva. Ke každému dni si jde zapsat náladu. Postup se ukládá do databáze a na konci adventu ukáže Souhrn, jaký ten advent byl.

<img src="images/014-today_closed.png" width="200"> <img src="images/014-calendar.png" width="200"> <img src="images/014-day_content.png" width="200"> <img src="images/014-summary.png" width="200">

---

## Co aplikace umí

| Obrazovka | Co dělá |
|---|---|
| **Dnes** | Dnešní okénko. Po klepnutí se dvířka otevřou (3D animace) a pod nimi se objeví obsah dne. |
| **Kalendář** | Deska s 24 okénky různých tvarů a velikostí. Barva okénka ukazuje stav: otevřené, dnešní, zmeškané, zamčené. Klepnutím na otevřené nebo zmeškané okénko se otevře detail dne. |
| **Souhrn** | Statistiky: kolik okének je otevřených, kolik výzev splněných, nejdelší série dní za sebou a přehled nálad. |
| **Nastavení** (boční menu) | Testovací režim – nasimulování libovolného dne adventu. Smazání postupu. |
| **O aplikaci** (boční menu) | Verze, popis, jak aplikace funguje, autorka a zdroje. |
| **Mikulášská hra** | Bonus k 6. prosinci – minihra „Anděl, nebo čert?“. |
| **Štědrý den** | Bonus k 24. prosinci – jiná dvířka, padající sníh a vánoční přání. |

---

## Co z předmětu aplikace používá

| Téma | Kde v aplikaci | Podobné jako v úkolu |
|---|---|---|
| Fragmenty + ViewBinding | všechny obrazovky v balíčku `ui` | 007 |
| Navigation Component (toolbar, bottom nav, drawer, nav_graph) | `MainActivity`, `nav_graph.xml`, `res/menu` | 013 |
| Předání argumentu při navigaci | Kalendář → detail dne (`day`) | – |
| DataStore (Preferences) | testovací den, nejlepší skóre ve hře | 008 |
| Room (Entity, DAO, Database, Flow) | postup v jednotlivých dnech | 009 |
| CountDownTimer | Mikulášská hra | 012 |
| ObjectAnimator / ViewPropertyAnimator | dvířka, sníh | 008 (pulzování) |
| Intent `ACTION_VIEW` | otevření Spotify / YouTube | – |
| Plurals (čeština: 1 den / 2 dny / 5 dní) | odpočet, Souhrn | – |
| Vlastní téma, styly, písmo, drawables | `themes.xml`, `res/font`, `res/drawable` | – |

---

## Struktura projektu

```
app/src/main/java/com/example/myapp014achristmasapp/
├── MainActivity.kt          – propojení navigace (toolbar, spodní lišta, boční menu)
├── data/
│   ├── AdventDay.kt         – obsah jednoho dne (data class)
│   ├── AdventContent.kt     – obsah všech 24 dní (pevně v kódu)
│   ├── AdventSettings.kt    – DataStore: klíče + výpočet dnešního dne
│   ├── DayProgress.kt       – Room Entity (postup v jednom dni)
│   ├── DayProgressDao.kt    – Room DAO (dotazy)
│   ├── AdventDatabase.kt    – Room Database
│   └── AdventDatabaseInstance.kt – singleton databáze
└── ui/
    ├── TodayFragment.kt     – Dnes i detail dne
    ├── CalendarFragment.kt  – deska s okénky
    ├── CalendarBoard.kt     – rozmístění okének na desce
    ├── SummaryFragment.kt   – statistiky
    ├── SettingsFragment.kt  – testovací režim
    ├── AboutFragment.kt     – o aplikaci
    ├── MikulasFragment.kt   – minihra
    └── Snowfall.kt          – padající sníh
```

---

## Jak aplikaci vyzkoušet mimo prosinec

Okénka se otevírají podle data v telefonu. Mimo prosinec by se nedalo nic otevřít, proto je v **Nastavení** testovací režim:

1. Boční menu (☰) → **Nastavení**
2. Zapnout **Simulovat den** a posuvníkem vybrat den (např. 24.)
3. **Uložit**

Nastavení se ukládá do DataStore, takže vydrží i po zavření aplikace. **Vymazat postup** smaže všechna otevřená okénka, výzvy i nálady (po potvrzení v dialogu).

<img src="images/014-settings.png" width="220">
