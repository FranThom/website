---
layout: default
title: "Formulartypen"
nav_order: 3
has_children: true
has_toc: false
permalink: /forms/
translated_from: ad9b243cf80182a71830b693270c28b1b6347d05
---

# Formulartypen
{: .no_toc }

Die Formulare definieren, die Ihre Benutzer ausfüllen
{: .fs-6 .fw-300 }

---

Für Formularautoren: wie Formulare in YAML geschrieben werden, woher sie geladen werden und welche Eigenschaften jeder Formulartyp hat.

Formulare sind der Kern von AnsibleForms. Jedes Formular ist eine Weboberfläche, die Benutzereingaben sammelt und mit diesen Daten ein Ansible-Playbook, eine Vorlage von AWX, AAP oder Ascender, eine Semaphore-Vorlage, einen Rundeck- oder Jenkins-Job oder einen [Workflow](../workflows/) ausführt.

Formulare werden in YAML-Dateien im Formularordner definiert. Jede YAML-Datei enthält entweder ein einzelnes Formular oder eine Liste von Formularen, und Unterordner können zur Organisation verwendet werden.

**VIDEO**: [Ihr erstes Formular erstellen](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Aufbau eines Formulars

Jedes Formular in AnsibleForms wird mit einer Reihe von Eigenschaften konfiguriert. **[Gemeinsame Eigenschaften](common.html)** listet die Eigenschaften auf, die für alle Formulartypen gelten; die typspezifischen Seiten beschreiben die zusätzlichen.

---

## Wie Formulare geladen werden

AnsibleForms lädt Formulare von folgenden Orten:

1. **AUS REPOSITORIES** : alle Repositories, bei denen der Schalter „Für Formulare verwenden“ aktiviert ist (mehrere Repositories werden unterstützt)
   - Formulare aus allen aktivierten Repositories werden automatisch zusammengeführt.
   - In jedem Repository wird zuerst nach einem Unterordner `forms/` gesucht.
   - Gibt es keinen Unterordner `forms/`, wird das Stammverzeichnis des Repositorys verwendet.
   - Formulare, die im Designer erstellt und noch nicht gepusht wurden, liegen in einem Staging-Ordner ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) und werden mit ihnen geladen.

2. **AUS DEM LOKALEN ORDNER** : der lokale Ordner `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), wenn bei keinem Repository „Für Formulare verwenden“ aktiviert ist

{: .warning }
> **Hinweis:** Ist „Für Formulare verwenden“ bei mehreren Repositories aktiviert, werden alle ihre Formulare zusammengeführt. Formularnamen müssen über alle Repositories hinweg eindeutig sein, um Konflikte zu vermeiden.

---

## Formulare für bestimmte Versionen

Ein Formular kann angeben, für welche Versionen von AnsibleForms es gedacht ist, mit `appVersion`, einem Versionsbereich, wie npm ihn schreibt. Eine Version außerhalb des Bereichs lädt das Formular nicht: keine Kachel, kein Start, kein erneuter Start und keine Planung. Ohne die Angabe ist ein Formular für jede Version. *(hinzugefügt in 7.9.0)*

| `appVersion` | für |
|---|---|
| `>=7.9` | 7.9 und später |
| `<8` | Versionen vor 8.0 (ein auslaufendes Formular) |
| `7.9.x` | jede 7.9 |
| `7.9.2` | genau 7.9.2 |
| `>=7.5 <7.9` | ab 7.5, vor 7.9 |
| `7.8.x \|\| >=7.10` | das eine oder das andere |

Ein Release Candidate zählt als sein Release: `7.9.0-rc.12` ist `7.9.0`.

### Dasselbe Formular, zweimal

Ein Formularname darf mehrfach definiert werden, wenn jede Kopie für andere Versionen ist, so bedient ein Satz Formulare mehrere Versionen von AnsibleForms. Die Kopie für die laufende Version wird geladen, die anderen nicht. Eine Kopie mit `appVersion` gewinnt gegen eine ohne. Kopien, deren Bereiche eine Version teilen, sind Duplikate wie bisher: die zuerst gelesene wird verwendet.

```yaml
# zuerst : die Versionen vor 7.9 laden diese Kopie und überspringen die andere
- name: Create VM
  type: ansible
  playbook: create_vm.yaml
  fields: []
