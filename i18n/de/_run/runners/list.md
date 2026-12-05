---
layout: default
title: Runner hinzufügen
parent: Runner
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Einen Runner hinzufügen
{: .no_toc }

Wer Runner hinzufügt, die Liste und die Freigabe eines Runners, der beitritt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wer einen hinzufügen darf

Ein Runner erhält die Anmeldedaten jedes Jobs, den er ausführt, daher verwaltet nur die Rolle **admin** die Runner. Ein Admin fügt Runner hinzu, ändert sie, schaltet sie ein oder aus und löscht sie, und gibt einen Runner, der beitreten will, frei oder lehnt ihn ab. Benutzer mit Zugriff auf die Einstellungen sehen sie und können sie testen, aber nicht ändern. Ein im [Config-Seed](../seed/) deklarierter Runner ist auf seiner Seite schreibgeschützt: Ändern Sie ihn stattdessen in der Seed-Datei.

---

## Die Liste

Die Seite unter **Verbindungen > Runner** listet jeden Runner mit diesen Spalten auf:

| Spalte | Bedeutung |
|---|---|
| Aktiviert | Ob er Jobs annimmt. Ein ausgeschalteter Runner erhält keinen Job, auch nicht als Standard seines Typs. |
| Name | Wie Formulare auf ihn verweisen, mit `runner: <name>`. |
| Typ | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck oder Jenkins. Der Standard-Runner seines Typs hat danach eine Pille **Standard**. |
| Beschreibung | Wofür er ist. |

**Spalten** fügt zwei weitere hinzu, standardmäßig aus: **Modus**, der Modus eines AnsibleForms-Runners (Ausgehend, Eingehend oder Datenbank (veraltet), siehe [Modi](../rte/modes.html)), und **Verbindung**, ob ein Controller-Knoten einen Socket zu einem Runner in einem Socket-Modus hält: **Verbunden** oder **Nicht verbunden**.

