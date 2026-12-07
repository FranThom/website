---
layout: default
title: Designer
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 40ab619838ce4a2134530470e2a0bbf49e81d8eb
---

# Designer
{: .no_toc }

Formulare, Playbooks, Inventare und Workflows im Browser bearbeiten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Formularautoren: die Bereiche des Designers und was jeder ihrer Tabs zeigt.

Der Designer braucht die [Rollenoption](../repositories/roles.html#role-options) `showDesigner`. Er bearbeitet jeweils ein Element, ein Formular, ein Playbook oder eine Workflow-Datei, mit seinen Bereichen im linken Menü. Jede Dateiart braucht außerdem eine eigene Option, alle standardmäßig eingeschaltet: `allowPlaybookDesign` für die **Playbooks**, `allowWorkflowDesign` für die **Workflows**, `allowInventoryDesign` für die **Inventare** und `allowVarsFileDesign` für die **Variablendateien**. Fehlt eine, ist ihr Bereich schreibgeschützt, und der Server verweigert das Speichern, Erstellen, Entfernen und Pushen ihrer Dateien; Formulare und Workflows können sie trotzdem auswählen. Die **Formulare**, **Kategorien** und **Konstanten** brauchen auf dieselbe Weise `allowFormDesign`: Ohne diese Option sind sie schreibgeschützt, und der Server verweigert das Speichern, Pullen und Pushen. Eine Rolle kann außerdem die Formulare, Playbooks und Workflows anderer Teams ausblenden: siehe [Eingeschränkte Designer](#limited-designers). Es bearbeitet immer nur eine Person gleichzeitig: siehe [Die Designer-Sperre](lock.html).

---

## Seine Bereiche

Jeder Bereich bearbeitet eine Dateiart, lokal oder in einem [Repository](../repositories/) abgelegt:

| Bereich | Was er bearbeitet |
|---|---|
| **Formulare** | Die Formulardateien |
| **Kategorien** | Die Kategorien, in einer Datei oder auf mehrere verteilt (siehe [Rollen, Kategorien und Konstanten](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Konstanten** | Die Konstanten, in einer Datei oder auf mehrere verteilt, wie die Kategorien |
| **Variablendateien** | Die Variablendateien, die Formulare laden |
| **Playbooks** | Die Playbooks, die Formulare und Workflows ausführen: die des ersten Playbook-Repositorys, dann jedes weitere in einem Ordner mit seinem Namen |
| **Inventare** | Die Inventare: `inventory.yaml`, `group_vars` und `host_vars` |
| **Workflows** | Die [Workflow](../workflows/)-Dateien |
| **Ausführungsumgebungen** | Die [Ausführungsumgebungen](../rte/designer.html#build-it-in-the-designer), die ein Builder baut, ab 7.9.0 |

Jeder Bereich listet seine Dateien in einem Datei-Explorer neben seinem Editor auf und öffnet die erste; ein Bereich ohne Dateien sagt das.

---

## Die Datei-Explorer

Ab 7.9.0 funktioniert der Datei-Explorer jedes Bereichs gleich, mit denselben Schaltflächen in seiner Kopfzeile.

| Schaltfläche | Was sie tut |
|---|---|
| **>** | Klappt den Explorer weg, um dem Editor Platz zu geben; dieselbe Schaltfläche holt ihn zurück |
| **Alle einklappen** | Klappt jeden Ordner ein und klappt sie alle wieder aus, sobald alle eingeklappt sind |
| **Suchen** | Die Lupe öffnet ein Feld, das die Dateien nach Namen filtert |
| **Neuer Ordner**, **Neue Datei** | Ein Ordner oder eine Datei unter dem Pfad, den Sie eingeben. In Formulare, Kategorien, Konstanten, Playbooks, Variablendateien und Workflows |

Die angeklickte Datei öffnet der Editor, und eine Datei wird mit dem roten **×** in ihrer Zeile gelöscht, nach einer Frage, die sie nennt. Ein Ordner bleibt bestehen, sobald eine Datei darin gespeichert ist. Die Inventare listen jedes Inventar mit seinen Dateien `group_vars` und `host_vars` auf, und die Ausführungsumgebungen jede Definition, mit **Neue Ausführungsumgebung** in der Kopfzeile.

Das Suchfeld in der Titelzeile findet einen Text im geöffneten YAML: Es markiert jede Stelle, an der er vorkommt. Es funktioniert im Tab **YAML**, sobald Sie die Designer-Sperre haben.

---

## Seine Tabs

Jeder Bereich hat dieselben drei Tabs, alle auf demselben YAML: Eine Änderung in einem erscheint in den anderen, und **Speichern** speichert sie.

- **YAML** ist die Datei, wie sie geschrieben ist.
- **Visuell** bearbeitet sie mit Feldern. Nur die Schlüssel, die eine Änderung berührt, ändern sich, sodass Kommentare und der Rest so bleiben, wie sie geschrieben sind.
- **Vorschau** zeigt, was sie bewirkt, und bearbeitet nichts.

Was die Tabs Visuell und Vorschau zeigen, Bereich für Bereich:

| Bereich | Visuell | Vorschau |
|---|---|---|
| **Formulare** | Die Einstellungen des Formulars und seine Felder, mit Listen der Playbooks (und ihres Repositorys), Inventare und Workflows des Designers | Das Formular, wie es gerade ist, nicht gespeicherte Änderungen eingeschlossen; sein Absenden führt nichts aus |
| **Kategorien** | Die Kategorien als Tabelle, bearbeitbar | Das Menü der Seite Formulare, daraus aufgebaut |
| **Konstanten** | Die Konstanten als Gliederung, bearbeitbar (ein Schlüssel lässt sich mit den Pfeiltasten verschieben) | Jede Konstante mit ihrem Verweis, `$(NAME)`, zum Kopieren, und die Formulare, die sie verwenden |
| **Variablendateien** | Die Variablen, bearbeitbar | Jede Variable mit ihrem Verweis in einem Playbook, {% raw %}`{{ name }}`{% endraw %}, zum Kopieren, und die Formulare, die die Datei laden |
| **Playbooks** | Die Plays: Name, Hosts, **Become**, **Facts sammeln** und Rollen jedes Plays, und seine Tasks, jeder mit Modul und Argumenten | Die Gliederung des Playbooks: seine Plays, mit ihren Hosts, Rollen und Tasks, und die Playbooks, die es importiert |
| **Inventare** | Die Gruppen, ihre Untergruppen, ihre Hosts und die Variablen, die jede setzt | Das Inventar als Baum, mit seinen `group_vars` und `host_vars` |
| **Workflows** | Der Graph des Workflows, um [ihn zu bearbeiten](../workflows/designer.html) | Ein [Probelauf](../workflows/designer.html#trying-it-out): Klicken Sie auf einen Knoten, damit er fehlschlägt |

Wenn das YAML nicht gelesen werden kann, sagen die Tabs Visuell und Vorschau, warum, mit **In YAML zeigen**, um das YAML in der Zeile zu öffnen.

---

## Die Werkzeugleiste

Ab 7.9.0 hat jeder Bereich dieselbe Werkzeugleiste: Dieselbe Aktion hat in jedem Bereich dasselbe Symbol an derselben Stelle. Eine Schaltfläche, die ein Bereich hat, wird immer angezeigt und ausgegraut, solange sie nichts tun kann, etwa **Push**, bevor es etwas zu pushen gibt.

| Schaltfläche | Was sie tut |
|---|---|
| **Neue Datei** | An erster Stelle jeder Werkzeugleiste: eine neue Formulardatei, eine neue Kategorien- oder Konstantendatei, ein Playbook, eine Variablendatei. In den Inventaren heißt sie **Neues Inventar**, in den Workflows **Neuer Workflow**, in den Ausführungsumgebungen **Neue Ausführungsumgebung** |
| **Importieren** | Holt Inhalt aus einer Datei Ihres Computers, siehe [Import](#import) |
| **Validieren** | Prüft, was geöffnet ist. In Formulare, Kategorien und Konstanten die gesamte Konfiguration, wie bisher; in jeder YAML-Datei (Playbooks, Variablendateien, Inventare, Workflows, Ausführungsumgebungen) ihr YAML: `The YAML is valid.` oder warum nicht |
| **Speichern** | Schreibt die Änderungen; **Speichern (lokal)** in einem Bereich mit Repository |
| **Push** | Committet und pusht das Repository, orange, solange gespeicherte Änderungen darauf warten. Inhalt, der noch in keinem Repository liegt, fragt, wohin er soll, siehe [Lokalen Inhalt pushen](../repositories/designer.html#pushing-local-content) |
| **Wiederherstellen** | Holt eine frühere Version zurück, siehe [Frühere Version wiederherstellen](#restore-an-earlier-version) |
| **Hinzufügen** | Im Tab Visuell: ein Feld, eine Kategorie, eine Konstante oder eine Variable der geöffneten Variablendatei |
| **Neu laden** | Einer in jedem Bereich. Formulare, Kategorien und Konstanten pullen zuerst ihre Repositories, wenn es welche gibt (**Laden (Repository)**), sonst werden sie neu gelesen; die anderen Bereiche lesen ihre Dateien neu |
| **Zurücksetzen** | Zurück zur Datei, wie sie zuletzt gespeichert wurde |

Der Tab YAML ergänzt in jedem Bereich, auch in den Ausführungsumgebungen, die Schaltflächen des Texteditors: Rückgängig, Wiederholen, Ausschneiden, Kopieren, Einfügen, Formatieren, Suchen und Ersetzen, die Änderungen seit dem letzten Speichern und **YAML herunterladen**.

---

## Import

Ab 7.9.0 hat jeder Bereich einen **Import**, ausgegraut, solange der Bereich nicht schreiben kann.

| Bereich | Was er importiert |
|---|---|
| **Formulare** | Die Formulare einer YAML-Datei, in einer Liste angehakt, in die gewählte Formulardatei; ein schon vergebener Name wird unter einem neuen importiert |
| **Kategorien**, **Konstanten**, **Ausführungsumgebungen** | Die Einträge einer YAML-Datei, in einer Liste angehakt. Kategorien und Konstanten gehen in die geöffnete Datei, eine Ausführungsumgebung wird als neue gespeichert; ein schon vorhandener Name wird als **schon vorhanden** markiert und übersprungen |
| **Playbooks**, **Variablendateien**, **Workflows** | Eine Datei von Ihrem Computer als neue Datei unter dem Pfad, den Sie angeben, bei der Eingabe geprüft. Eine Variablen- oder Workflow-Datei muss YAML sein |
| **Inventare** | Eine YAML- oder INI-Datei als neues [lokales Inventar](#local-inventories): sein `inventory.yaml` oder `inventory.ini` unter dem Namen, den Sie angeben, so geprüft, wie **Neues Inventar** es prüft |

---

## Frühere Version wiederherstellen

Ab 7.9.0 kann jeder Bereich in einem Dialog eine frühere Version dessen zurückholen, was geöffnet ist.

| Bereich | Die aufgelisteten Versionen |
|---|---|
| **Playbooks**, **Variablendateien**, **Inventare**, **Workflows** | Eine Datei in einem Repository: ihre Git-Historie, die letzten 30 Commits, Umbenennungen werden verfolgt. Eine lokale Datei: ein Snapshot jedes Speicherns, der Text, den das Speichern ersetzt hat, die letzten 10 pro Datei |
| **Ausführungsumgebungen** | Die Git-Historie der Datei mit der Definition, jede Version zeigt den Eintrag dieser Definition |
| **Formulare**, **Kategorien**, **Konstanten** | Die Konfigurationssicherungen, wie bisher (nur ohne Formular-Repository oder mit der Konfiguration in der Datenbank) |

**Frühere Version wiederherstellen** listet die Versionen auf, die neueste zuerst. Eine gewählte Version zeigt unter **Was Wiederherstellen ändert**, wie sie sich vom geöffneten Text unterscheidet; **Wiederherstellen** legt sie ungespeichert in den Editor, sodass **Speichern** sie behält und **Zurücksetzen** sie verwirft. Eine Version der Datei einer Ausführungsumgebung ohne ihren Eintrag zeigt die ganze Datei und lässt sich nicht wiederherstellen. Die lokalen Snapshots liegen in einem versteckten Ordner von [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Lokale Inventare

Ab 7.9.0 legt **Neues Inventar** das Inventar zuerst im Ordner der lokalen Inventare an, sodass kein Repository nötig ist, um eines zu beginnen. Es fragt zuerst den Namen des Inventars, bei der Eingabe geprüft: Buchstaben, Ziffern, Punkte, Bindestriche und Unterstriche, und noch kein Inventar dieses Namens. Das Inventar ist dann ein Ordner von [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) mit seinem `inventory.yaml` und `group_vars/all.yaml`, und ein Formular nennt es mit `inventory:` wie jedes andere.

Sein **Push**, orange sobald es gespeichert ist, sichert es in Git: Jedes Inventar-Repository ist ein Inventar, daher geht es immer in ein neues Repository. Der Dialog **Neu** der Repositories öffnet sich, nach dem Inventar benannt und mit der Verwendung **Inventare** angehakt; sobald das Repository geklont ist, zieht das Inventar dorthin um und wird gepusht. Das braucht `allowInventoryDesign` und Zugriff auf **Einstellungen > Repositories**.

---

## Eingeschränkte Designer

Ab 7.5.0 begrenzen drei Rollenoptionen, welche Formulare, Playbooks und Workflows der Designer zeigt, damit jedes Team seine eigenen gestaltet. Alle drei sind standardmäßig eingeschaltet und für Admins immer eingeschaltet:

| Option | Ausgeschaltet zeigt der Designer nur |
|---|---|
| `designAllForms` (**Alle Formulare bearbeiten**) | Die Formulare, deren `roles` eine der Rollen des Benutzers enthalten, und die Unterformulare, die kein ausgeblendetes Formular verwendet |
| `designAllPlaybooks` (**Alle Playbooks bearbeiten**) | Die Playbooks, die die Formulare des Benutzers ausführen, und die, die noch kein Formular verwendet |
| `designAllWorkflows` (**Alle Workflows bearbeiten**) | Die Workflow-Dateien, die die Formulare des Benutzers ausführen, verschachtelte eingeschlossen, und die, die noch kein Formular verwendet |

Ein Formular führt ein Playbook über sein `playbook`, seine Ansible-Schritte und die Workflows aus, die es ausführt, gezählt mit dem Repository, das es nennt (`playbookRepository`, seit 7.8.0, wobei `__self__` das ist, in dem das Formular liegt): `playbooks/site.yml` eines Repositorys ist nicht `site.yml` eines anderen. Siehe [Ein Repository im Aufbau von Ansible](../repositories/ansible-layout.html). Was ein eingeschränkter Designer nicht kann:
- **Eine ausgeblendete Datei sehen.** Sie wird nie aufgelistet oder genannt: Wer eine öffnet, erhält die Antwort einer fehlenden Datei, und eine neue Datei mit ihrem Namen die Antwort einer Datei, die es schon gibt.
- **Auf eine verweisen.** Ein Formular, das ein ausgeblendetes Formular als Unterformular nennt, zeigt nichts davon, und ein Formular oder eine Workflow-Datei, die ein ausgeblendetes Playbook oder einen ausgeblendeten Workflow nennt, wird abgelehnt.
- **Ein geteiltes Unterformular ändern.** Ein Unterformular, das auch ein ausgeblendetes Formular verwendet, ist schreibgeschützt, und ein gespeichertes Formular muss eine der Rollen des Benutzers behalten.
- **Die ausgeblendeten Formulare einer Datei anfassen.** Eine Datei mit mehreren Formularen behält die ausgeblendeten beim Speichern unverändert, und das Wiederherstellen einer Sicherung der Formulare wird abgelehnt.
- **Code hinzufügen, den der Server ausführt.** Ein gespeichertes Formular darf keinen Ausdruck und keine Abfrage hinzugewinnen, die der Server ausführt, und die Vorschau eines noch nicht gespeicherten Formulars führt keinen eigenen Ausdruck aus.
- **Dateinamen in der Git-Ausgabe lesen.** Die Ausgabe eines Pulls oder Pushs lässt die Zeilen weg, die Dateien nennen.

`allowFormDesign`, `allowPlaybookDesign` und `allowWorkflowDesign` entscheiden weiterhin, ob die gezeigten Dateien geändert werden können. Inventare, Variablendateien, Kategorien und Konstanten bleiben für jeden Designer sichtbar. Ein Benutzer mit nur einem Teil der Einstellungen sieht auf den Tabs **Formulare** der Einstellungsseiten und auf dem Tab **Verwendet von** einer Anmeldeinformation nur seine eigenen Formulare und Workflow-Dateien.
