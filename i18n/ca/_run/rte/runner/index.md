---
layout: default
title: Runner d'AnsibleForms
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 0ec7872c548b19cd38db4087727e5922b6a8023f
---

# El runner d'AnsibleForms
{: .no_toc }

El runner propi d'AnsibleForms, en Go: cada tasca en un contenidor propi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què és el runner propi d'AnsibleForms, on s'executa, i què pot tocar.

| Pàgina | Què hi trobaràs |
|---|---|
| [Modes](../modes.html) | Sortint, entrant o base de dades: qui obre la connexió, l'spool, els fitxers de la tasca |
| [Configuració](settings.html) | Cada variable d'entorn que llegeix, i el seu valor per defecte |
| [Docker i Podman](docker.html) | Executar-lo en un amfitrió de contenidors, des de la seva imatge o com a binari estàtic |
| [Kubernetes](kubernetes.html) | Executar-lo en un clúster, cada tasca en un pod propi, i el Role que necessita |
| [Diversos runners](../several.html) | Capacitat, diversos runners, i què passa quan un s'atura o mor |
| [Un altre centre de dades](../another-datacenter.html) | Un runbook: afegir un runner en un segon centre de dades, des d'un host buit fins a la seva primera tasca |
| [El runner de Node](../run.html) | El primer runner, escrit en Node.js: obsolet, i eliminat a la 8.0 |

---

## Què és

