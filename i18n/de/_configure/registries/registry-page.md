---
layout: default
title: Die Seite einer Registry
parent: Registries
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# Die Seite einer Registry
{: .no_toc }

Die Tabs, die Laufzeitumgebungen, die sie nennen, und ihr Test
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabs

Die Seite einer Registry zeigt die Schritte ihres Dialogs als Tabs, dazu die Laufzeitumgebungen, die sie nennen:

| Tab | Was er enthält |
|---|---|
| Details | Den **Namen**, den die `registry` einer Laufzeitumgebung angibt, die **Beschreibung**, die **Adresse** und die **TLS-Prüfung**, dann **Aktiviert** |
| Anmeldedaten | Die **Anmeldedaten**, mit denen sie sich anmeldet, Anmeldedaten aus Verbindungen > Anmeldedaten vom Typ **Container-Registry**, oder keine für eine öffentliche Registry |
| Verwendet von | Die Laufzeitumgebungen, die in sie gepusht werden, mit der Anzahl auf dem Tab, siehe [Verwendet von](#used-by) |

Jeder Tab hat eine eigene Adresse, etwa `/settings/registries/<id>/used-by`, sodass ein Link oder ein Lesezeichen ihn öffnet. Die Suche in der
Titelzeile filtert alle Tabs gleichzeitig. Eine in einem [Git-Repository](../repositories/config-as-code.html) gehaltene Registry zeigt dieses
Repository oben in ihrem Tab **Details**.

**Aktiviert** und **TLS-Prüfung** sind Felder wie die anderen: Sie markieren die Seite als geändert und werden mit **Speichern** geschrieben. Im Tab
**Anmeldedaten** legt **Anmeldedaten hinzufügen** neue Anmeldedaten vom Typ **Container-Registry** an und wählt sie aus. Ein Passwort oder Token
wird nach dem Speichern nie wieder angezeigt: Ändern Sie es in den Anmeldedaten.

---

## Verwendet von

Der Tab **Verwendet von** listet die Laufzeitumgebungen des Designers auf, deren `registry` diese Registry nennt.

Eine Zeile öffnet diese Laufzeitumgebung im Designer. Gibt es keine, zeigt der Tab
**Keine Laufzeitumgebung wird in diese Registry gepusht**. Solange er eine auflistet, kann die Registry nicht gelöscht werden.

---

## Verbindung testen und Löschen

Die Schaltflächen oben rechts wirken auf die Registry, wie sie gespeichert ist.

**Verbindung testen** sendet eine Anfrage an die v2-API der Registry, `https://<host>/v2/`, mit Benutzer und Passwort oder Token ihrer Anmeldedaten.
Eine Registry, die ein Token verlangt, wird zuerst mit diesem Login nach einem gefragt. Ohne Anmeldedaten genügt eine Registry, die auf ihrer API
antwortet. Die Meldung sagt **&lt;name&gt;-Verbindung OK** oder warum es fehlschlug: `the registry refused the login` oder
`the registry needs a login: choose its credential`. Mit ausgeschalteter **TLS-Prüfung** wird das Zertifikat nicht geprüft.

**Löschen** fragt zuerst nach, löscht dann die Registry und kehrt zur Liste zurück. Es wird abgewiesen, solange eine Laufzeitumgebung sie nennt,
und nennt jede. Ihre Anmeldedaten bleiben unter **Verbindungen > Anmeldedaten**. Daneben speichert **Speichern** die Tabs Details und Anmeldedaten.
