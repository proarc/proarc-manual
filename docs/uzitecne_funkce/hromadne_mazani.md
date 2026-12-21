---
status: new
---

# Hromadné mazání objektů

Funkce **Hromadné mazání** smaže najednou více objektů podle seznamu PID.

!!! warning "Upozornění"
    Trvalé smazání nejde vrátit zpět. Seznam PID si před spuštěním zkontrolujte.

## Postup

1. V menu **Administrace** (ikona ⋮) zvolte **Hromadné mazání**. Potřebujete k tomu oprávnění **Smazat trvale** a [přístup do Administrace](../zakladni_prehled/05_administrace.md).

    ![](./media/hromadne_mazani/image1.png){width=500 .centered}

2. Do pole **PIDS** vložte PID, **jeden na řádek**, celé včetně předpony `uuid:` (např. `uuid:29257e97-f655-474d-b338-1ea01b25a04b`). Bez mezer a prázdných řádků.

    ![](./media/hromadne_mazani/image2.png){width=500 .centered}

3. Zvolte způsob smazání:

    | Tlačítko | Co smaže |
    |---|---|
    | **Smazat chytře** | objekt i všechny jeho potomky |
    | **Smazat nízkoúrovňově** | jen zadané objekty, jejich potomci zůstanou bez rodiče (sirotci) |

    Smazaný objekt se vždy odebere z nadřazeného objektu. Osiřelé objekty najdete na záložce **Hledat v sirotcích**.


4. V potvrzení případně zaškrtněte:

    - **Smazat trvale z úložiště**: objekt se odstraní nenávratně. Bez zaškrtnutí se jen označí jako smazaný.
    - **Odložený proces**: mazání se spustí v časovém okně nastaveném v konfiguraci ProArcu (výchozí 18:00–06:00).

    ![](./media/hromadne_mazani/image3.png){width=500 .centered}

5. Klikněte na **Ano**. Mazání proběhne jako interní proces. Najdete ho ve **Správě procesů** s profilem `Interní - Mazání objektu` a po dokončení se stavem `interní - hotovo`.

    ![](./media/hromadne_mazani/image4.png){.bordered}

## Dobré vědět

- Je-li kterýkoli zadaný objekt zamčený, nesmaže se **nic** a zobrazí se chyba. Odemkněte ho, nebo ho ze seznamu odeberte. Zámek se kontroluje jen u zadaných PID, **ne u jejich potomků**: při chytrém mazání se zamčený potomek smaže spolu s rodičem.

- Mazání čeká ve společné frontě s dalšími procesy na pozadí (např. OCR, validace).
- Smazaný objekt najdete na záložce **Hledat ve smazaných** a můžete ho odtud obnovit (pokud nebyl smazán trvale).

- Samostatná funkce **Smazat trvale** (menu Administrace) odstraní všechny objekty s příznakem smazáno.
