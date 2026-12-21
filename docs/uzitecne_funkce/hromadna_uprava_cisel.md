---
status: new
---

# Hromadná úprava čísel, monografií a příloh

Funkce **Hromadná úprava** umožňuje změnit vybrané údaje v popisných metadatech (MODS) u více objektů najednou. Využijete ji například když potřebujete:

- doplnit siglu a signaturu ke všem číslům ročníku, která pocházejí z fondu jiné knihovny,
- přečíslovat řadu čísel,
- opravit nakladatele nebo místo vydání u celé řady čísel,
- zapsat jiný název u čísel, která vycházela pod jiným titulem (např. dopolední a večerní vydání).

Hromadnou úpravu lze použít pro tyto typy objektů:

- **periodika:** číslo, příloha (i u e-periodik),
- **monografie:** svazek, část, příloha (i u e-monografií).

## Výběr objektů

1. V **Úložišti** otevřete nadřazený objekt, například ročník periodika.
2. Vyberte objekty, které chcete upravit. Klikněte na první objekt a s podrženou klávesou **Shift** na poslední, nebo s klávesou **Ctrl** vybírejte jednotlivě. Všechny objekty vyberete tlačítkem **Vybrat všechny objekty**.

Po výběru se v panelu s metadaty zobrazí **Hromadná úprava čísel, monografií a příloh** s počtem vybraných objektů. Panel musí být přepnutý na **M** (formulář), ne na XML.

## Úprava údajů

1. Vyplňte **jen ta pole, která chcete změnit**. Prázdná pole se neodesílají a údaje v objektech zůstanou beze změny.
2. Klikněte na ikonu **diskety** (**Uložit**).

Po uložení se zobrazí hláška *Změna byla uložena*.

![](./media/hromadna_uprava_cisel/image1.png){.bordered}

Většina polí zapíše stejnou hodnotu do všech vybraných objektů. Jinak fungují:

- **Číslo části** je počáteční hodnota řady. První vybraný objekt dostane zadané číslo, každý další o 1 vyšší.
- **Poznámka** se přidá k původním poznámkám. Stejný text se nepřidá dvakrát.
- **Místo uložení** přijme jen siglu ze seznamu povolených sigel vaší instance.

!!! warning "Upozornění"
    - Vyplněné pole **nahradí všechny původní hodnoty** daného údaje. Má-li číslo například dva nakladatele, zůstane po úpravě jen ten nový. **Název** a **Číslo části** přepíšou i alternativní název.
    - Nepoužívejte znak **&**. Text za ním se neuloží.

Hromadnou úpravou nelze údaj smazat, prázdné pole znamená „neměnit“. Údaj smažete v editaci jednotlivých objektů.

## Typické použití: periodikum kompletované z více fondů

1. Otevřete ročník.
2. Vyberte čísla, která pocházejí z fondu jiné knihovny.
3. Do pole **Místo uložení** zapište siglu této knihovny a do pole **Signatura** signaturu jejího exempláře.
4. Klikněte na **Uložit**.

Sigla a signatura se zapíšou přímo k číslům.

Pokud zakládáte nová čísla, můžete siglu, signaturu i čárový kód zapsat už při zakládání. Viz [Hromadné zakládání NDK Čísel přes funkci Více](../jak_zpracovat_dokument/hromadne_zakladani_NDK_cisel_pres_funkci_Vice.md).
