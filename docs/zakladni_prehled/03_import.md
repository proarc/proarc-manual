# Import a Správa procesů 

!!! note "Videonávod"
    <iframe 
    width="640" 
    height="360" 
    src="https://drive.google.com/file/d/1GiIMGIDqA6io6xsR6GEl8z3tVP83Geqv/preview"
    allow="autoplay; encrypted-media" 
    frameborder="0" 
    allowfullscreen>
    </iframe>
    
---

Každý uživatel má v ProArcu přiřazeny pracovní adresáře. O jejich
namapování informuje uživatele systémový administrátor.

Importní rozhraní vypadá následovně:

![](./media/03_import/image1.png)

V poli **Profil** můžete zvolit profil
podle typu modelu. Pro textové dokumenty v NDK modelech se nejčastěji
využívá profil **Default**.

**Priorita** je ve výchozím stavu nastavena na **Střední**. Zvolíte-li
vyšší prioritu, bude se dávka ve frontě zpracovávat dříve než ostatní.
Jinak se zařadí na konec fronty.

V poli **Zařízení** lze vybrat přístroj, na kterém byla data připravena
(typicky skener). Výběr zařízení je pro většinu modelů povinný.
Tlačítko **Načíst** se aktivuje až po jeho zvolení.

V poli **Software** můžete vybrat popis programů, kterými data vznikla,
viz [Software (PREMIS)](../uzitecne_funkce/software.md).

Funkce **Generovat index stránek** je ve výchozím stavu zapnutá.
Zajišťuje automatické přiřazení indexů stránkám již během načítání.

Funkce **Generovat typ strany normální** je ve výchozím stavu zapnutá. Všem importovaným stranám nastaví typ *normální*. Když ji vypnete, typ strany zůstane prázdný a doplníte ho později.

!!! note "Prázdný typ strany"
    ProArc prázdný typ strany sám nedoplňuje. U **NDK strany** a **STT strany** je typ povinný, prázdný je označený červeně a před exportem ho musíte vyplnit. Můžete si tak nechat nevyřešené strany na později. Více stranám najednou typ vymažete v hromadné úpravě stran.

Ikona šipky ![](./media/03_import/image2.png) slouží k opětovnému načtení
dávky, např. v případě vadného souboru. Před novým načtením ProArc
automaticky smaže pomocné soubory, které při předchozím importu
vytvořil.

Aktuální stav importu můžete sledovat ve **Správě procesů**. V případě
souběžného spuštění více dávek budete automaticky přesměrováni do
**Správy importních procesů**, kde si můžete **Zobrazit frontu
načítání**.

V tabulkovém zobrazení uvidíte průběh importu jednotlivých dávek.  
Aktuální stav lze ručně aktualizovat pomocí tlačítka **Obnovit**.

Jakmile je načítání dokončeno, daný proces zmizí z aktuálního
zobrazení.  
Je proto nutné kliknout na možnost **Zpět na seznam všech procesů**.

![](./media/03_import/image3.png)

Ve Správě procesů můžete vyfiltrovat a zobrazit i jiný stav (např.
Načítání, Načteno, Exportováno atd. atd.) nebo využít filtrování podle
jiných parametrů.

Co můžete s procesem dál udělat, popisuje stránka [Akce ve Správě procesů](../uzitecne_funkce/akce_ve_sprave_procesu.md).
