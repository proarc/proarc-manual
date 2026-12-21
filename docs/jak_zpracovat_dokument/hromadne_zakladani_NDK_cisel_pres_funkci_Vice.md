---
status: new
---

# Hromadné zakládání NDK Čísel přes funkci Více

Funkce **Více** založí najednou celou řadu čísel periodika, například všech dvanáct čísel měsíčníku za jeden rok. Číslo i datum vydání doplní ProArc sám.

## Postup

Příklad: měsíčník z roku 1927, číslovaný od čísla 10.

1. Otevřete **ročník** a klikněte na **Vytvořit nový objekt** (ikona **+**). Jako model zvolte **NDK Číslo**.
2. Zaškrtněte **Více**. Tím se zpřístupní ostatní pole.
3. Vyberte **Frekvenci**, v příkladu `Měsíčník`.
4. Zaškrtněte **Vytvořit číslo části** a do pole **Číslo od** zapište první číslo, v příkladu `10`.
5. Zaškrtněte **Vytvořit datum** a vyplňte **Datum od** a **Datum do**. U měsíčníku a čtvrtletníku můžete v poli **Formát data** zvolit i zápis bez dne, `mm.yyyy`.
6. Klikněte na **Vytvořit**.

![](./media/import-a-vice/image11.png){width=500 .centered}

ProArc podle frekvence a období sám spočítá, kolik čísel založit:

![](./media/import-a-vice/image12.png){width=500 .centered}

Stejně jako u jednotlivých objektů můžete zvolit, zda se čísla vloží **Na konec**, nebo **Za vybraný** objekt.

## Deník, který nevychází každý den

U frekvence `Deník` vyberte v poli **Vydáno ve dne (dnech)** jen dny, kdy noviny vycházely. Ostatní dny ProArc vynechá.

![](./media/import-a-vice/image13.png){width=500 .centered}

## Neznáte data nebo číslování

- **Neznáte data nebo je vydávání nepravidelné:** zvolte frekvenci `Jiné` a do pole **Počet čísel** zapište, kolik čísel chcete založit.
- **Neznáte číslování**, například se střídají čísla a dvojčísla: nechte **Vytvořit číslo části** nezaškrtnuté. ProArc zapíše místo čísla otazník. Ten pak nahraďte v editaci jednotlivých čísel.

Chybějící číslo nebo datum poznáte v seznamu podle otazníku:

![](./media/import-a-vice/image14.png){.bordered}

## Signatura, sigla a čárový kód

Do všech zakládaných čísel můžete rovnou zapsat údaje o exempláři. Hodí se to hlavně u periodik kompletovaných z fondů více knihoven, kdy mají čísla jinou siglu než titul.

Zaškrtněte **Doplňovat signaturu**, **Doplňovat siglu** nebo **Doplňovat čárový kód** a vyplňte příslušné pole.

![](./media/import-a-vice/image15.png){.bordered}

!!! note "Poznámka"
    Aby sigla prošla kontrolou metadat, musí být v seznamu povolených sigel vaší instance. O doplnění požádejte správce.
