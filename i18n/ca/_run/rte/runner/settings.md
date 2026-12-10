---
layout: default
title: Configuració
parent: Runner d'AnsibleForms
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# La configuració del runner
{: .no_toc }

Cada variable d'entorn que llegeix el Runner, i el seu valor per defecte
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El controlador

Aquestes indiquen com es troba el Runner amb el controlador; només `RTE_TOKEN` és sempre obligatori.

| Variable | Què defineix |
|---|---|
| `RTE_MODE` | `outbound` (per defecte): truca al controlador. `inbound`: el controlador li truca |
| `CONTROLLER_URL` | L'adreça del controlador tal com l'obre la gent: la que truca (sortint), o on es registra (entrant) |
| `CONTROLLER_TLS_VERIFY` | `1` (per defecte) comprova el certificat del controlador. `0` n'accepta un d'autosignat, només dins d'una xarxa de confiança |
| `RTE_TOKEN` | El seu propi token, d'almenys 16 caràcters: el controlador l'hi guarda quan s'uneix |
| `RTE_JOIN_TOKEN` | Un [token d'unió](../../runners/list.html#join-tokens) (`afj_...`) que l'aprova a l'instant, la primera vegada; si no, l'aprova un admin |
| `RTE_NAME` | El seu nom als runners del controlador (per defecte `rte-<hostname>-<port>`) |
| `RTE_URL` | Entrant: la seva pròpia adreça, la que truca el controlador |

Un Runner sortint necessita `CONTROLLER_URL`. Un d'entrant amb `CONTROLLER_URL` demana unir-se i també necessita `RTE_URL`; sense `CONTROLLER_URL` espera que el controlador li truqui.

---

## Les tasques

Aquestes indiquen on i com s'executen les seves tasques.

| Variable | Què defineix |
|---|---|
| `RTE_MAX_JOBS` | Quantes tasques executa alhora, `10` per defecte (`0`: sense límit) |
| `RTE_FILES` | `transfer` (per defecte): el controlador envia els fitxers de cada tasca. `local`: estan muntats al Runner |
| `RTE_CACHE_MB` | El màxim que ocupa al disc la seva memòria cau de fitxers de tasques, en MB, `1024` per defecte (`0`: sense memòria cau) |
| `RTE_DRAIN_SECONDS` | `25` per defecte. S'accepta perquè la pàgina del runner el defineix, i no s'usa: el contenidor d'una tasca continua durant un reinici |
| `RTE_IMAGE` | La imatge que executa el contenidor de cada tasca, amb python i ansible-core (per defecte `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` o `kubernetes`: què executa els contenidors de les tasques (per defecte `kubernetes` en un pod, si no `docker`) |
| `RTE_ENGINE_SOCKET` | El sòcol del motor (per defecte `DOCKER_HOST` o `CONTAINER_HOST`, si no `/var/run/docker.sock` o `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | Les imatges que una tasca pot nomenar, patrons separats per comes, `*` per a qualsevol text (buit: qualsevol que enviï el controlador; vegeu [Una imatge per tasca](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Carpetes o fitxers que rep el contenidor de cada tasca, `source:container[:ro\|rw]` separats per comes, de només lectura tret de `rw`. L'origen és el camí del Runner mateix: vegeu [Carpetes de l'amfitrió a les tasques](docker.html#host-folders-in-the-jobs), i a Kubernetes [Els volums del Runner a les tasques](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | Definit al Runner, també arriba a cada tasca: per a biblioteques de python muntades amb `RTE_JOB_MOUNTS` |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` i `RTE_DRAIN_SECONDS` també es poden definir a la pàgina del runner, a la pestanya Configuració, com per al runner de Node: un valor d'allà té preferència sobre la variable (vegeu [La pestanya Configuració](../../runners/runner-page.html#the-settings-tab)).

---

## Kubernetes

Aquestes només es llegeixen amb el motor `kubernetes`.

| Variable | Què defineix |
|---|---|
| `RTE_NAMESPACE` | L'espai de noms dels pods de les tasques (per defecte: el del Runner) |
| `RTE_RUNNER_IMAGE` | La imatge del Runner mateix, el binari de la qual es copia al pod de cada tasca (per defecte: la imatge de la seva versió) |
| `RTE_IMAGE_PULL_SECRETS` | Els image pull secrets dels pods de les tasques, separats per comes |
| `POD_NAME` | El pod del Runner mateix, els volums del qual llegeix `RTE_JOB_MOUNTS`, definit des de la downward API (per defecte: el seu nom d'amfitrió) |
| `RTE_JOB_NODE_SELECTOR` | El `nodeSelector` dels pods de les tasques, un objecte JSON de cadenes (vegeu [Ubicar els pods de les tasques](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | Les `tolerations` dels pods de les tasques, un array JSON d'objectes |
| `RTE_JOB_AFFINITY` | L'`affinity` dels pods de les tasques, un objecte JSON; un claim ReadWriteOnce de `RTE_JOB_MOUNTS` encara els fixa al node del Runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | La priority class dels pods de les tasques |
| `RTE_JOB_RESOURCES` | Els `resources` del contenidor d'una tasca i del seu init container `agent`, un objecte JSON de `requests` i `limits` (per defecte: cap, així que un LimitRange els dona els seus valors per defecte) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Quant de temps es torna a intentar l'attach del pod d'una tasca mentre l'API hi respon amb un 5xx, com en un node acabat d'afegir (vegeu [Una tasca en un node acabat d'afegir](kubernetes.html#a-job-on-a-node-just-added)), en segons sencers del 0 al 3600, 0 per no tornar a intentar-ho (per defecte: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | L'espera més llarga entre dos intents d'aquest attach, en segons sencers de l'1 al 60 (per defecte: 2) |

---

## El Runner mateix

Aquestes defineixen les seves carpetes, el seu port i el seu log.

| Variable | Què defineix |
|---|---|
| `RTE_SPOOL_PATH` | On esperen les línies de cada tasca fins que el controlador les ha desat (per defecte `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | On es guarden els fitxers que ha enviat el controlador (per defecte `/app/dist/persistent/rte-files`) |
| `PORT` | El seu `/live` i `/ready`, i el sòcol del controlador en mode entrant (per defecte `8000`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (per defecte), `warning` o `error` |

El [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) del Runner llista aquests ajustos amb un valor d'exemple.
