# NDK Vícedílná eMonografie

Model **NDK Vícedílná eMonografie** slouží ke zpracování elektronických
publikací, které vyšly ve více svazcích. Na rozdíl od jednosvazkových
e-monografií je tento typ zpracováván ve dvou úrovních:

1\. titulní úroveň (společná metadata pro celý vícesvazek),

2\. úroveň svazků (metadata jednotlivých dílů).

Tento model odpovídá [standardům digitalizace stanoveným Národní
knihovnou ČR](https://standardy.ndk.cz/standardy-digitalizace/DMF_eborn_monografie_3.1_final.pdf) a vyžaduje specifické nastavení v katalogu, aby bylo možné
vícesvazkové záznamy správně rozpoznat a zpracovat. Uvedení údajů o
svazcích v poli MARC `245 $n` nebo `$p` nestačí - tyto hodnoty
slouží jako doplňující informace, nikoli jako určující kritérium pro
vytvoření vícesvazkového modelu. Podmínkou vytvoření víceúrovňového
popisu monografie je kombinace hodnot `"m"` (monografie) v poli
`LDR/07` a hodnota *`"a"`* (vícedílný dokument) v `LDR/19`.

## Založení objektu

### NDK Vícedílná eMonografie

U vícesvazkových e-monografií je nejprve potřeba založit titulovou úroveň, a
až poté svazky (díly).

Po přihlášení do ProArcu klikněte na horní navigační liště na **Nový objekt**:

![Nový objekt v navigační liště](./media/vicesvazkova_e_monografie/image1.png)

Zobrazí se dialogové okno, ve kterém z rozbalovací nabídky nejprve
vyberte nadřazenou titulovou úroveň, tedy model **NDK Vícedílná
eMonografie**.

![Výběr modelu NDK Vícedílná eMonografie](./media/vicesvazkova_e_monografie/image2.png){width=600}

Nový objekt můžete vytvořit buďto **Načtením metadat z katalogu**,
nebo založením prázdného objektu pomocí tlačítka **Vytvořit**. Ve druhém
případě je potřeba metadata vyplnit ručně.

!!! tip "Tip"
    Pokud je to možné, doporučujeme využít **Načtení metadat z katalogu**, které celý proces urychlí a zpřesní.

V následujícím kroku vyberte katalog, ze kterého chcete záznam
stáhnout.  
Zadejte kritérium vyhledávání (např. SYSNO, ISBN, signatura, čárový kód,
číslo ČNB, název apod.) a zadejte požadovanou hodnotu (např. konkrétní
ISBN). Potvrďte tlačítkem **Vyhledat**.

![Hledání v katalogu podle ISBN](./media/vicesvazkova_e_monografie/image3.png)

!!! tip "Tip"
    Pro co nejpřesnější výsledek doporučujeme hledat podle identifikátorů, nikoli podle názvu nebo autora.

Na ukázce níže vidíte, kolik nerelevantních výsledků může systém vrátit,
pokud použijete příliš obecné vyhledávací kritérium (v tomto případě
název).

!!! warning "Upozornění" 
    Nejednoznačný vyhledávací dotaz může výrazně ztížit nalezení správného záznamu.

![Hledání v katalogu podle názvu vrátí mnoho výsledků](./media/vicesvazkova_e_monografie/image4.png)

Výsledky vyhledávání se zobrazí v levé části obrazovky (seznam titulů),
zatímco vpravo se zobrazí podrobnosti vybraného záznamu ve formátu
MARC21. Označený záznam (který budete stahovat) je zvýrazněn šedomodře.

Pro přenos metadat do formuláře klikněte na tlačítko **Vytvořit**.
Otevře se plovoucí náhled formuláře s předvyplněnými údaji.

Poté máte dvě možnosti: **Vytvořit a přejít do objektu** - metadata se
uloží a zároveň přejdete k jejich editaci, nebo **Vytvořit** - metadata
a objekt se uloží, ale zůstáváte na aktuální obrazovce.

![Náhled formuláře nového objektu](./media/vicesvazkova_e_monografie/image5.png)

!!! tip "Tip"
    Doporučujeme zvolit Vytvořit a přejít do objektu, abyste mohli metadata ihned zkontrolovat. V případě volby Vytvořit budete muset objekt později vyhledat v hlavním rozhraní přes záložku **Hledat**.

Systém automaticky kontroluje správnost vyplněných dat. Pokud je ve
formuláři chyba, zobrazí se **červená ikona** v pravém horním rohu
panelu:

![Červená ikona upozorňuje na chybu ve formuláři](./media/vicesvazkova_e_monografie/image6.png)

Pro snadnou identifikaci chybných polí otevřete rolovací nabídku -
problematické položky budou označeny červeně (např. *Origin info*):

![Chybný element Origin info v seznamu](./media/vicesvazkova_e_monografie/image7.png)

Po kontrole údajů dokument uložte pomocí ikony **diskety**.

Povinné elementy na titulové úrovni jsou: název titulu (souborný název),
žánr s hodnotou electronic title a informace o původu předlohy
(nakladatelské údaje).

### NDK Svazek Vícedílné eMonografie

Nyní, poté co jste vytvořili nadřazenou úroveň, můžete začít připojovat
**jednotlivé svazky**.

!!! tip "Tip"
    Pro efektivní práci doporučujeme zobrazit si dokument pomocí zobrazení Strom nebo Tabulka - obě varianty umožňují přehledně sledovat strukturu vícesvazkové monografie (hlavní titul a podřízené svazky).

Pro popis vícesvazkové monografie je dobré zvolit následující rozložení
oken - v pravé části **Tabulka** či **Strom** (v ukázce níže obojí), v
němž bude znázorněna struktura celého dokumentu (tedy titul vícesvazkové
monografie a pod ním jednotlivé svazky), **Popisná metadata** a panel
**Média**, který je potřebný pro přidání plného textu (PDF, PDF/A).

Zeleně podbarvené panely značí aktivní části editačního rozhraní:

![Nastavení rozložení panelů](./media/vicesvazkova_e_monografie/image8.png)

Pro přidání prvního dílu klikněte na ikonu **Plus (+)**:

![Ikona Plus pro přidání svazku](./media/vicesvazkova_e_monografie/image9.png)  

Otevře se dialogové okno známé ze zakládání jiných modelů a objektů.
Výběr modelu je přednastaven na **NDK Svazek Vícedílné eMonografie**.

!!! tip "Tip" 
    Doporučujeme využít možnost **Načíst metadata z katalogu**, kterou najdete v levém dolním rohu dialogového okna.

![Nový objekt s modelem NDK Svazek Vícedílné eMonografie](./media/vicesvazkova_e_monografie/image10.png){width=600 .bordered}

Postup:

1.  Vyberte **katalog**, odkud chcete metadata načíst

2.  Zadejte kritérium (např. **ISBN**, **číslo ČNB**, **název**)

3.  Potvrďte tlačítkem **Vyhledat**

Zobrazí se výsledky - ideálně pouze jeden (jako na příkladu níže). V
pravé části si ověřte, že jde o správný záznam. Po kontrole klikněte na
**Vytvořit**.

![Nalezený záznam svazku v katalogu](./media/vicesvazkova_e_monografie/image11.png)

Po výběru záznamu se zobrazí plovoucí formulář. Máte dvě možnosti:
**Vytvořit a přejít do objektu** nebo **Vytvořit.** Obě varianty vás
ponechají v editačním prostředí, doporučujeme ale volbu **Vytvořit**,
protože vám umožní snáze pokračovat v přidávání dalších svazků.

Další svazek (podřízený objekt) přidáte opět kliknutím na ikonu **plus
(+)**.

![Náhled formuláře svazku](./media/vicesvazkova_e_monografie/image12.png)

Po přidání více svazků bude obrazovka vypadat přibližně takto:

![Editor s více svazky](./media/vicesvazkova_e_monografie/image13.png)

Po založení jednotlivých objektů zkontrolujte a případně upravte
metadata, zejména: číslo části (Part number) a Název části (Part name).

Zadané číslo se propíše do metadat i do zobrazení ve **Stromu** a
**Tabulce**:

![Číslo části ve formuláři, stromu a tabulce](./media/vicesvazkova_e_monografie/image14.png)

Při přidávání dalších svazků lze určit i jejich umístění (pozici) ve
struktuře. Místo zakládání je dvojí - **Na konec** nebo **Za vybraný**.

- **Na konec** - nový objekt se zařadí na konec seznamu,

- **Za vybraný** - objekt se vloží přímo za aktuálně označený řádek
  (podbarvený).

Pořadí jednotlivých svazků lze změnit přetažením myší, nebo funkcí Změna
pozice.

- Přetažením **myší** - přetáhněte objekt na požadovanou pozici. Po
  přesunutí obrazovka zešedne - pro její opětovné zaktivnění klikněte
  na ikonu diskety (**Uložit**).

![Uložení nového pořadí ikonou diskety](./media/vicesvazkova_e_monografie/image15.png){width=500}

- Funkce **Změna pozice** - najdete ji v nabídce pod třemi tečkami.

![Změna pozice v nabídce pod třemi tečkami](./media/vicesvazkova_e_monografie/image16.png)

V případě, že se rozhodnete použít funkci změny pozice, po jejím zvolení
se zobrazí dialog, kde do pole **Pozice** zadáte číslo určující pozici,
kam se má objekt přesunout (v ukázce v rozmezí 1-3, protože máme
založené 3 díly) a potvrdit kliknutím na **Přesunout**.

![Dialog Změna pozice](./media/vicesvazkova_e_monografie/image17.png){width=500}

Svazek se přesune na vybrané místo a obrazovka zašedne, je potřeba ještě
změnu uložit ikonou **diskety**. Obnovit zobrazení lze ikonou
**obousměrných šipek**, obrazovky se poté znovu zaktivní a lze
pokračovat v práci.

## Přidání plného textu (PDF)

Pomocí tlačítka **Rozložení** v pravém horním rohu obrazovky si můžete
nastavit panely, se kterými chcete pracovat. Bloky lze aktivovat nebo
deaktivovat kliknutím na jejich názvy v pravém kontrolním panelu. Zeleně
označené bloky jsou aktivní. Červeně označené bloky jsou neaktivní.

!!! warning "Upozornění"
    Pro přidání PDF musí být aktivní panel **Média**.

![Rozložení s aktivním panelem Média](./media/vicesvazkova_e_monografie/image18.png)

!!! tip "Tip"
    Doporučujeme aktivovat i některý z panelů s Popisnými metadaty, příp. MODS XML, abyste si ověřili, že přidáváte PDF k odpovídajícímu dokumentu.

Výchozí stav bez nahraného plného textu je znázorněn na obrázku -
prázdná obrazovka se žlutě podbarveným upozorněním *„Žádný digitální
obsah"*.

![Panel Média bez digitálního obsahu](./media/vicesvazkova_e_monografie/image19.png)

Pro přidání PDF je třeba na panelu Média kliknout na ikonu šipky,
pojmenované **Načíst nový digitální obsah** a následně vybrat PDF soubor
z disku počítače. Plný text **k prvnímu dílu** (vpravo je podbarvený)
nahrajete takto:

![Načtení PDF k prvnímu dílu](./media/vicesvazkova_e_monografie/image20.png)

PDF není třeba samostatně ukládat - dokument se uloží automaticky.

Pokud omylem načtete nesprávný soubor, můžete ho smazat, nahradit jiným
nebo s ním dále pracovat (např. přiblížení, generování PDF/A).

## Přidělení URN:NBN

Aby bylo možné dokument exportovat pro zveřejnění v digitální knihovně
(Kramerius), ve formátu NDK PSP nebo pro archivaci, je nutné přidělit
URN:NBN.

URN:NBN lze přidělit dvěma způsoby:

1\. Přímo v editaci objektu v úložišti - funkce se nachází v nabídce
pod ikonou se třemi tečkami:

![URN:NBN v nabídce editoru](./media/vicesvazkova_e_monografie/image21.png)

2\. V základním okně úložiště - hledání, kde je funkce umístěná na
lištách obou horizontálních podoken:

![URN:NBN na liště úložiště](./media/vicesvazkova_e_monografie/image22.png){width=500}

Po kliknutí na tlačítko **URN:NBN** pro přidělení se otevře dialogové
okno. Zde v rozbalovacím seznamu zvolte příslušného registrátora, který
je určen v konfiguraci systému ProArc.

Po úspěšné registraci obdržíte zpětnou vazbu přímo od resolveru.

![Výsledek registrace URN:NBN](./media/vicesvazkova_e_monografie/image23.png)

Identifikátor URN:NBN se automaticky zapíše do metadat jako jeden z
platných identifikátorů dokumentu.

ProArc je navíc vybaven ochranou proti duplicitní registraci. V případě,
že se pokusíte zaregistrovat dokument znovu, systém na tuto skutečnost
upozorní a další registraci neprovede.

## Export dokumentu

Jakmile má dokument přidělený identifikátor URN:NBN, je možné jej
exportovat jako balíček ve formátu NDK PSP.

Balíček NDK PSP je určen zejména pro importy do digitální knihovny
(systém Kramerius) využívající image server. V některých případech je
také předáván do Národní digitální knihovny v rámci projektů VISK nebo
pro potřeby replikace.

Export je možný:

- do lokálního adresáře,

- nebo přímo do Krameria.

Cíl exportu zvolíte v dialogovém okně výběrem z rozbalovací nabídky:

![Výběr typu exportu](./media/vicesvazkova_e_monografie/image24.png)

Pokud je to v konfiguraci instance ProArcu umožněno, můžete data odeslat
přímo do Krameria. V případě, že máte více instancí Krameria, v tomto
dialogovém okně můžete vybrat konkrétní instanci, stejně tak zvolit
licenci, pod jakou bude dokument zpřístupněn. Po nastavení všech
parametrů klikněte na **Zahájit export**. Např.:

![Export do Krameria s výběrem licence](./media/vicesvazkova_e_monografie/image25.png){width=500}

Všechny typy exportu, výběr licence a sbírky i přepis metadat popisuje stránka [Export](../obecne_postupy/export.md).
