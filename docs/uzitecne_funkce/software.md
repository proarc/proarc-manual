---
status: next
---

# Software (PREMIS)

!!! info "Připravujeme"
    Funkce se testuje a návod je v přípravě. Některé kroky se ještě mohou změnit.

ProArc ke každé straně zapisuje do exportu **NDK PSP** technická metadata **PREMIS**. Popisují, jaké soubory ke straně patří, jak vznikly a jaký nástroj je vytvořil. Ve výchozím stavu je ProArc vyplní sám a jako nástroj uvede sebe.

Pokud skeny nebo ALTO vytváříte v jiném programu, můžete si připravit vlastní popis a vybrat ho při importu.

## Z čeho se popis skládá

Ke každé straně patří tři soubory: naskenovaný TIFF, archivní obraz a ALTO. U každého z nich popíšete, **jaký soubor to je** (Object), **co se udělalo** (Event) a **čím** (Agent). Všechny tři pak spojíte do jedné **Skupiny**, kterou vybíráte při importu.

![](./media/software/image2.svg){.bordered}

Každý řádek schématu je jeden soubor. Na jeho řádku musí Event i Object patřit k sobě, proto při zakládání záleží na tom, co zvolíte v poli **Výchozí metadata**.

Soubory navazují i na sebe: z TIFFu vznikne archivní obraz a z archivního obrazu ALTO. Tuto vazbu nezakládáte, je předvyplněná v záznamech Object v poli **Related Object Identifier Value**.

## Příprava skupiny

Záznamy zakládejte zleva doprava podle schématu. Potřebujete oprávnění ke správě zařízení.

U každého záznamu je postup stejný:

1. V horní liště otevřete **Zařízení a software → Software**, zvolte druh záznamu a klikněte na **Přidat**.
2. Vyplňte **Název** a podle tabulek níže zvolte **Výchozí metadata** a **Navázané objekty**. Klikněte na **Vytvořit**.
3. Otevře se formulář **PREMIS metadata**, který je už předvyplněný. Přepište jen pole uvedená v tabulce a uložte. Hodnoty ve tvaru `${{…}}` nechte, ProArc je nahradí údaji konkrétní strany.

!!! warning "Výchozí metadata jdou zvolit jen při zakládání"
    Pole **Výchozí metadata** určuje, čím se záznam předvyplní. ProArc vždy nabídne první možnost, u Eventu tedy **Digitalizaci**, i když zakládáte něco jiného. Po vytvoření už volbu změnit nejde. Když se spletete, založte záznam znovu.

V příkladech se skenuje na Plusteku, archivní obraz vytváří ProArc a OCR dělá PERO OCR.

### 1. Agent: čím se to udělalo

Založte tři. **Výchozí metadata** nechte vždy na **Výchozí agent**.

| Název | Agent Identifier Value | Agent Name |
|---|---|---|
| Plustek A300 Plus | Plustek OpticBook A300 Plus | Plustek OpticBook A300 Plus |
| ProArc | beze změny | beze změny |
| PERO OCR *verze* | PERO OCR | PERO OCR *verze* |

### 2. Event: co se udělalo

Založte tři. V metadatech nic nepřepisujte.

| Název | Výchozí metadata | Navázané objekty |
|---|---|---|
| Digitalizace – Plustek A300 Plus | **Digitalizace** | Agent Plustek A300 Plus |
| Vytvoření JP2 – ProArc | **Vytvoření obrazového souboru** | Agent ProArc |
| Vytvoření ALTO – PERO OCR *verze* | **Vytvoření XML** | Agent PERO OCR |

### 3. Object: jaký soubor vznikl

Založte tři.

| Název | Výchozí metadata | Navázané objekty | Creating Application Name a Version |
|---|---|---|---|
| TIFF – Plustek A300 Plus | **Odstraněný TIFF** | Event Digitalizace | program, který TIFF uložil naposledy, a jeho verze |
| JP2 – ProArc | **Archivní obrazový soubor** | Event Vytvoření JP2 | beze změny |
| ALTO – PERO OCR *verze* | **ALTO XML** | Event Vytvoření ALTO | PERO OCR a jeho verze |

*Odstraněný TIFF* je soubor, který do ProArcu importujete. Jmenuje se tak proto, že se do balíčku NDK PSP neukládá. Pokud skeny před importem upravujete, například v programu LIMB, uveďte jako **Creating Application** tento program. Když je neupravujete, uveďte skenovací program.

### 4. Skupina: co se vybírá při importu

Založte jednu a v poli **Navázané objekty** zaškrtněte všechny tři záznamy Object. Pojmenujte ji podle skeneru a programu na OCR, například *Plustek A300 Plus + PERO OCR verze*, ať při importu hned poznáte, kterou vybrat.

![](./media/software/image1.png){.bordered}

### Kontrola výsledku

U skupiny klikněte na ikonu oka (**Náhled kompletních metadat**). Mají v ní být tři různé události: `digitization_001`, `MC_creation_001` a `XML_creation_001`.

| Co je špatně | Co s tím |
|---|---|
| Některá událost se opakuje. | U Eventu jsou špatně zvolená **Výchozí metadata**. Založte ho znovu. |
| Některá událost chybí. | Doplňte do skupiny chybějící Object. ProArc sám nic nedoplní. |
| Místo vašeho programu je uvedený ProArc. | Přepište název a verzi i v části **PREMIS metadata**. Pole **Název** slouží jen k orientaci v ProArcu. |

### Nový skener nebo nová verze programu

Staré záznamy neupravujte, změna by se zapsala i ke stranám, které vznikly dřív. Založte nové a zbývající použijte znovu:

| Co se změnilo | Co založit |
|---|---|
| Skener | Agent, Event Digitalizace, Object Odstraněný TIFF a Skupina |
| Program na OCR nebo jeho verze | Agent, Event Vytvoření ALTO, Object ALTO a Skupina |

## Použití

**Při importu:** v poli **Software** vyberte skupinu. Zapíše se ke všem stranám importní dávky a PREMIS se podle ní vytvoří sám, nic dalšího není potřeba. Když necháte **Bez softwaru**, ProArc vytvoří popis sám jako dosud. Pole **Zařízení** vyplňujte dál, podle něj se zapisují technické údaje o skeneru (MIX).

![](./media/software/image3.png){.bordered}

**U hotových stran:** otevřete **Administrativní a technická metadata**, vyberte skupinu v poli **Software** a uložte. Jde to i hromadně pro více stran.

!!! warning "Strany s uloženým PREMIS"
    Pokud už má strana PREMIS uložený, změna softwaru se v exportu sama neprojeví. Po uložení klikněte na **Přegenerovat PREMIS**. Přepíšou se tím i ruční úpravy.

## Úprava a smazání

Záznam, který je navázaný na jiný záznam nebo použitý u stran, smazat nejde. Úprava záznamu se projeví při dalším exportu u všech stran, které ho používají a nemají PREMIS uložený.
