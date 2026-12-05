---
layout: default
title: Kubernetes
parent: Actualització
nav_order: 4
translated_from: fa2d66055d3b9129c2c23753cd54bd4f646cb3ad
---

# Kubernetes
{: .no_toc }

Actualitza una instal·lació feta amb el chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cada versió del chart desplega una versió d'AnsibleForms. Una actualització instal·la una versió més nova del chart amb els teus valors existents; les dades dels volums persistents es conserven. Una actualització que no canvia res deixa els pods intactes.

---

## Abans d'actualitzar

Prepara l'actualització de manera que puguis tornar enrere si alguna cosa va malament:

* **Fes una còpia de seguretat** a **Configuració → Còpies de seguretat**. La versió nova actualitza l'esquema de la base de dades en el primer inici.
* **Llegeix el [registre de canvis](../changelog)** de les versions entre la teva i la nova.
* **Passes a una versió major nova?** Segueix primer [Actualitzar a la v7](../upgrade-7.html).
* **Llegeix el [registre de canvis](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) del chart** per veure els canvis en els valors.
* **Amb credencials generades** (`secrets.generate`), fes una còpia de seguretat del Secret `<release>-secrets`: `ENCRYPTION_SECRET` no es pot recuperar.
* **Véns de la 7.2?** El runner del pod del servidor canvia de mode: consulta [De la 7.2 a la 7.3](#from-72-to-73).
* **Véns de la 7.8?** El runner executa cada tasca en un pod propi: consulta [De la 7.8 a la 7.9](#from-78-to-79).

---

## De la 7.2 a la 7.3

El chart 7.3.0 treu el runner que hi ha al costat de l'aplicació, el runner de Node fins al chart 7.9.0, del mode database, obsolet a la 7.3.0 i eliminat a la 8.0.0. L'aplicació el truca a `127.0.0.1` i hi manté un WebSocket obert (`RTE_MODE=inbound`, consulta [Modes](../rte/modes.html)):

* El contenidor `rte` ja no rep `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ni `RTE_URL`, i agafa els fitxers de la tasca del volum compartit (`RTE_FILES=local`)
* El config seed del chart declara una credencial AnsibleForms amb el token i l'adreça, i el runner, `rte_mode: inbound`, que s'hi autentica. Amb el seed del chart, no cal fer res
* Amb `containers.rte.seedRunner: false`, o un config seed propi (`CONFIG_SEED_PATH`), el runner ja no s'afegeix ell mateix. Declara'l tu mateix, al teu seed o a **Connexions → Runners**: una credencial AnsibleForms amb `http://127.0.0.1:<port>` i el token, i un runner de tipus AnsibleForms amb `rte_mode: inbound` que l'anomeni. Les notes que mostra Helm després de l'actualització expliquen com fer-ho

Des de la 7.3.0 el chart també instal·la un runner independent, amb `runner.enabled` (consulta [Un Runner a Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## De la 7.8 a la 7.9

El chart 7.9.0 executa el [Runner](../rte/runner/) en Go en lloc del runner de Node, cada tasca en un pod propi (consulta [Tria la imatge de l'RTE](../installation/kubernetes.html#4-choose-the-rte-image)):

* Fitxers del playbook al volum compartit: al seu repositori o a `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` manté el runner de Node, cada tasca al seu contenidor com abans
* `keepOnUninstall` conserva els volums i les claus amb `helm uninstall`, consulta [Desinstal·lació](../installation/kubernetes.html#uninstalling)

### Playbooks que fan servir rols o col·leccions del volum

A Docker cada tasca rep els rols i les col·leccions del volum, a `/etc/ansible/roles` i `/etc/ansible/collections`. A Kubernetes el pod d'una tasca només munta el que indica [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-rte-image), i un playbook que els usa falla.

Munta'ls al pod de cada tasca, només de lectura, al teu fitxer de valors:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # al contenidor rte
          mountPath: /etc/ansible/roles                     # al pod de cada tasca
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Un camí ha d'existir abans al volum, o Kubernetes hi crea una carpeta buida de root: com a `ansible.cfg`, trenca totes les tasques.

---

## 1. Troba la versió nova del chart

Actualitza el repositori del chart i llista les versions disponibles del chart:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Actualitza la release

Executa la mateixa ordre `helm upgrade` que en la instal·lació, amb el teu fitxer de valors i la versió nova del chart:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version 7.0.0
```

Amb el registre OCI, fes servir `oci://ghcr.io/ansibleforms/charts/ansibleforms` com a chart.

---

## 3. Comprova l'actualització

Espera els pods nous i després executa la prova del chart, que comprova tant el servidor web com la connexió a la base de dades:

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

A AnsibleForms, **Ajuda → Quant a** mostra la versió que s'està executant, i **Configuració → Estat** mostra la salut de la base de dades, de l'esquema i dels altres sistemes dels quals depèn AnsibleForms.

---

## Tornar enrere

Helm conserva l'historial de la release. Per tornar a la revisió anterior:

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

Si no s'inicia amb la base de dades actualitzada, restaura la teva còpia de seguretat (consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart).
