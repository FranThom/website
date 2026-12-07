---
layout: default
title: Was darin steckt
parent: Ausführungsumgebungen
nav_order: 1
translated_from: 6686272f7c16252d1a155a5af656b522f5c77a71
---

# Was in einer Ausführungsumgebung steckt
{: .no_toc }

Die drei veröffentlichten Images, Ihre eigenen und der Vertrag des Runners
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die EE-Images

Eine Ausführungsumgebung ist das Image, in dem ein Job läuft: Python, ansible-core und die Collections und Bibliotheken, die die Playbooks verwenden. Drei werden in Schichten veröffentlicht, jede auf der vorherigen aufgebaut, mit denselben Tags wie der Controller (siehe [Image-Tags](../installation/#image-tags)):

| Image | Was es enthält | Verwendung |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js und den Controller (der [Node-Runner](run.html)), git, ssh und sshpass. Kein Python und kein Ansible, daher führt es allein kein Playbook aus | Um ein Image mit eigenen Python- und Ansible-Versionen zu bauen |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | Die Basis plus Python 3.14, ansible-core und einige gängige Bibliotheken (`jmespath`, `netaddr`, `requests`, `paramiko`). Keine Collections | Um ein kleineres Image mit nur den Collections und Bibliotheken zu bauen, die Ihre Playbooks verwenden |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | Der Core plus das Paket `ansible` auf demselben ansible-core und das, was das Image von AnsibleForms 6.5 hatte: die Collections von NetApp, AWS und der Community, `pandas`, `pyvmomi`, `boto3`, den mariadb-Client, ytt und einige OS-Werkzeuge | Unverändert verwenden: Playbooks aus 6.5 finden, was sie verwendet haben |

Der [Runner](runner/) führt jeden Job in einem Container eines davon aus, `rte-core`, sofern nicht anders eingestellt, und der Node-Runner läuft selbst in einem davon. Jede Schicht läuft als Benutzer `node` (uid 1000), und auch die Playbooks laufen als dieser Benutzer.

Ab 7.6.0 wird jede Schicht für `linux/amd64` und `linux/arm64` unter demselben Tag veröffentlicht. Ein selbst gebautes Image wird für die Architektur der Maschine gebaut, die es baut: Für arm64-Hosts bauen Sie es auf einem solchen oder mit `docker buildx build --platform linux/arm64`.

---

## Eine eigene RTE bauen

Bauen Sie auf `ansibleforms-rte-core` auf und ergänzen Sie die Collections und Python-Bibliotheken Ihrer Playbooks, wie hier für NetApp:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

Die Python-Umgebung und der Collections-Ordner gehören `node`, daher brauchen diese Installationen kein root. Eine Schicht, die OS-Pakete installiert, wechselt dafür zu `USER root` und am Ende zurück zu `USER node`. Um eigenes Python und Ansible mitzubringen, bauen Sie auf `ansibleforms-rte-base` auf, das keines von beiden enthält.

Halten Sie das Image auf dem Release des Controllers: `:7` folgt `:7` des Controllers. Collections und Rollen lassen sich auch einhängen statt einbacken, unter `/etc/ansible/collections` und `/etc/ansible/roles`. Dann ist pro Änderung kein Neubau nötig, aber was läuft, hängt von diesem Volume ab; Python-Bibliotheken gehören immer ins Image. Alles einzubacken ist reproduzierbar und startet schnell, daher ist es der Weg für die Produktion.

Der Designer kann ein solches Image auch definieren und für Sie bauen: siehe [Im Designer](designer.html).

---

## Der Vertrag

Was der Controller und ein AnsibleForms-Runner gemeinsam haben müssen, ist ihr Vertrag, eine Nummer, die beide melden. Ein Runner eines älteren Release funktioniert weiter mit einem neueren Controller, solange beide denselben Vertrag sprechen; ändert ein Release ihn, sagen seine Release Notes, dass die Runner aktualisiert werden müssen. Jeder Modus hat seinen eigenen:

| Modus | Vertrag | Bei einer Abweichung |
|---|---|---|
| Ausgehend, Eingehend | 3, neu in 7.3.0 | Der Controller schließt den Socket des Runners mit dem Code `4409` und protokolliert *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Ein ausgehender Runner protokolliert *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Ein mit einem anderen Vertrag gesendeter Job wird abgewiesen |
| Datenbank (veraltet) | 2, seit 7.0.0 | Der Runner weist die Jobs des Controllers ab |

**Verbindung testen** am Runner sagt, welchen Vertrag er spricht und welchen der Controller braucht (siehe [Verbindung testen](../runners/runner-page.html#test-connection)), und die Zeile **Runner** der Seite **Status** führt dieselbe Prüfung aus.
