---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# L'RTE Runner en Go
{: .no_toc }

Un Runner en Go que executa cada tasca en un contenidor propi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què és l'RTE Runner, en què es diferencia de l'RTE de Node, i on executar-lo.

| Pàgina | Què hi trobaràs |
|---|---|
| [Docker i Podman](docker.html) | Executar-lo en un amfitrió de contenidors, des de la seva imatge o com a binari estàtic |
| [Kubernetes](kubernetes.html) | Executar-lo en un clúster, cada tasca en un pod propi, i el Role que necessita |
| [Configuració](settings.html) | Cada variable d'entorn que llegeix, i el seu valor per defecte |

---

## Què és

L'RTE Runner és un producte propi, [ansibleforms/runner](https://github.com/ansibleforms/runner): l'RTE portat a Go.

S'uneix al controlador com ho fa un RTE i executa els playbooks i els workflows que el controlador li passa. A diferència de l'RTE de Node,
no executa cap playbook al seu propi contenidor: cada tasca s'executa en un contenidor nou i propi, a Docker, Podman o Kubernetes, que s'elimina quan acaba.

Només parla els modes de sòcol: `outbound` i `inbound` (vegeu [Modes](../modes.html)). El mode base de dades, obsolet, es queda a
l'RTE de Node fins a la 8.0. Un RTE encara en mode base de dades passa primer a un mode de sòcol, com mostra [Base de dades (obsolet)](../modes.html#database-deprecated).

---

## Com funciona

El controlador passa cada tasca a un dels seus Runners, amb els fitxers del playbook i les credencials de la tasca segellats per a ell.

1. **El contenidor de la tasca** : el Runner inicia un contenidor de [`RTE_IMAGE`](settings.html) per a la tasca, i escriu la tasca al seu
   stdin: els seus fitxers, les extra vars i els secrets
2. **L'execució** : dins d'aquest contenidor el binari mateix del Runner executa el playbook amb l'ansible-core de la imatge, amb el seu inventari,
   les credencials, el límit i les extra vars
3. **La sortida** : la sortida de la tasca, els esdeveniments i el final tornen com a línies numerades, que el Runner llegeix com els logs del contenidor i
   envia al controlador, amb els secrets emmascarats
4. **El final** : el contenidor s'elimina quan acaba la tasca. Avortar la tasca atura el contenidor

Entre el Runner i les seves tasques no es comparteix res, ni a la xarxa ni en un disc. Un Runner reiniciat troba els contenidors de les seves tasques i
continua llegint on s'havia aturat, i el que el controlador encara no havia desat es torna a enviar després de reconnectar-se.

---

## Pausar i reprendre

Des del Runner 7.10.0 una tasca de playbook es pot pausar i reprendre a Docker, Podman i Kubernetes, com a l'RTE de Node.

Una pausa deixa que el playbook acabi la task d'Ansible en curs i el reté abans de la següent, amb el procés viu, fins que un reprendre el deixa continuar.
El Runner conserva les pauses després d'un reinici, i un playbook el contenidor del qual s'ha perdut en un reinici es reprèn a la primera task inacabada.

Una pausa no arriba a totes les tasques:

- A Kubernetes, una tasca iniciada abans d'actualitzar el Runner a la 7.10.0 no es pot pausar
- Una pausa que no pot arribar a una tasca queda al log del Runner, i la tasca continua

---

## Modes i motors

Dos ajustos donen forma a un Runner: com es troba amb el controlador, i què executa els contenidors de les seves tasques.

| `RTE_MODE` | Com s'uneix |
|---|---|
| `outbound` (per defecte) | Truca al controlador i manté un sòcol obert: cap port per obrir a la banda del Runner |
| `inbound` | El controlador li truca: per a un Runner al qual el controlador pot arribar, però no a l'inrevés |

