---
layout: default
title: Builder
parent: Uitvoeringsomgevingen
nav_order: 3
translated_from: 6bd1f25c91c0152b5b1d050675436461d19aa43a
---

# De RTE-builder
{: .no_toc }

Draai de builder die de uitvoeringsomgevingen van de Designer bouwt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat het is

De RTE-builder is een klein product op zich, [ansibleforms/builder](https://github.com/ansibleforms/builder), uitgebracht met elke release van AnsibleForms in dezelfde versie. Je voegt hem toe zoals een runner, onder **Instellingen > Verbindingen > Builders**, en hij belt de controller met zijn naam en token. Als iemand een uitvoeringsomgeving bouwt, schrijft de controller haar Dockerfile en geeft de build aan een builder die online is, met de aanmelding van de registry en de ondertekeningssleutel verzegeld voor die builder. De builder bouwt zijn image met BuildKit, pusht het, ondertekent het als dat gevraagd wordt, en stuurt het log van de build terug als een job op de pagina **Jobs**.

Hij pusht naar de registry die de uitvoeringsomgeving noemt, een van [Verbindingen > Registries](../registries.html), met het adres van die registry en de aanmelding van haar referentie. Met de **TLS-controle** van de registry uit pusht en ondertekent hij zonder het certificaat van de registry te controleren, voor een zelfondertekend certificaat.

Een builder vraagt een controller met uitvoeringsomgevingen, AnsibleForms 7.9.0 of later. Hij leest nooit de database of de repositories van de controller, en draait geen playbook.

---

## Installeren

Een builder belt de controller en de registries waarnaar hij pusht; niets hoeft hem te bereiken. Installeer hem op een van drie manieren:

| Hoe | Waar het beschreven staat |
|---|---|
| Het installatieprogramma | [Een Builder](../installation/installer.html#a-builder): `--role builder`, op Docker, Podman, Kubernetes of direct op de server, met BuildKit als root-service |
| De Helm-chart | [Een Builder op Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): de buildermodus van de chart, `builder.enabled` |
| Met de hand | [Docker](#docker), [Docker Compose](#docker-compose) of [Podman](#podman) hieronder |

Het installatieprogramma en de chart geven de builder een eigen token en laten hem vragen om lid te worden, of lid worden met een jointoken: zie [Lid worden van de controller](#joining-the-controller).

---

## Lid worden van de controller

De controller laat een builder op een van drie manieren toe, zoals hij een [Runner](../runners/list.html#asking-to-join) toelaat.

| Manier | Hoe |
|---|---|
| Eerst toegevoegd | Open **Instellingen > Verbindingen > Builders** en klik op **Nieuw**: geef hem een naam en een RTE-tokenreferentie (**Referentie toevoegen** onder de lijst maakt er een, met een token van minstens 16 tekens). Start de builder met die naam als `RTE_NAME` en het token van de referentie als `RTE_TOKEN`: hij maakt meteen verbinding |
| Goedgekeurd door een admin | Gestart met een naam en een eigen token vraagt de builder om lid te worden en wacht. Een admin keurt hem goed in de melding boven de lijst onder **Builders**, na te controleren dat de getoonde vingerafdruk die is die het installatieprogramma toonde |
| Met een jointoken | Een [jointoken](../runners/list.html#join-tokens), gemaakt met `POST /api/v2/runner/jointoken` (`maxUses: 1` voor één builder), meegegeven als `RTE_JOIN_TOKEN`: het keurt de builder de eerste keer goed. Daarna meldt hij zich aan met zijn eigen `RTE_TOKEN` |

Eenmaal goedgekeurd meldt de builder zich aan met zijn eigen `RTE_TOKEN`, dat de controller in zijn referentie bewaart: bewaar dat token bij de builder.

---

## Docker

De builder draait zijn eigen rootless BuildKit, dat twee beveiligingsopties nodig heeft om zijn user namespaces te maken.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Geef een builder die vraagt om lid te worden een eigen token van minstens 16 tekens als `RTE_TOKEN`, en `RTE_JOIN_TOKEN` om meteen goedgekeurd te worden. De [README](https://github.com/ansibleforms/builder#readme) van de builder bevat hetzelfde commando.

---

## Docker Compose

Hetzelfde als een service, met zijn werkmap op een volume zodat de cache van BuildKit een herstart overleeft.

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

Podman als root draait de builder met hetzelfde commando als Docker, `podman run` in plaats van `docker run`. Rootless Podman heeft nog twee opties nodig: `--user 0` en `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Een rootless container leeft al in een user namespace, waar rootlesskit de ondergeschikte id's van het image niet opnieuw kan mappen. Dus draait de builder als de root van de container en start hij zijn buildkitd direct. Die root is de eigen, onbevoorrechte id van de gebruiker op de host, en `--privileged` geeft alleen capabilities binnen de namespace van die gebruiker: de container krijgt op de host niet meer dan de gebruiker die hem draait al heeft. Zijn buildkitd gebruikt dan de snapshotter `overlayfs` op het werkvolume; `BUILDKIT_SNAPSHOTTER` noemt een andere (`native` werkt overal maar is traag, `fuse-overlayfs` vraagt `--device /dev/fuse`). Het [installatieprogramma](../installation/installer.html#a-builder) schrijft deze opties zelf onder rootless Podman.

---

## amd64 en arm64

De `arch` van een uitvoeringsomgeving zegt waarvoor ze gebouwd wordt: `all` (de standaard) maakt één image voor amd64 en arm64. De builder bouwt de eigen architectuur van zijn host native; de andere wordt geëmuleerd met QEMU, dat de host één keer moet registreren:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Draai het opnieuw na een herstart van de host, of start het met de host. Geëmuleerde builds zijn trager, vaak meerdere keren, als pip een package compileert dat geen wheel voor die architectuur heeft. Zonder QEMU stopt een build die het nodig heeft en zegt dat: zet de `arch` van de uitvoeringsomgeving op die van de host, of registreer QEMU. Op Kubernetes registreer je het op de nodes waarop de builder draait. Een [native Builder](../installation/installer.html#a-native-builder) heeft dit allemaal niet nodig: zijn BuildKit brengt zijn eigen QEMU-emulators mee.

---

## Kubernetes

De buildermodus van de Helm-chart draait één builder per release: zie [Een Builder op Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). Zijn pod heeft een namespace op het Pod Security-niveau **privileged** nodig, voor zijn user namespaces. Waar dat niet mag, draai je BuildKit als een eigen service (de Helm-chart of de manifests van het BuildKit-project) en wijs je de builder ernaar met `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): de builder heeft dan geen speciale optie nodig, en zijn pod draait zoals het niveau **restricted** vraagt.

---

## Instellingen

Elke instelling is een omgevingsvariabele van de container van de builder; alleen de eerste drie zijn verplicht.

| Variabele | Wat ze instelt |
|---|---|
| `CONTROLLER_URL` | Het adres van de controller, zoals mensen het openen |
| `RTE_NAME` | Zijn naam onder **Builders** (standaard `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Het token van zijn referentie, minstens 16 tekens |
| `RTE_JOIN_TOKEN` | Alleen voor een builder die niet met **Nieuw** is toegevoegd: een jointoken dat hem de eerste keer goedkeurt |
| `CONTROLLER_TLS_VERIFY` | `0` accepteert het zelfondertekende certificaat van de controller, alleen in één vertrouwd netwerk |
| `BUILDKIT_HOST` | Een andere BuildKit om mee te bouwen; leeg: zijn eigen rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | Alleen onder rootless Podman: de snapshotter van zijn buildkitd (`overlayfs`), `native` of `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Zijn spool, de bestanden van zijn builds en de cache van BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | De proxy waarlangs hij de controller belt |
| `PORT` | Zijn `/live` en `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (standaard), `warning` of `error` |

---

## Problemen oplossen

Het log van de builder zegt waarom hij niet kan starten of lid worden; de eigen fouten van een build staan in het log van zijn job.

| Wat je ziet | Wat je controleert |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Draai hem met de twee beveiligingsopties, of zet `BUILDKIT_HOST`. Voeg onder rootless Podman `--user 0 --privileged` toe |
| `violates PodSecurity`, er start geen pod | Zijn namespace staat niet op het niveau **privileged**: label hem, of zet `builder.buildkitHost` |
| Een verbinding geweigerd met 401 | Zijn `RTE_NAME` of `RTE_TOKEN` is niet de naam van de builder en het token van zijn referentie, of het jointoken is op, verlopen of ingetrokken |
| Een verbinding geweigerd met 409 | Een runner, geen builder, heeft zijn naam: zet een andere `RTE_NAME` |
| `waiting for an admin to approve it` | Keur hem goed in **Instellingen > Verbindingen > Builders** |
| Een push zegt `unauthorized` | De gebruiker, het wachtwoord of het token van de referentie van de registry: **Verbinding testen** op de registry controleert ze |
| Een push zegt `x509: certificate signed by unknown authority` | De registry heeft een zelfondertekend certificaat: zet haar **TLS-controle** uit |
| `server gave HTTP response to HTTPS client` | De registry antwoordt via gewone http: een registry wordt alleen via https bereikt |
| **Bouwen** zegt `The registry '<name>' is disabled` | De registry staat uit: zet haar aan onder **Verbindingen > Registries** |
| Ondertekenen mislukt met `decrypt` | Het wachtwoord van de referentie van de ondertekeningssleutel is niet dat van de sleutel; het image is gepusht, zonder handtekening |
