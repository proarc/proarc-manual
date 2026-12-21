---
status: new
---

# Akce ve Správě procesů

Co můžete s procesem dál udělat, najdete vždy v **horní liště** Správy procesů. Klikněte na řádek procesu a v liště se objeví jen ty akce, které jsou pro jeho stav dostupné.

Některé akce fungují i pro **více procesů najednou**. Označte je a akce se nabídne, pokud ji lze použít na všechny označené.

Na obrázku je označený neúspěšný export, proto se v liště nabízí **Znovu exportovat**. Tlačítko **Smazat vybrané** se zobrazí u každého označeného procesu.

![](./media/akce_ve_sprave_procesu/image1.png){.bordered}

| Akce | Kdy se nabídne | Více procesů |
|---|---|---|
| **Pokračovat** | dávka je načtená a čeká na uložení do úložiště | ne |
| **Načíst znovu** | dávka je načtená, zastavená, nebo její načtení selhalo | ne |
| **Vyřešit konflikt** | načítání narazilo na konflikt | ne |
| **Uložit znovu** | ukládání do úložiště selhalo | ne |
| **Přejít na objekt** | dávka je uložená a má nadřazený objekt | ne |
| **Znovu exportovat** | export selhal, skončil upozorněním nebo byl zastaven | ano |
| **Znovu vytvořit BagIt** | vytvoření balíčku selhalo nebo bylo zastaveno, jen u vlastních procesů | ano |
| **Opakovat zápis do katalogu** | zápis selhal nebo byl zastaven | ano |
| **Zastavit proces** | proces čeká nebo běží | ano |

!!! note "Poznámka"
    Některé akce vyžadují oprávnění, nebo jsou dostupné jen pro procesy, které jste sami spustili.

## Upozornění a chyby

ProArc rozlišuje, zda proces selhal, nebo jen skončil s upozorněním.

- **Upozornění**, např. *Export skončil upozorněním* nebo *Nahrání skončilo upozorněním*, znamená, že proces doběhl. Výsledek přesto zkontrolujte.
- **Chyba** znamená, že proces neproběhl správně. Zjistěte příčinu a proces spusťte znovu.

Podrobnosti zobrazíte ikonou v řádku procesu: u chyby červeným **i**, u upozornění žlutým trojúhelníkem.