| `RTE_ENGINE` | Què necessita el Runner |
|---|---|
| `docker` | El sòcol de Docker muntat (`RTE_ENGINE_SOCKET` o `DOCKER_HOST` quan és en un altre lloc) |
| `podman` | El sòcol de Podman muntat (`RTE_ENGINE_SOCKET` o `CONTAINER_HOST` quan és en un altre lloc) |
| `kubernetes` | Un pod el compte de servei del qual té el [Role](kubernetes.html#the-role) que necessita |

Sense `RTE_ENGINE` tria `kubernetes` quan s'executa en un pod, i si no `docker`.

Un Runner s'uneix com ho fa un RTE: demana unir-se i espera l'aprovació d'un admin, o un [token d'unió](../../runners/registration.html#join-tokens)
l'aprova a l'instant (vegeu [Registre](../../runners/registration.html)).

---

## La imatge de les tasques

Una tasca s'executa a la imatge que nomena `RTE_IMAGE`, per defecte `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, tret que el formulari en nomeni una altra.

La imatge porta python i ansible-core, i les col·leccions i biblioteques que fan servir els playbooks. El Runner mateix no porta cap de les dues coses: és
un petit binari, sense Node.js ni Python. Una altra de les [imatges de l'RTE](../images.html), o una de pròpia amb python i
ansible-core, també funciona: construeix-la com mostra [Construir el teu propi RTE](../images.html#build-your-own-rte).

---

## Una imatge per tasca

Des de la 7.9.0 una tasca pot executar-se en una altra imatge, que el controlador envia amb la tasca i el Runner baixa abans d'iniciar-la.

La imatge és la que el seu formulari nomena amb `executionEnvironment`, si no la **Imatge per defecte** del runner a
[la seva pàgina](../../runners/runner-page.html#an-rtes-settings), si no `RTE_IMAGE`. El controlador només ofereix les imatges permeses: un formulari
nomena `rte-full`, `rte-core` o un entorn d'execució del Dissenyador amb una compilació correcta (vegeu
[El seu entorn d'execució](../../forms/ansible.html#its-runtime-environment)).

Dos ajustos del Runner trien i limiten les imatges on s'executen les seves tasques:

| Variable | Què fa |
|---|---|
| `RTE_IMAGE` | La imatge d'una tasca que no en nomena cap (la **Imatge per defecte** de la pàgina del runner hi té preferència) |
| `RTE_IMAGES_ALLOWED` | Patrons de les imatges que una tasca pot nomenar, separats per comes, `*` per a qualsevol text (`ghcr.io/myteam/*`); buit: qualsevol |

El Runner confia en el controlador pel que fa als playbooks que executa, així que per defecte accepta qualsevol imatge que el controlador envia. `RTE_IMAGES_ALLOWED`
afegeix una comprovació a la banda del Runner, per a un controlador compartit o de menys confiança: un patró coincideix amb tota la imatge, barres incloses,
i el Runner rebutja una tasca la imatge de la qual no coincideix amb cap patró, i nomena la imatge.

Una imatge privada es baixa amb l'accés del seu [registre](../../registries.html), enviat segellat amb la tasca, fet servir només per a aquella baixada
i mai no donat a la tasca. A Kubernetes els pods de les tasques baixen la imatge amb els secrets que nomena `RTE_IMAGE_PULL_SECRETS`.

---

## Al costat de l'RTE de Node

Tots dos són runners de tipus RTE per al controlador, i un controlador en pot tenir de tots dos.

| | RTE de Node | RTE Runner |
|---|---|---|
| Escrit en | Node.js, el servidor d'AnsibleForms amb `AF_ROLE=rte` | Go, un sol binari estàtic |
| Modes | `outbound`, `inbound` i `database` (obsolet) | `outbound` i `inbound` |
| On s'executa un playbook | Al contenidor mateix de l'RTE, com a procés fill | En un contenidor nou per tasca, de `RTE_IMAGE` |
| Què necessita | python i ansible a la seva pròpia imatge | Un sòcol de Docker o Podman, o un Role a Kubernetes |
| Pausar i reprendre | Sí | Sí, des de la 7.10.0, a Docker, Podman i Kubernetes |
| Imatge | `ansibleforms-rte-base`, `-core` o `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Versions

La versió del Runner segueix la d'AnsibleForms: cada versió de l'aplicació té un Runner de la mateixa versió, a partir de la 7.8.0.

Cada versió publica la imatge `ghcr.io/ansibleforms/ansibleforms-rte-runner` per a amd64 i arm64, i binaris estàtics de Linux per a
amd64 i arm64 amb els seus `SHA256SUMS`, a les [releases](https://github.com/ansibleforms/runner/releases) d'ansibleforms/runner.
Els seus canvis són al seu [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un Runner funciona amb qualsevol controlador del mateix contracte de sòcol, sigui quina sigui la seva versió.
