---
layout: default
title: Ein Image pro Job
parent: Ausführungsumgebungen
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Ein Image pro Job
{: .no_toc }

Das Image eines Jobs, die Images, die ein Runner erlaubt, private Images
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ab 7.9.0 führt der [Runner](runner/) jeden Job im Image einer Ausführungsumgebung aus, pro Job gewählt.

---

## Das Image der Jobs

Ein Job läuft in dem Image, das `RTE_IMAGE` nennt, standardmäßig `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, sofern sein Formular kein anderes nennt. Das Image bringt Python und ansible-core mit, dazu die Collections und Bibliotheken, die die Playbooks verwenden. Der Runner selbst bringt nichts davon mit: Er ist eine kleine Binärdatei, ohne Node.js oder Python. Ein anderes der [veröffentlichten Images](images.html) oder ein eigenes mit Python und ansible-core funktioniert ebenso: Bauen Sie es, wie [Eine eigene RTE bauen](images.html#build-your-own-rte) zeigt, oder im [Designer](designer.html).

---

## Welches Image

Ab 7.9.0 kann ein Job in einem anderen Image laufen, das der Controller mit dem Job sendet und das der Runner vor dem Start des Jobs zieht. Das Image ist das, das sein Formular mit `executionEnvironment` nennt, sonst das **Standard-Image** des Runners auf [seiner Seite](../runners/runner-page.html#the-settings-tab), sonst `RTE_IMAGE`. Der Controller bietet nur seine erlaubten Images an: Ein Formular nennt `rte-full`, `rte-core` oder eine Ausführungsumgebung des Designers mit erfolgreichem Build (siehe [Seine Ausführungsumgebung](../forms/ansible.html#its-execution-environment)).

Ein Node-Runner führt jeden Job in seinem eigenen Image aus, daher schlägt ein Job, der ein Image nennt, dort fehl und sagt das.

---

## Erlaubte Images

Zwei Einstellungen des Runners wählen und begrenzen die Images, in denen seine Jobs laufen:

| Variable | Was sie bewirkt |
|---|---|
| `RTE_IMAGE` | Das Image eines Jobs, der keines nennt (das **Standard-Image** der Runner-Seite hat Vorrang) |
| `RTE_IMAGES_ALLOWED` | Muster der Images, die ein Job nennen darf, durch Kommas getrennt, `*` für beliebigen Text (`ghcr.io/myteam/*`); leer: alle |

Der Runner vertraut dem Controller die Playbooks an, die er ausführt, daher nimmt er standardmäßig jedes Image, das der Controller sendet. `RTE_IMAGES_ALLOWED` fügt eine Prüfung auf der Seite des Runners hinzu, für einen geteilten oder weniger vertrauenswürdigen Controller: Ein Muster passt auf das ganze Image, Schrägstriche eingeschlossen, und der Runner lehnt einen Job ab, dessen Image kein Muster trifft, und nennt das Image.

---

## Private Images

Ein privates Image wird mit dem Login seiner [Registry](../registries.html) gezogen, versiegelt mit dem Job gesendet. Dieses Login wird nur für diesen einen Pull verwendet und nie an den Job weitergegeben. Auf Kubernetes ziehen die Pods der Jobs stattdessen mit den Secrets, die `RTE_IMAGE_PULL_SECRETS` nennt (siehe [Kubernetes](runner/kubernetes.html)).
