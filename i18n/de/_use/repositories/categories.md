---
layout: default
title: Kategorien
parent: Git-Repositories
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Kategorien
{: .no_toc }

Die Formulare der Seite Formulare gruppieren, unter controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins und Designer: Die Kategorien bilden den Baum im Menü der Seite Formulare, jede mit ihrem Symbol, und ein Formular nennt die, zu denen es gehört.

---

## Die Kategorien in einem Repository

Die Kategorien sind eine Liste unter `controller_categories:`, gelesen aus dem Repository mit dem Verwendungstyp **Kategorien**, höchstens einem.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # Pflicht, genau so
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # Unterkategorien
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

Der Verwendungstyp **Kategorien** steht unter **Designer** im Schritt **Verwendung** eines Repositorys (siehe [Die Verwendungstypen](config-as-code.html#the-usage-types)). Jede YAML-Datei des Repositorys, mit beliebigem Namen in beliebigem Ordner, die `controller_categories:` auf oberster Ebene liefert, enthält Kategorien: Eine Datei kann alle enthalten, oder sie können über mehrere verteilt sein, jede Kategorie einmal. Ein Repository, das noch keine enthält, erhält seine ersten in `categories/categories.yaml`.

Ohne Repository für sie sind die Kategorien ab 7.9.0 Dateien des lokalen Ordners [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH), im selben Format, und ein **Push** im Designer verschiebt sie in ein Repository (siehe [Lokalen Inhalt pushen](designer.html#pushing-local-content)).

---

## Felder einer Kategorie

Jeder Eintrag von `controller_categories:` und der `items` einer Kategorie hat diese Felder:

| Feld | Was es enthält |
|---|---|
| `name` | Der Name der Kategorie, 2 bis 50 Zeichen ohne `/`, eindeutig unter den Kategorien derselben Ebene. Pflicht |
| `icon` | Ein freies [Font Awesome 6](https://fontawesome.com/search?ic=free)-Symbol, nach seinem Namen: `bars`, `database`, `server`. Pflicht |
| `items` | Die Unterkategorien, jede eine Kategorie mit denselben Feldern (ab 3.1.0) |

Die Kategorie `Default` ist Pflicht, auf oberster Ebene und genau als `name: Default` mit `icon: bars`: Sie darf nicht umbenannt, mit einem anderen Symbol versehen, verschoben oder mit `items` versehen werden, sonst schlägt jedes Speichern fehl. Sie enthält die Formulare, die keine Kategorie nennen.

---

## Wie Formulare sie verwenden

Ein Formular listet seine Kategorien in seinen `categories`, jede mit ihrem Pfad: Eine Unterkategorie ist der Name ihrer übergeordneten Kategorie, ein `/`, dann ihr eigener.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Ein Formular erscheint unter jeder Kategorie, die es nennt, und immer unter **Alle Formulare**. Ein Formular ohne `categories` erscheint unter **Default**. Eine Kategorie zu verschieben oder umzubenennen ändert ihren Pfad und die Pfade ihrer Unterkategorien: Die Formulare, die noch den alten Pfad nennen, erscheinen nicht mehr darunter, und der Designer warnt und nennt diese Pfade.

---

## Sie im Designer bearbeiten

Der Bereich **Kategorien** des Designers bearbeitet die Kategorien, mit der [Rollenoption](roles.html#role-options) `allowFormDesign`; ohne sie sind sie schreibgeschützt. Sein Datei-Explorer listet die Dateien, die `controller_categories:` liefern, wo **Neuer Ordner** und **Neue Datei** eine hinzufügen und das rote × in einer Zeile eine löscht. Die geöffnete Datei erscheint in drei Tabs:

| Tab | Was er zeigt |
|---|---|
| **Visuell** | Die Kategorien als Tabelle: **Kategorie hinzufügen**, **Unterkategorie hinzufügen**, nach oben oder unten verschieben, unter die Kategorie darüber einrücken oder aus der übergeordneten herausnehmen |
| **YAML** | Die Datei, wie sie ist, mit ihren Kommentaren, nur mit dem obersten Schlüssel `controller_categories:` |
| **Vorschau** | Das daraus gebaute Menü der Seite Formulare |

**Speichern** schreibt die Datei, und mit einem Repository wartet die Änderung auf seinen **Push**, wie jedes Speichern im Designer (siehe [Designer und Push](designer.html)). Mehr über die Bereiche, ihre Symbolleisten und ihre Explorer steht in [Der Designer](../designer/).
