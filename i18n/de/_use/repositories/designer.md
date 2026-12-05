---
layout: default
title: Designer und Push
parent: Git-Repositories
nav_order: 4
translated_from: 13e22a4a1089dcf2c81788749b175343b8c4b932
---

# Designer und Push
{: .no_toc }

Formulare im Designer bearbeiten und ins Repository pushen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Aus dem Designer bearbeiten und pushen

Mit einem Repository, das für Formulare verwendet wird, bearbeitet der Designer die Dateien in dessen Arbeitskopie und pusht sie zurück zum Remote.

| Schaltfläche | Was sie macht |
|---|---|
| **Speichern (lokal)** | Schreibt die Formulare, die Kategorien und die Konstanten in die Arbeitskopien, ohne zu committen |
| **Speichern (Repository)** | Committet und pusht die gespeicherten Änderungen; aktiv, sobald es nicht gepushte Änderungen gibt |
| **Laden (Repository)** | Pullt die Formular-Repositories und lädt den Designer neu, nach einer Bestätigung, wenn Änderungen nicht gespeichert sind |

Formulare bleiben in ihrem Repository; neue warten, bereits nutzbar, in [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), bis Sie pushen. Ein in einem Unterordner gespeichertes Formular behält seinen relativen Pfad: `team/deploy.yaml` wird nach `team/deploy.yaml` unter dem Formularordner des Repositorys gepusht. Ein neues Formular, dessen Pfad dort schon existiert, wird nicht überschrieben; es bleibt im Staging, benennen Sie es also um. Mit mehreren Formular-Repositories fragen **Speichern (Repository)** und **Laden (Repository)**, welches gemeint ist, standardmäßig das mit der kombinierten Konfigurationsdatei von früher, sonst das erste; ab 7.9.0 fragt der Push im Dialog unter [Lokalen Inhalt pushen](#pushing-local-content), mit **Alle pushen** neben **Push**.

Ein Push stellt alle Änderungen bereit, committet sie als `AnsibleForms` mit der Nachricht `Forms sync by <user>`, holt dann die Änderungen, rebased auf das Remote und pusht, mit bis zu fünf Wiederholungen. Ein Rebase-Konflikt wird abgebrochen, und die betroffenen Dateien werden aufgelistet; beheben Sie sie im Remote oder verwenden Sie **Zurücksetzen** auf der Seite Repositories. **Push** auf der Seite Repositories macht dasselbe.

Wird ein einzelnes Formular-Repository leer geklont, kopiert AnsibleForms die Basiskonfiguration und die Formulare in seine Arbeitskopie, sodass ein Push (**Speichern (Repository)** oder **Push** auf der Seite Repositories) sie veröffentlicht. Mehr zum Designer steht unter [Designer und git](../gui/designer-and-git.html).

---

## Lokalen Inhalt pushen

Ab 7.9.0 hat auch Inhalt, der noch in keinem Repository liegt, ein **Push**, das fragt, wohin er soll, in jedem Bereich im selben Dialog. Lokaler Inhalt ist ein Formular im lokalen Modus (kein Formular-Repository), die Kategorien oder Konstanten, die kein Repository hält, ein Playbook, eine Variablendatei oder eine Workflow-Datei der lokalen Ordner und ein [lokales Inventar](../designer/#local-inventories). Sobald er gespeichert ist, wird sein **Push**, mit dem Titel **In ein Repository pushen**, orange. Es öffnet einen Dialog: die Repositories des Bereichs in einem Dropdown und darunter in einer eigenen Zeile **Neues Repository**, das den Dialog **Neu** der Repositories mit der Verwendung des Bereichs angehakt öffnet und das neue wählt, sobald es geklont ist. **Push** verschiebt den Inhalt dann in das gewählte Repository und pusht ihn:

| Bereich | Was Push tut |
|---|---|
| **Formulare** | Ein neues Formular-Repository übernimmt die lokalen Formulare bei seinem ersten Klon; das Formular-Repository wird dann committet und gepusht |
| **Kategorien**, **Konstanten** | Ihre lokalen Dateien wandern in dieselben Dateien des Repositorys, dann wird gepusht |
| **Playbooks**, **Variablendateien** | Jede lokale Datei wandert an denselben Pfad im Repository, dann wird gepusht |
| **Workflows** | Die geöffnete Datei wandert an denselben Pfad im Repository, dann wird gepusht |
| **Inventare** | Nur ein neues Repository: Jedes Inventar-Repository ist ein Inventar. Es wird nach dem Inventar benannt, das nach dem Klonen hineinzieht, und sofort gepusht |

Eine Datei behält ihren Pfad im Repository. Hat das Repository an einem verschobenen Pfad schon eine Datei, wird das Verschieben abgelehnt und nichts bewegt sich.

**Neues Repository** braucht Zugriff auf **Einstellungen > Repositories**; ohne ihn bietet das Dropdown die vorhandenen Repositories an, und bei keinem sagt der Dialog `No repository yet: an admin adds one in Settings > Repositories.` Inhalt, der schon in einem Repository liegt, behält sein **Push** mit einem Klick, das nichts fragt.
