---
status: new
---

# Nové funkce v ProArcu 2026

Přehled funkcí, které v ProArcu přibyly v roce 2026 díky projektu podpořenému z programu **VISK&nbsp;1** Ministerstva kultury ČR, a dalších změn vydaných během roku. U funkcí s vlastní stránkou najdete odkaz na podrobný postup.

[![Ministerstvo kultury](../images/logo-mk-barevne.png){ width=139 height=80 }](https://www.mk.gov.cz){ .logo .logo--barevne target=_blank rel=noopener }

!!! info "Kde funkce najdete"
    Stránka popisuje **ProArc 5.1.8** a **ProArc Klient 2.5.10**.

    [:simple-github: Vydání jádra](https://github.com/proarc/proarc/releases) · [:simple-github: Vydání klienta](https://github.com/proarc/proarc-client/releases)

## Hlavní změny

- **[Nové standardy a metadata](#nove-standardy-a-metadata)**: standardy NDK zveřejněné v roce 2025, MODS 3.8, autorskoprávní metadata a donátor.
- **[Rychlejší práce s periodiky](#rychlejsi-prace-s-periodiky)**: zakládání čísel, hromadná úprava a rozřazení stran.
- **[Procesy](#sprava-procesu) a [přihlášení](#prihlaseni-uzivatele-a-statistiky)**: priority procesů, přihlášení přes Keycloak a statistiky.
- **[Import, export a Kramerius](#import-export-a-kramerius)**: výběr sbírky a přepis metadat.

----

## Nové standardy a metadata

- **Aktualizované standardy NDK.** Formuláře odpovídají standardům zveřejněným v roce 2025. Vícesvazkové monografie se nově zakládají jako **NDK Vícesvazek** a **NDK Svazek Vícesvazku**. [Postup](../jak_zpracovat_dokument/vicesvazkova_monografie.md)
- **MODS 3.8.** Záznamy stažené z katalogu se převádějí podle nové šablony. Starší záznamy v úložišti převede správce jednou hromadnou akcí. [Postup](../uzitecne_funkce/prevod_mods_3_8.md)
- **Autorskoprávní metadata a licence Creative Commons.** Lze je zapsat přímo ve formuláři. [Postup](../uzitecne_funkce/autorskopravni_metadata_copyrightMD.md)
- **Donátor v exportu.** Údaj o financování digitalizace se zapisuje do NDK PSP i do archivního balíčku. [Postup](../uzitecne_funkce/donator.md)
- **METS 1.9.1 a ALTO 4.4.** Při importu ProArc přijme soubory ALTO ve verzích 2.0 až 4.4. Správce může v konfiguraci vyžadovat jen jednu z nich.

??? question "Jak je to s podporou standardů zveřejněných v roce 2026?"

    ProArc podporuje standardy NDK zveřejněné v prosinci 2025. Podpora novějších verzí, které Národní knihovna ČR vydala v říjnu a prosinci 2026, bude součástí rozvoje v roce 2027.

## Rychlejší práce s periodiky

- **Zakládání čísel přes Více.** Celé řadě čísel rovnou doplníte siglu a čárové kódy. [Postup](../jak_zpracovat_dokument/hromadne_zakladani_NDK_cisel_pres_funkci_Vice.md)
- **Hromadná úprava.** Vybrané údaje změníte u více čísel, monografií nebo příloh najednou. [Postup](../uzitecne_funkce/hromadna_uprava_cisel.md)
- **Rozřazení stran do čísel.** Strany celého ročníku rozdělíte do jednotlivých čísel najednou, podle reprezentativní nebo například titulní strany. [Postup](../uzitecne_funkce/rozrazeni_stran.md)
- **Reindexace z vyšší úrovně.** Pořadí stran přepočítáte najednou třeba pro celý ročník včetně příloh. V editoru ročníku klikněte nad seznamem objektů na ikonu **Reindexovat**.

## Formuláře a ovládání

- **Sbalování elementů.** Jedním kliknutím sbalíte všechny autory nebo všechna klíčová slova. [Postup](../uzitecne_funkce/sbalovani_elementu_formulare.md)
- **Méně časté jazyky a role.** Formulář zobrazí i hodnoty z katalogu, které nejsou v běžné nabídce.
- **Poznámka o obsahu.** Údaj z pole 505 katalogizačního záznamu je vidět ve formuláři.
- **Přehrávač zvuku.** Ukazuje celkový čas nahrávky a umožňuje se v ní posouvat.
- **Jednodušší vyhledávání.** Z pokročilého hledání zmizela málo používaná pole Tvůrce a Zpracovatel.
- **Workflow.** V editaci metadat přepnete mezi formulářem a MODS XML a záměry lze filtrovat podle sloupce Financováno. Metadata záměru jde znovu stáhnout z katalogu.

## Správa procesů

- **Priorita procesů.** Při zadání importu nebo exportu určíte pořadí ve frontě. [Postup](../uzitecne_funkce/odlozene_procesy_a_priority.md)
- **Akce na jednom místě a odlišená varování.** Všechny navazující akce jsou v horní liště a varování se už nezobrazují jako chyby. [Postup](../uzitecne_funkce/akce_ve_sprave_procesu.md)

## Přihlášení, uživatelé a statistiky

- **Přihlášení přes Keycloak.** Knihovna může místo místních hesel používat centrální přihlášení, například společné s Krameriem. Práva a organizace uživatelů zůstávají v ProArcu. O zapnutí rozhoduje správce. [Dokumentace pro správce](https://github.com/proarc/proarc/wiki/Keycloak)
- **Přehled vlastních oprávnění.** V profilu v osobním nastavení uvidíte, které funkce smíte používat. [Postup](../zakladni_prehled/07_profil.md)
- **Kontrola importních dávek.** Správce může uživateli přidělit samostatné právo kontrolovat dávky ostatních.
- **Statistiky i bez workflow.** Přehled založených a exportovaných objektů s exportem do CSV. [Postup](../uzitecne_funkce/statistiky.md)
- **Využití úložiště.** Ve statistikách je vidět, kolik místa na discích zbývá a jak ho ubývá. Měření musí nejdřív nastavit správce. [Postup](../uzitecne_funkce/statistiky.md), [dokumentace pro správce](https://github.com/proarc/proarc/wiki/Vyu%C5%BEit%C3%AD-disk%C5%AF-serveru)

## Import, export a Kramerius

- **Typ strany při importu.** Rozhodnete, zda se stranám nastaví typ *normální*, nebo zůstane prázdný. Prázdný typ už ProArc sám nedoplňuje, nevyřešené strany si tak můžete nechat na později. [Postup](../zakladni_prehled/03_import.md)
- **Popis použitých programů (PREMIS).** Při importu vyberete, kterým skenerem a programem data vznikla. Funkce se zatím testuje. [Více](../uzitecne_funkce/software.md)
- **Stejné PDF k více článkům.** Soubor nahrajete ke všem označeným článkům najednou. [Postup](../uzitecne_funkce/pdf_k_vice_clankum.md)
- **Mazání surových skenů po exportu.** U exportů s balíčkem BagIt může ProArc po úspěšném dokončení smazat složku se surovými skeny. [Postup](../obecne_postupy/export.md)
- **Preferované katalogy.** Nejčastěji používané katalogy si v profilu nastavíte na začátek nabídky. [Postup](../zakladni_prehled/07_profil.md)
- **Import do Krameria 7.** Při exportu rovnou vyberete sbírku a u už importovaného dokumentu můžete přepsat jen metadata, bez skenů. [Postup](../obecne_postupy/export.md)
- **Odkaz do katalogu.** Zápis odkazu na dokument v Krameriovi zapnete nebo vypnete při každém exportu a správce určí, kterých modelů se týká. [Postup](../obecne_postupy/export.md)
- **Srozumitelnější chyby katalogů.** Když katalog neodpovídá nebo vrátí chybu, ProArc to oznámí. Dřív to vypadalo, že záznam neexistuje.

## Vybrané opravy

- Hromadné vytvoření čísel s volbou *Za vybraný* už neodpojí stávající čísla od ročníku.
- Při importu více balíčků najednou se naimportují všechny a použije se zvolená priorita i odložené spuštění.
- Souběžné převody modelu si už navzájem nepřepisují cílový model.
- Najednou lze smazat i stovky objektů.
- Exportované balíčky NDK mají správné údaje o verzi metadat, u periodik i správné URN:NBN v souboru info.xml a označení elektronických periodik.
- Změny v konfiguraci se znovu načítají bez restartu aplikace.

Úplný seznam je u [jednotlivých verzí na GitHubu](https://github.com/proarc/proarc/releases).

## Pro správce: přechod na novou verzi

Při přechodu z verze **5.0.x**:

1. Vyměňte war soubor a nasaďte odpovídající verzi klienta.
2. Nasaďte nová schémata Solr: [Object Search v9](https://github.com/proarc/proarc/blob/master/installation/solr-9/searchCore/conf/managed-schema) a [Logging Search v3](https://github.com/proarc/proarc/blob/master/installation/solr-9/loggingCore/conf/managed-schema). [Obecný postup](https://github.com/proarc/proarc/wiki/Instalace#upgrade-schematu-solru)
3. Spusťte [převod objektů na MODS 3.8](../uzitecne_funkce/prevod_mods_3_8.md). Pokud jste ho spustili ve verzi 5.1.5, je potřeba ho kvůli opravě zopakovat.

Při přechodu z verze **4.3.x** je navíc potřeba Java 21 a Apache Tomcat 10. Úložiště Fedora Commons ani původní uživatelské rozhraní už nejsou podporované, viz [verze 5.0.3](./v50x.md).

## Starší verze

- [ProArc 5.0.3](./v50x.md): přechod na Javu 21 a Docker
- [ProArc 4.3.4](./v43x.md): vývoj za rok 2025
