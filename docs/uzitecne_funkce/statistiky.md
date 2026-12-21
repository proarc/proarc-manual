---
status: new
---

# Statistiky

Statistiky ukazují, kolik objektů v ProArcu vzniklo, kolik se jich exportovalo a kdo na nich pracoval. Fungují i bez modulu workflow. Otevřete je v horní liště tlačítkem **Statistiky**.

## Přehled

![](./media/statistiky/image1.png){.bordered}

| Náhled | Co ukazuje |
|---|---|
| **Založené objekty** | kolik objektů kdo založil |
| **Exportované objekty** | kolik stran bylo exportováno do NDK PSP |
| **Exportované články a DOI** | kolik článků bylo exportováno do Crossref |
| **Aktivní objekty podle modelu** | kolik objektů je teď v ProArcu |
| **Využití úložiště** | kolik místa je na discích obsazeno |

Náhledy založených a exportovaných objektů a článků počítají od **1. ledna letošního roku** do dneška. Podrobnosti otevřete kliknutím na náhled. Které náhledy chcete vidět, nastavíte ikonou **ozubeného kola** vpravo nahoře.

![](./media/statistiky/image2.png){.bordered}

## Podrobné statistiky

1. Klikněte na náhled.
2. Nastavte filtry, např. **Datum od**, **Datum do**, uživatele nebo model. Prázdný filtr zahrne všechny hodnoty.
3. Klikněte na **Zobrazit počet**.
4. Výsledek stáhnete tlačítkem **Stáhnout CSV**.

![](./media/statistiky/image3.png){.bordered}

Volba **Zohlednit moji organizaci** omezí počty na vaši organizaci. Jinak zahrnují všechny.

### Založené objekty

Každý objekt se počítá jednou podle toho, kdo a kdy ho vložil. Pozdější úpravy ani exporty počet nezvyšují. Zahrnuty jsou i objekty, které byly později smazány.

### Exportované objekty

Filtrovat můžete podle uživatele, modelu, druhu exportu, zařízení, softwaru a sigly. Výsledek zobrazíte jako **Graf**, nebo jako **Tabulku** s jednotlivými balíčky.

U grafu zvolíte, zda má počítat **Strany**, **Ostatní objekty**, nebo **Vše dohromady**. Graf může být **Koláčový**, nebo **Sloupcový**, u sloupcového nastavíte osu na absolutní počty, nebo procenta.

!!! warning "Předvyplněný druh exportu"
    Ve filtru **Druh exportu** je předem vybraný jen export NDK PSP. Chcete-li započítat i ostatní exporty, např. do Krameria, výběr upravte nebo zrušte. U článků je takto předvyplněný export Crossref.

!!! warning "Opakované exporty"
    Při zapnuté volbě **Pouze unikátní exportované objekty** se každý objekt počítá jednou, podle posledního exportu. Když ji vypnete, započítá se každý export zvlášť.

### Exportované články a DOI

Tabulka vypisuje jednotlivé články s datem exportu a DOI. Tlačítko **CSV zobrazené stránky** stáhne jen řádky, které právě vidíte.

### Aktivní a deaktivované objekty

Přepínačem zvolíte **Aktivní**, nebo **Deaktivované** objekty. Kliknutím na výseč grafu nebo na model v tabulce ho z grafu skryjete.

### Využití úložiště

Ukazuje velikost dat ProArcu a obsazené a volné místo na jednotlivých discích. V části **Historické využití** vyberete disk a období (po dnech, týdnech nebo měsících) a zobrazíte buď obsazenost, nebo přírůstky.

Když se místo čísel objeví *Měření není k dispozici*, správce ještě nenastavil měření. Postup je v [technické dokumentaci](https://github.com/proarc/proarc/wiki/Vyu%C5%BEit%C3%AD-disk%C5%AF-serveru).

## Proč počty nemusí sedět

- Statistiky exportů a založených objektů vycházejí ze záznamů v logu. **Starší záznamy mohou být neúplné**, starší exporty článků mohou chybět úplně.
- U exportů vás ProArc na záznamy s chybějícími počty upozorní.

!!! note "Pro správce"
    Chybějící model a organizaci ve starších záznamech doplníte v nabídce **⋮** vedle **Administrace** volbou **Doplnit metadata loggingCore**. Vyžaduje oprávnění správce systému.
