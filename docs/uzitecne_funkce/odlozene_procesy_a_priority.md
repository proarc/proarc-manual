---
status: new
---

# Odložené procesy a priority

Náročné procesy lze spustit mimo pracovní dobu a určit jim pořadí ve frontě. Volby **Odložený proces** a **Priorita** najdete v dialogu importu a exportu. Hromadné mazání má jen **Odložený proces**.

## Odložený proces

Proces se zařadí do fronty, ale spustí se až v nočním okně, ve výchozím nastavení **18:00–06:00**. Čas okna určuje správce v konfiguraci (`batch.scheduler.startTime`, `batch.scheduler.endTime`).

- Zadáte-li odložený proces přímo v nočním okně, spustí se hned.
- Okno platí jen pro start. Proces, který ráno ještě běží, se nezastaví.
- Ve **Správě procesů** je odložený proces vidět hned po zadání a čeká na spuštění.

## Priorita

Pět stupňů: **Nejvyšší**, **Vysoká**, **Střední** (výchozí), **Nízká**, **Nejnižší**.

Pořadí ve frontě:

1. V pracovní době jdou neodložené procesy vždy před odloženými.
2. Pak rozhoduje priorita.
3. Při stejné prioritě jde dřív starší proces.

Import, export a interní procesy (např. mazání) mají každý svou frontu. Priorita importu tedy neovlivní pořadí exportů.

Ve **Správě procesů** lze filtrovat podle priority. Změnit ji u zadaného procesu nelze.
