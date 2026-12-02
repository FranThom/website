---
layout: default
title: El builder de l'RTE
parent: RTE
nav_order: 6
translated_from: 27445559c75fb7a1d78274482495e78a7280c470
---

# El builder de l'RTE
{: .no_toc }

Executa el builder que construeix els entorns d'execució del Dissenyador
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què és

El builder de l'RTE és un petit producte propi, [ansibleforms/builder](https://github.com/ansibleforms/builder), publicat amb cada versió d'AnsibleForms i amb el mateix número.

S'afegeix com un runner, a **Configuració > Connexions > Builders**, i truca al controlador amb el seu nom i el seu token.
Quan algú construeix un entorn d'execució, el controlador n'escriu el Dockerfile i passa la compilació a un builder connectat,
amb l'accés al registre i la clau de signatura segellats per a aquest builder. El builder construeix la imatge amb BuildKit, la puja, la signa si se li demana,
i retorna el log de la compilació com una tasca a la pàgina **Tasques**.

Puja la imatge al registre que nomena l'entorn d'execució, un de [Connexions > Registres](../registries.html), amb l'adreça
d'aquest registre i l'accés de la seva credencial. Amb la **Comprovació TLS** del registre desactivada, puja i signa sense comprovar
el certificat del registre, per a un d'autosignat.

Un builder necessita un controlador amb entorns d'execució, AnsibleForms 7.9.0 o posterior. Mai no llegeix la base de dades del controlador ni els seus repositoris, i no executa cap playbook.

---

## Instal·lar-lo

Un builder truca al controlador i als registres on puja; res no ha d'arribar-hi. Instal·la'l d'una d'aquestes tres maneres:

