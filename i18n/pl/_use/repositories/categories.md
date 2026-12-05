---
layout: default
title: Kategorie
parent: Repozytoria git
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Kategorie
{: .no_toc }

Grupuj formularze na stronie Formularze, trzymane pod controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów i projektantów: kategorie tworzą drzewo menu strony Formularze, każda z własną ikoną, a formularz podaje te, do których należy.

---

## Kategorie w repozytorium

Kategorie są listą pod `controller_categories:`, odczytywaną z repozytorium z typem zastosowania **Kategorie**, najwyżej jednego.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # wymagana, dokładnie tak
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # podkategorie
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

Typ zastosowania **Kategorie** jest pod **Projektant** w kroku **Zastosowanie** repozytorium (zobacz [Typy zastosowania](config-as-code.html#the-usage-types)). Każdy plik YAML repozytorium, o dowolnej nazwie i w dowolnym folderze, który podaje `controller_categories:` na najwyższym poziomie, zawiera kategorie: jeden plik może zawierać je wszystkie albo mogą być rozłożone na kilka, każda kategoria podana raz. Repozytorium, które jeszcze żadnych nie zawiera, dostaje pierwsze w `categories/categories.yaml`.

Bez repozytorium dla nich kategorie są od wersji 7.9.0 plikami lokalnego folderu [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH), w tym samym formacie, a **Push** w projektancie przenosi je do repozytorium (zobacz [Wypychanie treści lokalnej](designer.html#pushing-local-content)).

---

## Pola kategorii

Każdy wpis `controller_categories:` i `items` kategorii ma te pola:

| Pole | Co zawiera |
|---|---|
| `name` | Nazwa kategorii, od 2 do 50 znaków bez `/`, unikalna wśród kategorii tego samego poziomu. Wymagane |
| `icon` | Darmowa ikona [Font Awesome 6](https://fontawesome.com/search?ic=free), po nazwie: `bars`, `database`, `server`. Wymagane |
| `items` | Podkategorie, każda będąca kategorią z tymi samymi polami (od 3.1.0) |

Kategoria `Default` jest wymagana, na najwyższym poziomie i dokładnie jako `name: Default` z `icon: bars`: nie można zmienić jej nazwy, nadać jej innej ikony, przenieść jej ani dać jej `items`, bo inaczej każdy zapis się nie powiedzie. Zawiera formularze, które nie podają żadnej kategorii.

---

## Jak używają ich formularze

Formularz podaje swoje kategorie w `categories`, każdą po ścieżce: podkategoria to nazwa jej rodzica, `/`, a potem jej własna nazwa.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Formularz pojawia się pod każdą kategorią, którą podaje, i zawsze pod **Wszystkie formularze**. Formularz bez `categories` pojawia się pod **Default**. Przeniesienie lub przemianowanie kategorii zmienia jej ścieżkę i ścieżki jej podkategorii: formularze, które nadal podają starą ścieżkę, przestają się pod nią pojawiać, a projektant ostrzega, podając te ścieżki.

---

## Edycja w projektancie

Sekcja **Kategorie** projektanta edytuje kategorie, z [opcją roli](roles.html#role-options) `allowFormDesign`; bez niej są tylko do odczytu. Jej eksplorator plików wymienia pliki, które podają `controller_categories:`, gdzie **Nowy folder** i **Nowy plik** dodają plik, a czerwony × w wierszu go usuwa. Otwarty plik jest pokazany w trzech kartach:

| Karta | Co pokazuje |
|---|---|
| **Wizualny** | Kategorie jako tabelę: **Dodaj kategorię**, **Dodaj podkategorię**, przesuwanie w górę lub w dół, zagnieżdżanie pod kategorią powyżej lub wyjmowanie z rodzica |
| **YAML** | Plik taki, jaki jest, z zachowaniem komentarzy, z samym kluczem najwyższego poziomu `controller_categories:` |
| **Podgląd** | Menu strony Formularze zbudowane z nich |

**Zapisz** zapisuje plik, a z repozytorium zmiana czeka na jego **Push**, jak przy każdym zapisie w projektancie (zobacz [Projektant i push](designer.html)). Więcej o sekcjach, ich paskach narzędzi i eksploratorach zawiera [Projektant](../designer/).
