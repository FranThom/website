---
layout: default
title: Registries
parent: Ausführungsumgebungen
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
translated_from: 969aeb901b8b1a6bb5ae029a5ae8e653d4d9a048
---

# Registries
{: .no_toc }

Wohin die Images der Ausführungsumgebungen gepusht und woher sie gezogen werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Benennen Sie ab 7.9.0 die Container-Registries, in die die Ausführungsumgebungen des Designers gepusht und aus denen sie gezogen werden.

---

## Funktionsweise

Ab 7.9.0 ist eine **Registry** eine eigene Verbindung, angelegt unter **Verbindungen > Registries**, direkt unter **Repositories**. Sie hat diese Felder:

| Feld | Was es ist |
|---|---|
| Name | Der Name, den die `registry` einer Ausführungsumgebung angibt, um in sie gepusht zu werden, etwa `ghcr` |
| Beschreibung | Wofür sie ist, optional |
| Adresse | Der Host der Registry, mit Port und Pfad, falls vorhanden: `ghcr.io/myorg`, `registry.example.com:5000` |
| TLS-Prüfung | Standardmäßig an: Das Zertifikat der Registry wird geprüft. Aus für eine Registry mit selbstsigniertem Zertifikat |
| Anmeldedaten | Optional: Anmeldedaten aus [Verbindungen > Anmeldedaten](credentials.html) vom Typ **Container-Registry**. Keine für eine öffentliche Registry |
| Aktiviert | Standardmäßig an. Ausgeschaltet wird nichts in sie gebaut und nichts aus ihr gezogen, siehe [Eine Registry ausschalten](#turning-a-registry-off) |

Eine Registry wird immer über https erreicht. Eine mit `https://` eingegebene Adresse wird ohne es gespeichert, jedes andere Schema, auch `http://`, wird abgewiesen. Mit ausgeschalteter **TLS-Prüfung** pusht und signiert ein [Builder](rte/builder.html) das Image, ohne das Zertifikat der Registry zu prüfen, und auch **Verbindung testen** prüft es nicht.

Anmeldedaten vom Typ **Container-Registry** sind nur ein Login: ein Benutzer und sein Passwort oder Token, ohne Adresse. Die Registry hält die Adresse, sodass ein Login mehreren Registries desselben Dienstes dienen kann. Eine Registry hat kein eigenes Geheimnis.

Eine [Ausführungsumgebung](rte/designer.html) nennt ihre Registry beim Namen, mit dem Pfad des Images darin und seinem Tag:

```yaml
runner_execution_environments:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Ein Build pusht das Image an die Adresse der Registry mit dem Login ihrer Anmeldedaten und gibt ihre TLS-Prüfung an den Builder weiter. Ein Job eines Formulars, das diese Ausführungsumgebung nennt (`executionEnvironment`), zieht das Image aus derselben Registry, mit demselben Login.

---

## Die Liste

Die Seite unter **Verbindungen > Registries** listet jede Registry mit diesen Spalten auf:

| Spalte | Bedeutung |
|---|---|
| Aktiviert | Ob Builds und Jobs sie verwenden dürfen, siehe [Eine Registry ausschalten](#turning-a-registry-off) |
| Name | Wie eine Ausführungsumgebung auf sie verweist, mit `registry: { name: <name> }` |
| Adresse | Ihr Host, mit Port und Pfad, falls vorhanden |
| Beschreibung | Wofür sie ist |

**Spalten** fügt **Verwendet von** hinzu, standardmäßig aus: wie viele Ausführungsumgebungen sie nennen (siehe [Verwendet von](#used-by)). Keine Spalte zeigt einen Benutzer oder ein Passwort: Der Login gehört zu ihren Anmeldedaten, unter **Verbindungen > Anmeldedaten**.

---

## Eine Registry hinzufügen

**Registry hinzufügen** öffnet einen Dialog in drei Schritten, wie der eines Runners.

| Schritt | Felder |
|---|---|
| Registry | **Name** und **Beschreibung**. Der Name ist erforderlich und eindeutig |
| Verbindung | **Adresse**, erforderlich: `registry.example.com`, `ghcr.io/myorg`. **TLS-Prüfung**, an: Schalten Sie sie für ein selbstsigniertes Zertifikat aus |
| Anmeldedaten | **Anmeldedaten**, optional: Anmeldedaten vom Typ **Container-Registry**. Nur diese werden angeboten; keine für eine öffentliche Registry |

Im Schritt **Anmeldedaten** öffnet **Anmeldedaten hinzufügen** den Dialog für neue Anmeldedaten vom Typ **Container-Registry** (siehe [Die Seite Anmeldedaten](credentials/list.html)) und wählt sie nach dem Speichern aus, sodass eine Registry und ihr Login in einem Zug angelegt werden. Diese Anmeldedaten fragen nach einem Benutzer und seinem **Passwort oder Token**, aber nach keiner Adresse.

---

## Das Zeilenmenü

Eine Zeile öffnet die eigene Seite der Registry, und ihr Menü bietet:

| Aktion | Was sie tut |
|---|---|
| Bearbeiten | Öffnet ihre Seite |
| Verbindung testen | Meldet sich mit dem Login ihrer Anmeldedaten an der v2-API der Registry an und meldet, ob es funktioniert hat |
| Aktivieren oder Deaktivieren | Schaltet sie sofort ein oder aus, je nachdem, was zutrifft |
| Löschen | Löscht die Registry nach einer Bestätigung. Abgewiesen, solange eine Ausführungsumgebung sie nennt; ihre Anmeldedaten bleiben |

---

## Die Seite einer Registry

Die Seite einer Registry zeigt die Schritte ihres Dialogs als Tabs, dazu die Ausführungsumgebungen, die sie nennen:

| Tab | Was er enthält |
|---|---|
| Details | Den **Namen**, den die `registry` einer Ausführungsumgebung angibt, die **Beschreibung**, die **Adresse** und die **TLS-Prüfung**, dann **Aktiviert** |
| Anmeldedaten | Die **Anmeldedaten**, mit denen sie sich anmeldet, Anmeldedaten aus Verbindungen > Anmeldedaten vom Typ **Container-Registry**, oder keine für eine öffentliche Registry |
| Verwendet von | Die Ausführungsumgebungen, die in sie gepusht werden, mit der Anzahl auf dem Tab, siehe [Verwendet von](#used-by) |

Jeder Tab hat eine eigene Adresse, etwa `/settings/registries/<id>/used-by`, sodass ein Link oder ein Lesezeichen ihn öffnet. Die Suche in der Titelzeile filtert alle Tabs gleichzeitig. Eine in einem [Git-Repository](repositories/config-as-code.html) gehaltene Registry zeigt dieses Repository oben in ihrem Tab **Details**.

**Aktiviert** und **TLS-Prüfung** sind Felder wie die anderen: Sie markieren die Seite als geändert und werden mit **Speichern** geschrieben. Im Tab **Anmeldedaten** legt **Anmeldedaten hinzufügen** neue Anmeldedaten vom Typ **Container-Registry** an und wählt sie aus. Ein Passwort oder Token wird nach dem Speichern nie wieder angezeigt: Ändern Sie es in den Anmeldedaten.

---

## Verwendet von

Der Tab **Verwendet von** listet die Ausführungsumgebungen des Designers auf, deren `registry` diese Registry nennt. Eine Zeile öffnet diese Ausführungsumgebung im Designer. Gibt es keine, zeigt der Tab **Keine Ausführungsumgebung wird in diese Registry gepusht**. Solange er eine auflistet, kann die Registry nicht gelöscht werden.

---

## Verbindung testen und Löschen

Die Schaltflächen oben rechts wirken auf die Registry, wie sie gespeichert ist. **Verbindung testen** sendet eine Anfrage an die v2-API der Registry, `https://<host>/v2/`, mit Benutzer und Passwort oder Token ihrer Anmeldedaten. Eine Registry, die ein Token verlangt, wird zuerst mit diesem Login nach einem gefragt. Ohne Anmeldedaten genügt eine Registry, die auf ihrer API antwortet. Die Meldung sagt **&lt;name&gt;-Verbindung OK** oder warum es fehlschlug: `the registry refused the login` oder `the registry needs a login: choose its credential`. Mit ausgeschalteter **TLS-Prüfung** wird das Zertifikat nicht geprüft.

**Löschen** fragt zuerst nach, löscht dann die Registry und kehrt zur Liste zurück. Es wird abgewiesen, solange eine Ausführungsumgebung sie nennt, und nennt jede. Ihre Anmeldedaten bleiben unter **Verbindungen > Anmeldedaten**. Daneben speichert **Speichern** die Tabs Details und Anmeldedaten.

---

## Eine Registry ausschalten

Eine ausgeschaltete Registry bleibt unverändert erhalten, aber nichts verwendet sie, bis sie wieder eingeschaltet wird. Schalten Sie sie mit **Deaktivieren** im Zeilenmenü sofort aus, oder mit dem Schalter **Aktiviert** am Ende ihres Tabs **Details**, der erst mit **Speichern** geschrieben wird. Solange sie aus ist, werden ein Build einer Ausführungsumgebung, die sie nennt, ein Job, dessen Image aus ihr gezogen wird, und ihr **Verbindung testen** abgewiesen, jeweils mit `The registry '<name>' is disabled`. Eine andere Registry wird nie an ihrer Stelle genommen.

---

## Verwendete Anmeldedaten

Anmeldedaten, mit denen sich eine Registry anmeldet, sind in Verwendung, wie die, mit denen sich eine Datenbank verbindet. Sie können nicht gelöscht oder umbenannt werden, solange eine Registry sie nennt, und der Tab **Verwendet von** ihrer Seite listet die Registries auf (siehe [Verwendete Anmeldedaten](credentials.html#credentials-in-use)). Das Löschen einer Registry lässt ihre Anmeldedaten unverändert.

Eine Registry selbst kann nicht gelöscht werden, solange eine Ausführungsumgebung sie nennt: Die Ablehnung nennt jede. Nennen Sie dort zuerst eine andere Registry.

---

## Wer Registries verwaltet

Die Registries folgen den Rollenoptionen der anderen Verbindungen. Die Liste, die Seite einer Registry und ihre API brauchen die Rollenoption `showSettings` oder `showConnectionsSettings`. Anmeldedaten vom Typ **Container-Registry** darf nur ein Admin ändern und nennen, wie die eines Runners (siehe [Wer Anmeldedaten ändern darf](credentials.html#who-may-change-a-credential)): Nur ein Admin kann eine Registry sich mit solchen anmelden lassen oder die Adresse einer Registry ändern, die solche nennt, da ihr Login dann an diese Adresse ginge. Ein anderer Benutzer darf eine Registry mit den Anmeldedaten, die sie bereits nennt, erneut speichern.

Eine im [Config-Seed](seed/) deklarierte Registry ist auf ihrer Seite schreibgeschützt: Ändern Sie sie stattdessen in der Seed-Datei.

---

## Der Config-Seed

Ein Seed deklariert seine Registries in einem Abschnitt `registries:`, angewendet nach den Anmeldedaten, die sie nennen. Jeder Eintrag hat einen `name` und eine `url` und optional eine `description`, eine `credential` vom Typ registry, `tls_verify` (an, wenn nicht anders angegeben) und `enabled` (`false` schaltet sie aus). Die Anmeldedaten können aus dem Abschnitt `credentials` desselben Seeds stammen oder in der App angelegt sein:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name an execution environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

Siehe das vollständige [Beispiel](seed/example.html) und [Verwaltete Objekte](seed/managed-objects.html) dazu, wie der Seed übernimmt, was er deklariert.

---

## In einem Git-Repository

Ein Repository mit der Verwendung **Registries** (`use_for_registries`) hält die Registries, wie die anderen Verbindungen, die es halten kann. Jeder Eintrag einer Liste `controller_registries:` in einer beliebigen YAML-Datei dieses Repositorys ist ein Eintrag des Abschnitts `registries:` des Seeds. Ein Eintrag, dessen Anmeldedaten noch nicht da sind, wartet und wird erneut gelesen, wenn die Anmeldedaten das nächste Mal gezogen werden. Ein Eintrag, den eine Ausführungsumgebung noch nennt, kann nicht entfernt werden. Siehe [Konfiguration in git](repositories/config-as-code.html#registries).

---

## Die REST-API

Skripte verwalten die Registries über die [REST-API](api/), unter `/api/v2/registry`, mit denselben Rollenoptionen wie die Seite.

| Aufruf | Was er tut |
|---|---|
| `GET /api/v2/registry` | Listet die Registries auf, jede mit der Anzahl der Ausführungsumgebungen, die sie nennen (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Liefert die Registry dieses Namens |
| `GET /api/v2/registry/<id>` | Liefert eine Registry, mit den Ausführungsumgebungen, die sie nennen (`used_by`) |
| `POST /api/v2/registry` | Fügt eine Registry hinzu: ihren `name` und ihre `url` und optional `description`, `credential`, `tls_verify` und `enabled` |
| `PUT /api/v2/registry/<id>` | Ändert eine Registry |
| `DELETE /api/v2/registry/<id>` | Löscht eine Registry, abgewiesen, solange eine Ausführungsumgebung sie nennt; ihre Anmeldedaten bleiben |
| `POST /api/v2/registry/<id>/check` | Testet sie: meldet sich mit dem Login ihrer Anmeldedaten an ihrer v2-API an |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Eine ungültige Adresse oder eine `credential`, die nicht existiert oder nicht vom Typ registry ist, wird mit `400` abgewiesen.
