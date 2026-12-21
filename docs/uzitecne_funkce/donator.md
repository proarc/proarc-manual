---
status: new
---

# Donátor

U dokumentu můžete zaznamenat, z jakého projektu nebo fondu byla digitalizace financována (např. *DKRVO 2024 - 2028*). Údaj se přenese do exportu **NDK PSP** i do **archivního balíčku**.

## Nastavení donátora

1. V **Úložišti** otevřete v editaci svazek, číslo nebo jiný hlavní objekt, který budete exportovat.
2. Otevřete panel **Administrativní a technická metadata**.
3. V poli **Donátor** vyberte ze seznamu.
4. Uložte.

!!! warning "Upozornění"
    Do exportu se zapíše jen donátor nastavený přímo u **hlavního objektu balíčku**, tedy obvykle u svazku nebo čísla. Nestačí ho vyplnit u titulu.

## Co se zapíše do exportu

ProArc doplní do MODS hlavního objektu poznámku s **kódem** donátora, ne s jeho názvem:

```xml
<mods:note type="funding">dkrvo24-28</mods:note>
```

## Pro správce: úprava seznamu donátorů

Seznam je v konfiguraci klienta v položce `donators`. Každý donátor má kód a popisek v češtině a angličtině:

```json5
donators: [
  { code: 'dkrvo24-28', label: { cs: 'DKRVO 2024 - 2028', en: 'DKRVO 2024 - 2028' } },
  { code: 'muj-projekt', label: { cs: 'Můj projekt', en: 'My project' } },
],
```

- Změny zapisujte do konfiguračního souboru klienta, na který odkazuje `proarc.client.path.config` v `proarc.cfg`. Aby je aktualizace nepřepsala, měl by ležet mimo složku nasazeného klienta. Výchozí `assets/config.json5` je součástí aplikace.
- Vlastní seznam nahradí celý výchozí. Uveďte v něm proto i donátory, které chcete zachovat.
- Kód už použitého donátora neměňte, je uložený u dokumentů.
