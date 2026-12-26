---
name: hud-android-dev
description: Rozwija, buduje i testuje aplikację Android AGY HUD (Z:\agy-hud) opartą na Kotlinie, Jetpack Compose, danych wysokościowych NASA SRTM (.hgt) oraz silniku GraphHopper offline.
---

# Rozwój i Budowanie `agy-hud`

Stosuj tę procedurę podczas pracy nad projektem [Z:/agy-hud](file:///Z:/agy-hud).

## Krok 1: Weryfikacja Stanu
1. Przeczytaj [GEMINI.md](file:///Z:/agy-hud/GEMINI.md) oraz [APP_STATE.md](file:///Z:/agy-hud/APP_STATE.md).
2. Sprawdź główne komponenty w `Z:\agy-hud\app\src\main\kotlin\com\offlinehud\app\`.

## Krok 2: Kompilacja i Testowanie
1. Budowanie projektu na serwerze wykonuj przez SSH:
   `ssh ubuntu-server-cable "cd /home/chips/repo/agy-apps/agy-hud && ./gradlew assembleDebug"`
2. Przy zmianach w kompilatorze map sprawdź katalog `Z:\agy-hud\map-compiler\`.