| Com | On es descriu |
|---|---|
| L'instal·lador | [Un Builder](../installation/installer.html#a-builder): `--role builder`, a Docker, Podman, Kubernetes o directament al servidor, amb BuildKit com a servei root |
| El chart de Helm | [Un Builder a Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): el mode builder del chart, `builder.enabled` |
| A mà | [Docker](#docker), [Docker Compose](#docker-compose) o [Podman](#podman) més avall |

L'instal·lador i el chart donen al builder un token propi i el deixen demanar unir-se, o unir-se amb un token d'unió: vegeu
[Unir-se al controlador](#joining-the-controller).

---

## Unir-se al controlador

El controlador admet un builder d'una d'aquestes tres maneres, com fa amb un [Runner](../runners/registration.html).

| Manera | Com |
|---|---|
| Afegit primer | Obre **Configuració > Connexions > Builders** i fes clic a **Nou**: dona-li un nom i una credencial de token RTE (**Afegeix una credencial** sota la llista en crea una, amb un token d'almenys 16 caràcters). Inicia el builder amb aquest nom com a `RTE_NAME` i el token de la credencial com a `RTE_TOKEN`: es connecta a l'instant |
| Aprovat per un admin | Iniciat amb un nom i un token propis, el builder demana unir-se i espera. Un admin l'aprova a l'avís de sobre la llista a **Builders**, després de comprovar que l'empremta que s'hi mostra és la que va imprimir l'instal·lador |
| Amb un token d'unió | Un [token d'unió](../runners/registration.html#join-tokens), creat amb `POST /api/v2/runner/jointoken` (`maxUses: 1` per a un sol builder), donat com a `RTE_JOIN_TOKEN`: aprova el builder la primera vegada. Després inicia sessió amb el seu propi `RTE_TOKEN` |

Un cop aprovat, el builder inicia sessió amb el seu propi `RTE_TOKEN`, que el controlador guarda a la seva credencial: conserva aquest token amb el builder.

---

## Docker

El builder executa el seu propi BuildKit sense root, que necessita dues opcions de seguretat per crear els seus espais de noms d'usuari.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Per a un builder que demana unir-se, dona-li un token propi d'almenys 16 caràcters com a `RTE_TOKEN`, i `RTE_JOIN_TOKEN` perquè
s'aprovi a l'instant. El [README](https://github.com/ansibleforms/builder#readme) del builder conté la mateixa ordre.

---

## Docker Compose

El mateix com a servei, amb la seva carpeta de treball en un volum perquè la memòria cau de BuildKit sobrevisqui a un reinici.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman com a root executa el builder amb la mateixa ordre que Docker, `podman run` en lloc de `docker run`.

Podman sense root necessita dues opcions més: `--user 0` i `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un contenidor sense root ja viu en un espai de noms d'usuari, on rootlesskit no pot tornar a assignar els ids subordinats de la imatge. Així, el builder
s'executa com a root del contenidor i inicia el seu buildkitd directament. Aquest root és l'id sense privilegis de l'usuari de l'amfitrió, i `--privileged`
només concedeix capacitats dins de l'espai de noms d'aquest usuari: el contenidor no obté a l'amfitrió res més del que ja té l'usuari que l'executa.
El seu buildkitd fa servir llavors el snapshotter `overlayfs` al volum de treball; `BUILDKIT_SNAPSHOTTER` n'indica un altre (`native` funciona
a tot arreu però és lent, `fuse-overlayfs` necessita `--device /dev/fuse`). L'[instal·lador](../installation/installer.html#a-builder) escriu
ell mateix aquestes opcions amb Podman sense root.

---

## amd64 i arm64

L'`arch` d'un entorn d'execució indica per a què es construeix: `all` (el valor per defecte) crea una imatge per a amd64 i arm64.
El builder construeix de manera nativa l'arquitectura del seu amfitrió; l'altra s'emula amb QEMU, que l'amfitrió ha de registrar una vegada:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Torna-ho a executar després de reiniciar l'amfitrió, o inicia-ho amb l'amfitrió. Les compilacions emulades són més lentes, sovint diverses vegades, quan pip
compila un paquet que no té wheel per a aquella arquitectura. Sense QEMU, una compilació que el necessita s'atura i ho diu: posa l'`arch` de l'entorn
d'execució a la de l'amfitrió, o registra QEMU. A Kubernetes, registra'l als nodes on s'executa el builder. Un
[Builder natiu](../installation/installer.html#a-native-builder) no necessita res d'això: el seu BuildKit porta els seus propis emuladors QEMU.

---

## Kubernetes

El mode builder del chart de Helm executa un builder per release: vegeu [Un Builder a Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes).

El seu pod necessita un espai de noms al nivell **privileged** de Pod Security, pels seus espais de noms d'usuari. On això no es permet, executa BuildKit
com a servei propi (el chart de Helm o els manifests del projecte BuildKit) i apunta-hi el builder amb `BUILDKIT_HOST=tcp://buildkitd:1234`
(`builder.buildkitHost`): llavors el builder no necessita cap opció especial, i el seu pod s'executa com demana el nivell **restricted**.

---

## Configuració

Cada ajust és una variable d'entorn del contenidor del builder; només les tres primeres són obligatòries.

| Variable | Què defineix |
|---|---|
| `CONTROLLER_URL` | L'adreça del controlador, tal com l'obre la gent |
| `RTE_NAME` | El seu nom a **Builders** (per defecte `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | El token de la seva credencial, d'almenys 16 caràcters |
| `RTE_JOIN_TOKEN` | Només per a un builder no afegit amb **Nou**: un token d'unió que l'aprova la primera vegada |
| `CONTROLLER_TLS_VERIFY` | `0` accepta el certificat autosignat del controlador, només dins d'una xarxa de confiança |
| `BUILDKIT_HOST` | Un altre BuildKit amb què construir; buit, el seu propi sense root |
| `BUILDKIT_SNAPSHOTTER` | Només amb Podman sense root: el snapshotter del seu buildkitd (`overlayfs`), `native` o `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | El seu spool, els fitxers de les seves compilacions i la memòria cau de BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | El proxy pel qual truca al controlador |
| `PORT` | El seu `/live` i `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (per defecte), `warning` o `error` |

---

## Resolució de problemes

El log del builder diu per què no pot arrencar o unir-se; els errors d'una compilació són al log de la seva tasca.

| Què veus | Què cal comprovar |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Executa'l amb les dues opcions de seguretat, o defineix `BUILDKIT_HOST`. Amb Podman sense root, afegeix `--user 0 --privileged` |
| `violates PodSecurity`, no arrenca cap pod | El seu espai de noms no és al nivell **privileged**: etiqueta'l, o defineix `builder.buildkitHost` |
| Una trucada rebutjada amb 401 | El seu `RTE_NAME` o `RTE_TOKEN` no és el nom del builder i el token de la seva credencial, o el token d'unió s'ha esgotat, ha caducat o s'ha revocat |
| Una trucada rebutjada amb 409 | Un runner, no un builder, té el seu nom: defineix un altre `RTE_NAME` |
| `waiting for an admin to approve it` | Aprova'l a **Configuració > Connexions > Builders** |
| Una pujada diu `unauthorized` | L'usuari, la contrasenya o el token de la credencial del registre: **Prova la connexió** al registre els comprova |
| Una pujada diu `x509: certificate signed by unknown authority` | El registre té un certificat autosignat: desactiva'n la **Comprovació TLS** |
| `server gave HTTP response to HTTPS client` | El registre respon per http pla: a un registre només s'hi arriba per https |
| **Compila** diu `The registry '<name>' is disabled` | El registre està desactivat: activa'l a **Connexions > Registres** |
| La signatura falla amb `decrypt` | La contrasenya de la credencial de la clau de signatura no és la de la clau; la imatge es puja, sense signar |