AnsibleForms no executa cap playbook al contenidor del controlador: la tasca d'un formulari `ansible` o d'un workflow va a un [runner](../../runners.html) de tipus AnsibleForms. Aquest runner és el Runner, un producte propi, [ansibleforms/runner](https://github.com/ansibleforms/runner), escrit en Go. S'uneix al controlador i executa els playbooks i els workflows que el controlador li passa, cadascun en un contenidor nou i propi, a Docker, Podman o Kubernetes, que s'elimina quan acaba la tasca. El contenidor executa la imatge d'un [entorn d'execució](../../runtime-environments.html).

Parla amb el controlador per un sol WebSocket i no té cap credencial de base de dades ([`RTE_MODE`](settings.html#the-controller) `outbound` o `inbound`, vegeu [Modes](../modes.html)). El mode base de dades, obsolet, es queda al [runner de Node](../run.html) fins a la 8.0: un runner encara en mode base de dades passa primer a un mode de sòcol, com mostra [Base de dades (obsolet)](../modes.html#database-deprecated).

---

## Qui l'inicia

El runner és un contenidor o un servei de llarga durada que executes tu mateix, al costat del controlador o en una altra xarxa.

| Com executes AnsibleForms | Qui inicia el runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | El servei `rte` de `docker-compose.yml`, al costat d'`app` i `mysqldb`. La seva llavor de configuració el declara com el runner predeterminat `rte`, entrant, a `http://rte:8000` |
| [Chart de Helm](../../installation/kubernetes.html) | Kubernetes, al pod del controlador (`containers.rte`). El controlador hi truca a `127.0.0.1`, entrant, i la llavor del chart el declara com el runner predeterminat (vegeu [Kubernetes](kubernetes.html#with-helm)) |
| [L'instal·lador](../../installation/installer.html) | Docker Compose o el chart de Helm com més amunt, o un runner propi en un servidor, que demana unir-se i espera l'aprovació d'un admin |
| `docker run` o `podman run` | Tu, com mostra [Docker i Podman](docker.html), en qualsevol host que arribi al controlador, o al qual arribi el controlador |

El motor de contenidors és teu: Docker o Podman a l'amfitrió, o el teu clúster de Kubernetes, instal·lat i mantingut al dia per tu. El controlador mai no hi parla: només ho fa el runner, pel sòcol del motor o per l'API de Kubernetes, per iniciar els contenidors de les seves tasques.

---

## Com funciona

El controlador passa cada tasca a un dels seus runners, amb els fitxers del playbook i les credencials de la tasca segellats per a ell.

1. **El contenidor de la tasca** : el runner inicia un contenidor de la imatge de la tasca (vegeu [Una imatge per tasca](#an-image-per-job)), i escriu la tasca al seu stdin: els seus fitxers, les extra vars i els secrets
2. **L'execució** : dins d'aquest contenidor el binari mateix del runner executa el playbook amb l'ansible-core de la imatge, amb el seu inventari, les credencials, el límit i les extra vars
3. **La sortida** : la sortida de la tasca, els esdeveniments i el final tornen com a línies numerades, que el runner llegeix com els logs del contenidor i envia al controlador, amb els secrets emmascarats
4. **El final** : el contenidor s'elimina quan acaba la tasca. Avortar la tasca atura el contenidor

Entre el runner i les seves tasques no es comparteix res, ni a la xarxa ni en un disc. Un runner reiniciat troba els contenidors de les seves tasques i continua llegint on s'havia aturat, i el que el controlador encara no havia desat es torna a enviar després de reconnectar-se.

---

## Pausar i reprendre

Des del Runner 7.10.0 una tasca de playbook es pot pausar i reprendre a Docker, Podman i Kubernetes, com al runner de Node. Una pausa deixa que el playbook acabi la task d'Ansible en curs i el reté abans de la següent, amb el procés viu, fins que un reprendre el deixa continuar. El runner conserva les pauses després d'un reinici, i un playbook el contenidor del qual s'ha perdut en un reinici es reprèn a la primera task inacabada.

Una pausa no arriba a totes les tasques:

- A Kubernetes, una tasca iniciada abans d'actualitzar el runner a la 7.10.0 no es pot pausar
- Una pausa que no pot arribar a una tasca queda al log del runner, i la tasca continua

Qui pot pausar una tasca, i què fa una pausa a un workflow, es descriu a [Posar tasques en pausa](../../jobs/pausing.html).

---

## Modes i motors

Dos ajustos donen forma a un runner: com es troba amb el controlador, i què executa els contenidors de les seves tasques.

| `RTE_MODE` | Com s'uneix |
|---|---|
| `outbound` (per defecte) | Truca al controlador i manté un sòcol obert: cap port per obrir a la banda del runner |
| `inbound` | El controlador li truca: per a un runner al qual el controlador pot arribar, però no a l'inrevés |

| `RTE_ENGINE` | Què necessita el runner |
|---|---|
| `docker` | El sòcol de Docker muntat (`RTE_ENGINE_SOCKET` o `DOCKER_HOST` quan és en un altre lloc) |
| `podman` | El sòcol de Podman muntat (`RTE_ENGINE_SOCKET` o `CONTAINER_HOST` quan és en un altre lloc) |
| `kubernetes` | Un pod el compte de servei del qual té el [Role](kubernetes.html#the-role) que necessita |

Sense `RTE_ENGINE` tria `kubernetes` quan s'executa en un pod, i si no `docker`.

Un runner demana unir-se i espera l'aprovació d'un admin, o un [token d'unió](../../runners/list.html#join-tokens) l'aprova a l'instant (vegeu [Demanar unir-se](../../runners/list.html#asking-to-join)).

---

## Una imatge per tasca

Una tasca s'executa a la imatge d'un entorn d'execució, `RTE_IMAGE` tret que el seu formulari o la pàgina del runner en nomeni una altra. La imatge porta python, ansible-core i les col·leccions; el runner mateix és un petit binari, sense Node.js ni Python. [Una imatge per tasca](../job-image.html) descriu com es tria la imatge, com `RTE_IMAGES_ALLOWED` limita les imatges que accepta un runner, i com es baixa una imatge privada.

---

## El límit de seguretat

El runner executa codi que han escrit els autors dels formularis, així que està fet per contenir tan poc com sigui possible:

* **Només el seu token** : el runner no té cap credencial de base de dades ni cap `ENCRYPTION_SECRET`. No accepta cap crida tret del sòcol del controlador, amb el seu token, i no té usuaris, ni inici de sessió, ni pàgines web. Pel sòcol només pot executar les tasques que li envia el controlador, informar-ne i demanar-ne els fitxers: no pot crear cap tasca, llegir-ne una altra ni repartir credencials
* **Secrets segellats** : el runner mai no llegeix la taula de credencials ni cap magatzem de secrets. Rep els secrets de les tasques que executa, segellats només per al seu token i aquell id de tasca, de manera que un paquet pensat per a un altre runner o una altra tasca no s'obre, i un byte canviat es rebutja
* **Una connexió comprovada** : en mode sortint, el runner comprova el certificat del controlador. En mode entrant per HTTPS, el controlador fixa el certificat propi del runner quan s'uneix, i només hi truca quan presenta aquest certificat (vegeu [Modes](../modes.html#inbound)). Un runner entrant per HTTP sense xifrar ha de ser en una xarxa privada, com la del projecte Docker Compose
* **Cap plantilla dels usuaris** : {% raw %}un valor de formulari que conté `{{`, `{%` o `{#` arriba al playbook com a cadena unsafe{% endraw %} que ansible mai no processa com a plantilla, tret que el formulari defineixi `allowJinjaInExtravars`, i cap shell no executa mai la línia d'ordres
* **No root** : el runner i les seves tasques s'executen com a uid 1000, de manera que un playbook pot fer el que pot fer aquest usuari al seu contenidor, i res més

Tracta el seu contenidor, el sòcol del motor que té, les seves imatges i el seu entorn amb la mateixa cura que els del controlador.

---

## Al costat del runner de Node

Tots dos són runners de tipus AnsibleForms per al controlador, i un controlador en pot tenir de tots dos.

| | Runner de Node | Runner |
|---|---|---|
| Escrit en | Node.js, el controlador amb `AF_ROLE=rte` | Go, un sol binari estàtic |
| Modes | `outbound`, `inbound` i `database` (obsolet) | `outbound` i `inbound` |
| On s'executa un playbook | Al contenidor mateix del runner, com a procés fill | En un contenidor nou per tasca, de la imatge de la tasca |
| Què necessita | python i ansible a la seva pròpia imatge | Un sòcol de Docker o Podman, o un Role a Kubernetes |
| Pausar i reprendre | Sí | Sí, des de la 7.10.0, a Docker, Podman i Kubernetes |
| Imatge | `ansibleforms-rte-base`, `-core` o `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

El runner de Node és obsolet, i s'elimina a la 8.0 amb el mode base de dades: [El runner de Node](../run.html) el descriu fins aleshores.

---

## Versions

La versió del runner segueix la d'AnsibleForms: cada versió de l'aplicació té un runner de la mateixa versió, a partir de la 7.8.0. Cada versió publica la imatge `ghcr.io/ansibleforms/ansibleforms-rte-runner` per a amd64 i arm64, i binaris estàtics de Linux per a amd64 i arm64 amb els seus `SHA256SUMS`, a les [releases](https://github.com/ansibleforms/runner/releases) d'ansibleforms/runner. Els seus canvis són al seu [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un runner funciona amb qualsevol controlador del mateix contracte de sòcol, sigui quina sigui la seva versió.
