# Administrace

**Administrace** slouží ke správě uživatelů a jejich oprávnění. V nabídce
pod ikonou **tří teček** jsou navíc hromadné akce pro správce.

!!! note "Kdo Administraci vidí"
    Položka se zobrazí uživatelům, kteří mají alespoň jedno z oprávnění
    **Vytvořit nového uživatele**, **Změna dat uživatele**, **Smazat
    uživatele** nebo **Systémový admin**.

## Správa uživatelů

V rámci této obrazovky můžete:

- vytvořit nového uživatele,

- upravit nebo odstranit uživatele (ikony na konci řádku),

- převést objekty z jednoho uživatele na jiného tlačítkem **Převod
  objektu mezi uživateli**.

Každou akci vidí jen uživatel s příslušným oprávněním.

![Seznam uživatelů](./media/05_administrace/image1.png)

V editačním okně lze upravit všechny parametry kromě adresáře - ten je
vytvořen automaticky při založení účtu uživatele a slouží k ukládání
importovaných dat nebo exportovaných souborů.

## Oprávnění

ProArc nepoužívá pevné role. Co uživatel smí, určují zaškrtnutá oprávnění
v části **Uživatel smí spustit tyto funkce**:

- **Práce s objekty** - převod modelů a stran, zamykání a odemykání, zápis
  do katalogu, registrace URN:NBN (**CZIDLO funkce**), trvalé mazání,
  příprava a kontrola importních dávek nebo přístup k objektům všech
  organizací,

- **Exporty** - import do produkční instance Krameria,

- **Správa zařízení** - úprava zařízení a softwaru,

- **Systémová administrace** - správa uživatelů, indexace a systémové akce,

- **Workflow** - zakládání a mazání záměrů.

![Editace uživatele a jeho oprávnění](./media/05_administrace/image2.png)

Svá vlastní oprávnění vidí každý uživatel v [osobním nastavení](./07_profil.md#moje-opravneni).

## Hromadné akce

Klikněte na ikonu **tří teček** vedle položky **Administrace**. Nabídka se
liší podle vašich oprávnění a konfigurace.

![Nabídka hromadných akcí v Administraci](./media/05_administrace/image3.png)

| Akce | K čemu slouží |
|---|---|
| **Indexovat do SOLR** | znovu vytvoří vyhledávací index |
| **Indexovat do SOLR nadřazených objektů** | doplní do indexu vazby na nadřazené objekty, hodí se před [hledáním v sirotcích](./02_uloziste.md#hledat-v-sirotcich) |
| **Převést MODS na verzi 3.8** | převede starší záznamy, viz [postup](../uzitecne_funkce/prevod_mods_3_8.md) |
| **Opravit typ stran** | hromadně opraví typ stran v celém úložišti |
| **Smazat trvale** | nenávratně odstraní všechny objekty označené jako smazané |
| **Hromadné mazání** | smaže objekty podle seznamu PID, viz [postup](../uzitecne_funkce/hromadne_mazani.md) |
