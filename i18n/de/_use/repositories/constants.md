---
layout: default
title: Konstanten
parent: Git-Repositories
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# Konstanten
{: .no_toc }

Werte, die jedes Formular nutzt, in git unter controller_constants:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Designer: Die Konstanten enthalten Werte, die viele Formulare teilen, die Adresse eines Servers oder eine Liste von Rechenzentren, einmal geschrieben und in jedem Formular genannt.

---

## Die Konstanten in einem Repository

Die Konstanten sind eine Map unter `controller_constants:`, gelesen aus dem Repository mit dem Verwendungstyp **Konstanten**, höchstens einem.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

Der Verwendungstyp **Konstanten** steht unter **Designer** im Schritt **Verwendung** eines Repositorys (siehe [Die Verwendungstypen](config-as-code.html#the-usage-types)). Jede YAML-Datei des Repositorys, mit beliebigem Namen in beliebigem Ordner, die `controller_constants:` auf oberster Ebene liefert, enthält Konstanten: Eine Datei kann alle enthalten, oder sie können über mehrere verteilt sein, jede Konstante einmal. Ein Repository, das noch keine enthält, erhält seine ersten in `constants/constants.yaml`.

Der Wert einer Konstante ist frei: ein Text, eine Zahl, ein Boolean, eine Liste oder eine Map, beliebig tief verschachtelt. Ihr Schlüssel ist ihr Name, eindeutig unter den Schlüsseln derselben Ebene.

Ohne Repository für sie sind die Konstanten ab 7.9.0 Dateien des lokalen Ordners [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH), im selben Format, und ein **Push** im Designer verschiebt sie in ein Repository (siehe [Lokalen Inhalt pushen](designer.html#pushing-local-content)).

---

## Wie Formulare sie verwenden

Jedes Formular hat jede Konstante, genannt wie ein Feld, in einem [Platzhalter](../expressions/placeholders.html): `$(SERVERX)` oder ein Teil davon mit `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Ein Platzhalter greift in eine Konstante wie in ein Ausdrucksfeld: `$(VCENTER)` liefert die ganze Map, `$(VCENTER.fqdn)` einen ihrer Werte, `$(DATACENTERS[0])` den ersten einer Liste. Ein Wert aus den `varsFiles` des Formulars wird genauso genannt, halten Sie ihre Namen daher von denen der Konstanten getrennt.

Eine Konstante ist für sich keine Extravar: Das Playbook erhält die Felder des Formulars, nicht seine Konstanten. Um eine zu übergeben, geben Sie sie einem Feld, wie es das `local_out`-Feld `vcenter` oben tut (siehe [Lokale Ausdrücke](../expressions/local.html)). Ein Neustart und ein gespeicherter Job behalten nie eine Konstante und lesen die aktuelle.

---

## Sie im Designer bearbeiten

Der Bereich **Konstanten** des Designers bearbeitet die Konstanten, mit der [Rollenoption](roles.html#role-options) `allowFormDesign`; ohne sie sind sie schreibgeschützt. Sein Datei-Explorer listet die Dateien, die `controller_constants:` liefern, wo **Neuer Ordner** und **Neue Datei** eine hinzufügen und das rote × in einer Zeile eine löscht. Die geöffnete Datei erscheint in drei Tabs:

| Tab | Was er zeigt |
|---|---|
| **Visuell** | Die Konstanten als Gliederung: **Konstante hinzufügen**, **Unterschlüssel hinzufügen**, ein Schlüssel unter den darüber eingerückt oder unter seinem Schlüssel herausgenommen |
| **YAML** | Die Datei, wie sie ist, mit ihren Kommentaren, nur mit dem obersten Schlüssel `controller_constants:` |
| **Vorschau** | Jede Konstante mit ihrem Verweis `$(NAME)` zum Kopieren und den Formularen, die sie verwenden |

**Speichern** schreibt die Datei, und mit einem Repository wartet die Änderung auf seinen **Push**, wie jedes Speichern im Designer (siehe [Designer und Push](designer.html)). Im Bereich Formulare setzt **Konstante einfügen** in der Symbolleiste den Verweis einer Konstante an den Cursor im YAML.