# 7.9 und später : diese Kopie
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  playbook: create_vm.yaml
  fields: []
```

Versionen vor 7.9 kennen `appVersion` nicht und lehnen ein Formular damit ab. Behalten Sie für sie eine Kopie **ohne** `appVersion` und stellen Sie sie **an den Anfang**, in eine frühere Datei oder weiter oben in derselben Datei: sie laden diese und überspringen die andere Kopie als Duplikat.

Der Designer zeigt jede Kopie, mit ihrem Bereich neben dem Namen. Eine Kopie, die nicht für die laufende Version ist, wird von ihr nicht validiert, da sie nicht wissen kann, was eine andere Version akzeptiert: Sie können sie bearbeiten und speichern, mit einer Warnung, dass nichts sie prüft.

---

## Wo ein Formular läuft

Der Typ eines Formulars bestimmt die Art von [Runner](../runners.html), auf dem sein Job läuft: ein AnsibleForms-Runner für `ansible`, ein AWX-Runner für `awx`, `aap` und `ascender` und ein Runner des eigenen Typs für `semaphore`, `rundeck` und `jenkins`.

- `runner: <name>` am Formular wählt einen Runner dieses Typs nach Namen; ohne diese Angabe läuft der Job auf dem Standard-Runner des Typs.
- Ein unter **Verbindungen > Runner** deaktivierter Runner lässt den Job fehlschlagen, egal ob das Formular ihn nennt oder er der Standard ist. Der Job weicht nie auf einen anderen Runner aus.
- Wenn eine der [Rollen](../repositories/roles.html#role-fields) des Benutzers die Liste `runners` enthält, darf der Job nur auf einem Runner laufen, den eine solche Rolle aufführt, sonst wird er abgelehnt. Rollen ohne diese Liste begrenzen nichts, und ein Admin wird nie begrenzt.

---

## In diesem Abschnitt

Die folgenden Seiten beschreiben die Formulareigenschaften im Detail:

| Seite | Inhalt |
|---|---|
| [Gemeinsame Eigenschaften](common.html) | Eigenschaften, die für alle Formulartypen gelten (`name`, `description`, `help`, `type`, `fields`) |
| [Ansible-Formulare](ansible.html) | Eigenschaften speziell für `type: ansible` |
| [AWX-Formulare](awx.html) | Eigenschaften speziell für `type: awx` |
| [Semaphore-Formulare](semaphore.html) | Eigenschaften speziell für `type: semaphore`, das eine Semaphore-Vorlage ausführt |
| [Rundeck-Formulare](rundeck.html) | Eigenschaften speziell für `type: rundeck`, das einen Rundeck-Job ausführt |
| [Jenkins-Formulare](jenkins.html) | Eigenschaften speziell für `type: jenkins`, das einen Jenkins-Job baut |
| [Mehrstufige Formulare](multistep.html) | Eigenschaften speziell für `type: multistep`, veraltet zugunsten von `workflow` |
| [Workflow-Formulare](workflow.html) | Eigenschaften speziell für `type: workflow`, das einen [Workflow](../workflows/) ausführt |
| [Wizard](wizard.html) | Die Eingaben eines Formulars auf mehrere Seiten verteilen (funktioniert mit jedem ausführbaren Formulartyp) |
| [Unterformular](subform.html) | Unterformulare verwenden nur die gemeinsamen Eigenschaften |
| [Genehmigungspunkte](approval.html) | Einen Job anhalten, bis er genehmigt wird (`approval`) |
| [Benachrichtigungen](notifications.html) | E-Mails und Kanalnachrichten bei Jobstatus oder Ereignissen senden (`notifications`) |
| [Aktionen bei Jobstatus](job-status-action.html) | Auf dem Formular reagieren, wenn ein Job seinen Status ändert (`onSubmit`, `onSuccess`, ...) |
