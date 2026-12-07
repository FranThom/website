---
layout: default
title: Rollen
parent: Git-Repositories
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: d8f1e94b5f472de55673a33593062db118cf8d52
---

# Rollen
{: .no_toc }

Benutzer und Gruppen Rollen zuordnen, in git unter controller_roles: gehalten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins: Die Rollen sagen, wer sich anmelden darf, welche Formulare jeder Benutzer sieht und ausführt und was er sonst in der App tun darf.

---

## Die Rollen in einem Repository

Die Rollen sind eine Liste unter `controller_roles:`, gelesen aus dem Repository mit dem Verwendungstyp **Rollen**, höchstens einem.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Der Verwendungstyp **Rollen** steht unter **Zugriff** im Schritt **Verwendung** eines Repositorys (siehe [Die Verwendungstypen](config-as-code.html#the-usage-types)). Jede YAML-Datei des Repositorys, mit beliebigem Namen in beliebigem Ordner, die `controller_roles:` auf oberster Ebene liefert, enthält Rollen: Eine Datei kann alle enthalten, oder sie können über mehrere verteilt sein und werden in der Reihenfolge ihrer Dateien bereitgestellt. Eine Rolle wird an ihrem Namen erkannt, daher kommt sie einmal vor, in einer Datei.

Jede Rolle wird für sich geprüft: Eine ungültige wird allein abgelehnt, bis dahin gilt ihre zuletzt gelesene Version, und die anderen werden bereitgestellt. Eine Rolle, die eine lokale Gruppe oder einen lokalen Benutzer, einen Runner oder einen Secret Store nennt, den es nicht gibt, wird so bereitgestellt, wie sie ist, und der Name wird auf der Seite des Repositorys und in seiner Pull-Ausgabe genannt, sodass ein Tippfehler nicht unbemerkt bleibt. Die Rollen `admin` und `default` gibt es immer: Eine, die ein Pull nicht mehr liefert, behält ihre letzte Version, sonst enthält `admin` `local/admins` und `default` nichts außer den Standardwerten der App.

Ohne Repository für sie sind die Rollen die der Basiskonfiguration: ihre Kopie in der Datenbank oder die Datei unter [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (siehe [Wo die Basiskonfiguration gelesen wird](../customization/configuration.html#where-the-base-configuration-is-read-from)). **Rollen** für ein Repository einzuschalten schreibt sie hinein, wo sie auf seinen **Push** warten (siehe [Eine Verwendung ein- oder ausschalten](config-as-code.html#turning-a-usage-on-or-off)).

---

## Felder einer Rolle

Jeder Eintrag von `controller_roles:` hat diese Felder; eine Rolle nennt mindestens eine Gruppe oder einen Benutzer, die Rolle `default` ausgenommen.

| Feld | Was es enthält |
|---|---|
| `name` | Der Name der Rolle, eindeutig unter den Rollen; ein Formular nennt ihn in seinen `roles` |
| `description` | Wofür die Rolle da ist, in der Liste der Rollen angezeigt |
| `groups` | Die Gruppen, deren Mitglieder die Rolle erhalten, jede mit ihrem Präfix: `local/operators`, `ldap/Domain Admins` |
| `users` | Die Benutzer, die die Rolle erhalten, jeder mit seinem Präfix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Was die Benutzer der Rolle tun dürfen, siehe [Rollenoptionen](#role-options) |
| `credentials` | Die Anmeldedaten, die die Benutzer der Rolle verwenden dürfen, als reguläre Ausdrücke für den ganzen Namen (ab 7.0.0) |
| `secretStores` | Die Secret Stores, die die Benutzer der Rolle inline lesen dürfen, nach Name (ab 7.0.0) |
| `runners` | Die Runner, auf denen die Jobs der Rolle laufen dürfen, nach Name (ab 7.0.0) |

Ein Benutzer, von dessen Rollen keine `credentials` auflistet, darf alle Anmeldedaten verwenden. Sobald eine seiner Rollen sie auflistet, darf er verwenden, was irgendeine der Rollen erlaubt, die sie auflisten, und die Rolle `admin` ist nie eingeschränkt; `__self__` ist die eigene Datenbank von AnsibleForms. Ein Start, der Anmeldedaten braucht, die die Rollen nicht erlauben, wird abgelehnt, bevor der Job angelegt wird. `secretStores` und `runners` werden über die Rollen auf dieselbe Weise kombiniert: `runners` begrenzt den `runner` des Formulars oder den Standard-Runner, wenn es keinen nennt.

---

## Wer eine Rolle erhält

Eine Rolle nennt ihre Mitglieder mit ihrer Quelle und ihrem Namen, und ein Benutzer erhält jede Rolle, die ihn oder eine seiner Gruppen nennt.

| Präfix | Nennt | Zuordnung |
|---|---|---|
| `local/` | Einen lokalen Benutzer oder eine lokale Gruppe | [Lokale Konten](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Einen LDAP-Benutzer an seinem Benutzernamen, eine Gruppe an ihrem CN, beides mit Groß- und Kleinschreibung | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Einen Microsoft-Entra-ID-Benutzer an seinem UPN, eine Gruppe an ihrer Objekt-ID (bevorzugt) oder ihrem Anzeigenamen | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Einen OIDC-Benutzer an seinem `preferred_username`, eine Gruppe so, wie der Groups-Claim des Anbieters sie liefert | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, das Entra-ID-Präfix vor 7.3, funktioniert weiterhin wie `entraid/`, veraltet und ab 8.0 entfernt; die App schreibt `entraid/`. Ein [JWT](../authentication/jwt.html)-Bearer-Token wird wie eine OIDC-Anmeldung zugeordnet. Wie eine Anmeldung die Gruppen eines Benutzers findet, beschreibt [Vom Benutzer zu den Rollen](../authentication/#from-user-to-roles), und die Ansichten [Konto](../profile/account.html) und [Berechtigungen](../profile/permissions.html) des Profils zeigen jedem Benutzer, was er erhalten hat.

---

## Die Rollen admin und default

Jeder Satz von Rollen hat eine Rolle `admin` und eine Rolle `default`, und die Rollenseite zeigt beide als **Erforderlich**: Ein Speichern ohne eine von ihnen wird abgelehnt. Die Mitglieder von `admin` sind Admins: jedes Formular, der Designer, die Einstellungen und die Benutzer. Eine Rolle mit anderem Namen macht ihre Mitglieder mit der [Option `admin`](#role-options) ebenfalls zu Admins, sodass ein Team seine eigene Benennung behält (`platformAdmins`, `infra_admins`). Können die Rollen gar nicht gelesen werden, erhalten die Mitglieder von `local/admins` trotzdem die Rolle `admin`, damit sie sich anmelden und sie reparieren können.

Jeder angemeldete Benutzer hat die Rolle `default`, daher steht ein Formular mit `roles: [default]` jedem offen, der sich anmelden kann. Es gibt keinen anonymen Zugriff: Niemand erhält diese Rolle, ohne sich anzumelden. Sie nennt keine Gruppen und keine Benutzer, da sie bereits für alle gilt, und ihre `options` sind die Standardwerte für alle, wie unter [Rollenoptionen](#role-options) beschrieben.

`default` hieß vor 7.0.0 `public`, und der alte Name funktioniert weiterhin:

- **In einem Formular** passt `roles: [public]` weiterhin zu jedem Benutzer, Formulare brauchen keine Änderung.
- **In der Basiskonfiguration** wird eine Rolle `public` beim Laden in `default` umbenannt, nach einer Sicherung.
- **In einem ytt-Template** wird die Rolle nur im Ergebnis umbenannt, mit einer Warnung; 8.0 lehnt `public` dort ab.

Ein Satz von Rollen mit sowohl einer Rolle `default` als auch einer Rolle `public` wird abgelehnt, da es dieselbe Rolle ist.

---

## Die Rollen in der App bearbeiten

Die Rollen werden auch unter **Einstellungen > Zugriff > Rollen** bearbeitet, und ein Speichern schreibt sie dorthin zurück, woher sie gelesen werden. **Rolle hinzufügen** öffnet den Assistenten **Neue Rolle**, ab 7.8.0 in vier Schritten:

| Schritt | Was er abfragt |
|---|---|
| **Details** | Den Namen, eindeutig unter den Rollen, und die Beschreibung. **Weiter** wartet auf einen Namen, den keine andere Rolle hat |
| **Berechtigungen** | Die [Rollenoptionen](#role-options) in ihren vier Gruppen, ausgehend von den Standardwerten für alle |
| **Benutzer** | Die Benutzer, die die Rolle nennt, jeder mit **Benutzer hinzufügen** ausgewählt |
| **Gruppen** | Die Gruppen, die die Rolle nennt, jede mit **Gruppe hinzufügen** ausgewählt |

**Speichern** im letzten Schritt fügt die Rolle hinzu und speichert die Rollen; wird das Speichern abgelehnt, bleibt der Assistent offen und nichts wird hinzugefügt. Eine Zeile der Liste öffnet die Seite der Rolle mit ihren Tabs **Details** (Name, Beschreibung und Berechtigungen), **Benutzer**, **Gruppen** und **Formulare**. **Rolle hinzufügen** ist deaktiviert, solange die Rollen nicht von der Seite gespeichert werden können, etwa wenn sie aus einem ytt-Template stammen.

Ein Benutzer mit Zugriff auf die Einstellungen ändert die Rollen, aber nur ein Admin ändert, wen die Rolle `admin` zum Admin macht, und kein Speichern darf dem speichernden Admin die Admin-Rechte nehmen. Ein Speichern wird abgelehnt, solange jemand die [Designer-Sperre](../designer/lock.html) hält.

Mit einem Repository für die Rollen schreibt ein Speichern nur die geänderten Rollen, jede in ihre eigene Datei, wobei die Kommentare und die anderen Einträge erhalten bleiben, und die Änderung wartet auf den **Push** des Repositorys. Es wird abgelehnt, solange das Repository nicht geklont ist, solange seine Rollen ein ytt-Template sind oder solange git eine Rolle enthält, die die App ablehnt: Korrigieren Sie sie zuerst in git.

---

## Rollenoptionen

Die `options` einer Rolle schalten Funktionen für ihre Mitglieder ein oder aus. Die Seite der Rolle zeigt sie in vier Gruppen, jede Option mit einem (i), das sagt, was sie gewährt, derselbe Text, den die Ansicht **Berechtigungen** des Profils zeigt:

| Option | Erlaubt dem Benutzer | Standard |
|---|---|---|
| **Einstellungen** | | |
| `showSettings` | Jede Einstellungsseite sehen und ändern; das Serverprotokoll und die Backups haben eigene Optionen | Nur Admins |
| `showAppearanceSettings` | Die Erscheinungsbild-Einstellungen ändern, ohne die übrigen Einstellungen (ab 7.3.0) | Aus |
| `showConnectionsSettings` | Die Verbindungs-Einstellungen verwalten (Anmeldedaten, Runner und mehr), ohne die übrigen Einstellungen (ab 7.3.0) | Aus |
| `showLogs` | Das Serverprotokoll sehen | Nur Admins |
| `showAuditLog` | Das Audit-Protokoll sehen, ohne die übrigen Einstellungen (ab 7.3.0) | Nur Admins |
| `allowBackupOps` | Die Datenbank sichern und wiederherstellen | Nur Admins |
| **Designer** | | |
| `showDesigner` | Den Designer sehen und verwenden | Nur Admins |
| `allowFormDesign` | Die Formulare, die Kategorien und die Konstanten im Designer bearbeiten. Ohne sie nur lesen (ab 7.3.0) | Ein |
| `designAllForms` | Jedes Formular im Designer sehen und bearbeiten. Ohne sie nur die Formulare der Rollen des Benutzers (ab 7.5.0) | Ein |
| `allowPlaybookDesign` | Die Playbooks im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `designAllPlaybooks` | Jedes Playbook im Designer sehen und bearbeiten. Ohne sie nur die, die die Formulare des Benutzers verwenden oder noch kein Formular verwendet (ab 7.5.0) | Ein |
| `allowWorkflowDesign` | Die Workflows im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `designAllWorkflows` | Jeden Workflow im Designer sehen und bearbeiten. Ohne sie nur die, die die Formulare des Benutzers verwenden oder noch kein Formular verwendet (ab 7.5.0) | Ein |
| `allowInventoryDesign` | Die Inventare im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `allowVarsFileDesign` | Die Variablendateien im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `allowRteDesign` | Die [Ausführungsumgebungen](../rte/designer.html) im Designer bearbeiten. Ohne sie nur lesen (ab 7.8.0) | Ein |
| `allowRteBuild` | Die Ausführungsumgebungen auf einem [Builder](../rte/builder.html) bauen (ab 7.8.0) | Nur Admins |
| `manageBuilders` | Die Builder hinzufügen, genehmigen, ablehnen und entfernen (ab 7.8.0) | Nur Admins |
| **Jobs** | | |
| `showJobs` | Die Seite Jobs sehen | Ein |
| `showAllJobLogs` | Die Jobs jedes Benutzers sehen, nicht nur die eigenen | Nur Admins |
| `manageAllJobs` | Die Jobs jedes Benutzers abbrechen, löschen und neu starten; Löschen und Neustarten brauchen zusätzlich die beiden Optionen unten (ab 7.3.0) | Nur Admins |
| `showExtravars` | Die Extravars eines Formulars und eines Jobs sehen | Ein |
| `showDebugButtons` | Die Debug-Buttons eines Formulars sehen | Ein |
| `showArtifacts` | Die Artefakte eines Jobs sehen: was ein AWX-Job zurückgibt oder was ein Playbook mit `set_stats` gesammelt hat | Ein |
| `allowVerboseMode` | Jobs im ausführlichen Modus ausführen | Ein |
| `allowJobRelaunch` | Einen Job mit den Formulardaten eines früheren Laufs neu starten | Nur Admins |
| `allowJobDeletion` | Jobs löschen: die eigenen oder mit `manageAllJobs` die aller Benutzer. Ohne sie bleibt der Job-Verlauf vollständig (ab 7.3.0) | Ein |
| `allowScheduledJobs` | Wiederkehrende und einmalige Zeitpläne erstellen und verwalten, auf der Seite **Zeitpläne** (siehe die Warnung unten) | Nur Admins |
| `allowPlannedJobs` | Einen Job einplanen, der einmal zu einer festgelegten Zeit läuft (**Später ausführen**) | Ein |
| `allowStoredJobs` | Die Daten eines Formulars speichern und später wieder laden | Ein |
| `allowStoredJobsShare` | Einen [gespeicherten Job](../jobs/stored-jobs.html) mit anderen Benutzern teilen, die ihn aus dem Formular laden; er bleibt der eigene (ab 7.5.0) | Nur Admins |
| `allowStoredJobsViewAll` | Die gespeicherten Jobs sehen und laden, die andere Benutzer geteilt haben (ab 7.5.0) | Nur Admins |
| `allowFileUploads` | Dateien über die Dateifelder eines Formulars hochladen (ab 7.3.0) | Ein |
| **Zugang und Integrationen** | | |
| `admin` | Admin sein wie die Mitglieder der Rolle `admin`: jedes Formular, der Designer, die Einstellungen und die Benutzer (ab 7.6.0) | Aus; für `admin` immer ein, für `default` nie |
| `allowLogin` | Sich bei AnsibleForms anmelden | Ein |
| `allowChat` | Den [Chat-Assistenten](../chat/) verwenden, wenn er aktiviert ist | Ein |
| `allowMcp` | Den [MCP-Server](../mcp/) von einem KI-Agenten aus verwenden, wenn er aktiviert ist | `allowChat` der Rolle |
| `allowApiTokens` | [API-Token](../profile/api-token.html) für Skripte erstellen, bis zur längsten Laufzeit, die die Instanz erlaubt (ab 7.3.0) | Nur Admins |
| `extendedTokenExpiration` | Auch API-Token erstellen, die nie ablaufen; erfordert `allowApiTokens` | Aus |

Manche Optionen schließen andere ein, und die Seite der Rolle zeigt die eingeschlossenen eingeschaltet und ausgegraut:

- **`showSettings`** gewährt auch `showAppearanceSettings`, `showConnectionsSettings` und `showAuditLog`.
- **`manageAllJobs`** gewährt auch `showAllJobLogs`, da man die Jobs aller Benutzer sehen muss, um sie zu bearbeiten.
- **Die Design-Optionen** zählen nur mit `showDesigner`, und `extendedTokenExpiration` nur mit `allowApiTokens`.

Bis 7.2.0 ließ `showAllJobLogs` einen Benutzer auch die angezeigten Jobs abbrechen und löschen; ab 7.3.0 braucht das `manageAllJobs`. Eine Rolle aus der Zeit vor 7.3.0 mit `extendedTokenExpiration` und ohne `allowApiTokens` erhält `allowApiTokens`, sodass sie ihre Token behält.

`designAllForms`, `designAllPlaybooks` und `designAllWorkflows` sind für Admins immer eingeschaltet, und was der Designer einem Benutzer ohne sie zeigt, beschreibt [Eingeschränkte Designer](../designer/#limited-designers).

`admin` macht die Benutzer einer Rolle zu Admins, egal wie die Rolle heißt: Sie erhalten bei der Anmeldung die Rolle `admin` mit deren Standardwerten. Nur ein Admin schaltet es für eine Rolle mit Mitgliedern ein oder fügt einer solchen Rolle Mitglieder hinzu, und ein Speichern der Rollen, das dem speichernden Admin die Admin-Rechte nehmen würde, wird abgelehnt.

**Nur Admins** bedeutet eingeschaltet für Benutzer mit der Rolle `admin` und ausgeschaltet für alle anderen. Passt ein Benutzer zu mehreren Rollen, werden die Optionen wie folgt kombiniert:

- **Zwischen den Rollen des Benutzers** ist eine Option nur an, wenn jede Rolle, die sie setzt, zustimmt: Ein explizites `false` gewinnt.
- **Die Rolle `default`** ergänzt die Optionen, die keine andere Rolle des Benutzers setzt, als Standardwerte für alle.
- **Nirgends gesetzte Optionen** übernehmen den Standard aus der Tabelle.

`showExtraVars` mit großem V wird als andere Schreibweise von `showExtravars` akzeptiert; ist eine der beiden Schreibweisen `false`, ist die Option ausgeschaltet.

{: .warning }
> Behandeln Sie `allowScheduledJobs` als Option auf Admin-Ebene. Zeitpläne gehören nicht dem Benutzer, der sie erstellt hat: Jeder Benutzer mit der Option sieht alle Zeitpläne und kann sie ändern. Ein Zeitplan läuft außerdem mit Admin-Rechten, für jedes Formular, unabhängig von den eigenen Zugriffsrechten des Erstellers. Gewähren Sie sie nur Rollen, denen Sie wie Admins vertrauen würden.

{: .warning }
> `allowLogin: false` auf der Rolle `default` sperrt jeden Benutzer aus, dessen andere Rollen nicht `allowLogin: true` setzen, einschließlich der Admins. Gewähren Sie sie den Rollen, die sich anmelden müssen, wieder, bevor Sie speichern.
