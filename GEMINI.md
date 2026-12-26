# Zasady Projektu `agy-hud` (Mobilna Aplikacja HUD Offline)

* **Ścieżka projektu:** [Z:/agy-hud](file:///Z:/agy-hud) (`/home/chips/repo/agy-apps/agy-hud`)
* **Stan aplikacji i szczegóły techniczne:** [APP_STATE.md](file:///Z:/agy-hud/APP_STATE.md)

---

## 1. Koncepcja i Główne Funkcje
Aplikacja mobilna Android (Kotlin + Jetpack Compose) pełniąca rolę samochodowego wyświetlacza przeziernego (HUD), działająca w 100% offline:
1. **Prędkościomierz HUD**: Wyświetla bieżącą prędkość z GPS z opcją symetrycznego odbicia lustrzanego na szybę (*Windshield HUD Mirroring*).
2. **Wysokościomierz SRTM**: Parsuje lokalne pliki binarne terenu NASA SRTM (`.hgt`) z `filesDir/srtm/` do natychmiastowego wyznaczania wysokości n.p.m. bez internetu.
3. **Map Matching / Speed Limits**: Używa osadzonej biblioteki **GraphHopper** (`com.graphhopper:graphhopper-core:8.0`) i lokalnego grafu dróg (`filesDir/graphhopper/`) do odczytywania tagu `maxspeed`.
4. **Wizualne Ostrzeżenia i Histereza**:
   - Pulsująca czerwona obwódka przy przekroczeniu limitu prędkości (`+10 km/h` bufor).
   - Podtrzymanie ostatniego znanego znaku limitu przez `5 sekund` (histereza) przy chwilowej utracie sygnału.
   - Tryb symulatora jazdy (*Demo Drive*) do testowania UI offline.

---

## 2. Wytyczne Technologiczne i Struktura Katalogów
* **Środowisko:** Android Native (Kotlin + Jetpack Compose, `compileSdk 35` / `minSdk 26`).
* **Kluczowe pliki kodu:**
  * [MainActivity.kt](file:///Z:/agy-hud/app/src/main/kotlin/com/offlinehud/app/MainActivity.kt) – interfejs graficzny i pętla logiki.
  * [SrtmElevationProvider.kt](file:///Z:/agy-hud/app/src/main/kotlin/com/offlinehud/app/SrtmElevationProvider.kt) – odczyt wysokości z NASA SRTM.
  * [MapMatchingEngine.kt](file:///Z:/agy-hud/app/src/main/kotlin/com/offlinehud/app/MapMatchingEngine.kt) – silnik GraphHopper.
  * [libs.versions.toml](file:///Z:/agy-hud/gradle/libs.versions.toml) – wersjonowanie zależności.
