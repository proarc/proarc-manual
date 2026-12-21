---
status: new
---

# Autorskoprávní metadata (copyrightMD)

Autorskoprávní metadata popisují, zda je dokument chráněn autorským právem, kdo jsou jeho tvůrci a držitelé práv a pod jakou licencí je možné dokument zpřístupnit. ProArc je ukládá ve formátu **copyrightMD**, který pro tento účel předepisují standardy NDK.

Autorskoprávní metadata využijete zejména:

- u **e-monografií a dalších e-born dokumentů**, které jsou vydané pod licencí Creative Commons,
- u dokumentů, u kterých potřebujete zaznamenat **volné dílo** nebo **uvolnění práv držitelem**,
- kdykoli chcete předat informace o autorských právech dál, například do Krameria.

Při exportu do **NDK PSP** i do balíčku pro e-born dokumenty (**SIP**) ProArc zapíše copyrightMD do souboru METS (sekce `amdSec/rightsMD`).

U e-monografií a eČlánků můžete licenci zapsat také přímo do MODS, viz [Licence v MODS](#licence-v-mods-accesscondition).

## Kde autorskoprávní metadata najdete

Autorskoprávní metadata se upravují v editoru v samostatném panelu.

1. V **Úložišti** otevřete objekt v editaci.
2. Přejděte do panelu pro PREMIS a copyrightMD. Pokud ho v editoru nemáte, přidejte ho v úpravě rozložení.
3. V liště panelu klikněte na ikonu **C** (formulář **copyrightMD**), nebo **<C\>** (**copyrightMD XML**, úprava přímo v XML). Ikony **P** a **<P\>** vedle nich patří PREMIS.

![](./media/autorskopravni_metadata_copyrightMD/image1.png){.bordered}

!!! warning "Upozornění"
    Autorskoprávní metadata lze upravovat pouze u **jednoho uloženého objektu v Úložišti**. Nelze je upravovat v importní dávce, u více objektů najednou ani u **stran**. V těchto případech panel zobrazí hlášku *CopyrightMD lze upravovat pouze v repozitáři pro jeden uložený objekt, kromě stran.*

## Vytvoření autorskoprávních metadat

Pokud objekt zatím autorskoprávní metadata nemá, editor vám rovnou nabídne předvyplněný formulář. Autorskoprávní status a status publikování jsou v něm nastavené na `Neznámý (unknown)`.

1. Vyplňte údaje ve formuláři (viz [Přehled polí](#prehled-poli)).
2. Klikněte na **Vytvořit copyrightMD**.

Po uložení můžete metadata kdykoli upravit a změny uložit ikonou **diskety** (**Uložit**) v liště panelu.

### Zápis licence Creative Commons

Licenci Creative Commons zapíšete podle standardu NDK takto:

1. V poli **Autorskoprávní status** zvolte `Uvolněno držitelem práv (pd_holder)`.
2. Do pole **Obecná poznámka / licence** zapište druh licence. Při psaní vám pole nabídne hodnoty:
    - `BY` - uveďte původ
    - `BY-SA` - uveďte původ, zachovejte licenci
    - `BY-ND` - uveďte původ, nezpracovávejte
    - `BY-NC` - uveďte původ, neužívejte komerčně
    - `BY-NC-SA` - uveďte původ, neužívejte komerčně, zachovejte licenci
    - `BY-NC-ND` - uveďte původ, neužívejte komerčně, nezpracovávejte
3. Doplňte **Držitele práv** a podle potřeby další údaje.
4. Uložte.

!!! tip "Uveďte i verzi licence"
    Standard NDK předepisuje v tomto poli jen kód licence, např. `BY-NC`. Doporučujeme přidat druhou **Obecnou poznámku** s celým označením včetně verze, např. `CC BY-NC 4.0`.

## Přehled polí

| Pole | Popis |
|---|---|
| **Autorskoprávní status** (povinné) | `Autorsky chráněný (copyrighted)`, `Volné dílo (pd)`, `Práva vypršela (pd_expired)`, `Uvolněno držitelem práv (pd_holder)`, `Neznámý (unknown)` |
| **Status publikování** (povinné) | `Publikovaný (published)`, `Nepublikovaný (unpublished)`, `Neznámý (unknown)` |
| **Vytvoření dokumentu** | **Rok vytvoření** a **Země vytvoření** (kód ISO alpha-2, např. `CZ`) |
| **Tvůrce dokumentu** | **Instituce** nebo **Osoba**. U osoby **Jméno nebo název**, **Rok narození** a **Rok úmrtí**. Lze přidat více tvůrců a poznámku. |
| **Vydání dokumentu** | **Země vydání**, **Nakladatel**, **Rok vydání**, **Rok copyrightu**, **Rok obnovení copyrightu**, poznámka |
| **Držitel práv** | **Jméno nebo název**, **Kontakt**, **Poznámka** |
| **Oznámení o copyrightu** | Text oznámení tak, jak je uveden v dokumentu (např. „© 2024 Nakladatelství XY“) |
| **Obecná poznámka / licence** | Volný text, nabízí kódy licencí Creative Commons. Lze přidat více poznámek. |

U všech roků můžete v poli **Přesnost roku** určit, zda je rok `Přesný (exact)`, `Odhadovaný (approximate)`, nebo `Neznámý (unknown)`. Rok úmrtí autora je důležitý pro určení, kdy dílo přechází do volného užití.

## Úprava v XML

V panelu **copyrightMD XML** můžete metadata upravovat přímo v XML. Hodí se to například pro zkopírování metadat z jiného objektu.

!!! note "Poznámka"
    Před přepnutím mezi formulářem a XML změny uložte, nebo je vraťte zpět. Při ukládání ProArc kontroluje, že XML obsahuje samostatný element `copyright` ve formátu copyrightMD. Jinak uložení odmítne.

## Odstranění autorskoprávních metadat

1. V liště panelu klikněte na ikonu **koše** (**Odstranit copyrightMD**).
2. Odstranění potvrďte tlačítkem **Potvrdit odstranění copyrightMD**.

Tlačítko je aktivní, pouze pokud objekt copyrightMD má a ve formuláři nejsou neuložené změny.

## Licence v MODS (accessCondition)

U modelů **NDK eMonografie** (svazek), **svazek vícesvazkové eMonografie**, **eČlánek** a **NDK eČlánek** najdete v popisných metadatech (**MODS**) element **Podmínky přístupu**. Licence zapsaná tady je součástí popisu dokumentu, takže ji snáz převezmou i další systémy.

| Pole | Co vybrat |
|---|---|
| **Typ podmínky** | `use and reproduction` pro licenci k užití |
| **Zobrazený popisek** | druh licence, např. `CC BY 4.0` |
| **URL** | odkaz na licenci, např. `https://creativecommons.org/licenses/by/4.0/`. Přebírá se do exportu Crossref. |
| **Hodnota** | stejný druh licence jako v poli **Zobrazený popisek** |

![](./media/autorskopravni_metadata_copyrightMD/image2.png){.bordered}

!!! note "Poznámka"
    Oba zápisy jsou nezávislé. Pokud vyplníte **copyrightMD** i **Podmínky přístupu**, zkontrolujte, že uvádějí stejnou licenci.
