---
layout: default
title: Die Seite Registries
parent: Registries
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# Die Seite Registries
{: .no_toc }

Die Liste der Registries, ihre Spalten und der Dialog zum Hinzufügen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Liste

Die Seite unter **Verbindungen > Registries** listet jede Registry mit diesen Spalten auf:

| Spalte | Bedeutung |
|---|---|
| Aktiviert | Ob Builds und Jobs sie verwenden dürfen, siehe [Eine Registry ausschalten](../registries.html#turning-a-registry-off) |
| Name | Wie eine Laufzeitumgebung auf sie verweist, mit `registry: { name: <name> }` |
| Adresse | Ihr Host, mit Port und Pfad, falls vorhanden |
| Beschreibung | Wofür sie ist |

**Spalten** fügt **Verwendet von** hinzu, standardmäßig aus: wie viele Laufzeitumgebungen sie nennen (siehe [Verwendet von](registry-page.html#used-by)).
Keine Spalte zeigt einen Benutzer oder ein Passwort: Der Login gehört zu ihren Anmeldedaten, unter **Verbindungen > Anmeldedaten**.

---

## Eine Registry hinzufügen

**Registry hinzufügen** öffnet einen Dialog in drei Schritten, wie der eines Runners.

| Schritt | Felder |
|---|---|
| Registry | **Name** und **Beschreibung**. Der Name ist erforderlich und eindeutig |
| Verbindung | **Adresse**, erforderlich: `registry.example.com`, `ghcr.io/myorg`. **TLS-Prüfung**, an: Schalten Sie sie für ein selbstsigniertes Zertifikat aus |
| Anmeldedaten | **Anmeldedaten**, optional: Anmeldedaten vom Typ **Container-Registry**. Nur diese werden angeboten; keine für eine öffentliche Registry |

Im Schritt **Anmeldedaten** öffnet **Anmeldedaten hinzufügen** den Dialog für neue Anmeldedaten vom Typ **Container-Registry** (siehe
[Die Seite Anmeldedaten](../credentials/list.html)) und wählt sie nach dem Speichern aus, sodass eine Registry und ihr Login in einem Zug angelegt werden.
Diese Anmeldedaten fragen nach einem Benutzer und seinem **Passwort oder Token**, aber nach keiner Adresse.

---

## Das Zeilenmenü

Eine Zeile öffnet die eigene Seite der Registry, und ihr Menü bietet:

| Aktion | Was sie tut |
|---|---|
| Bearbeiten | Öffnet ihre Seite |
| Verbindung testen | Meldet sich mit dem Login ihrer Anmeldedaten an der v2-API der Registry an und meldet, ob es funktioniert hat |
| Aktivieren oder Deaktivieren | Schaltet sie sofort ein oder aus, je nachdem, was zutrifft |
| Löschen | Löscht die Registry nach einer Bestätigung. Abgewiesen, solange eine Laufzeitumgebung sie nennt; ihre Anmeldedaten bleiben |