Ab 7.3.0 stehen die auf Freigabe wartenden Runner nicht in der Liste, sondern in einem Hinweis darüber, siehe [Einen Runner freigeben](#approving-a-runner). **Runner hinzufügen** öffnet einen Dialog in Schritten: **Runner** (Name und Beschreibung), **Typ** und **Anmeldedaten**. Ein AnsibleForms-Runner hat zwei weitere nach **Typ**: **Modus** (Ausgehend, der Standard für einen neuen, Eingehend oder Datenbank (veraltet)) und **Image**, das Image, das sein Container ausführt, um ihn daraus zu starten. Im Schritt **Typ** hat jedes Produkt einen Hinweis: Der von AnsibleForms lautet *Der eigene Runner von AnsibleForms, für Playbooks und Workflows*. Eine Zeile öffnet die eigene Seite des Runners, und ihr Menü bietet:

| Aktion | Was sie tut |
|---|---|
| Bearbeiten | Öffnet seine Seite |
| Verbindung testen | Prüft, dass er antwortet und seine Anmeldedaten akzeptiert, siehe [Verbindung testen](runner-page.html#test-connection) |
| Aktivieren, Deaktivieren | Schaltet ihn ein oder aus, je nachdem, was er nicht ist |
| Anmeldeinformationen ändern | Öffnet den Tab Anmeldedaten seiner Seite |
| Löschen | Entfernt ihn |

---

## Standard und Aktiviert

Der Standard jedes Typs ist der Ort, an dem die Formulare dieses Typs laufen, wenn sie keinen Runner nennen:

| Standard für | Wo diese Formulare laufen, wenn sie keinen Runner nennen |
|---|---|
| Playbook-Formulare und Workflows | `ansible`-Formulare und Workflows, auf einem AnsibleForms-Runner |
| AWX-, AAP- und Ascender-Formulare | `awx`-, `aap`- und `ascender`-Formulare, auf einem AWX-Runner |
| Semaphore-Formulare | `semaphore`-Formulare |
| Rundeck-Formulare | `rundeck`-Formulare |
| Jenkins-Formulare | `jenkins`-Formulare |

Der erste Runner eines Typs wird zu dessen Standard, daher braucht ein einzelner Runner pro Typ keinen zusätzlichen Schritt. Um einen anderen Runner zum Standard zu machen, schalten Sie auf seiner Seite den Schalter **Standard** ein (siehe [Runner-Einstellungen](runner-page.html)).

Ein ausgeschalteter Runner bleibt mit seinen Einstellungen in der Liste, aber kein Job geht an ihn, auch nicht als Standard seines Typs. Ein Job für ihn schlägt fehl mit *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Schalten Sie ihn mit **Aktivieren** oder **Deaktivieren** im Menü seiner Zeile oder mit dem Schalter **Aktiviert** auf seiner Seite ein oder aus. Ein neuer Runner ist eingeschaltet, und die Runner, die vor 7.3.0 existierten, sind nach dem Upgrade eingeschaltet. Der [Config-Seed](../seed/example.html) kann einen mit `enabled: false` ausschalten.

---

## Um Beitritt bitten

Seit 7.3.0 bittet ein AnsibleForms-Runner in einem Socket-Modus (`outbound` oder `inbound`), den der Controller noch nicht kennt, um Beitritt. Er meldet sich mit seinem eigenen `RTE_TOKEN` und seinem `RTE_NAME`: ein ausgehender Runner, wenn er sich zum ersten Mal beim Controller einwählt, ein eingehender in seinem einen Registrierungsaufruf. Ohne Beitrittstoken tut der Controller dann Folgendes:

1. Er speichert das `RTE_TOKEN` des Runners in neuen Anmeldedaten vom Typ AnsibleForms namens `<name>-rte` (mit angehängter Nummer, wenn der Name vergeben ist) und bei einem eingehenden Runner dessen Adresse, `RTE_URL`
2. Er fügt einen nach `RTE_NAME` benannten Runner hinzu, Typ AnsibleForms, in seinem Modus, der sich mit diesen Anmeldedaten anmeldet, markiert als **Wartet auf Freigabe** und ausgeschaltet. Seine Beschreibung nennt den Host, von dem die Anfrage kam

Ein ausgehender Runner bleibt verbunden, während er wartet, erhält aber keinen Job. Bei einem eingehenden wählt sich der Controller erst ein, wenn er freigegeben ist. Beide protokollieren, dass sie darauf warten, dass ein Admin sie unter **Verbindungen > Runner** freigibt, mit dem Fingerabdruck ihres Tokens.

Ein eingehender Runner mit einer `https://`-`RTE_URL` sendet beim Bitten um Beitritt außerdem sein Zertifikat, und der Controller pinnt es: Ab dann wählt sich der Controller bei diesem Runner nur ein, wenn er dasselbe Zertifikat vorlegt, daher funktioniert ein selbstsigniertes ohne CA (siehe [Eingehend](../rte/modes.html#inbound)).

Höchstens 20 Runner warten gleichzeitig auf Freigabe: Weitere werden abgewiesen, bis einige freigegeben oder abgelehnt sind. Eine Anfrage, die niemand innerhalb von 24 Stunden bearbeitet, wird vom Worker entfernt, samt ihren Anmeldedaten.

Ein Runner, der nach einem Runner benannt ist, den der Controller bereits kennt, aber ein anderes Token hat, wird abgewiesen und bittet nicht um Beitritt. Geben Sie ihm das Token dieses Runners oder löschen Sie den Runner, damit er um Beitritt bittet. Ein [Beitrittstoken](#join-tokens) hilft nur, solange dieser Runner noch auf Freigabe wartet.

---

## Einen Runner freigeben

Die auf Freigabe wartenden Runner verlassen die Liste von **Verbindungen > Runner** und erscheinen in einem orangefarbenen Hinweis darüber, etwa **2 Runner warten auf Freigabe**, mit einer Zeile pro Runner: Name, Host, IP-Adresse, Modus, Adresse und Fingerabdruck. Die Glocke in der Kopfzeile zählt sie, für die Benutzer, die die Runner sehen können (siehe [die Glocke](../jobs/#the-jobs-page)). Ein Klick auf den Hinweis öffnet den Dialog **Genehmigung prüfen** für jeden Runner nacheinander; ein Klick auf einen Namen öffnet nur diesen. Seine Seite zeigt dieselben Fakten in einem gelben Kasten, **Dieser Runner möchte beitreten**. Prüfen Sie, dass es einer ist, den Sie gestartet haben, bevor Sie ihn freigeben:

| Feld | Was es zeigt |
|---|---|
| Fingerabdruck | Die ersten 8 Hexadezimalziffern des SHA-256 seines `RTE_TOKEN`, als `abcd-ef12`. Der Runner protokolliert ihn bei seinem Start, und das [Installationsprogramm](../installation/installer.html#a-runner) gibt ihn am Ende aus. Er muss derselbe sein |
| Zertifikat-Fingerabdruck | Im Dialog, bei einem eingehenden Runner über HTTPS: die ersten 8 Hexadezimalziffern des SHA-256 des Zertifikats, das der Controller pinnt (seine DER-Bytes), als `abcd-ef12`. Der Runner protokolliert ihn bei seinem Start, und das [Installationsprogramm](../installation/installer.html#a-runner) gibt ihn am Ende aus. Er muss derselbe sein |
| Host | Der Host, auf dem er läuft |
| IP-Adresse | Die Adresse, von der aus er den Controller aufgerufen hat |
| Modus | Ausgehend oder Eingehend |
| URI | Die Adresse eines eingehenden Runners, unter der sich der Controller einwählt |
| Version | Sein Release |
| Angefragt am | Wann er um Beitritt gebeten hat |

**Freigeben** und **Ablehnen**, im Dialog oder im Kasten auf seiner Seite, entscheiden:

| Aktion | Was passiert |
|---|---|
| Freigeben | Der Runner wird aktiviert und erhält ab jetzt Jobs. Er wird zum Standard seines Typs, wenn es keinen gibt |
| Ablehnen | Der Runner wird samt seinen Anmeldedaten entfernt, und sein Socket wird geschlossen. Er kann erneut um Beitritt bitten; er wartet dann wieder auf Freigabe |

Nur ein Admin gibt einen Runner frei oder lehnt ihn ab.

---

## Beitrittstoken

Ein Beitrittstoken gibt einen Runner sofort frei, für unbeaufsichtigte Installationen: Ein mit [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) gestarteter oder mit `--join` des Installationsprogramms installierter Runner legt es einmal vor und wird aktiviert hinzugefügt, ohne zu warten. Beitrittstoken haben keine Seite in der Oberfläche: Ein Admin erstellt sie über die [REST-API](../api/), unter `/api/v2/runner`:

| Aufruf | Was er tut |
|---|---|
| `POST /api/v2/runner/jointoken` | Erstellt ein Beitrittstoken. Der Body enthält seinen `name` und optional `expiresInHours` (keiner: Es läuft nie ab) und `maxUses` (keiner: beliebig viele Runner) |
| `GET /api/v2/runner/jointoken` | Listet die Beitrittstoken auf, die neuesten zuerst, mit ihren Verwendungen und ob sie noch verwendbar sind; nie die Token selbst |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Widerruft es: Es fügt keinen Runner mehr hinzu und bleibt in der Liste |
| `DELETE /api/v2/runner/jointoken/<id>` | Löscht es |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

Die Antwort enthält das Token, das mit `afj_` beginnt, nur dieses eine Mal: Gespeichert wird nur sein SHA-256. Ein Runner, der es vorlegt, erhält dieselben Anmeldedaten und denselben Runner wie einer, der [um Beitritt bittet](#asking-to-join), aktiviert, und seine Beschreibung nennt das Beitrittstoken. Ab dann meldet sich der Runner mit seinem eigenen Token an, sodass das Beitrittstoken ablaufen oder widerrufen werden kann, ohne ihn zu beeinträchtigen. Das Widerrufen oder Löschen eines Beitrittstokens lässt die Runner bestehen, die es hinzugefügt hat.

Ein Beitrittstoken gibt einem freigegebenen Runner nie ein neues Token. Wenn bereits ein AnsibleForms-Runner dieses Namens existiert:

| Der Runner | Was passiert |
|---|---|
| Wartet auf Freigabe | Er erhält das neue Token in seinen Anmeldedaten und wartet weiterhin auf die Freigabe eines Admins |
| Ist freigegeben | Abgewiesen mit `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. Das Beitrittstoken wird nicht verbraucht |
| Stammt aus dem [Config-Seed](../seed/) | Abgewiesen: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Ein mit einem neuen Token neu installierter Runner meldet sich daher mit dem Token seiner Anmeldedaten an, oder ein Admin ändert dieses Token unter **Verbindungen > Anmeldedaten** oder löscht den Runner, damit er als neuer beitritt.

---

## Registrierung im Datenbankmodus

Ein Node-Runner im Datenbankmodus, seit 7.3.0 veraltet, registriert sich standardmäßig selbst, unter seiner `RTE_URL` oder sonst unter seiner eigenen Adresse und seinem Port. Der Worker entfernt einen solchen Runner, sobald er 10 Minuten lang keinen Heartbeat geschrieben hat. Ein von Hand, vom Config-Seed oder von einem Runner in einem Socket-Modus hinzugefügter Runner wird auf diese Weise nie entfernt. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), das diese Registrierung ein- oder ausschaltet, ist in 7.3.0 zusammen mit dem Datenbankmodus veraltet: Ein Runner in einem Socket-Modus bittet um Beitritt oder tritt mit einem Beitrittstoken bei. Um solche Runner in der Zwischenzeit selbst zu verwalten, starten Sie den Runner mit `RTE_REGISTER=0` und fügen Sie ihn hier mit Typ AnsibleForms, Modus **Datenbank (veraltet)** und AnsibleForms-Anmeldedaten mit seiner Adresse und demselben Token hinzu. Um ihn in einen Socket-Modus zu überführen, siehe [Modi](../rte/modes.html#database-deprecated).
