---
status: new
---

# Převod MODS na verzi 3.8

Nové standardy NDK používají metadata MODS ve verzi 3.8. Starší záznamy (MODS 3.4, 3.5 a 3.6) převedete najednou pro celé úložiště. Převod spouští **správce systému**, obvykle jednou po aktualizaci ProArcu.

!!! warning "Než začnete"
    Převod zapisuje do **všech podporovaných objektů v úložišti**, nejde omezit na vybrané. Předem zálohujte úložiště a převod vyzkoušejte na testovací instanci. Zpětný převod ProArc nenabízí.

## Postup

1. V horní liště otevřete nabídku **⋮** vedle **Administrace** a zvolte **Převést MODS na verzi 3.8**.
2. Potvrďte dialog tlačítkem **Ano**.
3. Otevře se **Správa procesů**, kde uvidíte průběh. Proces má profil **Interní - převod MODS na verzi 3.8**.
4. Po dokončení zkontrolujte souhrn v logu.

## Co se změní

- Nakladatel se přesune z pole `publisher` do nového `agent`. U údajů o vydání, vytvoření, distribuci a výrobě se podle druhu údaje doplní role.
- Verze MODS se změní na 3.8 a znovu se vytvoří záznam Dublin Core.

Převádějí se modely NDK, staré tisky, kroniky, výstřižky, grafiky, strany a eČlánky.

## Souhrn v logu

| Položka | Význam |
|---|---|
| `converted` | převedené objekty |
| `alreadyConverted` | objekty, které už ve verzi 3.8 byly |
| `unsupportedModels` | objekty s modelem, který se nepřevádí |
| `failed` | objekty, které se převést nepodařilo, s cestou k souboru a důvodem |

Objekty s chybou zůstanou beze změny. Po opravě spusťte převod znovu, už převedené objekty se přeskočí.

## Pro správce

Převod vyžaduje oprávnění správce systému a úložiště Akubra. Položku v nabídce skryjete v konfiguraci klienta volbou `showUpgradeMods38: false`.
