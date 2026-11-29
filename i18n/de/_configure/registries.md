---
layout: default
title: Registries
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# Registries
{: .no_toc }

Die Container-Registries, in die Laufzeitumgebungen gepusht werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Benennen Sie ab 7.9.0 die Container-Registries, in die die Laufzeitumgebungen des Designers gepusht und aus denen sie gezogen werden.

---

## In diesem Abschnitt

| Seite | Inhalt |
|---|---|
| [Die Seite Registries](registries/list.html) | Die Liste der Registries, ihre Spalten und der Dialog, der eine hinzufügt |
| [Die Seite einer Registry](registries/registry-page.html) | Die Tabs einer Registry, die Laufzeitumgebungen, die sie nennen, Verbindung testen und Löschen |

---

## Funktionsweise

Ab 7.9.0 ist eine **Registry** eine eigene Verbindung, angelegt unter **Verbindungen > Registries**, direkt unter **Repositories**.
Sie hat diese Felder:

| Feld | Was es ist |
|---|---|
| Name | Der Name, den die `registry` einer Laufzeitumgebung angibt, um in sie gepusht zu werden, etwa `ghcr` |
| Beschreibung | Wofür sie ist, optional |
| Adresse | Der Host der Registry, mit Port und Pfad, falls vorhanden: `ghcr.io/myorg`, `registry.example.com:5000` |
| TLS-Prüfung | Standardmäßig an: Das Zertifikat der Registry wird geprüft. Aus für eine Registry mit selbstsigniertem Zertifikat |
| Anmeldedaten | Optional: Anmeldedaten aus [Verbindungen > Anmeldedaten](credentials.html) vom Typ **Container-Registry**. Keine für eine öffentliche Registry |
| Aktiviert | Standardmäßig an. Ausgeschaltet wird nichts in sie gebaut und nichts aus ihr gezogen, siehe [Eine Registry ausschalten](#turning-a-registry-off) |

Eine Registry wird immer über https erreicht. Eine mit `https://` eingegebene Adresse wird ohne es gespeichert, jedes andere Schema, auch `http://`,
wird abgewiesen. Mit ausgeschalteter **TLS-Prüfung** pusht und signiert ein [Builder](rte/builder.html) das Image, ohne das Zertifikat der
Registry zu prüfen, und auch **Verbindung testen** prüft es nicht.

Anmeldedaten vom Typ **Container-Registry** sind nur ein Login: ein Benutzer und sein Passwort oder Token, ohne Adresse. Die Registry hält die
Adresse, sodass ein Login mehreren Registries desselben Dienstes dienen kann. Eine Registry hat kein eigenes Geheimnis.

Eine [Laufzeitumgebung](rte/images.html#build-it-in-the-designer) nennt ihre Registry beim Namen, mit dem Pfad des Images darin und seinem Tag:

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Ein Build pusht das Image an die Adresse der Registry mit dem Login ihrer Anmeldedaten und gibt ihre TLS-Prüfung an den Builder weiter. Ein Job eines
Formulars, das diese Laufzeitumgebung nennt (`executionEnvironment`), zieht das Image aus derselben Registry, mit demselben Login.

---

## Eine Registry ausschalten

Eine ausgeschaltete Registry bleibt unverändert erhalten, aber nichts verwendet sie, bis sie wieder eingeschaltet wird.

Schalten Sie sie mit **Deaktivieren** im Zeilenmenü sofort aus, oder mit dem Schalter **Aktiviert** am Ende ihres Tabs **Details**, der erst mit
**Speichern** geschrieben wird. Solange sie aus ist, werden ein Build einer Laufzeitumgebung, die sie nennt, ein Job, dessen Image aus ihr gezogen wird,
und ihr **Verbindung testen** abgewiesen, jeweils mit `The registry '<name>' is disabled`. Eine andere Registry wird nie an ihrer Stelle genommen.

---

## Verwendete Anmeldedaten

Anmeldedaten, mit denen sich eine Registry anmeldet, sind in Verwendung, wie die, mit denen sich eine Datenbank verbindet.

Sie können nicht gelöscht oder umbenannt werden, solange eine Registry sie nennt, und der Tab **Verwendet von** ihrer Seite listet die Registries auf (siehe
[Verwendete Anmeldedaten](credentials.html#credentials-in-use)). Das Löschen einer Registry lässt ihre Anmeldedaten unverändert.

Eine Registry selbst kann nicht gelöscht werden, solange eine Laufzeitumgebung sie nennt: Die Ablehnung nennt jede. Nennen Sie dort zuerst eine andere Registry.

---

## Wer Registries verwaltet

Die Registries folgen den Rollenoptionen der anderen Verbindungen.

Die Liste, die Seite einer Registry und ihre API brauchen die Rollenoption `showSettings` oder `showConnectionsSettings`. Anmeldedaten vom Typ
**Container-Registry** darf nur ein Admin ändern und nennen, wie die eines Runners (siehe
[Wer Anmeldedaten ändern darf](credentials.html#who-may-change-a-credential)): Nur ein Admin kann eine Registry sich mit solchen anmelden lassen oder
die Adresse einer Registry ändern, die solche nennt, da ihr Login dann an diese Adresse ginge. Ein anderer Benutzer darf eine Registry mit den
Anmeldedaten, die sie bereits nennt, erneut speichern.

Eine im [Config-Seed](seed/) deklarierte Registry ist auf ihrer Seite schreibgeschützt: Ändern Sie sie stattdessen in der Seed-Datei.

---

## Der Config-Seed

Ein Seed deklariert seine Registries in einem Abschnitt `registries:`, angewendet nach den Anmeldedaten, die sie nennen.

Jeder Eintrag hat einen `name` und eine `url` und optional eine `description`, eine `credential` vom Typ registry, `tls_verify` (an, wenn nicht
anders angegeben) und `enabled` (`false` schaltet sie aus). Die Anmeldedaten können aus dem Abschnitt `credentials` desselben Seeds stammen oder in der App angelegt sein:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name a runtime environment's registry gives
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

Ein Repository mit der Verwendung **Registries** (`use_for_registries`) hält die Registries, wie die anderen Verbindungen, die es halten kann.

Jeder Eintrag einer Liste `controller_registries:` in einer beliebigen YAML-Datei dieses Repositorys ist ein Eintrag des Abschnitts `registries:` des Seeds.
Ein Eintrag, dessen Anmeldedaten noch nicht da sind, wartet und wird erneut gelesen, wenn die Anmeldedaten das nächste Mal gezogen werden. Ein Eintrag,
den eine Laufzeitumgebung noch nennt, kann nicht entfernt werden. Siehe [Konfiguration in git](repositories/config-as-code.html#registries).

---

## Die REST-API

Skripte verwalten die Registries über die [REST-API](api/), unter `/api/v2/registry`, mit denselben Rollenoptionen wie die Seite.

| Aufruf | Was er tut |
|---|---|
| `GET /api/v2/registry` | Listet die Registries auf, jede mit der Anzahl der Laufzeitumgebungen, die sie nennen (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Liefert die Registry dieses Namens |
| `GET /api/v2/registry/<id>` | Liefert eine Registry, mit den Laufzeitumgebungen, die sie nennen (`used_by`) |
| `POST /api/v2/registry` | Fügt eine Registry hinzu: ihren `name` und ihre `url` und optional `description`, `credential`, `tls_verify` und `enabled` |
| `PUT /api/v2/registry/<id>` | Ändert eine Registry |
| `DELETE /api/v2/registry/<id>` | Löscht eine Registry, abgewiesen, solange eine Laufzeitumgebung sie nennt; ihre Anmeldedaten bleiben |
| `POST /api/v2/registry/<id>/check` | Testet sie: meldet sich mit dem Login ihrer Anmeldedaten an ihrer v2-API an |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Eine ungültige Adresse oder eine `credential`, die nicht existiert oder nicht vom Typ registry ist, wird mit `400` abgewiesen.
