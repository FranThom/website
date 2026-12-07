---
layout: default
title: Ausführungsumgebungen
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: bfd4c28e6c0250418a4209ac60312993f59b5454
---

# Ausführungsumgebungen
{: .no_toc }

Die Images, in denen Jobs laufen: Python, ansible-core und Ihre Collections
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren und Formularautoren: was das Image eines Jobs enthält, wie man ein eigenes erstellt und wo es aufbewahrt wird.

---

## In diesem Abschnitt

Jede Seite behandelt einen Teil des Lebens einer Ausführungsumgebung, von ihrem Inhalt bis zum Job, der darin läuft:

| Seite | Inhalt |
|---|---|
| [Was darin steckt](rte/images.html) | Die drei veröffentlichten Images, der Bau eines eigenen und der Vertrag, den ein Runner spricht |
| [Im Designer](rte/designer.html) | Eine Ausführungsumgebung im Designer definieren, in git aufbewahrt, und sie bauen |
| [Builder](rte/builder.html) | Der Builder, der die Ausführungsumgebungen des Designers baut, pusht und signiert |
| [Registries](registries.html) | Die Container-Registries, in die die Images gepusht und aus denen sie gezogen werden |
| [Ein Image pro Job](rte/job-image.html) | In welchem Image ein Job läuft, die Images, die ein Runner erlaubt, und private Images |

---

## Funktionsweise

Eine Ausführungsumgebung ist nur das, was im Image steckt, in dem ein Job läuft, nie der Runner, der ihn ausführt.

| Schritt | Was passiert |
|---|---|
| Definiert | Von AnsibleForms veröffentlicht (`rte-base`, `rte-core`, `rte-full`), von Ihnen gebaut oder im Designer beschrieben |
| Gebaut | Ein [Builder](rte/builder.html) baut die Ausführungsumgebung eines Designers, pusht sie in eine [Registry](registries.html) und signiert sie |
| Genannt | Ein Formular nennt eine mit `executionEnvironment`, oder es gilt das **Standard-Image** seines Runners oder `RTE_IMAGE` |
| Gezogen | Der [Runner](rte/runner/) zieht das Image für den Job und führt den Job in einem Container davon aus, an seinem Ende entfernt |

Der veraltete Node-Runner hat kein Image pro Job: Sein eigenes Image ist die Ausführungsumgebung jedes Jobs, den er ausführt.
