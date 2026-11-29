---
layout: default
title: Ein Repository hinzufügen
parent: Git-Repositories
nav_order: 1
translated_from: 8ca8c4cfcf31ad82473adb945ea594e34326d99c
---

# Ein Repository hinzufügen
{: .no_toc }

Die Seite Repositories, jedes Feld eines Repositorys, und eines im Config-Seed deklarieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Seite Repositories

Repositories werden unter **Einstellungen > Verbindungen > Repositories** verwaltet, was die [Rollenoption](../config/roles.html#role-options) `showSettings` oder, ab 7.3.0,
`showConnectionsSettings` braucht. Manche Änderungen sind einem Admin vorbehalten, siehe [unten](#who-may-change-a-repository).

![Repositories](../assets/screenshots/git.jpg)

Die Liste zeigt **Aktiviert** (ab 7.9.0), **Name**, **Branch**, **Head** (der kurze Hash des ausgecheckten Commits), **Beschreibung**,
**Pull** und **Push**. Der Tab **Details** eines Repositorys zeigt dieselben Pull- und Push-Badges über seinem Head:

| Spalte | Was sie sagt |
|---|---|
| **Pull** | Der letzte Clone, Pull oder Reset: **Läuft**, während git arbeitet, dann **Erfolgreich** oder **Fehlgeschlagen**; ein Strich vor dem ersten |
| **Push** | **Fehlgeschlagen**, wenn der letzte Push fehlgeschlagen ist; **Ausstehende Änderungen**, wenn hier vom Designer gespeicherte Änderungen noch nicht zum Remote gepusht sind; **Erfolgreich**, wenn nichts wartet; ein Strich vor dem ersten Push |

**Erfolgreich** in der Spalte Push bedeutet nur, dass nichts auf einen Push wartet: Das Remote kann trotzdem neuere Commits enthalten, die ein
Pull holt. Das Menü jeder Zeile enthält folgende Aktionen:

| Aktion | Was sie macht |
|---|---|
| **Bearbeiten** | Die Felder unten ändern |
| **Pull** | Das Repository klonen oder pullen, wenn die Arbeitskopie schon existiert |
| **Push** | Die Arbeitskopie committen und pushen; nur bei Repositories mit einem angehakten Verwendungstyp, und nur aktiv, solange es noch nicht gepushte Änderungen gibt |
| **Zurücksetzen** | Die Arbeitskopie löschen und neu klonen, wodurch lokale Änderungen verworfen werden |
| **Anmeldeinformationen ändern** | Den Tab **Anmeldedaten** des Repositorys öffnen, um die Anmeldedaten zu wählen, die git verwendet |
| **Aktivieren** oder **Deaktivieren** | Schaltet es sofort ein oder aus, je nachdem, was zutrifft (ab 7.9.0), siehe [Ein Repository ausschalten](#turning-a-repository-off) |
| **Ausgabe des letzten Pulls anzeigen** | Die Ausgabe von git beim letzten Clone, Pull oder Reset anzeigen, mit maskiertem Passwort |
| **Ausgabe des letzten Pushs anzeigen** | Die Ausgabe von git beim letzten Push anzeigen, mit maskiertem Passwort |
| **Löschen** | Den Eintrag und seine Arbeitskopie unter `REPO_PATH` entfernen; nur für Admins |

**Alle pullen** über der Liste pullt alle Repositories auf einmal, ausgeschaltete ausgenommen. Ab 7.9.0 hat jede Zeile ein Kontrollkästchen: Die
angehakten Zeilen werden zusammen gelöscht, außer einem Repository, das Objekte der App enthält, dessen Löschen in seiner Zeile eine eigene Frage stellt.

Auf einem Repository läuft immer nur eine git-Operation gleichzeitig. Eine zweite wird mit
`Repository '<name>' not found or already running, try again later` abgelehnt.

---

## Ein Repository hinzufügen

Klicken Sie auf **Repository hinzufügen**: Ein Wizard fragt die Felder in vier Schritten ab (**Repository**, **Anmeldedaten**, **Verwendung**, **Pull-Zeitplan**),
und AnsibleForms startet den Clone im Hintergrund, sobald Sie speichern.

![Repository bearbeiten](../assets/screenshots/git-edit.jpg)

| Feld | Erforderlich | Bedeutung |
|---|---|---|
| **Name** | ja | Der Ordnername unter `REPO_PATH`; Buchstaben, Ziffern, Bindestrich, Unterstrich und Punkt |
| **Branch** | ja | Der Branch, der geklont, gepullt und gepusht wird, zum Beispiel `main`; ab 7.3.0 erforderlich. Nur ein Repository aus dem Config-Seed darf ihn weglassen, um den Standard-Branch des Remotes zu klonen |
| **Anmeldedaten** | nein | Anmeldedaten aus [Verbindungen > Anmeldedaten](../credentials.html) mit dem Passwort oder Token, das git verwendet, der Benutzer optional; **Anmeldedaten hinzufügen** erstellt welche |
| **URI** | ja | Das Remote, `https://...` oder SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Geplanten Pull aktivieren** | nein | Das Repository nach Zeitplan pullen |
| **Pull-Zeitplan** | nein | Wann gepullt wird, als Cron-Ausdruck; erscheint, sobald der geplante Pull aktiviert ist |
| **Beschreibung** | ja | Eine frei wählbare Beschreibung |
| **Verwendung** | nein | Die Verwendungstypen, was das Repository enthält: je ein Kontrollkästchen, unter sechs Überschriften, siehe [Konfiguration in git](config-as-code.html#the-usage-types) |
| **Beim Start der App pullen** | nein | Das Repository bei jedem Start von AnsibleForms klonen oder pullen |
| **Aktiviert** | nein | Ab 7.9.0, am Ende der **Details** seiner Seite, standardmäßig an: siehe [Ein Repository ausschalten](#turning-a-repository-off) |

Das Umbenennen eines Repositorys verschiebt seine Arbeitskopie in den neuen Ordner und seinen Pull-Zeitplan mit. Ein Repository aus der Zeit
vor 7, das noch einen eigenen Benutzer hat, sagt das auf seinem Tab **Anmeldedaten**: Wählen Sie Anmeldedaten, um ihn zu ersetzen.

---

## Ein Repository ausschalten

Ab 7.9.0 behält ein ausgeschaltetes Repository seine Einstellungen und seine Arbeitskopie, aber die App pullt es nicht und liest nichts daraus.

Schalten Sie es mit **Deaktivieren** im Zeilenmenü sofort aus, oder mit dem Schalter **Aktiviert** am Ende seines Tabs **Details**, der erst mit
**Speichern** geschrieben wird. Solange es aus ist:

- wird es nicht gepullt: nicht nach seinem Zeitplan, nicht beim Start, nicht von **Alle pullen**, und ein **Pull**, **Push** oder **Zurücksetzen** wird
  abgelehnt mit der Meldung `The repository '<name>' is disabled`;
- wird nichts daraus gelesen: seine Formulare, Playbooks, Inventare, Workflows, Rollen, Kategorien, Konstanten, Laufzeitumgebungen und die
  Objekte seiner Verwendungstypen bleiben außen vor, als gäbe es sie nicht;
- wird nichts hineingespeichert: Ein Speichern des Designers oder eines Objekts, das es enthält, wird abgelehnt, mit einer entsprechenden Meldung.

Wieder eingeschaltet, wird es sofort im Hintergrund gepullt oder geklont, wenn es das nie war. Ein ausgeschaltet hinzugefügtes Repository wird nicht geklont,
bis es eingeschaltet wird.

---

## Wer ein Repository ändern darf

Der Inhalt eines Repositorys wird zu dem, was AnsibleForms lädt und ausführt, daher kann ab 7.3.0 ein Benutzer ohne die Rolle `admin` nicht mehr:

- ein Repository hinzufügen oder löschen;
- seine **URI** oder seinen **Branch** ändern;
- einen seiner Verwendungstypen an- oder abhaken.

Er kann weiterhin Beschreibung, Pull-Zeitplan und Anmeldedaten ändern sowie es pullen, pushen oder zurücksetzen. Anmeldedaten, die ein Runner,
eine Verbindung oder eine Anmeldemethode verwendet, kann er nicht auswählen; die Ablehnung nennt sie und sagt nichts darüber, was sie enthalten.

---

## Repositories im Config-Seed deklarieren

Repositories lassen sich auch im [Config-Seed](../seed/) deklarieren, sodass eine neue Instanz sie bei ihrem ersten Start klont.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Die Felder sind die der Seite, einschließlich `credential` (Anmeldedaten aus dem Seed oder der App), `rebase_on_start` (**Beim Start der App
pullen**) und `cron` (der Pull-Zeitplan); `user` und `password` werden statt Anmeldedaten weiterhin akzeptiert. Ein
per Seed angelegtes Repository ist in der Oberfläche schreibgeschützt und wird beim Start neu geklont, wenn seine Arbeitskopie fehlt; siehe
[Verwaltete Objekte](../seed/managed-objects.html).

Ein Repository mit `enabled: false` ist ausgeschaltet, und der Eintrag `controller_repositories:` eines Repositorys schreibt es, wenn es aus ist.
Jeder Verwendungstyp ist ein Flag `use_for_<type>`, etwa `use_for_credentials`. Seit 7.8.0 ist `use_for_config` ein veralteter Alias von
`use_for_roles`, `use_for_categories` und `use_for_constants`, der noch mit einer Warnung gelesen und in 8.0 entfernt wird.
