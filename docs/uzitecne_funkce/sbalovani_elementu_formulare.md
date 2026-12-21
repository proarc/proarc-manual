---
status: new
---
# Sbalování a rozbalování elementů ve formuláři

Formulář pro popisná metadata (MODS) může být u některých modelů, typicky u **eČlánku**, velmi dlouhý. Abyste se ve formuláři lépe orientovali, můžete jeho části sbalit. Sbalený element zabírá jen jeden řádek se svým názvem, údaje v něm zůstávají beze změny.

Rozbalení formuláře můžete ovlivnit dvěma způsoby:

- **ručně ve formuláři** - sbalíte jeden výskyt elementu, nebo všechny výskyty téhož elementu najednou,
- **v Profilu** - nastavíte, u kterých modelů se má formulář otevírat celý rozbalený.

## Sbalení elementu ve formuláři

V záhlaví každého elementu (např. **Klíčová slova**, **Autor**, **Související dokument / relatedItem**) jsou vlevo od názvu dvě tlačítka:

| Tlačítko | Co udělá |
|---|---|
| jednoduchá šipka nahoru / dolů (**Sbalit** / **Rozbalit**) | sbalí nebo rozbalí jen tento jeden výskyt elementu |
| dvojitá šipka nahoru / dolů | sbalí nebo rozbalí **všechny výskyty téhož elementu**, například všechna klíčová slova nebo všechny autory najednou |

![](./media/sbalovani_elementu_formulare/image1.png){.bordered}

### Příklad: sbalení všech klíčových slov u eČlánku

1. Otevřete eČlánek v editoru.
2. U kteréhokoli klíčového slova klikněte na **dvojitou šipku nahoru**.
3. Všechna klíčová slova se sbalí. Rozbalíte je **dvojitou šipkou dolů**.

Stejně můžete najednou sbalit všechny autory nebo všechny související dokumenty (relatedItem).

!!! note "Poznámka"
    Ruční sbalení platí jen pro právě otevřený záznam. Po otevření jiného objektu se formulář zobrazí znovu podle nastavení v Profilu.

!!! note "Poznámka"
    Pokud přidáte další klíčové slovo, nové i předchozí klíčové slovo se rozbalí, abyste je mohli rovnou vyplnit.

## Nastavení rozbalení formuláře v Profilu

1. V horní liště klikněte na **Profil**.
2. U položky **Rozbalení formuláře** klikněte na **Upravit**.
3. V dialogu zaškrtněte modely, u kterých se má formulář otevírat **celý rozbalený**.
4. Přepínačem **relatedItem** nastavte, zda se mají rozbalovat související dokumenty (relatedItem) i u modelů, které zaškrtnuté nemáte.
5. Klikněte na **Uložit**. Nastavení se uloží rovnou, další tlačítko Uložit v Profilu nepotřebujete.

![](./media/sbalovani_elementu_formulare/image2.png){.bordered}

Jak se formulář otevře:

| Model zaškrtnutý | Přepínač relatedItem | Formulář |
|---|---|---|
| ano | zapnutý i vypnutý | rozbalené jsou **všechny elementy**, včetně relatedItem a klíčových slov |
| ne | zapnutý | relatedItem jsou rozbalené, ostatní elementy podle výchozího zobrazení |
| ne | vypnutý | výchozí zobrazení: vyplněné elementy jsou rozbalené, prázdné nepovinné elementy jsou sbalené |

!!! warning "Upozornění"
    Přepínač **relatedItem** umí související dokumenty jen **přidat** k rozbaleným elementům. U zaškrtnutého modelu je **nesbalí**. Pokud chcete mít eČlánek rozbalený, ale relatedItem nebo klíčová slova sbalené, sbalte je ručně dvojitou šipkou.
