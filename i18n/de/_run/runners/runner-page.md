---
layout: default
title: "Runner-Einstellungen"
parent: Runner
nav_order: 3
translated_from: ad871a50242485eae263cd826f1795ea67641e61
---

# Die Einstellungen eines Runners
{: .no_toc }

Seine Tabs, die Einstellungen eines AnsibleForms-Runners, Verbindung testen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabs

Die Seite eines Runners zeigt die Schritte seines Dialogs als Tabs, dazu was auf ihm läuft:

| Tab | Was er enthält |
|---|---|
| Details | Name und Beschreibung, den Schalter **Standard** und den Schalter **Aktiviert**, für jeden Runner-Typ gleich |
| Typ | Das Produkt, wie im Dialog. Bei einem AnsibleForms-Runner außerdem seinen **Modus**: **Datenbank (veraltet)**, **Eingehend** oder **Ausgehend**, das `RTE_MODE`, mit dem er läuft (siehe [Modi](../rte/modes.html)) |
| Einstellungen | Nur bei einem AnsibleForms-Runner: seinen **Modus** in Worten und in einem Socket-Modus seine **Verbindung**, seine Einstellungen (siehe [Der Tab Einstellungen](#the-settings-tab)), sein **Standard-Image** und sein **Image** |
| Anmeldedaten | Den **Anmeldedaten-Eintrag**, mit dem er sich anmeldet, Anmeldedaten aus Verbindungen > Anmeldedaten vom Typ des Runners, die sein Token oder seine Anmeldung und die Adresse seines Servers enthalten. Die eines AnsibleForms-Runners enthalten sein `RTE_TOKEN` und seine Adresse, sofern er nicht ausgehend ist. **Projekt** bei Semaphore, Rundeck und Jenkins |
| Formulare | Die Formulare, die auf ihm laufen, und wie: **Nennt ihn** oder **Als Standard-Runner**. Eine Zeile öffnet das Formular |
| Jobs | Die letzten 100 Jobs, die auf ihm liefen, mit Status, Start, Ende und Dauer. Eine Zeile öffnet den Job |

Jeder Tab hat eine eigene Adresse, etwa `/settings/runners/<id>/rte` für Einstellungen, sodass ein Link oder ein Lesezeichen ihn öffnet. Ein Runner ohne diesen Tab öffnet sich auf Details.

Die beiden Schalter des Tabs Details sind Felder wie die anderen und werden mit **Speichern** geschrieben. **Standard** macht den Runner zum Standard seines Typs; ausgeschaltet wird er, indem man einen anderen Runner zum Standard macht. **Aktiviert** schaltet den Runner ein oder aus: Ausgeschaltet geht kein Job an ihn, auch nicht als Standard seines Typs (siehe [Standard und Aktiviert](list.html#default-and-enabled)).

Ein Runner, der um Beitritt gebeten hat, öffnet sich mit einem gelben Kasten, **Dieser Runner möchte beitreten**, mit seinem Fingerabdruck und dem, was er über sich gesagt hat, sowie **Freigeben** und **Ablehnen** (siehe [Einen Runner freigeben](list.html#approving-a-runner)). Ein Runner des [Config-Seeds](../seed/) sagt das oben auf seiner Seite und ist schreibgeschützt.

---

## Der Tab Einstellungen

Der Tab Einstellungen verwaltet einen AnsibleForms-Runner aus dem Controller heraus, ohne seine Umgebung dort zu bearbeiten, wo er läuft. **Verbindung.** Ein Runner in einem Socket-Modus zeigt eine Plakette: **Verbunden** oder **Nicht verbunden**. Beim Überfahren zeigt **Verbunden** den Controller-Knoten, der seinen Socket hält, das Release des Runners und wie viele seiner Jobs laufen. **Nicht verbunden** bedeutet, dass kein Controller-Knoten einen Socket zu ihm hält: Prüfen Sie, ob der Runner läuft, seine Adresse oder `CONTROLLER_URL` und sein Token.

**Einstellungen.** Ein Runner im ausgehenden oder eingehenden Modus hat vier Einstellungen, jede standardmäßig leer:

| Einstellung | Entspricht | Was sie tut |
|---|---|---|
| Max. gleichzeitige Jobs | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Wie viele Playbooks er gleichzeitig ausführt, standardmäßig `10`; `0` setzt keine Grenze |
| Cache für Jobdateien | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Wie viel der vom Controller gesendeten Jobdateien er behält, in MB, standardmäßig `1024`; `0` behält keine |
| Wartezeit beim Stoppen | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Wie lange ein stoppender Runner auf seine laufenden Playbooks wartet, standardmäßig `25` Sekunden |
| Jobdateien | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Übertragung**: Der Controller sendet die Dateien eines Jobs mit dem Job. **Lokal**: Er arbeitet aus seinen eigenen eingehängten Ordnern |

**Welcher Wert gewinnt.** Ein Wert auf der Seite gewinnt über dieselbe auf dem Runner gesetzte Variable. Ein leer gelassenes Feld verwendet die eigene Variable des Runners, sonst den Standard. Unter jedem Feld sagt die Seite, welcher: **Überschreibt RTE_MAX_JOBS auf dem Runner (3).** oder **Leer: Der Runner nutzt seine eigene RTE_MAX_JOBS, 3.**; der Platzhalter zeigt den Wert, für den ein leeres Feld steht.

**Wie sie den Runner erreichen.** Die Einstellungen werden mit dem Runner in der Datenbank des Controllers gespeichert. Der Controller sendet sie über den Socket des Runners, wenn dieser sich verbindet und wann immer sie gespeichert werden, und der Runner wendet sie sofort an: Ein kleinerer Cache wird gekürzt, eine neue Grenze zählt ab dem nächsten Job. Der Runner hält sie nur im Speicher und schreibt keine Datei: Nach einem Neustart erhält er sie beim Verbinden erneut, vor seinem ersten Job.

Ein Node-Runner im Datenbankmodus (veraltet) hat keinen Socket: Er liest diese Einstellungen aus seinen eigenen Variablen, und der Tab sagt das.

**Standard-Image.** Ab 7.9.0 hat ein verbundener [Runner](../rte/runner/), der jeden Job in einem eigenen Container ausführt, auf diesem Tab ein **Standard-Image**: das Image, in dem seine Jobs laufen, wenn ihr Formular keines nennt. Es bietet `rte-full`, `rte-core` und die Ausführungsumgebungen des Designers mit erfolgreichem Build an. Bleibt es bei **Sein eigenes Image (RTE_IMAGE)**, laufen die Jobs im `RTE_IMAGE` des Runners. Ein Formular nennt sein eigenes mit `executionEnvironment` (siehe [Seine Ausführungsumgebung](../forms/ansible.html#its-execution-environment)). Ein Node-Runner führt jeden Job in seinem eigenen Image aus, daher hat sein Tab kein solches Feld.

---

## Verbindung testen

Die Schaltflächen oben rechts wirken auf den Runner, wie er gespeichert ist. Neben **Speichern** stehen **Verbindung testen** und **Löschen** und im Tab Anmeldedaten **Anmeldedaten hinzufügen**, das Anmeldedaten vom Typ des Runners anlegt und auswählt. Ein Token oder Passwort wird nach dem Speichern nie wieder angezeigt: Ändern Sie es in den Anmeldedaten.

**Verbindung testen** prüft, dass der Runner antwortet und sein Token oder seine Anmeldung akzeptiert, und sagt das in einer Meldung: **Runner connection is OK** oder warum es fehlschlug. Es führt keinen Job aus. Bei einem AnsibleForms-Runner prüft es außerdem den Vertrag, den der Runner spricht (siehe [Der Vertrag](../rte/images.html#the-contract)):

| Modus | Was der Test liest | Wann er fehlschlägt |
|---|---|---|
| Ausgehend oder Eingehend | Wer seinen Socket hält, wie jeder Controller-Knoten es festhält, und was der Runner beim Verbinden gesagt hat. Er ruft nichts auf | Kein Controller-Knoten hält einen Socket zu ihm: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, oder bei einem eingehenden *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Oder der Runner spricht einen anderen Vertrag als 3 |
| Datenbank (veraltet) | Den Endpunkt `/rte/v1/health` des Runners, mit seinem Token aufgerufen | Der Runner antwortet nicht unter seiner Adresse, weist das Token ab oder spricht einen anderen Vertrag als 2 |

Die Plakette **Verbindung** im Tab Einstellungen zeigt denselben Socket-Zustand ohne Test.
