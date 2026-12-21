---
status: new
---

# Export

Funkce **Export** uloží zpracované dokumenty na disk v požadovaném formátu, předá je do digitální knihovny, nebo na archivní úložiště. Nabídka formátů závisí na konfiguraci instance a na typu vybraného objektu.

## Jak export spustit

1. Vyberte objekt v úložišti, nebo ho otevřete v editoru.
2. Zvolte **Export**: v editoru pod ikonou ⋮, v úložišti na liště nad seznamem.
3. V dialogu zvolte **typ exportu** a podle něj další volby (viz níže).
4. Klikněte na **Zahájit export**. Průběh sledujte ve **Správě procesů**.

![](./media/export/image1.png){width=400 .centered}

Každý export má dvě společné volby:

- **Odložený proces**: export se spustí mimo pracovní dobu (čas určuje konfigurace).
- **Priorita**: pořadí ve frontě procesů.

## Typy exportu

| Typ                                            | K čemu slouží                                                                                                                                                                                                              |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kramerius**                                  | data ve formátu FOXML, určená přímo pro Krameria                                                                                                                                                                           |
| **NDK PSP**                                    | balíček podle Standardu NDK                                                                                                                                                                                                |
| **NDK PSP s nahráním do Krameria**             | balíček NDK PSP, který Kramerius sám naimportuje                                                                                                                                                                           |
| **Archivace**, **Archivace se surovými skeny** | archivní balíček                                                                                                                                                                                                           |
| **Skeny / Původní skeny / Uživatelské kopie**  | jen vybraný datastream (FULL, RAW, NDK_USER)                                                                                                                                                                               |
| **CEJSH**                                      | balíček eČlánků pro odbornou databázi [CEJSH](https://lib.cas.cz/en/eir/cejsh-the-central-european-journal-of-social-sciences-and-humanities/) (Central European Journal of Social Sciences and Humanities), formát BWmeta |
| **Crossref**                                   | data eČlánků pro registraci DOI v systému Crossref                                                                                                                                                                         |

Exporty **CEJSH** a **Crossref** se týkají jen eČlánků.

Typ **KWIS** (Kramerius with Image Server) se už nepoužívá - správce ho může z konfigurace odebrat.

Varianty **s BAGIT balíčkem** zabalí výsledek do formátu BagIt. U starých tisků jsou stejné typy s označením **NDK STT**. Typ **NDK PSP** pro e-born dokumenty (SIP) se nabízí jen u objektů, pro které je určený.

!!! warning "Mazání skenů po exportu"
    U variant s BAGIT balíčkem může být předem zaškrtnutá volba **Smazat surové skeny po úspěšném exportu a zabagitování**. Po dokončení exportu se pak smaže celá složka se surovými skeny dokumentu, včetně všeho, co v ní je. Nadřazené složky zůstanou. Pokud chcete skeny zachovat, volbu před spuštěním exportu vypněte.

## Import do Krameria

Platí pro typy **Kramerius** a **NDK PSP s nahráním do Krameria**.

1. V roletce **Instance Krameria** zvolte cílovou instanci. Instance `local` jen uloží data do exportního adresáře, do Krameria nic neposílá.
2. Podle potřeby nastavte **licenci**, **sbírky** a **zápis do katalogu** (viz níže).
3. Spusťte export. ProArc data připraví, předá je Krameriovi a čeká na dokončení importu.

Výsledek uvidíte v detailu procesu: **prošel bez chyby**, **proběhl s upozorněním**, nebo **selhal**. Exportovaná data zůstanou na disku, pokud správce u instance nenastaví jejich smazání po úspěšném importu.

!!! note "Oprávnění"
    Import do produkční instance Krameria smí spustit jen uživatel s oprávněním importovat do produkce. Do testovacích instancí smí každý.

### Kramerius a NDK PSP: v čem se liší

|                          | **Kramerius**                | **NDK PSP s nahráním do Krameria**         |
| ------------------------ | ---------------------------- | ------------------------------------------ |
| Co ProArc předá          | hotový FOXML z dat v ProArcu | balíček NDK PSP                            |
| Převod do FOXML          | provede ProArc               | provede Kramerius                          |
| Podporuje přepis metadat | ano                          | ne                                         |

!!! warning "Upozornění"
    Pokud objekt s tímtéž PID už v Krameriovi je, **duplicita nevznikne**, ale ani se **nepřepíšou metadata**. Kramerius k existujícímu objektu jen doplní chybějící vazby (RELS-EXT). Nahrazení celého objektu zapíná jen konfigurace Krameria (`ingest.updateExisting=true`), ProArc to nenastavuje. Změnu popisu v už nahraném dokumentu proto provedete exportem typu **Kramerius** s volbou **Pouze update metadat**.

### Licence

Licence určuje, kdo smí dokument v Krameriovi číst. Nabídka se načítá přímo z Krameria 7.

- **S licencí**: z roletky **Licence** vyberte jednu z licencí instance. Dokument se v Krameriovi uloží jako neveřejný a přístup se řídí licencí.
- **Bez licence**: u typu **Kramerius** zaškrtněte **Veřejně dostupné** (dokument je veřejný), nebo nechte nezaškrtnuté (neveřejný). U **NDK PSP s nahráním do Krameria** se bez licence dokument importuje jako veřejný.
- U Krameria 5, případně když se seznam licencí nenačte, roletka **Licence** chybí.

![](./media/export/image2.png){width=400 .centered}

!!! warning "Upozornění"
    Při výběru licence se volba **Veřejně dostupné** ignoruje. Dokument s licencí je vždy neveřejný.

### Sbírky

Jen u Krameria 7. Zaškrtnout lze **více sbírek**, objekt se přidá do všech vybraných. V seznamu lze vyhledávat. Se sbírkami nejde kombinovat **Pouze update metadat**.

![](./media/export/image3.png){width=400 .centered}

!!! note "Sbírky se nezobrazují?"
    Nabízejí se jen u typů **Kramerius** a **NDK PSP s nahráním do Krameria** (ne u variant s BAGIT). Pokud je přesto nevidíte, ProArc je z Krameria nenačetl. Nejčastější příčinou je, že účet ProArcu v Krameriovi nemá právo číst sbírky. Chybu najde správce v logu (`Cannot load collections from Kramerius`).

### Přepis metadat v Krameriovi

Změnili jste popis dokumentu, který už v Krameriovi je, a nechcete ho nahrávat celý znovu.

1. Zvolte typ **Kramerius** a cílovou instanci.
2. V části **Způsob importu** vyberte **Pouze update metadat**. Volba je dostupná jen u instance, která má seznam licencí (Kramerius 7).
3. Spusťte export.

Kramerius aktualizuje jen bibliografická data (BiblioMods a Dublin Core), skeny a vazby nechá beze změny. Spustí se plná indexace dokumentu.

Volba **Plný import** (výchozí) předá všechno včetně vazeb.

!!! warning "Upozornění"
    Objekt, který v Krameriovi ještě není, se **nevytvoří**. Proces update jen přepíše metadata existujících objektů, nic nenahrává. Pro nový dokument použijte **Plný import**.

### Zápis do katalogu

Volba **Po importu do Krameria zapsat odkaz do katalogu** se nabízí, jen když ji povoluje konfigurace, instance má nastavený zápis do katalogu a váš účet má příslušné oprávnění. Po úspěšném importu ProArc naplánuje samostatný proces, který zapíše do katalogu odkaz na dokument v Krameriovi. Zapisuje se jen u modelů, které určí správce (`catalog.update.models`), ve výchozím nastavení hlavně u titulů a svazků. Když v exportu žádný takový objekt není, import proběhne a ProArc na to jen upozorní.

## Když export selže

- V detailu procesu (ikona **i** ve Správě procesů) je chybová zpráva a log.
- **Přesto exportovat**: u starých tisků se objeví, když chybí URN:NBN. Export lze spustit i bez něj.
- Neúspěšný export, export s upozorněním nebo zastavený export jde spustit znovu tlačítkem **Znovu exportovat** ve Správě procesů, bez nového vyplňování dialogu.

## Pro správce

Cílové instance Krameria se definují v konfiguraci ProArcu (`krameriusInstances`). U každé je potřeba adresa, přihlášení a **adresáře sdílené mezi ProArcem a Krameriem**: kam ProArc export zapíše a odkud ho Kramerius čte, zvlášť pro FOXML a NDK. Dále lze nastavit smazání dat po importu (`deleteAfterImport`), zápis do katalogu (`uploadToCatalog`) a adresy pro načtení licencí a sbírek. Podrobnosti patří do instalační příručky.

Zařazení do sbírky dělá Kramerius sám při importu. Pokud import bez sbírky projde a se sbírkou selže, zkontrolujte v souboru `configuration.properties` Krameria, který používají jeho importní procesy (workery), tyto adresy:

```properties
api.exts.v7.point=https://<adresa Krameria>/search/api/exts/v7.0
api.admin.v7.point=https://<adresa Krameria>/search/api/admin/v7.0
```

Adresa musí být dostupná ze serveru, na kterém workery běží.
