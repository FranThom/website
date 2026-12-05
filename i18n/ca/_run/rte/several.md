---
layout: default
title: Diversos runners
parent: Runner d'AnsibleForms
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Diversos runners
{: .no_toc }

Quantes tasques executa un runner, més runners, i quan un s'atura o mor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Diverses tasques en un runner

Un runner executa fins a [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks en paral·lel, 10 per defecte (`0` no posa cap límit). Una tasca per a un runner ple no es reclama. En un mode de sòcol el controlador no l'envia mentre el darrer informe de salut del runner no mostri cap espai lliure, i un runner ple o que s'està aturant respon `refused` com a ocupat; en mode base de dades el runner respon `503`. En tots dos casos el controlador escriu `Waiting for a free slot on runner <name>` una vegada a la sortida i torna a oferir la tasca cada 10 segons, durant [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) com a màxim (60 per defecte). Llavors la tasca falla amb *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Una tasca avortada mentre espera acaba `aborted` sense arribar mai al runner.

---

## Diversos runners

El controlador no reparteix tota sola les tasques entre els runners: cada tasca va a un runner, el que nomena el formulari o el predeterminat. Més contenidors de runner ajuden de dues maneres:

* **Com a runners propis** : cadascun té el seu propi `RTE_NAME` i la seva pròpia entrada a **Connexions > Runners**: demana unir-se i un admin l'aprova, o presenta un token d'unió (vegeu [Demanar unir-se](../runners/list.html#asking-to-join)). Un formulari en tria un amb `runner: <name>`, per exemple un runner amb les col·leccions de VMware, o un en una altra zona de xarxa; els altres s'executen al runner predeterminat
* **Com a rèpliques darrere d'una adreça** (només en mode base de dades) : diversos contenidors de runner amb el mateix `RTE_URL` i el mateix `RTE_TOKEN`, com ara els pods darrere d'un Service de Kubernetes, comparteixen un runner, i l'adreça reparteix les crides entre ells. Una rèplica plena respon `503`, i el següent intent pot anar a parar a una altra. El controlador segueix una tasca a través de la base de dades, així que no importa quina rèplica respon a les seves crides d'estat

En un mode de sòcol (vegeu [Modes](modes.html)) una entrada de **Connexions > Runners** té un sòcol, amb un sol runner: un segon runner que inicia sessió amb el mateix `RTE_NAME` pren el sòcol al primer. Dona a cada runner un nom propi, i deixa que els formularis triïn entre ells amb `runner:`.

Cada runner en mode base de dades escriu un heartbeat a la base de dades cada 10 segons, i un que es registra ell mateix comprova la seva fila de runner cada 30 segons. Per a un runner en un mode de sòcol, el node del controlador que té el seu sòcol hi escriu el heartbeat cada 20 segons, mentre el sòcol està obert. La pàgina **Estat** llista tots els runners amb la seva versió. El worker elimina l'entrada que un runner en mode base de dades ha registrat ell mateix quan aquest runner fa 10 minuts que no escriu cap heartbeat, i quan el predeterminat és una entrada d'aquestes el runner de la qual s'ha aturat, el següent runner que fa la comprovació passa a ser el predeterminat. Un runner de la llavor de configuració, afegit a mà o unit per un sòcol no s'elimina mai d'aquesta manera.

---

## Quan un runner s'atura o mor

**Quan un runner s'atura.** Amb `SIGTERM` (`docker stop`, una actualització progressiva, una reducció d'escala) el runner deixa d'acceptar tasques: `/ready` respon `503`, i una tasca nova es rebutja com a ocupat (`503` en mode base de dades), de manera que el controlador espera, o en mode base de dades l'adreça l'envia a una altra rèplica. Els playbooks en execució tenen [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) per acabar, 25 per defecte, i després el runner surt. **Quan un runner mor.** Un runner de Node que es mata (sense memòria, un node perdut, el final del temps d'aturada) s'emporta els seus playbooks: res no els passa a un altre runner, i res no els torna a executar. Les seves tasques s'acaben com a `abandoned`, per part del mateix runner o del controlador quan torna amb el mateix id, que un contenidor reiniciat conserva (`rte-<hostname>-<port>`), o per part del worker, quan el heartbeat del runner té dos minuts en mode base de dades, o [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) en un mode de sòcol (60 per defecte). Un playbook que ha desat [punts de control](../jobs/pausing.html#resuming-after-a-runner-restart) es posa en pausa en lloc d'això. Comprova als hosts gestionats què ha fet el playbook abans de tornar-lo a llançar.

Un [Runner](runner/) en Go executa les seves tasques en contenidors propis, que continuen sense ell: quan es reinicia, els troba i continua llegint on s'havia aturat. El contenidor d'una tasca que es mata acaba la seva tasca com a `abandoned` de la mateixa manera.

**Mentre un runner no funciona.** En un mode de sòcol una tasca nova per a aquest runner espera el seu sòcol, fins a `RTE_QUEUE_MINUTES` i un minut més, i després falla amb *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. En mode base de dades falla a l'instant amb *the runner at ... is unreachable*, tret que una altra rèplica respongui a la seva adreça.
